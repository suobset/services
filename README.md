# services

Docker Compose files for self-hosted services running on `<omnidesk-host>` (HP OmniDesk, Ubuntu), accessible over [Tailscale](https://tailscale.com).

All credentials are scrubbed. Replace `CHANGE_ME` before use.

Published ports are bound to OmniDesk's Tailscale IPv4 (`${TAILSCALE_IP}`) so they are not reachable on LAN or public interfaces. Binding to that IPv4 address also means no IPv6 exposure for these services.

## Services

| Directory | Service | Port |
|---|---|---|
| `landing/` | Dashboard landing page | 8000 |
| `searxng/` | [SearXNG](https://searxng.github.io/searxng/) — meta-search | 8888 |
| `miniflux/` | [Miniflux](https://miniflux.app) — RSS reader | 8090 |
| `wikindx/` | [WIKINDX](https://wikindx.sourceforge.io) — research bibliography manager | 8091 |
| `nextcloud/` | [Nextcloud](https://nextcloud.com) — file sync | 8092 |
| `forgejo/` | [Forgejo](https://forgejo.org) — self-hosted Git | 8093 (web), 2222 (SSH) |

The landing page source lives in `landing/`, but this repo has no Compose file for it. Uptime Kuma (`:3001`) and Apache Guacamole (`:8095`) run on the host and are also not in this repo; bind those the same way if you manage them with Compose.

## Usage

```bash
cd <service>
docker compose up -d
```

Each service is independent. Bring them up or down individually.

`tailscaled` must be up and `${TAILSCALE_IP}` must be present before Docker starts, or the published ports will fail to bind. A systemd drop-in for `docker.service` is enough:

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

## Notes

- SearXNG config (`settings.yml`) lives separately at `~/.searxng/` on the host — mount it at `/etc/searxng` in the container. See [`searxng/README.md`](searxng/README.md) for the AI content filter plugin and example config.
- WIKINDX requires a `config.php` mounted into the fpm container — not included here.
- Forgejo runs its first-time setup wizard on first visit.
- All services are internal-only; published ports bind to the tailnet IPv4 only, and are not exposed to the public internet or LAN.
