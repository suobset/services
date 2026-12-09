# Backups: the T7 disk and `omnidesk-backup`

This guide is self-contained. You can follow it by hand without an agent. Commands run **on OmniDesk** unless they say otherwise. Run `sudo` commands as `<host-user>`.

## What gets backed up, and why this way

Today, only **Immich** is covered. Other stacks will be added to the same script later; until then, see "Backup (manual, occasional)" in [README.md](README.md).

Immich's official guide is https://docs.immich.app/administration/backup-and-restore. It says a usable backup needs **both**:

1. **The database.** Immich doesn't rescan folders; every album, face, tag, and "this file is that photo" link lives in Postgres. Files without the DB are just a pile of images.
2. **The whole `UPLOAD_LOCATION`** (here `/srv/immich/library`):
   - `library/`, `upload/`, `profile/`: originals and avatars. **Critical.**
   - `backups/`: Immich's own automatic daily DB dumps.
   - `thumbs/`, `encoded-video/`: can be regenerated, but copying them saves hours of reprocessing after a restore.

The guide also says to:

- Stop `immich-server` while copying, so the DB and the files match.
- If you can't stop it, take the **database first, files second**. A restore then has, at worst, a few extra files instead of broken photos.

`omnidesk-backup` does both: it stops the server, dumps the DB, then copies the files.

The script **never uses `rsync --delete`**. Photos you delete in Immich stay on the backup disk. That protects against accidental deletes. It also means the backup slowly grows, and after a restore Immich may list some "untracked files" (Administration › Maintenance). That's expected.

What is **not** backed up:

- `.env` with `DB_PASSWORD`. Only the key names are saved; a restore uses a new password.
- The ML model cache. It downloads again.
- The Postgres data directory itself. The dump replaces it.

## The pieces

| Item | Value |
|---|---|
| Backup disk | Samsung PSSD T7, 931.5G, serial `${BACKUP_DISK_SERIAL}` (usually `/dev/sda`) |
| Filesystem | GPT, one partition, **ext4, label `backup`** |
| Mount point | `/mnt/backup`. Mounted **only while a backup runs**. Not in `/etc/fstab`. |
| Script | `/usr/local/bin/omnidesk-backup` (source: `scripts/omnidesk-backup` in the services repo) |
| Log | `/var/log/omnidesk-backup.log` |
| On the disk | `immich/library/` (copy of `UPLOAD_LOCATION`), `immich/db/immich-pg_dump-<time>-<version>.sql.gz` (newest 12 kept), `immich/config/` (compose file, `.env` key names, Immich version), `immich/last-run.txt` |
| Live data | `/srv/immich/library` and `/srv/immich/postgres` on the internal NVMe |

The disk can stay plugged in. Because it isn't mounted between runs, a runaway command or a crash on the server can't damage it.

Install or update the script from a checkout of the repo:

```bash
sudo install -m 755 scripts/omnidesk-backup /usr/local/bin/
```

`sudo` does not keep exported variables. Put `IMMICH_COMPOSE_DIR` in `/etc/omnidesk.env` (mode `600`, not in git), or pass it on the command line (`sudo IMMICH_COMPOSE_DIR=... omnidesk-backup`).

```bash
printf 'IMMICH_COMPOSE_DIR=%s\n' "${HOST_HOME}/.services/immich" | sudo tee /etc/omnidesk.env
sudo chmod 600 /etc/omnidesk.env
```

The script contains no secrets. It reads `UPLOAD_LOCATION` and `IMMICH_VERSION` from `$IMMICH_COMPOSE_DIR/.env`, and the DB user and DB name from the `immich_postgres` container's environment (`POSTGRES_USER`, `POSTGRES_DB`). `pg_dump` runs inside the container, so no password is involved.

## First-time setup of a backup disk

You only do this once per disk. It **erases the disk**.

1. Plug the disk in and find it. Match the model, size, and **serial**, not just the `/dev/sdX` letter:

   ```bash
   lsblk -o NAME,SIZE,MODEL,SERIAL,FSTYPE,LABEL,MOUNTPOINTS
   ```

   The T7 shows `PSSD T7` with serial `${BACKUP_DISK_SERIAL}`. Stop if nothing matches. Never touch `nvme0n1`, which is the OS disk.
2. If the desktop auto-mounted it (under `/media/...`), unmount it: `sudo umount /dev/sdX1`.
3. Wipe, partition, and format it. Replace `sdX` with the letter you just confirmed:

   ```bash
   sudo wipefs -a /dev/sdX
   sudo parted -s /dev/sdX mklabel gpt mkpart backup ext4 0% 100%
   sudo mkfs.ext4 -L backup -m 0 /dev/sdX1
   ```

4. Create the mount point and check that the label resolves:

   ```bash
   sudo mkdir -p /mnt/backup
   sudo blkid -L backup        # prints e.g. /dev/sda1
   ```

5. Do **not** add it to `/etc/fstab`. The script mounts it by label each time.
6. Run the first backup (next section). The first run copies everything and takes longest.

Any disk with an ext4 filesystem labelled `backup` works, so a replacement HDD only needs steps 1–4. Only one disk labelled `backup` should be plugged in at a time.

## Run a backup

```bash
sudo omnidesk-backup
```

From another machine on the tailnet (also how a scheduled run calls it):

```bash
ssh <omnidesk-host> sudo /usr/local/bin/omnidesk-backup
echo "exit code: $?"
```

It's fully non-interactive. What happens, step by step:

1. Takes a lock (`/run/omnidesk-backup.lock`) so two runs can't overlap.
2. Checks that `UPLOAD_LOCATION` really is the Immich library (`upload/.immich` exists) and that `immich_postgres` is running.
3. Finds `LABEL=backup` and mounts it at `/mnt/backup`. It refuses if the disk is mounted somewhere else or doesn't have enough free space.
4. Runs a **live pre-pass**: `rsync -aHAX` of `UPLOAD_LOCATION` while Immich is still up. This keeps the downtime short.
5. Runs `docker stop immich_server`. The web UI and phone uploads pause; Postgres keeps running.
6. **Database first**, using the official command: `docker exec immich_postgres pg_dump --clean --if-exists --dbname=immich --username=<user> | gzip > /mnt/backup/immich/db/immich-pg_dump-<time>-<version>.sql.gz`. It checks the dump with `gzip -t` and that it isn't empty, then deletes dumps beyond the newest 12.
7. **Files second**: a final `rsync -aHAX` of the whole `UPLOAD_LOCATION` to `/mnt/backup/immich/library/`, with no `--delete`. This copy matches the dump exactly.
8. Runs `docker start immich_server`.
9. Saves the compose file, the `.env` key names (no values), and the Immich version under `immich/config/`.
10. **Verifies**:
    - every source file is on the backup with the same size;
    - the backup has at least as many files as the source;
    - all six `.immich` markers are present.
11. Writes `immich/last-run.txt` and the log, syncs, and **unmounts**.

If anything fails, an `EXIT` trap still restarts `immich_server` and unmounts the disk.

A monthly run usually means about a minute of Immich downtime: the time to dump the DB plus rsync whatever changed since the pre-pass. The first run, or one after a big import, takes longer. The phone app retries on its own.

Don't run a backup while an `immich-go` import is in progress.

## Read the result

- **Exit code:** `0` means OK. Anything else means it failed. An unmount failure after an otherwise good run exits `3`.
- **Last line on stdout** (always exactly one):
  - `OMNIDESK-BACKUP OK immich: 21345 files (98G) backed up, dump immich-pg_dump-20261229T101500-v3.4.2.sql.gz, disk 99G 832G 11%`
  - `OMNIDESK-BACKUP FAILED (exit 1): no filesystem labelled 'backup' - is the backup disk plugged in?`
- **Progress and rsync stats** go to stderr and to the log:

  ```bash
  sudo tail -n 40 /var/log/omnidesk-backup.log
  ```

## Check the disk is unmounted

After every run (and any time you want to check):

```bash
findmnt /mnt/backup || echo "not mounted (good)"
lsblk -o NAME,LABEL,MOUNTPOINTS | grep -i backup
```

If it's still mounted and no backup is running (`pgrep -f omnidesk-backup` prints nothing), run `sync && sudo umount /mnt/backup`.

## Verify a backup by hand

Mount it **read-only** so you can't change anything:

```bash
sudo mount -o ro LABEL=backup /mnt/backup
cat /mnt/backup/immich/last-run.txt
ls -lt /mnt/backup/immich/db/ | head -5                     # newest dumps
gzip -t /mnt/backup/immich/db/immich-pg_dump-*.sql.gz && echo "dumps OK"
ls /mnt/backup/immich/library/*/.immich                     # 6 markers
# every live file is on the backup (prints nothing if so):
sudo rsync -aHAXn --size-only --out-format='%n' /srv/immich/library/ /mnt/backup/immich/library/ | grep -v '/$'
sudo find /srv/immich/library -type f | wc -l
sudo find /mnt/backup/immich/library -type f | wc -l        # equal or larger
sudo umount /mnt/backup
```

Spot check: open one recent and one old photo from `/mnt/backup/immich/library/upload/...` in an image viewer before unmounting.

The only true test of a backup is a restore. About once a year, try the new-server restore below on a spare machine or VM.

## Monthly routine

About once a month, and before any Immich upgrade or big change:

1. Run `sudo omnidesk-backup` and check for the `OMNIDESK-BACKUP OK` line.
2. Check that `findmnt /mnt/backup` shows nothing.
3. Compare the counts in the summary with Immich's photo and video totals (Administration › Server Stats). The file counts are larger because they include thumbnails and encoded video. They should only go up from month to month.
4. Every few months, do "Verify a backup by hand".

There is no cron job on the host. If a scheduler (an agent routine, or cron on another machine) runs `ssh <omnidesk-host> sudo /usr/local/bin/omnidesk-backup`, it should report the final line and the exit code.


The official procedure is at https://docs.immich.app/administration/backup-and-restore (sections "Restore from Onboarding" and "Restore via Command Line"). **Restore with the same Immich version** the dump came from. It's in the dump filename and in `immich/config/immich-version.txt`. Pin `IMMICH_VERSION` to it, restore, then upgrade normally if you want a newer version.

## Before any restore

Mount the backup disk read-only for every restore:

```bash
sudo mkdir -p /mnt/backup && sudo mount -o ro LABEL=backup /mnt/backup
cat /mnt/backup/immich/last-run.txt
ls -lt /mnt/backup/immich/db/ | head      # newest dump first
```

## Restore to this server (OmniDesk)

- **Database only (bad upgrade or bad edit), files fine.** Administration › Maintenance › **Restore database backup**, then pick a dump. Immich creates a restore point first and rolls back if the restore fails. A dump from the T7 can be uploaded with **Select from computer**.
- **Files lost, database fine (some originals missing).** Stop the server and copy back without overwriting newer files, then start:

  ```bash
  cd ~/.services/immich && docker compose stop immich-server
  sudo mount -o ro LABEL=backup /mnt/backup
  sudo rsync -aHAX --ignore-existing /mnt/backup/immich/library/ /srv/immich/library/
  sudo umount /mnt/backup && docker compose up -d
  ```

- **Everything (NVMe died or `/srv/immich` is gone).** Follow [the new-server restore](#restore-to-a-brand-new-server-or-a-fresh-immich-install) on this host: `UPLOAD_LOCATION=/srv/immich/library`, `DB_DATA_LOCATION=/srv/immich/postgres`, and the existing compose and `.env`. After a full restore, run `sudo omnidesk-backup` again once everything checks out.


## Restore to a brand-new server or a fresh Immich install

1. Install Docker. Copy `docker-compose.yml` from `/mnt/backup/immich/config/` (or from git `immich/`), and create `.env` from `immich/.env.example`. Set `IMMICH_VERSION` to the backup's version and choose `UPLOAD_LOCATION` and `DB_DATA_LOCATION`. Use a **new** `DB_PASSWORD`; the dump doesn't depend on the old one. `DB_USERNAME` and `DB_DATABASE_NAME` should stay `postgres` and `immich` unless the old `env-keys-only.txt` shows otherwise. Put the tailnet IP of the new host in the port bind.
2. Copy the files back into the new `UPLOAD_LOCATION`, all six folders:

   ```bash
   sudo mkdir -p <UPLOAD_LOCATION>
   sudo rsync -aHAX --info=progress2 /mnt/backup/immich/library/ <UPLOAD_LOCATION>/
   ls <UPLOAD_LOCATION>/*/.immich     # backups encoded-video library profile thumbs upload
   ```

3. Restore the database. Pick **one** way.

   **UI way (recommended in the docs):** run `docker compose up -d`. On the welcome screen, click **Restore from backup**. Check the folder integrity screen, then select a dump from the list (Immich's own dumps in `backups/`) or use **Select from computer** to upload `immich/db/immich-pg_dump-*.sql.gz`. Click **Restore**.

   **Command-line way (the documented commands).** The database must be completely fresh, meaning the server has never run against it:

   ```bash
   cd ~/.services/immich
   docker compose down -v                 # CAUTION: removes this stack's containers/volumes
   sudo rm -rf <DB_DATA_LOCATION>         # only on a fresh install / when you intend to reset the DB
   docker compose pull
   docker compose create                  # create containers without starting them
   docker start immich_postgres
   sleep 10
   gunzip --stdout /mnt/backup/immich/db/immich-pg_dump-<timestamp>-<version>.sql.gz \
     | sed "s/SELECT pg_catalog.set_config('search_path', '', false);/SELECT pg_catalog.set_config('search_path', 'public, pg_catalog', true);/g" \
     | docker exec -i immich_postgres psql --dbname=immich --username=postgres --single-transaction --set ON_ERROR_STOP=on
   docker compose up -d
   ```

   If you see "relation already exists" or foreign-key errors, the server already ran against that database. Stop, delete `DB_DATA_LOCATION`, and redo from `docker compose create`. If your deployment can't start Postgres alone, set `DB_SKIP_MIGRATIONS=true` in `.env` for the restore and remove it afterwards.
4. Verify:
   - `docker compose ps` shows everything healthy.
   - `curl -s http://<tailnet-ip>:2283/api/server/ping` returns `{"res":"pong"}`.
   - The photo and video counts in the UI (or `GET /api/assets/statistics`) match the numbers from before the backup.
   - Open a few old photos and a video.
   - If you only restored originals, run the thumbnail and transcode jobs from Administration › Job Queues.
5. Phones: same URL if the host name is the same. Otherwise update the server URL in the app.


## Troubleshooting

**`no filesystem labelled 'backup'` (disk not found).**

- Is it plugged in? Run `lsblk -o NAME,SIZE,MODEL,SERIAL,LABEL`.
- If it's there with no label (or the wrong one), it was never set up, or it's a different disk. Check the serial.
- To relabel an existing ext4 backup disk without erasing it: `sudo e2label /dev/sdX1 backup`.
- USB issues: `sudo dmesg | tail -30`. Try another port or cable.

**Mount fails.**

- `already mounted` / `is mounted elsewhere`: the desktop auto-mounted it under `/media/...`. Unmount it (`sudo umount /dev/sdX1`) and rerun.
- `wrong fs type` / `bad superblock`: run `sudo fsck.ext4 -f /dev/sdX1` while it's **unmounted**, then rerun.
- If fsck can't fix it, the disk is failing. Get a new disk, set it up, and take a fresh backup while the live data is still fine.

**`not enough space` / disk full.**

- Check usage: `sudo mount LABEL=backup /mnt/backup && df -h /mnt/backup && sudo du -sh /mnt/backup/*/* ; sudo umount /mnt/backup`.
- Because there's no `--delete`, files deleted in Immich pile up. Options:
  - Use a bigger disk.
  - Start fresh: reformat this disk and do a full run, so it matches the live library exactly. Only do this while the live library is healthy.
  - Run a one-off mirror cleanup, which **permanently** drops deleted photos from the backup:
    `sudo mount LABEL=backup /mnt/backup && sudo rsync -aHAX --delete /srv/immich/library/ /mnt/backup/immich/library/ && sudo umount /mnt/backup`

**Immich container down.**

- The script refuses to run if `immich_postgres` isn't running. Start the stack with `cd ~/.services/immich && docker compose up -d`, wait until `docker compose ps` shows healthy, and rerun.
- If Immich is down **after** a run: the trap should have started it. Check `docker compose ps` and run `docker compose up -d`. The log shows whether `docker start` failed.
- If the dump step failed (`pg_dump` error): `docker compose logs --tail=80 database`.

**Permission errors.**

- `run with sudo`: the script must run as root. Use `sudo omnidesk-backup`.
- `sudo: a password is required` over ssh: the SSH user needs passwordless sudo for the script. Run it interactively, or add a sudoers rule just for `/usr/local/bin/omnidesk-backup`.
- `Permission denied` reading the backup by hand: `immich/` on the disk is mode `700` (root). Use `sudo`.
- `rsync: ... Operation not permitted` on the disk: the disk isn't ext4 (for example exFAT from the factory). Reformat it as in first-time setup.

**`another run is in progress`.** Another run holds the lock. Check with `pgrep -af omnidesk-backup`. If nothing is running, the lock on `/run` clears itself; just rerun.

**`files missing or different on backup`.** Something changed during the final rsync (unlikely, since the server is stopped), or there's a disk error. Rerun once. If it still fails, check `sudo dmesg | tail` for I/O errors.

**`FAILED (exit 24)` / `rsync ... some files vanished before they could be transferred`.** rsync exit code 24 means files disappeared while it was copying them. That's normal during the **live pre-pass**, because Immich is still running and creates and deletes temp files and thumbnails. Since this fix, the script logs a note for exit 24 on the pre-pass and carries on. The final pass runs with `immich_server` stopped and still fails on any rsync error, exit 24 included. If you see exit 24 on the final pass, something else is writing to the library. Check with `docker ps` that `immich_server` really was stopped, then rerun. Older copies of the script (before this fix) stopped at the pre-pass with `FAILED (exit 24)`. Reinstall it with `sudo install -m 755 scripts/omnidesk-backup /usr/local/bin/` and rerun.
