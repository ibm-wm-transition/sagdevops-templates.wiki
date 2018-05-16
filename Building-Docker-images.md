> NOTE: template modules that have Dockerfile support Docker image builds

To build a Docker image run `docker-compose build`.
For example, for Universal Messaging server v10.2 run:

```bash
cd templates/sag-um-server
export TAG=10.2
docker-compose build
```
