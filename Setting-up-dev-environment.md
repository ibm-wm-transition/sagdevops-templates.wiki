> The development is currently supported for 10.3 release only. Older releases will be added soon

Get the source code from the *develop* branch:

```bash
git clone -b develop --recursive https://github.com/SoftwareAG/sagdevops-templates.git
cd sagdevops-templates
```

Initialize Command Central dev server for the target release, optionally pointing to
the closest internal repository host:

```bash
. ./10.3.env
export REPO_HOST=aquarius-dae.eur.ad.sag

docker-compose pull cc
docker-compose up -d cc
docker-compose logs -f cc
...
cc_1         | Command Central is READY
cc_1         | 2018/05/23 18:16:24 INFO  #      Command Central version: 10.3.0.0000-0082
...
```
Ctrl+C to stop tailing the log.

Open Command Central Web UI on the dynamically allocated port:

```bash
docker-compose port cc 8091
```

Your dev environment is ready!

Next: try [[Running existing templates]]