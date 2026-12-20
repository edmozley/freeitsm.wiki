# Working on a task without leaving the page - Developer Guide

*[#556](https://github.com/edmozley/freeitsm/issues/556), raised by @BWS-Support. User page: [Tasks - working on a task without leaving the page](Tasks#working-on-a-task-without-leaving-the-page-556). Design and decisions: [Task-Work-In-Place-Design](Task-Work-In-Place-Design). Guide with screenshots: [PDF](https://github.com/edmozley/freeitsm/wiki/guides/Task-Work-In-Place-Guide.pdf).*

One shared side panel opens the **real** Tasks editor beside any page. It is not a second editor: it frames `tasks/embedded.php?host=tasks`, the page the [#219](https://github.com/edmozley/freeitsm/issues/219) full panel and a ticket's [Work tab](Tasks-on-Tickets-Developer-Guide) already use, so every field saves through the Tasks endpoints with the Tasks permissions, and Tasks itself did not change at all.

## Files

| File | What |
|---|---|
| `assets/js/task-side-panel.js` | `TaskSidePanel.open()`, `.attach()`, `.close()`, `.isOpen()` |
| `assets/css/task-side-panel.css` | The panel and overlay; full screen under 768px |
| `assets/js/starters-view.js` | Attached to the case; the "mark the case done?" offer |
| `assets/js/projects-view.js`, `projects-timeline.js` | Attached to `#prjPage`; `window.PrjOpenTask` for the timeline's row click |
| `assets/js/change-management.js` | `loadChangeTasks()` - the new Tasks section on a change |
| `api/tasks/list.php` | `filter=change&change_id=` (same company and visibility rules as every filter) |
| `assets/js/inbox.js` | `openTicketTaskInPlace()` for task pills |
| `tests/task-side-panel.php` | The wiring guard (CI) |

Host pages load `task-side-panel.css?v=1` and `task-side-panel.js?v=1`: `starters/view.php`, `projects/view.php`, `change-management/index.php`, `tickets/index.php`. The strings are `common.task_panel.*`.

## The panel

```js
TaskSidePanel.open(taskId, { onChanged(taskId), onClosed(taskId, changed) })
TaskSidePanel.attach(containerEl, { onChanged, onClosed })
```

`attach()` is how most hosts use it: every ordinary link to a task inside the container (`tasks/?task=N` or `tasks/index.php?task=N`) opens the panel instead. A modified or middle click is left alone - a new tab is a deliberate choice:

```js
if (e.defaultPrevented || e.button !== 0 || e.ctrlKey || e.metaKey || e.shiftKey || e.altKey) return;
```

The app's base URL comes from the script's own `src` (`.../assets/js/task-side-panel.js`), so no host has to pass it.

### Messages - from our frame, on our origin, only

```js
window.addEventListener('message', e => {
    const frame = document.getElementById('tspFrame');
    const m = e.data;
    if (!frame || e.source !== frame.contentWindow || e.origin !== location.origin || !m) return;
    if (m.type === 'freeitsm:task-embed:leave-result' && waiters[m.requestId]) {
        waiters[m.requestId](!!m.canLeave);
        delete waiters[m.requestId];
        return;
    }
    if (m.type !== 'freeitsm:task-embed') return;
    if (m.event === 'ready') { ready = true; clearTimeout(readyTimer); }
    if (m.event === 'changed') {
        changed = true;
        clearTimeout(changeTimer);
        const id = taskId;
        changeTimer = setTimeout(() => { if (typeof opts.onChanged === 'function') opts.onChanged(id); }, 400);
    }
    if (m.event === 'closed') finish();   // the editor's own Close has already asked
});
```

- **`changed`** is the bridge's existing "a write succeeded" ([task-embed-bridge.js](Tasks-on-Tickets-Developer-Guide)). The design proposed carrying the progress in it; it does not need to - the host re-reads its own data (the case, the project, the change's task list, the ticket's pills), which already holds the progress. So the bridge, and with it Tasks, stayed untouched. Debounced 400ms: ticking three steps quickly is one re-read.
- **Closing asks the frame first** (`freeitsm:task-embed:leave`): the bridge flushes the description's pending save, waits for writes in flight and asks to Discard anything unsaved. No answer in 15 seconds counts as yes, so a broken frame cannot trap the panel open. Escape and the overlay go through the same `close()`.
- **No `ready` in 10 seconds** (no access, Tasks off, an error page): the panel says so, with **Open in Tasks**, instead of staying blank.

## Permissions

`embedded.php?host=tasks` checks the task by Tasks' own rule:

```php
if (($_GET['host'] ?? '') === 'tasks') {
    try {
        if (!$taskId || !analystCanAccessTask(connectToDatabase(), (int)$_SESSION['analyst_id'], $taskId)) {
            http_response_code(404);
            exit;
        }
```

So company scope, members-only projects ([#585](https://github.com/edmozley/freeitsm/issues/585)) and Read only access are exactly as in Tasks. The host pages only draw task links for analysts with Tasks (`PRJ_TASKS`, `CHG_SHOW_TASKS`, the case's `can.tasks`, the ticket's `ticketModuleOn('tasks')`).

## The hosts

**Starters & leavers** - attached to `#jmlCase`. `onChanged` reloads the case (the progress bar moves). `onClosed` with something changed reloads it and, when the case is open and every step is done, calls the case's own `onAct('done')` - the existing confirm ("Mark this case as done?"), never automatic, asked once per set of steps.

**Projects** - attached to `#prjPage` (plan, next tasks, tools, timeline labels). The timeline's row click navigated in code, so it now calls `window.PrjOpenTask(id)` when the panel is there. Each save runs `refresh()`.

**Changes** - had no list of its tasks at all. `loadChangeTasks()` draws one (status, `n of m subtasks done`, assignee) from `api/tasks/list.php?filter=change&change_id=…&archived=include`, hidden when empty, and attaches the panel to it.

**Tickets** - the pill's click goes through `openTicketTaskInPlace()`: the workspace's Work tab when the workspace is on (unchanged), otherwise the panel.

> **TRAP:** `loadTicketTasks()` empties the pills *before* it fetches. A save in the panel after the analyst has moved to another ticket must not call it, or it blanks that ticket's pills. `openTicketTaskInPlace()` reloads only while `currentEmail.ticket_id` is still the ticket the panel was opened from.

## Tests

- `tests/task-side-panel.php` (22, files only, in the Web exposure Action): every host loads the panel; it opens the real editor, which checks the task by `analystCanAccessTask`; it asks the frame before closing; it checks every message's frame and origin; it writes nothing itself; modified clicks are left alone; the change filter exists.
- On the test install's screens (headless Chrome), the acceptance criteria: a starter case with 7 steps ticked from the case page, its progress moving 0 → 3 → 7 of 7 without a reload, the offer to close shown and the case closed; a project task's three-item checklist filled and the task completed from the plan, the plan showing it done; a change's task opened and a subtask ticked, the change's list moving 0 → 1 of 2; a ticket's pill opening the panel. The existing `task-embed-bridge.php` (14), `task-embedded-workspace.php` (13), `task-form-embed.php` (9) and `project-task-visibility.php` (25) all pass.
- Found while testing, not changed: completing a step whose checklist is unfinished uses the browser's native `confirm()`/`alert()` (`confirmChecklistCompletionById()` in `assets/js/tasks.js`). It works for people; a headless test has to answer it.

## Design decisions

See the [design page](Task-Work-In-Place-Design#decisions).
