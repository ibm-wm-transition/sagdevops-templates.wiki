## Getting ready

> IMPORTANT: these instructions are for under-development release 10.3 !!! They will be updated for a GA release.

Make sure you have cloned source code repository with the default templates using `develop` branch:

```bash
git clone -b develop https://github.com/SoftwareAG/sagdevops-templates.git
cd sagdevops-templates
```

First step is to build a custom Command Central Builder image.

## Building the Builder using master repositories on Empower SDC

TODO

## Building the Builder using internal mirrors on AQU servers

The first step is to build your customized builder image. You want to point to the closest
mirror server host with your target release product and fix repositories, as well as pick
TAG's for Command Central server and node. For example:

```bash
cd /path/to/sagdevops-templates/infrastructure

REPO_HOST=aquarius-dae.eur.ad.sag \
REPO_PRODUCT=103oct2018_SIC \
docker-compose -f docker-compose.yml -f staging.yml build
...
Successfully tagged .../commandcentral-builder:10.3
```

## Building product images

To build a Docker image using a default template run `docker-compose build` pointing to the docker-compose.yaml file
in the template folder. For example, for Universal Messaging server run:

```bash
cd /path/to/sagdevops-templates/containers
docker-compose build
...
Successfully tagged daerepository03.eur.ad.sag:4443/ccdevops/universal-messaging:10.3
```

Check the newly created image in the images list:

```bash
docker images
REPOSITORY                                                   TAG  IMAGE ID     CREATED       SIZE
daerepository03.eur.ad.sag:4443/ccdevops/universal-messaging 10.3 e329d3217953 1 minute ago  800MB
```

## Running containers from the built image

Start Command Central server to be able to view and manage container instances

```bash
cd /path/to/sagdevops-templates/containers
docker-compose up -d
```

Open Command Central Web UI at https://`docker-compose port cc 8091`

See your container auto-registered in Command Central as a managed node available for introspection.


## Pushing containers to the registry

```bash
cd /path/to/sagdevops-templates/containers
docker-compose push
```

Next: [[Enabling Docker build support]]