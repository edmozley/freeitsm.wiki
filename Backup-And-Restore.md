# 💾 Backup and restore

*For whoever runs the server FreeITSM is on. FreeITSM does not make its own backups - your server's backup tool does that - but it tells that tool exactly what matters. Why it is done this way: [Backup companion tools](Backup-Companion-Tools).*

## The three things (four, counting configuration)

A FreeITSM install that can be brought back after a lost server needs **all** of these, from the same moment:

| | What | Why |
|---|---|---|
| 1 | **The database** | Every ticket, setting, person and record |
| 2 | **The folders of uploaded files** | Attachments, documents, Files, recordings, course content, branding - the database only holds where they are |
| 3 | **The encryption key** | Mailbox passwords, integration keys and other saved secrets are encrypted with it. **Without it they can never be read again** - and it lives outside the application folder, so it is the one most often forgotten |
| 4 | **The configuration files** | `config.php` and `db_config.php`: how FreeITSM finds its database. They hold the database password, so keep the backup encrypted |

The application's own code is not on the list: reinstall the same version (or a newer one) and put these back.

## Step 1 - ask FreeITSM what to back up

On the server, in the FreeITSM folder:

```bash
php scripts/backup_manifest.php
```

It lists, for **this** install, the database, every folder that holds uploaded files (wherever each one lives), the encryption key and the configuration files - with a warning if something will not be caught, such as Files keeping its content in an S3 bucket. It only reads, and never shows a password or a secret.

For a backup tool:

```bash
php scripts/backup_manifest.php --paths   # one path per line
php scripts/backup_manifest.php --json    # everything, for scripts
```

Run it again after an upgrade: a release that adds a folder adds it to the list by itself.

On Docker: `docker compose exec app php scripts/backup_manifest.php` (the paths are inside the container - see [Docker](#docker) below).

*In the app: System → Help → Encryption → Backups & recovery.*

## Step 2 - a consistent copy of the database

A database copied file-by-file while it is running may not restore. Take a dump instead, which is consistent while FreeITSM keeps working:

```bash
mysqldump --single-transaction --routines --triggers freeitsm > freeitsm.sql
```

(the manifest prints the line with your database's name). Run it just before your backup tool, so the dump is in the backup.

## Step 3 - point your backup tool at it

FreeITSM works with any backup tool. What to do depends on the **kind** of tool, not the brand:

| Kind | Examples | What to do |
|---|---|---|
| **A backup agent on the server** | Veeam, Rubrik, Commvault, Cohesity, Acronis, Windows Server Backup | Include the folders from the manifest, the key file and the configuration files. For the database, use the product's MySQL / MariaDB support, or a pre-job script that runs the dump above |
| **File-level tools** | restic, Borg, Kopia, rsync | Give them the manifest's path list and the dump - see the example below |
| **Whole-machine snapshots** | Proxmox, Hyper-V, VMware, cloud VM snapshots | They capture everything, but the database may be caught mid-write. Take the dump just before the snapshot (most have a pre-snapshot hook) |
| **Docker** | volume backups, host backups | See [Docker](#docker) |
| **A managed database** | Amazon RDS, Azure Database, hosted MySQL | The provider backs up the database; you still need the folders, the key and the configuration |

**Files in an S3 bucket:** if Files → Settings → Storage keeps Files in a bucket, a backup of the server does not include it. Back the bucket up with the storage provider's own tools (versioning, replication, a backup service). The manifest says so when it applies.

### Example: restic, nightly

```bash
cd /var/www/freeitsm
mysqldump --single-transaction --routines --triggers freeitsm > /var/backups/freeitsm.sql
php scripts/backup_manifest.php --paths | restic backup --files-from - /var/backups/freeitsm.sql
```

### Docker

Everything FreeITSM keeps is on named volumes in `docker-compose.yml` - the upload folders, `encryption-keys` (the key), `db-data` (the database) and `tls` (the HTTPS certificate). Back up the volumes and a dump:

```bash
docker compose exec db mysqldump --single-transaction --routines --triggers -u root -p freeitsm > freeitsm.sql
```

The configuration is the `environment:` section of your `docker-compose.yml` - keep a copy of that file. A container rebuilt without its volumes starts empty, which is why every path in the manifest must be a volume ([Installation](Installation#updating-a-docker-install-to-540-copy-your-files-out-first)).

## Restoring

1. **Stop the web server** (or the container), so nothing changes while you restore.
2. **Put back** the database (`mysql freeitsm < freeitsm.sql`), the folders, the configuration files and **the encryption key**, at the paths the manifest showed.
3. **Run Database Verification**, which brings an older backup up to the version now installed:
   ```bash
   php scripts/db_verify_cli.php --apply
   ```
4. **Start the web server**, sign in, and open a ticket with an attachment and a mailbox's settings - if the mailbox password shows as unreadable, the key that was restored is not the one the backup was made with.

## Test a restore

A backup that has never been restored is a hope, not a backup. Every few months:

- [ ] Restore into a **scratch** database and folder on another machine (never over the live install).
- [ ] Sign in, open a few tickets **with attachments**, a Files document and a Knowledge article with a picture.
- [ ] Open a mailbox or integration's settings: the saved secrets must read (proof the key matches).
- [ ] Note how long it took - that is your real recovery time.
- [ ] Record it: a Morning Check "Restore tested", or a change for the test.

## Being told when a backup fails

Let FreeITSM watch the backups it does not make: most backup tools can run a command when a job fails or succeeds. With a [REST API](REST-API) key, that command can:

- **raise a ticket** when a backup fails, so it lands in the queue like any other incident, or
- **record a Morning Check** each morning - "Backups: OK" or not.

## Community tools

A companion backup tool built for FreeITSM may be published by the community; if so it is listed here, clearly marked as community-maintained. Anything that follows [the companion-tool contract](Backup-Companion-Tools#the-contract-for-a-backup-tool) ([reference design](Backup-Companion-Tool-Design)) uses the same manifest, so it backs up the same things.

## See also

- System → Encryption (in the app, with its help) - the key, and what it protects
- [Installation](Installation) - Docker volumes
- [Backup companion tools](Backup-Companion-Tools) - the decision, and the contract for tool builders
