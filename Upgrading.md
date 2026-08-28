# Upgrading FreeITSM

How to move an existing installation to a newer version, and the handful of things
that are worth knowing **before** you do it rather than afterwards.

If you are installing for the first time, you want [Installation](Installation) instead.

---

## The short version

| | |
|---|---|
| **Docker** | Copy your files out of the container, `git pull`, `docker compose up -d --build`, copy them back if anything is missing |
| **Manual (WAMP/XAMPP/LAMP)** | `git pull` over the top of the install |
| **Both, afterwards** | **System &rarr; Database Verification**, then press **Run** |

The rest of this page explains why the Docker route has an extra step.

---

## 1. Docker: only volumes survive an update

This is the single most important thing on this page, because getting it wrong looks
exactly like data loss.

`docker compose up -d --build` does not update the running container. It builds a new
image and **throws the old container away**, replacing it with a fresh one. Everything
inside that old container goes with it.

A **volume** is the exception. Volumes are storage that lives outside the container and
gets re-attached to the new one. That is why your database survives an update: it is on
the `db-data` volume.

So the rule is:

> **A directory that is not on a volume is deleted every time you update.**

The failure this produces is a nasty one, because it is only *half* a loss. The database
rows describing your files survive on `db-data`. The files themselves do not. So FreeITSM
correctly tells you that a file is **"recorded but missing from storage"** &mdash; which
reads like corruption, when in fact the record is fine and the file was thrown away by
Docker.

That is what happened in [issue #109](https://github.com/edmozley/freeitsm/issues/109).
The shipped `docker-compose.yml` persisted two folders and the application writes to
nine, so documents attached to tickets, screen recordings, uploaded LMS content, branding
logos and several others were destroyed on every single update. Fixed in update
**#1256** &mdash; all nine are now on volumes.

### Everything the application writes to

If you have customised `docker-compose.yml`, check it against this list. The
authoritative copy is the **Upload directories** and **Module-specific runtime content**
blocks of `.gitignore`.

| Directory | What is in it |
|---|---|
| `tickets/attachments` | Attachments that arrived on inbound email |
| `change-management/attachments` | Files attached to a change record |
| `uploads` | Documents attached to tickets, notes, assets and articles; asset import files |
| `recordings` | Screen recordings made from the self-service portal |
| `lms/content` | Uploaded course content and SCORM packages |
| `contracts/rfp-builder/uploads` | Files uploaded to an RFP |
| `system/uploads/branding` | Your logo and other branding images |
| `war-room/attachments` | Files shared in a war room |
| `/var/www/encryption_keys` | **The encryption key** &mdash; see below |

### The encryption key matters more than any of them

The key at `/var/www/encryption_keys/freeitsm.key` is what mailbox passwords, API
credentials and other stored secrets are encrypted with. It is generated once, on first
boot, by `docker/entrypoint.sh`.

**Lose it and those values cannot be recovered.** They are not corrupt and they are not
repairable &mdash; you would have to re-enter every mailbox password and integration
credential by hand. It is on the `encryption-keys` volume for exactly this reason. Never
delete that volume, and include it in your backups.

### The update that installs this fix is still a lossy one

Worth reading twice if you are on Docker and updating from anything before #1256.

Adding a volume protects you from the *next* update onwards. It does not rescue files
that are in your container **right now**, because Docker seeds a newly created volume
from the **image**, not from your old container. So the very update that adds the volumes
will still discard whatever is currently sitting in those folders.

**Copy them out first, while the current container is still running:**

```bash
docker compose cp app:/var/www/html/uploads ./backup/uploads
docker compose cp app:/var/www/html/recordings ./backup/recordings
docker compose cp app:/var/www/html/lms/content ./backup/lms-content
docker compose cp app:/var/www/html/system/uploads/branding ./backup/branding
docker compose cp app:/var/www/html/contracts/rfp-builder/uploads ./backup/rfp-uploads
docker compose cp app:/var/www/html/war-room/attachments ./backup/war-room
```

Then update:

```bash
git pull
docker compose up -d --build
```

Then put back anything that is missing:

```bash
docker compose cp ./backup/uploads/. app:/var/www/html/uploads
docker compose cp ./backup/recordings/. app:/var/www/html/recordings
docker compose exec app chown -R www-data:www-data /var/www/html/uploads /var/www/html/recordings
```

Copying back is safe to do even if nothing turns out to be missing &mdash; the filenames
are the same on both sides, so you are overwriting each file with itself.

### If you have already updated and lost files

There is one place they may still be. If you updated with `docker compose up --build` and
have **not** since run `docker compose down`, `docker container prune` or
`docker system prune`, the old container may still exist on disk, stopped.

```bash
docker ps -a
```

If you can see an older `freeitsm-app` container in that list, its filesystem is still
there and the files can be pulled straight out of it:

```bash
docker cp <old-container-id>:/var/www/html/uploads ./recovered-uploads
```

Do this **before** any further tidying up. Once that container is pruned the files are
gone for good.

---

## 2. Manual installs

A manual install keeps its files in the application folder itself, and all of those
folders are in `.gitignore`, so `git pull` will not touch them:

```bash
cd /path/to/freeitsm
git pull
```

**The one way to lose files on a manual install** is deploying by *replacing* the folder
&mdash; deleting the old one and unpacking a new one, or an FTP sync set to delete
anything not in the source. Those remove the same nine directories listed above. Copy
them aside first, or deploy with `git pull`, which does not.

Your `config.php` and `db_config.php` are likewise untracked, and are left alone.

---

## 3. After every update: verify the database

New versions frequently add tables and columns. FreeITSM does not migrate the schema on
start-up; it gives you a screen that shows you what it wants to change first.

**System &rarr; Database Verification**

- **Preview** lists what is missing without altering anything
- **Run** creates the missing tables, columns and indexes

Do this after every update. Skipping it is the usual cause of a screen that worked before
the update and errors afterwards &mdash; the code is expecting a column that is not there
yet.

It only ever adds. It does not drop or rename anything, and it will not touch your data.

---

## 4. If a screen looks unchanged

FreeITSM puts a version number on its scripts and stylesheets, so browsers normally pick
up changes on their own. If a screen still looks or behaves like the old version after an
update, a hard refresh (**Ctrl+F5**, or **Cmd+Shift+R** on a Mac) rules that out in a
couple of seconds.

---

## 5. Before you update, in general

- **Back up your database.** `mysqldump` on a manual install; on Docker,
  `docker compose exec db mysqldump -ufreeitsm -pfreeitsm freeitsm > backup.sql`.
- **Read the [release history](https://freeitsm.co.uk/updates.php)** for the versions you
  are skipping over.
- **Delete `/setup`** if it is still present on a production install &mdash; it is a
  first-run tool and should not be reachable once you are live.

---

## Related pages

- [Installation](Installation)
- [Database Verification &mdash; Developer Guide](Database-Verification-Developer-Guide)
- [Attachments were lost on a Docker update (issue #109)](Issue-109-Attachments-Lost-On-Docker-Update)
- [Bugs resolved](Bugs-Resolved)
