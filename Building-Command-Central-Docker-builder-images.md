> IMPORTANT: these instructions are for Command Central 10.3 (October 2018) release

For building Docker images you need to build custom Command Central Docker builder images.

## Download official Command Central Docker images from the Docker Store

1. Login to [Docker Store](https://store.docker.com)
2. Check out [Command Central](https://store.docker.com/images/softwareag-commandcentral) product
3. Download the Command Central server image:

```bash
docker login
...

docker pull store/softwareag/commandcentral-server:10.3
```

## Getting project source code

Clone source code repository:

```bash
git clone https://github.com/SoftwareAG/sagdevops-templates.git
cd sagdevops-templates
```

Build a custom Command Central Docker builder and base infrastructure images for a target release using
one of the following repository type connections:

1. Connecting to Master repositories on Empower SDC
2. Connection to local mirror repositories hosted in your network
3. Connecting to internal mirror repositories within Software AG network

Currently, the supported releases are: 10.1, 10.2, 10.3 and 10.4

## Building the Builder using MASTER repositories on Empower SDC

Use this option if you plan to run Docker builds on a box that has the Internet access to Empower SDC.

> IMPORTANT: Provide Empower SDC credentials and update `sagdevops-templates/licenses/licenses.zip` file with Software AG licenses for Linux

Build infrastructure images for `10.4` release:

```bash
cd /path/to/sagdevops-templates/infrastructure

CC_TAG=10.4 \
TAG=10.4 \
EMPOWER_USR=you@company.com \
EMPOWER_PSW=empowerPassword \
COMPOSE_FILE=docker-compose.yml:master.yml:${CC_TAG}.master.yml \
docker-compose build --no-cache
...
Successfully tagged softwareag/commandcentral-builder:10.4
```


Build infrastructure images for `10.3` release:

```bash
cd /path/to/sagdevops-templates/infrastructure

CC_TAG=10.3 \
TAG=10.3 \
EMPOWER_USR=you@company.com \
EMPOWER_PSW=empowerPassword \
COMPOSE_FILE=docker-compose.yml:master.yml:${CC_TAG}.master.yml \
docker-compose build --no-cache
...
Successfully tagged softwareag/commandcentral-builder:10.3
```

Build base images for `10.1` release:

```bash
cd /path/to/sagdevops-templates/infrastructure

CC_TAG=10.1 \
TAG=10.1 \
EMPOWER_USR=you@company.com \
EMPOWER_PSW=empowerPassword \
COMPOSE_FILE=docker-compose.yml:master.yml:${CC_TAG}.master.yml \
docker-compose build --pull --no-cache
...
Successfully tagged softwareag/commandcentral-builder:10.1
```

Use `docker images` command to list generated images.

## Building the Builder using MIRROR repositories on your network

Use this option if you plan to run Docker builds on a box that has access to Command Central Mirror repositories.

> IMPORTANT: Provide Mirror repository URLs, credentials and update `sagdevops-templates/licenses/licenses.zip` file with Software AG licenses for Linux.

For the example, build Command Central Docker builder that will use the product and fix mirror repositories hosted on Platform Manager listening at `http://CCHOST:8092` and Command Central bootstrap installers hosted on `http://CCHOST:8090`:

```bash
cd /path/to/sagdevops-templates/infrastructure

TAG=10.1 \
REPO_USERNAME=Administrator \
REPO_PASSWORD=manage \
REPO_PRODUCT_URL=http://CCHOST:8092/products-10.1/repository \
REPO_FIX_URL=http://CCHOST:8092/fix-fixes-10.1/repository \
docker-compose build
...
Successfully tagged softwareag/commandcentral-builder:10.1
```


## Building the Builder using Software AG internal mirrors on AQU servers

Point to the closest internal mirror server host and a sandbox on the AQU server.
For example, build infrastructure images for `10.3`:

```bash
cd /path/to/sagdevops-templates/infrastructure

CC_TAG=10.3 \
TAG=10.3 \
REPO_PRODUCT_URL=http://aquarius-dae.eur.ad.sag/dataserve103oct2018_SIC/repository/ \
REPO_FIX_URL=http://aquarius-dae.eur.ad.sag/updates/GA_Fix_Repo \
COMPOSE_FILE=docker-compose.yml:staging.yml:${CC_TAG}.staging.yml \
docker-compose build
...
Successfully tagged softwareag/commandcentral-builder:10.3
```

For `10.1` release:

```bash
CC_TAG=10.1 \
TAG=10.1 \
COMPOSE_FILE=docker-compose.yml:staging.yml:${CC_TAG}.staging.yml \
docker-compose build
...
Successfully tagged softwareag/commandcentral-builder:10.1
```

For `10.5` release:

```bash
CC_TAG=10.5 \
TAG=10.5 \
REPO_PRODUCT_URL=http://aquarius-dae.eur.ad.sag/dataserve105oct2019_SIC/repository/ \
REPO_FIX_URL=http://aquarius-dae.eur.ad.sag/updates/GA_Fix_Repo \
COMPOSE_FILE=docker-compose.yml:staging.yml:${CC_TAG}.staging.yml \
docker-compose build
...
Successfully tagged softwareag/commandcentral-builder:10.5
```

List images using `docker images` command.