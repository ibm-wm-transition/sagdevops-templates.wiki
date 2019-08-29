## Overview

We are using https://travis-ci.org/ continuous integration tool for generating defaults assets which could be imported to command central and used as layer definitions. All asset-related modifications of composite templates are being tested continuously and in case of success converted to assets and uploaded to 
https://github.com/SoftwareAG/sagdevops-templates-repo
All modifications should be done in a custom branch and then a pull request should be open. It is not possible to use forks, because of the security restrictions of travis-ci documented here:
https://docs.travis-ci.com/user/pull-requests#pull-requests-and-security-restrictions


## Creating a new asset.

First, create and upload a composite template according to the documentation here: 
https://github.com/SoftwareAG/sagdevops-templates/wiki
The template should contain test.sh file as well. Then .travis.yml file [https://github.com/SoftwareAG/sagdevops-templates/blob/master/.travis.yml](https://github.com/SoftwareAG/sagdevops-templates/blob/master/.travis.yml) should be edited and a line, for the newly created template, should be added under "matrix" section, i.e. 
- T=hello-world .

## Modifying of an existing template

This should be done according to the documentation [https://github.com/SoftwareAG/sagdevops-templates/wiki](https://github.com/SoftwareAG/sagdevops-templates/wiki) , but no additional work on .travis.yml file is necessary.

## Building process

Every push in the custom branch will trigger a travis-ci job which will check the validity of the template, by applying it on a docker container using CommandCentral Docker Builder, but the assets will not be uploaded until a pull request is being created and an additional travis-ci job is being triggered. Then at least one approval is needed for merging the pull request.

Currently, assets are available for the following templates:

|asset name | template|
|---|---|
| hello-world|[hello-world](https://github.com/SoftwareAG/sagdevops-templates/tree/master/templates/hello-world)|
|sag-apama-correlator|[sag-apama-correlator](https://github.com/SoftwareAG/sagdevops-templates/tree/master/templates/sag-apama-correlator)|
|sag-internaldatastore|[sag-internaldatastore](https://github.com/SoftwareAG/sagdevops-templates/tree/master/templates/sag-internaldatastore)|
|sag-is-server|[sag-is-server](https://github.com/SoftwareAG/sagdevops-templates/tree/master/templates/sag-is-server)|
|sag-tc-server|[sag-tc-server](https://github.com/SoftwareAG/sagdevops-templates/tree/master/templates/sag-tc-server)|
|sag-um-server|[sag-um-server](https://github.com/SoftwareAG/sagdevops-templates/tree/master/templates/sag-um-cluster)|

