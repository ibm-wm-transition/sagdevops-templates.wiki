## Getting started

Let's create `sag-mytemplate` template!

1. Create a new branch `git checkout -b sag-mytemplate`
2. Create a new folder for the template `mkdir templates/sag-mytemplate && cd templates/sag-mytemplate`
3. Create a new `template.yaml` file with the initial minimal content like this:

```yaml
alias: sag-mytemplate
description: My template

environments:
  default:

templates:
  my:

layers:
  runtime:
    productRepo: ${repo.product}            # default repository to install products from
    fixRepo:     ${repo.fix}                # default repository to install fixes from
    templates:   
      - my

provision:
  default:
    runtime: ${nodes} # apply to selected nodes

```
4. Create empty `env.properties` file
5. Create `docker-compose.yml` file with the minimal content like this:

```yaml
version: "3.2"

networks: 
  default:
    external:
      name: sagdevopstemplates_default

services:
  node: # empty managed node to provision to for dev/test
    image: ${NODE_IMAGE}
    environment:
      - CC_AUTO_REGISTER=0

  provision: # perform provision and smoke test
    image: ${CLIENT_IMAGE}
    volumes: 
      - ./:/src/
    environment: 
      - CC_SERVER
      - CC_WAIT=1200
      - CC_CHECK_EVERY=10
    depends_on:
      - node # starts an empty node
    command: > 
      bash -c '
      echo "Register the node and wait until ready ..." &&
      sagcc add landscape nodes alias=${COMPOSE_PROJECT_NAME} url="${COMPOSE_PROJECT_NAME}_node_1" -e OK --wait-for-cc &&
      sagcc list landscape nodes ${COMPOSE_PROJECT_NAME} -e ONLINE &&
      echo "Apply the template ..." &&
      sagcc exec templates composite apply ${COMPOSE_PROJECT_NAME} -e DONE --sync-job -i env.properties nodes=${COMPOSE_PROJECT_NAME} repo.product=products repo.fix=fixes
      '
```

6. Run provisioning service to test template application:

```bash
docker-compose run --rm provision
```
