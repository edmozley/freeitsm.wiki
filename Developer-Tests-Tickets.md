# 🧪 Developer Tests — Tickets & tasks

Part of [Developer Tests](Developer-Tests). Ticket numbering, saved views, and
the task engine: priority, recurrence, the people on a task, and what goes into
a calendar.

| Test | Needs |
|---|---|
| [`ticket-entries.php`](#teststicket-entriesphp) | Database (ZZ analysts, roles, tickets, notes, messages, files, API keys, removed) + HTTP |
| [`major-incidents.php`](#testsmajor-incidentsphp) | Database (ZZ tickets, analysts, departments, major incidents, removed) + HTTP |
| [`major-incidents-signals.php`](#testsmajor-incidents-signalsphp) | Database (ZZ tickets, analysts, a CMDB object, Service Status incidents, major incidents and suggestions, removed; settings put back) + HTTP + the cron job |
| [`major-incidents-playbooks.php`](#testsmajor-incidents-playbooksphp) | Database (ZZ tickets, analysts, major incidents, a playbook, workflows, a Service Status incident, removed; the default playbook put back) + HTTP |
| [`major-incidents-review.php`](#testsmajor-incidents-reviewphp) | Database (ZZ tickets, analysts, major incidents, reviews, a task, a problem, removed; settings put back) + HTTP |
| [`major-incidents-comms.php`](#testsmajor-incidents-commsphp) | Database (ZZ tickets, analysts, major incidents, a Service Status incident, a War Room channel, removed; settings put back) + HTTP + the cron job |
| [`major-incidents-ai-tools.php`](#testsmajor-incidents-ai-toolsphp) | Database (rolled back) |
| [`report-packs-major-incidents.php`](#testsreport-packs-major-incidentsphp) | Database (rolled back) |
| [`api-major-incidents.php`](#testsapi-major-incidentsphp) | Database (ZZ keys, tickets, major incidents, removed) + HTTP |
| [`webchat-formatting.php`](#testswebchat-formattingphp) | HTTP + Chrome (a one-off page, removed) |
| [`webchat-article-images.php`](#testswebchat-article-imagesphp) | Database (ZZ605P articles, pictures, widget and chats, removed) + HTTP + the mock AI server |
| [`ai-transparency.php`](#testsai-transparencyphp) | Database (ZZAIT widgets and chats, the setting put back) + HTTP + Chrome (a one-off page, removed) |
| [`webchat-end-chat.php`](#testswebchat-end-chatphp) | Database (ZZ605 widget, chats and tickets, removed) + HTTP + the mock AI server |
| [`ticket-numbering.php`](#teststicket-numberingphp) | Database |
| [`new-ticket-pictures.php`](#testsnew-ticket-picturesphp) | Database (ZZ tickets, files removed) + HTTP |
| [`ticket-close-button.php`](#teststicket-close-buttonphp) | Database (setting and a ZZ status, put back) + Files |
| [`ticket-reply-drafts.php`](#teststicket-reply-draftsphp) | Files + Database (ZZ rows, removed) |
| [`problem-resolved-tickets.php`](#testsproblem-resolved-ticketsphp) | Database (rolled back) |
| [`problems-table-and-report-packs.php`](#testsproblems-table-and-report-packsphp) | Database (rolled back) + HTTP |
| [`form-request-links.php`](#testsform-request-linksphp) | Database (ZZ426, removed) |
| [`mailbox-department.php`](#testsmailbox-departmentphp) | Database + HTTP |
| [`ticket-merge-undo.php`](#teststicket-merge-undophp) | Database |
| [`table-views.php`](#teststable-viewsphp) | Database |
| [`team-counts-no-departments.php`](#teststeam-counts-no-departmentsphp) | Database |
| [`analyst-folders-by-company.php`](#testsanalyst-folders-by-companyphp) | Database, two or more companies |
| [`tasks-priority.php`](#teststasks-priorityphp) | Nothing |
| [`task-recurrence-dates.php`](#teststask-recurrence-datesphp) | Nothing |
| [`task-recurrence-spawn.php`](#teststask-recurrence-spawnphp) | Database |
| [`task-collaborators/run.php`](#teststask-collaboratorsrunphp) | Database |
| [`calendar-sync-tasks.php`](#testscalendar-sync-tasksphp) | Database |
| [`task-evidence.php`](#teststask-evidencephp) | Database (ZZ-EV series, removed) |
| [`live-pulse.php`](#testslive-pulsephp) | A disposable install: signatures through the service, then the real endpoint (forged session); a ZZ analyst, task, note, history row and notification, removed; the ticket's updated time put back |
| [`ticket-forms.php`](#teststicket-formsphp) | A disposable install: the service, the browser endpoint (forged session), the case report and the REST API (real keys); ZZ form, analyst, keys and history rows removed |
| [`ticket-watchers.php`](#teststicket-watchersphp) | A disposable install: service, notifications, the browser endpoint (forged sessions) and the REST API (real keys); ZZ analysts, keys, watches and notifications removed |
| [`checklists-api.php`](#testschecklists-apiphp) | A disposable install, through `/api/v1` with real keys (ZZ analyst, keys, template, task and notes, removed) |
| [`ticket-checklists.php`](#teststicket-checklistsphp) | A disposable install, through its real endpoint (a ZZ analyst, template and notes, removed) |
| [`task-read-only.php`](#teststask-read-onlyphp) | Database (a Read only grant, removed) |
| [`task-forms.php`](#teststask-formsphp) | Database (ZZ-TF form and tasks, removed) |
| [`task-evidence-atomic.php`](Repeating-Task-Evidence-Developer-Guide#8-tests) | Database (ZZ-ATOM tasks; a temporary trigger with a base URL, dropped) |
| [`case-report.php`](Case-Report-Developer-Guide#7--the-test) | Database (ZZ ticket, task and analyst, in a rolled-back transaction) |
| [The workspace and table suites](#the-ticket-workspace-and-ticket-table-suites-211-213) (nine files) | Nothing / Chrome / a **disposable** install - see the section |
| [`ticket-type-rules.php`](#teststicket-type-rulesphp) | Database (ZZ230 types, rules, tickets and a second company, removed) |
| [`ticket-reply-to.php`](#teststicket-reply-tophp) | Chrome or Edge, no database |
| [`ticket-known-error-workaround.php`](#teststicket-known-error-workaroundphp) | Chrome or Edge, no database |
| [`ticket-outbound-subject.php`](#teststicket-outbound-subjectphp) | Nothing |
| [`email-thread-replies.php`](#testsemail-thread-repliesphp) | Nothing; the database for the match and importer checks (a ZZ mailbox and emails, removed) |
| [`task-drag-notifies.php`](#teststask-drag-notifiesphp) | A running install over HTTP (tagged rows, removed) |
| [`emails-lookup-indexes.php`](#testsemails-lookup-indexesphp) | Nothing; the database for the EXPLAIN checks |
| [`test_email_thread.php`](#teststest_email_threadphp) | ⚠️ Not a test — see below |

---

## `tests/new-ticket-pictures.php`

**After 7.1.0, [#595](https://github.com/edmozley/freeitsm/issues/595).** Pictures pasted into the New ticket description ([developer guide](New-Ticket-View-Developer-Guide)): a pasted picture is stored as an inline attachment of the first email and the body points at it through get_attachment.php; no `data:` image, remote picture or script survives; formatting is kept; a token typed into the text stays text; the preview is the words; bytes that are not a picture, and the 21st picture, are counted as skipped while the ticket still stands; plain text without the editor is unchanged; and the endpoint stores `body_html` with its picture. 19 checks. Creates real tickets (the ticket.created events fire) with a ZZ requester at example.invalid, and removes tickets, emails, pictures (rows and files) and the requester in `finally`. **Control:** on the code before #595 `description_html` is ignored, so every picture check fails.

```
FREEITSM_TEST_DATABASE=<test db> FREEITSM_TEST_URL=<test install> php tests/new-ticket-pictures.php
```

## `tests/ticket-close-button.php`

**After 7.1.0, [#596](https://github.com/edmozley/freeitsm/issues/596).** The Close button ([developer guide](Mandatory-Fields-Developer-Guide#5a-the-close-button-596)): never saved or Off = no button; a closed status, and an open one (Resolved first), are both allowed; a switched-off, missing or non-numeric status turns the button off. Then the wiring: the manifest guards the key, the General tab loads and saves it, the page hands it to the script, the toolbar draws the button, it closes through `assignStatus()` and a mandatory field is saved through its panel control's own save. 13 checks; the setting and the ZZ status are put back in `finally`. The screen was checked separately (a mandatory Origin asked for, saved, the ticket closed, the button gone).

```
FREEITSM_TEST_DATABASE=<test db> php tests/ticket-close-button.php
```

## `tests/ticket-reply-drafts.php`

### What it tests

Reply and forward drafts ([#563](https://github.com/edmozley/freeitsm/issues/563)), 18 checks:

- **files:** the endpoint keys on the session's analyst, checks ticket access and the Tickets module; `send_email.php` deletes the draft **after** `saveSentEmail()`; closing the window keeps the draft before the editor is cleared; only `input paste ExecCommand` mark the reply dirty;
- **service:** kept and read back; saving again keeps one row; **another analyst never sees it**; reply and forward are separate; deleting one leaves the other; another analyst's delete touches nothing; a body over 4 MB is refused, not cut off; an unknown mode is refused; discard deletes it;
- **setting:** never saved = on, saved `0` = off (the original value is put back).

Any real drafts the two analysts have on the test ticket are kept and put back.

### Run it

From the **test install** - it reads `config.php`:

```
cd ../freeitsm-prtest && php tests/ticket-reply-drafts.php
```

See [Reply drafts - Developer Guide](Reply-Drafts-Developer-Guide).

## `tests/ticket-numbering.php`

### What it tests

The assertions that matter are **not** *"it makes a number"*. They are:

1. **A number is never issued twice** — including one a renumbered ticket used to
   have, because a reply quoting it must not land on a stranger's ticket.
2. **An old number keeps resolving forever**, because the emails quoting it live
   in customers' inboxes and nobody can recall them.
3. **The reference parser recognises any format**, because an install can change
   its format and every number it ever issued has to go on working.
4. **The padding is a minimum, never a limit.**

### How it works

Creates only `ZZNUM`-prefixed rows and sweeps them before *and* after. It
exercises the renumber path deliberately, because that is where a number can be
freed and handed out again.

### Run it

```
php tests/ticket-numbering.php
```

### If it fails

**A reissued number is the serious one.** It routes a customer's reply onto
somebody else's ticket, which is a data leak dressed as a filing error. Treat any
red here as blocking a release.

---

## `tests/table-views.php`

### What it tests

Saved table views — specifically the **visibility rules**. There are three
answers (mine, my team's, everyone's) and a fourth that must never happen:
somebody else's private view.

Each is checked **from the side that must be refused** as well as the side that
must work, using a `refuses()` helper that asserts the call throws.

### Run it

```
php tests/table-views.php
```

Creates `ZZTV`-named rows and removes them, including on failure.

### If it fails

A `refuses()` assertion going red means one analyst can load another's private
view — including its filters, which can describe data they cannot otherwise see.

---

## `tests/team-counts-no-departments.php`

### What it tests

The ticket folder numbers for an analyst who is in a team. Someone in a team gets folders and counts for that team's departments, **plus every ticket with no department**. Until 3.7.0 a team linked to **no** department set every count to 0 instead — the bug in [A team with no departments showed 0 tickets](Team-With-No-Departments-Showed-Zero-Tickets).

1. **A team with no departments** — All Tickets equals the number of tickets with no department, the status folders are counted, there are no department folders, and the analyst's own folder is unchanged.
2. **A team with one department** — All Tickets is that department plus the no-department tickets, and the departments the team is **deliberately not linked to stay out**. This half guards the other direction: a fix for (1) that simply stopped filtering would pass (1) and fail here.

Two positive controls stop it passing vacuously: there must be tickets with no department, and tickets in a department the team is not linked to.

### How it works

It drives the **real endpoint**, `api/tickets/get_ticket_counts.php`, in-process, as an active analyst who is in no team. The endpoint opens its own database connection, so a rolled-back transaction would be invisible to it — instead the test writes **one throwaway team** (`ZZ test team counts`) and its links, deletes them by id in a `finally`, and then checks they are gone. It writes nothing else.

`COUNTS_ENDPOINT=<path>` points it at another copy of the endpoint. That is how the control was run: against the 3.6.1 code it fails exactly the two "no departments" counting checks and passes the rest.

### Run it

```
php tests/team-counts-no-departments.php
```

### If it fails

A red **"no departments"** check means somebody has short-circuited an empty department list to 0 again — look for the `TRAP:` line in `get_ticket_counts.php`. A red **"one department"** check is the more serious one: team members are seeing tickets in departments their team is not linked to.

---

## `tests/analyst-folders-by-company.php`

### What it tests

Which analysts get a folder in the inbox's Analyst grouping on a multi-company install ([#176](https://github.com/edmozley/freeitsm/issues/176)). Until 3.7.0 it was every active analyst, so one client's analysts saw another client's by name. The rule now: an analyst gets a folder if they can access the company being viewed (with **All companies**, any company the viewer can access), or they are the viewer, or they hold tickets in scope.

1. Viewing the company the analyst can access - they get a folder.
2. Viewing a company they cannot access - **no folder**, while the viewer keeps their own.
3. **All companies** - they get a folder, because they share a company with the viewer.
4. Nobody who **can** access the company lost their folder - checked against every real analyst, so a fix that hid too much fails here.

### How it works

Drives the real `api/tickets/get_ticket_counts.php` in-process. The analyst under test is a throwaway (`zz-test-folders`) who can access exactly one company, with an unusable password hash so nobody can sign in as it; it is deleted by id in a `finally` and checked gone. Skips on a single-company install, where the list is deliberately unchanged. **Control:** against the code before #176 it fails check 2 and passes the rest.

**Not covered:** the "holds tickets in scope" exception (it would mean assigning a real ticket to the throwaway analyst).

### Run it

```
php tests/analyst-folders-by-company.php
```

### If it fails

Check 2 red means analysts' names are shown to other companies again. Check 4 red means analysts who should be there have vanished - usually a copy of the company-access rule that has drifted from `getAccessibleTenantIds()` (there is a `TRAP:` line about exactly that).

---

## `tests/tasks-priority.php`

### What it tests

This is a **scan, not a behaviour test**, and deliberately so.

The bug it guards is not a wrong output — it is a renderer deriving a colour from
a priority's **display name**. That produced `class="priority-dot hoch"` on a
German install, matched none of the four hardcoded English rules, and drew a
**transparent circle**: no error, no fallback, nothing on screen to suggest a
setting had not applied.

A behaviour test proves the renderer that exists *today* is right. It cannot stop
the **fifth** renderer, written next year, from reaching for the name again
because that is what its neighbours used to do. This is the same shape as the bug
where every ticket intake path resolved its status by the word "Open", and the
Watchtower counters before that. Three times, so the invariant gets a test rather
than a comment:

1. **No** stylesheet carries a per-priority-name rule.
2. **No** renderer interpolates a priority into a class attribute.
3. Every place that draws a priority goes through `TasksPriority`.
4. `TasksPriority` validates the colour and escapes the name — both are
   admin-editable free text, and the name is stored exactly as typed.

### Run it

```
php tests/tasks-priority.php
```

48 assertions. No database, no network, writes nothing.

### If it fails

Someone has added a renderer that builds a class from a priority name, or a
stylesheet rule keyed to one. Route it through `TasksPriority` instead. The test
names the file.

---

## `tests/task-recurrence-dates.php`

### What it tests

The recurrence **date engine**. Pure date arithmetic, no database — which is
precisely why it is worth testing hard: every interesting bug in a recurrence
feature is a calendar edge case, and **none of them show up in a demo where
everything falls on the 15th of a 31-day month**.

The cases are the ones that break naive implementations:

- the 31st in a 30-day month, and in February
- "the last day of the month" across month lengths **and a leap year**
- "the 5th Tuesday" of a month that has only four
- "every 2 weeks on Mon and Thu" not collapsing into every week
- 29 February under a yearly rule

### Run it

```
php tests/task-recurrence-dates.php
```

60 assertions, nothing required. Each line prints the date it produced, so a
failure shows you the arithmetic rather than just a label.

### If it fails

The output gives `got` and `wanted` as real dates. Work out which rule the case
belongs to before changing anything — these cases interact, and "fixing" the 31st
commonly breaks the last-day-of-month rule.

---

## `tests/task-recurrence-spawn.php`

### What it tests

The other half of recurrence: that **completing** a task actually produces the
next one, carries across what the rule says to carry and nothing it should not,
and fires from **both** ways a task can be completed.

🔑 **That last one is the point.** `TasksService::moveTask` — dragging a card into
a closed column — is documented *"No workflow event"* and dispatches nothing. A
hook placed only on `saveTask` would give you a task that repeats when you tick it
and silently does not when you drag it. **Dragging is the commoner action.**

### Run it

```
php tests/task-recurrence-spawn.php
```

`ZZREC`-prefixed, cleaned up including on failure.

### If it fails

If only the drag path is red, the hook has been attached to one completion route
again. Both routes must spawn.

---

## `tests/task-collaborators/run.php`

### What it tests

The other people on a task — the "Involved" list.

🔴 **The first suite is the one that matters.** A task you are on that fails to
appear in **one** list is indistinguishable, to the person looking, from your
never having been added to it — and there are four separate places that can hide
it. A single assertion against `api/tasks/list.php` would pass while the REST API
still hid the task, so **every surface is asserted separately**.

⚠️ Every *"it works"* assertion is paired with a control proving the check can
actually fail. A filter test that passes because the query returns everything is
not evidence of anything.

### Run it

```
php tests/task-collaborators/run.php
```

Writes one task and two throwaway analysts, all removed in the teardown.

### If it fails

The label names the surface. Fix it there, then ask whether the other three
share a helper that should have been used.

---

## `tests/calendar-sync-tasks.php`

### What it tests

Tasks in a calendar — **the decisions, not the network**.

🔑 **Nothing here talks to Microsoft.** What is worth testing is what the code
*decides*: which of a task's two dates belongs in whose calendar, what an event
looks like once built, and what happens at the edges. The provider is a network
call and belongs behind a live run, not a unit test.

### Run it

```
php tests/calendar-sync-tasks.php
```

`ZZCAL`-named rows, removed including on failure.

### If it fails

Read it as "we would now put the wrong thing in somebody's calendar". Since the
network half is deliberately untested here, a green run does **not** mean sync
works end to end — that still needs a live run against a real account.

---

## `tests/task-forms.php`

### What it tests

Forms on tasks (#190): a ZZ-TF form on ZZ tasks. The requirement uses the form's newest version; the one completion gate blocks, warns or ignores it; the shared draft's **revision** turns a stale save into a conflict naming who saved; a stale **submit** is a conflict that leaves no submission behind; Forms validation still refuses a missing answer; a retry with the same client reference returns the same submission; a correction supersedes; the evidence cannot be deleted from Forms (with an ordinary submission as the control); the repeat copies the requirement unanswered; the #181 snapshot and evidence report carry the answers - and not to a viewer without Forms or the permission; company scope hides them from another company.

### Run it

```
php tests/task-forms.php http://localhost/freeitsm-app
```

With a base URL it also drives `api/tasks/forms.php`, the conflict over HTTP and the form answers CSV. It deletes what it made with SQL, because `deleteSubmission()` and `deleteForm()` now refuse task evidence. Details: [Forms on tasks - Developer Guide](Task-Forms-Developer-Guide#13-tests).

---

## `tests/task-evidence.php`

### What it tests

Repeating task evidence (#181), end to end: a ZZ-EV fixed-schedule series with one occurrence of every outcome - on time; Dr4inder's *due the 1st, moved to the 8th, done the 7th* (**on time after rescheduling**, not on time); a due date moved after completion (flagged, never re-judged); late; skipped with a reason; removed with a failed checklist step that survives in the report; overdue; a month never created (**missing**, explained as *run history not available* - never "did not run"). It asserts the report creates nothing, that the delete setting refuses, and on an after-completion series that completing makes **one** successor, reopening and completing again makes no second, and a successor that was expected and never appeared is missing and names the completion that made it due.

### Run it

```
php tests/task-evidence.php http://localhost/freeitsm-app
```

With a base URL it also drives the board's drag (`api/tasks/reorder.php`) over HTTP and checks it now makes the next occurrence - it never did before #181.

### If it fails

Read it as "the evidence report would tell an auditor something untrue". **It deletes its history rows too** - they have no foreign keys and would otherwise appear in Tasks → Evidence as a real series. See [Repeating task evidence - Developer Guide](Repeating-Task-Evidence-Developer-Guide).

---

## `tests/task-read-only.php`

### What it tests

Read only access to Tasks (#181 Part G): a restricted analyst given Tasks at the Read only level can read a task and its history, and every write - create, edit, move, comment, delete, skip - is refused by the service and, with a base URL, by the endpoints, including the board's drag. The board marks itself read only. Positive controls: an administrator is full and can create.

### Run it

```
php tests/task-read-only.php http://localhost/freeitsm-app
```

---

## The ticket workspace and ticket table suites (#211-#213)

Contributed by @Dr4inder with the [ticket workspace](Ticket-Workspace) and the [ticket table](Ticket-Table). Each guide's testing section says what every check covers: [workspace](Ticket-Workspace-Developer-Guide#9-testing), [table](Ticket-Table-Developer-Guide#8-testing), [task editor](Tasks-on-Tickets-Developer-Guide#10-the-task-editor-inside-a-tickets-workspace-pr-212).

| Test | Needs | Checks |
|---|---|---|
| `ticket-workspace-settings.php` | Nothing | 20 |
| `task-embed-bridge.php` | Chrome | 11 |
| `task-side-panel.php` | Nothing ([#556](Task-Work-In-Place-Developer-Guide#tests) - the shared side panel's wiring, in CI) | 22 |
| `data-table-server.php` | Chrome | 9 |
| `data-table-row-open.php` | Chrome | 10 |
| `ticket-workspace.php` | Chrome | 53 |
| `links-strip.php` | Chrome | 19 |
| `ticket-workspace-actions.php` | Chrome | 27 |
| `ticket-workspace-api.php` | Disposable install | 24 |
| `task-embedded-workspace.php` | Disposable install | 13 |
| `ticket-workspace-table.php` | Disposable install | 24 |
| `ticket-workspace-live.php`, `ticket-task-live.php`, `ticket-table-live.php` | Disposable install + Chrome | 16, 20, 12 |

*`ticket-workspace-live.php` failed "native internal note saves" from before 4.12.0 until 5.1.0 (#2824): it set the note box's `.value`, but `#noteText` has been an editable area since pictures in notes (GH #224), so the note was empty and refused. It now sets `textContent`. Notes themselves were never broken - when a browser test fails on typing, check the element is still a form field before suspecting the feature.*

### Run it

```
php tests/ticket-workspace-settings.php
FREEITSM_TEST_URL=http://localhost/freeitsm-prtest FREEITSM_TEST_DATABASE=freeitsm_prtest php tests/ticket-workspace-api.php
```

The install suites create companies, analysts, tickets and tasks (`ZZ` names) and delete them by id in `finally`. They refuse to run unless `FREEITSM_TEST_URL` is on `localhost` **and** `FREEITSM_TEST_DATABASE` names the database that install actually uses - so they cannot be pointed at the wrong one by accident. **Do not point them at an install with real data.** A disposable one: `git worktree add ../freeitsm-prtest`, a `config.php` there that loads its own `db_config.php`, and a new database loaded from `database/freeitsm.sql`. Chrome is found automatically, or set `CHROME_BIN`.

### If it fails

- *"currentEmail is not defined"*, *"TicketWorkspace is not defined"* on every live check: the page never loaded - usually the login failed. Check `FREEITSM_TEST_URL` opens the login page.
- The live suites passed on the review's install at a subfolder (`/freeitsm-prtest/`) only after their web-root URLs were fixed; a new check must not assume the web root either.

---

## `tests/test_email_thread.php` — deleted in 2.3.1

⚠️ **It was never a test.** It was a leftover scratch page: it rendered the email
thread of **ticket #45**, hardcoded, as an HTML page, with no assertions and no
pass/fail count. It was written to look at thread formatting.

It also had **no authentication check of any kind** — it called `session_start()`
and then printed that ticket's `from_address` and `body_content` to whoever asked.
Until `tests/` was closed off it was fetchable over HTTP by anyone who knew the
path. See [Test suite exposure](Developer-Tests-Web-Exposure).

It is recorded here so nobody goes looking for it, and so nobody mistakes its
former existence for coverage of email threading. **There is none** — email
threading has no automated test.

---

## `tests/ticket-type-rules.php`

**4.8.0, [#230](https://github.com/edmozley/freeitsm/issues/230).** The type a new ticket gets when nobody chose one. 33 checks.

- **Part 1 (no database):** what a rule's criteria keep - unknown channels and keys dropped, ids cleaned, words lower-cased once each, a domain typed with `@` or a trailing dot cleaned - and when they match: every part filled in, any of several ticks, an unknown fact (no department yet) not matching, subject words in any case, a domain and its subdomains but not a look-alike.
- **Part 2 (one company):** the first matching rule decides, the next when it does not match; a rule that is off or names a retired type is passed over; the default; a ticket made through the real `TicketsService::createTicket()` gets the rule's type and its history names the rule; a type the caller chose always wins; an API ticket counts as REST API; Workflow's `set_ticket_type` changes a type and refuses one the company cannot use.
- **Part 3 (two companies, in a child process - the company count is cached per process):** a company's own rules before the shared ones; a shared rule naming a type the company hid is passed over for it; another company's type is never given; a triage ticket only gets shared types; a company's own default, "none", and the shared one.

Needs a **single-company** test database; it makes the second company itself and removes it, with every ZZ230 type, rule, ticket and setting, in `finally`.

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/ticket-type-rules.php
```

See [A type for every new ticket - Developer Guide](Ticket-Types-For-New-Tickets-Developer-Guide).

---

## `tests/ticket-reply-to.php`

### What it tests

Tickets -> Settings -> General -> **Reply goes to** ([#120](https://github.com/edmozley/freeitsm/issues/120)). In PHP: the setting belongs to the General tab, only `message` and `requester` exist, the save endpoint validates it, and the inbox is told the choice. In headless Chrome, the shipped `replyAddress()` and `correspondentAddress()` from `assets/js/inbox.js`: with requester A and B's message open, *Message* answers B and *Requester* answers A; an unknown or missing setting behaves as *Message*; our own outbound message answers the requester in both; a requester with no address falls back to the message's person; a message sent only to an analyst still answers the requester (#244).

Run: `php tests/ticket-reply-to.php` - 12 checks, no database.

---

## `tests/ticket-known-error-workaround.php`

### What it tests

A linked known error's workaround above the conversation (PR [#515](https://github.com/edmozley/freeitsm/pull/515); [user page](Problem-Management#the-workaround-on-the-ticket-pr-515), [developer guide](Inbox-JS-Developer-Guide#the-known-error-banner-pr-515)). Headless Chrome draws a ticket through the real `displayEmail()` in `assets/js/inbox.js` with the real CSS (`tests/support/ticket-workspace-page.php`), with three linked problems: a known error with a workaround, a problem that is not a known error, and a known error whose workaround is blank. Only the first may get a banner. The checks: exactly one banner in the reading pane; it names `PRB-00003` and the problem's title; the workaround is there as text (a `<b>` in it stays literal); `white-space: pre-wrap` keeps its line breaks; **Open problem** links to `problem-management/index.php?id=3`; nothing from the other two problems shows; the banner comes before `#threadContainer`; it has a background (the warning colours); the banner is there in the workspace too; and none at all with `TICKETS_MODULE_ON = {problems: false}`.

Run: `php tests/ticket-known-error-workaround.php` - 10 checks, no database. Control: without `buildKnownErrorBanners()` in `inbox.js` the banner checks fail.

---

## `tests/ticket-outbound-subject.php`

### What it tests

`ticketOutboundSubject()` in `includes/email_threading.php` - the subject a reply or forward goes out with ([#306](https://github.com/edmozley/freeitsm/issues/306); [developer guide](Reply-Subject-Developer-Guide)). The provider's number is kept; a removed reference is put back; the reference is found whatever its case and spacing; another ticket's reference is swapped for this one; line breaks cannot reach the header; an empty subject becomes just the reference; a long subject fits 255 characters with the reference whole; multi-byte words are cut on a character.

PR [#518](https://github.com/edmozley/freeitsm/pull/518) added two cases for a long subject that **already carries** the reference: with it at the end, the result fits 255 characters and still ends with `[SDREF:...]` (this one fails on the old code, which cut at 255 and could slice the reference off); with it at the start, the result fits and carries the reference exactly once.

Run: `php tests/ticket-outbound-subject.php` - 10 checks, no database.

---

## `tests/email-thread-replies.php`

### What it tests

Tickets -> Settings -> General -> **A reply without a ticket number** ([#120](https://github.com/edmozley/freeitsm/issues/120); [developer guide](Tickets-Settings-Developer-Guide#a-reply-without-a-ticket-number-ticket_thread_replies-120)).

Without a database (6 checks): the Basic IMAP thread key - References root, then In-Reply-To, then the message's own Message-ID, none -> no key - and `imapReplyHeaders()` reading folded header lines under a lower-case FETCH key.

With `FREEITSM_TEST_DATABASE` (9 more): `emailThreadTicket()` finds a conversation's ticket, **not** from another mailbox, nothing for an unknown conversation, a Basic IMAP original stored before thread keys (by Message-ID, and by In-Reply-To), and a merged ticket's survivor. Then the **real** `saveEmailToDatabase()`, lifted out of the endpoint by token as `mailbox-check-overlap.php` does, with the setting on: a Graph-shaped reply with no `[SDREF]` joins the existing ticket, is stored with its thread key and as a reply (`is_initial = 0`).

```
php tests/email-thread-replies.php
FREEITSM_TEST_DATABASE=<the throwaway db> php tests/email-thread-replies.php
```

15 checks. Needs Database Verify run first (it says so if `emails.thread_key` is missing). It adds a ZZ mailbox pair and ZZ emails and joins two existing tickets, and removes the mailboxes, their emails, their `email_import` log rows and the setting in `finally` - by mailbox, so a row the importer saved before a failure goes too. No ticket is created.

---

## `tests/task-drag-notifies.php`

### What it tests

That moving a task to another status by dragging it on the board tells the people on it ([#266](Issue-266-Dragging-A-Task-Told-Nobody)). Two synthetic analysts sign in for real; one drags the other's task through the real `api/tasks/reorder.php`. Checks: both the drag and the REST move call `announceStatusMove()`; To Do -> In Progress notifies the owner; a reorder within the column notifies nobody; -> Done notifies again; the person who dragged it is not notified about their own move.

```
FREEITSM_TEST_URL=http://localhost/<install> FREEITSM_TEST_DATABASE=<its db> php tests/task-drag-notifies.php
```

7 checks. Control: the old `reorder.php` fails 4. Everything it makes is tagged `zz-drag-...` and removed in `finally`.

---

## `tests/emails-lookup-indexes.php`

### What it tests

That the two lookups every install makes on `emails` all day are indexed ([#280](Issue-280-Email-Lookups-Scanned-The-Whole-Table)): the duplicate check by `exchange_message_id` and the conversation by `ticket_id`. Statically, that both indexes are in `freeitsm.sql` and in Database Verify's list; with `FREEITSM_TEST_DATABASE` set to the database `config.php` uses, that `EXPLAIN` shows MySQL using them rather than scanning (run Database Verify first).

```
php tests/emails-lookup-indexes.php                                   # 4 static checks
FREEITSM_TEST_DATABASE=<its db> php tests/emails-lookup-indexes.php   # 6
```

---

## `tests/ticket-checklists.php`

Ticket checklists on the shared engine ([#271](https://github.com/edmozley/freeitsm/issues/271)), through the real `api/tickets/ticket_checklists.php` as a ZZ analyst with a forged session: attaching copies steps in order with their description and result mode and records who attached it; the server refuses a required value left empty and a result step being just ticked; an unanswered mandatory result step is outstanding at closure; Fail needs a note, ticks the step and does **not** hold up closing; a plain step refuses a result and an unknown result is refused; Clear removes the result; Not applicable needs no note; each change writes its note on the ticket naming the analyst (and a refused tick writes none - the control). At service level, a workflow skips a template already attached, attaches naming no analyst, and its tick is noted as System.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/ticket-checklists.php
```

26 checks. Runs Database Verify first. Everything it makes - template, checklists, notes, the analyst and their session file - is removed in `finally`.

---

## `tests/checklists-api.php`

The REST API's checklists ([#273](https://github.com/edmozley/freeitsm/issues/273)) through the real front controller with three real keys (read + update, read only, none): both `GET`s answer and in **exactly the same shape**; steps say what they ask for, with the prompt, description and closure; a key without the resource is 403 and a read-only key cannot write; a step addressed through another ticket - or a ticket's step through a task - is 404; a missing value, both `completed` and `result`, a non-boolean `completed` and a fail without a note are 422; answers come back as the step; the ticket's note is the key's analyst's and ends *(via the API)*, and the task step history records `via: api`; the task's `template_version` is its real value, not null (changelog #2800 - it was never selected); with checklists on tasks off, `GET` is empty and `PATCH` is `422 disabled`.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/checklists-api.php
```

21 checks. Runs Database Verify first; puts the tasks-checklists setting back.

---

## `tests/live-pulse.php`

Live updates ([#267](https://github.com/edmozley/freeitsm/issues/267)). Two looks in a row agree; every topic answers a hash. A ticket's updated time moves the list and that ticket but not the board; a note moves both; a history row moves the ticket; binning and restoring with no history row (the REST API path) moves the list and back. A new task moves the board, a comment moves the open task, deleting it moves the board and the task answers null. A notification moves the bell. Nonexistent ticket and task are null, unknown topics are dropped, at most 12 topics a request; the heartbeat preference is 15 by default and 0 when switched off. The endpoint returns hashes only (no dates, ids or counts) and refuses a signed-out caller. See [Live updates - Developer Guide §9](Live-Updates-Developer-Guide#9-testing) for the browser checks.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/live-pulse.php
```

22 checks. Runs Database Verify first.

## `tests/ticket-forms.php`

Forms on a ticket ([#272](https://github.com/edmozley/freeitsm/issues/272)). **Off:** GET says so and lists nothing; adding is refused; a required form left in the table does not hold up the close. **Adding:** the list offers only the newest version of each active form; adding version 1 fills version 2; the same form twice is refused; *Form added* in the ticket history; a ticket that does not exist is `not_found`. **The close:** block refuses and names the form, warn does not. **Filling** (the fill page's own calls): `host` is `ticket`; a draft moves the revision; a stale draft is a conflict naming who saved; a submit missing a required answer is refused; the submission is linked by `for_ticket_id` (not `task_id`) on the newest version; *Form submitted* in the history; the close lets go; the panel shows the answers. The ticket permission (not the task one) grants answers. Forms refuses deleting the submission (`ticket_evidence`). The **case report** carries the answers. **REST:** list with answers; read-only key refused; submit 201, replay 200 with the same submission; a requirement addressed through the wrong ticket 404. **Removing** keeps both submissions in Forms; merge moves forms once each.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/ticket-forms.php
```

30 checks. Runs Database Verify first; puts the setting back.

## `tests/ticket-watchers.php`

Watching a ticket ([#277](https://github.com/edmozley/freeitsm/issues/277)). **Rules:** anyone who can see a ticket can watch it (read-only too); watching twice is one watch; adding a colleague needs write access; an inactive analyst cannot be added; the list is oldest first. **Who is told** (through the real `notificationsHandleEvent()`): a note reaches the assignee and the watcher, never the watcher who wrote it; a reassignment reaches the new assignee as `ticket.assigned` and a watcher as `ticket.reassigned`; with notes unticked in Settings the watcher hears nothing about a note while the assignee still does; never saved = every event. **Browser endpoint** (forged session): GET, Stop watching, watching a selection with a ticket that does not exist skipped, 404 for it. **REST API** (real keys): list; read-only key refused; POST as the key's analyst 201 then 200; DELETE then 404. **A watcher who is deactivated** (changelog #2802): never saved = *stop*; under *stop* the watch is kept but not listed and a note tells them nothing, and it is back once they are made active again; under *remove*, deactivating through `AnalystsService::update()` and through `analystDeactivate()` (the leaving screen) both take them off. **Merge** moves watchers once each.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/ticket-watchers.php
```

33 checks. Puts `ticket_watch_events` and `ticket_watch_inactive` back. It found that `analystCanAccessTicket()` is a company check that is true for **any** id on a single-company install - so `TicketWatchers::canSee()` also checks the ticket exists.

## `tests/ticket-merge-undo.php`

Undo merge gives the returning ticket back what the merge **deleted** as a duplicate, not just what it moved (5.1.0, [write-up](Small-Fixes-5-1-0#7-undo-merge-lost-a-watcher-that-was-on-both-tickets)). Two ZZ tickets and ZZ analysts: one watches both tickets, one only the merged-away ticket, one only the survivor. Merges, checks the survivor has each watcher once and the merge recorded the dropped row, undoes, and checks both tickets have exactly their own watchers again. 5 checks; with the 5.0.0 `includes/ticket_merge.php` two fail. Everything is removed in `finally`.

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/ticket-merge-undo.php
```

## `tests/mailbox-department.php`

A department per mailbox ([#315](https://github.com/edmozley/freeitsm/issues/315)). Saves an IMAP mailbox through the real `save_mailbox.php` (no department, then one, then saving without the field keeps it, and an inactive department newly chosen is refused), then checks `ticketDepartmentForMailbox()`: the mailbox's department; with none, exactly the company's default as before; a department switched off since falls back to the default with a history note; and deleting the department returns the mailbox to the default (`ON DELETE SET NULL`). 11 checks; everything named ZZMB removed in `finally`.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/mailbox-department.php
```

## Related

- [🛠️ Watching a ticket - Developer Guide](Ticket-Watchers-Developer-Guide)

## `tests/problem-resolved-tickets.php`

A resolved problem and its linked tickets ([#513](https://github.com/edmozley/freeitsm/issues/513)). Through the real `ProblemsService` and `TicketsService`, rolled back. 18 checks: resolving tells each assignee of an open linked ticket once (not per ticket) and never the person who resolved it; a history line on each open linked ticket, none on a closed or unlinked one; no second telling without a status move; `closeLinkedTickets()` refused while the problem is open and for a status that does not close, touching only tickets still open and linked; a ticket its closing rules refuse (priority mandatory, block mode) stays open and is reported with no stray note; the internal note; the problem's audit row; and the REST API stripping `send_close_email`. **Control:** against the service from before, it stops at the first missing method.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/problem-resolved-tickets.php
```

See [Problem Management - Developer Guide §2](Problem-Management-Developer-Guide#2--a-resolved-problem-and-its-linked-tickets-513).

## `tests/problems-table-and-report-packs.php`

The problem review ([#514](https://github.com/edmozley/freeitsm/issues/514)). 17 checks in two parts. **Report Packs** (through `rpBlockData()`, over problems seeded in March 2001 inside a transaction that is rolled back; "now" figures are compared with before the seed, so the install's own problems do not matter): the summary's open, opened, closed, known errors and oldest; open by status counts only the open ones; known errors carry the workaround and leave out the closed one and another company's; the list by opened and by closed; most tickets counts links made in the period with the total beside it; no root cause picks the open, old one without a cause. **The table** (HTTP as a signed-in analyst, one ZZ problem deleted at the end): `list.php` carries `closed_datetime`, `has_workaround`, `has_root_cause`, `change_ids`; `update_field.php` changes priority and assignee with an audit line each, and refuses status.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/problems-table-and-report-packs.php
```

If the period checks all come back empty, the criteria's range is not being read: it needs `['preset' => 'custom', 'from' => ..., 'to' => ...]` - any other shape quietly falls back to last month. See [Problem Management - Developer Guide §3](Problem-Management-Developer-Guide#3--the-table-view-and-report-packs-514).

## `tests/form-request-links.php`

The way back from a ticket or task to the request that made it ([#426](https://github.com/edmozley/freeitsm/issues/426)). 9 checks: `entityLink('form_submission')` by id; the submissions page finds the form from `?sub` alone; the ticket and task details send the link only to Forms users; a form's *Create a task*, through the real `WorkflowEngine::runActionList()`, stores `tasks.source_submission_id`, and one with no submission in the run stores none. ⚠️ The engine uses its own connection, so the test cannot roll back: it names everything `ZZ426`, deletes it, and checks nothing is left.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/form-request-links.php
```

## `tests/reply-template-departments.php`

Reply templates for departments ([#565](https://github.com/edmozley/freeitsm/issues/565)) and suggestions ([#564](https://github.com/edmozley/freeitsm/issues/564)), through the real endpoints with forged sessions (an administrator and a ZZ analyst with no roles). 30 checks: a shared template saved with a department keeps it; a save that leaves `department_ids` out keeps it too; `[]` means every ticket; an unknown id is dropped; `?ticket_id=` answers the ticket's department (and `null` for one that does not exist); suggesting somebody else's template is refused, your own works once while pending; the reply window marks it Suggested; the deciders get a bell; listing and accepting need *Manage the shared reply templates*; Accept makes a new shared template with the edited wording and departments, keeps the private copy, tells the analyst, and a second Accept is refused; Decline keeps the reason and tells them too; both show under Recently decided; deleting a shared template removes its department links. Everything named `ZZrtd...` is removed in `finally`, and the last check confirms nothing was left.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/reply-template-departments.php
```

See [Canned Responses - Developer Guide §9](Canned-Responses-Developer-Guide).

## `tests/replying-and-waiting.php`

Replying and waiting ([#560](https://github.com/edmozley/freeitsm/issues/560), [#562](https://github.com/edmozley/freeitsm/issues/562)). 26 checks: a snoozing status saved through the real `save_ticket_status.php` (a closed one refused, a save without the field keeping it); a ticket moved into it sleeps for the limit, the requester's reply wakes it and moves it to the chosen status, leaving the status wakes it, no limit sleeps to the ceiling, the workflow *Set ticket status* snoozes too; after a reply - both settings off change nothing, a forward does not assign, a reply does, plain Send keeps the status, *Send and set to* sets the configured one and snoozes, a closed status turns the button off; the trigger is offered; *the analyst who replied* (and its refusal when nobody did), *its department's default team* (and a department with none), *Snooze ticket*. ZZrw rows removed in `finally`, the settings put back.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/replying-and-waiting.php
```

See [Replying and waiting - Developer Guide](Replying-And-Waiting-Developer-Guide).

---

## `tests/ticket-portal-origin.php`

The origin a portal ticket gets, and the workflow action that sets one ([discussion #568](https://github.com/edmozley/freeitsm/discussions/568)): Database Verification pointed the setting at the shared **Portal** origin without seeding a second one; a new portal ticket gets it, **None** leaves it empty, an origin already set is kept; both portal paths apply it; **Set ticket origin** sets an origin and refuses an inactive one. 11 checks; its ZZ tickets and origin are removed and the setting put back. See [Tickets settings developer guide](Tickets-Settings-Developer-Guide#portal-origin-tickets_portal_origin_id-discussion-568).

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/ticket-portal-origin.php
```

## `tests/webchat-formatting.php`

The web chat widget's formatting ([#605](https://github.com/edmozley/freeitsm/issues/605), [Web Chat developer guide](Web-Chat-Developer-Guide#formatting-ai-answers-605)), in a real browser: writes a one-off page that fetches `api/webchat/widget.js`, cuts the widget's own formatting functions out between their section markers and runs them - the issue's nested Citrix steps, HTML in an answer shown as text, a `javascript:` link refused, quotes that cannot break out of a link, bare addresses without the full stop after them, bold/italic/code, a heading with a numbered list, arithmetic stars left alone, a blank line inside a list, and a person's reply (links only), and picture references (a slot in an AI answer, never in a person's reply, never an outside image). 15 checks, read back through `--dump-dom`; the page is deleted.

```
FREEITSM_TEST_URL=http://localhost/<a test install> php tests/webchat-formatting.php
```

## `tests/ai-transparency.php`

AI transparency, stage 2 ([AI transparency developer guide](AI-Transparency-Developer-Guide)), 25 checks:
- `config.php` sends `ai_label` true for an AI widget by default, false when switched off, false for a widget with no AI;
- **the screen**: the real `widget.js` in headless Chrome picks up a real chat (started through `start.php`, an AI answer and a person's reply added) - the opening line and the AI tag on the AI's answer only; neither when off; never on a person's reply;
- the portal page is off by default, on when switched on, lists only features that are on, never a security fact, checks access before the header; and opens over HTTP for a portal person (forged session, removed) with its facts list - the check that would have caught the first build's `t()` failure;
- the Trust Center rows: a **Look** line for unlabelled AI widgets, the portal page on and off.

```
FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_TEST_URL=http://localhost/freeitsm-prtest FREEITSM_SESS_DIR=C:/wamp64/tmp php tests/ai-transparency.php
```

## `tests/webchat-end-chat.php`

Ending a web chat ([#605](https://github.com/edmozley/freeitsm/issues/605), [Web Chat developer guide](Web-Chat-Developer-Guide#ending-the-chat-605)), through the real public endpoints with the Knowledge AI on the stand-in model server (`tests/ai-compatible/mock.php`, model `webchat-end`; the AI settings are put back): off by default (no End chat, `end.php` refused, the AI never told it may offer); on - the offer token stripped and never stored, shown or put on the ticket; ending (no more messages or escalation, 409; poll closed and ended; the ticket's history and chosen status; ending twice changes nothing); a new chat is a new ticket; with a person asked for, the status is left alone. 22 checks; the ZZ605 widget, chats and tickets removed.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/webchat-end-chat.php
```

## `tests/webchat-article-images.php`

Pictures from Knowledge articles in web chat answers ([#605](https://github.com/edmozley/freeitsm/issues/605), [Web Chat developer guide](Web-Chat-Developer-Guide#pictures-from-the-articles-605)): which pictures the AI is offered - **real** PNG, JPEG, GIF and WebP pictures embedded as the article editor embeds them, and stored ones (only the article's own, never an SVG, a fake PNG, one pasted from another article or an outside address), numbered 1, 2, 3 for the AI, what survives in an answer (only offered ones, at most three, none when the setting is off), the ticket copy's `[picture: ...]`; then `api/webchat/image.php` - the chat it was chosen for gets it (positive control), and a wrong token, another chat, a picture never chosen, the setting off and the article no longer public are all 404; embedded pictures served byte for byte, and 404 for another chat, a fake PNG, another article's name for the same picture, an internal article and a picture since removed; then end to end through `send.php` with the stand-in model, which picks an embedded picture (skipped, not failed, if an install's embeddings never pick the new article). 33 checks; everything named ZZ605P removed.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/webchat-article-images.php
```

## `tests/major-incidents.php`

[Major incidents](Major-Incidents) end to end (90 checks): declaring (on a ticket, or creating it), one live per ticket, who may declare and run one, the roles (the manager cannot be emptied, required roles before Resolve), the meeting link (http(s) only), Resolve and Stand down, the ticket notes, the workflow triggers, the notifications (and their coalescing), never more visible than its ticket, Global Search, the hover preview, links, the person and asset pages, the Watchtower card, then the endpoints and pages over HTTP. The workflow engine writes through its own connection, so it cannot be a transaction: ZZ rows, removed in `finally`.

## `tests/major-incidents-signals.php`

Stage 6, signals and reporting (34 checks): the signal settings (outage suggests, CMDB off; a mode not offered refused; "declare by itself" with no manager refused); a Service Status major outage suggested once, a lesser level not, the bell to the administrator (who may declare) and not to someone who may not, on the Dashboard and Watchtower; declaring from it (the status incident linked, the suggestion declared with its major incident and who, the timeline's `from_signal`, a second declare refused); many tickets about one CMDB object - off: nothing; on with 3 in 30 minutes: suggested on the newest ticket, its banner, Dismiss refused to someone who may not declare, dismissed, not suggested again, a second dismiss refused; a signal set to declare by itself declaring one linked to its status incident with the chosen manager; the Post-incident reviews block and its toolbox entry; the cron job; the endpoints and pages over HTTP. Only the suggestions it made are counted and removed.

```bash
FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_TEST_URL=http://localhost/freeitsm-prtest FREEITSM_SESS_DIR=C:/wamp64/tmp php tests/major-incidents-signals.php
```

## `tests/major-incidents-playbooks.php`

Stage 5, playbooks (44 checks): the ITIL starter (four stages with checklists, the War Room channel on declare, no Service Status incident); a playbook saved with its on-declare steps and own settings (a name required, an interval not offered refused); stages added at the end with their checklist (blank lines and repeats dropped) and moved; exactly one default, which cannot be switched off; declaring under it - its first stage, the Service Status incident opened with nothing public, the priority set, the playbook in `major_incident.declared`, the first stage's step run; a retired playbook refused; its settings winning (the interval, the "update due" bell after 20 minutes, children always, review optional in 3 days), the list naming it; the checklist (no role, no tick; who and when kept; a tick kept through an edit while the words stay; untick), another playbook's stage refused, moving on naming what was left and running the next stage's step with the stage in its payload; Step creating the workflow (active, the stage's condition, no actions) and listed under the stage, refused without Workflows; an older major incident under the default playbook; the endpoints and pages over HTTP. Every major incident test now also removes the War Room channel a playbook opens on declare.

```bash
FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_TEST_URL=http://localhost/freeitsm-prtest FREEITSM_SESS_DIR=C:/wamp64/tmp php tests/major-incidents-playbooks.php
```

## `tests/major-incidents-review.php`

Stage 4, the post-incident review (51 checks): the review settings (only required / optional, 1-60 working days), working days (Friday + 5 = the next Friday, Saturday + 1 = Monday); no review while active; Resolve starts it, owned by the manager, due in 5 working days, with the questions in use copied (not a retired one), the owner told, on the timeline; starting again returns the same one; a template change never rewrites it; none for a stood-down one; optional mode (none unless the tick asks); who may write it; Complete's refusals (an unanswered question, root cause not decided, known but not written); a bad due date; handing it over tells the new owner; an action becomes a task on the ticket and shows its status; "not known" opens a problem linked to the ticket, a second refused; overdue counted on the Dashboard, Watchtower, the list filters and the AI tool; Complete, read-only afterwards, the `major_incident.review_completed` trigger; the endpoints and pages over HTTP. ZZ rows removed in `finally`.

```bash
FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_TEST_URL=http://localhost/freeitsm-prtest FREEITSM_SESS_DIR=C:/wamp64/tmp php tests/major-incidents-review.php
```

## `tests/major-incidents-comms.php`

Stage 3, communication (67 checks): the update interval in Settings -> General (only the choices offered) and per major incident, the default stakeholders (lower-cased, each once, a bad address named), the due time 30 minutes after it was declared, who may send (a role on it, not a bystander), one update to several audiences - the status page in its own wording as a PUBLIC update, a War Room channel not linked failing on its own while the status page still went, an unknown audience ignored, the row kept with its results - and the `major_incident.update_sent` trigger; Service Status opened, linked, the link back for the board, a second refused; the War Room channel opened (public, named after it), an update posted there, unlink keeps it; the bell to the manager and the communications lead only, once per due time, none with no interval, the clock reset by an update; the reminded roles; the endpoints, the page, Settings and the Service Status board over HTTP; `cron/major_incident_updates.php` runs and is registered; Resolve resolving the Service Status incident with the note as its public message. ZZ rows removed in `finally`, the General settings put back.

```bash
FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_TEST_URL=http://localhost/freeitsm-prtest FREEITSM_SESS_DIR=C:/wamp64/tmp php tests/major-incidents-comms.php
```

## `tests/major-incidents-ai-tools.php`

The MCP / Talk tools `search_major_incidents` and `get_major_incident` (17 checks): a second company made first, the key's company scope, a confidential ticket under the block policy (subject, summary, meeting link and timeline kept home, its words not searchable) and the allow policy, status filters, the timeline fenced as outsider text. One transaction, rolled back.

## `tests/report-packs-major-incidents.php`

The three Report Pack blocks on fixed March 2001 data (14 checks): declared / resolved / stood down in the period, the average time to resolve (stood down left out), live now, the trend, the list (newest first, how long each ran), and the toolbox (the area in the designer's `AREAS`). Rolled back.

## `tests/api-major-incidents.php`

The REST API over HTTP (29 checks): the lookup lists, declare (new ticket, existing ticket, `409 already_major`), list and search, read, PATCH (a non-http link refused), updates, roles (the manager cannot be emptied), resolve (`422 roles_missing` first) and stand down (a reason required), and the permissions: read-only key, a key without the module, another company's key (404s).

---

### `tests/ticket-entries.php`

Editing and deleting notes and sent replies ([#626](https://github.com/edmozley/freeitsm/issues/626), [developer guide 8](Ticket-Notes-Developer-Guide#8-editing-and-deleting-a-note-or-a-sent-reply-gh-626)). 45 checks: who may (no grant, own only, any, an administrator, no Tickets access); a note edited (text, mark, a history line with no earlier wording), refused on someone else's or the System's for "own", empty refused; a note deleted (kept blank with who and when, its picture's file gone from disk, out of search, a second delete 404, an edit 409); an inbound message refused, a sent reply's HTML sanitised and its attachments removed; the screens over HTTP (`can_change`, the marks, the stored text, a 403); the portal leaving a deleted shared note and reply out; REST PATCH / DELETE. All analysts are made before the first check - capabilities and module levels are cached per process.

```
FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_TEST_URL=http://localhost/freeitsm-prtest FREEITSM_SESS_DIR=C:/wamp64/tmp php tests/ticket-entries.php
```

Control: with `searchCorpusDelete()` taken out of the note delete, "... and out of search" fails - a blank note is skipped by the indexer, so its old row would stay.
