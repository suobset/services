# OmniDesk services — ops guide

This is the operator guide for the stacks on **OmniDesk** (hostname `suobdesk`). Use it without an agent.

- **SSH:** `ssh suobset@omnidesk.tailb02e69.ts.net` (or the `omnidesk` host alias).
- **Tailnet IPv4:** `100.112.203.60`
- **MagicDNS:** `omnidesk.tailb02e69.ts.net`
- **Dashboard:** http://omnidesk.tailb02e69.ts.net:8000 (also http://100.112.203.60:8000)
- **Live compose files:** `~/.services/<service>/`
- **Git repo (scrubbed):** https://github.com/suobset/services — `~/.services` is **not** a git checkout and contains secrets. Do not run `git init` there.

A copy of this `docs/` directory also lives at `~/.services/docs/` on the host.

## Inventory

| Service | URL | Bind | Compose | Data (do not delete) |
|---|---|---|---|---|
| Landing | http://omnidesk.tailb02e69.ts.net:8000 | `100.112.203.60:8000` | `~/.services/landing` | bind: `~/.services/landing` (the HTML) |
| SearXNG | http://omnidesk.tailb02e69.ts.net:8888 | `100.112.203.60:8888` | `~/.services/searxng` | bind: `~/.searxng`; Docker volume for cache |
| Miniflux | http://omnidesk.tailb02e69.ts.net:8090 | `100.112.203.60:8090` | `~/.services/miniflux` | volume `miniflux_miniflux-db` |
| WIKINDX | http://omnidesk.tailb02e69.ts.net:8091 | `100.112.203.60:8091` | `~/.services/wikindx` | volume `wikindx_wikindx-db`; bind: `~/.services/wikindx/config.php` |
| Nextcloud | http://omnidesk.tailb02e69.ts.net:8092 | `100.112.203.60:8092` | `~/.services/nextcloud` | volumes `nextcloud_nextcloud-data`, `nextcloud_nextcloud-db` |
| Forgejo | http://omnidesk.tailb02e69.ts.net:8093 | `100.112.203.60:8093` and `:2222` | `~/.services/forgejo` | volume `forgejo_forgejo-data` |
| Uptime Kuma | http://omnidesk.tailb02e69.ts.net:3001 | `100.112.203.60:3001` | `~/.services/uptime-kuma` | **external** volume `uptime-kuma` |
| Desktop (Guacamole) | http://omnidesk.tailb02e69.ts.net:8095 | `100.112.203.60:8095` | `~/.services/desktop` | bind: `~/.services/desktop/guacamole/` (contains secrets) |
| Immich | http://omnidesk.tailb02e69.ts.net:2283 | `100.112.203.60:2283` | `~/.services/immich` | `/srv/immich/library`, `/srv/immich/postgres`; volume `immich_model-cache` |

Per-service notes and troubleshooting:

- [landing.md](landing.md)
- [searxng.md](searxng.md)
- [miniflux.md](miniflux.md)
- [wikindx.md](wikindx.md)
- [nextcloud.md](nextcloud.md)
- [forgejo.md](forgejo.md)
- [uptime-kuma.md](uptime-kuma.md)
- [desktop.md](desktop.md)
- [immich.md](immich.md) — photo library, immich-go, iOS, upgrades
- [backup.md](backup.md) — T7 backup disk, `omnidesk-backup`, monthly routine, restore (this server or a new one), troubleshooting

SSH on the host listens on port 22; UFW only allows it from the tailnet. GNOME RDP listens on port 3389 for Guacamole. Do not publish application ports on `0.0.0.0`.

## Everyday commands

All of these are run **on OmniDesk**, in the stack directory.

```bash
cd ~/.services/immich          # pick a stack
docker compose ps
docker compose logs -f --tail=100
docker compose logs -f --tail=100 immich-server   # one service name from the compose file
docker compose restart         # or: docker compose restart immich-server
docker compose pull && docker compose up -d
docker compose stop            # leave containers and volumes in place
docker compose down            # remove containers; named volumes stay unless you pass -v
```

**Never** add `-v` to `docker compose down` unless you intend to destroy that stack's data.

```bash
# All containers on the box
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
docker restart landing         # one container, by name
```

Logs for a container that is not in the current directory: `docker logs -f --tail=100 landing`.

## Update a stack

1. Read the project's release notes (Immich in particular — see [immich.md](immich.md)).
2. Take a backup (below) if the data matters.
3. `cd ~/.services/<service> && docker compose pull && docker compose up -d`
4. `docker compose ps` and `docker compose logs --tail=50` to confirm it came back healthy.

Pinned images (Forgejo `16`, Immich `v3.4.2`, Uptime Kuma `2`, Postgres/MariaDB tags, the Immich Redis/Postgres digests) do **not** move when you `pull` unless you change the tag first. Images tagged `latest` (`miniflux`, `guacamole`, `searxng`, `nginx:alpine`, …) will float. Change pins in the **live** compose or `.env`, not by pasting secrets into git.

## Backup (manual, occasional)

There is no nightly job. The backup disk is the 1 TB Samsung T7, serial `S7MMNZ0L944433Y`, ext4 labelled **`backup`**. It stays **unmounted** except while a backup runs and is not in `/etc/fstab`.

**Monthly (manual): run `sudo omnidesk-backup`** on OmniDesk, or `ssh omnidesk sudo /usr/local/bin/omnidesk-backup` from elsewhere. It's non-interactive. Exit code `0` means OK, and the last line is `OMNIDESK-BACKUP OK …` or `OMNIDESK-BACKUP FAILED …`. The log is `/var/log/omnidesk-backup.log`.

Today the script covers Immich only, following the official Immich backup guide: stop the server, dump the DB first, then rsync the whole `UPLOAD_LOCATION`, with no `--delete`. Full details, plus restore steps for a new server and for this one: **[backup.md](backup.md)**. Other stacks will be added to the same script later. Source: `scripts/omnidesk-backup` in git; install or update with `sudo install -m 755 scripts/omnidesk-backup /usr/local/bin/`. Until then, use the generic pattern below and write the output under `/mnt/backup/<service>/` while the disk is mounted (`sudo mount LABEL=backup /mnt/backup`, and `sudo umount /mnt/backup` when done).

Generic pattern:

```bash
# Postgres (Miniflux, Immich)
docker exec -t <db-container> pg_dump -U <user> -d <db> -Fc > /path/to/<db>-$(date +%F).dump

# MariaDB (Nextcloud, WIKINDX)
docker exec -t <db-container> mariadb-dump -u <user> -p <db> | gzip > /path/to/<db>-$(date +%F).sql.gz
# It will prompt or you can pass a flags file; do not put the password on the command line in shell history.

# Docker volumes
sudo tar -C /var/lib/docker/volumes -czf /path/to/<volume>-$(date +%F).tar.gz <volume-name>

# Bind-mounted trees
sudo tar -czf /path/to/searxng-config-$(date +%F).tar.gz -C /home/suobset .searxng
```

Immich also writes its own daily database dumps under `/srv/immich/library/backups`, and `omnidesk-backup` copies those too.

Do not copy `.env`, `config.php`, `user-mapping.xml`, or API keys into this git repo or into a chat.

## General troubleshooting

### Cannot reach a service from your phone or laptop

1. Confirm you are on the tailnet: `tailscale status` on the client, and that you can ping OmniDesk:
   ```bash
   tailscale ping omnidesk
   # or: ping omnidesk.tailb02e69.ts.net
   ```
2. From OmniDesk, confirm the bind:
   ```bash
   ss -lnt | grep -E ':(8000|8888|8090|8091|8092|8093|8095|3001|2283|2222)\s'
   ```
   Application ports should show `100.112.203.60:`, not `0.0.0.0:` (SSH on `:22` is the exception; UFW still restricts it).
3. Confirm the container is up: `docker ps` and `curl -I http://100.112.203.60:<port>`.
4. Confirm Tailscale is up on the server:
   ```bash
   tailscale status --self
   ip -4 addr show tailscale0
   ```
   If `100.112.203.60` is missing, Docker cannot bind the published ports. Bring Tailscale up, then restart the affected compose stacks.

### Ports fail to bind after a reboot

`tailscaled` must be up before Docker. OmniDesk has `/etc/systemd/system/docker.service.d/wait-for-tailscale.conf` (`After=` / `Wants=tailscaled.service`). If a stack is still down:

```bash
systemctl is-active tailscaled docker
ip -4 addr show tailscale0
cd ~/.services/<service> && docker compose up -d
docker compose ps
docker compose logs --tail=80
```

Look for `Bind for 100.112.203.60:xxxx failed`. That means Tailscale was not ready; fix Tailscale, then `docker compose up -d` again. Do not "fix" this by changing the bind to `0.0.0.0`.

### UFW

```bash
sudo ufw status verbose
```

Expected: default deny incoming, allow outgoing; `ALLOW IN` on `tailscale0`; `41641/udp`; plus a narrow rule `172.17.0.1 3389/tcp` from `172.24.0.0/16` for Guacamole → GNOME RDP. Docker-published ports do **not** need their own UFW allows because they are bound to the tailnet IP.

Do not `ufw reset` or change the default incoming policy from another session unless you already have a working tailnet SSH session and have tested a second one. A typo can lock you out of LAN access (that is intentional).

### Docker itself

```bash
systemctl status docker --no-pager
docker info >/dev/null && echo docker-ok
docker compose version
```

A container in `Restarting` or unhealthy: `docker logs --tail=200 <name>` and `cd ~/.services/<dir> && docker compose ps`. Fix the cause; `docker compose up -d` will recreate if needed.

### Disk space

```bash
df -h /
docker system df
sudo du -xh /var/lib/docker 2>/dev/null | sort -h | tail
sudo du -xh /srv /home/suobset --max-depth=2 2>/dev/null | sort -h | tail
```

Do **not** run `docker system prune -a --volumes` unless you know you are only deleting unused images. Immich photos live under `/srv/immich`, not in a Docker volume (except the ML model cache).

The internal NVMe is the `/` filesystem (`/dev/nvme0n1p2`, label `kubuntu_2604`). The Samsung T7 backup disk (ext4, label `backup`, unmounted between runs) usually shows up as `/dev/sda`. Always confirm serial `S7MMNZ0L944433Y` before writing to it. See [immich.md](immich.md).

### After a reboot

1. `tailscale status --self` and `ip -4 addr show tailscale0` — address `100.112.203.60` must be present.
2. `docker ps` — stacks use `restart: unless-stopped` or `always`, so they should come back on their own.
3. If something is missing, `cd ~/.services/<service> && docker compose up -d`.
4. Open http://omnidesk.tailb02e69.ts.net:8000 and click through, or use Uptime Kuma on :3001.
5. Immich's library is on the NVMe and doesn't depend on the T7. If Immich refuses to start because `.immich` markers are missing, don't create fake markers. See [immich.md](immich.md).

### I broke a compose file

Each stack directory on the host still has a `docker-compose.yml.bak-2026-11-28` from the tailnet-bind change (Immich has `docker-compose.yml.orig-v3.4.2`). The repo has the scrubbed versions. Diff before copying anything back, and never copy a scrubbed `CHANGE_ME` file over a live secret-bearing compose.

## Security rules that stay in effect

- Do not bind application ports to `0.0.0.0` or `::`.
- Do not disable UFW or Tailscale to "make it work."
- Do not put passwords, `.env` values, `user-mapping.xml`, or API keys in this repo, in chat, or in a gist.
- `~/.services/upgrade-2026-11-29/` is a one-off upgrade log + backup from 29 Nov 2026; it is not part of this repo.
