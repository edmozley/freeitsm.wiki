# 🧩 A backup companion tool for FreeITSM - reference design

**Status: REFERENCE DESIGN** · 7 December 2026 · for anyone building a backup tool for FreeITSM, in their own repository

*Why FreeITSM does not back itself up, and the eight-point contract: [Backup companion tools](Backup-Companion-Tools). The user guide: [Backup and restore](Backup-And-Restore).*

This page shows how a separate backup tool links to FreeITSM through the **backup manifest**, so it always backs up the right things without reaching into FreeITSM's code. It is written with the backup engine from [PR #535](https://github.com/edmozley/freeitsm/pull/535) in mind (encryption, pool, Verify, restore), but nothing here depends on it.

## The shape

```
 ┌──────────────── the server, or the Docker host ────────────────────────┐
 │                                                                       │
 │  FreeITSM (unchanged)                    the companion tool           │
 │  ┌──────────────────────────────┐        ┌──────────────────────────┐ │
 │  │ scripts/backup_manifest.php  │─JSON──▶│ 1. read the manifest     │ │
 │  │ scripts/db_verify_cli.php    │◀─run───│ 6. after a restore       │ │
 │  │ REST API /api/v1/...         │◀─HTTP──│ 5. report the result     │ │
 │  └──────────────────────────────┘        │ 2. dump the database     │ │
 │  database ◀────── its own read-only user─│ 3. copy folders, key,    │ │
 │  folders, key, config ◀──── read ────────│    configuration         │ │
 │                                          │ 4. encrypt, upload,      │ │
 │                                          │    verify, prune         │ │
 │                                          └────────────┬─────────────┘ │
 └───────────────────────────────────────────────────────┼───────────────┘
                                                         ▼
                                           a folder, NAS or S3 bucket
```

**The only three touch points** - and the only things FreeITSM promises to keep stable:

| Touch point | What the tool uses it for |
|---|---|
| `php scripts/backup_manifest.php --json` | What to back up, on this install, now |
| `php scripts/db_verify_cli.php --apply` | Bringing a restored database up to the installed version |
| The REST API (`/api/v1`, an API key) | Reporting each run as a ticket or a Morning Check result |

The tool never `require`s a FreeITSM file, reads FreeITSM's tables for anything but the dump, or writes into the app. That is what lets each side change without breaking the other.

## How it runs

| Install | The tool runs as | It reaches the manifest with |
|---|---|---|
| Linux / plain PHP | a command, from cron or a systemd timer | `php /var/www/freeitsm/scripts/backup_manifest.php --json` |
| Docker | a **sidecar** container in the same compose project, sharing FreeITSM's volumes (read-only) and the database network | `docker compose exec -T app php scripts/backup_manifest.php --json` - or the tool image includes PHP and mounts the app's code read-only |
| Windows | Task Scheduler | `C:\php\php.exe C:\inetpub\freeitsm\scripts\backup_manifest.php --json` |

Its own settings - where FreeITSM is, the target, the schedule, how many to keep, its database user, the API key - live in **its own** configuration file, never in FreeITSM's database.

## One run, step by step

### 1. Read the manifest

```bash
php scripts/backup_manifest.php --json > manifest.json; echo $?
```

- Check `format` is `freeitsm-backup-manifest`. If `version` is **higher** than the tool knows, stop and report it - a field changed meaning. New fields in the same version are fine to ignore.
- **Exit code 1** means the database was unreachable: the list is incomplete (Files' location unknown). Fail the run and report it.
- Show every entry of `warnings` in the run's log and report. The important one today: Files is in an S3 bucket, which a copy of the server does not include.
- Keep the manifest **inside the backup** - at restore time it says where everything came from.

### 2. Dump the database

The manifest names the database and the server (`database.name`, `database.server`) and prints a consistent dump command (`database.consistent_dump`), but **never** a user or a password. The tool brings its own: a dedicated **read-only** MySQL / MariaDB user is best.

```sql
CREATE USER 'freeitsm_backup'@'%' IDENTIFIED BY '...';
GRANT SELECT, SHOW VIEW, TRIGGER, LOCK TABLES, PROCESS ON freeitsm.* TO 'freeitsm_backup'@'%';
```

Either `mysqldump --single-transaction --routines --triggers` (the simplest, where the client is installed), or a dump written in PHP inside one `REPEATABLE READ` transaction - as PR #535 does, which also handles `DEFAULT CURRENT_TIMESTAMP` columns and BIT / binary values, and ends with an end record so a cut-off dump is refused.

### 3. Copy the files

From the manifest:

- every `folders[].path` - drop any path inside another listed path (the outer one covers it), or simply read `--paths`, which already does;
- `encryption_key.path` - **always**. A backup without it restores every saved secret as unreadable;
- every `config_files` entry (they hold the database password - encrypt the backup);
- when `files.storage` is `s3`: the bucket is **not** on the server. Either say so in the report and leave it to the bucket's own backup (versioning, replication), or - if the tool is given its own read-only credentials for that bucket in its configuration - copy it. The manifest names the bucket but never gives its keys.

Keep each folder's **`store` key** with its files. On a different server the folders may live elsewhere; the store key is how a restore finds the new place (step 6).

### 4. Encrypt, store, verify, prune

This is the tool's own business. The engine in PR #535 fits as it is: a passphrase-locked keypair (scheduled runs need only the public half), each object sealed and streamed (secretstream, 64 KiB chunks, so truncation and tampering are caught), an incremental pool with opaque names, a sample read back each run, pruning to N sets, and Verify. What changes from the PR:

| In PR #535 | In the companion tool |
|---|---|
| `FILE_STORES`, `fileStoreDir()`, `storagePersistenceDirectories()` | the manifest's `folders` |
| `connectToDatabase()`, `config.php` | its own database user and configuration |
| `files_versions` for the Files inventory | walk the Files folder (or the bucket, with its own credentials) |
| `system_settings` for target, schedule, keyring | its own configuration file |
| the job scheduler, `backup_runs`, Watchtower card, bell | its own schedule (cron, timer, Task Scheduler) and log, and step 5 |
| `includes/storage/s3_driver.php` | its own S3 client (a copy, or an SDK) |
| the in-app restore and maintenance mode | step 6, with the app stopped |

### 5. Report the run - through the REST API

Create an API key in FreeITSM (System → API) with only what reporting needs, and keep it in the tool's configuration.

**A failure becomes a ticket** - it lands in the queue like any incident (needs the key's *Tickets: create* permission):

```bash
curl -X POST https://helpdesk.example.com/api/v1/tickets \
  -H "Authorization: Bearer $FREEITSM_API_KEY" -H "Content-Type: application/json" \
  -d '{"subject": "Backup failed: freeitsm nightly", "description": "Run 2026-12-07 02:00 - the S3 target refused the upload (403). Last good backup: 2026-12-06 02:00.", "requester_email": "backups@example.com"}'
```

**Every run can tick a Morning Check** - create a check called, say, "Backups" in Morning Checks, then record its result each morning (needs *Morning check results: record*). One result per check per day; recording again the same day replaces it:

```bash
curl -X POST https://helpdesk.example.com/api/v1/morning-checks/results \
  -H "Authorization: Bearer $FREEITSM_API_KEY" -H "Content-Type: application/json" \
  -d '{"check_id": 12, "status_id": 1, "notes": "Backup 2026-12-07 02:00: 18,402 files, 2.1 GB, verified sample OK"}'
```

`GET /morning-check-statuses` lists the statuses and their ids (a status that requires notes refuses a result without them). A backup that worked can stay quiet in the queue; one that failed must never be silent.

### 6. Restore

With the app **stopped**:

1. Stop the web server, or the `app` container.
2. Run the manifest **of the install being restored onto** (it may be a new server, a new version), and match folders by **`store` key**, not by path: a store's files go to wherever that store lives now. Never write outside the listed folders; refuse `..`, absolute or backslashed paths in a backup's file list.
3. Restore the database (into an empty database), the folders, the configuration files where the new install wants them, and **the encryption key** at `encryption_key.path`.
4. `php scripts/db_verify_cli.php --apply` - brings an older backup up to the installed version.
5. Start the app. Open a ticket with an attachment, and a mailbox's settings: an unreadable password means the key does not match the backup.

**A test restore** (into a scratch database and folder, never over the live install) is the same steps pointed elsewhere - worth offering as one command, and recording as a Morning Check of its own.

## Being listed on the guide

A tool that follows this design and [the contract](Backup-Companion-Tools#the-contract-for-a-backup-tool) can be listed under *Community tools* on [Backup and restore](Backup-And-Restore), marked **community-maintained**, if it:

- lives in its author's own repository, with its own issues page and a licence;
- reads the manifest on every run (no list of its own);
- says plainly what it does not back up (an S3 Files bucket without credentials);
- has a test-restore command.

FreeITSM's side - the manifest, `db_verify_cli.php` and the REST endpoints above - is kept compatible: a breaking change to the manifest raises its `version`, and is announced in the release notes.

## See also

- [Backup companion tools](Backup-Companion-Tools) - the decision and the contract
- [Backup and restore](Backup-And-Restore) - the user guide
- [REST API](REST-API) - API keys and permissions
