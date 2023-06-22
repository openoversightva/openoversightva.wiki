Some of the dev stuff is not super obvious, so here's some notes

### Logging

Prod - Gunicorn generally outputs errors to syslog - /var/log/messages (or /var/log/syslog on other systems)

Dev - docker logs <container id>

### Making model/schema changes

The project uses flask-db / alembic to auto-generate database DDL changes.

Short version:
1. make change to models.py
2. in docker, flask db stamp head
3. in docker, flask db migrate -m "change comment"
4. view migrations/scripts/<new script> and validate the script. It'll get run in the next step
5. in docker, flask db upgrade to apply
6. git add .
7. git commit -m "added db features"
8. git push origin my-branch

When deploying a model/schema change to Prod, currently you don't want to copy the migration script over. Just run commands 2-6 as above.

### Secrets

Passwords, API keys, etc are stored in a .env file in OpenOversight/OpenOversight/. 

If you're joining the OOVA dev team, and you need to test S3 file uploads/etc, please reach out to an admin for those environment variables. 

### Deploying

When deploying for the first time, you'll need to build the SASS static assets. Ie, yarn build. See package.json for more. (In Dev, this is done automatically as part of the Makefile/docker-compose)

> node-sass --build --recursive OpenOversight/app/static/scss/index.scss -o OpenOversight/app/static/dist

### Running flask commands

#### Dev

Before running `make dev`, you might need to export some environment variables for them to get correctly imported into the docker web container. Example:

    source Openoversight/.env
    export UID
    export S3_BUCKET_NAME
    export AWS_ACCESS_KEY_ID
    export AWS_SECRET_ACCESS_KEY
    export AWS_DEFAULT_REGION
    make dev

If you forget to do this, you can just stop your containers and run these commands again.

Once you've run `make dev`, your docker containers should be up and running. Find the id for "openoversight_web"
> docker ps

Start a bash shell in that container

> docker exec -ti 0f3d87d83033 bash

Run a flask command. Just running flask by itself will show a list of available commands

> flask

#### Prod

> (change to working directory)

> source ../env/bin/activate

> export FLASK_ENV=production

> flask db show

In Prod, you might run into an issue where flask can't write to the log file (/tmp/openoversight.log) because it's owned by the web user.
Unfortunately, the easiest way to get around this is to shut down the OO service, delete the log file, run your flask commands, delete the log file again, and then restart the OO service.
