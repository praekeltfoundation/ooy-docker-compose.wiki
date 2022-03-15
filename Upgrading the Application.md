# Upgrades

[RapidPro](#rapidpro)  
[CasePro](#casepro)  
[Content Repo](#content-repo)  

## RapidPro

When upgrading RapidPro please take into account their versioning practices and upgrade recommendations <https://github.com/rapidpro/rapidpro#versioning-in-rapidpro>. Always upgrade to a stable release.

LVCT is running RapidPro using Praekelt.org's Docker images. So confirm that the version you wish to upgrade to for each component has been built and pushed to Docker Hub (or GitHub Container Repository in future)
We are currently working on the 7.0 release upgrade which has some significant changes to the Docker build process

### Docker Hub repositories

* Rapidpro - <https://hub.docker.com/r/praekeltfoundation/rapidpro/tags>
* Mailroom - <https://hub.docker.com/r/praekeltfoundation/mailroom/tags>
* Courier - <https://hub.docker.com/r/praekeltfoundation/courier/tags>
* Indexer - <https://hub.docker.com/r/praekeltfoundation/rp-indexer/tags>

### Dockerfiles

* Rapidpro - <https://github.com/praekeltfoundation/rapidpro-docker>
* Mailroom - <https://github.com/praekeltfoundation/mailroom-docker>
* Courier - <https://github.com/praekeltfoundation/courier-docker>
* Indexer - <https://github.com/praekeltfoundation/rp-indexer-docker>

### Notes

* Always compare the settings file for the new version to the settings file for your current version. Take note of any environment variables that need to be added or that may have changed.
* Always review the ChangeLog entries for the versions you will be progressing through and address any infrastructure upgrades that might be necessary (<https://github.com/rapidpro/rapidpro/blob/main/CHANGELOG.md>)
* Always take a backup of the database and test the upgrade process in a test environment first.
* Identify the version number for each component that makes up the stable release you are moving to <https://github.com/rapidpro/rapidpro#stable-versions>

### Process

1. Stop the rapidpro, rapidpro-celery, rapidpro-beat, mailroom, courier and indexer containers with

```bash
sudo docker-compose -f combined/compose-combined.yml stop rapidpro rapidpro-celery rapidpro-beat mailroom courier indexer
```

2. Change the image tag used by the mailroom service in the compose file to use the new version
3. Edit the docker-compose file (compose-combined) and change the startup command for mailroom to ensure it starts up without any workers

```yaml
["mailroom", "--address", "0.0.0.0", "-batch-workers", "0", "-handler-workers", "0"]
```

4. Start mailroom service with

```bash
sudo docker-compose -f combined/compose-combined.yml up -d mailroom
```

5. Change the image tag used by the rapidpro service in the compose file to use the new version and make any necessary changes to environment variables
6. Start the rapidpro service in order to run the database migrations

```bash
sudo docker-compose -f combined/compose-combined.yml up -d rapidpro
```

7. Tail the logs to confirm that the migrations have completed successfully

```bash
sudo docker-compose -f combined/compose-combined.yml logs -f rapidpro
```

8. Stop mailroom

```bash
sudo docker-compose -f combined/compose-combined.yml stop mailroom
```

9. Edit the docker-compose file again to set the mailroom startup command back to what it was

```yaml
["mailroom", "--address", "0.0.0.0"]
```

10. Restart mailroom

```bash
sudo docker-compose -f combined/compose-combined.yml up -d mailroom
```

11. Change the image tag used by the courier service in the compose file to use the new version
12. Change the image tag used by the indexer service in the compose file to use the new version
13. Change the image tag used by the rapidpro-celery and rapidpro-beat services in the compose file to use the new version and make any necessary changes to environment variables
14. Start up the extra services again

```bash
sudo docker-compose -f combined/compose-combined.yml up -d courier indexer rapidpro-celery rapidpro-beat
```

15. You may need to restart the nginx service if RapidPro doesn't load in a browser

```bash
sudo docker-compose -f combined/compose-combined.yml restart nginx
```

## Casepro

LVCT is running Casepro using Praekelt.org's Docker images. So confirm that the version you wish to update to has been built and pushed to Docker Hub (or GitHub Container Repository in future)
<https://hub.docker.com/r/praekeltfoundation/casepro-docker>

### Notes

* Always compare the settings file for the new version to the settings file for your current version. Take note of any environment variables that need to be added or that may have changed.
* Always review the ChangeLog entries for the versions you will be progressing through and address any infrastructure upgrades that might be necessary (<https://github.com/rapidpro/casepro/blob/main/CHANGELOG.md>)
* Always take a backup of the database and test the upgrade process in a test environment first.

### Process

1. Stop the casepro and casepro-celery containers with

```bash
sudo docker-compose -f combined/compose-combined.yml stop casepro casepro-celery
```

2. Change the image tag used by the casepro service in the compose file to use the new version and make any necessary changes to environment variables
3. Start the casepro service in order to run the database migrations

```bash
sudo docker-compose -f combined/compose-combined.yml up -d casepro
```

4. Tail the logs to confirm that the migrations have completed successfully

```bash
sudo docker-compose -f combined/compose-combined.yml logs -f casepro
```

5. Change the image tag used by the casepro-celery service in the compose file to use the new version and make any necessary changes to environment variables
6. Start up the celery again

```bash
sudo docker-compose -f combined/compose-combined.yml up -d courier indexer casepro-celery
```

7. You may need to restart the nginx service if Casepro doesn't load in a browser

```bash
sudo docker-compose -f combined/compose-combined.yml restart nginx
```

## Content Repo

The Content Repo application is built and maintained by Praekelt.org. So confirm that the release you wish to update to has been built and is available in GitHub Container Repository

### Notes

* Always compare the settings file for the new version to the settings file for your current version. Take note of any environment variables that need to be added or that may have changed.
* Always take a backup of the database and test the upgrade process in a test environment first.

### Process

1. Stop the contentrepo container with

```bash
sudo docker-compose -f combined/compose-combined.yml stop contentrepo
```

2. Change the image tag used by the contentrepo service in the compose file to use the new version and make any necessary changes to environment variables
3. Start the contentrepo service in order to run the database migrations

```bash
sudo docker-compose -f combined/compose-combined.yml up -d contentrepo
```

4. Tail the logs to confirm that the migrations have completed successfully

```bash
sudo docker-compose -f combined/compose-combined.yml logs -f contentrepo
```

5. You may need to restart the nginx service if Casepro doesn't load in a browser

```bash
sudo docker-compose -f combined/compose-combined.yml restart nginx
```
