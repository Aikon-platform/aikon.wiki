# 3️⃣ `docker` and `docker-compose` structure 📦

Our Docker setup is defined in `aikon/front/docker/docker-compose.yml`.

Good to know:
- all paths provided in `compose.yml` are **relative to the directory where the file is located**, (`aikon/front/docker/`).
- **when several values are defined for a directive** (e.g. `volumes`, `env_file`) and some enter in conflict, the last one defined will be used.

---

## Docker structure

### Basic structure

**See the `docker/` folder's tree [here](](./Docker-2-Deploy.md))**.

We have:
- `compose.yml`, a base Docker setup used in all configs
- `compose.(local|dev|prod).yml`, specific configs for different builds.

### How Docker knows which build to make 

In `install.py`(see [previous step](./Docker-2-Deploy.md)), **the `--mode` argument** is used to set specific env variables for the proper builds. 

`COMPOSE_FILE` points to the compose files to use. In production, we have:

```bash
COMPOSE_FILE=compose.yml:compose.prod.yml
```

`COMPOSE_PROFILES` is used to select different profiles, allowing to optionnally build some containers. In our case, we have 1 profile: `front`, in which case the Django will be dockerized instead of running on the host. So, in production:

```bash
COMPOSE_PROFILES=front
```

---

## 🛤️ Proxies: `x-proxy`

In many cases, this section will be useless, but **if your organization uses a proxy,
this is very critical for your application to work**. Docker requests to internet will be proxied using the proxy server, but internal requests (localhost and requests between containers) will not be proxied.

```yml
x-proxy: &proxy
  HTTP_PROXY: ${HTTP_PROXY:-}
  HTTPS_PROXY: ${HTTPS_PROXY:-}
  NO_PROXY: localhost,127.0.0.1,web,nginx,db,redis,mongo,cantaloupe,aiiinotate,mirador
```

For further troubleshooting, you can check the `Proxy nightmare` section in [Troubleshooting](https://github.com/Aikon-platform/aikon/wiki/Docker-4-Troubleshooting).

---

## Production host binding: `x-prod-hosts`

In [`compose.prod.yml`](https://github.com/Aikon-platform/aikon/blob/main/docker/compose.prod.yml), we add bindings to `host-gateway`. `host-gateway` corresponds to the IP of the host machine Docker runs on.  This allows **HTTP queries from a Docker container on the host machine**.

```yml
x-prod-hosts: &prod-hosts
  extra_hosts:
    - "host.docker.internal:host-gateway"
    # Fixes container-to-app failures: maps ${PROD_URL} to the host gateway
    # so requests reach the host nginx directly, bypassing public DNS.
    - "${PROD_URL}:host-gateway"
``

---

## 🌍 `web` container

The `web` container contains the Django application and encapsulates several other processes (gunicorn and celery) managed by `supervisord`.

```yml
  web:
    profiles: [front]                           # `web` will only be built if `CONMPOSE_PROFILES=front`
    build:
      context: ../front
      dockerfile: ../docker/web/Dockerfile
      additional_contexts:
        conf: ./web
      args:
        USERID: ${USERID}
    env_file: ../front/app/config/.env           # load environment variables from the django .env file
    volumes:
      - ${DATA_FOLDER}:/data                     # bind the $DATA_FOLDER (absolute path on the host machine) to /data inside the container
      - staticfiles:/home/aikon/app/staticfiles  # same with staticfiles
    depends_on:                                  # dependencies on other services
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
      aiiinotate:
        condition: service_started
      mirador:
        condition: service_started
    networks: [aikon]                           # this service is connected to the other services through a docker network
    environment:                                # use the proxy settings defined above
      <<: *proxy
    restart: unless-stopped
```

[**`Dockerfile`**](https://github.com/Aikon-platform/aikon/tree/main/docker/web/Dockerfile): this file is the set of instructions to build the image of the `web` container. It contains the following steps:

1. **Compile Svelte code**
2. **Base image**: the image is based on `ubuntu:22.04`
3. **Set variables**: the `USERID` and `PORT` variables are passed as build arguments to the Dockerfile
4. **Install dependencies**: install necessary system packages
5. **Copy/Create files and set permissions**: create necessary directories and copy content of `app/` folder
6. **Install Python deps**
7. **Expose port**: expose the port on which the application will run
8. **Run**: the `RUN` commands contains
    - `manage.sh: the final configs that require other containers to run
    - `supervisord`: run the application using `supervisord` (configured in `docker/supervisord.conf`)

---

## 🐘 `db` container

The `db` container contains the PostgreSQL database. It is configured to use a volume to persist data.
It uses an official docker image so configuration is easy.

```yml
  db:
    image: postgres:14                           # official postgres image (when upgrading, look at volumes:
      - pgdata:/var/lib/postgresql/data          # bind pgdata volume to /var/lib/postgresql/data inside the container
    env_file: .env                               # to get $POSTGRES_DB, POSTGRES_USER, $POSTGRES_PASSWORD, $DB_PORT
    networks: [aikon_network]                    # the container has access to the network
    healthcheck:                                 # command that is run to check whether the container runs correctly
      test: [ "CMD-SHELL", "pg_isready -d $${POSTGRES_DB} -U $${POSTGRES_USER}" ]
      interval: 10s
      timeout: 5s
      retries: 5
```

---

## 🍈 `cantaloupe` container

The `cantaloupe` container contains the IIIF image server: it serves images to the web application.
The image is built from the `cantaloupe` folder, which contains a Dockerfile and a `cantaloupe.properties` file.

```yml
  cantaloupe:
    build:
      context: ../front                                        # The container is built in the front/ directory
      dockerfile: cantaloupe/Dockerfile                        # The Dockerfile is thus located in the front/cantaloupe/ directory
    env_file: ../front/cantaloupe/.env                         # Get $CANTALOUPE_PORT
    ports:
      - "${CANTALOUPE_PORT:-8182}:${CANTALOUPE_PORT:-8182}"    # <port_outside_of_container>:<port_inside_of_container> => $CANTALOUPE_PORT or 8182 if not defined
    volumes:
      - ${DATA_FOLDER}:/data                                   # bind the $DATA_FOLDER (path on the host machine) to /data inside the container
    networks: [aikon]                                          # the container has access to the aikon_network
    environment:
      <<: *proxy                                               # use the proxy settings defined above
    user: root                                                 # run the container as root user
    restart: unless-stopped
```

Cantaloupe is configured using the `cantaloupe.properties` file, which is generated by the `generate_env.py` script.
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

---

## 👀 `mirador` container

Mirador 4 is used to visualize IIIF manifests, view them, and view, create, modify and delete IIIF annotations. Those annotations are stored in an `aiiinotate` instance.

```yml
  mirador:
    build:
      context: ../front
      dockerfile: annotations/Dockerfile-mirador  # we create a Mirador Dockerfile ourselvers. It bundles together Mirador 4 and the Mirador-Annotation-Editor plugin.
      args:
        PORT: ${MIRADOR_PORT}                     # port Mirador works on
        ENV_PATH: ../app/config/.env              # our config file
    env_file: .env
    depends_on:
      - aiiinotate                                # is dependent on aiiinotate to store annos
    ports:
      - "${MIRADOR_PORT}:${MIRADOR_PORT}"         # external and internal Docker ports are the same.
    networks: [aikon]
    environment:
      <<: *proxy
    restart: unless-stopped
```

The [`Dockerfile-mirador`](https://github.com/Aikon-platform/aikon/blob/main/front/annotations/Dockerfile-mirador) contains the following steps:

1. **Pull a NodeJS image**
2. **Setup environment** (read arguments, copy .env file ocally)
3. **Pull system packages**
4. **Setup your NPM project** (create it and install packages, mostly Mirador and Mirador-annotation-editor)
5. **Chmod run script** so that is can be executed
6. **Run**: this will serve an HTML file with JS that bundles together a Mirador instance with MAE connected to the Dockerized aiiinotate instance.

---

## 🖼️ `aiiinotate` container

aiiinotate is a IIIF annotation server used to store results of Region extractions as IIIF annotations. It relies on the `mongo` container.

```yml
  aiiinotate:
    build:
      context: ../front
      dockerfile: annotations/Dockerfile-aiiinotate
      args:
        PORT: ${AIIINOTATE_PORT}
        ENV_PATH: app/config/.env
    # runtime env wins over the .env baked at build time (dotenvx does not
    # override variables already present in the environment)
    env_file: .env
    depends_on:
      mongo:
        condition: service_healthy
    networks: [aikon]
    environment:
      <<: *proxy
    restart: unless-stopped
  ```

The [`Dockerfile-aiiinotate`](https://github.com/Aikon-platform/aikon/blob/main/front/annotations/Dockerfile-aiiinotate) runs the following steps:

1. **Pull a NodeJS image**
2. **Setup environment** (read arguments, copy .env file ocally)
3. **Pull system packages**
4. **Setup your NPM project** (create it and install aiiinotate in int)
5. **Expose port**
6. **Run**: create the daabase and start the aiiinotate instance

---

## 🧠 `mongo` container

MongoDB is `aiiinotate`'s database backend. It stores IIIF annotations.
It uses an official docker image so configuration is easy.

```yml

  mongo:
    image: mongo:8
    volumes:
      - mongodata:/data/db
    networks: [aikon]
    environment:
      <<: *proxy
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
      interval: 10s
      timeout: 5s
      retries: 5
```

---

## 🍪 `redis` container

The `redis` container contains the Redis database, which is used as broker for Celery tasks. Data is persisted in `redisdata` volume.
It uses an official docker image so configuration is easy. Note that Redis passwords are not supported.

```yml
  redis:

    image: redis:6
    command: redis-server --loglevel warning
    volumes:
      - redisdata:/data
    networks: [aikon]
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
```

---

## ⛓️ `nginx` container

```yml
  nginx:
    profiles: [front]
    image: nginx:latest
    env_file: .env
    ports:
      - "${NGINX_PORT}:80"
    volumes:
      - ./web/nginx.conf.template:/etc/nginx/templates/default.conf.template:ro
      - staticfiles:/staticfiles:ro
      - ${DATA_FOLDER}:/data:ro
    depends_on:
      - web
      - cantaloupe
      - mirador
      - aiiinotate
    networks: [aikon]
    environment:
      <<: *proxy
    restart: unless-stopped
```
</details>


---

## 🏋️‍♀️ Volumes and networks

Volumes are used to persist data in between builds and to share data between containers.
Networks are used to allow communication between containers: `aikon` is the bridge network that connects all containers together.

```yml
volumes:
  pgdata:
  redisdata:
  mongodata:
  staticfiles:

networks:
  aikon:
    driver: bridge
```
