# Deploy AIKON using Docker 🐳

## Table of contents

> 1. Pre-requisites
> 2. Build
> 3. `docker-compose` content
> 4. Troubleshooting

## Pre-requisites 🧑‍💻
When deploying AIKON for the first time, you will need to set up the environment and build the application. 
This guide will walk you through the necessary steps.

### System requirements
Install is recommended on a machine with Ubuntu >= 22.04 LTS with root access.

You have installed the following packages:
- [Docker](https://docs.docker.com/engine/install/ubuntu/)
- [Python == 3.10](https://tutorpython.com/install-python-3-10-on-ubuntu-22-04)
- [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [Nginx](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-22-04)

### Configure user

It is preferable to create a specific user for the application.
```bash
DOCKER_USER=<app-username>

sudo useradd -m $DOCKER_USER # Create user
sudo passwd $DOCKER_USER # Set password
sudo usermod -aG sudo $DOCKER_USER # Add user to sudo group
sudo -iu $DOCKER_USER # Connect as docker user
```

Add the user to the docker group to allow it to run docker commands without sudo:
```bash
sudo usermod -aG docker $USER # add user to docker group
su - ${USER} # Reload session for the action to take effect
id -u ${USER} # Get uid of user (to be used in docker/.env)
```

### SSL certificate

Choose a domain name for your server. You can use a subdomain of an existing domain or register a new one.

**Server directly exposed**
To ensure secure communication, you need to [obtain an SSL certificate for your domain](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-20-04).
Save the SSL key and SSL certification inside `/etc/ssl/`, for instance:

```
echo "<your_ssl_key>" >> /etc/ssl/private/<your_domaine_name>.key
echo "<your_ssl_cert>" >> /etc/ssl/certs/<your_domaine_name>.<pem/cer>
```

**Reverse proxy**
You can also use a reverse-proxy configuration, where the server is not directly exposed to the internet, thus do not need an SSL certificate.

### Git initialization

In order to clone the repository, you need to configure the SSH access to GitHub:

- Generate key with `ssh-keygen -t ed25519`
- Display public key `cat ~/.ssh/id_ed25519.pub` and copy its content
- [Add SSH key](https://github.com/settings/ssh/new) to your GitHub account
- Clone the repository `git clone git@github.com:Aikon-platform/aikon.git`

## Build ⚒️

### Docker

To build the application, you can run the following script:

```bash
cd aikon/front/docker
bash docker.sh build
```

At each build, the script will execute the `init.sh` script that will (*if not already the case*):

- Help you define the environment variables of `front/app/config/.env` and `front/docker/.env`
- Generate the `cantaloupe.properties` file based on your environment variables
- Create the log files with correct permissions
- Create the persistent storage directories for the application (`$DATA_DIR/mediafiles`, `$DATA_DIR/sas`) with correct permissions
- Generate `nginx.conf` file based on your environment variables

Once build, you can check that the containers (`docker-web-1`, `docker-nginx-1`, `docker-db-1`, `docker-sas-1`, `docker-cantaloupe-1`, `docker-redis-1`) 
are correctly created and launched with the following commands:

```bash
# check logs of each container
docker logs $CONTAINER_NAME

# check that app is responded to HTTP requests
curl -i localhost:$NGINX_PORT/test
```

### Post-build

Once built, few commands might be useful to complete setup of the application:
```bash
# collect django static files inside web container
docker exec docker-web-1 /home/aikon/venv/bin/python /home/aikon/app/manage.py collectstatic --noinput

# create django migrations
docker exec docker-web-1 /home/aikon/venv/bin/python /home/aikon/app/manage.py makemigrations
# run django migrations
docker exec docker-web-1 /home/aikon/venv/bin/python /home/aikon/app/manage.py migrate

# generate json indexation of witnesses
curl -i localhost:$NGINX_PORT/search/json-generation
```

### Serve

Several options are available to serve the application, including configuring Nginx directly on the host machine 
to act as a reverse proxy, utilizing a separate dedicated Nginx container for proxying, or adapting the application's 
existing internal Nginx container to handle external traffic directly.

This documentation will focus on the first option, i.e. using nginx installed on host machine.
In order to serve the application to the world wide web, you will need an extra configuration file to handle 
SSL termination and proxying external HTTPS requests to the port used by the nginx container (`NGINX_PORT` in environment variables).

The `init.sh` script should already have created the config file for you 🥳: `cat nginx_external.conf`. To enable it: 

```bash
# copy configuration file to nginx sites-available
sudo cp nginx_external.conf /etc/nginx/sites-available/aikon
# create symbolic link to sites-enabled
sudo ln -s /etc/nginx/sites-available/aikon /etc/nginx/sites-enabled/
# restart nginx
sudo systemctl restart nginx
```

The docker nginx (`docker/nginx.conf`) orchestrates the internal traffic between the containers, 
while the host nginx (`docker/nginx_external.conf`) handles the external traffic. 
Other configurations are generated by default: 
- `docker/nginx_reverse_proxy.conf`: if your host is itself behind a reverse proxy
- `docker/nginx_ssl.conf`: to handle external traffic directly with docker nginx container

## `docker-compose` content 📦

### Proxies, volumes and network
```yml
x-proxy-settings: &proxy-settings
  HTTP_PROXY: ${HTTP_PROXY:-}
  HTTPS_PROXY: ${HTTPS_PROXY:-}
  NO_PROXY: "localhost,127.0.0.1,sas,cantaloupe,web,nginx,redis,db,.aikon_network"

...

volumes:
  pgdata:
  redisdata:

networks:
  aikon_network:
    driver: bridge
```

### `web` container
```yml
  web:
    build:
      context: ..                     # we build the image from the parent directory of the current one.
      dockerfile: docker/Dockerfile   # we use the Dockerfile located in the `docker` directory (relative to the context)
      args:                           # arguments passed to the Dockerfile (extracted from .env files in the env_file section)
        USERID: ${USERID}
        PORT: ${DJANGO_PORT}
    volumes:                         # 
      - ${DATA_FOLDER}:/data         # bind the $DATA_FOLDER (absolute path on the host machine) to /data inside the container
      - ../app:/home/aikon/app
    env_file:
      - ../app/config/.env
      - ./.env
    environment:
      <<: *proxy-settings
    ports:
      - "${DJANGO_PORT}:8000"
    depends_on:
      - db
      - redis
    networks:
      - aikon_network
    restart: unless-stopped
```

### `db` container
```yml
  db:
    image: postgres:14
    command: postgres -p ${DB_PORT:-5432}
    volumes:
      - pgdata:/var/lib/postgresql/data
    env_file:
      - ../app/config/.env
    networks:
      - aikon_network
    ports:
      - "${DB_PORT:-5432}:${DB_PORT:-5432}"
    restart: unless-stopped
    healthcheck:
      test: [ "CMD-SHELL", "pg_isready -d $${POSTGRES_DB} -U $${POSTGRES_USER} -p $${DB_PORT:-5432}" ]
      interval: 10s
      timeout: 5s
      retries: 5
```

### `redis` container
```yml
  redis:
    image: redis:6
    command: redis-server --port ${REDIS_PORT:-6379} --loglevel warning
    volumes:
      - redisdata:/data
    env_file:
      - ../app/config/.env
    networks:
      - aikon_network
    ports:
      - "${REDIS_PORT:-6379}:${REDIS_PORT:-6379}"
    restart: unless-stopped
    healthcheck:
      test: [ "CMD", "redis-cli", "-p", "${REDIS_PORT:-6379}", "ping" ]
      interval: 10s
      timeout: 5s
      retries: 5
```

### `cantaloupe` container
```yml
  cantaloupe:
    build:
      context: ..
      dockerfile: cantaloupe/Dockerfile
    env_file:
      - ./.env
    ports:
      - "${CANTALOUPE_PORT:-8182}:${CANTALOUPE_PORT:-8182}"
    volumes:
      - ${DATA_FOLDER}:/data
    networks:
      - aikon_network
    environment:
      <<: *proxy-settings
    user: root
```

### `sas` container
```yml
  sas:
    build:
      context: ..
      dockerfile: sas/Dockerfile
    env_file:
      - ./.env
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

### `nginx` container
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

- fichiers d'environnement
- docker-compose : les valeurs s'overrident si elles sont définies apres, parler des différentes images avec ce à quoi corespondent les trucs
- proxies

DONNÉES
- mediafiles : interne / externe
- sas : interne / externe
- comment faire un backup / mettre une crontab

- commandes utiles : log, exec,
- trouble shoot : cas de migration sur différentes version de postgres
