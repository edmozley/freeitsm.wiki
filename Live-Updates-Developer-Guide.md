# 🛠️ Live updates - Developer Guide

How a FreeITSM page keeps up with changes other people make: one heartbeat per page, a hash per thing on screen, and the rules that stop a refresh from wiping somebody's work. Built for [#267](https://github.com/edmozley/freeitsm/issues/267) (5.0.0). User guide: [Live updates](Live-Updates).

**The one-line version:** every analyst page loads `assets/js/live-pulse.js`. Parts of the page `watch()` the topics they show. Every 15 seconds, while the tab is visible, the page sends **one** `GET api/system/pulse.php?topics=…`. The server answers with a hash per topic, built from a few "newest change" values (each one an indexed query). When a hash moves, that part's callback runs, and the callback decides whether it may redraw now or must show the "Updated · Refresh" prompt.

---

## 1. Why it is built this way

Before 5.0.0 every part of the app kept itself current in its own way, or not at all:

| Part | Before | Problem |
|---|---|---|
| Ticket list | 60 s loop; refreshed only when the newest **message id** moved | a colleague changing status, priority, owner or team never moved it |
| Open email ticket | nothing | stale until you clicked away and back |
| Open chat ticket | its own 15 s thread timer | a second loop, thread only |
| Tasks board, open task | nothing | stale until reload |
| Bell | its own 60 s loop | up to a minute late |

Adding one more loop per screen would have made it worse: more requests, more timers, more places for the "don't wipe the composer" rule to be forgotten. So instead there is **one mechanism** that:

- sends **one request per page per beat**, whatever the page shows;
- **stops entirely** in a background tab;
- keeps the **"never wipe work in progress" decision in the part that owns the screen**, with one shared prompt.

### Why polling, not websockets

FreeITSM installs are plain PHP + MySQL behind Apache or nginx, often on shared or locked-down hosting. A socket server is a second long-running process to install, secure, keep alive and proxy. Short polling needs nothing new. At 15 seconds and one cheap request per visible tab, the load is negligible (section 6), and the user-visible delay is short enough for a service desk. The bell, Watchtower and War Room already polled; this unifies them rather than adding a new kind of infrastructure.

### Why hashes of "newest change" values, not a change log

A change-log table written from `WorkflowEngine::dispatch()` would say exactly what changed and who changed it. It was rejected because:

- **Not every write dispatches an event.** 24 files update `tickets` and 13 update `tasks`, and some write paths announce nothing (#266 was exactly that). A log fed by events would silently miss them.
- **The values already exist.** Almost every write bumps `updated_datetime`, or adds a message, note or history row. Reading the newest of those catches writes from any path, including ones written before this feature existed.
- **No new table to grow, prune and index**, and nothing extra on the write path.

The cost of this choice is section 8's first trap: a writer that touches none of those values is invisible.

---

## 2. The files

| File | 🎨 | Role |
|---|---|---|
| `includes/live_pulse.php` | ⚙️ | `livePulseSignatures()` plus one function per topic; `livePulseSeconds()`; `LIVE_PULSE_MAX_TOPICS` (12) |
| `api/system/pulse.php` | 🔌 | `GET ?topics=a,b,c` → `{success, sig: {topic: hash \| null}}`. Read-only, `Cache-Control: no-store`, 401 when signed out |
| `assets/js/live-pulse.js` | 🖥️ | `window.LivePulse`: the timer, `watch()`, the fetch wrapper, the cross-tab poke, `busyChip()` |
| `includes/waffle-menu.php` `renderNotificationBell()` | 🖥️ | prints `window.FREEITSM_LIVE = {seconds, url}` and loads `live-pulse.js` **before** the bell, on every analyst page |
| `tickets/index.php` | 🖥️ | watches `tickets`; the 60 s mailbox check drops its marker when live updates are on |
| `assets/js/inbox.js` | 🖥️ | the open ticket: `liveWatchOpenTicket()`, `liveTicketBusy()`, `liveOpenTicketChanged()`, `liveReloadTicket()`; the chat-thread timer only when live updates are off |
| `assets/js/ticket-workspace.js` | 🖥️ | exports `hasUnsavedWork()` for the busy check |
| `assets/js/tasks.js` | 🖥️ | `liveBoardChanged()`, `taskBoardBusy()`, `liveWatchTask()`, `taskPanelBusy()`, `liveTaskChanged()`, `liveRedrawTask()` |
| `assets/js/notification-bell.js` | 🖥️ | watches `notifications` and calls its own `poll()` |
| `system/preferences/index.php`, `includes/preference_templates.php` | 🖥️ | the `live_updates` preference (`15`, `30`, `60`, `0`) and its template section |
| `database/freeitsm.sql`, `includes/db_verify_indexes.php` (generated) | 🗄️ | `ix_tickets_updated_datetime`, `ix_tasks_updated_datetime` |
| `tests/live-pulse.php` | 🧪 | section 9 |

---

## 3. A beat, end to end

```
 tickets page (visible tab)                           server
 ─────────────────────────                            ──────
 ticket list     watch('tickets')        ─┐
 open ticket     watch('ticket:1451')     ├─ every 15 s ──►  GET api/system/pulse.php
 bell            watch('notifications')  ─┘                   ?topics=tickets,ticket:1451,notifications
                                                                  │
                                          livePulseSignatures()   │  per topic: module gate,
                                                                  │  company scope, a few
                                                                  ▼  indexed newest-row reads
                 ◄──────────────────── { sig: { tickets: "9f…", "ticket:1451": "c2…", notifications: "41…" } }
 for each topic:
   first answer      → baseline, nothing runs
   same hash         → nothing
   hash moved        → callback(topic, { mine })
   null              → stored, nothing runs (gone / not allowed)
```

1. **Watching.** `LivePulse.watch(topic, cb)` adds the callback. A topic seen for the first time is baselined within 300 ms (`soon(300)`), so a change made just after the part was drawn is not missed. `watch()` returns a stop function. The open ticket and open task call it when they change or close.
2. **The timer.** `setInterval(pulse, seconds * 1000)` starts on the first `watch()`. `pulse()` returns at once when live updates are off (`seconds <= 0`), nothing is watched, or `document.hidden` is true. So a background tab sends nothing.
3. **Catching up.** Becoming visible (`visibilitychange`) or the window regaining focus checks within 150 ms.
4. **One request in flight.** A beat that arrives while one is running sets `again`, and a single follow-up runs 400 ms after it finishes.
5. **Debouncing.** Every "check soon" goes through `soon(ms)`, which cancels the previous one, so a burst of reasons (a new topic, a poke, a save) becomes one request.
6. **Comparing.** The hash is stored and the callbacks run only when it moved from a non-baseline value to a non-null value. A thrown callback is logged and does not stop the others.

---

## 4. Topics and their signatures

All in `includes/live_pulse.php`. Each value is one query that walks an index from the newest row and stops at the first one the analyst may see (`ORDER BY … DESC LIMIT 1`), or a `MAX()` / `COUNT()` on an indexed column. The values are joined and `md5`'d. **Only the hash leaves the server.**

| Topic | Gate | Values hashed |
|---|---|---|
| `tickets` | `analystCanAccessModule('tickets')`; `ticketTenantFilter()` on every value | newest `tickets.updated_datetime` (deleted rows included); newest ticket id; newest `emails.id`, `ticket_notes.id`, `ticket_audit.id` on a visible ticket; **number of tickets in the trash** |
| `ticket:N` | module, then the row must **exist** and `analystCanAccessTicket()` must pass | its `updated_datetime`, `deleted_datetime`, and the newest `emails`, `ticket_notes`, `ticket_audit` id for it |
| `tasks` | `analystCanAccessModule('tasks')`; `activeTenantReadFilter()`, the board's own scope | newest `tasks.updated_datetime`; task count (catches a delete); newest `task_events.id` |
| `task:N` | module, row exists, `analystCanAccessTask()` | its `updated_datetime`; newest `task_comments`, `task_events`, `task_audit` id; its subtask count |
| `notifications` | the analyst's own rows | unread count; newest unread `updated_datetime` (a coalesced notification bumps it) |

**Why each value is there:**

- **`updated_datetime`** covers status, priority, assignee, team, subject and every write that stamps the row. That includes workflow actions that write the row directly, such as `set_ticket_status`.
- **Newest ticket id** covers a new ticket.
- **Message, note and history ids** cover replies, chat messages, notes, and changes that are recorded but don't stamp the row. Ids also break ties when two writes land in the same second, which `updated_datetime` alone can't distinguish.
- **The trash count** covers binning or restoring through the REST API, which (with `writeAudit: false`) writes no history row and does not stamp the row (section 8).
- **The task count** covers a deleted task: the newest `updated_datetime` would not move.
- **The subtask count** covers a subtask added or removed.

**Null means "say nothing".** A ticket or task that does not exist, or that the analyst cannot open, answers `null`. The two cases are deliberately indistinguishable. `analystCanAccessTicket()` is a company check that is true for any id on a single-company install, so the row is read first (the #277 lesson).

**Limits:** at most 12 topics a request (`LIVE_PULSE_MAX_TOPICS`); unknown topics are dropped; an exception in one topic logs and answers `null` for that topic only, so a part-upgraded install simply doesn't refresh that part.

---

## 5. The page side: who redraws, and when it must not

The rule is: **nothing the analyst is doing is ever thrown away.** `LivePulse` doesn't know what "busy" means on a given screen, so each part decides for itself and uses the shared prompt.

### `LivePulse.busyChip(host, onRefresh)`

Prepends one pill to `host`: *Updated by someone else just now · Refresh* (`common.live.updated`, `common.live.refresh`). It has `role="status"` and is only added once per host. Clicking Refresh removes the pill and calls `onRefresh`. A redraw of `host` removes the pill with everything else.

### The ticket list (`tickets/index.php`)

- **Changed** → `refreshCurrentView()`, the same as the ↻ button (folder counts plus `loadEmails()`, which keeps the selection and is "last response wins").
- **Busy** if the ticket context menu or the phone menu sheet is open, or a row is being dragged. It retries every 2.5 s until free, so a row never jumps out from under the pointer.
- It redraws even when the change was `mine`: the list is cheap and safe to redraw.

### The open ticket (`inbox.js`)

`displayEmail()` calls `liveWatchOpenTicket(email.ticket_id)` on every draw. It is a no-op for the same ticket, and switches topic for a new one. `stopPresence()` (the pane emptied) calls it with 0.

`liveTicketBusy()` is true when any of these hold:

- an open reply or note, or text or an attachment in the chat composer (`ticketHasUnsavedInput()`);
- a write still in flight (`ticketPendingWrites > 0`, counted by the workspace's fetch wrapper);
- unsaved workspace property edits (`TicketWorkspace.hasUnsavedWork()`);
- any `.modal.active`, or the ticket context menu;
- focus in an input, textarea, select or contenteditable inside `#readingPane`.

`liveOpenTicketChanged()` then does one of three things:

| Situation | What happens |
|---|---|
| not busy, not mine | `liveReloadTicket()`: fetch `get_email_detail.php`, re-check busy, then `displayEmail()` with no spinner, restoring the scroll of `#readingPane`, `.tw-main` and `.tw-properties` |
| busy (someone else's change) | the conversation catches up (`loadCorrespondenceThread(id, true)` + attachments) **and** the prompt appears on `#readingPane` |
| mine | only the conversation catches up: the part that saved has already redrawn |

The conversation always catches up because it's append-only and never touches what is being typed: a customer's new WhatsApp message must appear while you are writing your reply. This is also why the old 15-second chat-thread timer now arms only when live updates are off.

### The tasks board and the open task (`tasks.js`)

- **The board:** `liveBoardChanged()` → `loadTasks()`, unless `taskBoardBusy()`. It is busy when a card, column or subtask is being dragged (`dragState`, `.col-dragging`, `.subtask-item.dragging`), or the card menu `#ctxMenu` is showing; then it retries every 2.5 s. An embedded editor (`TASK_EMBED_CONTEXT`, a task inside a ticket's Work tab) has no board and skips this.
- **The open task:** `openDetailPanel()` calls `liveWatchTask(taskId)` once drawn, and `closeDetailPanel()` calls `liveWatchTask(0)`. `liveTaskChanged()` ignores `mine` (fields auto-save on change, so without this the panel would answer every one of your own saves with "Updated by someone else"). `taskPanelBusy()` is true when any of these hold:
  - focus in a field;
  - text in `#newCommentInput`;
  - the description's debounced save is pending (`descSaveTimer`), or TinyMCE has focus;
  - a form frame (`.tf-frame`) or a modal is open;
  - the board is busy.

  Busy shows the prompt in `.detail-panel-body`. Otherwise `liveRedrawTask()` calls `openDetailPanel()` again and puts the panel's scroll position back, because `openDetailPanel()` scrolls to the top.

### The bell (`notification-bell.js`)

It watches `notifications` and calls its existing `poll()`, so a notification shows within one beat. The bell's own minute `setInterval(poll, 60000)` **stays**: that poll is also how the scheduler fallback is started (#233), and it must keep running even when live updates are off.

---

## 6. "Mine", other tabs, and the fetch wrapper

`live-pulse.js` wraps `window.fetch` once. For a **same-origin write** (any method other than GET or HEAD) to a path containing `/api/` that succeeds:

1. `wroteSince = true`. The next beat captures it as `info.mine` and resets it.
2. `BroadcastChannel('freeitsm-live').postMessage('poke')`: this analyst's other tabs on the same browser check within 700 ms.
3. `soon(1200)`: this page checks shortly after, so it adopts the new hashes while they're still marked `mine` and doesn't later mistake them for someone else's change.

**Housekeeping writes are excluded** (`BACKGROUND_WRITES`): `pulse`, `ticket_presence`, `check_mailbox_email`, `scheduler_fallback`, `recent_trail_visit`, `set_user_preference`, `mark_read`, `clear`. See the first trap below for why.

**Order with the workspace's wrapper.** `ticket-workspace.js` also wraps `fetch`, to count writes in flight. `live-pulse.js` loads first (in the header) and the workspace wraps after it, so the chain is workspace → live-pulse → native. Neither changes the request or the response. Both only watch them.

**`mine` is a hint, not proof.** It means "this page wrote something since the last beat", not "the change was mine". If a colleague changes the open ticket in the same 15-second window as your own save, the open ticket treats the beat as yours. The conversation still catches up, but a field the colleague changed shows on the next change or when you reopen the ticket. Accepting that was the price of not answering every one of your own saves with a redraw or a false "someone else" prompt.

---

## 7. Cost on the server

- **One request per visible page per beat.** At the default 15 s that's 4 a minute per open tab in front of somebody. A background tab sends nothing.
- **A tickets page beat is about 12 small queries:**
  - list: 6 values (5 newest-row reads plus the trash count);
  - open ticket: 1 row plus 3 `MAX()` reads on `ticket_id` indexes;
  - bell: 2 reads.

  Every newest-row read walks an index from the top and usually stops at the first row. That's why `ix_tickets_updated_datetime` and `ix_tasks_updated_datetime` were added: without them, "newest `updated_datetime`" is a scan.
- **Company scope** adds `tenant_id` conditions to the walk. On a multi-company install a walk may pass a few other companies' rows before it finds a visible one. That's still bounded and cheap, and the same approach the old inbox marker used.
- **Sessions.** `pulse.php` opens the session `read_and_close`, so a beat never holds the session lock against the page's real requests.
- **Caching.** `Cache-Control: no-store`, so no proxy serves a stale hash.
- **Slower installs.** On a large install, each analyst can choose 30 or 60 seconds under Preferences → Live updates. There is no install-wide override yet.

---

## 8. Traps

> **TRAP: housekeeping writes are not "mine".** The presence heartbeat posts every 10 seconds. While it counted as a write, every beat was `mine`, and the open ticket never followed anybody else's change: the list updated, but the pane did not. Found in the headless check. **A new background writer must go in `BACKGROUND_WRITES`** in `live-pulse.js`.

> **TRAP: a writer that touches nothing is invisible.** A change that neither stamps `updated_datetime` nor writes a message, note or history row won't refresh anybody's screen. New write paths should stamp `updated_datetime`. If they can't, add a value to the topic's signature, as was done for the trash.

> **TRAP: binning through the REST API.** `TicketsService::deleteTicket(..., writeAudit: false)` and `restoreTicket(..., false)` write no history row and don't stamp the row. That was invisible until the trash count was added to `tickets`. `tests/live-pulse.php` covers it.

> **TRAP: never return a value, only a hash.** The endpoint is called every 15 seconds by every page. A raw id, time or count would turn it into a feed of other people's activity. The test checks the response contains no dates, ids or counts.

> **TRAP: a `ticket` key is not needed here, and would be wrong elsewhere.** Topics are strings (`ticket:42`). Do not reuse workflow payload shapes: see the #274 notes in the [workflow engine guide](Workflow-Engine-Developer-Guide).

> **TRAP: closure capture in tests.** PHP arrow functions capture by value when they are created. A helper `fn() => livePulseSignatures($conn, $me, …)` defined before `$me` is set always asks as analyst 0, and every module gate says no. Use `function () use (&$me)`.

---

## 9. Testing

**`tests/live-pulse.php`** (22 checks, a disposable install):

- Two looks in a row agree, and every topic answers a hash.
- A ticket's updated time moves the list and that ticket but not the board.
- A note moves both; a history row moves the ticket.
- Binning and restoring with no history row (the API path) moves the list, and back.
- A new task moves the board; a comment moves the open task; deleting it moves the board, and the task then answers null.
- A notification moves the bell.
- A nonexistent ticket or task is null; unknown topics are dropped; at most 12 topics per request.
- The preference reads 15 by default and 0 when switched off.
- The endpoint returns hashes only, and refuses a signed-out caller with 401.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/live-pulse.php
```

**Headless browser checks** (done for 5.0.0 on a test install; the harness lives outside the repo):

| Check | How | Expected |
|---|---|---|
| The ticket list and the open ticket follow a rename | the inbox open on a ticket; a separate PHP script (not the page, so it is not `mine`) renames that ticket and stamps it | after 20 s of virtual time, the row and the reading pane show the new subject |
| A half-written note is safe | the same, with the note modal open and text in it | the note and its text are kept, `.live-pulse-chip` is present, and the pane still shows the old subject |
| The board and the open task follow | the tasks page with a task open; a script renames that task and another card | the card shows the new title; the open task's title **input** has the new value (`textContent` does not read input values) |

Run them with `--headless=new --virtual-time-budget=40000 --dump-dom` and report through `document.title`. Delete the throwaway Chrome profile afterwards, never every Chrome process.

---

## 10. Adding live updates to another screen

1. **A topic on the server.** Add `livePulse<Thing>()` in `includes/live_pulse.php` and a branch in `livePulseSignatures()`:
   - gate it by module, and scope it **exactly** like the list it stands for;
   - use only indexed newest-row reads (add an index if needed: `database/freeitsm.sql`, then `php scripts/gen_db_verify_indexes.php`, and keep the `KEY` line free of trailing comments, which the parser rejects);
   - for a single record, check it exists before the access check;
   - return a hash, or null.
2. **Watch it on the page.** `LivePulse.watch('thing', cb)`, or `'thing:' + id` for an open record. Keep the stop function and call it when the record closes.
3. **Write the busy rule** for that screen. If busy, either retry (lists) or call `LivePulse.busyChip(container, redraw)` (open records). If not, redraw without a spinner and put the scroll position back.
4. **Test both halves:** the signature moves in `tests/live-pulse.php`, and a headless check where a separate script makes the change.

Candidates not wired yet: Changes, Problems and Assets lists, and the ticket table view's open rows (the table view reloads through `TicketTable.reload()` via `refreshCurrentView()`, so it already follows the list).

---

## Related

- [Live updates](Live-Updates) (user guide) · [Tickets](Tickets) · [Tasks](Tasks)
- [Ticket workspace - Developer Guide](Ticket-Workspace-Developer-Guide) · [Inbox.js map](Inbox-JS-Developer-Guide)
- [Response to #262](Response-To-Issue-262)
