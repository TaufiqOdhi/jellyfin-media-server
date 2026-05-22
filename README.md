# Jellyfin Server deploy with Docker Compose

## Required `.env` 
```
PUID=
PGID=
TZ=
```

## How to Run
1. Create your own `docker-compose.yaml` by copy from `docker-compose-example.yaml`
2. add your media directory in your `docker-compose.yaml`
3. run these command:
```
docker compose up -d
```

## References
- https://jellyfin.org/
- https://jellyfin.org/docs/general/installation/container