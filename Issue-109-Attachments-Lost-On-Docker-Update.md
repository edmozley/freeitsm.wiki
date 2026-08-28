# Attachments were lost on every Docker update (issue #109)

After updating a Docker installation and rebuilding the containers, previously working
attachments could no longer be opened. The ticket still listed them; opening one gave
**"That file is recorded but missing from storage."**

Reported in [issue #109](https://github.com/edmozley/freeitsm/issues/109) by
**tjedelhauser**, who diagnosed it correctly from the symptom alone: *"a volume/mount
mismatch introduced during the update"*.

Fixed as update **#1256**.

**Nothing in the application was wrong.** This was a fault in the deployment recipe
FreeITSM ships, and it destroyed files on every update for every Docker user.

---

## 1. What you saw

Update an existing installation:

```bash
git pull
docker compose up -d --build
```

Everything still works. The tickets are all there, with their attachments listed against
them. Open one and you get:

> That file is recorded but missing from storage.

Rebuilding the search index changes nothing, because nothing is wrong with the index. The
database row is present and correct &mdash; that is why FreeITSM says the file is
*recorded*. The file itself has gone.

---

## 2. The mechanism

`docker compose up -d --build` does not modify a running container. It builds a new image
and **replaces** the container, discarding the old one and everything written inside it.
The only things that survive are **volumes**, which live outside the container and are
re-attached to the new one.

The `docker-compose.yml` that shipped declared these:

```yaml
    volumes:
      - attachments:/var/www/html/tickets/attachments
      - cm-attachments:/var/www/html/change-management/attachments
      - encryption-keys:/var/www/encryption_keys
```

Two storage directories. The application writes to **nine**.

Every one of the other seven lived inside the container, and was therefore deleted on
every single update:

| Directory | What was being lost |
|---|---|
| `uploads/documents` | Documents attached to tickets, notes, assets and articles |
| `uploads/asset-imports` | Asset import files |
| `recordings` | Screen recordings made from the self-service portal |
| `lms/content` | Uploaded course content and SCORM packages |
| `contracts/rfp-builder/uploads` | Files uploaded to an RFP |
| `system/uploads/branding` | The installation's logo |
| `war-room/attachments` | Files shared in a war room |

### Why the message is so misleading

It is misleading precisely because it is **accurate**, and it is accurate about a
half-loss.

The database is on the `db-data` volume, so it survives an update intact. The files were
not, so they did not. What is left is a complete and correct set of records pointing at
files that no longer exist &mdash; which is exactly the state the message describes, and
exactly what database corruption would look like from the outside.

Somebody hitting this reasonably concludes that FreeITSM has damaged its own data. In
fact the record was never touched and the file was thrown away by Docker, working as
designed, because nobody had told it the folder mattered.

### How it got there: the compose file and the feature were five days apart

`docker-compose.yml` was last changed on **12 August 2026**. The documents subsystem
behind `api/documents/download.php` &mdash; the one in the reported URL &mdash; landed on
**17 August 2026**, in commits `f4842d5a` and `f504b3ec`.

So the feature was built five days after the last person looked at the compose file, and
the compose file was never revisited. The same is true, further back, of recordings, LMS
content, branding and the rest: each was added by somebody working on that module, and
the deployment recipe is not part of any module.

There is nothing clever about this failure. It is the ordinary consequence of a list that
has to be updated by hand from somewhere else in the tree, with nothing to notice when it
is not.

### Why it survived so long undiagnosed

Three things kept it quiet:

**It only affects Docker.** A manual WAMP/XAMPP/LAMP install keeps these folders in the
application directory, and every one of them is in `.gitignore`, so `git pull` leaves
them alone. The maintainer develops on WAMP, so the bug was invisible from the inside.

**It looks like a code regression.** Both reporters connected it to the update they had
just applied, which is the correct instinct. But the causing change was not in the update
&mdash; it was an absence that had been there for months, and the update was merely the
event that fired it. When [#102](https://github.com/edmozley/freeitsm/issues/102) raised
the identical symptom, the commits in that release were checked, found to touch only
search parsing, and the report was answered accordingly. That answer was right about the
code and did not look at the packaging.

**The most-used folder was already covered.** `tickets/attachments` &mdash; attachments
that arrive on inbound email, and by a wide margin the commonest kind &mdash; was on a
volume from the beginning. So the feature most people would test first survived an update
perfectly, and the newer folders around it did not.

---

## 3. The fix

Every directory the application writes to is now a volume.

```yaml
    volumes:
      - attachments:/var/www/html/tickets/attachments
      - cm-attachments:/var/www/html/change-management/attachments
      - uploads:/var/www/html/uploads
      - recordings:/var/www/html/recordings
      - lms-content:/var/www/html/lms/content
      - rfp-uploads:/var/www/html/contracts/rfp-builder/uploads
      - branding:/var/www/html/system/uploads/branding
      - war-room-attachments:/var/www/html/war-room/attachments
      - encryption-keys:/var/www/encryption_keys
```

### `uploads` is mounted whole, not as its two sub-folders

`uploads/documents` and `uploads/asset-imports` are the two folders that exist under
`uploads` today. Mounting the parent covers both, and covers a third one added later
without needing another compose change.

That is deliberately the opposite of the reasoning that produced the bug. The `uploads`
directory is user data by definition &mdash; `.gitignore` ignores `uploads/*` and
re-includes only the execution guards &mdash; so there is nothing under it that a stale
volume could shadow to any ill effect.

### Adding a volume cannot break a working installation

Worth stating plainly, because "edit your compose file" is an alarming instruction to
give somebody whose data has just gone missing.

When Docker mounts a **named volume** over a directory that already has content in the
image, it **copies the image's contents into the volume** the first time that volume is
created. (This is specific to named volumes; a bind mount would hide the directory
instead.)

So the `.htaccess` and `web.config` files that stop these directories ever executing code
are carried into each new volume automatically. The security guards are in place from
first boot, and no existing file is touched.

Belt and braces: if a folder ever did come up without them, `uploadPrepareDir()` and
`uploadPrepareWebServableDir()` in `includes/uploads.php` write both guards at runtime the
first time anything is stored there. A fresh volume self-heals.

### The list is now documented where it is maintained

The compose file carries a comment naming `.gitignore` as the authoritative list of
storage directories, and saying that a directory added there must be added here in the
same commit. That does not make the coupling automatic, but it does put the instruction in
front of the person editing the file.

---

## 4. What this does not fix

**Files already lost are already lost.** Adding a volume protects future updates.

**And the update that installs the fix is itself still lossy.** Docker seeds a newly
created volume from the *image*, not from the container being replaced &mdash; so the
first `docker compose up -d --build` after pulling this change will still discard whatever
is currently in those folders. Anyone on Docker should copy them out before updating; the
commands are on the [Upgrading](Upgrading) page.

There is one recovery route. If the old container has not yet been pruned it still exists
on disk, stopped, with its filesystem intact:

```bash
docker ps -a
docker cp <old-container-id>:/var/www/html/uploads ./recovered-uploads
```

This must be done before `docker compose down`, `docker container prune` or
`docker system prune`. After any of those the files are gone permanently.

---

## 5. The files involved

| File | What changed |
|---|---|
| `docker-compose.yml` | Seven directories added as named volumes; a comment pointing at `.gitignore` as the list to keep it in step with. **The fix.** |

### Already correct

| File | |
|---|---|
| `.gitignore` | Already listed all nine storage directories, and already shipped the execution guard in each. It was the accurate list the whole time; the compose file did not consult it. |
| `includes/uploads.php` | `uploadPrepareDir()` / `uploadPrepareWebServableDir()` recreate the directory and both guards on first use, so a fresh volume is protected. |
| `Dockerfile` | Every one of these directories ships a tracked `.htaccess`, so `COPY . /var/www/html/` puts them in the image, and each new volume is seeded from there. |

---

## 6. How it was verified

`docker compose config` was used to confirm the file parses and that all ten volumes
resolve to the intended container paths.

The behavioural claim &mdash; a file written into one of these folders survives
`docker compose up -d --build`, and did not before &mdash; **has not been run against
live containers**, because Docker Desktop was not running on the development machine at
the time of the fix. The reasoning rests on documented Docker behaviour and on the
reporter's own account of the symptom, both of which are consistent, but this write-up
should not be read as claiming a differential test was performed.

---

## 7. What this means for you

If you run FreeITSM under Docker, read [Upgrading](Upgrading) before your next update.
Copy your files out of the container first, this once. From the following update onwards
they will persist on their own.

If you have already lost files, check `docker ps -a` for the old container before you
clean anything up.

If you run FreeITSM manually, this never affected you.

---

## Related pages

- [Upgrading](Upgrading)
- [Installation](Installation)
- [Attached documents](Attached-Documents)
- [Bugs resolved](Bugs-Resolved)
