# Immich

Photo backup and library (Google Photos replacement). Four containers: `immich_server`, `immich_machine_learning`, `immich_postgres`, `immich_redis`.

- **URL:** http://${TAILSCALE_DNS_NAME}:2283 (also http://${TAILSCALE_IP}:2283)
- **Bind:** `${TAILSCALE_IP}:2283` only (tailnet IPv4). Not published on LAN or IPv6.
- **Compose:** `~/.services/immich/docker-compose.yml`
- **Env:** `~/.services/immich/.env` (mode `600`, **never** commit). Template: `immich/.env.example` in git.
- **Pinned version:** `IMMICH_VERSION=v3.4.2` (set in `.env`; interpolate `${IMMICH_VERSION:-release}` in compose)
- **Images:** `ghcr.io/immich-app/immich-server:v3.4.2`, `ghcr.io/immich-app/immich-machine-learning:v3.4.2`, plus digest-pinned Immich Postgres and Valkey (see compose)
- **Library (photos, thumbs, encoded video, official DB dumps):** `/srv/immich/library` (`UPLOAD_LOCATION`)
- **Database data dir:** `/srv/immich/postgres` (`DB_DATA_LOCATION`) on the internal NVMe
- **Backup:** `sudo omnidesk-backup` to the T7 (label `backup`), manual, about monthly. See [backup.md](backup.md).
- **ML models:** Docker volume `immich_model-cache`
- **Timezone:** `<host-timezone>`
- **immich-go:** `~/.local/bin/immich-go` (v0.32.0), already on `PATH` for login shells
- **Transport:** plain HTTP on :2283, tailnet only, by design (decided 29 Nov 2026). There is no `tailscale serve` or HTTPS, and none is planned. Tailscale encrypts the traffic end to end (WireGuard).

Immich is **not** a special "external drive" product. It stores files in whatever directory `UPLOAD_LOCATION` points at. "External Libraries" in the Immich UI is a different, read-only feature for indexing folders in place; that is not used here.

## Layout

```
~/.services/immich/
  docker-compose.yml              # published port bound to ${TAILSCALE_IP}:2283
  docker-compose.yml.orig-v3.4.2  # upstream copy from the v3.4.2 install (host only)
  .env                            # secrets + paths; gitignored
  example.env                     # upstream example (host only; may exist)

/srv/immich/
  library/                        # UPLOAD_LOCATION, internal NVMe
    upload/  thumbs/  encoded-video/  library/  profile/  backups/
    */.immich                     # marker files; do not delete
  postgres/                       # DB_DATA_LOCATION, always on the internal NVMe
```

`.env` keys (values not listed here): `UPLOAD_LOCATION`, `DB_DATA_LOCATION`, `TZ`, `IMMICH_VERSION`, `DB_PASSWORD`, `DB_USERNAME`, `DB_DATABASE_NAME`.

`DB_PASSWORD` is referenced from compose as `${DB_PASSWORD}`. **Never print it, never commit it.** To edit non-secret keys:

```bash
nano ~/.services/immich/.env      # change only the key you intend, e.g. IMMICH_VERSION
# Confirm keys without dumping secrets:
awk -F= '/^[^#]/ && NF {print $1}' ~/.services/immich/.env
```

## Start / stop / logs

```bash
cd ~/.services/immich
docker compose ps
docker compose logs -f --tail=100
docker compose logs -f --tail=100 immich-server
docker compose restart            # all four containers
docker compose stop
docker compose up -d
```

Health: `docker compose ps` should show `immich_server`, `immich_postgres`, `immich_machine_learning`, and `immich_redis` as healthy (or running, for any service without a check). Then: `curl -I http://${TAILSCALE_IP}:2283`.

## Version pin and upgrade

The version is pinned in `.env` (`IMMICH_VERSION=v3.4.2`), not by floating on `release`. `docker compose pull` will **not** jump to a newer minor until you change that value.

Upgrade procedure:

1. Read the release notes for the target tag: https://github.com/immich-app/immich/releases
2. Backup first (library + a fresh DB dump — see below).
3. Download the official `docker-compose.yml` for that tag and diff it against the live file. Postgres and Redis image **digests** often change; update those lines, but **keep** the tailnet bind `'${TAILSCALE_IP:?set TAILSCALE_IP}:2283:2283'`.
4. Set `IMMICH_VERSION` in `~/.services/immich/.env` to the new tag (for example `v3.5.0`). Do not switch it to `release` unless you intend to float.
5. Apply:

```bash
cd ~/.services/immich
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=80
```

6. Open the UI and confirm the version under Administration (or the login footer). Watch for a post-upgrade job run.

If the new compose introduces hardware-acceleration `extends:` files, only add them if you actually have that hardware. This box is not wired up for NVENC/OpenVINO in the current compose.

Rollback: put `IMMICH_VERSION` back, restore the previous compose if the service definitions changed, `docker compose up -d`. If the new version already migrated the database, you may also need to restore `/srv/immich/postgres` and `library/backups` from the pre-upgrade copy — do that only after `docker compose stop`.

## Storage decision

The library stays on the **internal NVMe** at `/srv/immich/library` (`UPLOAD_LOCATION`), and the database at `/srv/immich/postgres`. The Samsung T7 is **not** live storage. It is the backup disk (next section). It is not in `/etc/fstab` and is only mounted while a backup runs.

(On 29 Nov 2026 the library was briefly moved to the T7 and moved straight back. The fstab line was removed; `/etc/fstab.bak-20261129-immich` is the pre-change copy and is identical to the current file.)

## Backups and restore

See **[backup.md](backup.md)**. It covers the T7 backup disk (label `backup`), `sudo omnidesk-backup` (the official Immich method: stop the server, DB dump first, then the whole `UPLOAD_LOCATION`), the monthly routine, verification, restoring to this server or to a brand-new one, and troubleshooting.

## immich-go (Google Takeout)

Binary: `~/.local/bin/immich-go` (v0.32.0).

Create an API key in the Immich UI: **Account Settings → API Keys**. Paste it into a shell variable; do not write it into this repo or into `immich-go.yaml` under `~/.services`.

```bash
read -s IMMICH_API_KEY
# paste the key, Enter (it will not echo)
```

**`.tgz` is not accepted.** This build errors on `.tgz` / `.tar.gz` ("immich-go can't use tgz archives"). Extract first, then point at the folder. Import every part of the same takeout together.

```bash
# Inspect, then extract (example). Pick a working directory with enough free space.
cd ~/Downloads
tar -tzf takeout-20261129T221216Z-1-001.tgz | head
mkdir -p ~/takeout-extract
tar -xzf takeout-20261129T221216Z-1-001.tgz -C ~/takeout-extract
tar -xzf takeout-20261129T221216Z-1-002.tgz -C ~/takeout-extract
# add more parts if they exist

# Dry run — no uploads
immich-go upload from-google-photos --dry-run \
  --server=http://127.0.0.1:2283 \
  --api-key="$IMMICH_API_KEY" \
  --log-file="$HOME/immich-go-dry-run.log" \
  "$HOME/takeout-extract"

# Real import
immich-go upload from-google-photos \
  --server=http://127.0.0.1:2283 \
  --api-key="$IMMICH_API_KEY" \
  --log-file="$HOME/immich-go-import.log" \
  "$HOME/takeout-extract"
```

`--server=http://127.0.0.1:2283` will **not** work from OmniDesk itself because the port is bound only to the tailnet IP. From the host use `--server=http://${TAILSCALE_IP}:2283` or `--server=http://${TAILSCALE_DNS_NAME}:2283`. From your laptop, either of those is fine while you are on the tailnet.

Useful flags (defaults in parentheses): `--include-archived` (true), `--include-partner` (true), `--sync-albums` (true), `--include-trashed` (false), `--include-unmatched` (false), `--dry-run`, `--pause-immich-jobs` (true). See `immich-go upload from-google-photos -h`.

After a successful import and a count check in the UI, delete the **archives and the extract directory only** — never anything under `/srv/immich`.

```bash
# Only after you have verified the import:
rm -i ~/Downloads/takeout-*.tgz
rm -rf ~/takeout-extract
```

If the takeout is still downloading (for example under `~/Downloads/takeout-*.tgz` via Guacamole), wait until every part has a stable size and `tar -tzf` lists it cleanly before extracting.

### Import log (29 Nov 2026)

The Takeout `takeout-20261129T221216Z-1-001/002.tgz` (79.5 GB) was extracted to `/srv/takeout-staging` and imported with the flags `--sync-albums --include-archived --include-partner --include-unmatched --people-tag --takeout-tag --manage-burst=Stack --manage-raw-jpeg=StackCoverRaw --manage-heic-jpeg=StackCoverHeic --on-errors=continue`. Results:

- 13,707 uploaded, 426 server assets upgraded to the Takeout original, 1,199 already on the server (phone uploads), 0 errors.
- A second run uploaded 10 stragglers. A third run found 15,337 duplicates and 0 new.
- The archives and the staging folder were deleted afterwards. Summaries are in `~/immich-import-2026-11-29/` on the host.

## iOS app backup

The iOS app does **not** reliably back up with the screen locked or the app in the background.

- A locked phone: uploads effectively stop.
- Background App Refresh may trickle a few items; do not trust it for a first or large backup.
- For a large run: plug the phone in, set **Auto-Lock** to **Never**, and leave Immich in the foreground until it finishes. Then restore Auto-Lock.
- Server URL in the app: `http://${TAILSCALE_DNS_NAME}:2283` (plain HTTP over the tailnet, intentionally).
- Create the admin account in Safari first if the app only offers a login form.

## Exposure (UFW / tailnet / HTTP only)

- Compose bind: `${TAILSCALE_IP}:2283:2283`. Confirm with `ss -lnt | grep 2283` — it must not say `0.0.0.0:2283`.
- UFW does not have (and does not need) a dedicated 2283 rule; the bind is what keeps it tailnet-only. See [README.md](README.md).
- Immich is **intentionally plain HTTP over the tailnet only** (decision 29 Nov 2026). `tailscale serve status` should say `No serve config`. Don't enable `tailscale serve` or HTTPS; the iOS app and the landing links use `http://…:2283`.

## Troubleshooting

**UI not loading / container unhealthy.**

```bash
cd ~/.services/immich
docker compose ps
docker compose logs --tail=150 immich-server
docker compose logs --tail=80 database
curl -I http://${TAILSCALE_IP}:2283
df -h / /srv/immich /srv/immich/library
```

**"Immich failed to start" / missing `.immich` markers.** The library path is empty or wrong (for example `UPLOAD_LOCATION` was changed in `.env`). Do not create fake marker files to bypass this. Fix the mount, then `docker compose up -d`. Markers live in each of `upload`, `thumbs`, `encoded-video`, `library`, `profile`, `backups`.

**Postgres will not start.** Usually a permissions or crash issue under `/srv/immich/postgres`. The directory is mode `700`. Do not move the database to the T7 or to a network share. Logs: `docker compose logs --tail=150 database`.

**Ran out of disk on the NVMe.** `df -h /` and `sudo du -xh /srv/immich /var/lib/docker --max-depth=2 | sort -h | tail`. The library is the large tree. Do not `docker system prune --volumes` as a first step (that will not free `/srv` anyway).

**Phone cannot connect.** Client must be on the tailnet. Recheck the URL (`http://`, port `2283`, MagicDNS name). From OmniDesk: `tailscale status --self` and `curl -I http://${TAILSCALE_IP}:2283`. See also the general Tailscale section in [README.md](README.md).

**Upload from the phone works, Takeout import fails with "can't use tgz archives".** Extract the `.tgz` files first, as above.

**API key rejected.** Create a new key in Account Settings and pass it as `--api-key`. An admin key is only needed for `--admin-api-key` (job management).

**Machine learning / thumbnails stuck.** `docker compose logs --tail=100 immich-machine-learning` and check the Jobs page in the Immich admin UI. `docker compose restart immich-machine-learning` is safe; the model cache is the `immich_model-cache` volume.

**`omnidesk-backup` failed.** See [backup.md › Troubleshooting](backup.md#troubleshooting). In short: read the `OMNIDESK-BACKUP FAILED` line and `sudo tail -n 60 /var/log/omnidesk-backup.log`. Common causes:

- `no filesystem labelled 'backup'`: the disk isn't plugged in. Check `lsblk -o NAME,MODEL,SERIAL,LABEL`.
- `mounted elsewhere`: the desktop auto-mounted it. Run `sudo umount` on it and rerun.
- `not enough space`: the disk is full.

The trap always restarts `immich_server`. If Immich is still down anyway, run `cd ~/.services/immich && docker compose up -d`. Rerunning is safe because rsync only copies what changed.
