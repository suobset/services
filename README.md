# services

Docker Compose files and ops docs for self-hosted services running on `<omnidesk-host>`, reachable over [Tailscale](https://tailscale.com).

All credentials are scrubbed. Copy [`.env.example`](.env.example) to `.env` and set every empty value before use. Never commit `.env`, `config.php`, `settings.yml`, or `user-mapping.xml`.

Published ports are bound to OmniDesk's Tailscale IPv4 (`${TAILSCALE_IP}`) so they are not reachable on LAN or public interfaces. Binding to that IPv4 address also means no IPv6 exposure for these services.

MagicDNS name: `${TAILSCALE_DNS_NAME}`. The dashboard is at [http://${TAILSCALE_DNS_NAME}:8000](http://${TAILSCALE_DNS_NAME}:8000).

**Start here if you are operating the box:** [`docs/README.md`](docs/README.md) — inventory, start/stop/update/logs/backup, and troubleshooting that does not depend on an agent.

## Services

| Directory | Service | Port | Docs |
|---|---|---|---|
| `landing/` | Dashboard landing page | 8000 | [docs/landing.md](docs/landing.md) |
| `searxng/` | [SearXNG](https://searxng.github.io/searxng/) — meta-search | 8888 | [docs/searxng.md](docs/searxng.md), [searxng/README.md](searxng/README.md) |
| `miniflux/` | [Miniflux](https://miniflux.app) — RSS reader | 8090 | [docs/miniflux.md](docs/miniflux.md) |
| `wikindx/` | [WIKINDX](https://wikindx.sourceforge.io) — research bibliography manager | 8091 | [docs/wikindx.md](docs/wikindx.md) |
| `nextcloud/` | [Nextcloud](https://nextcloud.com) — file sync | 8092 | [docs/nextcloud.md](docs/nextcloud.md) |
| `forgejo/` | [Forgejo](https://forgejo.org) — self-hosted Git | 8093 (web), 2222 (SSH) | [docs/forgejo.md](docs/forgejo.md) |
| `uptime-kuma/` | [Uptime Kuma](https://github.com/louislam/uptime-kuma) — monitoring | 3001 | [docs/uptime-kuma.md](docs/uptime-kuma.md) |
| `desktop/` | [Apache Guacamole](https://guacamole.apache.org) — browser desktop | 8095 | [docs/desktop.md](docs/desktop.md) |
| `immich/` | [Immich](https://immich.app) — photo backup and library | 2283 | [docs/immich.md](docs/immich.md) |

On the host, the live stacks are in `~/.services/` (this is **not** a git checkout; it contains secrets). A copy of `docs/` also lives at `~/.services/docs/`.

## Backups

`scripts/omnidesk-backup` makes a manual (about monthly) backup to the T7 disk labelled `backup`. Install it with `sudo install -m 755 scripts/omnidesk-backup /usr/local/bin/`, then run `sudo omnidesk-backup`. The full guide, including restore steps, is [docs/backup.md](docs/backup.md).

## Usage

```bash
cp .env.example .env        # fill in real values; never commit .env
set -a && . ./.env && set +a
cd ~/.services/<service>    # or the matching directory in this repo
docker compose up -d
```

Each service is independent. Bring them up or down individually.

`tailscaled` must be up and `${TAILSCALE_IP}` must be present before Docker starts, or the published ports will fail to bind. A systemd drop-in for `docker.service` is already on OmniDesk:

```bash
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo tee /etc/systemd/system/docker.service.d/wait-for-tailscale.conf <<'UNIT'
[Unit]
After=tailscaled.service
Wants=tailscaled.service
UNIT
sudo systemctl daemon-reload
```

## Host firewall (UFW)

Docker publishes past UFW unless ports are bound to the Tailscale IP as in these Compose files. On the host, also limit everything else (SSH, RDP, etc.) to the tailnet:

```bash
sudo ufw default deny incoming && sudo ufw default allow outgoing && sudo ufw allow in on tailscale0 && sudo ufw allow 41641/udp && sudo ufw enable
```

Keep an existing tailnet SSH session open, and test a new session, before closing it. A typo can lock out LAN access.

OmniDesk also has a narrow UFW rule so the Guacamole container can reach GNOME RDP on the host. Do not delete it: see [docs/desktop.md](docs/desktop.md).

## Notes

- SearXNG config (`settings.yml`) lives separately at `~/.searxng/` on the host — set `SEARXNG_CONFIG_DIR` so compose mounts it at `/etc/searxng`. See [`searxng/README.md`](searxng/README.md) for the AI content filter plugin and example config.
- WIKINDX requires a `config.php` mounted into the fpm container — not included here.
- Guacamole requires `desktop/guacamole/user-mapping.xml` on the host — not included here.
- Immich requires `immich/.env` on the host — copy [`immich/.env.example`](immich/.env.example) and set `DB_PASSWORD` and `TAILSCALE_IP`.
- Forgejo runs its first-time setup wizard on first visit.
- All services are internal-only; published ports bind to the tailnet IPv4 only, and are not exposed to the public internet or LAN. Services are intentionally plain HTTP over the tailnet, with no `tailscale serve` or HTTPS (decision 29 Nov 2026). Tailscale's WireGuard tunnel already encrypts the traffic.
