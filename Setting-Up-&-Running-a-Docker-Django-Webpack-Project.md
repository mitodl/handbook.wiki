⚠️ *UNDER CONSTRUCTION* ⚠️

## Major Dependencies
- Docker
  - _(OSX only)_ Recommended OSX install method: [Download from Docker website](https://docs.docker.com/mac/)
- docker-compose
  - Recommended install: pip (`pip install docker-compose`)
- _(OSX only)_
  - Virtualbox (https://www.virtualbox.org/wiki/Downloads)
  - Node/NPM 
    - Recommended install method: [Installer on Node website](https://nodejs.org/en/download/)
    - *NOTE: No specific versions have been chosen yet for NPM.*
  - Yarn
    - Recommended install method: npm
    - Some of our projects ship with a helpful yarn installation script: `sudo node ./scripts/install_yarn.js`
    - If the the install script doesn't exist, install by running: `npm install -g yarn@0.27.0` (or whatever version is required; use `sudo` as necessary)

## _(OSX only)_ Create a Docker VM for this app

Replace "MYAPPLICATION" with a name that indicates the project. Allowed characters for the machine name: alphanumeric characters, periods, and dashes`

    docker-machine create --driver virtualbox MYAPPLICATION
    docker-machine start MYAPPLICATION
    # 'docker-machine env (machine_name)' prints export commands for important environment variables
    eval "$(docker-machine env MYAPPLICATION)"

## Docker Container Configuration and Start-up

#### 1) Create your ``.env`` file

This file should be copied from the example in the codebase:

    cp .env.example .env

#### 2) Build the containers
Run this command:

    docker-compose build

You will also need to run this command whenever ``requirements.txt`` or ``test_requirements.txt`` change.

#### 3) Create data structures
Create the database tables from the Django models:

    docker-compose run web ./manage.py migrate

#### 4) Run the container
Start Django, PostgreSQL, and other related services:

    docker-compose up

In another terminal tab, navigate to the open_discussions directory
and add a superuser in the now-running Docker container:

    docker-compose run web ./manage.py createsuperuser

You should now be able to do visit open_discussions in your browser on port `8063`. _(OSX Only)_ Docker auto-assigns
 the container IP. Run ``docker-machine ip`` to see it. Your open_discussions URL will
 be something like this: ``192.168.99.100:8063``.

#### 5) _(OSX only)_ Set up and run the webpack dev server on your host machine

In the development environment, our static assets are served from the webpack
dev server. When this environment variable is set, the script sources will
look for the webpack server at that host instead of the host where Docker is running.

You'll need to install the [yarn](https://yarnpkg.com/en/docs/cli/)
package manager. You can do:

    sudo node ./scripts/install_yarn.js

To install it. Nice! You can check which version is installed in
`package.json` to be make you're getting the version we are
standardized on.

Now, in a separate terminal tab, use the webpack helper script to install npm modules and run the dev server:

    ./webpack_dev_server.sh --install

The ``--install`` flag is only needed if you're starting up for the first time, or if updates have been made
to the packages in ``./package.json``. If you've installed those packages and there are no ``./package.json``
updates, you can run this without the ``--install`` flag: ``./webpack_dev_server.sh``

**DEBUGGING NOTE:** If you see an error related to node-sass when you run this script, try running
``yarn install`` again.


## Running Commands and Testing

As shown above, manage commands can be executed on the Docker-contained
open_discussions app. For example, you can run a Python shell with the following command:

    docker-compose run web ./manage.py shell
