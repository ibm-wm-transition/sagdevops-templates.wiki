## Getting ready

> IMPORTANT: all templates that include Dockerfile allow to build default Docker images

Make sure you have cloned source code repository with the default templates:

```bash
git clone -b develop --recursive https://github.com/SoftwareAG/sagdevops-templates.git
cd sagdevops-templates
```

Specify which target release you need to build images for by setting
environment variables specified in the `<major.minor>.env` file.
Currently supported releases are 10.3, 10.2 and 10.1.
For example to build 10.2 images run this:

```bash
. ./10.2.env
```

If you are on Windows set at least these two variables manually:

```bash
set TAG=10.2
set FIXES=ALL
```

## Building default images

To build a Docker image using a template run `docker-compose build` from the template folder.
For example, for Universal Messaging server run:

```bash
cd templates/sag-um-server
docker-compose build
...
Successfully tagged daerepository03.eur.ad.sag:4443/ccdevops/universal-messaging:10.2
```

Check the newly created image in the images list:

```bash
docker images
REPOSITORY                                                   TAG  IMAGE ID     CREATED       SIZE
daerepository03.eur.ad.sag:4443/ccdevops/universal-messaging 10.2 e329d3217953 1 minute ago  1.19GB
```

## Running containers from the built image

You can test run the container that was built by running:

```bash
docker-compose up -d node
docker-compose logs -f
...
node_1       | [Wed May 23 23:30:33 UTC 2018] [main] [com.pcbsys.nirvana.server] - Startup: Realm Server Startup sequence completed
```

Your test container is up and running!

## Tagging images and running containers

You can tag and push the image to your registry

```bash
docker tag daerepository03.eur.ad.sag:4443/ccdevops/universal-messaging:10.2 myregistry:5000/softwareag/um:10.2
docker push myregistry:5000/softwareag/um:10.2
```

Run the container on another Docker host using your registry image:

```bash
docker run -d -p 9000:9000 -e CC_AUTO_REGISTER=0  myregistry:5000/softwareag/um:10.2
```

Check running container status and ports

```bash
docker ps
CONTAINER ID        IMAGE                                                                  COMMAND                  CREATED             STATUS              PORTS                                                                                 NAMES
a13b7d2b1c4f        myregistry:5000/softwareag/um:10.2                                     "/bin/sh -c $SAG_HOM…"   4 seconds ago       Up 3 seconds        0.0.0.0:8092->8092/tcp, 0.0.0.0:9000->9000/tcp, 8093/tcp                              stoic_bartik
```
Your container is up and running!

Next: [[Enabling Docker build support]]