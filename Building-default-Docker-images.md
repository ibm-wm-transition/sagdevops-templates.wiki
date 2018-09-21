> IMPORTANT: these instructions are for 10.3 release

## Download Command Central Docker images from Docker Store

1. Login to [Docker Store](https://store.docker.com)
2. Check out [Command Central](https://store.docker.com/images/softwareag-commandcentral) product
3. Download the Command Central server image to your box:

```bash
docker login
...

docker pull store/softwareag/commandcentral-server:10.3
```

## Getting project source code

Clone source code repository using the `develop` branch:

```bash
git clone -b develop https://github.com/SoftwareAG/sagdevops-templates.git
cd sagdevops-templates
```

Build a custom Command Central Builder image for a specific release using
one of the following repository type connections:

1. Connecting to Master repositories on Empower SDC
2. Connection to local mirror repositories hosted in your network
3. Connecting to internal mirror repositories within Software AG network

## Building the Builder using Master repositories on Empower SDC

> NOTE: Use this option if you plan to run Docker builds on a box that has the Internet access to Empower SDC

> IMPORTANT: Provide Empower SDC credentials and update `sagdevops-templates/licenses/licenses.zip` file with Software AG licenses for Linux OS

Build base images for `10.3` release:

```bash
cd /path/to/sagdevops-templates/infrastructure

TAG=10.3 \
EMPOWER_USR=you@company.com \
EMPOWER_PSW=empowerPassword \
docker-compose -f docker-compose.yml -f 10.3.master.yml build
...
Successfully tagged softwareag/commandcentral-builder:10.3
```

Build base images for `10.1` release:

```bash
cd /path/to/sagdevops-templates/infrastructure

TAG=10.1 \
EMPOWER_USR=you@company.com \
EMPOWER_PSW=empowerPassword \
docker-compose -f docker-compose.yml -f 10.1.master.yml build
...
Successfully tagged softwareag/commandcentral-builder:10.1
```

Use `docker images` command to list generated images.

## Building the Builder using Mirrors on your network

> NOTE: Use this option if you plan to run Docker builds on a box that has access to Command Central Mirror repositories

> IMPORTANT: Provide Mirror repository URLs, credentials and update `sagdevops-templates/licenses/licenses.zip` file with Software AG licenses for Linux OS.

For the example, 

```bash
cd /path/to/sagdevops-templates/infrastructure

TAG=10.1 \
REPO_USERNAME=Administrator \
REPO_PASSWORD=manage \
REPO_PRODUCT_URL=http://CCHOST:8092/products-10.1/repository \
REPO_FIX_URL=http://CCHOST:8092/fix-fixes-10.1/repository \
CC_INSTALLER_URL=http://CCHOST:8090/cce/provisioning/bootstrap/installers \
CC_INSTALLER=cc-def-10.1-fix12-lnxamd64 \
docker-compose -f docker-compose.yml build
...
Successfully tagged softwareag/commandcentral-builder:10.3
```


## Building the Builder using internal mirrors on AQU servers

Point to the closest internal mirror server host and a sandbox.
For example, build infrastructure images for `10.3` and `10.1 releases:

```bash
cd /path/to/sagdevops-templates/infrastructure
export REPO_HOST=aquarius-dae.eur.ad.sag

docker-compose -f docker-compose.yml -f staging.yml -f 10.3.staging.yml build
...
Successfully tagged softwareag/commandcentral-builder:10.3

docker-compose -f docker-compose.yml -f staging.yml -f 10.1.staging.yml build
...
Successfully tagged softwareag/commandcentral-builder:10.1
```

List images using `docker images` command.

## Building product images

Build container images using `docker-compose build` command, optionally specifying one or more container images to build. For example, to build the Universal Messaging container image run:

```bash
cd /path/to/sagdevops-templates/containers
docker-compose build universal-messaging
...
Successfully tagged softwareag/universal-messaging:10.3
```

See newly created images using `docker images` command:

```bash
docker images
REPOSITORY                                                   TAG  IMAGE ID     CREATED         SIZE
softwareag/universal-messaging                               10.3 8dde63d09fe4 12 minutes ago  803MB
```

### Known issues

1. Error messages during the container build

During the build you will see the following errors in the log:

```
ERROR #17    [SPMJOBE0003] Job 3 failed!
com.softwareag.platform.management.provision.impl.RestartPlatformManagerException: Platform Manager will be restarted.
```

```
ERROR #      [CCEMONE0021] Error polling SPM node [node]. Node Status will be set to OFFLINE and the Runtime State for all instances of the node will be set to UNKNOWN.
javax.ws.rs.ProcessingException: java.net.ConnectException: Connection refused (Connection refused)
```

Platform Manager restart is expected after plugin or fix installation and is not an error.
Please ignore these error messages. They are part of the normal flow.
They will be removed in a future release.

2. Error messages during the container build or run

The following messages are observed during building or running `microservices-runtime` and `integration-server` containers:

```
WARN  #00000 Product with id "integrationServer" was not found.
com.softwareag.platform.management.common.exceptions.InvalidProductException: integrationServer is an unknown product.
```
or
```
WARN  #00000 Product with id "MSC" was not found.
com.softwareag.platform.management.common.exceptions.InvalidProductException: MSC is an unknown product.
```

These messages are warnings and can be ignored.
They will be removed in a future release.

## Running containers

Launch containers using `docker-compose up` command. Optionally specify the container name to run. For example, launch Universal Messaging container:

```bash
cd /path/to/sagdevops-templates/containers
docker-compose up -d universal-messaging
```

Open Command Central Web UI at https://`docker-compose port cc 8091`

See your container auto-registered in Command Central as a managed node available for introspection.


## Pushing images to the Docker registry

> IMPORTANT: create appropriate repositories on your Docker registry before you pushing images

Point to a remote Docker registry and organization using `REG` environment variable, the build and push your images, for example:

```bash
export REG=myregistory:4443/sagdevops

cd /path/to/sagdevops-templates/containers
docker-compose build universal-messaging
docker-compose push universal-messaging

cd /path/to/sagdevops-templates/infrastructure
docker-compose build ...
docker-compose push
```

Now you can use these images from other hosts.

Next: [[Enabling Docker build support]]