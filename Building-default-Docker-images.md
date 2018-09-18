> IMPORTANT: these instructions are for 10.3 release

## Download Command Central Docker images

1. Login to [Docker Store](https://store.docker.com)
2. Check out [Command Central](https://store.docker.com/images/softwareag-commandcentral) image
3. Verify you can access the images from your box:

```bash
docker login
...

docker pull store/softawreag/commandcentral-server:10.3
```

## Getting project source code

Make sure you have cloned source code repository with the default templates using `develop` branch:

```bash
git clone -b develop https://github.com/SoftwareAG/sagdevops-templates.git
cd sagdevops-templates
```

The first step is to build a custom Command Central Builder image for a specific release.

## Building the Builder using master repositories on Empower SDC

> NOTE: Use this option if you plan to run Docker builds on a box that has internet access to Empower SDC

> IMPORTANT: You must provide Empower SDC credentials and a URL accessible .zip file with Software AG licenses

Build base images for `10.3` release by providing Empower SDC credentials and URL to a .zip file with Software AG license keys:

```bash
cd /path/to/sagdevops-templates/infrastructure

TAG=10.3 \
REPO_USERNAME=you@company.com \
REPO_PASSWORD=empowerPassword \
LICENSES_URL=http://host/licenses.zip \
docker-compose -f docker-compose.yml -f 10.3.master.yml build
...
Successfully tagged softwareag/commandcentral-builder:10.3
```

Build base images for `10.1` release:

```bash
cd /path/to/sagdevops-templates/infrastructure

TAG=10.1 \
REPO_USERNAME=you@company.com \
REPO_PASSWORD=empowerPassword \
LICENSES_URL=http://host/licenses.zip \
docker-compose -f docker-compose.yml -f 10.1.master.yml build
...
Successfully tagged softwareag/commandcentral-builder:10.1
```

List infrastructure images using `docker images` command.

## Building the Builder using custom mirrors on your network

> NOTE: Use this option if you plan to run Docker builds on a box that has access to Command Central MIRROR repositories

> IMPORTANT: You must provide MIRROR repository URLs, credentials and a URL accessible .zip file with Software AG licenses


```bash
cd /path/to/sagdevops-templates/infrastructure

TAG=10.3 \
REPO_USERNAME=Administrator \
REPO_PASSWORD=manage \
REPO_PRODUCT_URL=http://CCHOST:8092/products-10.3/repository \
REPO_FIX_URL=http://CCHOST:8092/fix-fixes-10.3/repository \
CC_INSTALLER_URL=http://CCHOST:8090/cce/provisioning/bootstrap/installers \
CC_INSTALLER=cc-def-10.3-fix1-lnxamd64 \
LICENSES_URL=http://host/licenses.zip \
docker-compose -f docker-compose.yml build
...
Successfully tagged softwareag/commandcentral-builder:10.3
```


## Building the Builder using internal mirrors on AQU servers

Point to the closest internal mirror server host and a sandbox.
For example, build infrastructure images for `10.3` release:

```bash
cd /path/to/sagdevops-templates/infrastructure

REPO_HOST=aquarius-dae.eur.ad.sag \
REPO_PRODUCT=103oct2018_SIC \
docker-compose -f docker-compose.yml -f staging.yml build
...
Successfully tagged softwareag/commandcentral-builder:10.3
```

List images using `docker images` command:

```bash
docker images
REPOSITORY                                                       TAG                 IMAGE ID            CREATED             SIZE
softwareag/commandcentral-builder                                10.3                4afdd57372c5        20 minutes ago      1.56GB
softwareag/commandcentral-node                                   10.3                4a7783a519ff        22 minutes ago      837MB
<none>                                                           <none>              05ba94852839        23 minutes ago      1.4GB
softwareag/java                                                  10.3                b9b27276a4ef        34 minutes ago      363MB
softwareag/base                                                  10.3                f31e3379f021        34 minutes ago      200MB
store/softwareag/commandcentral-server                           10.3                7ded9b5fc0d9        2 days ago          936MB
centos                                                           7                   5182e96772bf        6 weeks ago         200MB
```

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


## Pushing containers to the registry

```bash
cd /path/to/sagdevops-templates/containers
docker-compose push universal-messaging
```

Next: [[Enabling Docker build support]]