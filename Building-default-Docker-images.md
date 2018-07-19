## Getting ready

> IMPORTANT: these instructions are for under-development release 10.3 !!! They will be updated for a GA release.

Make sure you have cloned source code repository with the default templates using `develop` branch:

```bash
git clone -b develop --recursive https://github.com/SoftwareAG/sagdevops-templates.git
cd sagdevops-templates
```

## Building the Builder

The first step is to build your customized builder image. You want to point to the closest
mirror server host with your target release product and fix repositories, as well as pick
TAG's for Command Central server and node. For example:

```bash
# The target release
export TAG=10.3
# Closet AQU server
export REPO_HOST=aquarius-dae.eur.ad.sag
# Product sandbox that must match the release $TAG
export REPO_PRODUCT=SuiteTest
# Fix repo that must includes fixes for the release $TAG
export REPO_FIX=GA_Fix_Repo
# Command Central node image tag, must match release $TAG
export CC_NODE_IMAGE=daerepository03.eur.ad.sag:4443/ccdevops/commandcentral-node:10.3.0.0.44

# Command Central server image tag, could be the same or NEWER that $TAG
export CC_TAG=10.3.0.0.44
```

Now build the builder image with 10.3 tag

```bash
docker-compose build cc
...
Successfully tagged daerepository03.eur.ad.sag:4443/ccdevops/commandcentral-builder:10.3
```

## Building product images

To build a Docker image using a default template run `docker-compose build` pointing to the docker-compose.yaml file
in the template folder. For example, for Universal Messaging server run:

```bash
docker-compose -f templates/sag-um-server/docker-compose.yml build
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
docker-compose up -d cc
```

Open Command Central Web UI at https://`docker-compose port cc 8091`

Run the container that was built:

```bash
docker-compose -f templates/sag-um-server/docker-compose.yml up -d
```

See your container auto-registered in Command Central as a managed node available for introspection.


## Tagging images and running containers

You can tag and push the image to your registry

```bash
docker tag daerepository03.eur.ad.sag:4443/ccdevops/universal-messaging:10.3 myregistry:5000/softwareag/um:10.3
docker push myregistry:5000/softwareag/um:10.3
```

Run the container on another Docker host using your registry image:

```bash
docker run -d -p 9000:9000 -e CC_AUTO_REGISTER=0  myregistry:5000/softwareag/um:10.3
```

Check running container status and ports

```bash
docker ps
CONTAINER ID        IMAGE                                                                  COMMAND                  CREATED             STATUS              PORTS                                                                                 NAMES
a13b7d2b1c4f        myregistry:5000/softwareag/um:10.3                                     "/bin/sh -c $SAG_HOM…"   4 seconds ago       Up 3 seconds        0.0.0.0:8092->8092/tcp, 0.0.0.0:9000->9000/tcp, 8093/tcp                              stoic_bartik
```
Your container is up and running!

Next: [[Enabling Docker build support]]