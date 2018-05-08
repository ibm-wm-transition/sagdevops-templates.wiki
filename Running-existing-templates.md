## Applying a template from the library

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

## Cleaning up

To clean up the environment run:

```bash
docker-compose down
```

Next: [[Creating new templates]]
