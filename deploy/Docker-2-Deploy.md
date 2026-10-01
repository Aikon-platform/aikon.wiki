# 2️⃣ Docker: Deploy 🚀

---

## Table of contents

1. [Build](#%EF%B8%8F-build)
2. [Post-build](#-post-build)
3. [Nginx configuration](#-serve-nginx-config)
4. [Update a running AIKON instance](#-update-a-running-aikon-docker-instance)

---

## Project structure

The **three important scripts** are:
- [`install.py`](https://github.com/Aikon-platform/aikon/blob/main/install.py): configure, build and run Docker containers
- [`run.py`](https://github.com/Aikon-platform/aikon/blob/main/run.py): control running docker instances
- [`generate_env.py`](https://github.com/Aikon-platform/aikon/blob/main/scripts/install.py): create `.env` files and compile configs from templates (called by `install.py`)

Docker is located in the [`docker/`](https://github.com/Aikon-platform/aikon/tree/main/docker) folder:

```
docker/
├── compose.dev.yml        # dev config
├── compose.local.yml      # fully dockerized localhost config
├── compose.prod.yml       # prod-specific config
├── compose.yml            # base docker config
├── scripts                # utils
└── web                    # django webapp docker stuff 
    ├── Dockerfile         # webapp dockerfile 
    ├── manage.sh          # dockerized webapp pre-startup script
    ├── nginx*             # several different nginx templates
    └── supervisord.conf   # supervisord process mgmt, used to run the app
```

There are 2 extra Dockerfiles:
- [`front/annotations/Dockerfile-aiiinotate`](https://github.com/Aikon-platform/aikon/blob/main/front/annotations/Dockerfile-aiiinotate): 
    a dockerized instance of [aiiinotate](github.com/Aikon-platform/aiiinotate/tree/main), a IIIF annotation server
- [`front/annotations/Dockerfile-mirador`](https://github.com/Aikon-platform/aikon/blob/main/front/annotations/Dockerfile-mirador): a dockerized instance of Mirador, a web IIIF viewer

---

## ⚒️ Build

### Base script

To run the application in production, you can run the following script.

```bash
cd aikon/
python install.py --mode prod
```

Once installation is done, you can rebuild the app for production using:

```bash
python run.py build
```

Other actions available through the `run.py` script:

```bash
python run.py {up|build|down|logs|doctor}
```

---

### 🔨 Pre-build process

<details>
<summary><h4>👆Click for details on <code>install.py</code> script</h4></summary>

The `install.py` script will execute the following steps with `--mode prod`:
- **Run `generate_env.py`** to create your production environment 
    1. **Define the environment variables**. A `.env` at the root of the `aikon/` folder is created.
        - **important variables** for production are:
           - `PROD_URL`: domain name of your application (no `https://`)
           - `PROD_API_URL`: AIKON-api endpoint
           - `EMAIL_HOST` / `EMAIL_PORT` / `EMAIL_HOST_USER` / `EMAIL_HOST_PASSWORD`: [Email documentation](../Email-Setup.md)
           - `GEONAMES_USER`: username for geonames created earlier
           - `HTTP_PROXY` / `HTTPS_PROXY`: proxy settings (see [Proxies](#-proxies) for more details)
    2. **Generate extra `.envs`**. From the master `.env`, other `.env` files are generated:
            - `./front/docker/.env`: environment for the Docker compose
            - `./front/app/config/.env`: environment for the Django webapp 
            - `./front/cantaloupe/.env`: environment for the cantaloupe image server
            - `./api/.env`: optional, `.env` of AIKON-api.
    3. **Generate various `nginx`** configuration files based on your environment variables
- **Build and start the Dockers**
</details>

---

### Building

Building the actual app is done through Docker and should run smoothy.

### Automated post-build operations

The webapp's [`Dockerfile`](https://github.com/Aikon-platform/aikon/blob/main/docker/web/manage.sh) calls [`manage.sh`](https://github.com/Aikon-platform/aikon/blob/main/docker/web/manage.sh) 
which finishes the setup by running some automated Django commands:

1. `collectstatic` collects all static files in the web container
2. `migrate` runs those migrations
3. `createsuperuser` creates a default superuser based on your env variables:
    - username is `POSTGRES_USER`
    - password is `POSTGRES_PASSWORD`
    - email adress is `EMAIL_HOST_USER`

---

## 🔧 Post-build

Here, we describe what you can do post-build:

### Access containers

Once built, you can check that the containers (`aikon-web-1`, `aikon-nginx-1`, `aikon-db-1`, `aikon-aiiinotate-1`, `aikon-mongo-1`, `aikon-cantaloupe-1`, `aikon-redis-1`) are correctly created and launched with the following commands:

```bash
# see which containers are running
docker ps

# check logs of each container
docker logs $CONTAINER_NAME

# check that app is responded to HTTP requests
curl -i localhost:$NGINX_PORT/test
```

---

### Useful commands

Here is an index of all the useful commands to complete setup of the application:

#### Django

1. **Manually collect static files and run migrations** (normally done automatically in `Dockerfile` with `manage.sh`):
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
2. **Reindex the `json` property of searchable records** for the database
    ```bash
    # generate json indexation of witnesses
    curl -i localhost:$NGINX_PORT/search/json-generation
    ```
3. **Execute custom Django commands** (defined in `front/app/webapp/management/commands/`):
    ```bash
    # clear cache (notably for similar pairs retrieval)
    docker exec docker-web-1 /home/aikon/.venv/bin/python /home/aikon/app/manage.py clear_cache

    # relaunch the process of digitization conversion (e.g. when a pdf wasn't correctly turn into jpg)
    docker exec docker-web-1 /home/aikon/.venv/bin/python /home/aikon/app/manage.py reconvert_digitization

    # make sure regions pairs do not contain duplicates, incorrect image names or swapped regions ids
    docker exec docker-web-1 /home/aikon/.venv/bin/python /home/aikon/app/manage.py clean_regionpairs
    ```
4. **Access the Django interactive shell**:
    ```bash
    # inside aikon/ directory
    docker exec -it docker-web-1 bash

    # open Django interactive shell
    /home/aikon/venv/bin/python /home/aikon/app/manage.py shell
    ```

#### Aiiinotate & Mongo

1. **Import data in an aiiinotate instance**:
    ```bash
    # run on the server
    cd aikon/front/docker
    # import annotations or manifests from a folder containing only IIIF AnnotationLists or IIIF manifests
    bash docker_aiiinotate_import.sh <"annotations"|"manifests"> <path/to/directory>
    ```
2. **Access aiiinotate's Mongo database** through `mongosh`:
    ```bash
    docker exec -it docker-mongo-1 mongosh $MONGODB_DB -p $MONGODB_PORT
    ```

#### PostgeSQL DB

1. **Access AIKON's PostgreSQL database** through `psql`:
    ```bash
    psql -h 0.0.0.0 -p $DB_PORT -U $POSTGRES_USER -d $POSTGRES_DB
    ```

---

## 📮 Serve: nginx config


In production AIKON's **nginx config is twofold**:
- **server nginx**: an nginx config in the server `/etc/nginx/sites-enables` directs incoming requests to the Docker-compose.
- **dockerized nginx**: an NGINX Docker container routes incoming requests between all Docker containers within the Docker-compse.

Both are needed to run.

---

### Dockerized nginx

Its config is auto-generated from `nginx.conf.template`. **The nginx container should run once the build step has completed**.

---

### Server nginx

In order to serve the application to the World Wide Web, you will need a server-level nginx configuration file to:
- **proxy external HTTPS requests** to the port used by the nginx container (`NGINX_PORT` in environment variables).
- **handle SSL termination**

The `generate_env.py` script should already have created the server nginx's config file for you 🥳: `cat nginx_external.conf`. To enable it:

```bash
cd aikon/docker/web/
# copy configuration file to nginx sites-available
sudo cp nginx_external.conf /etc/nginx/sites-available/aikon
# create symbolic link to sites-enabled
sudo ln -s /etc/nginx/sites-available/aikon /etc/nginx/sites-enabled/
# test nginx configuration is correct
sudo nginx -t
# restart nginx (run this command each time you modify the external nginx config file)
sudo systemctl reload nginx
```

---

### Other nginx configuration options

Other configurations are generated by default:
- `docker/web/nginx_reverse_proxy.conf`: if your host is itself behind a reverse proxy
- `docker/web/nginx_ssl.conf`: to handle external traffic directly with docker nginx container

---

## 🎣 Update a running AIKON Docker instance

Before updating your application code, follow these steps to ensure a smooth update process:

**Note**: The code changes won't take effect until you rebuild your Docker containers

---

### Check code difference

#### TLDR;
```bash
# Preview incoming changes
gdiff

# Backup code / data / files
bash docker/scripts/backup/backup.sh

# Update code
git pull
```

#### Full process

1. **Add the following alias to your `~/.bashrc`** to easily view changes between your local code and the remote repository before pulling:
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

2. **Run `gdiff`** (defined above) in your project directory to preview incoming changes
    ```bash
    gdiff  # review and make sure you're not pulling any dramatic mistake
    ```

3. **Create a backup branch**. Backup your your current production code using:
    ```bash
    # EITHER run
    bash docker/scripts/backup/backup_code.sh

    # OR, do it manually:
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

4. **Backup your data** (documentation TBD)


