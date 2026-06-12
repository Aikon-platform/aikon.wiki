# 🐳 Deploy AIKON using Docker

## Table of contents

> 1. [Machine setup](#1%EF%B8%8F⃣-machine-setup-)
> 2. [Deploy](#2%EF%B8%8F⃣-deploy-)
> 3. [`docker` setup](#3%EF%B8%8F⃣-docker-setup-)
> 4. [Troubleshooting](#4%EF%B8%8F⃣-troubleshooting-)

See also: [branch management and workflow](https://github.com/Aikon-platform/aikon/wiki/Branch-Workflow)

## 1️⃣ Machine setup 💻
When deploying AIKON for the first time, you will need to set up the environment and build the application. 
Unfold the following section to display the guide that will walk you through the necessary steps.

<details>
<summary><h4>👆Click to see pre-requisites</h4></summary>

### 📑 System requirements
Install is recommended on a machine with Ubuntu >= 20.04 LTS with root access.

You have installed the following packages:
- [Docker](https://docs.docker.com/engine/install/ubuntu/)
- [Python == 3.10](https://tutorpython.com/install-python-3-10-on-ubuntu-22-04)
- [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [Nginx](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-22-04)

### 👤 Configure user

Add the user to the docker group to allow it to run docker commands without sudo:
```bash
sudo usermod -aG docker $USER # add user to docker group
su - ${USER} # Reload session for the action to take effect
id -u ${USER} # Get uid of user

# Try to launch a docker command
docker ps
# If it fails (permission denied ...)
sudo chmod 666 /var/run/docker.sock
```

Make note of user uid – you'll need to provide it in `docker/.env` (`USERID`) later.

### 🔐 SSL certificate

To access the application, you need a domain name. This domain must be accessible through HTTPS.

You can face three options:
1. **Server directly exposed**: the nginx service on the host machine receives direct requests from the internet (use [`nginx_external.conf`](https://github.com/Aikon-platform/aikon/blob/main/front/docker/nginx_external.conf.template))
2. **Reverse proxy**: the nginx service on the host machine is itself behind another reverse proxy, SSL termination happens at the upstream proxy (use [`nginx_reverse_proxy.conf`](https://github.com/Aikon-platform/aikon/blob/main/front/docker/nginx_reverse_proxy.conf.template))
3. **Docker handles everything**: no nginx service on the host machine, the nginx container receives requests from the internet (use [`nginx_ssl.conf`](https://github.com/Aikon-platform/aikon/blob/main/front/docker/nginx_ssl.conf.template))

Contact your system administrator to determine which option applies to your environment.

If you choose direct server exposure, you'll need [to obtain an SSL certificate for your domain](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-20-04).
After obtaining your certificate, save the SSL key and certificate files to appropriate locations:

```bash
sudo cp <your_ssl_certificate_key>.key /etc/ssl/private/
sudo cp <your_ssl_certificate_fullchain>.pem /etc/ssl/certs/
sudo chmod 600 /etc/ssl/private/<your_ssl_certificate_key>.key
sudo chown root:root /etc/ssl/private/<your_ssl_certificate_key>.key
```

Make note of these file paths – you'll need to reference them in your environment variables later (`SSL_KEY` / `SSL_CERTIFICATE`)

Using `nginx_external.conf` generated at first build, you will later finish configuring the web server on the host machine : 
see [Serve section](#-serve) fur further instructions.

### 🐱 Git initialization

In order to clone the repository, you need to configure the SSH access to GitHub:

- Generate key with `ssh-keygen -t ed25519`
- Display public key `cat ~/.ssh/id_ed25519.pub` and copy its content
- [Add SSH key](https://github.com/settings/ssh/new) to your GitHub account
- Clone the repository `git clone git@github.com:Aikon-platform/aikon.git`

### 🏹 External services

**Geonames**: Create a [Geonames](https://www.geonames.org/login) account and activate it.

**Email**: See [Email documentation](../Email-Setup.md) for detailed instructions.
</details>

## 2️⃣ Deploy 🚀

> ✅ Once everything is set up, only [***the Deploy section***](#-deploy) is relevant for deploying the application.

<details>
  <summary><h3>🎣 Click to see instructions for code update</h3></summary>

Before updating your application code, follow these steps to ensure a smooth update process:

<h4>Check code difference</h4>

> #### TLDR;
> ```bash
> # Preview incoming changes
> gdiff
> 
> # Backup code / data / files
> bash backup.sh
> 
> # Update code
> git pull
> ```

To easily view changes between your local code and the remote repository before pulling, you can add the following 
alias to your `~/.bashrc` file by running the command below:

```bash
cat << 'EOF' >> ~/.bashrc && source ~/.bashrc
function git_branch() {
    if [ -d .git ] || git rev-parse --git-dir > /dev/null 2>&1; then
        local branch_name=$(git branch 2>/dev/null | grep '^*' | colrm 1 2)

        if [ -n "$branch_name" ]; then
            echo "$branch_name"
        fi
    fi
}

alias gdiff='git fetch && git diff $(git_branch) origin/$(git_branch) -- ":(exclude)**/static/svelte/**"'
EOF
```

After adding this, you can run `gdiff` in your project directory to preview incoming changes.

<h4>Create a backup branch</h4>

If the changes look reasonable, create a backup branch of your current production code:

```bash
# Replace <your_prod_branch> with the name of your actual branch name
PROD_BRANCH=<your_prod_branch_name>

# delete the legacy branch if it already exists
git branch -d "${PROD_BRANCH}_legacy"

# create a new branch with the current code
git switch -c "${PROD_BRANCH}_legacy"

# push the backup branch to the remote repository
git push -u origin "${PROD_BRANCH}_legacy"

# Switch back to main branch
git switch $PROD_BRANCH
```

This can be achieved using `bash backup/backup_code.sh` before pulling the latest changes:

```bash
git pull
```

<h4>Backup your data</h4>

You can also back up your data (database, mediafiles and annotations): see [Data backup section]() for further instructions.

> **Note**: The code changes won't take effect until you rebuild your Docker containers

</details>

### ⚒️ Build

To update the application, you can run the following script:

```bash
cd aikon/front/docker
bash docker.sh build
```

Many actions can be performed using the `docker.sh` script:

```bash
bash docker.sh {start|stop|restart|update|build|log} ?[container_name]
# if a container_name is provided, only this container will be started/stopped/restarted/...
```

### 🔨 Pre-build

At each build, the `docker.sh` script will first execute the `init.sh` script

<details>
<summary><h4>👆Click for details on <code>init.sh</code> script</h4></summary>

The `init.sh` script will (if not already the case):
1. Help you define the environment variables of `front/app/config/.env` (default variable values should be fine)
   - `PROD_URL`: domain name of your application (no `https://`)
   - `EMAIL_HOST` / `EMAIL_PORT` / `EMAIL_HOST_USER` / `EMAIL_HOST_PASSWORD`: [Email documentation](../Email-Setup.md)
   - `GEONAMES_USER`: username for geonames created earlier
   - `HTTP_PROXY` / `HTTPS_PROXY`: proxy settings (see [Proxies](#-proxies) for more details)
2. Then generate `front/docker/.env`
   - `USERID`: user id from [earlier](#-configure-user)
   - `DATA_FOLDER`: folder on the host machine where the `web` container will store the media files – it will be created later on by the script
   - `SSL_KEY` / `SSL_CERTIFICATE`: SSL key and certificate paths from [earlier](#-ssl-certificate)
3. Generate the `cantaloupe.properties` file based on your environment variables
4. Create the log files with correct permissions
5. Create the persistent storage folders with correct permissions: the directory will be mounted as volumes inside the containers
   - `$DATA_FOLDER/mediafiles` => corresponding to `/data/mediafiles` inside the `web` container
   - `$DATA_FOLDER/sas` => corresponding to `/sas/data` inside the `sas` container
6. Generate various `nginx` configuration files based on your environment variables
</details>

Once build, you can check that the containers (`docker-web-1`, `docker-nginx-1`, `docker-db-1`, `docker-sas-1`, `docker-cantaloupe-1`, `docker-redis-1`) 
are correctly created and launched with the following commands:

```bash
# check logs of each container
docker logs $CONTAINER_NAME

# check that app is responded to HTTP requests
curl -i localhost:$NGINX_PORT/test
```

### 🔧 Post-build

#### Automated steps

Before running the Django app, `manage.sh` finishes the setup by running some automated Django commands:

1. `collectstatic` collects all static files in the web container
2. `makemigrations` generates the necessary database migrations
3. `migrate` runs those migrations
4. `createsuperuser` creates a default superuser based on your env variables:
    - username is `POSTGRES_USER`
    - password is `POSTGRES_PASSWORD`
    - email adress is `EMAIL_HOST_USER`

#### Manual steps

Here is an index of all the useful commands to complete setup of the application:

1. Manually execute command to collect static files and run migrations (normally done automatically in `Dockerfile` with `manage.sh`):
    ```bash
    # collect django static files inside web container
    docker exec docker-web-1 /home/aikon/.venv/bin/python /home/aikon/app/manage.py collectstatic --noinput
    
    # create django migrations
    docker exec docker-web-1 /home/aikon/.venv/bin/python /home/aikon/app/manage.py makemigrations
    # simulate what would happen if you run django migrations
    docker exec docker-web-1 /home/aikon/.venv/bin/python /home/aikon/app/manage.py migrate --plan
    # run django migrations
    docker exec docker-web-1 /home/aikon/.venv/bin/python /home/aikon/app/manage.py migrate
   
    # reindex images of specific witness / digitization / all witnesses
    docker exec docker-web-1 /home/aikon/.venv/bin/python /home/aikon/app/manage.py reconvert_digitization -w <witness_id>
    docker exec docker-web-1 /home/aikon/.venv/bin/python /home/aikon/app/manage.py reconvert_digitization -d <digitization_id>
    docker exec docker-web-1 /home/aikon/.venv/bin/python /home/aikon/app/manage.py reconvert_digitization -a
    ```
2. Reindex the `json` property of searchable records for the database 
    ```bash
    # generate json indexation of witnesses
    curl -i localhost:$NGINX_PORT/search/json-generation
    ```
3. Execute custom commands (defined in `front/app/webapp/management/commands/`):
    ```bash
    # clear cache (notably for similar pairs retrieval)
    docker exec docker-web-1 /home/aikon/venv/bin/python /home/aikon/app/manage.py clear_cache
    
    # relaunch the process of digitization conversion (e.g. when a pdf wasn't correctly turn into jpg)
    docker exec docker-web-1 /home/aikon/venv/bin/python /home/aikon/app/manage.py reconvert_digitization
    
    # make sure regions pairs do not contain duplicates, incorrect image names or swapped regions ids
    docker exec docker-web-1 /home/aikon/venv/bin/python /home/aikon/app/manage.py clean_regionpairs
    ```
4. Access inside Django app container
    ```
    # inside aikon/ directory
    docker exec -it docker-web-1 bash

    # open Django interactive shell
    /home/aikon/venv/bin/python /home/aikon/app/manage.py shell
    ```

### 📮 Serve

Even though we have a nginx service inside among the containers, we need to configure the external nginx service 
on the host machine to handle external requests.

<details>
<summary><h4>👆Click for instructions on nginx configuration</h4></summary>

Several options are available to serve the application, including configuring Nginx directly on the host machine 
to act as a reverse proxy, utilizing a separate dedicated Nginx container for proxying, or adapting the application's 
existing internal Nginx container to handle external traffic directly.

This documentation will focus on the first option, i.e. using nginx installed on host machine.
In order to serve the application to the World Wide Web 🌐, you will need an extra configuration file to handle 
SSL termination and proxying external HTTPS requests to the port used by the nginx container (`NGINX_PORT` in environment variables).

The `init.sh` script should already have created the config file for you 🥳: `cat nginx_external.conf`. To enable it: 

```bash
# copy configuration file to nginx sites-available
sudo cp nginx_external.conf /etc/nginx/sites-available/aikon
# create symbolic link to sites-enabled
sudo ln -s /etc/nginx/sites-available/aikon /etc/nginx/sites-enabled/
# test nginx configuration is correct
sudo nginx -t
# 🔄 restart nginx (run this command each time you modify the external nginx config file)
sudo systemctl reload nginx
```

The docker nginx (`docker/nginx.conf`) orchestrates the internal traffic between the containers, 
while the host nginx (`docker/nginx_external.conf`) handles the external traffic. 
Other configurations are generated by default: 
- `docker/nginx_reverse_proxy.conf`: if your host is itself behind a reverse proxy
- `docker/nginx_ssl.conf`: to handle external traffic directly with docker nginx container
</details>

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
