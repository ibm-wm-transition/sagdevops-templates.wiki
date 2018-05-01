## Importing the latest source code

The latest template library is automatically imported when you use [SoftwareAG/sagdevops-cc-server](https://github.com/SoftwareAG/sagdevops-cc-server) project to set up your Command Central server:

```bash
git clone --recursive https://github.com/SoftwareAG/sagdevops-cc-server.git
cd sagdevops-cc-server
ant boot -Daccept.license=true
ant up
```

When the above process completes
 
* The *sagdevops-cc-server/library/templates* folder contains all default templates source code
* The default templates are imported into your Command Central server and are ready to be used

## Importing a release

* Navigate to the project [releases page](https://github.com/SoftwareAG/sagdevops-templates/releases)
* Download a release source code as .zip, for example, [https://github.com/SoftwareAG/sagdevops-templates/archive/20180401.zip]
* Unzip the downloaded file
* Navigate to *templates/<templateName>* subfolder
* Import the template by running 
```bash
sagcc exec templates composite import -i template.yaml overwrite=true
```
* Check the list of imported templates 
`bash
sagcc list templates composite
```

## Importing individual template file

* Navigate to the library [templates](https://github.com/SoftwareAG/sagdevops-templates/tree/release/102apr2018/templates) subfolder
* Click on the template.yaml file and Raw button. For example [sag-um-server/template.yaml](https://raw.githubusercontent.com/SoftwareAG/sagdevops-templates/release/102apr2018/templates/sag-um-server/template.yaml)
* Download the using its url, e.g. 
`bash
curl -O https://raw.githubusercontent.com/SoftwareAG/sagdevops-templates/release/102apr2018/templates/sag-um-server/template.yaml
```
* Import the template by running 
```bash
sagcc exec templates composite import -i template.yaml overwrite=true
```
* Check the list of imported templates 
```bash
sagcc list templates composite
```

Next: [[Using default templates]]

