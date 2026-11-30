# Forgejo

Self-hosted Git.

- **URL:** http://${TAILSCALE_DNS_NAME}:8093
- **Git SSH:** `git@${TAILSCALE_DNS_NAME}:2222` (or `ssh://git@${TAILSCALE_IP}:2222/...`) — published as `${TAILSCALE_IP}:2222` → container `22`
- **Bind:** `${TAILSCALE_IP}:8093` (web), `${TAILSCALE_IP}:2222` (SSH)
- **Compose:** `~/.services/forgejo/docker-compose.yml`
- **Image:** `codeberg.org/forgejo/forgejo:16` (`restart: unless-stopped`)
- **Data:** volume `forgejo_forgejo-data` → `/data`
- **UID/GID:** `1000:1000` (the `<host-user>` user)

The image tag is pinned to `16`. `docker compose pull` only moves you within that major tag if the `16` tag was retargeted; read Forgejo release notes before jumping majors.

## Start / stop / update / logs

```bash
cd ~/.services/forgejo
docker compose ps
docker compose logs -f --tail=100
docker compose restart
docker compose pull && docker compose up -d
```

For a major upgrade, follow [Forgejo's backup-and-upgrade notes](https://forgejo.org/docs/latest/admin/upgrade/) and take a volume tarball first.

## Backup

```bash
# Stop writes first if you want a perfectly consistent copy:
cd ~/.services/forgejo && docker compose stop
sudo tar -C /var/lib/docker/volumes -czf "$HOME/forgejo-data-$(date +%F).tar.gz" forgejo_forgejo-data
docker compose start
```

Alternatively, use Forgejo's built-in dump: `docker exec -u git forgejo forgejo dump -c /data/gitea/conf/app.ini` and copy the resulting zip out of the volume. Check `forgejo dump --help` for the current flags.

## Troubleshooting

**Web is up but git SSH fails.** The SSH port is **2222**, not 22 (22 is the host's own SSH). Test with:

```bash
ssh -p 2222 -T git@${TAILSCALE_IP}
ss -lnt | grep 2222
```

Your SSH key must be added in the Forgejo UI. Host key changes after a volume rebuild are expected; verify before accepting.

**Forgot the install wizard / cannot log in.** The admin user lives in the `forgejo_forgejo-data` volume, not in compose (there is no admin password in the compose file). Do not delete that volume to "start over" unless you intend to destroy every repo.

**Container cannot write `/data`.** Confirm the volume and that `USER_UID`/`USER_GID` still match the `<host-user>` user (`id <host-user>`).
