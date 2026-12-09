# 🛠️ Background jobs - Developer Guide

How FreeITSM records every run of every background job, and how it decides whether each job is healthy. Built for [#182](https://github.com/edmozley/freeitsm/issues/182); the user guide is [Background jobs](Background-Jobs) and the design, with the rules as agreed on the issue, is [Background job health - design](Background-Job-Health-Design).

**The one-line version:** every job takes its run lock with `JobRun::lock()` and calls `JobRun::start()` / `source()` / `finish()` from `includes/job_runs.php`; `includes/job_health.php` reads `job_runs` and `job_run_sources` on demand and applies four rules; the registry in `includes/job_registry.php` says what each job is expected to do. The built-in scheduler, `cron/run.php` ([#233](https://github.com/edmozley/freeitsm/issues/233), §5), starts the jobs that are due from one cron line.

---

## 1. The files

🗄️ schema · 📖 read · ✏️ write · 🔗 cross-module · 🔌 REST · 🖥️ UI / help · 🧪 tests

| File | 🎨 | What happens there |
|---|---|---|
| `database/freeitsm.sql`, `includes/db_verify_schema.php` | 🗄️ | `job_runs`, `job_run_sources`. Indexes are generated into `includes/db_verify_indexes.php` - run `php scripts/gen_db_verify_indexes.php`, never hand-edit |
| `api/system/db_verify.php` | 🗄️ | Seeds `job_runs_recording_since`, `job_runs_retention_months` (13) and `lms_reminder_cron_token` |
| `includes/job_registry.php` | 📖 | **The list of jobs.** Per job: command, web address or not, interval, grace, longest normal run, `needed`, `sources` and (optional) `details` callables; `jobRunDetails()` calls the last (§2a). Also `jobHealthConfig()` (the admin's changes, one JSON setting `job_health_config`) and `jobHealthRetentionMonths()` |
| `includes/job_runs.php` | ✏️ | `JobRun` - the recorder: `start`, `source`, `finish`, `fail`, `skipped`, `wrap`, `refused`, `clean`, `prune`, `current`; and the run lock: `lock`, `tryLock`, `unlock`, `lockName`. *(6.3.0)* `start` / `source` / `finish` also write the run's log (§2b) |
| `includes/job_log.php` | ✏️📖 | *(6.3.0)* `JobLog` - a log file per run: `line`, `levels`, `settings`, `dir`, `path`, `read`, `prune` (§2b) |
| `reporting/logs/view/index.php` | 🖥️ | *(6.3.0)* The log viewer - `?run=N`: search, level filter, Follow live, Download |
| `includes/job_scheduler.php`, `cron/run.php` | ✏️ | The built-in scheduler (#233): `job_schedules`, the claim, starting jobs, the heartbeat `scheduler_last_beat` - §5 |
| `includes/job_health.php` | 📖 | `jobHealthOne()` / `jobHealthAll()` / `jobHealthSummary()` - the rules; `jobHealthMayView()` / `jobHealthMayConfigure()` - the gates |
| `cron/*.php` (the directory import since [PR #240](https://github.com/edmozley/freeitsm/pull/240); `scripts/directory_sync.php` is a pointer to it), `scripts/documents_maintenance.php` | ✏️ | The 13 jobs, each recording its own runs |
| `includes/domains/scheduler.php`, `includes/lms_reminders.php`, `includes/projects/alerts.php` | ✏️ | The **page-load** runs (trigger `page`), and `domainJobFinish()` / `lmsRemindersJobFinish()` shared with the cron |
| `api/domains/settings.php`, `api/lms/reminder_settings.php`, `api/assets/proxmox_sync.php`, `api/assets/vcloud_sync.php`, `api/system/run_directory_sync.php` | ✏️ | The modules' own **Run now** / **Sync now** paths (trigger `manual`). Run now on the Background jobs tab itself is `jobRunNow()` (§5a) |
| `includes/workflow_scheduled.php` | ✏️ | `workflowScheduledRun()` now reports its three parts, which become the job's sources |
| `reporting/settings/manifest.php`, `includes/capabilities.php` | 🔗 | `Cap::REPORTING_JOB_HEALTH`, `Cap::REPORTING_JOB_SETTINGS` - everyday-work permissions with `restrict => null` (always apply) |
| `api/reporting/job_health.php` | 📖✏️ | The tab's API: `view=health|runs|run|summary`, *(6.3.0)* `view=log|log_download|logging`; `POST action=config` (and its `log_levels`), *(6.3.0)* `action=logging` |
| `reporting/logs/index.php` | 🖥️ | *(6.3.0)* The **Logs landing** - a card per log; the Background jobs card reads `jobHealthSummary()` for *All healthy* / *N need attention*. Sends the old `?tab=jobs` to `jobs/` (301) |
| `reporting/logs/includes/log_page.php`, `reporting/logs/{logins,email,jobs}/index.php` | 🖥️ | *(6.3.0)* **One log full screen.** Each folder page sets `$logView` and includes the shared view; Background jobs has the **Health** and **Job history** tabs (`?tab=history`). The view answers 404 when opened directly |
| `reporting/settings/index.php`, `reporting/includes/header.php` | 🖥️ | *(6.3.0)* **Reporting → Settings**: the scheduler status and line, the timezone note, the fallback switch - behind `jobHealthMayConfigure()`, which also decides whether the header shows the Settings button |
| `lang/en/reporting.php` (`jobs.*`, `logs.card_*`, `settings.*`) | 🖥️ | The strings |
| `watchtower/index.php`, `system/index.php` | 🖥️ | The card and the notice - server-rendered from `jobHealthSummary()` |
| `assets/js/mobile.js` | 🖥️ | The two job tables as cards on a phone (`data-log-type="jobs"` / `"job-runs"`) |
| `api/v1/resources/jobs.php`, `api/v1/lib/routes.php`, `api/v1/lib/permissions.php`, `api/v1/spec.json` | 🔌 | `GET /jobs/health`, permission `job_health.read` |
| `reporting/help.php`, `system/help/roles.php` | 🖥️ | In-app help |
| `includes/feature_bingo/cards/reporting.php` | 🖥️ | Three cards |
| `tests/job-health.php` | 🧪 | The rules and the recorder, plus REST with a base URL |
| `tests/job-scheduler.php` | 🧪 | Due times, the claim race, run locks, which commands may run, starting a process |
| `tests/job-run-details.php` | 🧪 | A run's failed items (§2a): only batches started in the run, a whole-batch failure as one row, a deleted asset by number, the limit, `view=run` over HTTP |
| `tests/job-logs.php` | 🧪 | Job logs (§2b): the automatic lines, levels by default and per job with failures always, files off, secrets blanked, the path guard, reading from an offset, retention by age and size, and the endpoints over HTTP |
| `tests/job-run-now.php` | 🧪 | Run now (§5a): refusals on the record, the child told who pressed it, disabled `popen` / `proc_open`, the endpoint |
| `cron/intune_sync.php`, `cron/intune_app_sync.php`, `tests/intune-sync-jobs.php` | ✏️🧪 | The two Intune jobs (§9) |
| `cron/virt_watch.php` | ✏️ | **Hyper-V collector watch** (`virt_watch`, hourly, 5.4.0): tells the people who manage Hyper-V when a pushed source goes overdue - see [Hyper-V discovery - Developer Guide §9](Hyper-V-Discovery-Developer-Guide#9-the-collector-watch-virt_watch) |

**What you do not touch** to add a job: the tab, the API, Watchtower or the REST address. They read the registry.

---

## 2. Recording a run

```php
require_once __DIR__ . '/../includes/job_runs.php';
$trigger = JobRun::scheduledTrigger();            // 'cron' from the CLI, 'web' over HTTP

// Turned away at the door - NOT a run:
JobRun::refused($conn, 'my_job', 'wrong token');

// One run at a time, whatever started it. Turned away, it records the skip itself:
if (!JobRun::lock($conn, 'my_job', $trigger)) exit;

// Did no work - recorded, but never read when deciding whether a job is failing:
JobRun::skipped($conn, 'my_job', $trigger, 'Minimum interval: last run 12s ago.');

$runId = JobRun::start($conn, 'my_job', $trigger);
foreach ($sources as $s) {
    // ... work ...
    JobRun::source($conn, $runId, 'my_job', 'thing:' . $s['id'], $s['name'], $ok, $message);
}
JobRun::finish($conn, $runId, null, ['done' => $n], "Did {$n} things.");   // null outcome = work it out from the sources
```

- `finish()` with a `null` outcome: every source failed is **failed**, some failed is **partial**, otherwise **ok**. Pass an outcome to override (the SLA job passes `partial` when some emails failed).
- `JobRun::wrap($conn, $job, 'manual', fn($runId) => ..., $analystId)` does start/finish/fail around a closure - for page and manual paths.
- **Every method swallows its own errors.** An install that has not run Database Verification has no `job_runs` table and its SLA emails must still go.
- **A run that dies** stays `running`. A shutdown handler marks it failed where PHP gets the chance, and the next finished run of the same job marks any older running row past `max_runtime` as failed ("Never finished") - so a crash becomes a recorded failure, and **stuck** only shows while nothing has finished since.
- `JobRun::current()` is the newest run started in the request. `TaskHistory::record()` stores it on events written by the system, so an occurrence the scheduler creates says which run made it (#181).

### The run lock (#233)

Every job takes **one** lock, whatever started it: its cron line, its token address, `cron/run.php`, a page load or Run now. That is what makes it safe to have the built-in scheduler **and** an old per-job cron line at once - a job started twice runs once.

- `JobRun::lock($conn, $job, $trigger)` - for the job's own script. Turned away, it records a `skipped` run ("Another run is still going."), answers 429 over HTTP, prints a line and returns false.
- `JobRun::tryLock($conn, $job)` / `JobRun::unlock($conn, $job)` - for Run now and page-load runs, which answer in their own words and must give the lock back because the request carries on serving a page.
- Take it **before** a minimum-interval check. Those read a "last run" setting and then write it, so on their own two callers can both pass.
- A directory **Import now** is not job-locked: each source has its own lock (`dsyncLock()`), which is finer. `cron/directory_sync.php --all` takes the job lock as well.

> 🔴 **TRAP: the lock belongs to the database connection** and goes when it closes - the end of the process or request. Never open the connection with `PDO::ATTR_PERSISTENT`, or a finished request keeps the lock and the job never runs again.
>
> 🔴 **TRAP: `GET_LOCK` names are shared by every database on the MySQL server**, so `JobRun::lockName()` includes this database (`freeitsm.job.<16 hex of md5(database)>.<job>`). Two installs on one server must not lock each other out. The old fixed names (`freeitsm_domains_cron`, `freeitsm_proxmox_sync`, ...) are gone.

### Triggers

| `trigger_kind` | Set by | Counts for freshness? |
|---|---|---|
| `cron` | `JobRun::scheduledTrigger()` under CLI - a job's own cron line, or `cron/run.php` | ✅ |
| `web` | `JobRun::scheduledTrigger()` over HTTP (the token address) | ✅ |
| `page` | the opportunistic page-load runs; and a job started by the scheduler's fallback, which passes `FREEITSM_JOB_TRIGGER=page` so `scheduledTrigger()` says `page` | ❌ |
| `manual` | Run now (on the tab, `jobRunNow()`: the child gets `FREEITSM_JOB_TRIGGER=manual` and `FREEITSM_JOB_ANALYST`, §5a), Sync now, one directory run by hand | ❌ |

---

## 2a. What failed inside a run - the `details` reader *(6.3.0)*

A run's summary can say *"82 failed"*; the `details` reader says **which, and why**. It came from a request for logs ([Job logs - design](Job-Logs-Design), Stage 1): the Intune software sync had always stored each device's reason in `intune_app_sync_job_assets.error_message`, and shown it nowhere.

A job opts in with one more callable in the registry:

```php
'intune_app_sync' => [
    ...
    // Which devices failed in a run, and why (Job-Logs-Design, Stage 1).
    'details' => function (PDO $c, array $run) {
        require_once __DIR__ . '/intune.php';
        return intuneAppSyncRunFailures($c, $run);
    },
],
```

It is given the `job_runs` row and returns `['total' => int, 'items' => [['label' => ..., 'message' => ...], ...]]`. Nothing calls it directly - `jobRunDetails()` does, and draws the same line as the health lookups (§3): a missing table is an answer, anything else is not.

```php
function jobRunDetails(PDO $conn, array $run): ?array
{
    $def = jobRegistry()[$run['job_key'] ?? ''] ?? null;
    if (!$def || !isset($def['details'])) return null;
    try {
        return ($def['details'])($conn, $run);
    } catch (Throwable $e) {
        if (jobLookupMissingTable($e)) return ['total' => 0, 'items' => []];
        error_log('job details (' . $run['job_key'] . '): ' . $e->getMessage());
        return ['total' => 0, 'items' => [], 'error' => true];
    }
}
```

`null` = the job has no reader (the window shows nothing extra); `error` = it could not be read, and the window says so - an empty list there would claim "nothing failed".

**Where it shows.** `api/reporting/job_health.php?view=run` returns it as `details`; `jobRunDetailsHtml()` in `reporting/logs/includes/log_page.php` draws the **Failed items** table under the sources. `cron/intune_app_sync.php` prints the first `INTUNE_APP_SYNC_STDERR_LINES` (50) to stderr after the run - `docker logs` and cron mail carry them - then "and N more - see ... run #N".

**Intune's reader**, `intuneAppSyncRunFailures()` in `includes/intune.php`:

```sql
SELECT a.hostname, ja.asset_id, ja.error_message
  FROM intune_app_sync_jobs j
  JOIN intune_app_sync_job_assets ja ON ja.job_id = j.id AND ja.status = 'error'
LEFT JOIN assets a ON a.id = ja.asset_id
 WHERE j.started_datetime BETWEEN ? AND ? AND j.status <> 'error'
 ORDER BY ja.id
 LIMIT {$limit}
```

- A run owns the batches **started** between its start and its finish (now, while it runs). Both clocks are UTC (`UTC_TIMESTAMP()` in `JobRun::start()` and `intuneCreateAppSyncJob()`).
- A batch that failed **as a whole** (`status = 'error'`: no token, Graph refused) is one row, `Batch N (x device(s))`, with the batch's message - its devices were never tried.
- A deleted asset is listed as `#<asset id>` - shown, not hidden.
- Batches from **Sync software** on the Intune page are not in any run; they are not listed.

> ⚠️ **TRAP: failed items are not `job_run_sources` rows.** Rule 3 treats each source's newest row as its current state. A device written as a failing source would stay "failing" on the health page until a success row was written for it - so every device would need a row on every run. The reader reads the job's own tables instead and touches nothing health reads.

**Adding it to another job:** write a reader that returns the shape above from the job's own records, add `'details'` to its registry entry, and - if it runs from the command line - print the first lines to stderr the way `cron/intune_app_sync.php` does. No change to the API or the tab.

---

## 2b. Job logs - a file per run *(6.3.0)*

Designed in [Job logs - design](Job-Logs-Design) (Stage 2), from a client's "82 failed - where are the reasons?". The database stays the **index** (a `job_runs` row); a file holds the **detail** behind it.

```
<FREEITSM_LOG_DIR or logs/>/jobs/<job_key>/<run id>.log
2026-12-08T16:02:22Z<TAB>error<TAB>asset_id=57 (ZZ-DESK-003) FAIL: Graph HTTP 403: ...
```

**Every job has one without changing the job** - `JobRun` writes the lines a run always has:

```php
// includes/job_runs.php - start()
JobLog::register($id, $job);
JobLog::line($conn, $id, 'info', 'Started (' . $trigger . ($analystId ? ', analyst #' . (int)$analystId : '') . ').');
// source(): success or error, "<label>: <message>"
// finish(): ok -> success, partial -> warning, failed -> error, "Finished: <outcome> - <summary> (<counts>)"
```

A job adds its own lines with `JobLog::line($conn, JobRun::current(), $level, $msg)`. The Intune syncs do it through their existing `$log` closure, which now takes a level: a device's `FAIL` is `error`, a device gone from Intune is `warning`, each device read is `detail`, and only the first line of an `ERROR` goes in (no stack traces). A sync started from a page has no run open, so it writes only its old file.

**Levels** - `error` (shown as *Failures*), `warning`, `success`, `info`, `detail`:

```php
public static function levels(PDO $conn, string $job): array
{
    $s = self::settings($conn);
    $own = $s['per_job'][$job] ?? null;
    $chosen = is_array($own) ? $own : $s['levels'];
    $chosen[] = 'error';
    return array_values(array_intersect(self::LEVELS, $chosen));
}
```

⚠️ **TRAP: failures are always logged** (Ed). `levels()` adds `error` back whatever was saved - the endpoint does too, and the screens grey the box out - so no setting, typed or tampered with, can switch it off.

**Settings** (all in `system_settings` unless said; read once per process):

| Key | Default | Set on |
|---|---|---|
| `job_log_levels` | `error,warning,success,info` | Reporting → Settings → What to log |
| `job_health_config[<job>]['log_levels']` | absent = the default | A job's Edit window, *Choose for this job* |
| `job_log_files` | `1` | Write log files |
| `job_log_output` | `0` | Also send to the server's output - `STDERR` on the command line, `error_log()` on the web |
| `job_log_keep_days` / `job_log_max_mb` | 30 / 500 | How long to keep them |

**The folder is never a setting on a page** (Ed, option B): `JobLog::dir()` is `FREEITSM_LOG_DIR` from the environment, else `appLogDir()`. `path()` accepts only a plain job key (`/^[a-z0-9_-]{1,40}$/i`) and a positive run id, and the endpoint builds the path from the **run's own row**, never from a request. New folders get the deny files through `appLogProtect()` on the top folder.

**Reading for Follow live** - `read($job, $runId, $from)` returns whole lines from a byte offset and the offset to ask from next; a line still being written stays for the next poll:

```php
$chunk = (string)fread($fh, $maxBytes);
// Only whole lines: a line being written right now is read on the next poll.
$end = strrpos($chunk, "\n");
if ($end === false) return $out;
$chunk = substr($chunk, 0, $end + 1);
$out['next'] = $from + strlen($chunk);
```

⚠️ **TRAP: `clearstatcache(true, $path)` before `filesize()`.** PHP caches file sizes per process; without it a second read in one process (a test, a long-lived worker) misses every line written since the first. The viewer's polls are separate requests, so the browser never saw it - the test did.

**Retention** - `prune()` deletes logs older than *keep_days*, then the oldest until the folder is under *max_mb*. It runs with `JobRun::prune()` (1 in 50 finishes), so it works on every install without logrotate.

**The viewer** (`reporting/logs/view/?run=N`, a new tab) polls `view=log&id=N&from=<next>` every 2 seconds while **Follow** is pressed - on by itself for a run still `running` - and keeps to the bottom unless the reader has scrolled up. Who may open it: `jobHealthMayView()`. `view=logging` returns the folder only to those who may configure.

*Ask AI* about a run, and the Problems panel: §2c.

## 2c. Problems, and Ask AI about a run *(6.4.0)*

[Job-Logs-Design](Job-Logs-Design) point 4 and 4b. User side: [Background jobs → Problems and Ask AI](Background-Jobs#problems-and-ask-ai-about-a-run-640).

**The rule it follows: tools first** ([How AI fits together](How-AI-Fits-Together)). A language model is good at explaining a failure and bad at volume - it cannot read a 40 MB log and it miscounts when it tries. So everything countable is done **in code**, once, in `includes/job_run_digest.php`, and three surfaces share it:

| Surface | What it does with the digest |
|---|---|
| **Problems** panel (`reporting/logs/view/`, `api/reporting/job_ask.php?view=problems`) | Shows it - no AI |
| **Ask** (`includes/job_ask.php`, `POST api/reporting/job_ask.php`) | Sends it, fenced, to *Reporting AI* with three tools |
| **`job_run` tool** (`includes/mcp/tools.php`) | Talk, Warbot and MCP keys read it |

### The digest - `jobRunDigest(PDO, int $runId)`

Returns `run` (the row plus `job_name`, `affects`, `counts`), `sources` (`ok` count, `failed` list), `details` (the job's own failed items, §2a, first 20), `log` and `recent` (the job's previous 5 runs). `jobDigestLog()` reads the run's file **once, start to end** through `JobLog::read()` in 1 MB pieces (stopping at 50 MB and saying so - `cut`), counting every line per level, keeping the last 20 lines in a ring, and **grouping** errors and warnings by their *shape*:

```php
function jobDigestShape(string $msg): string
{
    $s = mb_strtolower($msg);
    $s = preg_replace('/\b[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}\b/', '<id>', $s);
    $s = preg_replace('/[\w.+-]+@[\w-]+(\.[\w-]+)+/u', '<email>', $s);
    $s = preg_replace('#\b[a-z]+://\S+#', '<url>', $s);
    $s = preg_replace('/\b\d{1,3}(\.\d{1,3}){3}(:\d+)?\b/', '<ip>', $s);
    $s = preg_replace('/"[^"]*"|\'[^\']*\'/u', '<name>', $s);
    $s = preg_replace('#(?:[a-z]:)?[\\\\/][^\s,;]+#', '<path>', $s);
    $s = preg_replace('/\d+([.,:]\d+)*/', '#', $s);
    return trim(preg_replace('/\s+/', ' ', $s));
}
```

So `User 'a@x.com' not found (object 4100)` and `User 'b@x.com' not found (object 4107)` are one group. The grouping loop keeps the count, first and last time and the first line as a real example:

```php
            if ($l['level'] !== 'error' && $l['level'] !== 'warning') continue;
            $k = $l['level'] . "\x1f" . jobDigestShape($msg);
            if (!isset($groups[$k])) $groups[$k] = ['level' => $l['level'], 'count' => 0, 'first' => $l['t'], 'last' => $l['t'], 'example' => $msg];
            $groups[$k]['count']++;
            $groups[$k]['last'] = $l['t'];
```

Groups are sorted errors first, then by count, and the top 15 kept (`groups_total` says how many kinds there were).

**Every message is cleaned again** with `JobRun::clean()` - a log written by an older build, or a source message from a job that forgot, must not carry a secret to an AI provider (TRAP comment at the top of the file).

### Fenced before any AI sees it

```php
function jobRunDigestForAi(array $d): string
{
    require_once __DIR__ . '/ai_untrusted.php';
    return aiUntrustedWrap(jobRunDigestText($d), 'run');
}
```

`aiUntrustedWrap()` (includes/ai_untrusted.php) takes out links and email addresses and replaces instruction-like sentences: a log line can quote what an outsider wrote - a mailbox subject, a directory attribute, a device name.

### Ask - a fixed door

`jobAsk()` uses `mcpPersonContext()` with `door = 'job_ask'`, and `mcpToolAllowed()` treats that door specially:

```php
    // Ask AI on a job run (includes/job_ask.php) is a FIXED door: it offers exactly the tools
    // it names (job_run, search_knowledge, read_article), the person pressed Ask on that one
    // run, and its AI is Reporting AI, set up by an administrator for this. Everything above
    // (module, capability, companies) still applies; the Talk/Warbot ticks do not.
    // TRAP: the three names below ARE the door - adding a tool here hands it to Ask AI without
    // the System -> AI tools tick, so only ever add a read tool about job runs or Knowledge.
    if ($door === 'job_ask') return in_array((string)($t['name'] ?? ''), ['job_run', 'search_knowledge', 'read_article'], true);
```

Module access, capability and companies are still checked above that line; what it skips is the Talk/Warbot ticks on System → AI tools - the person pressed Ask on that run, and Reporting AI was set up for exactly this. The digest goes in the user message, the question **last**:

```php
    // The question goes LAST, after the digest: what the person asked is the most recent thing the model reads.
    $user = jobRunDigestForAi($d) . "\n\n"
          . ($question !== '' ? "The question about run #$runId:\n$question" : "What went wrong in run #$runId (if anything), and what should I do?");
```

The system prompt (`jobAskSystemPrompt()`) asks for: what happened, the problems, what to do, whether it is new - and to call `search_knowledge` first and name any article it follows as "article N"; to say "probably" or "I am not sure" when guessing; plain text only. `jobAskArticleLinks()` turns "article N" into links - only articles this person may read, live. The prompt is not the defence: the fence and the fixed door are.

### Reporting AI

A new namespace in `aiSettingsRegistry()`: `reporting_ai` (default Anthropic Sonnet), its key in `ENCRYPTED_SETTING_KEYS` and `MASKED_SETTING_KEYS`. No manifest tab owns the key, so `analystCanManageAiNamespace()` falls back to **administrators only** - and the panel on Reporting → Settings is shown on the same test (`$mayAi`). `jobAskReady()` = `aiFeatureReady($conn, 'reporting_ai')`.

| Setting key | Default | Read by |
|---|---|---|
| `reporting_ai_provider`, `reporting_ai_model`, `reporting_ai_api_key` (encrypted), `reporting_ai_compatible_base_url`, Azure fields | not set | `jobAsk()`, `jobAskReady()` |

### Write - a draft through the browser

The viewer's Write builds the title and an outline (`<h2>` sections, the error in `<pre>`), puts `{title, html, tags, ts}` in `localStorage['freeitsm.kbDraft']` and opens `knowledge/?draft=1`. `kbOpenDraft()` in `assets/js/knowledge.js` reads it **once** and removes it:

```js
    let draft = null;
    try {
        draft = JSON.parse(localStorage.getItem('freeitsm.kbDraft') || 'null');
        localStorage.removeItem('freeitsm.kbDraft');
    } catch (e) { draft = null; }
    openCreateArticle();
    if (!draft || typeof draft !== 'object' || !(Date.now() - (draft.ts || 0) < 5 * 60 * 1000)) return;
```

then fills the title, the tag (*Background jobs*) and - once TinyMCE has initialised - the body. Log text never goes in the URL (addresses end up in server logs and browser history). Saving goes through the article sanitiser as always.

### The `job_run` tool

`module 'reporting'`, `capability 'reporting.job_health'`, `company_safe false` (a run spans companies - only someone who reaches them all may see job health), `sensitive true`. Arguments: `run`, or `job` (key or words from its name → its latest run), or `before` (the run of the same job before that number). The handler checks `jobHealthMayView()` again and returns `jobRunDigestForAi()`. Talk shows it as *background job runs* (`talk.tool.job_run`).

### Files

| File | What |
|---|---|
| `includes/job_run_digest.php` | `jobDigestShape()`, `jobRunDigest()`, `jobDigestLog()`, `jobRunDigestText()`, `jobRunDigestForAi()` |
| `includes/job_ask.php` | `jobAskReady()`, `jobAskSystemPrompt()`, `jobAsk()`, `jobAskArticleLinks()` |
| `api/reporting/job_ask.php` | `GET view=problems&id=`, `POST {run, question}` |
| `includes/mcp/tools.php` | `job_run`, `mcpToolJobRun()`, the `job_ask` door in `mcpToolAllowed()` |
| `includes/ai_settings.php`, `includes/encryption.php` | `reporting_ai` |
| `reporting/logs/view/index.php` | Problems button, the panel, Show, Write, Ask |
| `reporting/settings/index.php` | The Reporting AI panel (`renderAiSettingsPanel('reporting_ai')`) |
| `assets/js/knowledge.js` (v98) | `kbOpenDraft()` |
| `lang/en/reporting.php` (`ask.*`, `help.s3_jobask_*`), `lang/en/talk.php` (`tool.job_run`) | Strings |
| `tests/job-ask.php` | 38 checks - see §8 |


## 2d. A failure says where *(6.4.0)*

Ed, 9 December 2026, reading a calendar job's log: *"Failed to connect to localhost port 8092 ... can it say what the server is or signpost to where it's configured?"* A provider's own words never say **which of your connections** that was, or **where it is set**. Every job that talks to something outside now words a failure one way:

> *&lt;the error&gt;* - *&lt;what&gt;* *&lt;address&gt;* on the "*&lt;connection&gt;*" connection (*&lt;kind&gt;*). Set on *&lt;screen&gt;*.

```php
    public static function where(string $error, array $where): string
    {
        $out = rtrim(trim($error), '. ');
        $thing = trim(($where['what'] ?? '') . ' ' . ($where['address'] ?? ''));
        if (($where['connection'] ?? '') !== '') {
            $thing .= ($thing !== '' ? ' on the ' : 'the ') . '"' . $where['connection'] . '" connection';
        }
        if (($where['kind'] ?? '') !== '') $thing .= ' (' . $where['kind'] . ')';
        if ($thing !== '') $out .= ' - ' . $thing;
        if (($where['set_on'] ?? '') !== '') $out .= '. Set on ' . rtrim($where['set_on'], '. ');
        return $out . '.';
    }
```

| Job | What its failure names | Set on |
|---|---|---|
| Calendar pull (`cron/calendar_sync_pull.php`, `calendarPullFailure()`) | the calendar address, the connection, CalDAV / Microsoft 365 | System -> Calendar sync; the analyst's Preferences -> My work calendar |
| Webhook deliveries (`webhookLogAttempt()` in `includes/webhook_delivery.php`) | delivery #, the workflow, the address, HTTP status or error, try N of M | the workflow's webhook step; System -> Webhooks |
| Every email a job sends (`emailLogToJobRun()` in `includes/email_log.php`) | to whom, the subject, the route, the error, the mailbox | Tickets -> Settings -> Mailboxes -> Activity -> Outbound |
| Domains (`includes/domains/scheduler.php`) | the domain - a failed lookup (error), a failed health check (warning; it used to reach only the PHP error log) | Domains, the domain's page; Domains -> Settings |
| Tracker poll (`cron/integration_poll.php`) | the tracker's base URL, the connection, Jira / GitHub... | System -> Integrations |
| Directory sync (`directorySyncFailureWhere()` - the cron and Sync now) | LDAP host:port, the CardDAV address or Entra's issuer, the provider | System -> Authentication; Entra: System -> Integrations -> Microsoft 365 |
| Proxmox, vCloud (the crons and Sync now) | the server's host, its name | Assets -> Settings -> Proxmox VE servers / VMware Cloud Director servers |
| Attachment text (`cron/attachment_extract.php`) | the Tika address | System -> Integrations -> Apache Tika |

Jobs that fail only when FreeITSM itself breaks (a database error) keep the error as it is - there is no outside thing to point at.

**Detail lines.** The same jobs write what each item did at *Detail* level (a calendar read, a webhook delivered, an email sent), so with Detail ticked the log shows the good items too.

**Webhooks and email write only while a job runs** - `JobRun::current()`; a Replay or a send from a page writes nothing. A failed webhook *try* is a **warning** (it retries by itself), one that has **given up** an **error**:

```php
        // A failed try is retried by itself (a warning); one that has given up needs somebody (an error).
        JobLog::line($conn, JobRun::current(), $result === 'dead' ? 'error' : 'warning',
            JobRun::where($why, ['what' => $what, 'address' => (string)$d['url'],
                'set_on' => 'the workflow\'s webhook step (Workflows); every delivery, its response and Replay on System -> Webhooks']));
```

**Email goes through one door.** Every outbound send already calls `emailLogRecord()` (the email send log, #67), so the job-log line is added there once and covers SLA warnings, satisfaction surveys, LMS and Knowledge reminders and Domains alerts. It is called **after** the `email_send_log` insert's `try`, so a send that table could not record still reaches the job's log:

```php
    // TRAP: outside the try above - a send that could not be written to email_send_log (a
    // part-upgraded install, a bad mailbox id) must still reach the running job's log.
    try { if ($conn) emailLogToJobRun($mailbox, $route, $to, $subject, $sent, $error, $conn); } catch (Throwable) {}
```

**Adding a job:** when it fails because of something outside, pass the error through `JobRun::where()` with the address, the connection's name and the screen where it is set. `tests/job-failure-where.php` shows the shape.

## 3. The health rules, and where each lives

All in `jobHealthOne()`. In order of the issue's clarifications:

| Rule | Implementation |
|---|---|
| **1. Freshness reads only scheduled runs** | `last_scheduled_success` = newest `ok`/`partial` run with `trigger_kind IN ('cron','web')`. Never seen if none; overdue if older than `interval + grace` (grace = `max(registry grace, interval / 2)`). |
| **2. Failure reads only real runs** | "Failing" = the newest run whose outcome is `ok`, `partial` or `failed` - skipped rows are never in the query. |
| **3. Recovery is per source** | The newest `job_run_sources` row per `source_key`; a failed one counts while the key is in the registry's `sources($conn)` list (gone or switched off = no longer expected). A job with no `sources` callable uses its newest real run's `partial` outcome instead. |
| **4. Not used here** | `job_health_config[job].not_used` - returns `not_used` before anything else, with who and when. |
| Stuck | Newest `running` row older than `max_runtime`, with no real run started after it. |
| Not needed | The registry's `needed($conn)` - the **same** test the feature uses (e.g. repeating tasks: an active `mode='schedule'` series). |

A job can have several problems (failing **and** overdue); `problems` lists them, and `status` is the most severe (stuck > failing > overdue = never seen > partial).

---

### A failed lookup is "unknown", never "not needed" (Dr4inder's review, 20 Oct)

Every lookup the health check makes used to turn an error into *false* / *empty*: a database that could not be read made every job **Not needed** and `jobHealthSummary()` said **healthy** - reproduced exactly as reported, with a PDO subclass whose every read throws. A monitor reading `?strict=1` would have stayed green through the very failure it watches for.

Now only a **missing table** (SQLSTATE `42S02` - the feature has never been set up on this install) is an answer. Any other failure throws `JobHealthUnknown` (`includes/job_registry.php`), and the job's status is **`unknown`** - severity 6, the worst, and in `JOB_HEALTH_UNHEALTHY`, so the Watchtower card, the System notice and `?strict=1` (503) all react to it.

| Lookup | Helper | `problems[0].what` |
|---|---|---|
| Whether the job is needed | `jobNeedOne()` / `jobSettingStrict()` in each `needed` callable | `requirement` / `setting` |
| Which sources still exist | `jobSourceKeys()` in each `sources` callable | `sources` |
| Each source's newest result | the `job_run_sources` read in `jobHealthJudge()` | `source health` |
| Run history | the `job_runs` reads | `history` |
| Intervals and *not used here* | `jobHealthConfig($conn, strict: true)` in `jobHealthAll()` | `configuration` (every job) |

`jobHealthUnknownResult()` builds the result. It names **what** could not be read, never the database's message - that goes to the server log, not to a monitor or a page. *Not needed* and *source removed* now require a lookup that succeeded and said so.

> 🔴 **TRAP: never catch-and-default in a `needed` or `sources` callable.** Use `jobNeedOne()`, `jobSourceKeys()` and `jobSettingStrict()`; they draw the missing-table line for you. `jobSetting()` (lenient) is for display only.
## 4. Adding a background job

**Anything that must happen on a timer is a background job, and every background job runs through the built-in scheduler.** Add it to the registry and write its script; `cron/run.php` then starts it on every install - from a scheduled task, inside Docker, or from the fallback - with nothing for anybody to set up on their server. There is no other way to run work on a timer, and nothing else should be built.

> 🔴 **Do not build your own timer.** No page-load "tick", no `setInterval` that POSTs to start work, no "run it when somebody opens the page" for a new feature, no separate cron line in the docs. That is what the scheduler and its fallback are for, and a second mechanism gets none of the locking, recording, health or scheduling. (#239 added its own `background_tick.php` for exactly this reason, before the scheduler existed; it is being folded into it.)

### The steps

1. **Registry** - add it to `jobRegistry()` in `includes/job_registry.php`:
   - `command` - `php cron/<file>.php`, plus `--flag` arguments if it needs them. Nothing else is accepted: the scheduler parses this with `jobSchedulerCommand()` and refuses anything that is not that shape. New jobs go in `cron/`.
   - `web` - `true` only if it also has a token web address (step 3). Most new jobs: `false`.
   - `interval` - the default minutes between runs. It becomes the job's schedule on every install the first time the scheduler sees it, and what health expects. An administrator can change it, or set a daily time, on the tab.
   - `grace`, `max_runtime` - minutes of slack before late counts as overdue; minutes after which a run still going counts as stuck.
   - `needed` - `fn(PDO $c): bool`, the **same** test the feature itself uses. **This is also what decides whether the scheduler starts the job**: while it says no, the job is never started, and health shows *Not needed*. Use `jobNeedOne()` / `jobSettingStrict()` so a missing table means "no" and any other failure means "unknown" (see the TRAP above).
   - `sources` - optional, `fn(PDO $c): array` of source keys, if it works through several things (connections, servers) that fail separately.
   - If it belongs to a module that can be switched off, add it to `$jobModules` at the end of `jobRegistry()`, so it is not needed (and not started) while the module is off.
2. **Strings** - `reporting.jobs.name_<key>` and `reporting.jobs.affects_<key>` in `lang/en/reporting.php`, then German and Spanish before the release.
3. **The script** - `cron/<file>.php`, following the skeleton below. In order: the command-line guard (or the token check, if `web`), the module check, **`JobRun::lock()`**, then `start` / `source` / `finish` around the work and `fail` in the catch. Exit non-zero on failure.
4. **Page and Run now paths**, if the feature has a button that runs the same work - `JobRun::tryLock()` first (and `unlock()` in a `finally`, because the request carries on), then record it as `manual`.
5. **Docs** - add a row to *The thirteen jobs* table on [Scheduled tasks](Scheduled-Tasks) (and the count in its heading): what it does, what breaks without it, its default interval. The per-job Windows and Linux lists under *One task per job (the older way)* can have a line too, for installs still set up that way - but nobody has to add anything for the job to run.
6. **Test** - `FREEITSM_TEST_DATABASE=<throwaway> php tests/job-run-details.php [base-url]` - the `details` reader (§2a), 10 checks: a failed device with its reason, a device read fine not listed, a failure from a batch **before** the run not listed, a whole-batch failure as one row, a deleted asset by number, the limit cutting the list while `total` counts all, `jobRunDetails()` null for a job with no reader; with a base URL, `view=run` returning `details` to an administrator. ZZ rows removed by id.

`FREEITSM_TEST_DATABASE=<throwaway> php tests/job-scheduler.php` (it fails if any registry command cannot be started), `php tests/job-health.php`, then on a test install `php cron/run.php --dry-run` (your job should say `due`, or `not needed` until the feature is set up) and run the script once by hand. Check it on the Background jobs tab.

### A job's script - the skeleton

```php
<?php
/**
 * My job (#123) - what it does, in a sentence.
 *
 *   php cron/my_job.php
 *
 * Started by the built-in scheduler (cron/run.php) - see the Background jobs developer guide.
 */
if (PHP_SAPI !== 'cli') {
    http_response_code(403);
    exit("Run from the command line.\n");
}

require_once __DIR__ . '/../config.php';
require_once __DIR__ . '/../includes/functions.php';
require_once __DIR__ . '/../includes/job_runs.php';

$conn = connectToDatabase();
$trigger = JobRun::scheduledTrigger();   // 'cron', or 'page' when the fallback started it - never a literal
if (cronModuleSwitchedOff($conn, 'mymodule', 'my_job', $trigger)) exit(0);
if (!JobRun::lock($conn, 'my_job', $trigger)) exit(0);   // another run is going: recorded as skipped

$runId = JobRun::start($conn, 'my_job', $trigger);
try {
    $failed = 0;
    foreach ($things as $t) {
        // ... the work ...
        JobRun::source($conn, $runId, 'my_job', 'thing:' . $t['id'], $t['name'], $ok, $message);
        if (!$ok) $failed++;
    }
    JobRun::finish($conn, $runId, null, ['things' => count($things), 'failed' => $failed], count($things) . " things, {$failed} failed.");
} catch (Throwable $e) {
    JobRun::fail($conn, $runId, $e);
    echo 'My job failed: ' . $e->getMessage() . "\n";
    exit(1);
}
exit($failed > 0 ? 1 : 0);
```

### What the scheduler does for you, and what it does not

- **It starts the script as its own process and throws its output away.** Anything printed is only seen when somebody runs the script by hand. **What happened must go into `JobRun`** - the summary, the counts, each source's message - or nobody will ever see it.
- **It does not wait for the job.** A slow job never holds up the others. That is also why the lock matters: if a run takes longer than the interval, the next start must stand down, not run alongside.
- **It runs as the web server's user**, with the same PHP and the same `config.php`, so a job can use everything a page can, except a session: there is nobody signed in. Anything that needs "who did this" uses the system's identity, as `projectAlertsAsSystem()` does.
- **Times of day are the install's timezone.** Store and compare in UTC as everywhere else; only the administrator's daily time is local, and the scheduler converts it.
- **It never starts a job whose `needed` test says no**, so a job does not need its own "is this feature set up?" early exit - but keep one anyway if the script can also be run by hand or from an old per-job task.

---

## 5. The built-in scheduler (#233)

Proposed by vsc55 on [#233](https://github.com/edmozley/freeitsm/issues/233). One scheduled task runs `php cron/run.php --quiet` every minute. Each run (`jobSchedulerTick()`):

1. writes the heartbeat `scheduler_last_beat` (UTC) - how the Background jobs tab knows a real schedule exists;
2. gives every registry job without one a `job_schedules` row (`jobSchedulerSeed()`), following what the administrator already told health: their interval, and *not used here* as `off`;
3. for each job that is due, **needed** and not `off`, claims it and starts it as its own process (`jobSchedulerSpawn()`, detached), so one slow job never holds up the others. `run.php` returns in well under a second.

| `job_schedules` column | |
|---|---|
| `job_key` | PK, a key of `jobRegistry()` |
| `mode` | `interval` \| `daily` \| `off` |
| `interval_minutes` | for `interval` |
| `at_time` | `HH:MM` in the install's timezone, for `daily` |
| `next_due_at` | UTC; what the claim compares against |
| `last_claimed_at`, `updated_by`, `updated_datetime` | |

- **The claim is one atomic UPDATE** that moves `next_due_at` on (`jobSchedulerClaim()`). Only the caller whose UPDATE changed the row starts the job, so two dispatchers in the same minute cannot both start it. Never a SELECT then an UPDATE.
- **An interval counts from the start of the minute it was claimed**, so a dispatcher a few seconds late one minute and early the next still finds the job due on time.
- **Daily times are in the install's timezone** (`date_default_timezone_get()`, from `config.php`, or `TZ` in Docker), because a job has no signed-in analyst. `next_due_at` is stored in UTC, so a clock change moves the UTC time and keeps the local one.
- **Not needed is not started, and not claimed** - it starts the minute it becomes needed. A `needed` test that throws starts the job anyway: the job knows how to say no for itself.
- **What runs comes only from the registry's `command`**, parsed by `jobSchedulerCommand()`: `php cron|scripts/<name>.php` plus `--flag` arguments. Nothing from the database reaches a shell.
- **The PHP** is `PHP_BINARY` - the PHP the scheduled task itself runs, with its extensions.
- `php cron/run.php --dry-run` says what is due and writes nothing.

> **TRAP: an install that keeps its old per-job cron lines and adds `cron/run.php` is safe**, because of the run lock (§2). Removing a job's own line is never required.

### Editing a schedule - one setting, not two

The tab's **Edit** on a scheduled job offers *every so many minutes*, *once a day at a set time* or *off*. `POST action=config` with `mode` (and `interval` / `at_time`) writes **both** stores in one transaction, so health and the scheduler can never disagree:

| Chosen | `job_schedules` (`jobScheduleSave()`) | `job_health_config` (what health expects) |
|---|---|---|
| Every N minutes | `interval`, N (empty = the registry's); next start = last start + N, or now | `interval` = N, or removed when it is the default |
| Once a day at HH:MM | `daily`, HH:MM; next start = the next HH:MM in the install's timezone | `interval` = 1440 |
| Off | `off`, no next start | `not_used`, with who and when |

The old form (`interval`, `not_used`, no `mode`) is still what a **pushed** Hyper-V source gets, because FreeITSM does not run it. A daily time that is not `HH:MM` is refused with `reporting.jobs.time_invalid`.

### Docker runs it itself

`docker/entrypoint.sh` starts a loop before Apache: `runuser -u www-data -- php cron/run.php --quiet`, then sleep to the top of the next minute. `FREEITSM_SCHEDULER=0` (or false/no/off) turns it off, for an install that drives `cron/run.php` from the host.

- **A loop, not the cron daemon** (agreed with vsc55 on #233): cron starts jobs with an almost empty environment, and `docker/config.php` reads `DB_*` and `TZ` with `getenv()`.
- **`tini` is process 1** (`ENTRYPOINT ["tini", "--", "entrypoint.sh"]`). A detached job whose parent has gone is handed to process 1 to collect; Apache is not written for that, so without tini finished jobs could linger as zombies. Tested: a job runs and leaves no process behind.
- **Deprecation notices are off for the loop** (`-d "error_reporting=E_ALL & ~E_DEPRECATED"`): `docker/php.ini`'s `session.sid_*` lines raise two at every PHP start on 8.4, which would be 2,880 lines a day in `docker logs`. Errors still reach the log.
- **The tab knows it is in a container** (`storagePersistenceInContainer()`): it never shows a crontab line there, says to check `docker logs` if the heartbeat stops, and warns when `TZ` is unset, because daily times would then be UTC.

### The fallback - no scheduled task at all

For an install that cannot have a scheduled task. **Off by default**: the switch is on **Reporting → Settings** since 6.3.0 (`reporting/settings/index.php`; before that the Background jobs tab) (`POST action=fallback`, the "Change what background jobs are expected to do" permission), setting `scheduler_fallback` = `1`.

1. The bell's once-a-minute poll (`get_notifications.php?count_only=1`, analyst bell only) answers `scheduler_due` from `jobSchedulerFallbackDue()`: switched on, no real heartbeat for 3 minutes (`JOB_SCHEDULER_STALE`), and `scheduler_fallback_next` has come round. Read-only - one `system_settings` read per poll.
2. When it is due, the bell POSTs `api/reporting/scheduler_fallback.php`, which claims the minute with one atomic UPDATE of `scheduler_fallback_next` (ten tabs start it once) and starts `php cron/run.php --fallback --quiet` detached.
3. `--fallback` sets `FREEITSM_JOB_TRIGGER=page`, which every job it starts inherits, so each run is recorded as `page` and health never counts it as the schedule working. It writes `scheduler_fallback_beat`, never `scheduler_last_beat`, so the tab keeps saying no scheduled task runs. It does nothing if a real scheduler has started meanwhile.
4. If PHP may not start a process, `scheduler_fallback_error` is set (shown on the tab), the PHP error log says so, and the next try waits 15 minutes.

The PHP it starts is `intuneFindPhpExe()`'s, with the Intune PHP setting as the override.

> **TRAP: `intuneFindPhpExe()` used to pick the OLDEST PHP on a WAMP box** - `glob()` lists `php8.0.30` before `php8.4.0` - so a worker started from a page ran on 8.0 and died on 8.1 code. It now prefers the web server's own `PHP_VERSION`, then the newest, and on Linux tries `PHP_BINDIR` (`/usr/local/bin` in the Docker image). Found building this; it affected the Intune workers too.

User docs: [Scheduled tasks](Scheduled-Tasks) (the one line, Docker, the fallback) and [Background jobs](Background-Jobs) (the scheduler box, editing a schedule). In-app help: Reporting help, Background jobs section (`reporting.help.s3_jobs_scheduler`, `s3_jobs_fallback`). Feature Bingo: `reporting.job_scheduler`, `reporting.job_schedule_set`.

---

### Where the screens are (6.3.0)

Until 6.3.0 the logs were tabs on one page and Background jobs carried the scheduler box and the fallback switch above the health table. Now:

```php
// reporting/logs/jobs/index.php - each log is a folder with a two-line page
$logView = 'jobs';
require __DIR__ . '/../includes/log_page.php';
```

```php
// reporting/logs/includes/log_page.php - refuses to be opened on its own
if (!isset($logView) || !in_array($logView, ['login', 'email_import', 'jobs'], true)) { http_response_code(404); exit; }
...
$jobsTab = ($logView === 'jobs' && ($_GET['tab'] ?? '') === 'history') ? 'history' : 'health';
```

**Find a job** (`#jobsSearch`, the action row's `.action-row-search` look) filters Health in the browser: each row carries `data-find` (name, affects line and translated health, lower-cased) and `jobsSearchApply()` hides the rest, shows `#jobsNoMatch` when none match, and runs again at the end of `renderJobs()` so Refresh keeps the filter. Nothing is fetched - every job is already on the page.

`renderJobs()` draws **both** panes on load (`data-jobs-pane="health"` / `"history"`) and `switchJobsTab()` shows one and rewrites the address with `history.replaceState`, so a reload or a shared link opens the same tab and the run window still finds job names from the health data.

**What moved, and what stayed.** `schedulerHtml()` on Health is status only - one line, with a **Settings** link when the scheduler is stopped or missing, the timezone is unset, or the fallback is starting jobs. The full version with the scheduled-task line, the timezone note and `fallbackHtml()` / `saveFallback()` is in `reporting/settings/index.php`. Both read `job_health.php?view=health`; the fallback still saves with `POST action=fallback`.

> ⚠️ **TRAP: the Health tab keeps the scheduler's status.** It is tempting to move "the first bit" wholesale to Settings. Don't: a stopped scheduler is the reason every job on Health turns overdue, and a page that shows thirty amber rows without saying why sends people hunting job by job.

**Mobile:** the folder pages keep `data-mobile-page="rep-logs"`, so the card layouts in `assets/css/mobile.css` / `assets/js/mobile.js` (keyed on `data-log-type`) apply unchanged; the landing reuses the Reporting landing's `.report-card` rules.

## 5a. Run now (#343)

*(5.3.0, [PR #345](https://github.com/edmozley/freeitsm/pull/345) by [vsc55](https://github.com/vsc55); review: [Run now - PR review](Background-Jobs-Run-Now-PR-Review).)* **Run now** beside **Edit** on the tab posts `action=run_now` with a job key to `api/reporting/job_health.php`, behind `jobHealthMayConfigure()`. All the work is `jobRunNow()` in `includes/job_scheduler.php`:

```php
function jobRunNow(PDO $conn, string $job, int $analystId, ?callable $spawn = null): string
// started | unknown | not_needed | running | bad_command | failed_to_start
```

1. The job must be in `jobRegistry()` (else `unknown`) and its `needed` test must not say no (`not_needed`; a test that throws lets the job decide, as the scheduler does).
2. **The command is the registry's**, through `jobSchedulerCommand()` - nothing from the request reaches a shell (`bad_command` if it does not parse).
3. Refused as `running` while a run started within the job's `max_runtime` is still `running`. The job's own run lock would turn a second one away anyway; this says so instead of a silent nothing.
4. Started with the scheduler's spawn, telling **only the child** that it is Run now and by whom:

```php
$php = intuneFindPhpExe(jobSetting($conn, 'intune_php_exe') ?: null);
$ok  = ($spawn ?? 'jobSchedulerSpawn')($php, $cmd[0], $cmd[1],
        ['FREEITSM_JOB_TRIGGER' => 'manual', 'FREEITSM_JOB_ANALYST' => (string)$analystId]);
```

In the child, `JobRun::scheduledTrigger()` returns `manual` for `FREEITSM_JOB_TRIGGER=manual` (as it returns `page` for the fallback), and `JobRun::start()` takes the analyst from `FREEITSM_JOB_ANALYST` when the trigger is `manual` and none was passed. So the job records itself as `manual` with `job_runs.analyst_id` set, and needs no change of its own.

5. **Every press is on the record.** A refused press is written as `JobRun::skipped($conn, $job, 'manual', '<the reason>', $analystId)`, so nothing pressed goes unseen. `jobHealthJudge()` joins `analysts` for the last run's `analyst_name`; the tab shows the analyst, or *System* when `analyst_id` is NULL.

**`jobSchedulerSpawn($php, $script, $args, $env = [])`.** Without `$env` it uses `popen()`, as the scheduler always did. With `$env` it uses `proc_open()` and passes `array_merge(getenv(), $env)` as the child's environment, then closes the handle - the shell returns at once and the job carries on detached. Either way it first checks `function_exists()`, because PHP 8 throws calling a function `disable_functions` has removed; it returns false and Run now answers `failed_to_start`.

> **TRAP: never `putenv()` to pass something to one child.** `putenv()` changes the whole process. In a threaded server (Apache's `mpm_winnt` on Windows, any ZTS build) another request running at that moment inherits it - here, its jobs would have been recorded as somebody's Run now. Pass the variables to `proc_open()` (merge fix on #345).

**Decided:** Run now runs a job whose schedule is `off` - the person pressing it asks for that one run - and never changes `job_schedules`. The button is hidden for a job whose status is `not_needed`. Health is unchanged: a `manual` run never counts as the schedule working (rule 1).

**Test.** `FREEITSM_TEST_DATABASE=<throwaway> php tests/job-run-now.php` - 24 checks: part 1, no database, how a Run now child names its trigger; part 2, inside a rolled-back transaction with a stand-in spawn - each refusal recorded as skipped by the analyst, the registry's command and the two variables passed, a real process told it is Run now, `popen` / `proc_open` disabled, and the endpoint (403 for a viewer, GET never runs, an unknown job refused).

---

## 6. The REST address

`apiJobsHealth()` returns `status`, `checked_at`, `unhealthy` (keys) and `jobs` (`apiJobHealthRow()`: no command lines, no internal ids). `?strict=1` makes it `apiRespond($data, 503)` while unhealthy.

🔒 **Install-wide, so the gate is too:** the key's `company_scope` must be null or cover every tenant, and its analyst must be an administrator or reach every company. A key for one company is refused even with `job_health.read`.

---

## 7. Traps

- **Failures are always logged** and **the log folder is never typed on a page** - §2b.
- **`clearstatcache()` before reading a log's size** - §2b.
- **TRAP: the `job_ask` door's three tool names ARE the door** (`mcpToolAllowed()`). Adding a name there hands that tool to Ask AI without the System → AI tools tick - only ever a read tool about job runs or Knowledge. §2c.
- **TRAP: a job's email reaches its log outside the `email_send_log` try** (`emailLogRecord()`) - a send the table could not record must still be in the run's log. §2d.
- **The digest cleans every message again** before an AI sees it - never send `JobLog::read()` lines to an AI directly. §2c.

- **TRAP: the old "last run" settings are not health.** `webhook_cron_last_run`, `workflow_cron_last_run` and friends are written **before** the work, for the minimum-interval guard. A crash after that line looks like success. They are kept for the guards; health reads `job_runs` only.
- **TRAP: `trigger` is a reserved word in MySQL.** The column is `trigger_kind`.
- **TRAP: summaries are shown to people and returned by the REST address.** Never pass a raw exception with a URL or a credential straight through - `finish()` / `source()` / `fail()` run `JobRun::clean()`, which blanks `user:pass@`, query strings, `password=...`, and long hex or base64 runs. Do not bypass them with SQL.
- **TRAP: a wrong-token call is not a run.** Recording one per request would let anyone fill the table; `refused()` overwrites one setting per job.
- **TRAP: `needed` must mirror the feature's own test.** Calendar pull is needed only where two-way sync (`mode='push'`) is on - an install that only hands out subscription links used to be warned for nothing.
- **TRAP: a page-load run must never refresh freshness.** That is the whole of Dr4inder's first clarification: "healthy, but only page loads have run it" let a status-code monitor stay green while cron was gone.
- **TRAP: Run now on one Proxmox / vCloud server or one directory records ONE source.** It can clear that source's failure (it processed it), and correctly says nothing about the others.

---

## 8. Tests

`php tests/job-health.php [base-url]` - uses a made-up job key, `zz_test_job`, with its own definition, so it never touches a real job's health:

- rule 1 with positive controls: page-only is never seen; a scheduled success 2 minutes ago is healthy; 2 hours ago is overdue although Run now and a page ran since;
- rule 2: failed then two skips is still failing; a real success clears it;
- rule 3: A failed, a later run processed only B, still partial naming A; A succeeding clears it; A no longer expected clears it;
- stuck, the "never finished" sweep, `clean()`;
- with a base URL: `/jobs/health` 200, `?strict=1` 503 on an unhealthy install, a key without the permission 403. The temporary key is deleted.

---

- **Failed lookups** (`tests/job-health.php`, last section): Dr4inder's reproduction (every read throws: now unhealthy, 13 unknown), and a `SelectiveFailPDO` that fails only chosen reads on the real database - a requirement lookup, the source-health read, the source list, the job settings, the run history - each unknown, with controls that a missing table (42S02) still reads as *not needed* and that nothing failing means nothing unknown.

`FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_SESS_DIR=C:/wamp64/tmp php tests/job-ask.php http://localhost/freeitsm-prtest` *(6.4.0, §2c)* - writes runs into the install's own log folder and deletes them; puts the Reporting AI and AI tools settings back:

- shapes: a name, a number and an address fold into one; different words stay apart;
- the digest: exact per-level counts (checked against the file itself), five "not found" lines are ONE group of 5, errors before warnings, the last 20 lines with the newest last, the failed source cleaned of `password=`, the run before in `recent`; for an AI fenced and with no email address;
- `job_run`: its flags; OFF for Talk until ticked, ON once ticked; the `job_ask` door allows exactly three tools and refuses `my_tickets`; by run, by job, `before`, an unknown job;
- `jobAsk()` against `tests/ai-compatible/mock.php` (model `script`): refused when Reporting AI is not set up; the tools offered; the digest fenced with the question last; a tool call run through the door; no link for an article the person may not read;
- over HTTP: `view=problems`, POST Ask, POST without the CSRF token refused, the viewer's Problems button, the Reporting AI panel for an administrator.

---

`FREEITSM_TEST_DATABASE=freeitsm_prtest php tests/job-failure-where.php` *(6.4.0, §2d)* - 12 checks: `JobRun::where()` (every part, only the error, a connection with no address); `directorySyncFailureWhere()` for LDAP, CardDAV and Entra; an undeliverable webhook (127.0.0.1:1) is a warning naming the delivery, its address, try 1 of 6 and System -> Webhooks, and nothing is written with no job running; a job's failed email is an error with to whom, the subject, the error, the mailbox and Activity -> Outbound, a sent one a Detail line, and a send before the run started is not in it.

---

`FREEITSM_TEST_DATABASE=<throwaway> php tests/job-scheduler.php` - writes `job_schedules` rows, so it runs only against a throwaway database, and never starts a real job:

- due times: an interval from the start of the minute; daily across midnight and the clocks going forward (06:00 London stays 06:00 local);
- the claim: two connections race for one due job and exactly one wins; an `off` job is never claimed;
- the run lock: a second connection is refused while the first holds it; the name carries the database;
- `FREEITSM_JOB_TRIGGER=page` makes `scheduledTrigger()` say `page`;
- `jobSchedulerCommand()` refuses shell tricks, `../`, other interpreters and missing files, and resolves every registry job;
- a job with no row gets one; a dry run writes nothing; a started process really runs, with its flags and trigger, without the start waiting for it.

---

## 9. The two Intune jobs (#342)

*(5.3.0, [PR #344](https://github.com/edmozley/freeitsm/pull/344) by [vsc55](https://github.com/vsc55); review: [Intune scheduled syncs - PR review](Intune-Scheduled-Syncs-PR-Review).)* The device and software syncs ran only from **Sync** / **Sync software** on Assets → Settings → Intune. Two registry jobs, so each has its own schedule - devices are cheap, software is one Graph call per device:

```php
'intune_sync' => [
    'command' => 'php cron/intune_sync.php', 'web' => false,
    'interval' => 360, 'grace' => 360, 'max_runtime' => 60,
    'needed'  => fn(PDO $c) => jobIntuneConfigured($c),
],
'intune_app_sync' => [
    'command' => 'php cron/intune_app_sync.php', 'web' => false,
    'interval' => 1440, 'grace' => 720, 'max_runtime' => 120,
    'needed'  => fn(PDO $c) => jobIntuneConfigured($c),
],
```

Both are in `$jobModules` under `assets`, so they are not needed while Assets is switched off. `jobIntuneConfigured()` wants a tenant, a client id **and** a client secret - what `intuneGetSettings()` needs before it runs - and each script also records a skip and stops if it is run by hand without them.

### The device sync - one claim for the button and the job

`cron/intune_sync.php` runs `intuneRunSync()`, the button's sync. Both go through `intuneClaimDeviceSyncJob()` (`includes/intune.php`), which returns the `intune_sync_jobs` row to report into, or null when a sync is already running:

```php
$lock = 'freeitsm.' . substr(md5((string)$conn->query('SELECT DATABASE()')->fetchColumn()), 0, 16) . ':intune_device_claim';
$got = $conn->prepare("SELECT GET_LOCK(?, 5)");
$got->execute([$lock]);
if ((int)$got->fetchColumn() !== 1) return null;
try {
    // fail dead rows: running with nothing processed for 10 minutes, or anything over 60
    // then: a row still running -> null; else INSERT the new row and return its id
} finally {
    $conn->prepare("SELECT RELEASE_LOCK(?)")->execute([$lock]);
}
```

> **TRAP: the check and the insert are one step under the named lock.** Without it the button and the schedule, a moment apart, could both see nothing running and both start a sync. The name carries the database's hash because `GET_LOCK` names are server-wide (§2).

**The stale rules.** A row `running` for **10 minutes with nothing processed** is a worker that died before reporting - not 2: the token and the first Graph page can take minutes, and 2 could fail a live sync. A row `running` for **60 minutes** (the job's `max_runtime`), whatever it processed, is a worker that died part-way. Both are set to `error` with *Auto-failed: the worker stopped before finishing*.

**The script claims before it records a run**, so a run turned away by a sync started from the tab is `JobRun::skipped()`, never an ok run that did nothing. Then the outcome:

```php
if ($r['error'] !== null || $job['status'] !== 'done') $outcome = 'failed';
elseif ($r['failed'] > 0) $outcome = $r['processed'] > 0 ? 'partial' : 'failed';
else                      $outcome = 'ok';
```

### The software sync - batches until every device has been read

`cron/intune_app_sync.php` calls `intuneScheduledAppSync($conn, INTUNE_APP_SYNC_BUDGET)` (45 minutes) - in `includes/intune.php` so the test can pass a stand-in for the batch runner. It runs `intuneCreateAppSyncJob()` then `intuneRunAppSyncJob()` batch after batch until every eligible device has been read once or the budget is spent (a batch already started finishes); the next run carries on with the devices tried longest ago.

| Rule | Why |
|---|---|
| A dead batch is failed **before** the "one at a time" check: pending/running with nothing done for 10 minutes, or anything over `INTUNE_APP_JOB_STALE_MINUTES` (150) | One stuck batch must not turn every later run away |
| Candidates ordered by the last **attempt**, not the last success | Devices with no apps, deleted in Intune or erroring no longer take every batch |
| A run never takes a device twice (`$notSince` = the run's start) | Index `ix_intune_app_sync_job_assets_asset (asset_id, job_id)` - added by Database Verification |
| A batch already running (Sync software on the tab) | The run is **skipped** if it did nothing, or stops there |
| A batch that fails as a whole (no token, Graph refused) | **failed** with its message - or **partial** when earlier batches read devices |
| Some devices failed among others read | **partial** |

`intuneRunSync()` now returns its counts (`processed`, `failed`, `error`) for the job to judge by.

### The same app twice on one device *(fixed after 6.4.0)*

The software sync's log showed it first, on a client's install: 94 of 166 devices failed with `Duplicate entry ... ux_software_detail_host_app_source`. Intune's `detectedApps` can list **one app more than once** for a device - two versions side by side - and both map to one `software_inventory_apps` row, while `software_inventory_detail` allows one row per (host, app, source). Worse, the device's list was deleted first and written row by row, so a failure left **half a list**, on every run.

Now the list is written in **one transaction**, and new applications are announced to workflows only after it commits:

```php
function intuneUpsertSoftwareForAsset(PDO $conn, int $assetId, array $apps): int {
    /* TRAP (found through a client's job log, 9 Dec 2026): Intune's detectedApps can list the
       SAME app more than once for one device - typically two versions side by side. Both map
       to one software_inventory_apps row, and software_inventory_detail allows one row per
       (host, app, source), so the second insert failed the whole device ("Duplicate entry ...
       ux_software_detail_host_app_source"). Rows are now gathered per app RECORD first (not
       per name - two names the collation treats as equal are one app too) and the newest
       version kept.
       And the wipe-and-rewrite is ONE transaction: it used to delete the device's list, write
       apps until the failure and stop, leaving a half list that every later run repeated. */
    $own = !$conn->inTransaction();
    $discovered = [];
    if ($own) $conn->beginTransaction();
    try {
        $count = intuneWriteSoftwareForAsset($conn, $assetId, $apps, $discovered);
        if ($own) $conn->commit();
    } catch (Throwable $e) {
        if ($own && $conn->inTransaction()) $conn->rollBack();
        throw $e;
    }
    // New applications are announced only once they are committed - a workflow must never act
    // on an app row a rollback then takes away.
    if ($discovered) {
        require_once dirname(__DIR__) . '/workflow/includes/engine.php';
        foreach ($discovered as $d) WorkflowEngine::dispatch('software.application_discovered', ['application' => $d]);
    }
    return $count;
}
```

and the rows are gathered per application **record** (not per name - two names the collation treats as equal are one app) keeping the newest version:

```php
        // The same app twice on one device: keep the newer version (version_compare, so 10.2 beats 9.8).
        $prev = $rowsByApp[$appId] ?? null;
        if ($prev === null || version_compare((string)$version, (string)$prev[0], '>')) {
            $rowsByApp[$appId] = [$version, $sizeBytes];
        }
```

`tests/intune-software-duplicates.php` (7): two versions give one row with the newer one, other capitals give one app, the count is the rows written, and a write forced to fail part way (a temporary trigger on the test database) leaves the previous list exactly as it was. Both the duplicate and the part-way failure fail on the old code.

### The tab

`intuneJobsLastRun()` reads the newest non-skipped `job_runs` row of each job, so the Intune tab (since 5.4.0 Intune's **Import** page and the Microsoft 365 page under System → Integrations) says when each last ran from Background jobs and how it went. Button syncs write only their own `intune_sync_jobs` / `intune_app_sync_jobs` rows, never `job_runs`, and are not counted.

**Test.** `FREEITSM_TEST_DATABASE=<throwaway db> php tests/intune-sync-jobs.php` - 14 checks, Graph never called: the claim turned away by a running sync, dead rows failed and no longer blocking, the software batches (dead batch first, order by last attempt, never a device twice) and each outcome of `intuneScheduledAppSync()`. ZZ-tagged rows, removed by id in `finally`.

## Related pages

- [Background jobs](Background-Jobs) · [Background job health - design (#182)](Background-Job-Health-Design) · [Scheduled tasks](Scheduled-Tasks)
- [Repeating task evidence - Developer Guide](Repeating-Task-Evidence-Developer-Guide) - which reads this history
- [Roles - Developer Guide](Roles-Developer-Guide) · [REST API](REST-API) · [Developer tests](Developer-Tests)
