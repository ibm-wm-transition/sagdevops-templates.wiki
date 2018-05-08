> The development is currently supported for 10.3 release only. Older releases will be added soon

Get the source code from the *develop* branch:

```bash
git clone -b develop --recursive https://github.com/SoftwareAG/sagdevops-templates.git
cd sagdevops-templates
```

Initialize Command Central dev server, optionally pointing to
an the closest internal repository host:

```bash
export REPO_HOST=aquarius-dae.eur.ad.sag
docker-compose pull cc
docker-compose up -d cc
```

Open Command Central Web UI on the dynamically allocated port:

```bash
open https://`docker-compose port cc 8091`/
```

Your dev environment is ready!

Next: try [[Running existing templates]]