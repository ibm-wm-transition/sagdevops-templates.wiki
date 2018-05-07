## Applying a template from the library

To run an existing template run `./provisionw <TEMPLATE_ALIAS>` from the root of the project. For example:

```bash
./provisionw sag-um-server
```
> NOTE templates/<templateAlias>/env.properties is used to provide required parameters or customize optional parameters.

The command tails CCE and target node default logs during the template application process. In addition to that, you can use Command Central Web UI Jobs view to monitor the progress and view other logs.

## Making and testing changes

You can modify the templates/<templateAlias>/template.yaml or templates/<templateAlias>/env.properties and re-run the `./provisionw <templateAlias>` command. The environment is preserved between the runs.

If you need to perform a completely clean application, clean up the environment and re-run `./provisionw`.

## Cleaning up

To clean up the environment run:

```bash
docker-compose down
```

Next: [[Creating new templates]]
