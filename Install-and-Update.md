
# Install and Update

The `shiny-server` project is composed by five different docker containers:

- `db`: a MariaDB database which stores information about users credentials and
  shiny applications
- `shiny-4.0` and `shiny-4.5`: two `rocker/shiny` based images relying on R 4.0
  and R 4.5 respectively, with few dependencies installed to render shiny applications
- `uwsgi`: a Django base image which implements views and authentication system
- `nginx`: used as a proxy to connect `shiny` and `uwsgi` backends. A special
  configuration location lets to provide shiny contents to authenticated users

Each container is managed in its own directory. Moreover, there are data folders
like `mysql-data`, `renv-cache` and `shiny-apps` folders which are data folders
not tracked in git that are *persistent volumes*. The `nginx-conf.d`
folder contains the NgINX configuration file required to serve applications
and provides authentication to shiny server relying on Django and NgINX itself

## Configure and install shiny server

### Install docker and docker-compose

All this stuff works inside a docker compose image and need [docker][docker]
and [docker-compose][docker-compose] to work. Please refer to
the official documentation on how to install [docker][docker-install]
and [docker-compose][docker-compose-install]

> NOTE: docker-compose migrated to a plugin of docker engine since version 2.0.
> If you have a recent docker installation, you can use `docker compose` (without hyphen)
> instead of `docker-compose` command (stand-alone software). Adjust commands accordingly
> to your docker installation.

### Clone the repository

Clone this project and enter in project directory:

```bash
git clone https://github.com/cnr-ibba/shiny-server.git
cd shiny-server
```

This location will be referred as **working directory**, since all commands need
to be launched inside this directory. This directory will also contain all the
shiny application data, database and configuration files.

### Setting up the environment file

`docker-compose` can read environment variables from a `.env` placed in the working
directory in which we can define all variables useful for our containers, like database
credentials. Edit a new `.env` file in working directory and set values for such
environment variables accordingly:

```conf
MYSQL_ROOT_PASSWORD=<root_password>
SHINY_DATABASE=<shiny_db>
SHINY_USER=<shiny_user>
SHINY_PASSWORD=<shiny_password>
```

> *TODO*: manage sensitive data using [secrets in docker-compose][docker-secrets]
and [secrets configuration file][docker-compose-secrets]

### Preparing the database

All information needed to instantiate database are
defined in `docker-entrypoint-initdb.d` directory. Database will be generated and
then all the scripts placed in `docker-entrypoint-initdb.d` directory are executed.

> NOTE:
the entire system managed by docker-compose uses some shared
[volumes][docker-volumes] for ensuring data persistence:
on the host these directories are named
`mysql-data/`, `shiny-apps/`, `renv-cache/` and `django-data/`.
The `django-data` directory, containing the
entire Django environment and codes, is tracked in git while the others not.
When instantiated for the first time, `mysql-data` is generated and the database
is initialized. After that, every instance of MariaDB will use the `mysql-data`
directory, maintaining already generated data. Others directories like `shiny-apps/`
and `renv-cache/` are used to store shiny applications and R package cache
respectively. If you plan to move `shiny-server`,
you have to move the `shiny-server` project directory with all its content.

### Download the latest image binaries

`Shiny-server` docker images are pre-built and loaded in [hub.docker.com][docker-hub].
Download the latest image version using:

```bash
docker compose pull
```

### Build the docker-compose suite

In order to build the images according to the `docker-compose.yml` specifications,
Docker needs download and install all required dependencies; it will need several
minutes to complete. Launch this command from the working directory:

```bash
docker compose build
```

> NOTE: actually, the images are pre-built and available on [Docker Hub][docker-hub],
> so this step is not strictly needed unless you want to modify something in the
> `Dockerfile`s or in the `docker-compose.yml` file.

### Django configuration

Django configuration relies on a `settings.py` module, which loads sensitive data
like password and `SECRET_KEY` from the same `.env` file in the project directory
through the [python decouple][python-decouple]
module. You need to define new environment variables for `uwsgi` container, for
example the `SECRET_KEY`. Start a python terminal with docker:

```bash
docker compose run --rm --no-deps uwsgi python
```

then execute this python code, as described in [this StackOverflow answer][django-secret-key]:

```python
from django.utils.crypto import get_random_string
chars = 'abcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*(-_=+)'
get_random_string(50, chars)
```

Copy the resulting key and the add into the previous `.env` file like this:

```conf
SECRET_KEY=<your SECRET_KEY>
DEBUG=False
```

You need also to configure additional environment variables in order that authentication
staff can work as expected by sending mail to user if they forget their passwords:

```conf
ADMINS=<admin name1>:<admin email>
DEFAULT_FROM_EMAIL=<your email from>
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=<your stmp server>
EMAIL_HOST_PASSWORD=<your smtp password>
EMAIL_HOST_USER=<your smtp password>
EMAIL_PORT=<your email port address>
EMAIL_USE_TLS=<set 'True' to use TLS, false otherwise
```

Please refer to Django documentation for [ADMIN][django-admins]
and [SMTP backend][django-smtp]

### Fixing Django permissions

You will also to check file permissions in Django data, especially for `media`
folder:

```bash
docker compose run --rm -u $(id -u):www-data uwsgi sh -c 'chmod -R g+rw media && chmod g+rwx media/thumbnails/'
docker compose run --rm -u $(id -u):www-data uwsgi sh -c 'chgrp -R www-data .'
```

> NOTE: the `uwsgi` container runs Django application with `www-data` user,
> so we need to ensure that files are readable by the `www-data` group, but also
> that your managing user (your user) has the right to write files in the
> project directory.

You may also need to fix permissions for `renv-cache` folder used by R packages
installation:

```bash
docker-compose run --rm -u root:root -ti shiny-4.5 sh -c 'chown -R shiny:shiny /srv/renv-cache'
```

### Initialize Django tables

After initialization, a new Django user with administrative privileges is needed. This is
not the default MariaDB user, but a user valid only in Django environment. Moreover,
the Django tables need to be defined:

```bash
docker compose run --rm -u $(id -u):www-data uwsgi python manage.py check
docker compose run --rm -u $(id -u):www-data uwsgi python manage.py migrate
docker compose run --rm -u $(id -u):www-data uwsgi python manage.py makemigrations
docker compose run --rm -u $(id -u):www-data uwsgi python manage.py migrate
docker compose run --rm -u $(id -u):www-data uwsgi python manage.py createsuperuser
```

The last command will prompt for a user creation. This will be a new Django
admin user, not the database users described in `env` files. Track user credentials
since those will be not stored in `.env` file in `shiny-server` directory.

### Check everything works as expected

Test your fresh `shiny-server` installation with:

```bash
docker compose run --rm -u $(id -u):www-data uwsgi pytest
```

### Start composed image

Pages are served by a NgINX docker container controlled by Docker Compose
(see the `docker-compose.yml` file content), which is linked to the shiny
server and Django instance. In order to start the application:

```bash
docker compose up -d
```

The shiny-server interface is available for local access through Internet browser
at the URL: `http://localhost:22080/`.

## Update the shiny-server application

You can upgrade the shiny-server application without loosing application data or
user credentials. Turn off the application and clean-up containers with:

```bash
docker compose down
```

Inside the working directory. Then fetch and update the git repository:

```bash
git fetch
git pull
```

Next, update the docker compose images:

```bash
docker compose pull
```

Test and apply changes on Django database with:

```bash
docker compose run --rm -u $(id -u):www-data uwsgi python manage.py check
docker compose run --rm -u $(id -u):www-data uwsgi python manage.py migrate
docker compose run --rm -u $(id -u):www-data uwsgi python manage.py makemigrations
docker compose run --rm -u $(id -u):www-data uwsgi python manage.py migrate
```

Finally, restart the application with:

```bash
docker compose up -d
```

<!-- Reference-style links -->

[docker-secrets]: https://docs.docker.com/engine/swarm/secrets/#use-secrets-in-compose
[docker-compose-secrets]: https://docs.docker.com/compose/compose-file/#secrets
[docker]: https://www.docker.com/
[docker-compose]: https://docs.docker.com/compose/
[docker-install]: https://docs.docker.com/install/
[docker-compose-install]: https://docs.docker.com/compose/install/
[docker-volumes]: https://docs.docker.com/engine/admin/volumes/volumes/
[docker-hub]: https://hub.docker.com/
[python-decouple]: https://simpleisbetterthancomplex.com/2015/11/26/package-of-the-week-python-decouple.html
[django-secret-key]: https://stackoverflow.com/a/16630719
[django-admins]: https://docs.djangoproject.com/en/5.2/ref/settings/#admins
[django-smtp]: https://docs.djangoproject.com/en/5.2/topics/email/#smtp-backend
