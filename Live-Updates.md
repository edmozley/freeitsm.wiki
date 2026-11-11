# Live updates

**Your screen keeps up with everybody else's, without pressing refresh.** When a colleague changes a ticket or a task, your list, the record you have open and the bell catch up within about 15 seconds.

*Asked for in [#267](https://github.com/edmozley/freeitsm/issues/267), 5.0.0.*

---

## What keeps up

| On screen | Catches up when somebody... |
|---|---|
| **Ticket list** and folder counts | changes a ticket's status, priority, owner, team or anything else; raises a ticket; replies; adds a note; bins a ticket |
| **The open ticket** (reading pane or workspace) | changes it, replies to it or adds a note - a WhatsApp, Teams or other chat message appears in the conversation the same way |
| **Tasks board** | adds, moves, renames, finishes or deletes a task |
| **The open task** | changes it, comments on it, or adds a subtask |
| **The bell** | does something you are told about - within one check, not the next minute |

Your own changes in another tab show straight away: a save in one tab tells your other tabs.

---

## It never throws away what you are doing

A refresh waits while you are in the middle of something:

- writing a **reply** or a **note**, or typing in a chat reply box;
- typing in a **field**, or a save still on its way;
- an open **menu**, or a card you are **dragging** on the board;
- filling in a **form** on a task.

New messages and replies still appear in the conversation while you write, because they never touch what you are typing. Everything else waits behind a small prompt: **Updated by someone else just now · Refresh**. The list waits for a menu to close, then catches up. Your selection and where you have scrolled to are kept.

---

## How often

**Preferences → Live updates**: every **15 seconds** (the default), **30 seconds**, **every minute**, or **off**. It applies from the next page you open.

It only checks while the tab is in front of you. A tab in the background makes no requests at all, and catches up the moment you come back to it or to the window.

With live updates off, the ticket list still refreshes when new mail arrives (once a minute), and a chat ticket's conversation still refreshes every 15 seconds - as before 5.0.0.

---

## Is it heavy on the server?

No. One request per open page per check, whatever the page shows, and each value it reads is one indexed query that stops at the newest row. A page in a background tab sends nothing. Two indexes were added for it (`tickets.updated_datetime`, `tasks.updated_datetime`); **System → Database Verify** adds them.

---

## For developers

### The pieces

| File | Role |
|---|---|
| `assets/js/live-pulse.js` | `window.LivePulse` - the page's one heartbeat. Loaded on every analyst page by `renderNotificationBell()` in `includes/waffle-menu.php`, with `window.FREEITSM_LIVE = {seconds, url}` |
| `api/system/pulse.php` | `GET ?topics=tickets,ticket:42,tasks,task:7,notifications` → `{sig: {topic: hash \| null}}`. Read-only, `Cache-Control: no-store`, 401 signed out |
| `includes/live_pulse.php` | `livePulseSignatures()` and one function per topic; `livePulseSeconds()` reads the `live_updates` preference |
| `assets/js/inbox.js` | `liveWatchOpenTicket()`, `liveTicketBusy()`, `liveOpenTicketChanged()`, `liveReloadTicket()` |
| `tickets/index.php` | watches `tickets` → `refreshCurrentView()` unless a menu is open or a row is being dragged |
| `assets/js/tasks.js` | `liveBoardChanged()`, `liveWatchTask()`, `taskPanelBusy()`, `liveTaskChanged()`, `liveRedrawTask()` |
| `assets/js/notification-bell.js` | watches `notifications` → its own `poll()` (which also starts the #233 scheduler, so its minute loop stays) |

### Using it on another page

```js
const stop = LivePulse.watch('tasks', (topic, info) => {
    if (busy()) return LivePulse.busyChip(container, redraw);   // never wipe work
    redraw();
});
// later: stop();
```

The first answer for a topic is the baseline; the callback runs when the hash moves. A new topic is baselined at once. `info.mine` is true when this page saved something since the last check - the part that saved has usually redrawn already. `LivePulse.rebaseline(topic)` adopts the current hash without firing; `LivePulse.now()` checks within 50 ms.

A new topic is a function in `includes/live_pulse.php` plus a branch in `livePulseSignatures()`. Keep each value one indexed "newest row" query, gate it by module, scope it exactly like the list it stands for, and return only a hash.

### Signatures

| Topic | Hash of |
|---|---|
| `tickets` | newest `updated_datetime`, newest ticket id, newest message, note and history row - all through `ticketTenantFilter()` |
| `ticket:N` | its `updated_datetime`, `deleted_datetime`, newest message, note and history row. Null unless the row exists **and** `analystCanAccessTicket()` |
| `tasks` | newest `updated_datetime`, task count (a delete), newest `task_events` row - through `activeTenantReadFilter()` |
| `task:N` | its `updated_datetime`, newest comment, event and audit row, subtask count. Null unless it exists and `analystCanAccessTask()` |
| `notifications` | the analyst's unread count and newest unread change |

### Traps

- **TRAP: housekeeping writes are not "mine".** `live-pulse.js` wraps `fetch` to notice same-origin writes to `/api/`. The presence heartbeat posts every 10 seconds, so counting it made every check "mine" and the open ticket never followed anybody else's change. `BACKGROUND_WRITES` lists the ones to ignore: pulse, ticket_presence, check_mailbox_email, scheduler_fallback, recent_trail_visit, set_user_preference, mark_read, clear. A new background writer belongs there.
- **TRAP: a writer that touches nothing is invisible.** A change that neither updates `updated_datetime` nor writes a message, note or history row will not refresh other screens.
- **Only hashes leave the server** - no id, time or count. A change on a ticket you cannot see may make your list re-fetch, but the list itself is still filtered as always.
- The open ticket's quiet reload keeps the reading pane's and the workspace's scroll positions, and re-checks `liveTicketBusy()` after the fetch, in case you started typing meanwhile.

### Tests

- `tests/live-pulse.php` (20): each signature moves when its thing changes and stays still otherwise; nonexistent records are null; unknown topics are dropped; the 12-topic cap; the preference; the endpoint returns hashes only and refuses signed-out callers.
- Checked in a headless browser on a test install:
  - Another person renames the open ticket: the list row and the reading pane both catch up.
  - The same rename with a half-written note: the note is kept, the prompt appears, and the pane waits.
  - The tasks board and an open task both catch up.

---

## Related

- [Tickets](Tickets) · [Tasks](Tasks) · [Response to #262](Response-To-Issue-262)
