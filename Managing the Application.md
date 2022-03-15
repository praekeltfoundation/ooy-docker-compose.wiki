# Managing the Application

## Running applications

Any application (or "service" in docker-compose terminology) listed in the compose file can be run using the service name:

```bash
sudo docker-compose -f combined/compose-combined.yml up -d <service name>
```

for example, the command below would run the Celery container for the Casepro installation and then detach from it:

```bash
sudo docker-compose -f combined/compose-combined.yml up -d casepro-celery
```

Note that some applications are configured to be dependent on other services, starting these applications will also start the applications they are dependant on.

## Logs

Logs for a service can be viewed with

```bash
sudo docker-compose -f combined/compose-combined.yml logs -f <service name>
```

>**Note**: limitations on the server storage space have required restrictions to be placed on the log sizes. Only one log file is allowed per container and log files can be a maximum of 500mb. Once a file reaches that limit it is "rotated". This means all previous data in the logs is lost.

## Stop containers

Application containers can be stopped with

```bash
sudo docker-compose -f combined/compose-combined.yml stop <service name>
```
