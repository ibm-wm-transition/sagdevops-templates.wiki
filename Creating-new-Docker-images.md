## Getting started

> IMPORTANT: make sure you can build default container images from this project before adding new ones

To build a new Docker image you need to create:

* Dockerfile
* entrypoint.sh

Create a new folder under `/path/to/sagdevops-templates/containers` folder with the name of your new Docker image, for example `my-image`:

```
containers/
  my-image/        # folder for the new image
    Dockerfile     # need to create
    entrypoint.sh  # need to create
```

## Creating Dockerfile

The Dockerfile is required to run the Docker build.

Create `Dockerfile` in the `containers\my-image` folder with the following minimal content:

```Dockerfile
ARG BUILDER_IMAGE
ARG BASE_IMAGE
FROM $BUILDER_IMAGE as builder
ARG TEMPLATE=<TEMPLATE_ALIAS>

# apply default template from the library using its alias
RUN $CC_HOME/provision.sh $TEMPLATE && $CC_HOME/cleanup.sh

FROM $BASE_IMAGE
COPY --from=builder --chown=1724:1724 $SAG_HOME/ $SAG_HOME/

# ports
# EXPOSE 8092 8093
# custom entry point
# ADD entrypoint.sh $SAG_HOME/
# ENTRYPOINT $SAG_HOME/entrypoint.sh
```

> IMPORTANT: Replace `<TEMPLATE_ALIAS>` with the template alias from the template library, e.g. `sag-spm-config`

At some point you will likely add additional instructions to the `Dockerfile`:

* ENV variables necessary for your product to run or to allow customization
* EXPOSE ports that your product runtime opens up
* HEALTHCHECK for testing container health
* VOLUME for persisted data
* ENTRYPOINT, see below

## Creating entrypoint.sh script

Your container needs a script that will start the main container process. Such script may already exist.
For example, for Common Platform based products it is `$SAG_HOME/profiles/<name>/bin/console.sh`
However, you may want to provide a customized startup script for your container.

Create `entrypoint.sh` script in the `containers\my-image` folder: 

```bash
# required for managed containers!
# start and optionally register this node SPM with $CC_SERVER if $CC_AUTO_REGISTER=1
$SAG_HOME/register.sh

# start the main java process
$JAVA_HOME/bin/java ....
```

Make sure the `entrypoint.sh` is added and used in your Dockerfile

```Dockerfile
# custom entry point
ADD entrypoint.sh $SAG_HOME/
ENTRYPOINT $SAG_HOME/entrypoint.sh
```

What to handle within `entrypoint.sh` script:

* Processing $ENV variables and performing dynamic container runtime re-configuration
* Starting the main process
* Redirecting logs to stdout, if this is not done via logging configuration

## Building the Docker image

Add the new container image context to the `containers\docker-compose.yml` file:

```yml
  my-image:
    image: ${REG:-softwareag}/my-image:${TAG:-10.3}
    build:
      context: my-image/
      args:
        - BUILDER_IMAGE=${REG:-softwareag}/commandcentral-builder:${TAG:-10.3}
        - BASE_IMAGE=${REG:-softwareag}/java:${TAG:-10.3}
```

Build the image using `docker-compose`:

```bash
cd /path/to/sagdevops-templates/containers
docker-compose build my-image
```

## Unit testing the Docker image

Templates in the default library come with `test.sh` smoke test scripts. To ensure the built image is functional, use this test to run as part of the Docker image build. Modify Dockerfile `RUN` instruction to invoke the `test.sh` script:

```Dockerfile
RUN $CC_HOME/provision.sh $TEMPLATE && \
    $CC_HOME/profiles/CCE/data/templates/composite/$TEMPLATE/test.sh && \
    $CC_HOME/cleanup.sh
```

> IMPORTANT: the `$CC_HOME/profiles/CCE/data/templates/composite/$TEMPLATE/test.sh` must exist in the commandcenter-builder image

Now `docker-compose build my-image` will build and unit test the image.

## Running and testing the container

```bash
cd /path/to/sagdevops-templates/containers
docker-compose up -d my-image
docker-compose ps
docker-compose logs -f my-image
```

Test the product with the running container, for example, call the product REST API:

```bash
curl -u Administrator:manage http://`docker-compose port my-image 8092`/spm/
```
