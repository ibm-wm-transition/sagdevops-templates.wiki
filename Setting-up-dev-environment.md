Get the source code from the master branch:

```bash
git clone --recursive https://github.com/SoftwareAG/sagdevops-templates.git
cd sagdevops-templates
```

Initialize Command Central dev server, optionally pointing to
an internal repository host:

```bash
export REPO_HOST=aquarius-dae.eur.ad.sag
docker-compose up -d cc
```

Open Command Central Web UI on the dynamically allocated port:

```bash
open https://`docker-compose port cc 8091`/
```

Open a separate shell window and start tailing logs:

```bash
docker-compose logs -f
```

Your dev environment is ready!

Next: try [[Running existing templates]]