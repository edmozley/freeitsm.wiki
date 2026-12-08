# Security: the Intune syncs' log files could be read over the web

**Fixed in 6.2.0 · Found 8 December 2026 · Present in every version from 1.0.0 to 6.1.0 · Module: Assets (Intune)**

---

## Timeline

| Date | What happened |
|---|---|
| 2 May 2026 | The Intune device sync and software sync arrive (1.0.0), each writing a log file into a `logs/` folder in the install. |
| 8 December 2026 | **Found**, while looking into why an Intune software sync reported "82 failed" with no reason anywhere ([Job logs - design](Job-Logs-Design)). |
| 8 December 2026 | **Fixed and released in 6.2.0**, and this write-up published after the tag. |

Upgrading to 6.2.0 is the fix. Nothing else to do; no Database Verification.

## The short version

The Intune syncs (`includes/intune.php`) wrote what they did, line by line, to `logs/intune_sync.log` and `logs/intune_app_sync.log`. They created the folder with a bare `mkdir()`:

```php
$logFile = __DIR__ . '/../logs/intune_app_sync.log';
@mkdir(dirname($logFile), 0775, true);
```

Nothing put a `.htaccess` or `web.config` in it, and the folder was not in git (`.gitignore` excluded `logs/`), so no protection ever arrived with an upgrade either. FreeITSM is installed with the whole repository in the document root, so on **Apache** (including the Docker image, which allows `.htaccess`) and **IIS**, `https://<install>/logs/intune_app_sync.log` answered **200 to anyone, without signing in**.

**What was in them:** device names (hostnames), asset ids, Microsoft Graph's error text for each failing device, page and batch counts, and on a failed run a PHP stack trace with the server's folder paths. **No** passwords, client secrets, tokens, ticket or personal content - the syncs never logged those.

**Who was affected:** installs that had used the Intune device or software sync (the files exist only once a sync has run), on Apache or IIS. Installs on the **nginx** configuration FreeITSM ships (`deploy/nginx/freeitsm.conf`) were not: it already refused every `.log` file.

**How to tell whether anyone read them:** search the web server's access log for requests to `/logs/`.

## The fix

Three layers, each covering a case the others cannot - the same shape as the `tests/` folder's protection ([Code traps](Code-Traps)):

1. **The folder ships its own protection.** `logs/.htaccess` (`Require all denied`) and `logs/web.config` (`denyUrlSequences "."` - no `<handlers><clear/>`, which is locked on a default IIS install and would turn the folder into a 500.19) are now tracked in git; `.gitignore` keeps the log files themselves out (`logs/*`, `!logs/.htaccess`, `!logs/web.config`). An upgrade installs them.
2. **Every writer goes through `appLogPath()`** (`includes/app_logs.php`). It creates the folder if needed and writes both deny files into it if either is missing - before the first line - so a folder that does not exist yet (a new container, a deleted `logs/`) is never readable either:

```php
function appLogPath(string $file): string
{
    $dir = appLogDir();
    $file = basename($file);
    if (!is_dir($dir)) @mkdir($dir, 0775, true);
    appLogProtect($dir);
    return $dir . DIRECTORY_SEPARATOR . $file;
}
```

3. **nginx refuses `/logs/`** explicitly (`location ^~ /logs/ { return 404; }`), not only by the `.log` extension.

## How it is held

`tests/app-logs-protected.php` (runs anywhere; with `FREEITSM_TEST_URL` it also makes a real request):

- the two deny files exist, deny everything, and are the only things tracked in `logs/`;
- **no PHP file builds a path into `logs/` itself** - the check fails on the old Intune code (both lines);
- `appLogProtect()` writes both files into an empty folder and leaves existing ones alone;
- the nginx rule is there;
- over HTTP, a probe file in `logs/` is refused (403 on Apache).

A `TRAP:` comment in `includes/app_logs.php` and at both Intune writers says why, and [Code traps](Code-Traps) lists the rule.

## Related

- [Job logs - design](Job-Logs-Design) - where this was found; the log area being designed will use `appLogPath()`.
- [Bugs resolved](Bugs-Resolved) · [Background jobs - Developer Guide](Background-Jobs-Developer-Guide)
