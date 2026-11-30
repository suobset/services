# Nextcloud

File sync. Three containers: `nextcloud` (Apache), `nextcloud-db` (MariaDB 11), `nextcloud-redis`.

- **URL:** http://${TAILSCALE_DNS_NAME}:8092
- **Bind:** `${TAILSCALE_IP}:8092`
- **Compose:** `~/.services/nextcloud/docker-compose.yml`
- **Images:** `nextcloud:apache`, `mariadb:11`, `redis:alpine`
- **Data:** volumes `nextcloud_nextcloud-data` (`/var/www/html`) and `nextcloud_nextcloud-db`

The live `NEXTCLOUD_TRUSTED_DOMAINS` includes `${TAILSCALE_IP}:8092`, `<omnidesk-host>`, and `<omnidesk-host>:8092`. The git compose is slightly older (`<omnidesk-host> <omnidesk-host>:8092` only). If you visit via MagicDNS and Nextcloud rejects the host, add `${TAILSCALE_DNS_NAME}:8092` in **Administration → Security** (or `config.php` trusted_domains) — do not paste live `config.php` into git.

`NEXTCLOUD_ADMIN_PASSWORD` in compose applies to a **first** install only. It will not reset an existing admin.

## Start / stop / update / logs

```bash
cd ~/.services/nextcloud
docker compose ps
docker compose logs -f --tail=100
docker compose restart
docker compose pull && docker compose up -d
```

Occ commands:

```bash
docker exec -u www-data nextcloud php occ status
docker exec -u www-data nextcloud php occ maintenance:mode --on    # before a heavy backup
docker exec -u www-data nextcloud php occ maintenance:mode --off
```

## Backup

```bash
docker exec -u www-data nextcloud php occ maintenance:mode --on
docker exec -it nextcloud-db mariadb-dump -u nextcloud -p nextcloud | gzip > "$HOME/nextcloud-db-$(date +%F).sql.gz"
sudo tar -C /var/lib/docker/volumes -czf "$HOME/nextcloud-data-$(date +%F).tar.gz" nextcloud_nextcloud-data
docker exec -u www-data nextcloud php occ maintenance:mode --off
```

## Troubleshooting

**"Access through untrusted domain."** Add the exact host:port you typed (for example `${TAILSCALE_DNS_NAME}:8092`) to trusted domains, then retry.

**Stuck in maintenance mode.** `docker exec -u www-data nextcloud php occ maintenance:mode --off`. If an upgrade is genuinely in progress, watch `docker compose logs -f nextcloud`.

**Database unhealthy / "Lost connection to MySQL."**

```bash
docker compose logs --tail=100 nextcloud-db
docker inspect nextcloud-db --format '{{.State.Health.Status}}'
```

**Redis.** `docker exec nextcloud-redis redis-cli ping` should print `PONG`. Nextcloud will run without it but will be slower and may complain in the admin overview.

**After `docker compose down -v`.** Both the files and the database are gone. Restore the tarball and the SQL dump; do not start from the git compose's `CHANGE_ME` passwords unless you are building a new instance.
