⚠️ *UNDER CONSTRUCTION* ⚠️

## Major Dependencies
- Docker
  - _[OSX only]_ Recommended OSX install method: [Download from Docker website](https://docs.docker.com/mac/)
- docker-compose
  - Recommended install: pip (`pip install docker-compose`)
- _[OSX only]_
  - Virtualbox (https://www.virtualbox.org/wiki/Downloads)
  - Node/NPM 
    - Recommended install method: [Installer on Node website](https://nodejs.org/en/download/)
    - *NOTE: No specific versions have been chosen yet for NPM.*
  - Yarn
    - Recommended install method: npm
    - Some of our projects ship with a helpful yarn installation script: `sudo node ./scripts/install_yarn.js`
    - If the the install script doesn't exist, install by running: `npm install -g yarn@0.27.0` (or whatever version is specified for yarn in `package.json`; use `sudo` as necessary)

All commands in this guide should be run from the root directory of your project's repository (unless specified otherwise).

## _(OSX only)_ Create a Docker VM for this app

Replace "MYAPPLICATION" with a name that indicates the project (e.g.: `mm` or `micromasters` for the MicroMasters project). Allowed characters for the machine name: alphanumeric characters, periods, and dashes.

    docker-machine create --driver virtualbox MYAPPLICATION
    docker-machine start MYAPPLICATION
    # 'docker-machine env (machine_name)' prints export commands for important environment variables
    eval "$(docker-machine env MYAPPLICATION)"

## Docker Container Configuration and Start-up

#### 1) Create your ``.env`` file
 
    cp .env.example .env

#### 2) Build the containers
Run this command:

    docker-compose build

*NOTE: You will also need to run this command whenever ``requirements.txt`` or ``test_requirements.txt`` change.*

#### 3) Create data structures
Create the database tables from the Django models:

    docker-compose run web ./manage.py migrate

#### 4) Run the container
Start all the services that are required to run the app:

    docker-compose up

In another terminal tab, navigate to the open_discussions directory
and add a superuser in the now-running Docker container:

    docker-compose run web ./manage.py createsuperuser

#### 5) _[OSX only]_ Set up and run the webpack dev server on your host machine

In a separate terminal tab, use the webpack helper script to install npm modules and run the dev server:

    ./webpack_dev_server.sh --install

*NOTE: The ``--install`` flag is only needed if you're starting up for the first time, or if updates have been made to the packages in ``./package.json``.*

## navigate...

Your app should now be accessible via browser:

1. The URL of the locally-running site needs to include the port number that the `nginx` service is running on.
  - One-line command to figure out that port number: `docker-compose ps nginx | perl -nle '/[0-9\.]*:(\d+)/ && print "$1";'`
  - This port number is specified for the `nginx` service in `docker-compose.yml`
1. _[Linux only]:_ Navigate to `localhost:PORT` (e.g.: `localhost:8079`)
1. _[OSX only]:_ Run ``docker-machine ip`` to see the IP that has been assigned for your docker VM, then navigate to `http://YOUR_MACHINE_IP:PORT` (e.g.: `192.168.99.100:8079`)

## Running Commands and Testing

As shown above, manage commands can be executed on the Docker-contained
open_discussions app. For example, you can run a Python shell with the following command:

    docker-compose run web ./manage.py shell
