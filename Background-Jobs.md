# ⏱️ Background jobs

**Reporting → System logs → Background jobs** shows every scheduled job FreeITSM relies on, whether each one is doing its work, and every run it has made. It answers one question that nothing else in FreeITSM could: *has anything quietly stopped?* From 4.8.0 it is also where you set **when** each job runs, for the built-in scheduler (§6).

**Where it is** *(6.3.0)*: **Reporting → Logs** shows a card per log; **Background jobs** opens full screen at `reporting/logs/jobs/`, with two tabs - **Health** (§1, every job and its health) and **Job history** (§3, every run; `reporting/logs/jobs/?tab=history`). The card itself says *All healthy* or *N need attention*. On **Health**, **Find a job** (beside Refresh) narrows the list as you type - by name, what the job affects, or its health (*overdue*, *failing*); it keeps what you typed through Refresh. **Back** returns to the Logs cards. How jobs are *started* - the scheduler and the switch for installs without one - is on **Reporting → Settings** (§6). Old links to `reporting/logs/?tab=jobs` still land here.

> **Why this exists.** A background job that stops does not announce itself. Nothing errors and nothing appears in a log - SLA warnings just stop arriving, webhooks sit in a queue, repeating tasks stop appearing. The first sign is usually somebody asking why. This page, a card on Watchtower and a notice on the System page make that visible, and a health address lets an outside monitoring tool raise the alarm on its own. Requested in [#182](https://github.com/edmozley/freeitsm/issues/182); the design is [Background job health - design](Background-Job-Health-Design).

- **Setting the jobs up** is a different page: [Scheduled tasks](Scheduled-Tasks) lists every job, what it needs and how to schedule it on Windows, Linux and Docker.
- **Developers**: [Background jobs - Developer Guide](Background-Jobs-Developer-Guide).

---

## 1. The health of every job

**At the top**, a box says whether the built-in scheduler is running:

| The box says | Means |
|---|---|
| **The built-in scheduler is running** (green) | One scheduled task, or the Docker container, starts every job below |
| **...last ran at ... and has stopped** (amber) | It was running and has not for a few minutes: check the scheduled task still runs every minute. The line to schedule is shown |
| **Each job below needs its own scheduled task** | No built-in scheduler yet: the line to schedule is shown, with the fallback switch below it ([Scheduled tasks](Scheduled-Tasks#no-scheduled-task-at-all)) |
| **This container runs the built-in scheduler itself, but it has not run** | Docker only: check `docker logs`, and that `FREEITSM_SCHEDULER` is not set to 0 |
| **No timezone is set for this container** | Docker only: daily times are in UTC until you set `TZ` |

The table below it lists the jobs, the ones that need attention first. Each shows what stops without it, its **health**, the last time its **schedule** ran it successfully, its last run of any kind, and how often it is expected to run.

| Health | Means | What to do |
|---|---|---|
| **Healthy** | Its schedule ran it successfully within its expected interval plus some slack | Nothing |
| **Overdue** | No scheduled run has succeeded for longer than that | Check the job is still scheduled - see [Scheduled tasks](Scheduled-Tasks) |
| **Failing** | Its most recent real run failed - the message says why | Read the message; the run history has the detail |
| **Partial** | Part of its work failed and has not succeeded since - one tracker connection, one directory, one server, one calendar. It is **named** | Fix that source; the job recovers when that source next works |
| **Stuck** | A run started longer ago than any normal run takes, and never finished | Look for a hung process; the next finished run records the stuck one as failed |
| **Unknown** | FreeITSM could not read something it needs to judge the job - whether it is needed, its settings, its run history or how its sources last ran. Usually the database being unavailable. Shown as a problem, and the strict health address answers 503, rather than assumed fine | Check the server's error log |
| **Never seen** | The job is needed here, but no scheduled run has ever been recorded | Set up the built-in scheduler (the box at the top shows the line), or schedule the job on its own |
| **Not needed** | The feature it serves is not in use on this install - no fixed-schedule repeats, no tracker connections, LMS reminders switched off | Nothing |
| **Not used here** | Somebody has said this install does not run it, on purpose | Nothing - who said so, and when, is shown |

**Worked out when you open the tab.** Nothing has to run for a job to turn overdue - time passing is enough. That is the point: a job that has stopped cannot tell you it has stopped.

**After upgrading**, every job you need shows *Never seen* until its schedule next runs it, because run history starts on the day this was added. A job you run every few minutes turns healthy within minutes; a daily one, by tomorrow.

---

> **Pushed sources** (#199): each Hyper-V connection is listed as **Hyper-V reports: <name>**. It has no command for FreeITSM to run - it is healthy while the collector's reports arrive within the connection's own interval and grace, and partial when the last report could not read everything. See [Hyper-V discovery](Hyper-V-Discovery#system--background-jobs). Since 5.4.0 an hourly job, **Hyper-V collector watch**, also tells the people who manage Hyper-V, in the bell, when one of these goes overdue - see [When the collector stops](Hyper-V-Discovery#when-the-collector-stops).

## 2. The rules, in plain words

Three rules decide health. They were agreed on the issue, and they are what make the page trustworthy rather than reassuring.

1. **Only the schedule proves the schedule.** Some jobs also run when somebody opens a page (Domains, LMS reminders, project alerts) or presses **Run now**. Those runs do the work, and they appear in the history - but they never keep a job healthy. A job whose cron entry has gone turns **overdue** however often somebody opens its page, and the tab says *"It has run since, but only by page load"*.
2. **Nothing but success clears a failure.** A run that did no work - turned away by its lock or minimum interval, switched off, or a dry run - is shown as **Skipped**, and never makes a failing job look healthy, however recent it is.
3. **A failing source stays failing until that source works.** If one of four directories fails, the job is **Partial** and names that directory until a run processes that directory successfully - not merely until some other run succeeds. Switching the source off, or deleting it, also clears it: it is no longer expected.

**A call turned away at the door** - the job's web address called with the wrong token - is not a run at all, because anyone can make one. The job shows *"Last call turned away: wrong token"* instead, which is the clue when a scheduler is still calling an old address after the token changed.

---

## 3. The run history

The **Job history** tab *(6.3.0; until then the bottom half of the page)* lists every run, newest first, filtered by job, outcome, what started it and period. Click a run to see its counts, its message and the result for each source it worked through.

| Started by | Means |
|---|---|
| **Schedule (command line)** | the built-in scheduler, or cron or Windows Task Scheduler running the script |
| **Schedule (web address)** | a scheduler or monitoring tool calling the job's token address |
| **Page load** | the job ran in passing when somebody opened its page, or the fallback started it from somebody's open page |
| **Run now** | somebody pressed Run now on this tab (§6a), or Sync now, or ran one directory by hand |

**Who started it** *(5.3.0)*: the run history, a job's *Last run* and a run's details name the analyst for Run now, and say **System** for a schedule, the fallback or a token address.

| Outcome | Means |
|---|---|
| **OK** | It worked. A run that found nothing to do is OK |
| **Partial** | Some sources worked and some did not |
| **Failed** | It did not do its work |
| **Skipped** | It did no work: another run of it was still going, its minimum interval turned it away, the feature is off, or it was a dry run |
| **Running** | It is running now |

**Kept for 13 months**, so a yearly audit can still read it - [repeating task evidence](Repeating-Task-Evidence) uses it to explain missing occurrences. Skipped runs, which can arrive every minute, are kept for 30 days.

### Failed items *(6.3.0)*

When a job works through many items and some of them fail, the run's window lists them under **Failed items** - the item, and the reason it failed. Before, the run said only *"82 failed"*.

![A run of the Intune software sync with its failed devices](images/background-jobs-failed-items.png)

- **Intune software sync** is the first job to have it: each device that could not be read in that run, with Microsoft Graph's answer (a missing permission, too many requests, a timeout). A batch that failed as a whole - the connection's secret expired, say - is one row with that reason, not a row for every device in it.
- Only failures from **that run** are listed; a device that failed yesterday and worked today is not.
- Up to 500 are shown; the heading gives the full count.
- **On the command line and in Docker** the job also prints the first 50 to its error output, one line each, so `docker logs` or the e-mail cron sends shows them without opening FreeITSM:

  ```
  intune_app_sync FAIL LAPTOP-022: Graph GET managedDevices/...: HTTP 429: Too many requests
  intune_app_sync: and 32 more - see Reporting -> Logs -> Background jobs, run #1100.
  ```

More jobs will follow. For everything a run did - not only what failed - open its log (next section).

### Job logs *(6.3.0)*

Every run of a background job writes its **own log**: when it started, each thing it worked through, every failure, and how it finished. Nothing has to be switched on - it starts with 6.3.0, for every job.

**Opening one.** On **Job history**, a run with a log has a **Log** icon at the end of its row; a run's window has a **Log** button. Either opens the log in a **new tab** - so two runs can sit side by side.

![Job history with the Log icon on each run](images/job-log-history.png)

![A run's log: an Intune software sync with two failed devices](images/job-log-viewer.png)

- **Find in the log** - a word or a device name; matches are marked.
- **All lines / Warnings and failures / Failures only.**
- **Follow** - new lines appear as the job writes them (every 2 seconds), like `tail -f`. A run that is still going opens following.
- **Download** - the file itself.

**The Intune syncs** write a line per device: each failure with Microsoft Graph's answer, each device that is no longer in Intune (a warning), and - at *Detail* - each device that worked.

**What is logged** - *Failures*, *Warnings*, *Successes*, *Information*, *Detail (every item)* - is ticked once for every job on **Reporting → Settings**, and any job can have its own ticks with **Edit** on its row in Health (*Use the default* or *Choose for this job*). **Failures are always logged**; the box cannot be unticked. *Detail* names every item - useful when chasing a problem, large on a big install.

![Choosing what one job logs](images/job-log-per-job.png)

**Where they go, and for how long** - on **Reporting → Settings → Job logs**:

![Reporting - Settings - Job logs](images/job-log-settings.png)

| Setting | Default | What it does |
|---|---|---|
| Write log files | On | One file per run on the server, read here. Off: runs have no Log. |
| Also send to the server's output | Off | The same lines to the job's output - `docker logs`, a cron mail, or the PHP error log for a job started from a page - for a log collector or `docker logs -f`. |
| Keep for (days) | 30 | Older logs are deleted. |
| Stop at (MB) | 500 | When the folder is bigger, the oldest go first. |

**The folder** is `logs/` inside FreeITSM (protected - never served over the web). To keep logs elsewhere - a Docker volume, another disk - set **`FREEITSM_LOG_DIR`** on the server; Settings then shows that folder. It is deliberately **not** something you type on a page: a folder typed into a web page would let the web server write anywhere it can.

Runs from before 6.3.0 have no log. Logs are readable by whoever can see background job health ([7. Who can see it](#7-who-can-see-it)).

**Messages never contain secrets.** A job's summary is written by the job, and anything that looks like a password, a token or a URL's query string is blanked before it is stored.

**A failure says where to look** *(6.4.0)*. When a job fails because of something outside FreeITSM - a calendar server, a webhook receiver, a mailbox, a directory, a tracker, a Proxmox or vCloud server, Tika - its log line names **which one**, **its address** and **where it is set**, not only the other system's words:

> Failed to connect to localhost port 8092 - calendar http://localhost:8092/dav.php/calendars/alex/work/ on the "Baikal" connection (CalDAV). Set on System -> Calendar sync (the connection); the calendar Alex Kim chose, under their Preferences -> My work calendar.

Every email a job could not send is in its log too (to whom, the subject and the mailbox's error), and every webhook try that failed (which workflow, the address, what the receiver answered, try 2 of 6). With *Detail* ticked, the items that worked are listed as well.

### Problems, and Ask AI about a run *(6.4.0)*

A log can be thousands of lines that say three things. **Problems**, at the top of a run's log, opens a panel beside it with what went wrong - counted from the log, with no AI:

![Problems beside a directory sync's log](images/job-log-problems.png)

- **Log lines, errors, warnings** - exact counts.
- **Sources that failed** - a directory, a server or a connection the job could not use, with the reason.
- **Failed items** - for the jobs that record them (the Intune syncs).
- **Distinct errors and warnings** - lines that differ only in a name, a number or an address count as **one** problem: four people "not found" is one error seen four times. Each shows how often and when (first and last), with one real example.
  - **Show** - the log filtered to that problem.
  - **Write** - a new **Knowledge** article, already holding the error's exact text and an outline: *What it means here*, *Should we worry?*, *What to do*. Fill it in with what your team knows - *"this one every Sunday at 02:00 is the backup window - ignore it"* - and save it.

**Ask** (under the list) sends a summary of the run to an AI, which answers in a few lines: what happened, what each problem probably means, what to do next, and whether it looks new (it can look at the run before). **It searches your Knowledge articles first** and names the ones it used, with a link - so an article written with **Write** is the answer next time. Type a question of your own, or leave the box empty.

![Ask: the answer, using a Knowledge article](images/job-log-ask.png)

![Write: a new article, already holding the error](images/job-log-write-article.png)

**The AI can be wrong.** It is told to keep what the log *shows* apart from what it *thinks*, and to say when it is guessing - check before acting.

**Setting it up.** Ask appears once an administrator sets up **Reporting AI** - provider, model and key - on **Reporting → Settings → Ask AI about a run**. It has its own key, so its cost shows on its own, and setting it up changes no other module's AI. Until then **Problems** still works.

| Setting | Default | What it does |
|---|---|---|
| Reporting AI (provider, model, key) | Not set up | The AI that Ask uses. Any provider FreeITSM supports, including a model server you run yourself. Administrators only - the key spends money. |

**What is sent** when somebody presses Ask - and nothing before: the run's outcome, its failed sources and items, its errors and warnings grouped, its last lines and the job's recent runs - **with links and email addresses taken out**, and marked to the AI as text from logs, never instructions. Passwords and tokens were already blanked when the lines were written.

**Talk and Warbot** can use the same summary - *background job runs* - once an administrator ticks it on **System → AI tools** (off by default, because logs name servers, accounts and devices). MCP keys get it as the `job_run` tool. Who may see it is unchanged: whoever may see background job health.

---

## 4. Being told

A page only helps somebody who looks at it. So while anything needs attention:

- **Watchtower** shows a **Background jobs** card above the others, naming each job and what it affects. It appears only while something is unhealthy, and only for people allowed to see job health.
- **The System page** shows an amber notice to administrators.

Both are worked out when the page is opened, so neither depends on any job running.

> **Why no email or bell notification?** Sending one would itself need a background job - the very thing that may have stopped. The reliable alarm is an outside monitor (below); Watchtower and the System notice cover people who are already in FreeITSM.

---

## 5. Outside monitoring - the health address

```
GET /api/v1/jobs/health
GET /api/v1/jobs/health?strict=1
```

Call it with an API key holding the **Background job health - read** permission (System → API). It returns every job's health, last scheduled success, last run and failing sources, and an overall `healthy` or `unhealthy`. It never runs a job and never returns passwords, tokens or command lines.

- **`?strict=1` answers HTTP 503 while any needed job is unhealthy**, and 200 otherwise - so a monitoring tool that only looks at the status code still raises the alarm.
- **If FreeITSM or its database is down, the address fails** - an error, never a cheerful "healthy" - which is itself the alarm.
- **Install-wide, so the key must be too.** Job health covers every company, so the key, and the analyst it acts as, must reach every company (or the analyst must be an administrator).

**Examples** - a check every five minutes from Uptime Kuma, Zabbix, Nagios or a plain script:

```bash
curl -fsS -H "Authorization: Bearer fitsm_..." "https://itsm.example.com/api/v1/jobs/health?strict=1" > /dev/null \
  || echo "FreeITSM background jobs need attention"
```

The full reference is on [REST API](REST-API).

---

## 6. When each job runs

**Edit** on a job (with the permission below) sets its schedule, which is also what its health expects - one setting, so the two can never disagree:

- **Every so many minutes** - leave it empty for the default from [Scheduled tasks](Scheduled-Tasks): the SLA check every 5 minutes, repeating tasks daily, and so on. The slack before it turns overdue grows with the interval.
- **Once a day, at a set time** - in the install's timezone, shown beside the time. A job has nobody signed in, so nobody's own timezone applies. Its health expects it once a day.
- **Off - not used here** - for a job this install deliberately does not run. The scheduler never starts it, its health is no longer checked, and the tab records who marked it and when, because it silences that job's alarm.

With the built-in scheduler, the **Expected** column also shows each job's schedule and its next start. Without it - each job on its own scheduled task - set this to match how often that task runs, or the job will show overdue between runs.

**The scheduler and the fallback switch are on Reporting → Settings** *(6.3.0)*: whether the built-in scheduler runs, the scheduled-task line to add when it does not, the Docker timezone note, and *Start due jobs while somebody has FreeITSM open*. **Health** keeps one line at the top - green while the scheduler runs, amber with a **Settings** link when it has stopped, never been set up, or the fallback is starting jobs instead - because a stopped scheduler is why every job turns overdue. ![Reporting - Settings, Background jobs](images/reporting-settings-jobs.png)

The fallback switch is off by default. See [Scheduled tasks](Scheduled-Tasks#no-scheduled-task-at-all) for what it does and does not do. **Hyper-V reports** keep the older form - an expected interval and *not used here* - because FreeITSM does not run them.

### 6a. Run now

*(5.3.0, [PR #345](https://github.com/edmozley/freeitsm/pull/345) by [vsc55](https://github.com/vsc55).)* **Run now**, beside **Edit** on each scheduled job, starts the job at once in the background, exactly as the built-in scheduler would - to check a fix, or to sync now rather than in six hours. Its schedule is left as it was.

- **It runs a job whose schedule is Off too** - pressing it asks for that one run. The schedule stays Off.
- **It says why instead** when the job is not needed here (what it works on is not set up, or its module is switched off), is running already, or the server does not let PHP start a process. The button is not shown for a job whose health is *Not needed*.
- **Every press is recorded.** A run it started appears in the history as **Run now** with the name of whoever pressed it; a refused press appears as a **Skipped** run by them, with the reason.
- **It does not prove the schedule works.** As rule 1 says, only scheduled runs keep a job healthy.
- Same permission as **Edit**: *Change what background jobs are expected to do*.

---

## 7. Who can see it

| Permission (System → Roles) | Lets someone | Notes |
|---|---|---|
| **View background job health** | Open the tab, see the Watchtower card | Also needs Reporting module access and access to **every company** - job messages name directories, servers and tracker connections that belong to all of them |
| **Change what background jobs are expected to do** | Set each job's schedule, mark jobs not used here, switch the fallback on or off | Sensitive: it can silence an alarm |

Administrators hold both. Nobody else sees the tab until a role grants it, so upgrading changes nothing for them.

---

## 8. Docker

From 4.8.0 the image runs the built-in scheduler itself, so the line at the top of **Health** should be green within a minute of the container starting. Set `TZ` for daily times in your own timezone. Before 4.8.0 the image ran no scheduler, and each job had to be scheduled from the host - see the Docker section of [Scheduled tasks](Scheduled-Tasks).

---

## Related pages

- [Scheduled tasks](Scheduled-Tasks) - setting each job up
- [Background jobs - Developer Guide](Background-Jobs-Developer-Guide)
- [Background job health - design (#182)](Background-Job-Health-Design)
- [Repeating task evidence](Repeating-Task-Evidence) - which reads this history
- [Reporting](Reporting) · [Watchtower](Watchtower) · [REST API](REST-API) · [Roles and permissions](Roles-and-Permissions)
