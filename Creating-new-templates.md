## Getting started

Let's create `sag-mytemplate` template!

1. Fork this project and clone it locally
2. Create a new folder for the template `mkdir templates/sag-mytemplate`
3. Create a new `templates/sag-mytemplate/template.yaml` file with the initial minimal content like this:

```yaml
alias: sag-mytemplate
description: My template

environments:
  default:

templates:
  mytemplate:
    fixes: []

layers:
  runtime:
    productRepo: ${repo.product}            # default repository to install products from
    fixRepo:     ${repo.fix}                # default repository to install fixes from
    templates:   
      - mytemplate

provision:
  default:
    runtime: ${nodes} # apply to selected nodes

```
4. Create empty `templates/sag-mytemplate/env.properties` file
5. Test template application from the project root:

```bash
./provisionw sag-mytemplate
```

6. Commit to your forked repo
7. Open pull request against the main repo

