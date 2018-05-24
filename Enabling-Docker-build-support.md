## Getting ready

> NOTE: You must have a template.yaml file that is successfully tested using ./provisionw script

You can add default Docker image build support to any template in the library.

We need to create:

* Dockerfile
* entrypoint.sh script

## Creating Dockerfile

The Dockerfile is the main artifact that drives Docker image creation. It is required to run the build.

Create `Dockerfile` in the template folder with the following minimal content:

```Dockerfile
ARG TAG=10.3
ARG BUILDER_IMAGE=daerepository03.eur.ad.sag:4443/ccdevops/commandcentral-builder:$TAG
ARG BASE_IMAGE=centos:7
FROM $BUILDER_IMAGE as builder

# apply default template from the library using its alias
# RUN $CC_HOME/provision.sh sag-xxx-xxx

# apply ./template.yml
RUN $CC_HOME/provision.sh

FROM $BASE_IMAGE
ENV SAG_HOME=/opt/softwareag
ENV JAVA_HOME=$SAG_HOME/jvm/jvm/
ENV JRE_HOME=$SAG_HOME/jvm/jvm/jre/

EXPOSE 8092 8093

COPY --from=builder $SAG_HOME/ $SAG_HOME/

# custom entry point
# ADD entrypoint.sh $SAG_HOME/
# ENTRYPOINT $SAG_HOME/entrypoint.sh
```

> IMPORTANT: The Command Central Builder image `$TAG` controls the target release of your product image

Things to add:

* ENV variables necessary for your product to run and allow customization
* EXPOSE ports that your product runtime opens up
* Required OS packages
* Healthchecks

## Adding entrypoint script

Your container needs a script that will start the main container process. Such script may already exist.
For example, for Common Platform based products it is `$SAG_HOME/profiles/<name>/bin/console.sh`
However, you may want to provide customized startup script for your container.

Things to handle within entrypoint script:

* Processing $ENV variables and performing dynamic product re-configuration
* Starting the main process
* Redirecting logs to stdout, if this is not done via logging configuration

Create `entrypoint.sh` file 

```bash
# required for managed containers!
# start and optionally register this node SPM with $CC_SERVER if $CC_AUTO_REGISTER=1
$SAG_HOME/register.sh

# start the main java process
$JAVA_HOME/bin/java ....
```

Make sure the `entrypoint.sh` script is added and used in your Dockerfile

```Dockerfile
# custom entry point
ADD entrypoint.sh $SAG_HOME/
ENTRYPOINT $SAG_HOME/entrypoint.sh
```


