# Install AIKON

## Prerequisites
- python 3.10
- java 11 + mvn command
- redis
- postgres + psql command
- compte git configuré avec SSH

## Install app

### Création des fichiers d'environnements

Copy `.env.template` to create `.env` files

- `front/app/config/.env` => mainly change MEDIA_DIR / GEONAMES_USER / POSTGRES_PASSWORD / SECRET_KEY
- `front/cantaloupe/.env` => CANTALOUPE_IMG = MEDIA_DIR+\img\
  `front/cantaloupe.properties` => find/replace values defined in `cantaloupe/.env`
- `api/.env` => INSTALLED_APPS / HUGGING_FACE_HUB_TOKEN
- `api/.env.dev` => do not change values

### Install virtual env
```
front/venv : python3.10 -m venv front\venv
front\venv\Scripts\activate.bat
pip install --upgrade pip
pip install --upgrade wheel
pip install "setuptools==70.0.0"
pip install -r front\app\requirements-dev.txt
api/venv: python3.10 -m venv front\venv
pip install "wheel>=0.45.1"
pip install -r requirements-dev.txt
pip install python-dotenv
pre-commit install # optional
```

### Database
```
psql -U postgres (connexion avec le mot de passe defini à l'install de postgresql) => changer les variables pour celles definies dans front/app/.env
CREATE USER $db_user WITH PASSWORD '$db_psw';
ALTER ROLE $db_user SET client_encoding TO 'utf8';
ALTER ROLE $db_user SET default_transaction_isolation TO 'read committed';
ALTER ROLE $db_user SET timezone TO 'UTC';
GRANT ALL ON SCHEMA public TO $db_user;
GRANT ALL ON SCHEMA public TO public;
CREATE DATABASE $db_name;
GRANT ALL PRIVILEGES ON DATABASE $db_name TO $db_user;
ALTER DATABASE $db_name OWNER TO $db_user;
\q
front\Scripts\python.exe front\app\manage.py migrate
front\Scripts\python.exe front\app\manage.py createsuperuser
```

## Run app
### API
```
api\venv\Scripts\flask --app app.main run --debug -p 5001 && api\venv\Scripts\dramatiq app.main -t 1 -p 1
```

### Cantaloupe
dans le dossier cantaloupe
```
java -Dcantaloupe.config=cantaloupe.properties -Xmx2g -jar cantaloupe-4.1.11.war
```

### SAS
```
mvn jetty:run -Djetty.port=8888
```

### FRONT
```
front\venv\Scripts\celery -A app.config.celery worker -B -c 1 --loglevel=INFO -P threads 
front\venv\Scripts\celery -A app.config.celery beat --schedule="front\celery\celerybeat-schedule" --loglevel=INFO
front\venv\Scripts\python app/manage.py runserver localhost:8000
```

### Scripts to run app

`aikon.bat`
```bat
@call venv\Scripts\activate
@call run\celery
@call run\cantaloupe
@call run\sas
@call run\api
```

In a `run/` folder:
`celery.bat`
```bat
start "terminalfront" /d front call startfront
```

`api.bat`
```bat
start "terminal api" api\venv\Scripts\flask --app api.app.main run --debug -p 5001 && api\venv\Scripts\dramatiq api.app.main -t 1 -p 1 &
```

`cantaloupe.bat`
```bat
start "cantaloupe" /d front\cantaloupe java -Dcantaloupe.config=cantaloupe.properties -Xmx2g -jar cantaloupe-4.1.11.war
```

`sas.bat`
```bat
start "lanceursas" /d front\sas mvn jetty:run -Djetty.port=8888
```
