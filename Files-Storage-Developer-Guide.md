# Files storage: server folder or S3 — Developer Guide

**5.2.0 · [#283](https://github.com/edmozley/freeitsm/issues/283) · PR [#318](https://github.com/edmozley/freeitsm/pull/318) by [cloudcogsio](https://github.com/cloudcogsio) · User guide: [Files § Storage](Files#storage) · Review: [Files S3 Storage - PR review](Files-S3-Storage-PR-Review) · Module guide: [Files - Developer Guide](Files-Developer-Guide)**

## 🔑 The one-line version

Files never touches the disk or the network itself. It asks a **`StorageDriver`** for a key: `LocalDriver` (a folder) or `S3Driver` (any S3-compatible bucket, plain curl and a SigV4 signer, no SDK). When the location changes, a background job **copies every file, checks it, and only then reads it from the new place**. The old copies are deleted only when someone asks, and only after it has been proved, file by file, that the new copy is there.

## 📁 Files

| File | What |
|---|---|
| `includes/storage/driver.php` | The `StorageDriver` interface; `StorageNotFound` (answers 410) and `StorageUnavailable` (answers 503); `storageDriver($cfg, $store)`; **`storageLocationRelation()`** (same / different / unknown); **`storageAddressRefusal()`** and **`storageCheckedAddress()`** (the address guard); **`storageEndpointInsecure()`** (plain http:// to the internet - a warning, PR #528) |
| `includes/storage/notify.php` | **`storageNotifyAdmins()`** - a bell and an email to every other active administrator (PR #528); `StorageNotify::$mailer` so a test never emails anyone |
| `includes/storage/local_driver.php` | `LocalDriver` - `<root>/<key>`, refuses `..`, a leading `/`, `\` and NUL |
| `includes/storage/s3_driver.php` | `S3Driver` over curl: range reads, multipart above 64 MiB, a 5 s connect timeout and a 15 s first-byte timeout, every request checked and pinned (below) |
| `includes/storage/s3_sign.php` | `s3SignRequest()` (SigV4, checked against the AWS test-suite vector), `s3ObjectUrl()` (path style forced for a dotted bucket over https), `s3NormaliseEndpoint()`, `s3NormalisePrefix()` |
| `includes/files/storage.php` | `filesActiveStore()` for writes; `filesStoreFor($key)` for reads, which uses the **old** store until that key is verified; `filesServeBytes()`, which sends headers only once the store has answered, and answers 410 when a stored file is not its recorded size (PR #528); `filesStorageKeyIsValid()` |
| `includes/services/files_storage.php` | `FilesStorageService` - the only writer of the storage settings: `describe()`, `test()`, **`testAudited()`** (the Storage tab's Test, PR #528), `save()`, `queueIfMoved()`, `migrationAction()`, `migrationSummary()` |
| `includes/files/storage_migration.php` | `storageMigrateBatch()` - the copy and the cleanup; **`storageMigrateEnd()`** - the only way a move ends, audited as whoever ended it and told to the administrators (PR #528) |
| `cron/storage_migrate.php` | The job `storage_migrate` (CLI only, every minute while needed, under a lock) |
| `api/files/settings.php` | `?tab=storage`, `storage_test`, `storage_migration` - all `requireCapabilityJson(Cap::FILES_STORAGE)` |
| `api/files/upload.php`, `download.php`, `view.php` | Go through the driver; the folder permission checks are unchanged |
| `assets/js/files-settings.js` (v=18), `files/settings/index.php` | The Storage tab: the `s3Insecure` warning under the endpoint, the `stoMoveMsg` message line beside the move buttons |
| `includes/services/notifications.php`, `includes/entity_links.php` | The `storage.changed` notification type (administrators only) and its link, `files_storage` -> `files/settings/?tab=storage` |

## 🗄️ Data

```sql
CREATE TABLE storage_migration_items (        -- one row per stored file while a move runs
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    store VARCHAR(20) NOT NULL,                -- 'files' (#284 adds the other stores)
    object_key VARCHAR(255) NOT NULL,          -- files_versions.storage_path
    size_bytes BIGINT NOT NULL, sha256 CHAR(64) NULL,
    state VARCHAR(10) NOT NULL DEFAULT 'pending',   -- pending | verified | failed | removed | skipped
    attempts INT NOT NULL DEFAULT 0, last_error VARCHAR(500) NULL, updated_datetime DATETIME NULL,
    UNIQUE KEY uq_storage_migration_key (store, object_key),
    KEY ix_storage_migration_state (store, state)
);
```

Settings (`system_settings`): `files_storage_driver` local | s3, `files_storage_root`, `files_s3_endpoint`, `files_s3_region`, `files_s3_bucket`, `files_s3_access_key_id`, **`files_s3_secret`** (encrypted, in `MASKED_SETTING_KEYS`, never sent to the browser - only `secret_set`), `files_s3_prefix`, `files_s3_path_style`, **`files_storage_previous`** (the old location as encrypted JSON - its presence *is* "a move is running"), `files_storage_cleanup` ('1' = remove old copies).

A stored path keeps its format (`2026/11/08/<32 hex>.bin`). In S3 it becomes `<prefix>files/<key>`, so no row is ever rewritten.

## 🔁 A move, start to finish

```text
save()            new location tested; storageLocationRelation(new, old) !== 'same'
                  -> every distinct files_versions.storage_path queued 'pending',
                     files_storage_previous = old config (encrypted)
reads             filesStoreFor($key): verified -> new store, anything else -> old store
storageMigrateBatch  pending: read old -> size + SHA-256 checked -> put new -> size checked
                  there -> 'verified'   (an outage stops the batch, charging no attempt;
                  5 real failures -> 'failed')
uploads meanwhile go to the new store; one that chose its store just before the save
                  is queued by queueIfMoved() as 'pending'
Remove / Finish   remove_old sets files_storage_cleanup = 1; finish_keep calls storageMigrateEnd()
cleanup           (pending rows first) -> prove different -> per key: new copy there at
                  size_bytes? delete old : back to 'pending' -> storageMigrateEnd()
```

## 🛑 The cleanup - where files could be lost

```php
// storageMigrateBatch(), while removing old copies
$deleting = $cleanup && $pendingLeft === 0;          // a file queued meanwhile is COPIED first
if ($deleting) {
    $rel = storageLocationRelation($active, $prev);
    if ($rel === 'same')      { /* end the move, delete nothing */ }
    if ($rel !== 'different') { $r['unavailable'] = true; return $r; }   // unknown: try again later
}
// ... per row:
$there = $active->size($key);
if ($there !== (int)$row['size_bytes']) { /* back to 'pending', keep the old copy */ continue; }
$prev->delete($key);
```

🔑 **`storageLocationRelation()` only ever *proves* "different".** It writes a marker through `$a`, checks `$a` can see it and `$b` cannot, then does the same the other way round. Anything else - an error, a timeout, a side that cannot see its own marker - is **`unknown`**, and unknown deletes nothing. Two settings that look different can be one place: a folder spelt two ways, a symlink, one bucket behind two endpoint spellings. A "move" between them verifies every file against itself, and removing the "old" copies would then delete the only ones.

🔑 **`storageMigrateEnd()` clears only finished rows** (`verified`, `removed`, `skipped`). A `pending` or `failed` row keeps `files_storage_previous`, so the move goes on and its file is read from where it really is. The keys set aside as missing are written into the audit entry.

## 🌐 The address guard

The server sends requests to whatever an administrator types. A link-local address is the cloud metadata service, which hands out the server's own credentials.

```php
// S3Driver::once(), before every request
$port = (int)($p['port'] ?? (($p['scheme'] ?? 'https') === 'http' ? 80 : 443));
$ip   = storageCheckedAddress((string)$p['host']);   // A + AAAA, every address checked
$opts[CURLOPT_RESOLVE]   = [$host . ':' . $port . ':' . $ip];   // pinned: no second lookup
$opts[CURLOPT_PROTOCOLS] = CURLPROTO_HTTP | CURLPROTO_HTTPS;
// CURLOPT_FOLLOWLOCATION stays false
```

- The host checked is the one the request **really** goes to. With virtual-hosted addressing that is `<bucket>.<endpoint host>`, which a check of the endpoint alone never sees.
- **Refused:** 169.254.0.0/16, 0.0.0.0/8, fe80::/10, `fd00:ec2::254`, `::`, and IPv4 written as `::ffff:`.
- **Allowed on purpose:** private and loopback addresses, because a MinIO on the LAN, or beside FreeITSM in Docker, is a normal set-up.
- `FilesStorageService::endpointRefusal()` uses the same check, to give the person typing a quick answer.

## 📥 Reading

`filesServeBytes()` asks the store for the range and calls `$begin()` (the headers) only when the first chunk arrives. So a store that cannot be reached still gets a clean **503** with "storage can't be reached", not a half-sent download. A missing object is **410**, and so is one that is not the size recorded (R1, below). Range requests work against S3 too, so a video can be scrubbed.

## 🧩 The storage series follow-ups (PR #528)

PR [#528](https://github.com/edmozley/freeitsm/pull/528) by [cloudcogsio](https://github.com/cloudcogsio) built the items on [Storage series - follow-ups and gaps](Storage-Series-Follow-Ups) that apply to Files' own storage: **S1, S4, N1, R1, R2, R3**. Each one is written so System → Storage (#284) can call the same function for its own stores.

### S1 - plain http:// to the internet is warned about, never refused

`includes/storage/driver.php`. Only a **public address, proved**, is warned about: a name without a dot (a Docker service), a `.local` name, a private, loopback or reserved address, the shared space 100.64.0.0/10, and a name that does not resolve all answer `false`.

```php
function storageEndpointInsecure(string $endpoint): bool
{
    $p = parse_url(trim($endpoint));
    if (!$p || strtolower((string)($p['scheme'] ?? '')) !== 'http' || empty($p['host'])) return false;
    $host = trim(strtolower((string)$p['host']), '[]');
    if ($host === 'localhost' || str_ends_with($host, '.localhost') || str_ends_with($host, '.local')) return false;
    if (filter_var($host, FILTER_VALIDATE_IP)) {
        $ips = [$host];
    } else {
        if (!str_contains($host, '.')) return false;
        $ips = @gethostbynamel($host) ?: [];
        if (function_exists('dns_get_record')) {
            foreach (@dns_get_record($host, DNS_AAAA) ?: [] as $r) if (!empty($r['ipv6'])) $ips[] = $r['ipv6'];
        }
    }
    foreach ($ips as $ip) {
        if (filter_var($ip, FILTER_VALIDATE_IP, FILTER_FLAG_NO_PRIV_RANGE | FILTER_FLAG_NO_RES_RANGE) === false) continue;
        // Shared address space (100.64.0.0/10: carrier-grade NAT, Tailscale) is not the internet
        // either, but PHP's private and reserved ranges do not include it.
        if (filter_var($ip, FILTER_VALIDATE_IP, FILTER_FLAG_IPV4) && (ip2long($ip) & 0xFFC00000) === (ip2long('100.64.0.0') & 0xFFC00000)) continue;
        return true;
    }
    return false;
}
```

Two callers: `FilesStorageService::describe()` puts it in the tab's data for the **saved** endpoint, and `testAudited()` for the endpoint **just tested**:

```php
// describe(), in the 's3' block
'insecure'      => $driver === 's3' && storageEndpointInsecure(filesSetting($conn, 'files_s3_endpoint')),
```

```js
// assets/js/files-settings.js - after a Test
$('s3Insecure').hidden = !r.insecure;   // storage series S1: a warning, never a block
```

Nothing in `save()` or `test()` looks at it, so it can never block a save (the test asserts that too).

### S4 - a failed Test is audited, never with the secret

`api/files/settings.php` used to restore the masked secret and call `test()` itself; it now hands the whole thing to the service:

```php
if ($tab === 'storage_test') {
    filesApiOk(FilesStorageService::testAudited($conn, $analystId, (array)($in['s3'] ?? [])));
}
```

```php
public static function testAudited(PDO $conn, int $analystId, array $s): array
{
    $stored = settingGetDecrypted($conn, 'files_s3_secret');
    if (self::secretUnchanged((string)($s['secret'] ?? ''), $stored)) $s['secret'] = $stored;
    $t = self::test($s);
    if (!$t['ok']) {
        $secret = (string)($s['secret'] ?? '');
        $error  = (string)$t['error'];
        if ($secret !== '') $error = str_replace($secret, '***', $error);
        // An address pasted with a user name and password in it (http://user:pass@host) keeps
        // only the address.
        $endpoint = preg_replace('#^([a-z][a-z0-9+.-]*://)[^/@]*@#i', '$1', trim((string)($s['endpoint'] ?? '')));
        filesAudit($conn, $analystId, 'settings', ['path' => '(Settings: storage)'], ['test_failed' => true,
            'endpoint' => mb_substr((string)$endpoint, 0, 200), 'bucket' => mb_substr((string)($s['bucket'] ?? ''), 0, 100),
            'step' => (string)$t['step'], 'error' => mb_substr($error, 0, 300)]);
    }
    // Storage series S1: the endpoint just tested, warned about when it is plain http:// to the internet.
    $t['insecure'] = storageEndpointInsecure((string)($s['endpoint'] ?? ''));
    return $t;
}
```

A successful Test is not audited - the save that follows it is.

### N1 - administrators are told

`includes/storage/notify.php`, the same shape as `apiSecurityNotifyAdmins()` in `includes/api_security.php`: one bell per active administrator except the one who did it, then one email each from the first active mailbox that can send. It never throws - each half is in its own `try`, and a failure goes to the error log.

```php
function storageNotifyAdmins(PDO $conn, string $title, string $message, string $entity = 'files_storage', ?int $actorId = null): void
{
    try {
        $admins = $conn->query("SELECT id, email FROM analysts WHERE is_admin = 1 AND is_active = 1")->fetchAll(PDO::FETCH_ASSOC);
    } catch (Throwable $e) {
        error_log('[storage] could not list administrators to tell: ' . $e->getMessage());
        return;
    }
    $admins = array_values(array_filter($admins, fn($a) => (int)$a['id'] !== $actorId));
    if (!$admins) return;
    try {
        require_once __DIR__ . '/../services/notifications.php';
        foreach ($admins as $a) {
            NotificationsService::notify($conn, [
                'analyst_id' => (int)$a['id'], 'event_type' => 'storage.changed', 'entity_type' => $entity, 'entity_id' => 1,
                'title' => mb_substr($title, 0, 255), 'body' => mb_substr($message, 0, 500),
                'actor_id' => $actorId, 'actor_name' => null,
            ]);
        }
    } catch (Throwable $e) {
        error_log('[storage] bell: ' . $e->getMessage());
    }
    // ... then mailboxSendSimple() to each valid address, or StorageNotify::$mailer in a test
}
```

The notification type, in `NotificationsService` - on by default, and `admin_only` so Preferences does not offer it to anyone who could never get it:

```php
'storage.changed'         => ['default' => true,  'entity' => 'files_storage', 'admin_only' => true],
```

`entityLink('files_storage', $id)` answers `files/settings/?tab=storage` whatever the id (the bell sends `entity_id` 1).

**Two callers.** `save()` tells them **last** - after the commit, the reset and the audit entry - and only when `$moving` (the new location is really somewhere else, so changing only the largest upload, or the same bucket spelt another way, tells nobody):

```php
if ($moving) {
    require_once __DIR__ . '/../storage/notify.php';
    storageNotifyAdmins($conn, 'Files storage location changed',
        'Files are now stored in ' . self::label($next) . ' (were in ' . self::label($current) . ').'
        . ($queued > 0 ? " Stored files being copied there in the background: $queued. Until each is, it is read from the old place." : ''),
        'files_storage', $analystId > 0 ? $analystId : null);
}
```

And `storageMigrateEnd()`, which every end of a move already goes through, now takes **who ended it** - audited as them, and not told about their own action:

```php
function storageMigrateEnd(PDO $conn, string $what, string $from, ?int $actorId = null): void
{
    // ... the skipped and unfinished keys, as before ...
    filesAudit($conn, $actorId ?? 0, 'settings', ['path' => '(Settings: storage)'], $audit);
    // Storage series N1: administrators are told a move ended (and whether old copies went).
    require_once __DIR__ . '/../storage/notify.php';
    $how = ['old_copies_removed' => 'the old copies were removed', 'finished_kept_old_copies' => 'the old copies were kept',
            'ended_same_location_nothing_deleted' => 'the old and new places turned out to be one, so nothing was deleted'][$what] ?? $what;
    storageNotifyAdmins($conn, $unfinished ? 'Files storage move: finished files cleared' : 'Files storage move finished',
        "Moving Files from $from: $how." . ($unfinished ? " Files still to copy: $unfinished." : ''), 'files_storage', $actorId);
}
```

Only **Finish** (`migrationAction('finish_keep')`) passes an actor. The other two ends (`old_copies_removed`, `ended_same_location_nothing_deleted`) happen inside `storageMigrateBatch()`, run by the `storage_migrate` job, so the actor is `null`: every administrator is told, including whoever pressed **Remove**.

### R1 - a stored file that is not its recorded size answers 410

`filesServeBytes()` in `includes/files/storage.php`. The download's headers promise `size_bytes`; a read **from the start** asks the store first. A range further in is not asked again, so a viewer's many range requests cost nothing extra. An offline copy is only used when its size already matches, so the check sits on the store read:

```php
if (!$served) {
    if ($start === 0 && isset($version['size_bytes'])) {
        $real = $store->size($key);
        if ($real === null) throw new StorageNotFound('Stored file not found.');
        if ($real !== (int)$version['size_bytes']) {
            error_log("files: stored bytes {$key} are {$real} bytes, recorded {$version['size_bytes']} - not sent");
            return 410;
        }
    }
    $store->readRange($key, $start, $end, $sink);
}
```

On S3 that is one extra `HEAD` per download from the start.

### R2 - ListBucket, in the help

Help only: `files.help.settings.p6` in `lang/en/files.php`, and `files/help.php` now shows six settings paragraphs (`'settings' => 6`). The driver is unchanged - a 403 on a missing key is still a `StorageRefused`, never "not found", so without `s3:ListBucket` **Skip** still cannot tell that a file is missing.

### R3 - no alert() on the Storage tab

```js
/** A move button's result, in the tab's own message line (storage series R3: no alert()). */
var moveAction = function (action) {
    var m = $('stoMoveMsg');
    m.textContent = '';
    return api('settings.php', { tab: 'storage_migration', action: action }).then(function () { return load(false); })
        .catch(function (e) { m.style.color = 'var(--danger-text)'; m.textContent = e.message; });
};
$('stoRetry').addEventListener('click', function () { moveAction('retry_failed'); });
$('stoSkip').addEventListener('click', function () { moveAction('skip_missing'); });
$('stoFinishKeep').addEventListener('click', function () { moveAction('finish_keep'); });
```

**Remove** goes through the same `moveAction('remove_old')` after its red confirm. `stoMoveMsg` is a `<span>` beside the buttons in `files/settings/index.php`.

## ⚠️ Traps

- TRAP: **never treat "could not check" as "different places"** before deleting. Use `storageLocationRelation()` and delete only on `'different'` (PR #318 review).
- TRAP: **never delete an old copy on the strength of a row alone.** Check the new copy is there, at `size_bytes`, at that moment.
- TRAP: **never end a move with `DELETE FROM storage_migration_items`.** Go through `storageMigrateEnd()`, or an upload queued a moment earlier is dropped and its file answers 410.
- TRAP: **check the address the request actually connects to, and pin it.** Checking the endpoint's name and then letting curl resolve again (or prepend the bucket) is no check.
- TRAP: **tell administrators after the commit, not inside the transaction.** `storageNotifyAdmins()` writes bells as rows and sends emails at once; a caller that holds its own transaction must commit first, or a rolled-back change has already been emailed about (PR #528).
- TRAP: **an audit entry for a failed Test must never hold the secret.** Go through `testAudited()`, which masks the secret in the error and strips `user:pass@` from the endpoint.
- TRAP: **`files_s3_secret` is never sent to the browser.** Only `secret_set` is. The save keeps the stored secret when the field comes back as it was sent (`secretUnchanged()`).

## 🧪 Tests

| Test | Needs | Checks |
|---|---|---|
| `tests/storage-local-driver.php` | nothing | 12 - keys, traversal, ranges |
| `tests/storage-s3-signing.php` | nothing | 34 - SigV4 against the AWS vector, addressing, **the address guard** (refused / allowed addresses, a metadata endpoint refused by the driver, the bucket's own host checked) |
| `tests/storage-s3-live.php` | a real bucket (optional) | 6 without one |
| `tests/files-storage-backend.php` | test DB | 11 - which store a key is read from |
| `tests/files-storage-settings.php` | test DB | 16 - save, the S3 secret, a move queued, a second change refused, the upload race |
| `tests/files-s3-followups.php` | test DB (rolled back); no S3 server | 39 - S1 addresses warned about or not (public, LAN, loopback, Docker name, `.local`, 100.64.0.0/10 and either side of it, https), S4 a failed Test audited as the person, never the secret or `user:pass@`, N1 bells and emails to the other administrators only, nobody told for a largest-upload change, Finish audited as its presser, R1 410 for a file bigger or smaller than recorded (a range further in still sent), R2 the help shows `s3:ListBucket`, R3 no `alert()`. See [Developer Tests - System](Developer-Tests-System#testsfiles-s3-followupsphp) |
| `tests/files-storage-migration.php` | test DB | 27 - copy, checksum, outage, five failures, cleanup, **probe same / different / unknown, cleanup refusing on unknown, a missing new copy re-copied before its old copy goes, a file queued during cleanup copied first, ending a move keeping an unfinished row** |

Database tests run with `FREEITSM_TEST_DATABASE=<the throwaway db>`, in one transaction that is rolled back. The four that use temporary folders normalise them to forward slashes, so they pass on Windows as well as Linux.

---

**See also:** [Files - Developer Guide](Files-Developer-Guide) · [Scheduled tasks](Scheduled-Tasks) · [Files S3 Storage - PR review](Files-S3-Storage-PR-Review)
