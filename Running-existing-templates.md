## Test a template from the library locally

To run an existing template run provision wrapper script `./provisionw <TEMPLATE_ALIAS>` from the root of the project. 
For example to provision sag-um-server template to a dev node run:

```bash
./provisionw sag-um-server
```

> Use `templates/<templateAlias>/env.properties` is to provide required parameters or customize optional parameters.

The above command tails CCE and target node default logs during the template application process. In addition to that, you can use Command Central Web UI Jobs view to monitor the progress and view other logs.

## Making changes to the template

Modify the `templates/<templateAlias>/template.yaml` or `templates/<templateAlias>/env.properties` and re-run the `./provisionw <templateAlias>` command. The target node is preserved between the runs so that you can build and test things iteratively.

If you need to perform a clean application, clean up the environment first and re-run `./provisionw`.

## Cleaning up local dev environment

To clean up the environment run:

```bash
docker-compose down
```

##  Importing and testing the template on a remote test environment

First, point your client tooling to a remote Command Central server

```bash
export CC_SERVER=https://CCEHOST:8091/cce
export CC_PASSWORD=****
```

Import the latest version of the template using `/src/templates/<templateAlias>/template.yaml` path:

```bash
./sagccw exec templates composite import -i /src/templates/sag-um-server/template.yaml overwrite=true
```

Apply the template passing any required parameters, e.g.

```bash
./sagccw exec templates composite apply sag-um-server --sync-job nodes=test1 repo.product=products-10.2 repo.fix=fixes-10.2
```

> NOTE: You can point to any .properties file in your project using /src/path/to/properties/file

```bash
./sagccw exec templates composite apply sag-um-server --sync-job -i /src/path/to/properties/file
```

Next: [[Creating new templates]]
