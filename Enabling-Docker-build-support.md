## Getting ready

> NOTE: You must have a template.yaml file that is successfully tested using ./provisionw script

You can add Docker image build support to any template in the library.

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
RUN $CC_HOME/provision.sh

FROM $BASE_IMAGE
ENV SAG_HOME=/opt/softwareag
ENV JAVA_HOME=$SAG_HOME/jvm/jvm/
ENV JRE_HOME=$SAG_HOME/jvm/jvm/jre/

EXPOSE 8092 8093

COPY --from=builder $SAG_HOME/ $SAG_HOME/

# custom entry point
ADD entrypoint.sh $SAG_HOME/
ENTRYPOINT $SAG_HOME/entrypoint.sh
```
