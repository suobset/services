# WIKINDX

Research bibliography manager. Three containers: `wikindx` (nginx), `wikindx-fpm`, `wikindx-db` (MariaDB 11).

- **URL:** http://${TAILSCALE_DNS_NAME}:8091
- **Bind:** `${TAILSCALE_IP}:8091`
- **Compose:** `~/.services/wikindx/docker-compose.yml`
- **Images:** `byterazor/wikindx:nginx-latest`, `byterazor/wikindx:fpm-latest`, `mariadb:11`
- **Data:** volume `wikindx_wikindx-db`; bind `~/.services/wikindx/config.php` → `/var/www/html/config.php` (gitignored, contains the DB password)

## Start / stop / update / logs

```bash
cd ~/.services/wikindx
docker compose ps
docker compose logs -f --tail=100
docker compose restart
docker compose pull && docker compose up -d
```

## Backup

```bash
# You will be prompted or should use a defaults file; do not put the password on the command line.
docker exec -it wikindx-db mariadb-dump -u wikindx -p wikindx | gzip > "$HOME/wikindx-$(date +%F).sql.gz"
sudo cp -a ~/.services/wikindx/config.php "$HOME/wikindx-config.php.$(date +%F)"
```

## Troubleshooting

**White page / nginx up but PHP failing.** Check both app containers:

```bash
docker compose logs --tail=100 wikindx-fpm
docker compose logs --tail=100 wikindx
ls -l ~/.services/wikindx/config.php
```

`config.php` is owned by root on the host and is mounted read-only. If it is missing, fpm cannot talk to the database. The repo does not include this file.

**Database healthcheck failing.** `docker compose logs --tail=100 wikindx-db`. fpm depends on a healthy DB; nginx depends on fpm.

**Login / install loop after a compose swap.** The git compose reads `WIKINDX_DB_PASSWORD` and `WIKINDX_MYSQL_ROOT_PASSWORD` from the environment. Restore the live `.env` (passwords must match `config.php` and the existing MariaDB volume).
