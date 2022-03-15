# Known issues

## Casepro stops syncing messages

Sometimes the Casepro Celery workers will get stuck and stop pulling messages and data from RapidPro.

### Identification

If both Casepro and RapidPro are accessible in the browser and messages are appearing in RapidPro but no messages are appearing in Casepro then this is likely the cause.

### Fix

If this issue occurs again the solution is to restart the Casepro Celery container with the following command

```bash
sudo docker-compose -f combined/compose-combined.yml restart casepro-celery
```

### Mitigation (implemented)

Casepro Celery has been configured to start with additional arguments, `"--concurrency=2"`, `"--time-limit=30"`, `"--max-tasks-per-child=100"`.

The issue has not occurred since these settings have been put in place.

## Server disk full

The disk capacity of the server is very low for the systems running there. There have been a few instances where Docker logs have caused the disk to fill up completely. This is a significant concern since the database is housed on the same disk and data could become corrupted or lost while the disk is full.

### Identification

Nothing on the server will be working correctly. RapidPro and Casepro will not load in the browser. Connecting to the server via ssh will show `Usage of /: 100% of 28.90GB` in the welcome message.

### Fix

Identify what is taking up significant disk space that shouldn't be, and remove it.
The disk usage of docker logs can be seen with the following command

```bash
sudo sh -c "du -ch /var/lib/docker/containers/*/*-json.log"
```

Unused docker objects can be removed with

```bash
sudo docker system prune
```

Once disk space has been made available it might be necessary to restart the server to ensure database connections are correctly restored.

### Mitigation (implemented)

Docker logs are restricted to 500mb per container.

### Mitigation (recommended)

Move the database to a dedicated server. And/Or move Docker onto a seperate file system and use a symlink on the existing filesystem to connect them.

## RapidPro stops sending messages

RapidPro was built to be run as a platform service and as such there are automated systems put in place to prevent abuse. An unidentified aspect of the current system sometimes causes these systems to trigger and the LVCT Workspace on RapidPro gets flagged for sending Spam.

### Identification

No outbound messages will be sent. When trying to manually send a message from RapidPro the UI will show the error,

>*"Sorry, your workspace is currently flagged. To enable sending messages please contact support."*

### Fix

In order to fix this a developer must run a shell in the container and reset the flag on the workspace. This can be done using the sequence of commands below.

```bash
sudo docker exec -it combined_rapidpro_1 /bin/ash
```

Runs an interactive ash session in the container

```bash
source ../venv/bin/activate
```

Activates the virtual environment the application is running in

```bash
./manage.py shell
```

Starts a Django shell with the settings used by the application
Run the python code below in the shell to resolve the issue

```python
from temba.orgs.models import Org
org = Org.objects.filter(slug="lvcthealth")
org.is_flagged = False
org.save()
```

### Mitigation

There is currently no known mitigation for this issue.

## Applications do not start up on docker restart

If Docker or the whole server need to be restarted all the Docker containers will stop running and will not automatically restart. They must be restarted manually.

### Identification

```bash
sudo docker ps
```

shows no containers running

### Fix
Start up all the services (It is recommended to use the order below)

```bash
sudo docker-compose -f combined/compose-combined.yml start elasticsearch contentrepo casepro casepro-celery mailroom courier rapidpro
```

```bash
sudo docker-compose -f combined/compose-combined.yml start bigquery-sync indexer rapidpro-celery rapidpro-beat nginx
```

### Mitigation (recommended)

Configure the services in the docker-compose file to start on server startup
