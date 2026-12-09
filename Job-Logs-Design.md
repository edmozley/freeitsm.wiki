# Job logs - design

**Status: Stage 1 BUILT** (8 December 2026) - see [Background jobs → Failed items](Background-Jobs#failed-items-630) and the [developer guide §2a](Background-Jobs-Developer-Guide#2a-what-failed-inside-a-run---the-details-reader-630). **Stage 2: BUILT** (8 December 2026, 6.3.0). **Point 4, Ask AI about a run: BUILT** (9 December 2026, next release) - see [Background jobs → Problems and Ask AI](Background-Jobs#problems-and-ask-ai-about-a-run-640) and the [developer guide §2c](Background-Jobs-Developer-Guide#2c-problems-and-ask-ai-about-a-run-640). Asked for by a supporter of the project by email, 7 December 2026.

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

## Stage 2 - a log area (BUILT 8 December 2026, ships in 6.3.0 - see [Background jobs § Job logs](Background-Jobs#job-logs-630); *Ask AI* about a run built 9 December 2026 - point 4 below)

- **Home:** Reporting → Logs (Ed's suggestion). The database stays the **index** - the tabs that exist today (Login, Email import, Background jobs); a file holds the **detail behind one row**. A job run row gets a **Log** link.
- **Files:** one file per run, `logs/jobs/<job>/<run id>.log`, each line `time · level · message`, written by one shared logger (`jobLog($runId, 'error', '...')`) that removes anything secret-looking first (passwords, tokens, keys - as `JobRun::clean()` does). On Docker, a volume maps to the folder; elsewhere a path setting (default: `logs/` in the install, protected as above).
- **The same look:** the viewer reads the file's lines into the same table style as the tabs - time, level, message - so nobody can tell file lines from database rows.
- **The viewer is its own page** (`reporting/logs/view.php?run=N`): search, a level filter (errors / warnings / all), **Follow live** (asks every 2 seconds for lines added since the last one - the browser's "tail -f"), **Download**. Opened in a new tab, the browser gives dragging, resizing and two runs side by side for free - no floating windows to build and keep working on a phone.
- **Rotation:** FreeITSM's own scheduler deletes logs older than N days and trims the folder to N MB, oldest first, so it works on every kind of install, not only where the OS has logrotate. **Both are settings on Reporting → Settings** (*Keep logs for N days*, *Stop at N MB*) - DECIDED 8 Dec 2026; default 30 days / 500 MB unless the requester's answer says otherwise.
- **Where the lines go - two ticks on Reporting → Settings** (DECIDED 8 Dec 2026): *Write log files* and *Also send to the server's output* (stdout/stderr, so `docker logs` and log collectors carry the same lines). Both may be on. The folder itself stays server-side only (see Decisions).
- **Who can read them:** the people who may see job health today (`jobHealthMayView()`).
- **First job on it:** the Intune syncs, then the others one by one.

## Ed's additions (8 December 2026) - proposal, not yet decided

1. **What gets logged, ticked per job or for all jobs** **(DECIDED 8 Dec 2026, see Decisions)** - failures, warnings, successes, information, detail. *Recommended:* one install-wide default on Reporting → Settings, and on each job (Edit) either *Use the default* or its own ticks. The categories follow ITIL 4's event types (*Monitoring and event management*: informational, warning, exception), plus success and a verbose *Detail* for troubleshooting. **Failures cannot be unticked** - a failure always reaches the log and the run's window (the "failures logged and surfaced" rule).
2. **Where the logs are saved, for all jobs or per job.** **DECIDED 8 Dec 2026: on the server only (option B), see Decisions.** *Recommended:* **one location for the install, not typed on a screen.** A folder path typed into a web page lets anyone with the permission make the web server write files anywhere it can - including into the web root, where they would be readable (the hole fixed in 6.2.0), or over other files. So: `logs/` inside the install (protected) by default; a different folder only from the server side (`FREEITSM_LOG_DIR`, e.g. a Docker volume), shown read-only on Settings; and a tick to **also write to stdout/stderr** for Docker log collectors. Per-job folders are made automatically (`<logs>/jobs/<job>/`), not chosen.
3. **A Log link on each Job history row** - opens that run's log in the viewer (search, level filter, Follow live). Already in Stage 2 above.
4. **Ask AI about a run** - a button on the run (row and window). *Recommended:* built tools-first ([How AI fits together](How-AI-Fits-Together)): a shared read tool `job_run` (the run, its sources, failed items and the log's errors first, then its last lines, capped) that Talk, MCP and the button all use; the button opens the assistant with that run loaded. Gated on *View background job health* AND the AI tools permission; install-wide, so not offered to company-limited keys; log text wrapped as untrusted (`aiUntrustedWrap`), because a log can quote an e-mail subject or a device name somebody else chose. Note: what is asked goes to the install's AI provider.
   **BUILT 9 December 2026** as recommended, with three changes found while building: (a) the button is **Ask** inside a **Problems** panel on the log viewer, not on the history row - the panel is useful with no AI at all (every distinct error, counted in code); (b) Ask AI has **its own AI settings**, *Reporting AI*, on Reporting → Settings (administrators), so its cost shows on its own and switching it on changes no other module; (c) on Talk and Warbot `job_run` is a **sensitive** tool - off until ticked on System → AI tools - rather than needing a second permission.
4b. **Ask AI reads the team's own Knowledge articles** (Ed, 9 December 2026: *"is it worth making it convenient for the admin to write up a knowledge article or series of articles so the ask ai assist on log files can also search those for guidance"*). **BUILT:** each error in Problems has **Write**, which opens a new Knowledge article already holding the error and an outline (what it means here, should we worry, what to do); Ask AI calls `search_knowledge` / `read_article` before answering and names the articles it used. The model knows LDAP errors in general - only an article knows *"this one every Sunday at 02:00 is the backup window"*.

## Questions

For the requester:

Asked 8 Dec 2026. Since then Ed decided (see Decisions) that 2 and 3 are **settings**, so the answers set the **defaults**, not the only behaviour; and that 1 stays one file per run.

1. Is one file per run (linked from the run's row) what you had in mind, or one rolling file per job? *(Decided: one file per run - the Log link and the live viewer need it; "Also send to the server's output" covers following a job's lines.)*
2. Retention: keep **30 days / 500 MB** by default, or something else? *(Now a setting - the answer sets its default.)*
3. On Docker, is a volume for `logs/` (say `/var/www/html/logs`) enough, or would you rather the logs only went to stdout/stderr and your own log collector? *(Now two ticks - the answer sets which are on by default.)*
4. Which jobs after Intune matter most to you? *(Build order.)*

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
| 8 Dec 2026 | **What is logged is ticked per job or for all jobs** (Failures, Warnings, Successes, Information, Detail): one default on Reporting → Settings, each job may use it or its own ticks. **Failures are always logged** - the box cannot be unticked | Ed |
| 8 Dec 2026 | **Retention is a setting** on Reporting → Settings: *Keep logs for N days* and *Stop at N MB* (oldest deleted first), default 30 days / 500 MB or the requester's answer. Teams differ on disk and audit needs, so there is no one right number | Ed |
| 8 Dec 2026 | **Where the lines go is two ticks** on Reporting → Settings: *Write log files* and *Also send to the server's output* (stdout/stderr for `docker logs`); both may be on. Defaults from the requester's answer | Ed |
| 8 Dec 2026 | **One file per run, not a setting.** The Log link on each Job history row and the live viewer read a run's own file; following a job's lines as they come is covered by *Also send to the server's output* | Ed |
| 8 Dec 2026 | **Stage 2 built** with the defaults (30 days / 500 MB, files on, output off) while the requester's answers are awaited; Ed's questions 5 and 6 taken as recommended: home Reporting -> Logs (viewer reporting/logs/view/), readable by whoever may see job health. Ask AI about a run is the next piece | Me |
| 9 Dec 2026 | **Ask AI about a run built tools-first**: the digest is worked out in code (exact counts, errors grouped by shape) and fenced as outsider text; the AI only explains it. A shared tool `job_run`, sensitive (off for Talk and Warbot until ticked); Ask AI's own door offers exactly `job_run`, `search_knowledge` and `read_article`; its own AI settings, *Reporting AI*, for administrators. Logged as no charge - Ed's idea, not the requester's | Ed / me |
| 9 Dec 2026 | **4b: Write a Knowledge article from an error**, and Ask AI searches Knowledge first. The draft reaches Knowledge through the browser (localStorage), never the URL, so log text stays out of addresses and server logs | Ed |
| 8 Dec 2026 | **Where logs are saved is set on the server only** (option B): `logs/` in the install by default; another folder only through server configuration (`FREEITSM_LOG_DIR`, e.g. a Docker volume); Reporting → Settings shows it read-only. Never typed on a screen - a typed path would let the web server write anywhere it can, including the web root | Ed |

## Related pages

- [Background jobs](Background-Jobs) · [Background jobs - Developer Guide](Background-Jobs-Developer-Guide) · [Background job health - design](Background-Job-Health-Design)
- [Assets](Assets) (Intune) · [Code traps](Code-Traps)
