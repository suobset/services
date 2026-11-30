# Immich

Photo backup and library (Google Photos replacement). Four containers: `immich_server`, `immich_machine_learning`, `immich_postgres`, `immich_redis`.

- **URL:** http://${TAILSCALE_DNS_NAME}:2283 (also http://${TAILSCALE_IP}:2283)
- **Bind:** `${TAILSCALE_IP}:2283` only (tailnet IPv4). Not published on LAN or IPv6.
- **Compose:** `~/.services/immich/docker-compose.yml`
- **Env:** `~/.services/immich/.env` (mode `600`, **never** commit). Template: `immich/.env.example` in git.
- **Pinned version:** `IMMICH_VERSION=v3.4.2` (set in `.env`; interpolate `${IMMICH_VERSION:-release}` in compose)
- **Images:** `ghcr.io/immich-app/immich-server:v3.4.2`, `ghcr.io/immich-app/immich-machine-learning:v3.4.2`, plus digest-pinned Immich Postgres and Valkey (see compose)
- **Library (photos, thumbs, encoded video, official DB dumps):** `/srv/immich/library` (`UPLOAD_LOCATION`)
- **Database data dir:** `/srv/immich/postgres` (`DB_DATA_LOCATION`) — stays on the internal NVMe even after the library moves to the T7
- **ML models:** Docker volume `immich_model-cache`
- **Timezone:** `<host-timezone>`
- **immich-go:** `~/.local/bin/immich-go` (v0.32.0), already on `PATH` for login shells
- **`tailscale serve` / HTTPS:** not configured yet. The app talks HTTP on :2283 over the tailnet.

Immich is **not** a special "external drive" product. It stores files in whatever directory `UPLOAD_LOCATION` points at. "External Libraries" in the Immich UI is a different, read-only feature for indexing folders in place; that is not how the T7 will be used.

## Layout

```
~/.services/immich/
  docker-compose.yml              # published port bound to ${TAILSCALE_IP}:2283
  docker-compose.yml.orig-v3.4.2  # upstream copy from the v3.4.2 install (host only)
  .env                            # secrets + paths; gitignored
  example.env                     # upstream example (host only; may exist)

/srv/immich/
  library/                        # UPLOAD_LOCATION, currently on the internal NVMe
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
3. Download the official `docker-compose.yml` for that tag and diff it against the live file. Postgres and Redis image **digests** often change; update those lines, but **keep** the tailnet bind `'${TAILSCALE_IP}:2283:2283'`.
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

## Backups

Immich writes official PostgreSQL dumps under `/srv/immich/library/backups/` (you should see an `.immich` marker there even before the first dump). Keep those dumps **with** the library when you copy the tree.

Manual extra dump (safe to run while Immich is up, but prefer a quiet moment):

```bash
# Do not put the password on the command line:
docker exec -t immich_postgres pg_dumpall -U postgres | gzip > "$HOME/immich-pg-dumpall-$(date +%F).sql.gz"
```

The planned occasional backup to the repurposed Time Machine HDD (`omnidesk-backup`) is: mount that disk by label, pause Immich jobs, `rsync` the library (which includes `backups/`), and include a backup encryption key (the "<backup-key-name>" key in that plan). That key and the HDD workflow are **not on the box yet**. When they are, store the key outside this git repo, mode `600`, and copy it with the library. The rsync should not delete files on the HDD that were deleted in Immich (no `--delete` unless you decide otherwise). Verify file counts and size, log the run, then unmount.

Until that disk exists, do not delete the Google Photos library.

## Planned T7 migration

Goal: make the 1 TB Samsung T7 the primary **library** disk, with the database still on the internal NVMe.

**Do not do this until the phone upload is finished and you have explicitly pinged to start.** The wipe of the T7 has already been confirmed for that moment. Re-check the serial immediately before any destructive command.

Current hardware (as of 29 Nov 2026):

| Disk | How to recognize it | Role |
|---|---|---|
| Internal NVMe | `/dev/nvme0n1`, serial `<root-disk-serial>`, ext4 label `${ROOT_FS_LABEL}` | OS, `/srv/immich/postgres`, and (today) `/srv/immich/library` |
| Samsung T7 | `/dev/sda`, serial **`${BACKUP_DISK_SERIAL}`**, 931.5G | Target library disk. Today it is a single **exFAT** partition (`/dev/sda1`, label `T7`, UUID `<backup-disk-uuid>`) and is **not** mounted. That UUID will change after a wipe. |

Planned shape, after the migration:

1. Stop Immich: `cd ~/.services/immich && docker compose stop`
2. Identify the disk again: `lsblk -o NAME,SIZE,TYPE,FSTYPE,LABEL,UUID,SERIAL,MOUNTPOINT,MODEL` — **abort unless serial is `${BACKUP_DISK_SERIAL}`**.
3. Copy `/srv/immich/library` to a temporary location **or** rsync it onto the T7 mounted at a temporary mountpoint (so you never format the only copy).
4. Wipe and `mkfs.ext4` the T7 (only after the copy is verified). Label it clearly, e.g. `immich`.
5. Mount by the **new** UUID at `/srv/immich/library` and add fstab with `nofail` so OmniDesk still boots if the drive is unplugged:

```fstab
UUID=<new-ext4-uuid>  /srv/immich/library  ext4  defaults,nofail,x-systemd.device-timeout=10s  0  2
```

6. Confirm the `.immich` marker files are present under `upload/`, `thumbs/`, `encoded-video/`, `library/`, `profile/`, and `backups/`.
7. `docker compose up -d` and verify the UI, photo counts, and a test upload.
8. Only then remove the temporary copy from the NVMe.

`UPLOAD_LOCATION` can stay `/srv/immich/library`. `DB_DATA_LOCATION` stays `/srv/immich/postgres` on the NVMe. Network shares are not supported for the database.

### What happens if the T7 is pulled

- Photos already on the drive are fine. The database is on the NVMe, so Immich does not "forget" the library.
- A file that was being written at the moment of the pull can be truncated. The phone (or a retry) should upload that one again.
- ext4 journaling keeps the filesystem consistent; `nofail` means a reboot without the drive still gets you a login.
- After a reboot without the drive, `/srv/immich/library` is an empty (or missing) mount point. Immich looks for the hidden `.immich` markers and **refuses to start** rather than writing a second library onto the NVMe. Leave it that way.
- If Immich is still running when you pull the drive, the UI will fail to load thumbnails and new uploads will error. The phone keeps those photos and retries later.

### Recover after plugging it back in

The running containers will not see a mount that appeared after they started. Remount, then restart Immich:

```bash
lsblk -o NAME,SIZE,SERIAL,FSTYPE,UUID,LABEL,MOUNTPOINT
# serial must be ${BACKUP_DISK_SERIAL}
sudo mount -a
# or: sudo mount UUID=<t7-ext4-uuid> /srv/immich/library
ls /srv/immich/library/*/.immich
cd ~/.services/immich && docker compose restart
docker compose ps
curl -I http://${TAILSCALE_IP}:2283
```

Do not "fix" a missing mount by pointing `UPLOAD_LOCATION` at a new empty directory. If you ever find a half-written library on the NVMe **and** one on the T7, stop the stack and compare; do not rsync in either direction until you know which tree is real.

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

## iOS app backup

The iOS app does **not** reliably back up with the screen locked or the app in the background.

- A locked phone: uploads effectively stop.
- Background App Refresh may trickle a few items; do not trust it for a first or large backup.
- For a large run: plug the phone in, set **Auto-Lock** to **Never**, and leave Immich in the foreground until it finishes. Then restore Auto-Lock.
- Server URL in the app: `http://${TAILSCALE_DNS_NAME}:2283` (HTTP, no HTTPS until `tailscale serve` is approved and configured).
- Create the admin account in Safari first if the app only offers a login form.
- After the T7 migration the URL stays the same; no app change is needed.

## Exposure (UFW / tailnet / HTTPS)

- Compose bind: `${TAILSCALE_IP}:2283:2283`. Confirm with `ss -lnt | grep 2283` — it must not say `0.0.0.0:2283`.
- UFW does not have (and does not need) a dedicated 2283 rule; the bind is what keeps it tailnet-only. See [README.md](README.md).
- `tailscale serve status` is currently `No serve config`. Turning on HTTPS is a separate, deliberate change (it would affect how the iOS app and landing links are written). Do not enable it as a side effect of troubleshooting.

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

**"Immich failed to start" / missing `.immich` markers.** The library path is empty, is the wrong disk, or the T7 is unplugged. Do not create fake marker files to bypass this. Fix the mount, then `docker compose up -d`. Markers live in each of `upload`, `thumbs`, `encoded-video`, `library`, `profile`, `backups`.

**Postgres will not start.** Usually a permissions or crash issue under `/srv/immich/postgres`. The directory is mode `700`. Do not move the database to the T7 or to a network share. Logs: `docker compose logs --tail=150 database`.

**Ran out of disk on the NVMe (before the T7 migration).** `df -h /` and `sudo du -xh /srv/immich /var/lib/docker --max-depth=2 | sort -h | tail`. The library is the large tree. Do not `docker system prune --volumes` as a first step (that will not free `/srv` anyway).

**Phone cannot connect.** Client must be on the tailnet. Recheck the URL (`http://`, port `2283`, MagicDNS name). From OmniDesk: `tailscale status --self` and `curl -I http://${TAILSCALE_IP}:2283`. See also the general Tailscale section in [README.md](README.md).

**Upload from the phone works, Takeout import fails with "can't use tgz archives".** Extract the `.tgz` files first, as above.

**API key rejected.** Create a new key in Account Settings and pass it as `--api-key`. An admin key is only needed for `--admin-api-key` (job management).

**Machine learning / thumbnails stuck.** `docker compose logs --tail=100 immich-machine-learning` and check the Jobs page in the Immich admin UI. `docker compose restart immich-machine-learning` is safe; the model cache is the `immich_model-cache` volume.

**After a host reboot Immich is down and the T7 was not plugged in.** Leave it down, plug the drive in, `sudo mount -a`, confirm markers, then `docker compose up -d`. See "Recover after plugging it back in."
