# Import logs - Developer Guide

What the user sees: [Import logs](Import-Logs). This page is how it works, and how to log another import.

## Files

| File | What |
|---|---|
| `includes/import_log.php` | 🟢 `ImportLog` (the run and its lines), `importLogSettings()`, `importLogMayView()`, `importLogReady()`, `importLogDone()` |
| `api/reporting/import_logs.php` | 🟢 the switch (`view=settings`, POST `settings`), the runs (`view=list`) and one run (`view=run`) |
| `reporting/logs/imports/index.php` | 🟢 the page - the shared `reporting/logs/includes/log_page.php` with `$logView = 'imports'` |
| `reporting/logs/includes/log_page.php` | 🟡 the `imports` view: the runs table and a run's window |
| `reporting/logs/index.php` | 🟡 the Imports card (administrators), with *Logging on / off* |
| `reporting/settings/index.php` | 🟡 the Imports section: the switch and how long to keep runs |
| `api/system/cost_centres.php`, `api/system/accounts.php` | 🟡 the import actions, logged step by step |
| `system/cost-centres/index.php`, `system/accounts/index.php` | 🟡 send the file's `lastModified` with the upload |
| `database/freeitsm.sql`, `includes/db_verify_schema.php` | 🟡 `import_logs`, `import_log_lines`; indexes generated |
| `includes/db_verify_modules.php`, `includes/analyst_lifecycle.php` | 🟡 the tables belong to Reporting; `import_logs.analyst_id` is history |
| `tests/import-log.php` | 🟢 no database - in CI |

## The rules

```php
 * RULES
 * -----
 * - Off by default. When off, ImportLog::start() returns null and nothing is written.
 * - Who may read it: administrators (the imports themselves are administrators only).
 * - Kept for the number of days set beside the switch (default 30); older runs are deleted
 *   when a new one is written.
 * - Logging never breaks an import: a failure to write the log goes to the PHP error log.
 * - TRAP: the values read from a row are stored as they were read (emails included). That is
 *   the point of a verbose log, and why it is off by default and administrators only.
```

## The schema

```sql
CREATE TABLE IF NOT EXISTS `import_logs` (
    `id`                INT NOT NULL AUTO_INCREMENT,
    `kind`              VARCHAR(30) NOT NULL,                     -- cost_centres | accounts
    `mode`              VARCHAR(10) NOT NULL,                     -- preview | import
    `outcome`           VARCHAR(10) NOT NULL,                     -- ok | refused | failed
    `tenant_id`         INT NULL,
    `analyst_id`        INT NULL,
    `started_datetime`  DATETIME NOT NULL,
    `finished_datetime` DATETIME NULL,
    `duration_ms`       INT NULL,
    `file_name`         VARCHAR(255) NULL,
    `file_type`         VARCHAR(100) NULL,                        -- as the browser said
    `file_size`         BIGINT NULL,
    `file_modified`     DATETIME NULL,                            -- last saved on their computer (UTC)
    `file_sha256`       CHAR(64) NULL,
    `row_count`         INT NULL,                                 -- rows under the headings
    `counts_json`       TEXT NULL,
    `summary`           VARCHAR(500) NULL,
    PRIMARY KEY (`id`),
    KEY `idx_import_logs_started` (`started_datetime`),
    KEY `idx_import_logs_kind` (`kind`, `started_datetime`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE IF NOT EXISTS `import_log_lines` (
    `id`          INT NOT NULL AUTO_INCREMENT,
    `log_id`      INT NOT NULL,
    `seq`         INT NOT NULL,
    `step`        VARCHAR(12) NOT NULL,                           -- file | server | workbook | columns | row | end
    `outcome`     VARCHAR(12) NOT NULL,                           -- info | ok | warn | error | create | update | unchanged | deactivate | refused | skipped
    `line_no`     INT NULL,                                       -- the spreadsheet line
    `message`     VARCHAR(1000) NOT NULL,
    `detail_json` TEXT NULL,
    `at_ms`       INT NULL,                                       -- milliseconds from the start
    PRIMARY KEY (`id`),
    KEY `idx_import_log_lines_log` (`log_id`, `seq`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Settings in `system_settings`: `import_log_verbose` (`'1'` = on) and `import_log_keep_days`.

## Off means nothing at all

`ImportLog::start()` returns `null` when the switch is off or the tables aren't there yet, and the endpoints call every step as `if ($log) $log->...`:

```php
    public static function start(PDO $conn, string $kind, bool $apply, int $tenantId, int $analystId): ?ImportLog
    {
        if (!importLogReady($conn) || !importLogSettings($conn)['on']) return null;
        $log = new ImportLog();
        $log->conn = $conn;
        $log->t0 = microtime(true);
        $log->run = [
            'kind' => $kind, 'mode' => $apply ? 'import' : 'preview', 'tenant_id' => $tenantId ?: null,
            'analyst_id' => $analystId ?: null, 'started' => gmdate('Y-m-d H:i:s'),
            'file_name' => null, 'file_type' => null, 'file_size' => null, 'file_modified' => null,
            'file_sha256' => null, 'row_count' => null,
        ];
        return $log;
    }
```

## Lines are written once, at the end

A run's lines are kept in memory and written in one transaction by `finish()`, which also deletes the temporary upload and checks it's gone, then deletes runs older than the days kept. A failure to write is logged to the PHP error log - logging never breaks an import.

```php
        if ($this->tmp !== null) {
            $was = is_file($this->tmp);
            if ($was) @unlink($this->tmp);
            clearstatcache();
            $gone = !is_file($this->tmp);
            $this->line('end', $gone ? 'ok' : 'error', $gone
                ? ($was ? 'Temporary file deleted: ' . $this->tmp . ' is gone' : 'Temporary file already gone: ' . $this->tmp)
                : 'Temporary file could NOT be deleted: ' . $this->tmp, null,
                ['temporary_file' => $this->tmp, 'existed_at_end' => $was, 'gone' => $gone,
                 'kept_between_preview_and_import' => 'nothing on the server - Import sends the file again']);
        }
```

**TRAP:** with logging off, the endpoints still delete the temporary file - `importLogDone()` does it either way:

```php
function importLogDone(?ImportLog $log, ?string $tmp, string $outcome, string $summary, array $counts = []): void
{
    if ($log) { $log->finish($outcome, $summary, $counts); return; }
```

## Every row, one line

`rows()` matches the rows sent to the import against what `sync()` returned: refused rows from `errors` (by line), planned rows from `rows` (by line), empty rows skipped, and the rows made inactive (no line) at the end:

```php
    public function rows(array $rows, array $report): void
    {
        $plan = []; $refused = [];
        foreach ($report['rows'] ?? [] as $p) if ($p['line'] !== null) $plan[(int)$p['line']] = $p;
        foreach ($report['errors'] ?? [] as $e) $refused[(int)($e['line'] ?? 0)][] = $e['message'];
        $verb = !empty($report['applied']) ? ['create' => 'Created', 'update' => 'Updated'] : ['create' => 'Would create', 'update' => 'Would update'];
        foreach ($rows as $r) {
            $n = (int)$r['line'];
            $values = $r; unset($values['line']);
            if (implode('', array_map('trim', array_map('strval', $values))) === '') {
                $this->line('row', 'skipped', 'Empty row - skipped', $n);
                continue;
            }
            if (isset($refused[$n])) { $this->line('row', 'refused', implode(' ', $refused[$n]), $n, $values); continue; }
            $p = $plan[$n] ?? null;
            if (!$p) { $this->line('row', 'skipped', 'Not used by the import', $n, $values); continue; }
            $msg = match ($p['action']) {
                'create' => $verb['create'] . ' ' . $p['code'],
                'update' => $verb['update'] . ' ' . $p['code'] . ': ' . implode(', ', $p['changes']),
                default  => 'Unchanged: ' . $p['code'],
            };
            $this->line('row', $p['action'], $msg, $n, $values);
        }
        foreach ($report['rows'] ?? [] as $p) {
            if ($p['line'] === null && $p['action'] === 'deactivate') {
                $this->line('row', 'deactivate', (!empty($report['applied']) ? 'Made inactive: ' : 'Would make inactive: ') . $p['code'] . ' (not in the file)');
            }
        }
        // Errors with no line of their own (a whole-file problem)
        foreach ($refused[0] ?? [] as $m) $this->line('row', 'refused', $m);
    }
```

## Wiring an import

The Cost centres import action, as it is now - the Accounts one is the same with its own names:

```php
    if ($method === 'POST' && $action === 'import') {
        // GH #557: with verbose import logging on (Reporting -> Settings), every step is logged
        // (includes/import_log.php); off, $log is null and nothing is written. Either way the
        // temporary upload is deleted when the request is done (importLogDone).
        $apply = ($_POST['apply'] ?? '0') === '1';
        $log = ImportLog::start($conn, 'cost_centres', $apply, $companyId, (int)($_SESSION['analyst_id'] ?? 0));
        $f = $_FILES['file'] ?? null;
        $tmp = $f['tmp_name'] ?? null;
        $fail = function (string $message) use ($log, $tmp) { importLogDone($log, $tmp, 'failed', $message); costCentreJsonFail($message); };
        if ($log && $f) $log->upload($f, $_POST['file_modified'] ?? null);
```

then, after each stage, `$log->workbook(...)`, `$log->columns(...)`, `$log->rows(...)`, and `importLogDone()` on success, on every refusal (through `$fail`) and on an exception. To log another import: a new `kind` (and its `kind_*` string), the same calls, and send `file_modified` from the page.

## Who can see it

```php
function importLogMayView(PDO $conn, int $analystId): bool
{
    if ($analystId <= 0) return false;
    require_once __DIR__ . '/rbac.php';
    return analystIsAdmin($conn, $analystId);
}
```

## Tests

`tests/import-log.php` - no database: drives the steps on a bare `ImportLog` (built by reflection) and reads the lines back; checks the temporary file is deleted with logging off; and checks both endpoints are wired, with the 6.7.0 copy of an endpoint as the control. Also checked by hand on the test install through the real endpoints: a refused and a fixed Preview, a real .xlsx export, logging off (nothing written), and the Accounts import.

Related: [Import logs](Import-Logs) · [Cost centres - Developer Guide](Cost-Centres-Developer-Guide) · [Background jobs - Developer Guide](Background-Jobs-Developer-Guide)
