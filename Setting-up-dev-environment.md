## Getting ready

There are two options to set up a local dev and test environment:

1. Build all the infrastructure images locally
2. Download infrastructure images prepared by somebody else in your organization

### Building your own infrastructure images

See [[Building Command Central Docker builder images]]

### Downloading infrastructure images from a Docker repository

Point to the internal Docker repository that contains the infrastructure images and pull them. 
For example:

```bash
cd /path/to/sagdevops-templates

# images and tag for Command Central core images
export CC_TAG=10.3
export CC_REG=daerepository03.eur.ad.sag:4443/ccdevops
export TAG=10.3
export REG=daerepository03.eur.ad.sag:4443/sagdevops

export REPO_PRODUCT_URL=http://aquarius-dae.eur.ad.sag/dataserve103oct2018_SIC/repository
export REPO_PRODUCT_NAME=products
export REPO_FIX_URL=http://aquarius-va.ame.ad.sag/updates/QARepo
export REPO_FIX_NAME=fixes
export LICENSES_URL=http://irepo.eur.ad.sag/projects/DEVOPS/repos/command-central/raw/licenses/sag10-rnd-lnx-licenses.zip?at=refs%2Fheads%2Fmaster

docker-compose pull
```

## Starting Command Central builder container

Run the Command Central builder container:

```bash
docker-compose up -d cc
docker-compose logs -f cc
...
cc_1         | Command Central is READY
cc_1         | 2018/05/23 18:16:24 INFO  #      Command Central version: 10.3.0.0000-0082
...
```
Ctrl+C to stop tailing the log.

Open Command Central Web UI on the dynamically allocated port:

```bash
docker-compose port cc 8091
```

Your dev environment is ready!

Next: try [[Testing existing templates]]