## Directory Structure
```bash
jalaz@jalaz-personal:~/Documents/Github$ tree Auth-API/
Auth-API/
├── helper-guide.md
├── LICENSE
├── Procfile
├── README.md
├── requirements.txt
└── service
    ├── api
    │   ├── auth.db
    │   ├── auth.py
    │   ├── __init__.py
    │   ├── log.conf
    │   ├── log.py
    │   ├── models.py
    │   ├── oauth.py
    │   ├── routes_auth.py
    │   └── routes_oauth.py
    ├── api.env
    ├── app.py
    ├── config.py
    ├── logs
    │   └── app.log
    ├── run-tests.sh
    ├── start.sh
    └── tests
        ├── __init__.py
        ├── test_base.py
        ├── test_oauth.py
        ├── test_resource_access.py
        ├── test_token_creation.py
        ├── test_user_access.py
        └── test_user_signup.py

4 directories, 27 files
```
---

## Project Files

- **service/start.sh** : Bash file for loading env variables, initializing virtualenv, starting flask server & running the API

- **service/run-tests.sh** :  Bash file for running unit tests

- **service/api.env** : ENV Configuration file for loading dev, stg & test properties, not a part of git repo. Requires to be added during project build.

- **service/app.py** Main file which runs the flask server & exposes the API.

- **service/config.py** : Main Configuration file which loads env variables related to dev, stage, prod, testing & OAuth services for the python services in the form of classes.

- **helper-guide.md** : File which contains instructions to build & run the API on local machine & deploy to production servers.

- **Procfile** : File for explicitly declaring what command should be executed to start your app, required for Heroku deployment.

- **requirements.txt** : File used for specifying what python packages are required to run the API

- **api/auth.db** : In-memory DB file of SQLite required for the dev environment. Not on git path, is created locally.

- **api/log.conf** : Configuration file for centralized logging of API logs.

---

## API Files

- **__init__.py**

- **models.py**

- **auth.py**

- **oauth.py**

- **routes_auth.py**

- **routes_oauth.py**

- **log.py**

---

## Test Files

- **test_base.py**

- **test_oauth.py**

- **test_resource_access.py**

- **test_token_creation.py**

- **test_user_access.py**

- **test_user_signup.py**

---