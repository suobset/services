# Miniflux

Minimal RSS reader. Two containers: `miniflux` and `miniflux-db` (Postgres 15).

- **URL:** http://${TAILSCALE_DNS_NAME}:8090
- **Bind:** `${TAILSCALE_IP}:8090`
- **Compose:** `~/.services/miniflux/docker-compose.yml`
- **Images:** `miniflux/miniflux:latest`, `postgres:15-alpine`
- **Data:** Docker volume `miniflux_miniflux-db` → `/var/lib/postgresql/data`

The stack reads `MINIFLUX_DB_PASSWORD`, `MINIFLUX_ADMIN_USER`, and `MINIFLUX_ADMIN_PASSWORD` from the environment (see `.env.example`). Do not commit a filled-in `.env`.

## Start / stop / update / logs

```bash
cd ~/.services/miniflux
docker compose ps
docker compose logs -f --tail=100
docker compose restart
docker compose pull && docker compose up -d
```

`CREATE_ADMIN=1` is set. On a **fresh** database that creates the user named by `MINIFLUX_ADMIN_USER`; it will not reset an existing admin password on every start.

## Backup

```bash
docker exec -t miniflux-db pg_dump -U miniflux -d miniflux -Fc > "$HOME/miniflux-$(date +%F).dump"
# restore (destructive): docker exec -i miniflux-db pg_restore -U miniflux -d miniflux --clean --if-exists < miniflux-YYYY-MM-DD.dump
```

## Troubleshooting

**Login fails after you replaced the compose with the repo file.** The repo file has no passwords. Put the live file back from `docker-compose.yml.bak-2026-11-28` or from your own copy and `docker compose up -d`. Do not reset `ADMIN_PASSWORD` in compose expecting it to change an existing user — change the password in the Miniflux UI instead.

**Database is unhealthy / `miniflux` keeps restarting.**

```bash
docker compose logs --tail=100 miniflux-db
docker exec miniflux-db pg_isready -U miniflux
docker inspect miniflux-db --format '{{.State.Health.Status}}'
```

The app container waits for the healthcheck. If the volume was deleted, the database is gone — restore from a dump.

**Feeds not updating.** Check `docker compose logs --tail=100 miniflux` and the app's Settings → the worker is in-process, so a healthy container is enough. Outbound HTTP must work from the container (`docker exec miniflux wget -S -O /dev/null https://example.com`).
