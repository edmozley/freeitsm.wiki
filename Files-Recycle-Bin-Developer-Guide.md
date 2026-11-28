# 🗑️ Files recycle bin - Developer Guide

**5.4.0 · Issue [#293](https://github.com/edmozley/freeitsm/issues/293) · PR [#353](https://github.com/edmozley/freeitsm/pull/353) by @cloudcogsio** · User page: [Files § Deleting and the recycle bin](Files#deleting-and-the-recycle-bin) · Decisions: [Recycle bin - design](Files-Recycle-Bin-Design) · The delete/move rule: [Folder control - Developer Guide](Files-Folder-Control-Developer-Guide)

How a deleted file or folder waits in the bin, comes back, or goes for good - rows, shortcuts and the stored bytes - and the four rules that keep it from destroying something it should not.

---

## 1. 📁 The files

🗄️ schema · 🧠 service · 🔌 endpoint · ⏰ job · 🖥️ UI · 🛠️ admin tool · 🧪 test

| 🎨 | File | What it does |
|---|---|---|
| 🧠 | `includes/services/files_recycle.php` | **Every rule, once.** `FilesRecycleService`: `entries()`, `contents()`, `restore()`, `purge()`, `emptyBin()`, `purgeExpired()`, `retryPendingBytes()`, `heldEntries()`, `describe()`, `saveRetention()` |
| 🧠 | `includes/files/acl.php` | `FilesAcl::allFolders()`, `levelsIncludingDeleted()`, `pathIncludingDeleted()` - permissions **as they were before the delete**. Only the bin may use them |
| 🧠 | `includes/services/files_versions.php` | `filesPurgeBytesIfUnused()` - deletes a stored object only when no `files_versions` row names it; returns `in_use` / `deleted` / `unavailable` / `failed` |
| 🧠 | `includes/files/names.php` | `filesFreeName()` - "Name (2)" on restore. Moved unchanged out of `includes/files/api_bootstrap.php` so the service can use it |
| 🔌 | `api/files/recycle.php` | GET the bin / a deleted folder's files; POST restore, purge, empty. Passes input in and out, nothing else |
| 🔌 | `api/files/settings.php` | `?tab=recycle` - the retention period, behind `Cap::FILES_RECYCLE` |
| ⏰ | `cron/files_recycle_purge.php` | The `files_recycle_purge` job: `purgeExpired()` then `retryPendingBytes()` |
| 🗄️ | `files_purge_pending` | Stored keys whose bytes are still to be deleted. `ix_files_folders_deleted`, `ix_files_items_deleted` |
| 🗄️ | `system_settings` | `files_recycle_bin_days` (absent = never purge, 0 = keep for ever) and `files_recycle_bin_since` (when purging was switched on) |
| 🖥️ | `assets/js/files-desktop.js` | `openRecycle()` - the Recycle bin window; a `rescue` row's location column |
| 🖥️ | `assets/js/files-settings.js` | The Recycle bin settings tab, the "would delete N" confirm, the held count |
| 🛠️ | `system/files-held/index.php` | System → Maintenance → **Deleted folders kept** (`heldEntries()`); card in `system/maintenance/includes/tools.php` |
| 🧪 | `tests/files-recycle-bin.php` | The PR's suite: visibility, restore, purge, bytes, links, retention, Empty, S3 (67 checks, more with live S3) |
| 🧪 | `tests/files-recycle-held.php` | The clock, held folders, rescue, the race, who acts (34 checks, each with a control) |

---

## 2. What an entry is

A folder or file **whose own row is deleted while everything above it is live**. Things inside a deleted folder are not entries - they go and come back with it, as in Windows. `allEntries()` builds the list from `FilesAcl::allFolders()`:

```php
foreach ($all as $f) {
    if (!$f['deleted']) continue;
    if ($f['parent_id'] !== null && empty($all[$f['parent_id']]['live'])) continue;   // inside another entry
    $out[] = ['type' => 'folder', 'id' => $f['id'], ...];
}
```

Deleting stays a soft delete (`deleted_by`, `deleted_datetime`), exactly as before the bin existed. Seeing an entry needs **View**; restoring or purging needs **Modify** - the level that deleted it. Hidden still means *not found*.

---

## 3. Purge: rows first, bytes after, nothing forgotten

`purge()` is one transaction for the rows and a loop for the bytes:

1. **Lock the entry row** - `SELECT deleted_datetime ... FOR UPDATE`. A restore or a rescue (§6) of the same folder waits.
2. **Then read what goes** - the subtree, its files, their stored keys. ⚠️ Read *after* the lock, never before: a list read earlier could include a folder brought out of it a moment ago.
3. **Record every key** in `files_purge_pending`, in the same transaction as the rows.
4. Delete documents' links (`files_item_id = NULL`, the row stays), shortcuts, uploads, versions, items, permissions, folders (deepest first).
5. Commit. Then delete each key's bytes through `filesPurgeBytesIfUnused()`; a key a copy still uses is only forgotten. Storage down, or out of time (`PURGE_BYTES_SECONDS`, 20) - the rest stays recorded for the job.

### Refused, or just unreachable *(5.12.0, [PR #431](Files-Recycle-Bin-Follow-Ups-PR-Review))*

`retryPendingBytes()` (the hourly `files_recycle_purge` job) treats the two differently, because they mean different things:

| What storage did | `filesPurgeBytesIfUnused()` says | `files_purge_pending.attempts` | Tried again |
|---|---|---|---|
| Could not be reached, timed out, 5xx, 429, bad credentials | `unavailable` | unchanged | every run, for as long as it takes |
| Answered and said no (a bucket policy, a read-only folder) | `failed` | +1 | every run for `PURGE_MAX_REFUSALS` (24) refusals, then once a day, logged once; never dropped |

The difference comes from the driver: S3 throws **`StorageRefused`** for a 4xx other than 404, 408 and 429 that is not a credentials error (`InvalidAccessKeyId`, `SignatureDoesNotMatch`, `ExpiredToken`, `InvalidToken`, `RequestTimeTooSkewed`, `AuthorizationHeaderMalformed`); the local driver's failed `unlink()` is a plain exception. `StorageRefused` *extends* `StorageUnavailable`, so everything else still answers 503. While any key waits as refused, the job ends its run as partial and the Recycle bin settings tab shows the count (`describe()['refused_bytes']`).

"Once a day" is `updated_datetime < UTC_TIMESTAMP() - INTERVAL (24 * 60 - 10) MINUTE` - ten minutes short, so an hourly job that starts a few seconds early still catches it every 24 hours, not 25.

**The bin's size** on the settings tab (`binUsage()`) is one SQL query since 5.12.0: a recursive CTE over the live folders (the same rule as `FilesAcl::tree()`: a folder is live only through a live parent), grouped by stored key so bytes a live file shares are not counted, instead of loading every `files_versions` row into PHP.

```php
$st = $conn->prepare("SELECT deleted_datetime FROM files_folders WHERE id = ? FOR UPDATE");
$st->execute([$id]);
$still = $st->fetchColumn();
if ($expectDeletedAt !== null && $still !== $expectDeletedAt) throw new InvalidArgumentException('Folder not found.');
FilesAcl::reset();                         // the lists are read NOW, under the lock
$folders = self::subtree($conn, $id);
```

---

## 4. Who acts: a person, or the job - never "0"

`purge()` and `restore()` are for a person and refuse an id below 1 (`'Not signed in.'`). The job goes through the private `purgeAs($conn, null, ...)`: **`null` is the system**, which needs no permission. Every helper that used to treat `0` as "the system" (`canPurge`, `entryFor`, `subtreeAtLeast`, `blocked`) now takes `?int` and checks `=== null`.

🔑 Why: `$analystId = (int)$_SESSION['analyst_id']` is `0` for a missing id. With `0` meaning "the system", one missing session value would have meant *no permission checks at all*. Now it means *refused*.

---

## 5. Retention: the clock and the held folders

### The clock - `files_recycle_bin_since`

`saveRetention()` writes the switch-on time when purging goes **on** - the first save, or from 0 (keep for ever) to a number - and clears it at 0. Changing 30 to 60 keeps it.

```php
private static function clockStart(array $e, ?string $since): string
{
    return ($since !== null && $since > $e['deleted_at']) ? $since : $e['deleted_at'];
}
```

`purgeExpired()`, `describe()` (the "would delete N" count) and `entries()` (`purge_at`) all count from `clockStart()`. So a folder binned 100 days before anyone chose 30 days gets **30 days from the switch-on**, never "deleted within the hour". `describe($askDays)` while purging is off counts from *now*: saving it would start the clock now, so nothing is due.

When a folder is restored, things deleted on their own inside it get `deleted_datetime = now` - their time starts again, or their old dates would get them purged at once.

### Held - `heldBack()`

The job never purges a folder holding anything **its deleter** could not have purged by hand:

```php
private static function heldBack(PDO $conn, array $e): bool
{
    if ($e['type'] !== 'folder') return false;              // a file: deleting it needed Modify on its folder
    if ($e['deleted_by'] === null) {                         // older rows: anything that stops inheriting
        foreach (self::subtree($conn, $e['id']) as $fid) if (... !inherit) return true;
        return false;
    }
    return !self::canPurge($conn, $e['deleted_by'], $e);    // canPurge AS THE DELETER
}
```

A held folder is skipped and counted (`purgeExpired()['held']`); the job's run summary says how many and where to look. `heldEntries()` lists them for **System → Maintenance → Deleted folders kept** (administrators: blocking folders are named in full). The Maintenance card counts those past their date; the settings tab shows the same count without names. `entries()` gives a held folder no `purge_at`.

A folder cannot be deleted while it holds anything its deleter cannot change ([Folder control](Files-Folder-Control-Developer-Guide)), so held folders are rare: mostly permissions changed after a delete, and rows whose deleter was not recorded.

---

## 6. Rescue: deleted along with a folder above it

Somebody who can see a subfolder `S` of a deleted folder `A`, but not `A`, would find `S` simply gone - it is inside an entry they cannot see. `entries()` adds a row for the **highest folders inside `A` they can see** (`visibleTopsInside()`), with `rescue => true`, `location => ''` and `can_purge => false`. `A`'s name is never in it.

Restore on such a row goes to `rescue()` instead of the normal path:

1. Needs Modify on `S`.
2. Lock `A`'s row `FOR UPDATE`, re-check `S` is still under it.
3. **`freezePermissions()`** - if `S` inherits, copy its effective entries (walking `allFolders()`, deleted folders included) in as its own and stop it inheriting. Moving it then **changes nobody's access**: nobody gains, nobody loses.
4. Move `S` to `A`'s parent (live, or the top level), with a free name; clear its own deleted fields; restart the time of things deleted inside it.
5. Audit `restore` with `out_of_deleted_folder`.

Whatever `S` holds goes with it, hidden subfolders included - their access is unchanged, so that is not "carrying off" anything.

---

## 7. Traps

| Trap | Why |
|---|---|
| Read the purge lists **after** `FOR UPDATE` | §3 - a rescue could move a folder out between the read and the delete |
| `FilesAcl::allFolders()` is cached per request | Call `FilesAcl::reset()` after any change and before re-reading under a lock |
| Never pass `0` for "the system" | §4 - use `purgeAs(null, ...)` |
| A rescue row's `parent_id` is `null` and its `location` is `''` | The UI shows *Deleted along with a folder above it*. Never fill in the real parent - it is hidden from them |
| Copies share stored bytes | Always delete through `filesPurgeBytesIfUnused()` |
| Catch `StorageRefused` **before** `StorageUnavailable` | It is one; caught second, a refusal reads as an outage and is never counted (the S3 bug fixed when PR #431 was merged) |
| `attempts` before 5.12.0 counted outages too | A key that sat through a day-long outage on 5.11.0 or earlier is read as refused after the upgrade and tried daily; it clears itself the first time storage lets it go |
| Sed on these files on Windows | Turns CRLF into LF. Patch with a CRLF-aware script or the Edit tool |

---

**See also:** [Files - Developer Guide](Files-Developer-Guide) · [Files storage - Developer Guide](Files-Storage-Developer-Guide) · [Recycle bin - PR review](Files-Recycle-Bin-PR-Review) · [Code traps](Code-Traps)
