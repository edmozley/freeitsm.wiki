# 🧩 Backup companion tools - the decision and the contract

**Status: DECIDED** · 7 December 2026 · Ed

*User guide: [Backup and restore](Backup-And-Restore). This page is for anyone building a backup tool for FreeITSM, and for anyone wondering why FreeITSM does not back itself up.*

## The decision

**FreeITSM does not make, store or restore backups.** Backups belong to whoever runs the server, with a proper backup tool. FreeITSM's part is to say exactly **what** needs backing up on an install - the [backup manifest](#the-backup-manifest) - and to help **watch** backups through what it already does: tickets and Morning Checks over the REST API.

### Why (Ed, 7 December 2026)

A full backup feature was proposed and built, to a high standard, by [@cloudcogsio](https://github.com/cloudcogsio) ([#286](https://github.com/edmozley/freeitsm/issues/286), [PR #535](https://github.com/edmozley/freeitsm/pull/535)): encrypted, scheduled, incremental backups to a folder or S3, with Verify and a command-line restore. It was declined for reasons of **scope, not quality**:

- **Backups are an infrastructure job.** Tools built for them (Veeam, Rubrik, restic, Borg, snapshots, managed databases) do it better: tested restores, off-site copies, retention, their own alerting. ITIL draws the same line - service continuity and backup sit with infrastructure and operations; an ITSM tool records and tracks them (changes, configuration items, morning checks), it does not perform them.
- **The failures would land on FreeITSM.** A misconfigured backup, one that fails without anyone noticing, a lost passphrase, a restore that removes newer data - each reads as "FreeITSM lost my data".
- **It would never be finished.** Every schema change and every MySQL / MariaDB version is something backup and restore code has to keep up with, for good, in a project one person looks after.
- **Restoring from inside the app** (the proposed follow-up) replaces the live database from a web page: the riskiest form of all.

What the proposal got right is kept: the **encryption key** is the piece people forget, and small installs often have no backup at all. The [guide](Backup-And-Restore) and the manifest answer both without FreeITSM taking backups on.

### Decided

| Question | Decision |
|---|---|
| Should FreeITSM back itself up? | **No** - not in the app, not as a FreeITSM-branded tool |
| What does FreeITSM provide? | The read-only [backup manifest](#the-backup-manifest), the [guide](Backup-And-Restore), and this contract |
| Restore from inside the app (a maintenance mode)? | **No** - restore is the backup tool's job, with the app stopped |
| Companion tools | Welcome, built and maintained by their authors in their own repositories, and listed on the guide as **community-maintained** |

## The contract for a backup tool

*How a tool meets it, step by step - discovery, the dump, files, reporting through the REST API, restore: [Reference design](Backup-Companion-Tool-Design).*

Anything that backs up FreeITSM should:

1. **Read the manifest** (`php scripts/backup_manifest.php --json`) on every run, never a list of its own - a release can add a folder, and the manifest is updated with it.
2. **Take the database with a consistent dump** (`mysqldump --single-transaction`, or the server's own equivalent) - never the raw database files of a running server.
3. **Back up every path** in `folders`, the `encryption_key` and the `config_files`, from the same run as the dump.
4. **Honour the warnings**: when Files is in an S3 bucket, say that the bucket needs its own backup.
5. **Encrypt** what it stores: the configuration holds the database password, the key opens every saved secret.
6. **Restore with the app stopped**, then run `php scripts/db_verify_cli.php --apply` so an older backup is brought up to the installed version, then start it.
7. **Report failures where people will see them** - a ticket, or a Morning Check, through the [REST API](REST-API) with an API key - never silently.
8. **Never claim more than it checked**: a backup that was not test-restored has not been proved.

## The backup manifest

`scripts/backup_manifest.php`, from FreeITSM 6.1.1. Command line only (`scripts/.htaccess`); reads, never writes.

| Option | Output |
|---|---|
| *(none)* | Readable: the database, the folders (one listed folder covering any inside it), the key, the configuration, the warnings, how to restore |
| `--paths` | One path per line, none inside another - for `restic --files-from`, `rsync --files-from`, `tar -T` |
| `--json` | Everything, for programs |

### The JSON (format `freeitsm-backup-manifest`, version 1)

```json
{
  "format": "freeitsm-backup-manifest", "version": 1, "freeitsm": "6.1.1",
  "app_root": "/var/www/html",
  "database": { "name": "freeitsm", "server": "db", "version": "8.0.40",
                "consistent_dump": "mysqldump --single-transaction --routines --triggers freeitsm" },
  "folders": [ { "store": "ticket-attachments", "path": "/var/www/html/tickets/attachments", "exists": true }, "..." ],
  "files": { "storage": "folder", "path": "/var/www/html/uploads/files", "exists": true },
  "encryption_key": { "path": "/var/www/encryption_keys/freeitsm.key", "exists": true, "note": "..." },
  "config_files": [ "/var/www/html/config.php", "/var/www/db_config.php" ],
  "warnings": [],
  "restore": [ "Stop the web server ...", "..." ]
}
```

`version` rises only when a field changes meaning or goes; new fields can appear without it. `files.storage` is `folder`, `s3` (with `endpoint`, `bucket`, `prefix` - never the keys) or `unknown` (the database was down; exit code 1).

### Where each part comes from

The manifest reads the same places FreeITSM does, so it cannot drift from them:

| Part | Source |
|---|---|
| Upload stores | `FILE_STORES` / `fileStoreDir()` (`includes/file_stores.php`) - follows a store when it is moved |
| Docker's volume folders | `storagePersistenceDirectories()` (`includes/storage_persistence.php`) - the whole of `uploads/`, so a folder added without being registered is still caught |
| Files | `filesStorageConfig()` - a folder, or an S3 bucket (named, keys never shown) |
| The key | `ENCRYPTION_KEY_PATH` (config, environment, or the default) |
| Configuration | `config.php` and the `db_config.php` it loaded (`get_included_files()`) |

```php
// scripts/backup_manifest.php - the folders: the stores, then Docker's list on top
foreach (FILE_STORES as $key => $store) {
    $dir = $norm(fileStoreDir($key));
    $folders[] = ['store' => $key, 'path' => $dir, 'exists' => is_dir($dir)];
}
foreach (storagePersistenceDirectories() as $d) {
    if (!empty($d['critical'])) continue;   // the key's folder: listed as the key
    ...
}
```

**TRAP:** nothing secret is ever printed - no database user or password, no S3 keys, not the key's contents. A manifest gets pasted into tickets, runbooks and chats. `tests/backup-manifest.php` checks it, including with Files switched to a ZZ S3 setting.

### Tests

`tests/backup-manifest.php` - see [Developer tests - System](Developer-Tests-System#testsbackup-manifestphp).

## See also

- [Backup and restore](Backup-And-Restore) - the guide
- [A companion tool - reference design](Backup-Companion-Tool-Design)
- [Installation](Installation) - Docker volumes
- [File storage locations - design](File-Storage-Locations-Design)
