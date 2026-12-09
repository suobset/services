# Landing

Static dashboard for the other services. nginx serves `index.html` from the compose directory.

- **URL:** http://${TAILSCALE_DNS_NAME}:8000
- **Bind:** `${TAILSCALE_IP}:8000`
- **Compose:** `~/.services/landing/docker-compose.yml`
- **Image:** `nginx:alpine` (`restart: unless-stopped`)
- **Data:** bind mount `~/.services/landing` → `/usr/share/nginx/html` (read-only in the container)
- **Source in git:** `landing/index.html`, `landing/docker-compose.yml`

The live page lists SearXNG, Miniflux, Wikindx, Uptime Kuma, Nextcloud, Forgejo, Desktop, and Immich. `landing/index.html` contains `${TAILSCALE_IP}` and `${HOSTNAME}`. Substitute them in the copy nginx serves:

```bash
envsubst '${TAILSCALE_IP} ${HOSTNAME}' < index.html > ~/.services/landing/index.html
```

## Start / stop / update / logs

```bash
cd ~/.services/landing
docker compose ps
docker compose logs -f --tail=100
docker compose up -d
docker compose restart          # or: docker exec landing nginx -s reload
docker compose pull && docker compose up -d
```

Editing `index.html` on the host is enough; nginx reads it from the bind mount. Reload only if a change does not show up:

```bash
docker exec landing nginx -s reload
```

To change a card, edit `~/.services/landing/index.html` **and** the copy in the git repo so they stay in sync.

## Troubleshooting

**Page is stale or missing a service.** Confirm you edited the file that is actually mounted:

```bash
docker inspect landing --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{end}}'
grep -n card-name ~/.services/landing/index.html
curl -s http://${TAILSCALE_IP}:8000 | grep card-name
```

**Port 8000 is down.** `docker ps -f name=landing` and `ss -lnt | grep 8000`. If the bind failed, see [README.md](README.md) (Tailscale must be up first). Do not republish as `8000:80` without the tailnet IP.

**nginx cannot start after you added a file.** The mount is the whole directory. Keep secrets out of it; it is served to anyone on the tailnet. A broken `index.html` still leaves nginx up — you will just get a bad page.
