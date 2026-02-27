# Local usage of the app in Docker with Nginx

In general, Docker and Nginx are used for prod builds.

Here is how to use Docker and Nginx to build the app and access it with `http://localhost:8080`.

This assumes you are familiar with [Docker deploy](https://github.com/Aikon-platform/aikon/wiki/Docker-deploy) and have all the necessary packages installed on your server.

---

## Prod Docker deploy, in short

### Setup

We use 
- **a docker-compose with an nginx service** that is configured to do routing between docker components
- **an nginx server on our host** that exposes your app through HTTPS.

So basically: `Nginx -> Docker -> Nginx -> Other containers`

### Workflow

```bash
cd front/docker
bash docker.sh build
```

This will:
- prompt you for env variables
- generate NGINX, Supervisord and Gunicorn configs from templates
- build all the docker containers
- run the docker containers.

### Changes for localhost usage

In short, 
- the host nginx server is useless
- the django settings must be updated to work locally
- all HOSTS in your .env files must have the names of containers, not URIs.
- add optional SSH port forwarding
- PROD_URL in your .env must be localhost.

---

## Run docker locally

### 1. .env variables

Note: only relevant variables are included. In short, set `DOCKER=True`, `PROD_URL=localhost` and all *_HOST variables to their docker-compose container name. 

```bash
# front/app/config/.env

TARGET=prod
DOCKER=True
C_FORCE_ROOT=True
MEDIA_DIR=/data/mediafiles
PROD_URL=localhost  # !! this is important
REDIS_HOST=redis
MONGODB_HOST=redis
AIIINOTATE_HOST=aiiinotate
MIRADOR_HOST=mirador
```

```bash
# font/docker/.env

REDIS_HOST=redis
```

### 2. Update your Django settings (`front/app/config/settings/base.py`)

Comment this block:

```python
ALLOWED_HOSTS = hosts + https_hosts + wildcard_hosts
CSRF_TRUSTED_ORIGINS = https_hosts + wildcard_hosts
SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")
```

Add this block:

```python
USE_X_FORWARDED_HOST = True
CSRF_COOKIE_SECURE = False
SESSION_COOKIE_SECURE = False
ALLOWED_HOSTS = ["localhost", "127.0.0.1", "web"]
CSRF_TRUSTED_ORIGINS = [ "http://localhost:8080" ]
```

### 3. Build your containers

In theory, you don't need to change the build pipeline.

```bash
cd front/docker
bash docker.sh build
```

### 3. Nginx

Several nginx templates are generated. The two main are:
- `nginx.conf`: internal nginx for the Docker compose
- `nginx_external.conf`: nginx conf for the host server

#### a. Don't update your nginx host server !

`nginx_external.conf` is useless: we want to access the site on localhost, while `nginx_external` exposes the host server to HTTPs.

#### b. Ensure your `nginx.conf` is valid

I.E., that 
- `server/server_name` is `localhost`
- `server/location` uses the Docker container names, so that docker can properly redirect requests to containers.

### 4. (Optional) port forwarding

If you are working on a remote server through SSH and need to access the server's `localhost` on your machine, you need to do **port forwarding**.

There are 2 options:
- through a plugin on your IDE, like [Open Remote SSH](https://open-vsx.org/extension/jeanp413/open-remote-ssh)
- through SSH tunnelling.

The SSH tunnelling syntax is:

```bash
ssh -L [LOCAL_IP:]LOCAL_PORT:DESTINATION:DESTINATION_PORT [USER@]SSH_SERVER
```

For example, the command below binds port `8080` of `my-super-server` to your machine's `localhost:8080` and connects to `my-super-server` as `admin`.

```bash
ssh -L 8080:my-super-server:8080 admin@my-super-server
```

### 5. Done !!

Connect to `http://localhost:$NGINX_PORT` (default nginx port is `8080`).
