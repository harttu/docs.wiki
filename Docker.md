# Docker
## Docker-compose
```bash
docker-compose --env-file .env -f docker/docker-compose.prod.yml up
```

## Testaa
```bash
w3m -o auto_image=FALSE url
```

Dockerista voidaan kopioda kamaa host koneelle:
```bash
docker cp <container_id>:<path/to/file> <host_directory>
# esim
docker cp abc123:/app/config.cfg .
```