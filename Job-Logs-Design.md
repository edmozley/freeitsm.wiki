# Job logs - design

**Status: Stage 1 BUILT** (8 December 2026) - see [Background jobs → Failed items](Background-Jobs#failed-items-630) and the [developer guide §2a](Background-Jobs-Developer-Guide#2a-what-failed-inside-a-run---the-details-reader-630). **Stage 2: PROPOSAL** - its shape still open (questions below). Asked for by a supporter of the project by email, 7 December 2026.

## The request

The Intune software sync's run on Reporting → Logs → Background jobs said **"148 device(s) read in 8 batch(es), 82 failed, of 230 eligible"** - and nothing anywhere said *why* 82 failed. The Docker logs had nothing either.

The requester's view (email, 7 December 2026):

- Detailed logs belong in **files, not the database** - they have no lasting meaning as rows, and a file can still be written when the database is the thing that is broken.
- **Not in the Files module**: people with Modify could delete them by accident. A dedicated log area instead, on its own storage (a Docker volume), with **rotation** keeping disk use in check.
- A **"tail -f"-like view** in the browser - watch a log grow while a job runs.

Ed's first idea had been to save each run's log into Files; he agreed the separate area is better, and suggested **Reporting → Logs** as its home ("not my final decision"), asking that database logs and file logs look consistent there.

## What exists today (found 8 December 2026)

| What | Where | Shown? |
|---|---|---|
| One row per job run: outcome, counts, summary | `job_runs` | Yes - Reporting → Logs → Background jobs, and the run's window |
| Per-source results of a run (a connection, a mailbox) | `job_run_sources` | Yes - in the run's window. **Health treats each source's newest row as current** (rule 3, `includes/job_health.php`) |
| **Why each Intune device failed** | `intune_app_sync_job_assets.error_message` (one row per device per batch) | **No - nowhere** |
| The same, as text | `logs/intune_app_sync.log` (`FAIL:` lines), `logs/intune_sync.log` | Only on the server's disk |

So the reasons were recorded twice and shown nowhere. Until it can be seen in FreeITSM, the requester can read them on the server:

```bash
docker exec <freeitsm container> grep FAIL /var/www/html/logs/intune_app_sync.log
```

Every writer into `logs/` goes through `appLogPath()` (`includes/app_logs.php`), which keeps the folder's deny-all `.htaccess` and `web.config` in place. (Found while looking into this request: the folder used to have no such files - see [the 6.2.0 security write-up](Intune-Logs-Readable-December-2026).)

## Stage 1 - show what is already recorded (BUILT 8 December 2026, ships in 6.3.0)

Small, no schema change, no charge (it closes FreeITSM's own gap - failures must be surfaced).

1. **A "Failed items" list in a run's window.** A job in the registry (`includes/job_registry.php`) may name a `details` reader: `fn(PDO $conn, array $run): array` of `{label, message}`. The run endpoint (`api/reporting/job_health.php?view=run`) returns it; the window shows it as a table under the sources. Intune's reader lists the failed devices (hostname and reason) from the batches **started during that run** (`intune_app_sync_jobs.started_datetime` between the run's start and finish).
   - **Not** as `job_run_sources` rows: health would list every device that ever failed, until a success row was written for it - 230 rows a day to keep a recovered device from looking broken.
2. **Each failure on stderr** from `cron/intune_app_sync.php` - so `docker logs` shows it, where the requester looked first. At most 50 lines, then "and N more - see Reporting → Logs".

## Stage 2 - a log area (proposal)

- **Home:** Reporting → Logs (Ed's suggestion). The database stays the **index** - the tabs that exist today (Login, Email import, Background jobs); a file holds the **detail behind one row**. A job run row gets a **Log** link.
- **Files:** one file per run, `logs/jobs/<job>/<run id>.log`, each line `time · level · message`, written by one shared logger (`jobLog($runId, 'error', '...')`) that removes anything secret-looking first (passwords, tokens, keys - as `JobRun::clean()` does). On Docker, a volume maps to the folder; elsewhere a path setting (default: `logs/` in the install, protected as above).
- **The same look:** the viewer reads the file's lines into the same table style as the tabs - time, level, message - so nobody can tell file lines from database rows.
- **The viewer is its own page** (`reporting/logs/view.php?run=N`): search, a level filter (errors / warnings / all), **Follow live** (asks every 2 seconds for lines added since the last one - the browser's "tail -f"), **Download**. Opened in a new tab, the browser gives dragging, resizing and two runs side by side for free - no floating windows to build and keep working on a phone.
- **Rotation:** FreeITSM's own scheduler deletes logs older than N days and trims the folder to N MB (settings on Reporting → Logs), so it works on every kind of install, not only where the OS has logrotate.
- **Also to stderr on Docker**, so `docker logs` carries the same lines.
- **Who can read them:** the people who may see job health today (`jobHealthMayView()`).
- **First job on it:** the Intune syncs, then the others one by one.

## Questions

For the requester:

1. Is one file per run (linked from the run's row) what you had in mind, or one rolling file per job?
2. Retention: keep **30 days / 500 MB** by default, or something else?
3. On Docker, is a volume for `logs/` (say `/var/www/html/logs`) enough, or would you rather the logs only went to stdout/stderr and your own log collector?
4. Which jobs after Intune matter most to you?

For Ed:

5. Home: **Reporting → Logs** (recommended - it already holds the Background jobs tab the runs live on), or System?
6. Who can read the files: whoever may see job health (recommended), or administrators only?

## Decisions

| Date | Decision | By |
|---|---|---|
| 8 Dec 2026 | Two stages: show what is recorded now, then a designed log area | Ed |
| 8 Dec 2026 | Logs do not go into the Files module (deletable by anyone with Modify; Files' permissions, versions and S3 do not fit logs) | Ed, agreeing with the requester |
| 8 Dec 2026 | Stage 1 is FreeITSM's own gap - no charge | Me (Ed may overrule) |
| 8 Dec 2026 | Stage 1 built as designed. Also: a batch that failed as a whole is ONE row (its devices were never tried); the window shows up to 500, stderr the first 50 | Me |
| 8 Dec 2026 | Stage 2 must have a live view - lines scrolling past as they are written, like `tail -f` | Ed |

## Related pages

- [Background jobs](Background-Jobs) · [Background jobs - Developer Guide](Background-Jobs-Developer-Guide) · [Background job health - design](Background-Job-Health-Design)
- [Assets](Assets) (Intune) · [Code traps](Code-Traps)
