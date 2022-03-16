# What is ooy-docker-compose

Docker-compose file  (named compose-combined.yaml) for the deployments of RapidPro (and additional components), Casepro, Content Repository and Big Query sync script for One 2 One Youth (LVCT). The docker-compose file also runs an Nginx container to direct traffic to the various applications.

The files are used on the LVCT hosts to deploy the production instances.

All services are configured to send error reports to Sentry  (excl. ElasticSearch and Nginx).

Python script to run as an AGI command in the Asterisk dialplan and make calls to RapidPro's API

## Environment Variables

Most configuration settings for the applications are provided through environment variables in the Docker compose file named compose-combined.yaml. Any sensitive variables have been redacted in this repository but any that are safe for public view are listed.

## RapidPro

RapidPro is a Django application that allows anyone to build interactive messaging systems over multiple different channels <http://rapidpro.github.io/rapidpro/>

### RapidPro Components

RapidPro requires additional applications to be running in order to process messages and flows.
The detail for these can be found in the RapidPro documentation <http://rapidpro.github.io/rapidpro/docs>
The additional applications running for LVCT are:

* Courier (<http://rapidpro.github.io/rapidpro/docs/courier/>)
* Mailroom (<http://rapidpro.github.io/rapidpro/docs/mailroom/>)
* Indexer (<http://rapidpro.github.io/rapidpro/docs/indexer/>)

### External services required for RapidPro

* PostgreSQL database >= v9.6
* Redis host
* ElasticSearch
* AWS S3 storage bucket
* Email server

## Casepro

Casepro is a Case management dashboard built on Django that allows operators to manage and respond to messages from customers (<https://github.com/rapidpro/casepro/wiki>)
Note: Casepro is configured with a wildcard domain because it creates a new subdomain for each organisation configured.

### External services required for CasePro

* PostgreSQL database >= v9.6
* Redis host
* Email server

## Content Repository

The Content Repository is a Wagtail project developed by Praekelt.org to improve the content management experience for maintainers of messaging systems.

### External services required for Content Repository

* PostgreSQL database >= v9.6
* Redis host

## Big Query sync script

The Big Query sync script is a small Python application that pulls data from the RapidPro API and the Content Repository and pushes it to Google Big Query for analysis and reporting

### External services required for Big Query sync script

* Google Big Query account

## Nginx

An Nginx webserver is set up in the docker-compose file, it uses the included nginx.conf file for it's configuration. It's purpose is to route traffic to the correct containers based on the requested url. It will also serve media and static files directly from the containers.

### Setup Notes

Ports 80 and 443 needed to be exposed on the host server and firewall to allow requests through.

## ElasticSearch

An ElasticSearch container required to make use of RapidPro's search features.

### Setup Notes

In order to run ElasticSearch in a Docker container the `vm.max_map_count` on the host server had to be modified. Details of this can be found here <https://www.elastic.co/guide/en/elasticsearch/reference/current/docker.html#_set_vm_max_map_count_to_at_least_262144>

## PostgreSQL

A PostgreSQL v10.19 server is running on the host machine containing the databases for RapidPro, Casepro and Content Repository.

### Setup Notes

The firewall should block external access to the port used by PostgreSQL
In order to allow containers on the host machine to connect to the database server some changes had to be made to the configuration of PostgreSQL.

* Allow connections from the Docker network by adding `host  all  all  172.16.0.0/12  md5` to `/etc/postgresql/10/main/pg_hba.conf`
* Added `listen_addresses = '10.0.10.4'` to `/etc/postgresql/10/main/postgresql.conf`
* The database extensions required by the Casepro and RapidPro databases had to be added to each database manually (restoring the database from a dump did not add them)

## Redis

Many of the applications use a Redis server on the host machine for caching and/or as their broker for Celery.
Note: Separate applications can connect to the same Redis host but should use different database ids.

### Setup Notes

A configuration change was required in order for the Docker containers to be able to connect to the Redis server. `bind 0.0.0.0` was added to `/etc/redis/redis.conf`.
The firewall should block external access to the port being used by Redis
