# Uptime Kuma

Service monitoring UI. It also has the Docker socket mounted, so it can watch containers.

- **URL:** http://omnidesk.tailb02e69.ts.net:3001
- **Bind:** `100.112.203.60:3001`
- **Compose:** `~/.services/uptime-kuma/docker-compose.yml`
- **Image:** `louislam/uptime-kuma:2`
- **Data:** **external** Docker volume named `uptime-kuma` (`external: true`)

Because the volume is external, `docker compose down` will not create it for you, and `down -v` in this directory will **not** automatically delete it either. That is a safety feature. To create it on a new host: `docker volume create uptime-kuma`.

## Start / stop / update / logs

```bash
cd ~/.services/uptime-kuma
docker compose ps
docker compose logs -f --tail=100
docker compose restart
docker compose pull && docker compose up -d
```

## Backup

```bash
sudo tar -C /var/lib/docker/volumes -czf "$HOME/uptime-kuma-$(date +%F).tar.gz" uptime-kuma
```

The volume holds the SQLite database (monitors, status pages, and the admin login). Treat it as sensitive.

## Immich monitor

There is no Immich monitor in this repo (adding one needs a logged-in Kuma session). To add it in the UI:

1. Open http://omnidesk.tailb02e69.ts.net:3001
2. Add a monitor, type HTTP(s), URL `http://100.112.203.60:2283` (or the MagicDNS form), interval 60s
3. Optional: a Docker container monitor for `immich_server`

## Troubleshooting

**"Volume uptime-kuma declared as external but could not be found."** `docker volume ls | grep uptime-kuma`. If it is gone, you have lost monitors unless you have a tarball. Recreate empty with `docker volume create uptime-kuma` only if you accept a blank instance.

**Docker monitors fail.** The socket mount is `/var/run/docker.sock`. If you tighten Docker socket permissions, Kuma may lose container checks; HTTP monitors will still work.

**Forgot the admin password.** Follow [Uptime Kuma's reset procedure](https://github.com/louislam/uptime-kuma/wiki/Reset-Password) against the data volume. Do not publish that process with this instance's paths in a public gist that also includes a dump.
