# 3️⃣ `docker` setup 📦

## Tips & backup

### Free up space

Docker uses A LOT of disk space. Clean up things once in a while.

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

---

## `docker-compose.yml`: description of our Docker setup

Good to know:
- all paths provided in `docker-compose.yml` are **relative to the directory where the file is located**, (`aikon/frot/docker/`).
- **when several values are defined for a directive** (e.g. `volumes`, `env_file`) and some enter in conflict, the last one defined will be used.

---

### 🛤️ Proxies: `x-proxy-setting`

In many cases, this section will be useless, but **if your organization uses a proxy,
this is very critical for your application to work**. Docker requests to internet will be proxied using the proxy server, but internal requests (localhost and requests between containers) will not be proxied.

```yml
x-proxy-settings: &proxy-settings
  HTTP_PROXY: ${HTTP_PROXY:-}
  HTTPS_PROXY: ${HTTPS_PROXY:-}
  NO_PROXY: "localhost,127.0.0.1,sas,cantaloupe,web,nginx,redis,db,.aikon_network"
```

For further troubleshooting, you can check the [Proxy nightmare](#-proxy-nightmare) section.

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
