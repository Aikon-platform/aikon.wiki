# 🐳 Deploy AIKON using Docker

## Table of contents

> 1. [Machine setup](#-machine-setup)
> 2. [Deploy](#-deploy)
> 3. [`docker` setup](#-docker-setup)
> 4. [Troubleshooting](#-troubleshooting)

## ‍💻 Machine setup
When deploying AIKON for the first time, you will need to set up the environment and build the application. 
Unfold the following section to display the guide that will walk you through the necessary steps.

<details>
<summary><h3>👆Click to see pre-requisites</h3></summary>

#### 📑 System requirements
Install is recommended on a machine with Ubuntu >= 22.04 LTS with root access.

You have installed the following packages:
- [Docker](https://docs.docker.com/engine/install/ubuntu/)
- [Python == 3.10](https://tutorpython.com/install-python-3-10-on-ubuntu-22-04)
- [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [Nginx](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-22-04)

#### 👤 Configure user

Add the user to the docker group to allow it to run docker commands without sudo:
```bash
sudo usermod -aG docker $USER # add user to docker group
su - ${USER} # Reload session for the action to take effect
id -u ${USER} # Get uid of user
```

Make note of user uid – you'll need to provide it in `docker/.env` later.

#### 🔐 SSL certificate

To access the application, you need a domain name. This domain must be accessible through HTTPS.
You can choose between two options:
1. **Server directly exposed**: the nginx service on the host machine receives direct requests from the internet
2. **Reverse proxy**: the nginx service on the host machine is itself behind another reverse proxy, SSL termination happens at the upstream proxy

Contact your system administrator to determine which option is best for your environment.

If you choose direct server exposure, you'll need [to obtain an SSL certificate for your domain](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-20-04).
After obtaining your certificate, save the SSL key and certificate files to appropriate locations:

```
sudo cp <your_domain_name>.key /etc/ssl/private/
sudo cp <your_domain_name>.pem /etc/ssl/certs/
```

Make note of these file paths – you'll need to reference them in your environment variables later.

#### 🐱 Git initialization

In order to clone the repository, you need to configure the SSH access to GitHub:

- Generate key with `ssh-keygen -t ed25519`
- Display public key `cat ~/.ssh/id_ed25519.pub` and copy its content
- [Add SSH key](https://github.com/settings/ssh/new) to your GitHub account
- Clone the repository `git clone git@github.com:Aikon-platform/aikon.git`



#### 🏹 External services

**Geonames**: Create a [Geonames](https://www.geonames.org/login) account and activate it.

**Email**: See [Email documentation](../Email-Setup.md) for detailed instructions.
</details>

## 🚀 Deploy

> Once everything is set up, only this section is relevant for deploying the application.

<details>
  <summary><h3>🎣 Click to see instructions for code update</h3></summary>

Before updating your application code, follow these steps to ensure a smooth update process:

<h4>Check code difference</h4>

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
git branch -d $PROD_BRANCH_legacy

# create a new branch with the current code
git switch -c $PROD_BRANCH_legacy

# push the backup branch to the remote repository
git push -u origin $PROD_BRANCH_legacy
```

Then, you can switch back to the main branch and pull the latest changes:

```bash
git switch $PROD_BRANCH
git pull
```

<h4>Backup your data</h4>

You can also back up your data (database, mediafiles and annotations): see [Data Backup section]() for further instructions.

> **Note**: The code changes won't take effect until you rebuild your Docker containers

</details>

### ⚒️ Build

To build the application, you can run the following script:

```bash
cd aikon/front/docker
bash docker.sh build
```

### 🔨 Pre-build

At each build, the `docker.sh` script will first execute the `init.sh` script

<details>
<summary><h4>👆Click for details on <code>init.sh</code> script</h4></summary>

The `init.sh` script will (if not already the case):
- Help you define the environment variables of `front/app/config/.env` (default variable values should be fine)
  - `PROD_URL`: domain name of your application (no `https://`)
  - `EMAIL_HOST` / `EMAIL_PORT` / `EMAIL_HOST_USER` / `EMAIL_HOST_PASSWORD`: [Email documentation](../Email-Setup.md)
  - `GEONAMES_USER`: username for geonames created earlier
  - `HTTP_PROXY` / `HTTPS_PROXY`: proxy settings (see [Proxies](#-proxies) for more details)
- Then generate `front/docker/.env`
  - `USERID`: user id from [earlier](#-configure-user)
  - `DATA_FOLDER`: folder on the host machine where the `web` container will store the media files – it will be created later on by the script
  - `SSL_KEY` / `SSL_CERTIFICATE`: SSL key and certificate paths from [earlier](#-ssl-certificate)
- Generate the `cantaloupe.properties` file based on your environment variables
- Create the log files with correct permissions
- Create the persistent storage folders with correct permissions: the directory will be mounted as volumes inside the containers
  - `$DATA_FOLDER/mediafiles` => corresponding to `/data/mediafiles` inside the `web` container
  - `$DATA_FOLDER/sas` => corresponding to `/sas/data` inside the `sas` container
- Generate various `nginx` configuration files based on your environment variables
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

### 📮 Serve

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
# restart nginx
sudo systemctl restart nginx
```

The docker nginx (`docker/nginx.conf`) orchestrates the internal traffic between the containers, 
while the host nginx (`docker/nginx_external.conf`) handles the external traffic. 
Other configurations are generated by default: 
- `docker/nginx_reverse_proxy.conf`: if your host is itself behind a reverse proxy
- `docker/nginx_ssl.conf`: to handle external traffic directly with docker nginx container
</details>

## 📦 `docker` setup

### 🛤️ Proxies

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

### Volumes and networks
```yml
volumes:
  pgdata:
  redisdata:

networks:
  aikon_network:
    driver: bridge
```



- fichiers d'environnement
- docker-compose : les valeurs s'overrident si elles sont définies apres, parler des différentes images avec ce à quoi corespondent les trucs
- proxies

DONNÉES
- mediafiles : interne / externe
- sas : interne / externe
- database
- comment faire un backup / mettre une crontab

### Useful commands
```bash
```

prune
- commandes utiles : log, exec,

## 🐛 Troubleshooting

### 🐴 Proxy nightmare

If providing proxy URLS inside `docker/.env` (`HTTP_PROXY` / `HTTPS_PROXY`) wasn't enough to build the application, for instance:
- system packages / pip dependencies not downloading when building a container
- docker images like `postgres:14` not pulled properly
- docker containers not starting properly
- any weird networking issues

You can try several of these options:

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
    
#### Configure Docker service to use proxy
1. Inside `/etc/systemd/system/docker.service.d/http-proxy.conf`, add the following sections:
   ```bash
   [Service]
   Environment="HTTP_PROXY=http://123.456.789.012:3128" 
   Environment="HTTPS_PROXY=http://123.456.789.012:3128"
   ```
2. Add to `/etc/docker/daemon.json`
    ```bash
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

### 

in dockerfile of SAS and web
ENV http_proxy=http://195.221.193.15:3128
ENV https_proxy=http://195.221.193.15:3128
ENV no_proxy=localhost,127.0.0.1,.aikon_network
ENV HTTP_PROXY=http://195.221.193.15:3128
ENV HTTPS_PROXY=http://195.221.193.15:3128
ENV NO_PROXY=localhost,127.0.0.1,.aikon_network

RUN echo 'Acquire::http::Proxy "http://195.221.193.15:3128";' > /etc/apt/apt.conf.d/proxy.conf && \
    echo 'Acquire::https::Proxy "http://195.221.193.15:3128";' >> /etc/apt/apt.conf.d/proxy.conf && \
    echo 'Acquire::CompressionTypes::Order:: "gz";' > /etc/apt/apt.conf.d/99disable-compressors && \
    echo 'APT::Get::AllowUnauthenticated "true";' >> /etc/apt/apt.conf.d/99disable-compressors


front/sas/src/main/java/uk/org/llgc/annotation/store/StoreConfig.java

RUN mkdir -p /root/.m2 && \
    echo '<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" \
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" \
       xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd"> \
       <proxies> \
           <proxy> \
               <id>proxy</id> \
               <active>true</active> \
               <protocol>http</protocol> \
               <host>195.221.193.15</host> \
               <port>3128</port> \
           </proxy> \
       </proxies> \
    </settings>' > /root/.m2/settings.xml

Pull repo manually
docker pull ubuntu:22.04

### 🐘 Postgres version

- trouble shoot : cas de migration sur différentes version de postgres
