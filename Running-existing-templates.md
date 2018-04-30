To test run an existing template, for example, `sag-um-server`, run `provision` service
from the templates/sag-um-server folder like this:

```bash
cd templates/sag-um-server
export CC_SERVER=cc
docker-compose run --rm provision
```

Use Command Central Web UI Jobs view to monitor provisioning process.

To tail logs run `docker-compose logs -f` from a separate shell window.

Modify the template properties in `env.properties` file to customize the behavior. 

Re-run the template `docker-compose run --rm provision`

To clean up the test environment run `docker-compose down`

Next: [[Creating new templates]]
