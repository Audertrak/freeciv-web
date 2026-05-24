# Private Docker Deployment

This directory contains the deployment files used for a small private Freeciv-web server behind Nginx Proxy Manager.

The compose file expects an external Docker network named `bifrost` and routes all public traffic through the reverse proxy rather than publishing container ports directly.

Build and start from the deployment directory that owns the bind mounts:

```sh
docker build -t freeciv/freeciv-web /home/ubuntu/freeciv/freeciv-web/
docker compose up -d --pull=never
```

After rebuilds on small disks, prune unused layers:

```sh
docker image prune -f
docker builder prune -f
```

Do not commit the real `/home/ubuntu/freeciv/config/config`; use `config.example` and set local secrets on the server.
