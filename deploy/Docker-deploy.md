# 🐳 Deploy AIKON using Docker

---

## Table of contents

1. [Machine setup](https://github.com/Aikon-platform/aikon/wiki/Docker-1-Machine-setup)
2. [Deploy](https://github.com/Aikon-platform/aikon/wiki/Docker-2-Deploy)
3. [`docker` setup](#3%EF%B8%8F⃣-docker-setup-)
4. [Troubleshooting](#4%EF%B8%8F⃣-troubleshooting-)

See also: [branch management and workflow](https://github.com/Aikon-platform/aikon/wiki/Branch-Workflow)

✅ Once everything is set up, only [***the Deploy section***](#-deploy) is relevant for deploying the application.

## 3️⃣ `docker` setup 📦

### Tips & backup

#### Free up space

Once in a while, it is recommended to free up space on your machine by remove docker cached data

```bash
# List docker disk usage
docker system df

# Remove all unused containers, networks, images, and cache (everything EXCEPT volumes)
docker system prune -a

# Remove all unused volumes (⚠️ can delete important data if volumes are no longer attached to a container)
docker volume prune
# Preview what will be deleted by volume pruning
docker volume ls -f dangling=true

# Remove all stopped containers
docker container prune

# Remove all unused images
docker image prune -a
```

|             | Definition |
|-------------|------------|
| `container` | Instance of an image (running or stopped). Safe to remove if stopped; removing a running one stops the service. |
| `image`     | Template used to create containers. Safe to prune if unused; will need to be rebuilt or pulled again. |
| `volume`    | Persistent data storage (e.g. databases). ⚠️ **Caution** ⚠️ deletion is permanent and causes data loss. |
| `network`   | Communication layer between containers. Usually safe to prune, but may affect custom setups. |

**TLDR;**
- Containers & images → safe to prune regularly
- Volumes → prune only if you are sure
- Networks → generally safe, check custom configurations
- "Unused" in docker means "not referenced by any container (running or stopped)"


prune
- commandes utiles : log, exec,

crontab
DONNÉES
- mediafiles : interne / externe
- sas : interne / externe
- database
- comment faire un backup / mettre une crontab

### `docker-compose.yml`

All paths provided in `docker-compose.yml` are relative to the directory where the file is located, i.e. `docker/` folder.

When several values are defined for a directive (e.g. `volumes`, `env_file`) and some enter in conflict, the last one defined will be used.

---

#### 🛤️ Proxies

<details>
<summary><h4>👆Click for details on <code>x-proxy-settings</code></h4></summary>

In many cases, this section will be useless, but if your organization uses a proxy,
this is very critical for your application to work.
Docker requests to internet will be proxied using the proxy server, but internal requests (localhost and requests between containers) will not be proxied.

```yml
x-proxy-settings: &proxy-settings
  HTTP_PROXY: ${HTTP_PROXY:-}
  HTTPS_PROXY: ${HTTPS_PROXY:-}
  NO_PROXY: "localhost,127.0.0.1,sas,cantaloupe,web,nginx,redis,db,.aikon_network"
```

For further troubleshooting, you can check the [Proxy nightmare](#-proxy-nightmare) section.
</details>

---

#### 🌍 `web` container

The `web` container contains the Django application and encapsulates several other processes (gunicorn and celery) managed by `supervisord`.

<details>
<summary><h4>👆Click for details on <code>web</code> container</h4></summary>

```yml
  web:
    build:
      context: ..                     # we build the image from the parent directory of the current one.
      dockerfile: docker/Dockerfile   # we use the Dockerfile located in the `docker` directory (relative to the context)
      args:                           # arguments passed to the Dockerfile (extracted from .env files in the env_file section)
        USERID: ${USERID}             # allow docker/Dockerfile to use `ARG USERID`
        PORT: ${DJANGO_PORT}          # allow docker/Dockerfile to use `ARG PORT`
    volumes:
      - ${DATA_FOLDER}:/data          # bind the $DATA_FOLDER (absolute path on the host machine) to /data inside the container
      - ../app:/home/aikon/app        # the content of app is copied in Dockerfile but with this line, it will be updated if content is altered in the container
    env_file:
      - ../app/config/.env            # load environment variables from the django .env file
      - ./.env                        # load environment variables from the docker/.env file (⚠️ if any variable is defined in both files, the one defined in the second file will be used)
    environment:
      <<: *proxy-settings             # use the proxy settings defined above
    ports:
      - "${DJANGO_PORT}:8000"         # bind the port defined in the .env file to port 8000 inside the container
    depends_on:                       # the web container will be started only after the db and redis containers are started
      - db
      - redis
    networks:
      - aikon_network                 # the container has access to the aikon_network
    restart: unless-stopped           # the container will restart if the machine reboots
```

**`Dockerfile`**: this file is the set of instructions to build the image of the `web` container.

It contains the following steps:

1. **Base image**: the image is based on `ubuntu:22.04`
2. **Variables**: the `USERID` and `PORT` variables are passed as build arguments to the Dockerfile
3. **Install dependencies**: install necessary system and python packages
4. **Copy/Create files**: create necessary directories and copy content of `app/` folder
5. **Expose port**: expose the port on which the application will run
6. **Run `manage.sh`**: collect static files, run migrations
7. **Run `supervisord`**: run the application using `supervisord` (configured in `docker/supervisord.conf`)
</details>

---

#### 🐘 `db` container

The `db` container contains the PostgreSQL database. It is configured to use a volume to persist data.
It uses an official docker image thus do not need complicated configuration.

<details>
<summary><h4>👆Click for details on <code>db</code> container</h4></summary>

```yml
  db:
    image: postgres:14                           # official postgres image (when upgrading, look at #Postgres-version section for instructions)
    command: postgres -p ${DB_PORT:-5432}        # defining this command allows us to use a custom port
    volumes:
      - pgdata:/var/lib/postgresql/data          # bind pgdata volume to /var/lib/postgresql/data inside the container
    env_file:
      - ../app/config/.env                       # to get $POSTGRES_DB, POSTGRES_USER, $POSTGRES_PASSWORD, $DB_PORT
    networks:
      - aikon_network                            # the container has access to the aikon_network
    ports:
      - "${DB_PORT:-5432}:${DB_PORT:-5432}"      # <port_outside_of_container>:<port_inside_of_container> => $DB_PORT or 5432 if not defined
    restart: unless-stopped                      # the container will restart if the machine reboots
    healthcheck:                                 # command that is run to check whether the container runs correctly
      test: [ "CMD-SHELL", "pg_isready -d $${POSTGRES_DB} -U $${POSTGRES_USER} -p $${DB_PORT:-5432}" ]
      interval: 10s
      timeout: 5s
      retries: 5
```
</details>

---

#### 🍪 `redis` container

The `redis` container contains the Redis database, which is used as broker for Celery tasks. Data is persisted in `redisdata` volume.
It uses an official docker image thus do not need complicated configuration.

<details>
<summary><h4>👆Click for details on <code>redis</code> container</h4></summary>

```yml
  redis:
    image: redis:6                                                         # official redis image
    command: redis-server --port ${REDIS_PORT:-6379} --loglevel warning    # defining this command allows us to use a custom port
    volumes:
      - redisdata:/data                                                    # bind redisdata volume to /data inside the container
    env_file:
      - ../app/config/.env                                                 # get $REDIS_PORT and $REDIS_PASSWORD
    networks:
      - aikon_network                                                      # the container has access to the aikon_network
    ports:
      - "${REDIS_PORT:-6379}:${REDIS_PORT:-6379}"                          # <port_outside_of_container>:<port_inside_of_container> => $REDIS_PORT or 6379 if not defined
    restart: unless-stopped                                                # the container will restart if the machine reboots
    healthcheck:                                                           # command that is run to check whether the container runs correctly
      test: [ "CMD", "redis-cli", "-p", "${REDIS_PORT:-6379}", "ping" ]
      interval: 10s
      timeout: 5s
      retries: 5
```
</details>

---

#### 🍈 `cantaloupe` container

The `cantaloupe` container contains the IIIF image server: it serves images to the web application.
The image is built from the `cantaloupe` folder, which contains a Dockerfile and a `cantaloupe.properties` file.

<details>
<summary><h4>👆Click for details on <code>cantaloupe</code> container</h4></summary>

```yml
  cantaloupe:
    build:
      context: ..                                              # The container is built in the front/ directory
      dockerfile: cantaloupe/Dockerfile                        # The Dockerfile is thus located in the front/cantaloupe/ directory
    env_file:
      - ./.env                                                 # Get $CANTALOUPE_PORT
    ports:
      - "${CANTALOUPE_PORT:-8182}:${CANTALOUPE_PORT:-8182}"    # <port_outside_of_container>:<port_inside_of_container> => $CANTALOUPE_PORT or 8182 if not defined
    volumes:
      - ${DATA_FOLDER}:/data                                   # bind the $DATA_FOLDER (path on the host machine) to /data inside the container
    networks:
      - aikon_network                                          # the container has access to the aikon_network
    environment:
      <<: *proxy-settings                                      # use the proxy settings defined above
    user: root                                                 # run the container as root user
```

Cantaloupe is configured using the `cantaloupe.properties` file, which is generated by the `init.sh` script.
The `cantaloupe.properties` tells Cantaloupe 🍈 to use `/data/mediafiles/img` as the root directory for images.
By setting `volumes` to `${DATA_FOLDER}:/data`, Cantaloupe will directly access the images stored in `${DATA_FOLDER}/mediafiles/img` folder on the host machine.

The Cantaloupe `Dockerfile` is the set of instructions to build the image for the `cantaloupe` container.

It contains the following steps:
1. **Base image**: the image is based on `openjdk:11-jdk`
2. **Working directory**: the working directory is set to `/cantaloupe`
3. **Copy files**: the content of `cantaloupe/` folder is copied to the working directory
4. **Start script**: the `start.sh` permissions are updated and then is executed

The command inside the `start.sh` script must be run with sudo or as root user.
It launched the Cantaloupe server with the `cantaloupe.properties` file as argument.
</details>

---

#### ✍️ `sas` container

<details>
<summary><h4>👆Click for details on <code>sas</code> container</h4></summary>

```yml
  sas:
    build:
      context: ..                            # The container is built in the front/ directory
      dockerfile: sas/Dockerfile             # The Dockerfile is thus located in the front/sas/ directory
    env_file:
      - ./.env                               # Get $SAS_PORT
    volumes:
        - ../sas:/sas # data/ already exists inside sas/ folder
        - ${DATA_FOLDER}/sas:/sas/data # to override it with custom, define it afterward
    ports:
      - "${SAS_PORT:-8888}:${SAS_PORT:-8888}"
    networks:
      - aikon_network
    environment:
      <<: *proxy-settings
```
</details>

---

#### 🪟 `nginx` container

<details>
<summary><h4>👆Click for details on <code>nginx</code> container</h4></summary>

```yml
  nginx:
    image: nginx:latest
    env_file:
      - ./.env
      - ../app/config/.env
    ports:
      - "${NGINX_PORT:-8080}:${NGINX_PORT:-8080}"
    environment:
      <<: *proxy-settings
      PROD_URL: ${PROD_URL:-localhost}
      NGINX_PORT: ${NGINX_PORT:-8080}
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ../app/staticfiles:/home/aikon/app/staticfiles:ro
      - ${DATA_FOLDER}:/data:ro
      - /etc/ssl:/etc/ssl:ro
    depends_on:
      - web
      - cantaloupe
      - sas
    networks:
      - aikon_network
    restart: unless-stopped
```
</details>

---

#### 🏋️‍♀️ Volumes and networks

Volumes are used to persist data in between builds and to share data between containers.
Networks are used to allow communication between containers: `aikon_network` is the bridge network that connects all containers together.

<details>
<summary><h4>👆Click for details on <code>volumes</code> and <code>networks</code></h4></summary>

```yml
volumes:
  pgdata:
  redisdata:

networks:
  aikon_network:
    driver: bridge
```
</details>

## 4️⃣ Troubleshooting 🐛

### 🐴 Proxy nightmare

If providing proxy URLs inside `docker/.env` (`HTTP_PROXY` / `HTTPS_PROXY`) wasn't enough to build the application, you may encounter issues such as:
- System packages/pip dependencies not downloading when building containers
- Docker images like `postgres:14` not pulling properly
- Docker containers not starting properly
- Network connectivity issues between containers
- Unable to send email

Try the following solutions:

#### Use IP of the proxy server instead of the hostname

1. If proxy URL is `http://proxy.example.com:3128`
    ```bash
    nslookup proxy.example.com
    # Look for Non-authoritative answer > Address
    ```
2. Use the IP address instead of the hostname in `front/app/config/.env` file
    ```bash
    #HTTP_PROXY=http://proxy.example.com:3128
    HTTP_PROXY=http://123.456.789.012:3128
    #HTTPS_PROXY=http://proxy.example.com:3128
    HTTPS_PROXY=http://123.456.789.012:3128
    ```

#### Configure Docker daemon to use proxy

1. Create/edit `/etc/systemd/system/docker.service.d/http-proxy.conf` and add the following sections:
   ```ini
   [Service]
   Environment="HTTP_PROXY=http://proxy.example.com:3128"
   Environment="HTTPS_PROXY=http://proxy.example.com:3128"
   Environment="NO_PROXY=localhost,127.0.0.1,172.16.0.0/16,172.17.0.0/16,192.168.0.0/16,10.0.0.0/8"
   ```
2. Create/edit `/etc/docker/daemon.json` and add
    ```json
   {
       "proxies": {
           "http-proxy": "http://proxy.enpc.fr:3128",
           "https-proxy": "http://proxy.enpc.fr:3128",
           "no-proxy": "localhost,127.0.0.1,172.16.0.0/16,172.17.0.0/16,192.168.0.0/16,10.0.0.0/8"
       },
       "dns": ["8.8.8.8", "8.8.4.4"],
       "registry-mirrors": ["https://registry.docker-cn.com"]
   }
   ```
3. Restart Docker service
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart docker
   ```

#### Configure proxy in Dockerfiles

In `docker/Dockerfile`, add these lines after the `FROM` statement:
```dockerfile
ENV http_proxy=http://123.456.789.012:3128
ENV https_proxy=http://123.456.789.012:3128
ENV no_proxy=localhost,127.0.0.1,.aikon_network
ENV HTTP_PROXY=http://123.456.789.012:3128
ENV HTTPS_PROXY=http://123.456.789.012:3128
ENV NO_PROXY=localhost,127.0.0.1,.aikon_network

# Configure apt proxy
RUN echo 'Acquire::http::Proxy "http://123.456.789.012:3128";' > /etc/apt/apt.conf.d/proxy.conf && \
    echo 'Acquire::https::Proxy "http://123.456.789.012:3128";' >> /etc/apt/apt.conf.d/proxy.conf && \
    echo 'Acquire::CompressionTypes::Order:: "gz";' > /etc/apt/apt.conf.d/99disable-compressors && \
    echo 'APT::Get::AllowUnauthenticated "true";' >> /etc/apt/apt.conf.d/99disable-compressors
```

Inside `sas/Dockerfile`, add Maven proxy configuration:
```dockerfile
RUN mkdir -p /root/.m2 && \
    echo '<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" \
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" \
       xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd"> \
       <proxies> \
           <proxy> \
               <id>proxy</id> \
               <active>true</active> \
               <protocol>http</protocol> \
               <host>123.456.789.012</host> \
               <port>3128</port> \
           </proxy> \
       </proxies> \
    </settings>' > /root/.m2/settings.xml
```

Note: additional configurations were added to `front/sas/src/main/java/uk/org/llgc/annotation/store/StoreConfig.java`
to handle proxy automatically.

#### Manual image pull

```bash
docker pull ubuntu:22.04
docker pull postgres:14
docker pull redis:6
docker pull nginx:latest
```

After applying any of these solutions, rebuild your containers:
```bash
bash docker.sh build
```

#### Configure `extra_hosts`

If some external service as an SMTP server is unreachable from the container, it is possible to map its address directly to its IP.
```bash
# get IP of Gmail SMTP servers
nslookup smtp.gmail.com

> Non-authoritative answer:
> Name: smtp.gmail.com
> Address: 74.125.206.109 # Use this IP
> ...
```

Update `docker-compose.yml` to to include `extra_hosts`
```yml
services:
  web:
    # ... existing configuration ...
    environment:
      ...
    extra_hosts:
      - "smtp.gmail.com:142.250.191.108"
```

Restart the container with `bash docker.sh restart <container_name>`

### 🐘 Postgres version mismatch

> ⚠️ **WARNING**: This section needs improvement and is not fully tested, proceed with caution and edit if you find issues.

This section addresses issues when your existing PostgreSQL data was created with a different version than the one specified in `docker-compose.yml`.
If you encounter errors like:
- Django container fails to start with database version errors
- Error messages mentioning PostgreSQL version incompatibility
- Database service health checks failing

#### Create backup of existing data

1. Stop all services
    ```bash
    cd aikon/front/docker
    bash docker.sh stop
    ```
2. Backup your existing database data and copy backup file path:
    ```bash
   bash docker/backup/backup_data.sh
   BACKUP_FILE="path/to/backup_file"
   ```
3. Remove old PostgreSQL data
    ```bash
    docker volume rm docker_pgdata
    ```
4. Restore data from dump
    ```bash
    DB_CONTAINER=$(docker compose ps -q db)
    source "../app/config/.env"

    docker exec -i -e PGPASSWORD="$POSTGRES_PASSWORD" "$DB_CONTAINER" \
        psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
        < "$BACKUP_FILE"
    # docker exec -i front_db_1 pg_restore -U $DB_USER -d $DB_NAME < $BACKUP_FILE
    ```
5. Verify restoration
    ```bash
    docker exec -e PGPASSWORD="$POSTGRES_PASSWORD" \
        "$DB_CONTAINER" psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "\dt"

    docker exec docker-web-1 /home/aikon/venv/bin/python /home/aikon/app/manage.py migrate
    docker logs docker-web-1
    docker logs docker-db-1

    # If successful, rebuild search indices
    curl -i localhost:${NGINX_PORT}/search/json-generation
    ```

### 💢 Redis

#### `failed to bind port 0.0.0.0:6379/tcp [...] address already in use`

- **Diagnostic**: an instance of Redis is already running on the host machine

- **Test**: run the following command to see if it is the cas
    - `redis-cli ping`. if it returns `PONG`, then Redis is still running and needs to be killed
    - `sudo lsof -i -P -n | grep <redis_port>` to see if the port is still in use

- **Fix**:
    ```bash
    sudo systemctl stop redis
    ```
