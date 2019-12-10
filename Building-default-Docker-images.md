## Getting ready

Make sure you complete [[Building Command Central Docker builder images]] steps first.

## Building product images

Build container images using `docker-compose build` command, optionally specifying one or more container images to build. For example, to build the Universal Messaging container image run:

```bash
cd /path/to/sagdevops-templates/containers
CC_TAG=10.5 TAG=10.5 docker-compose build universal-messaging
...
Successfully tagged softwareag/universal-messaging:10.5
```

See newly created images using `docker images` command:

```bash
docker images
REPOSITORY                                                   TAG  IMAGE ID     CREATED         SIZE
softwareag/universal-messaging                               10.5 8dde63d09fe4 12 minutes ago  803MB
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
CC_TAG=10.5 TAG=10.5 docker-compose up -d universal-messaging
```

Open Command Central Web UI at https://`docker-compose port cc 8091`

See your container auto-registered in Command Central as a managed node available for introspection.


## Pushing images to the Docker registry

> IMPORTANT: create appropriate repositories on your Docker registry before you pushing images

Point to a remote Docker registry and organization using `REG` environment variable, the build and push your images, for example:

```bash
export REG=my.registry:4443/sagdevops

cd /path/to/sagdevops-templates/containers
docker-compose build universal-messaging
docker-compose push universal-messaging

cd /path/to/sagdevops-templates/infrastructure
docker-compose build ...
docker-compose push
```

Now you can use these images from other hosts.

Next: [[Creating new Docker images]]
