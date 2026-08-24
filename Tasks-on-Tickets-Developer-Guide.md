# Tasks on a ticket — Developer Guide

How follow-up tasks are created from and attached to a ticket: why there is no new button, why creating and linking are one control, and the two invariants that are not expressible as scope checks.

Requested in [discussion #83](https://github.com/edmozley/freeitsm/discussions/83) by **dschipfel**. Shipped as **#1176** (company scoping) and **#1177** (the feature), commits `5de974cf`, `5161b5ff`, `e4de579c`.

The user-facing pages are [Tickets → Follow-up tasks](Tickets#follow-up-tasks) and [Tasks → Linking](Tasks#linking).

Related: [Linking equipment to tickets](Linking-Equipment-to-Tickets-Developer-Guide) · [Multi-Tenancy Developer Guide](Multi-Tenancy-Developer-Guide) · [Tasks](Tasks)

---

## 1. Half of it already existed, backwards

Worth knowing before you touch anything: **`tasks.ticket_id` had always been a column**, and `api/tasks/search_links.php` plus `assets/js/tasks.js` already let you open a *task* and attach a *ticket* to it.

So the relationship, the storage and one direction of the UI were all built. What was missing was the ticket's side: no way to get from a ticket to its tasks, and no way to see them without leaving the ticket. That is what #83 actually asked for, and it made the job far smaller than the request reads.

> **The general lesson:** before scoping any "link A to B" request, look for the reverse direction. A feature that sounds absent is sometimes present and pointing the other way.

---

## 2. 📁 The files involved

### 🟢 The endpoints

Named to match the equipment linking work, because they do the same job for a different thing.

| File | Role |
|---|---|
| `api/tickets/get_ticket_tasks.php` | The strip's pills: title, status, assignee, subtask progress, plus `open_count` for the close warning |
| `api/tickets/search_linkable_tasks.php` | The picker's results. Excludes tasks already on this ticket, and subtasks |
| `api/tickets/save_ticket_task.php` | Both verbs — link an existing task, or create one via `TasksService` |
| `api/tickets/delete_ticket_task.php` | Unlink. Never deletes |

### 🔵 The client

| File | Role |
|---|---|
| `assets/js/inbox.js` | `loadTicketTasks` / `renderTicketTasks` (pills), `openLinkTaskPicker` (the one picker), `openContextLinkTask` (right-click), and the close warning inside `assignStatus` |
| `tickets/index.php` | The `Link to task…` context-menu item |
| `assets/css/inbox.css` | `.task-badge` / `.task-done` |

### ⚪ Groundwork

| File | Role |
|---|---|
| `includes/services/tasks.php` | Company scoping and the creation rules — see [Multi-Tenancy Progress](Multi-Tenancy-Progress) |

---

## 3. No new button, on purpose

The ticket screen is busy. Rather than add a control, tasks became the **seventh entry** in the `Link to…` menu that already existed, and task pills joined the strip that already held problems, changes, tickets, equipment, CMDB objects and tracker issues.

That strip is where an analyst already looks to answer *"what else is this connected to"*, and the codebase had already made this argument once — the comment introducing tracker pills reads:

> a Jira issue IS a link, so it belongs in this strip rather than in a panel of its own

A task is the same kind of thing. The cost of the whole feature, in screen furniture, is one menu row.

---

## 4. One picker, two verbs

Creating a task and linking an existing one are **the same gesture**. Typing searches; if nothing matches, the first row creates a task with exactly what was typed.

This is not a space saving. Two separate actions — *Create task* and *Link task* — make the user decide which they are doing **before** they know whether the task already exists, which is precisely the decision they cannot make yet. One box shows them the near matches as they type, so the duplicate is prevented rather than tidied up afterwards.

Structurally the create row is just entry `0` of the same flat list:

```js
current = [{ kind: 'create', title: typed }]
    .concat(rows.map(r => Object.assign({ kind: 'task' }, r)));
```

which keeps one render path and one click handler:

```js
const pick = (r) => {
    if (r.kind === 'create') createTaskForTicket(ticketId, r.title);
    else                     linkTaskToTicket(ticketId, r.id);
};
```

### The right-click entry deliberately has no modal

Every other link item on the context menu opens its own modal. `openContextLinkTask()` does not: it loads the ticket and opens the **real** picker on the strip.

A second copy of the picker in a modal would be two implementations of "find me a task", and [issue #77](Issue-77-Reading-Mail-From-Another-Folder) is what happens when the same question gets answered in two places. The ticket you right-clicked is the one you are about to work on, so opening it costs nothing.

---

## 5. ⚠️ Two rules that a scope check cannot express

Both endpoints gate the ticket (`analystCanAccessTicket`) and the task (`analystCanAccessTask`). **Both gates passing is not sufficient.**

**A task and its ticket must belong to the same company.** An analyst with access to two companies passes both checks and could still attach one client's task to another client's ticket, creating exactly the straddle the scoping work exists to prevent. So the companies are compared explicitly:

```php
if (isMultiTenant($conn)) {
    $default  = getDefaultTenantId($conn);
    $taskCo   = $task['tenant_id']  === null ? $default : (int)$task['tenant_id'];
    $ticketCo = $ticketTenant       === null ? $default : (int)$ticketTenant;
    if ($taskCo !== $ticketCo) {
        throw new Exception('That task belongs to a different company from this ticket.');
    }
}
```

Note both sides resolve `NULL` to Default **before** comparing. Skip that and a Default-company ticket never matches a `NULL`-company task — which is every task predating the scoping work. CMDB draws the same line for the same reason, and the [Multi-Tenancy Developer Guide](Multi-Tenancy-Developer-Guide) explains why `NULL` means Default here rather than "shared".

**A subtask cannot be linked to a ticket on its own.** It belongs to its parent's work, and a pill whose parent is nowhere in sight is a dead end. `search_linkable_tasks.php` excludes them and `save_ticket_task.php` refuses them.

### Scope both ends of a read, too

`get_ticket_tasks.php` filters the tasks it hydrates even though the ticket is already gated:

```php
[$tSql, $tArgs] = activeTenantFilter($conn, $analystId, 'tk');
```

A link made before a company was split, or by an all-access analyst, can straddle. The gate on the parent is not evidence about the children — the same reasoning `get_ticket_assets.php` documents.

---

## 6. What is copied, and what deliberately is not

| | |
|---|---|
| **Title** | What was typed |
| **Company** | Inherited from the ticket |
| **Assignee** | Whoever created it |
| **Link back** | `tasks.ticket_id` |
| ~~Priority~~ | **No** |
| ~~Dates~~ | **No** |
| ~~Requester~~ | **No** |

Copying priority or dates makes a second copy of the truth that drifts the moment either side changes, and a task showing a stale priority is worse than one showing none. The link is the connection; the ticket is one click away.

**The assignee changed after review.** It started as unassigned, on the argument that handing work to a person should be deliberate. That is right in the Tasks module and wrong here: raising a task while working a ticket almost always means *"I am going to do this"*, and an unassigned task appears on nobody's list. Reassigning takes one click; noticing an unowned task can take days. The Tasks module keeps its own behaviour — this applies to the ticket path only.

---

## 7. The close warning

Closing a ticket with unfinished tasks **warns and never blocks**, matching [collision detection](Collision-Detection-Developer-Guide).

It costs no request: the strip has already loaded the tasks, and `ticketStatuses` already carries `is_closed`, so `assignStatus()` can answer from what is in memory.

```js
const closing   = ticketStatuses.some(s => s.name === status && s.is_closed);
const openTasks = (tasksForTicket || []).filter(tk => !tk.status_is_closed).length;
```

Two details that matter more than they look:

- **`tasksForTicket` is cleared at the start of every load**, not just on success. Otherwise a failed fetch leaves the previous ticket's tasks in place and the warning reports a count belonging to a ticket the analyst is no longer looking at.
- **If the load failed, the array is empty and the warning simply does not appear.** That is the right way round: a warning that cannot be shown must never become a block that cannot be cleared.

---

## 8. 🐛 The bug this shipped with, and why it was invisible

The first cut of the picker looked completely dead — type, and nothing happened.

`.strip-picker-results` is `display: none` until an `active` class is added:

```css
.strip-picker-results        { display: none; }
.strip-picker-results.active { display: block; }
```

The equipment picker adds it. Mine wrote `innerHTML` and never did, so the results were fetched, rendered and painted into a hidden container. Everything worked except being visible.

A second bug sat behind it: the rows used `.link-search-result`, which is a **Tasks-module** class with no rule in `inbox.css`, so they would have been unstyled even once shown.

> **Two lessons.** Copy the working example's *behaviour*, not just its shape — the class that reveals the container is as load-bearing as the markup. And an end-to-end test that stops at "the endpoint returned the right JSON" would have passed this bug twice: the API was correct throughout, and so was the rendering. Only driving the real page caught it.

The rewrite also removed a genuine escaping bug: the create row's click handler was built by concatenating the typed text into an `onclick` attribute, so a task title containing an apostrophe would have broken it. Handlers are now bound with `data-idx`.

---

## 9. Testing notes

Driving the real page beats asserting on JSON, and this feature is the proof. A same-origin harness that iframes `tickets/index.php`, seeds the session cookie from PHP, then:

1. `loadTicketById(...)` so the strip and its picker host exist
2. `openLinkTaskPicker(...)`
3. sets `input.value` and dispatches a bubbling `input` event
4. **waits out the debounce _and_ the fetch** before asserting

Step 4 is not optional — an early check reported one row where there were two, which looks exactly like a bug and was not one.

Assert on `getComputedStyle(results).display`, not just on `innerHTML`. The whole defect above was content that existed and could not be seen.

Server-side, the differential that matters is the cross-company one: attempt the link as an **all-access** analyst. A test using a company-restricted analyst passes whether or not the explicit company comparison exists, because the scope gate already refuses it — so it proves nothing about the invariant that needed proving.

---

## Related pages

- **[Tickets → Follow-up tasks](Tickets#follow-up-tasks)** · **[Tasks → Linking](Tasks#linking)** — the user-facing side
- **[Linking equipment to tickets](Linking-Equipment-to-Tickets-Developer-Guide)** — the strip pattern this follows
- **[Multi-Tenancy Developer Guide](Multi-Tenancy-Developer-Guide)** — why `NULL` means Default for a task
- **[Mail could only ever be collected from Inbox](Issue-77-Reading-Mail-From-Another-Folder)** — the same-question-answered-twice failure the right-click entry avoids
