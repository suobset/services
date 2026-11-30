# Desktop (Apache Guacamole)

Browser access to the GNOME desktop on OmniDesk, via RDP.

- **URL:** http://${TAILSCALE_DNS_NAME}:8095
- **Bind:** `${TAILSCALE_IP}:8095` → container `8080` (`WEBAPP_CONTEXT=ROOT`, so there is no `/guacamole` suffix)
- **Compose:** `~/.services/desktop/docker-compose.yml`
- **Images:** `guacamole/guacamole:latest`, `guacamole/guacd:latest`
- **Config:** `~/.services/desktop/guacamole/user-mapping.xml` (gitignored, contains the login password in plain text)

`guacd` is given `host.docker.internal:host-gateway` so it can reach GNOME RDP on the host. UFW allows only that path:

```
${DOCKER_HOST_GATEWAY} 3389/tcp    ALLOW IN    ${GUACAMOLE_SUBNET}     # guacd to GNOME RDP
```

Do not delete this rule, and do not expose 3389 to the tailnet or the LAN just to "make RDP work."

## Login

The Guacamole username is `<host-user>`. The password is in `~/.services/desktop/guacamole/user-mapping.xml`. Read it on the host; do not paste it into a chat, a commit, or these docs:

```bash
# On OmniDesk, for your eyes only:
grep -E 'username=|password=' ~/.services/desktop/guacamole/user-mapping.xml
```

## Start / stop / update / logs

```bash
cd ~/.services/desktop
docker compose ps
docker compose logs -f --tail=100
docker compose restart
docker compose pull && docker compose up -d
```

GNOME RDP is a **host** service, not a container. If the desktop session itself is down, a Guacamole restart will not fix it.

## Backup

```bash
# The xml contains a password — keep the copy private (mode 600).
install -m 600 /dev/null "$HOME/guacamole-user-mapping.xml.$(date +%F)"
sudo cp ~/.services/desktop/guacamole/user-mapping.xml "$HOME/guacamole-user-mapping.xml.$(date +%F)"
chmod 600 "$HOME/guacamole-user-mapping.xml.$(date +%F)"
```

## Troubleshooting

**Guacamole login page loads but the desktop does not.** Usually RDP on the host, not Guacamole itself.

```bash
ss -lnt | grep 3389
sudo ufw status | grep 3389
docker compose logs --tail=100 guacd
docker compose logs --tail=100 guacamole
```

Confirm GNOME Remote Desktop is enabled and that the RDP password (which may be different from the Guacamole password) still matches `user-mapping.xml`.

**Cannot reach :8095 at all.** See [README.md](README.md) for Tailscale/UFW/bind checks. `docker ps -f name=guacamole`.

**Lost the Guacamole password.** It is in `user-mapping.xml`. If that file is gone, you must recreate the mapping (and you will need the RDP credentials). Do not commit the replacement.

**Keeping a long download alive.** Stay logged into Guacamole (or another tailnet session) so the host does not become unreachable mid-copy. That is a session concern, not a Guacamole setting.
