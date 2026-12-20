# Task board and subtasks — Developer Guide

**Shipped in 2.10.0 · Asked for by Ed · User-facing page: [Tasks](Tasks) (§ *The Board*, § *Subtasks*, § *The large window*)**

Six changes to the Tasks module that arrived together at the end of 2.10.0: board columns by analyst, subtasks listed under their card, subtasks dragged into order, Start and Due as columns in the task window, tabs that look like tabs with a Documents count, and a personal preference that hides finished subtasks on the board. Checklist re-ordering shipped at the same time and is written up with the rest of that feature: [Checklists on tasks — Developer Guide § Re-ordering](Checklists-on-Tasks-Developer-Guide#re-ordering-checklists-and-steps).

Only one of them touched the schema, and not with a new column: subtask order reuses `tasks.board_position`.

---

## 📁 Files

🗄️ data · 🔌 endpoint · ⚙️ service · 🖥️ UI · 🎨 style · ⚙️👤 preference · 🌐 strings · ❓ help · 🧪 Feature Bingo

| 🎨 | File | What it does | Section |
|---|---|---|---|
| 🔌 | `api/tasks/list.php` | Adds `subtask_items` (the subtask rows) beside the existing `subtasks` counts | [2](#2-subtasks-under-their-card) |
| 🔌 | `api/tasks/get.php` | Subtask query now returns `start_date` too | [4](#4-start-and-due-as-columns) |
| 🔌 | `api/tasks/reorder_subtasks.php` | **New.** Saves a parent's subtask order | [3](#3-dragging-subtasks-into-order) |
| ⚙️ | `includes/services/tasks.php` | `createTask()`: a new subtask goes to the end of its parent's list | [3](#3-dragging-subtasks-into-order) |
| 🖥️ | `assets/js/tasks.js` (v46) | `renderBoardByAnalyst()`, `dropOnAnalystColumn()`, `boardSubtasksHtml()`, `subtaskRowHtml()`, `subtaskHeadHtml()`, `setSubtaskDate()`, `subtaskDrag*()`, `setModalTabCount()` | all |
| 🖥️ | `assets/js/documents.js` (v7), `includes/documents_panel.php` | Dispatches `fd:count` when the documents list has loaded | [5](#5-the-tabs) |
| 🎨 | `assets/css/tasks.css` (v37) | Analyst columns, the tree under a card, the subtask grid, the folder tabs | all |
| ⚙️👤 | `tasks/index.php` | Reads `tasks_board_group` and `tasks_hide_done_subtasks`; prints `window.TASK_BOARD_GROUP`, `window.TASK_HIDE_DONE_SUBTASKS`; the **Columns** toggle | [1](#1-columns-by-analyst), [2](#2-subtasks-under-their-card) |
| ⚙️👤 | `system/preferences/index.php` | *Subtasks on the task board* switch | [2](#2-subtasks-under-their-card) |
| 🌐 | `lang/en/tasks.php`, `lang/en/system.php` | New strings (owed to the other locales) | |
| ❓ | `tasks/help.php`, `system/help/preferences.php` | Board, task panel and Preferences help | |
| 🧪 | `includes/feature_bingo/cards/tasks.php` | `tasks.board_by_analyst`, `tasks.hide_done_subtasks` | |
| 🖥️ | `assets/js/tasks.js` (v56), `tasks/index.php`, `assets/css/tasks.css` (v48) | **Card order** (3.12.0, #191): `setBoardSort()`, `boardDueRank()`, `applyBoardSort()`, `dropWithStatus()`; preference `tasks_board_sort`; `.sidebar-hint` | [7](#7-card-order-by-due-date-3120-191) |
| 🗄️🔌⚙️ | `includes/tasks/boards.php`, `api/tasks/boards.php`, table `task_boards` | **Saved boards** (#441): `taskBoardCleanConfig()`, `taskBoardsFor()`, `taskBoardCanEdit()`, `taskBoardSave()`, `taskBoardDelete()` | [9](#9-saved-boards-after-5190-441) |
| 🖥️ | `assets/js/tasks.js` (v94), `tasks/index.php`, `assets/css/tasks.css` (v69) | `loadTaskBoards()`, `fillBoardPicker()`, `applyBoardFilter()`, `applyBoardView()`, `boardIsChanged()`, `chooseBoard()`, `openBoardForm()`, `saveBoardForm()`, `updateBoard()`, `deleteBoard()`; preference `tasks_board_id` | [9](#9-saved-boards-after-5190-441), [9a](#9a-saved-views-keep-the-view-group-after-680-584) |
| ⚙️🔌 | `includes/services/tasks.php`, `api/tasks/clone.php`, `api/v1/resources/tasks.php`, `assets/js/tasks-ctx-menu.js` (v11), `assets/js/tasks.js` (v93) | **Clone** (#441): `TasksService::cloneTask()`, `apiTasksClone()`, `cloneTask()`; menu item `#ctxClone` | [10](#10-clone-a-task-after-5190-441) |

**What is not touched:** `api/tasks/reorder.php` (the status board's drag), the table, timeline and calendar views, and the REST API. The calendar has its own subtasks switch (`tasks_calendar_subtasks`) and is unaffected.

---

## 1. Columns by analyst

A **Columns** toggle (*Status* | *Analyst*) under *View* in the left panel, written with exactly the same `.sidebar-section` / `.view-toggle` / `.view-btn` markup as the board/list toggle so it looks and behaves like it. The choice is a `user_preferences` row, `tasks_board_group`, whitelisted when read:

```php
// tasks/index.php
if ($__k === 'tasks_board_group' && $__v === 'analyst') { $taskBoardGroup = 'analyst'; }
```

**No columns are stored.** By analyst, the columns are worked out from the tasks in view every time the board draws, because who has work changes as the list is filtered, searched and reassigned:

```js
function renderBoard() {
    if (boardGroup === 'analyst') { renderBoardByAnalyst(); return; }
    // ... the status board, unchanged
}
```

`renderBoardByAnalyst()` groups the visible tasks by `assigned_analyst_id`, puts **your** column first (always present, so you can drag work to yourself when you have none), the rest by name, and *Unassigned* last. Within a column tasks sort by the status board's column order, then `board_position`. Each card gets a status chip in the status's own colour, because the column no longer says what state it is in.

**Dropping a card on another column reassigns it**, and deliberately through the ordinary save:

```js
const ok = await postTaskChange({ id: taskId, assigned_analyst_id: to || null }, 'tasks.board.reassign_failed');
```

`postTaskChange()` posts to `save.php` → `TasksService::updateTask()`, so the analyst-exists check, `task.assigned`, notifications (including the [task email](Notifications#by-email-when-a-task-is-yours)) and workflow events all apply exactly as when the assignee is changed in the panel. A drag-only shortcut that wrote the column directly would have skipped every one of them. The branch sits in the active `endDrag()`; dragging columns and the quick-add **+** stay status-only.

⚠️ **A task can point at an analyst who no longer exists** — deleted, or left behind by old demo data. Ed's real install had 33 such tasks across five ids, and the first build headed their column "#3". The column now reads *Former analyst #id* (`tasks.board.former_analyst`), so the work is visible and the cause is named rather than disguised.

---

## 2. Subtasks under their card

`list.php` already returned `subtasks` — but as **counts** (`{total, done}`), feeding the 3/5 bar. Changing that shape would break every caller, so the rows ride alongside in a new key, one query for the whole board:

```php
$stmt = $conn->prepare(
    "SELECT t.id, t.parent_task_id, t.title, t.start_date, t.due_date,
            ts.is_closed AS status_is_closed,
            tp.name AS priority, tp.colour AS priority_colour,
            a.full_name AS analyst_name
     FROM tasks t
     LEFT JOIN task_statuses   ts ON ts.id = t.status_id
     LEFT JOIN task_priorities tp ON tp.id = t.priority_id
     LEFT JOIN analysts a ON a.id = t.assigned_analyst_id
     WHERE t.parent_task_id IN ({$placeholders})
     ORDER BY t.board_position ASC, t.created_datetime ASC"
);
// ...
$task['subtask_items'] = $subtaskRows[$task['id']] ?? [];
```

`$taskIds` are the parents already in the (company-scoped) list, and a subtask always lives in its parent's company, so this needs no scope predicate of its own.

On the card, `boardSubtasksHtml(t)` draws them:

```js
function boardSubtasksHtml(t) {
    const items = t.subtask_items || [];
    if (!cardFields.subtasks || !items.length) return '';
    if (window.TASK_HIDE_DONE_SUBTASKS && items.every(s => s.status_is_closed)) return '';
    // ... one .task-card-subtask per item, onclick="event.stopPropagation(); openDetailPanel(id)"
}
```

- **It rides on the existing *subtasks* card setting.** Somebody who turned subtasks off the card does not want them back as a list.
- **The click stops at the row** and opens the *subtask*, not the parent.
- **The tree** is pure CSS: each row's `::before` is the trunk (a left border, cut to half height on `:last-child` so it ends at the last branch, like `└`) and `::after` the branch.
- **The preference** `tasks_hide_done_subtasks` (`'on'` / `''`) is a personal setting on **Preferences → Subtasks on the task board**, read by `tasks/index.php` into `window.TASK_HIDE_DONE_SUBTASKS`. The count on the card is unaffected, so a tidied-away list never looks like no subtasks.

---

## 3. Dragging subtasks into order

**Where the order lives.** `get.php` already sorted subtasks `ORDER BY board_position ASC, created_datetime ASC`, and a subtask never appears on the board as a card of its own, so its `board_position` meant nothing. It now means "position among its siblings". No new column.

**The endpoint**, `api/tasks/reorder_subtasks.php`, takes the parent and the full list:

```php
if (!analystCanAccessTask($conn, (int)$_SESSION['analyst_id'], $parentId)) { /* Task not found */ }

$stmt = $conn->prepare("UPDATE tasks SET board_position = ? WHERE id = ? AND parent_task_id = ?");
foreach ($ids as $pos => $id) {
    $stmt->execute([$pos, $id, $parentId]);
}
```

🔒 **The parent is the gate, and `AND parent_task_id = ?` carries it to every row.** The ids come from the browser; an id belonging to another parent — or another company — matches nothing and changes nothing, which is the same pattern `reorder.php` uses with its scope predicate.

**New subtasks go to the end of their parent's list.** `createTask()` used to give every new task the next position in its *status column* — right for a card, arbitrary for a subtask, and after a re-order it could land a new subtask in the middle. Now:

```php
if ($links['parent_task_id']) {
    $posStmt = $conn->prepare("SELECT COALESCE(MAX(board_position), -1) + 1 FROM tasks WHERE parent_task_id = ?");
    $posStmt->execute([(int) $links['parent_task_id']]);
    $boardPosition = (int)$posStmt->fetchColumn();
}
```

**The drag** uses the HTML5 drag events on the row (`draggable="true"`), with one rule that matters: **only the handle starts it**. The handle's `mousedown` sets `data-grab`; `subtaskDragStart()` cancels any drag without it. Otherwise a click with a slight wobble on a title would start dragging the row. A document-level `mouseup` clears a `data-grab` that never became a drag. `subtaskDragOver()` moves the row live under the pointer; `subtaskDragEnd()` posts the order and refreshes the board in the background (it lists subtasks in the same order). A refused save re-opens the task to put the list back as stored.

---

## 4. Start and Due as columns

The subtask row was a flex line with a due badge *or* an "add a due date" picker. It is now a grid, shared with a heading row so the headings sit exactly over their dates:

```css
.subtask-item,
.subtask-head {
    display: grid;
    grid-template-columns: 14px 16px minmax(0, 1fr) minmax(0, 110px) 128px 128px;
    /* handle | tick | name | who | start | due */
}
```

**In a narrow space it becomes two lines** ([#184](https://github.com/edmozley/freeitsm/issues/184)). The fixed parts of that grid add up to about 330px, and the 480px side panel leaves about 440px - so the owner column (grown to its `110px` before `1fr` gets anything) took the rest, and the **name got 0px**. The old `@media (max-width: 700px)` rule never helped, because it measures the *window* and the panel is narrow on the widest screen. So `.subtask-section` is now a **container** and a container query measures the subtask area itself:

```css
.subtask-section { container: subtasks / inline-size; }
@container subtasks (max-width: 600px) {
    .subtask-item, .subtask-head {
        grid-template-columns: 14px 16px minmax(0, 1fr) 118px 118px;
        grid-template-areas:
            "grip tick name name  name"
            "grip .    who  start due";
    }
    /* children placed by :nth-child into those areas */
}
```

The heading row uses the same areas, so *Start* and *Due* sit over the dates on the second line. The large task window keeps the one-line row. The add row (`.subtask-add`) now `flex-wrap`s, every input may shrink (`min-width: 0`), and `input.subtask-add-due` outranks `.subtask-add input` - the equal-looking rule had been cancelling the date boxes' width (Mobile-Friendly-Tasks §20).

Both dates are always `<input type="date">`, so a date can be changed as easily as set. `setSubtaskDate()` posts just that field (`null` when cleared) and, deliberately, **does not call `openDetailPanel()`**:

```js
async function setSubtaskDate(subtaskId, field, input) {
    input.classList.toggle('is-empty', !input.value);
    const ok = await postTaskChange({ id: subtaskId, [field]: input.value || null }, 'tasks.toast.save_failed');
    if (ok) loadTasks();
}
```

Rebuilding the window resets its scroll to the top and puts tabs back on *Details* — the same reason `addSubtask()` appends a row instead of refetching. An empty date is faded (`.is-empty`) so a list of undated subtasks does not look like a form. Below 700px the *who* column is dropped.

`subtaskRowHtml()` is now the one place a row is built: the window's render and `appendSubtaskRow()` (after adding) both use it, so the two can no longer drift — they had, slightly, before.

### The subtask's ID in its row (PR #526, #489)

*PR [#526](https://github.com/edmozley/freeitsm/pull/526) by @cloudcogsio, closing [#489](https://github.com/edmozley/freeitsm/issues/489).* Each row shows the subtask's own task number before its priority and title. Because `subtaskRowHtml()` builds every row, it is one line there, reusing the board card's class:

```js
<span class="subtask-name">
    <span class="task-card-id">#${s.id}</span>
    ${priorityHtml}
    <span class="subtask-title ${s.status_is_closed ? 'completed' : ''}">${esc(s.title)}</span>
</span>
```

`s.id` is the task's integer id, so it needs no escaping. The board card builds its title the same way (`<span class="task-card-id">#${t.id}</span>` in the card template), so the two read alike. The ID sits **inside** `.subtask-name`, not in a grid cell of its own, so the six-column grid above and its two-line container-query layout are unchanged - the number travels with the name.

`.task-card-id` gives a monospace face, `--font-size-xs`, weight 600, `--text-muted` and a `margin-right: 6px` meant for the card title. `.subtask-name` is a flex row with its own `gap: 6px`, so `assets/css/tasks.css` takes the margin off there and stops the number shrinking:

```css
/* The subtask's ID, styled as on the board card; the row's gap does the spacing. */
.subtask-name .task-card-id { margin-right: 0; flex: none; }
```

Cache-busters: `tasks.js?v=88` in `tasks/index.php` (the only page that loads it - `tasks/embedded.php` requires that page), and `tasks.css?v=65` on every Tasks page.

---

## 5. The tabs

The tabs layout already existed (`applyModalTabs()`, per-analyst `tasks_modal_layout`). Two changes:

**They look like tabs.** Each `.tdm-tab` is `flex: 1 1 0` (equal widths whatever the label), raised on `--surface-2` with a border on three sides and `margin-bottom: -1px` over the strip's rule; the active one takes `--surface` and a matching bottom border so it joins the page, with an inset accent line on top. The border width never changes between states, so switching tabs cannot nudge the content by a pixel.

**Documents gets a count.** The other counts are taken when the tabs are built, by counting rows. Documents cannot be: the panel is mounted *after* the tabs exist and loads asynchronously, and it pages (so its row count is not the total). So the documents panel announces its total when it paints:

```js
// assets/js/documents.js, Panel.prototype.paint
this.el.dispatchEvent(new CustomEvent('fd:count', { bubbles: true, detail: { total: this.total } }));
```

and the tab listens on its own panel:

```js
if (t.key === 'documents') {
    panel.addEventListener('fd:count', e => setModalTabCount(btn, e.detail.total));
}
```

`setModalTabCount()` creates, updates or removes the badge, and `appendSubtaskRow()` uses it too, so adding a subtask bumps *Subtasks (n)* without a rebuild. The event is harmless everywhere else the documents panel is used — nobody listens.

---

## 6. Hide done, and which subtasks a card lists (3.9.0, #184)

All browser-side, on the task set `list.php` already returns:

| | Preference (per analyst) | Where |
|---|---|---|
| **Hide done** | `tasks_hide_done` = `on` | `taskMatchesDone()` joins the other `taskMatches*()` in `renderBoard`, `renderBoardByAnalyst` and `renderList`; `buildBoardColumns()` drops the closed statuses' columns |
| **Subtasks on cards** | `tasks_board_subtasks` = `all` / `open` / `none` (unset falls back to the old `tasks_hide_done_subtasks = on` → `open`) | `defaultCardSubtasks()` |
| **One card's own choice** | `tasks_subtask_cards` = JSON `{task id: "show" \| "hide"}`, at most 300, and a choice equal to the default is deleted rather than stored | `cardSubtasks()` → `boardSubtasksHtml()`; the card's count is a `<button>` calling `toggleCardSubtasks()`, with `mousedown` stopped so it never starts a card drag |

"Done" is always `task_statuses.is_closed`, read through `taskIsDone()` - **`Number()`**, because the list endpoint sent it as a number for subtasks and, depending on the driver, the string `"0"` for parent tasks, which JavaScript reads as true. `list.php` now casts both.

`formatDueBadge(date, done)` returns just the date for a done task. Before 3.9.0 the board card and the list's Due column passed only the date, so a task finished late said **Overdue** for ever; every other place (subtask rows, Projects, Watchtower, the API) already checked.

`switchView()` used to clear `.active` from **every** `.view-btn`, which un-highlighted the Status/Analyst switch whenever you changed Board/List; it now only touches `.view-btn[data-view]`.

## 7. Card order by due date (3.12.0, #191)

Asked for in [#191](https://github.com/edmozley/freeitsm/issues/191). **Card order → Manual / Due date** in the left panel, stored per analyst as `user_preferences.tasks_board_sort` = `due` (anything else, or unset, is Manual). `tasks/index.php` reads it into `window.TASK_BOARD_SORT`; `setBoardSort()` saves it with `saveTaskPreference()` and redraws. No schema change and no new endpoint.

**It is a display order only.** `applyBoardSort(list, tiebreak)` sorts one column's tasks in the browser, after the `taskMatches*()` filters, in both `renderBoard()` (status columns) and `renderBoardByAnalyst()`. `board_position` - the manual order everyone shares - is never written from it, which is why switching back to Manual restores the board exactly and why one analyst's choice never moves anyone else's cards.

The order comes from `boardDueRank(t)`, a three-part key compared in turn:

| | Part | Values |
|---|---|---|
| 1 | Done? (`taskIsDone()`) | open `0`, done `1` - a done task is never "overdue", so it goes last |
| 2 | Has a due date? | yes `0`, no `1` |
| 3 | The due date | `YYYY-MM-DD`, compared as text |

Overdue → today → future needs no special case: it is ascending date. Equal keys fall to the `tiebreak` comparator (the analyst board passes its status order, so there the date decides and status only breaks a tie), then to the index the task arrived at - an explicit stable sort, so ties keep the manual order. `boardTodayYmd()` is the viewer's own calendar day, the same day `formatDueBadge()` calls "today".

**Dragging while sorted by due date** (`moveDrag()` / `endDrag()`):

- No insertion line is drawn - where a card is dropped does not decide where it sits.
- A drop in the **same column** is a no-op: it redraws and makes **no** server call.
- A drop in **another column** calls `dropWithStatus()` with only the moved card, at the end of that column's manual order (`max(board_position) + 1` among top-level tasks in the new status).

`dropWithStatus(movedTaskId, newStatus, movedFrom, positions)` is the server half of a drop (checklist question for a completing drop → `reorder.php` → `loadTasks()`), split out of `endDrag()` so the manual and due-date drops share it. The analyst board's drop (`dropOnAnalystColumn()`) only reassigns and is unchanged.

`switchView()` hides `#boardSortSection` outside the board, like the other board-only toggles.
## 8. Links between tasks (after 5.19.0, #441)

Design and decisions: [Tasks-Boards-and-Links-Design](Tasks-Boards-and-Links-Design). User side: [Tasks - Linked tasks](Tasks#linked-tasks-after-5190-441). Everything is in `includes/tasks/links.php`; the session endpoint is `api/tasks/links.php`, REST is in `api/v1/resources/tasks.php`, the test `tests/task-links.php` (17).

**Two tables, one idea.** *Waits for / blocks* is `task_dependencies` - the Projects finish-to-start table (3.3.0), now usable on any task, so the plan and the board show the same thing. The other four kinds live in the new `task_links` (`task_id`, `other_task_id`, `kind`), one row per link, read from both ends. A person picks the word from the task they are on; it maps to a stored kind and a direction:

```php
const TASK_LINK_CHOICES = [
    'relates'      => ['relates', false],
    'duplicates'   => ['duplicates', false],
    'duplicated'   => ['duplicates', true],
    'cloned_from'  => ['clones', false],
    'cloned_to'    => ['clones', true],
    'causes'       => ['causes', false],
    'caused_by'    => ['causes', true],
    'waits_for'    => ['dep', false],
    'blocks'       => ['dep', true],
];
```

*Relates to* reads the same either way, so it is stored one way round - otherwise "A relates B" and "B relates A" would be two rows:

```php
            // "relates" reads the same from both ends: one row whichever way it was made.
            if ($kind === 'relates' && $from > $to) [$from, $to] = [$to, $from];
```

Loops of *waits for* are refused with a walk over everything the other task waits for, transitively (the project version only looked inside one project):

```php
function taskDependencyLoops(PDO $conn, int $a, int $b): bool
{
    $seen = [$b => true]; $frontier = [$b];
    $q = $conn->prepare("SELECT depends_on_id FROM task_dependencies WHERE task_id = ?");
    for ($i = 0; $frontier && $i < 500; $i++) {
        $next = [];
        foreach ($frontier as $t) {
            if ($t === $a) return true;
            $q->execute([$t]);
            foreach ($q->fetchAll(PDO::FETCH_COLUMN) as $n) { $n = (int)$n; if (!isset($seen[$n])) { $seen[$n] = true; $next[] = $n; } }
        }
        $frontier = $next;
    }
    return isset($seen[$a]);
}

```

**The completion rule.** Every way of completing a task - `TasksService::saveTask()`, `moveTask()`, `api/tasks/reorder.php`, `toggle_subtask.php` - already calls `ChecklistsService::assertTaskCompletionAllowed()`. The blocked rule lives there, so no path can miss it:

```php
        // GH #441: every completion path (save, move, reorder, subtask tick) calls this
        // gate, so the "waits for an open task" rule lives here too. Off unless
        // Tasks -> Settings -> Involved -> "A task cannot be completed while a task it
        // waits for is open" is ticked.
        require_once __DIR__ . '/../tasks/links.php';
        taskAssertNotBlocked($conn, $taskId);
```

`taskAssertNotBlocked()` does nothing unless `tasks_block_completion` is `1` (Tasks -> Settings -> Involved; default off, because project dependencies never stopped completion before).

> ⚠️ **TRAP:** a new completion path must call `assertTaskCompletionAllowed()`, or it skips both the checklist and the blocked rule.

**The board** gets its icons from `taskLinkSummary()` - one query per list for the whole visible set (`task_links` on `api/tasks/list.php` rows), never one per card.

**REST:** `GET/POST /tasks/{id}/links`; each link carries `via` (`dependency` or `link`) and its `id`, deleted with `DELETE /tasks/{id}/dependencies/{id}` or `/links/{id}`. (A single `/links/{key}` route with a `dep-5` key could not be checked by the OpenAPI drift test, which probes path ids with a number.)

## 9. Saved boards (after 5.19.0, #441)

Design and decisions: [Tasks-Boards-and-Links-Design](Tasks-Boards-and-Links-Design) (question 1: shape **a** - "different boards ARE filtered views", @pappas81). User side: [Tasks - Several boards](Tasks#several-boards-after-5190-441). Rules in `includes/tasks/boards.php`, the session endpoint `api/tasks/boards.php` (GET the boards plus the analyst's teams; POST `save` / `delete`), the UI in `tasks/index.php` + `assets/js/tasks.js`, the test `tests/task-boards.php` (15 since #584).

**One table, no copies of tasks.** `task_boards` holds `name`, `owner_id`, `visibility` (`private` / `team` / `public`), `team_id` and `config` - a small JSON document. It is modelled on saved table views (`includes/table_views.php`): like them it holds no data, so it needs no company column, and a board naming a tag or project the reader cannot see just shows nothing for it.

**The config is never stored as sent.** Everything goes through one cleaner, on save and again on read, so an old or hand-edited row can never feed odd values into the page:

```php
function taskBoardCleanConfig(array $c): array
{
    $statuses = array_values(array_unique(array_filter(array_map('intval', (array)($c['statuses'] ?? [])), fn($i) => $i > 0)));
    $project = (string)($c['project'] ?? '');
    if ($project !== '' && $project !== 'none') $project = (string)max(0, (int)$project);
    return [
        'statuses' => $statuses,
        'filter'   => ($c['filter'] ?? '') === 'all' ? 'all' : 'my',
        'tag'      => (string)max(0, (int)($c['tag'] ?? 0)) === '0' ? '' : (string)(int)$c['tag'],
        'project'  => $project === '0' ? '' : $project,
        // GH #589: starters & leavers tasks - all (''), hidden, or only them
        'jml'      => in_array($c['jml'] ?? '', ['hide', 'only'], true) ? $c['jml'] : '',
        'view'     => taskBoardCleanView($c['view'] ?? null),   // GH #584, §9a
    ];
}
```

**Who sees a board** is one `WHERE`: your own, everyone's, and a team board for a team you are in (`analyst_teams`). Saving a team board checks the team is one of yours - otherwise anyone could post a board into any team's list:

```php
    if ($vis === 'team') {
        $teamId = (int)($in['team_id'] ?? 0);
        if (!in_array($teamId, taskBoardTeams($conn, $analystId), true)) throw new InvalidArgumentException('Choose one of your own teams.');
    }
```

Changing or deleting is `taskBoardCanEdit()`: the owner, or an administrator. `includes/analyst_lifecycle.php` lists `task_boards.owner_id` as *personal*, like saved table views: when the owner is deleted or anonymised their boards go with them (an Everyone board someone else relies on can be saved again by them first).

**The page.** `loadTaskBoards()` runs before `buildBoardColumns()` at start-up, so the remembered board (`user_preferences.tasks_board_id`, printed as `window.TASK_BOARD_ID`) shapes the first paint; a board since deleted is forgotten. A board's filter is not a second filter system - it is poured into the same controls a person would set by hand, so every view (board, list, calendar, timeline) and every existing filter path keeps working:

```js
function applyBoardFilter(b) {
    currentFilter = b.config.filter === 'all' ? 'all' : 'my';
    currentFilterTeamId = null; currentFilterAnalystId = null;
    document.querySelectorAll('.filter-btn').forEach(x => x.classList.toggle('active', x.dataset.filter === currentFilter));
    const team = document.getElementById('teamFilter'); if (team) team.value = '';
    const an = document.getElementById('analystFilter'); if (an) an.value = '';
    currentTagFilter = b.config.tag || '';
    currentProjectFilter = b.config.project || '';
    const tf = document.getElementById('tagFilter'); if (tf) tf.value = currentTagFilter;
    const pf = document.getElementById('projectFilter'); if (pf) pf.value = currentProjectFilter;
}
```

The columns are the only thing the board changes in the drawing itself, after the Hide done rules (#442, #460) have had their say:

```js
    // GH #441: a saved board shows only its own columns.
    const saved = activeBoard();
    if (saved && saved.config.statuses.length) cols = cols.filter(s => saved.config.statuses.includes(Number(s.id)));
```

> ⚠️ **TRAP:** `buildBoardColumns()` already has a `board` variable (the board element) - the saved board is `saved`. Calling it `board` again is a redeclaration and the whole script stops parsing.

**Save** starts from what is on screen - the ticked columns are the ones currently drawn - so "set it up, then Save" is all a person has to do. Before Database Verification creates `task_boards`, the endpoint answers `ready: false` and the saved view picker stays hidden.

**Not included (stage 2):** boards with their own status lists (shape b), drag-to-reorder within a board's own column order, and REST endpoints for boards (they are a screen preference, like saved table views).

## 9a. Saved views keep the View group (after 6.8.0, #584)

Asked by @Dr4inder on [#584](https://github.com/edmozley/freeitsm/issues/584), with a mock-up and three questions answered with his own suggestions (decisions: [Tasks-Boards-and-Links-Design](Tasks-Boards-and-Links-Design#decisions)). User side: [Tasks - View and Filter](Tasks#view-and-filter-and-what-a-saved-view-keeps-after-680-584). Test: `tests/task-boards.php` (15).

**No schema change.** A board's `config` is JSON, so the View group goes in as one more key, cleaned like the rest. A view saved before 6.8.0 has no `view` key and the cleaner returns `null` for it, which the page reads as "leave the View settings as they are":

```php
function taskBoardCleanView($v): ?array
{
    if (!is_array($v)) return null;
    return [
        'mode'      => ($v['mode'] ?? '') === 'list' ? 'list' : 'board',
        'group'     => ($v['group'] ?? '') === 'analyst' ? 'analyst' : 'status',
        'hide_done' => !empty($v['hide_done']),
        'sort'      => ($v['sort'] ?? '') === 'due' ? 'due' : 'manual',
        'subtasks'  => in_array($v['subtasks'] ?? '', ['all', 'open', 'none'], true) ? $v['subtasks'] : 'all',
    ];
}
```

**Choosing a view applies it once, then it is just preferences.** `applyBoardView()` sets the five variables and their buttons, and saves each as the analyst's preference exactly as clicking them would - without each setter's redraw, because `chooseBoard()` redraws once after. On page load only the filter is re-applied:

```js
    // Only the filter on load. TRAP: not the view settings - those are already this
    // analyst's remembered preferences, which hold any change made since choosing the
    // view; re-applying the saved ones here would quietly undo it on every reload.
    if (activeBoard()) applyBoardFilter(activeBoard());
```

**"Changed - not saved" is computed, never stored.** `boardIsChanged()` compares what is on screen with the chosen view - the filter always (a team or analyst picked by hand counts), the View settings only for a view that has them. It runs from the top of `renderBoard()` and `renderList()`, because every setter ends in one of those - one hook instead of one per control:

```js
function boardIsChanged() {
    const b = activeBoard();
    if (!b) return false;
    const f = currentBoardFilter();
    if (currentFilter !== 'my' && currentFilter !== 'all') return true;
    if (f.filter !== b.config.filter || f.tag !== String(b.config.tag || '') || f.project !== String(b.config.project || '')) return true;
    const v = b.config.view;
    if (!v) return false;
    const now = currentBoardView();
    return ['mode', 'group', 'hide_done', 'sort', 'subtasks'].some(k => now[k] !== v[k]);
}
```

**Update this view** (`updateBoard()`) posts the same `save` with the view's own name, columns, visibility and team, and the screen's filter and View settings - the API needed nothing new.

**The sidebar stays flat.** The two group headings are `.sidebar-section` elements of their own, not wrappers:

> ⚠️ **TRAP:** keep every child of `.tasks-sidebar` a flat `.sidebar-section`. `mobile.css` (LAYER 25g) shows only `> .sidebar-section--view` on the phone strip and hides the rest by that child selector, so a wrapper div - or a bare heading - would put its whole group on the strip. The phone's filter sheet (LAYER 25h) shows the sections in order, so the headings appear there with no phone CSS at all.

> ⚠️ **TRAP:** the **&#8943;** menu opens *leftward* (`right: 0`). The sidebar scrolls (`overflow-y: auto`, which clips sideways too), so a menu opening right is cut off and adds a scrollbar - the first try did exactly that.

**A bug found on the way.** The remembered view (`tasks_board_id`) had never come back on reload since #441: `tasks/index.php` read it in the loop but its `IN (...)` list did not fetch it. Added to the list; the remembered view now opens next time, as the help always said.

| File | What changed |
|---|---|
| `includes/tasks/boards.php` | `taskBoardCleanView()`; `view` in `taskBoardCleanConfig()`; messages say "view" |
| `tasks/index.php` | Sidebar as View / Filter; picker + &#8943; menu + changed marker; `tasks_board_id` in the preference query |
| `assets/js/tasks.js` (v94) | `currentBoardView()`, `currentBoardFilter()`, `boardIsChanged()`, `refreshBoardChanged()`, `applyBoardView()`, `toggleBoardMenu()`, `updateBoard()`, `postBoard()` |
| `assets/css/tasks.css` (v69) | `.sidebar-group-heading`, `.board-pick-row`, `.board-menu*`, `.board-changed` |
| `lang/en/tasks.php` | `boards.*` wording (Default, View name...), `boards.menu` / `save_new` / `update` / `edit_menu` / `updated` / `changed` / `changed_title`, `board.group_label` = Columns by, `help.boards` |
| `tests/task-boards.php` | 3 new checks (keeps, cleans, updates in place) |

## 9b. The Starters & leavers filter (after 7.0.1, #589)

A [Starters & leavers](Starters-and-Leavers) case is **one parent task** (`jml_cases.parent_task_id`) with its steps as subtasks, so a busy month of joiners fills the board. The sidebar's **Starters & leavers** filter - All tasks / Hide / Only - is built exactly like the Project filter: the endpoint marks the tasks, the browser filters, and a saved view keeps the choice.

**The endpoint marks both the case task and its steps** (`api/tasks/list.php`), in a separate read so a board on an install without `jml_cases` (before Database Verification) still loads:

```php
$jst = $conn->prepare("SELECT parent_task_id, kind FROM jml_cases WHERE parent_task_id IN ($ph)");
$jst->execute($jIds);
$caseKind = [];
foreach ($jst->fetchAll(PDO::FETCH_ASSOC) as $j) $caseKind[(int)$j['parent_task_id']] = (string)$j['kind'];
foreach ($tasks as &$tk) {
    $tk['jml_kind'] = $caseKind[(int)$tk['id']] ?? $caseKind[(int)($tk['parent_task_id'] ?? 0)] ?? null;
}
```

`jml_kind` is `starter`, `mover` or `leaver` - a step inherits its case's kind through `parent_task_id`, which matters on the calendar and timeline, where subtasks are listed on their own.

**The browser filters** (`assets/js/tasks.js`) - `taskMatchesJml()` sits beside `taskMatchesProject()` in every filter chain (the board columns, the Done count, the list):

```js
function taskMatchesJml(t) {
    if (currentJmlFilter === 'hide') return !t.jml_kind;
    if (currentJmlFilter === 'only') return !!t.jml_kind;
    return true;
}
```

**Shown only when it can matter:** `refreshJmlFilter()` hides the section unless a loaded task belongs to a case - or a saved view has it switched on, so it can still be seen and cleared. An install that does not use Starters & leavers sees no change.

**Saved views:** `currentBoardFilter()` sends `jml`, `boardIsChanged()` compares it, `applyBoardFilter()` sets it, and `taskBoardCleanConfig()` keeps only `hide` / `only` (anything else is all) - see the cleaner in section 9.

| File | Change |
|---|---|
| `api/tasks/list.php` | `jml_kind` on each task |
| `includes/tasks/boards.php` | `jml` in `taskBoardCleanConfig()` |
| `tasks/index.php` | the `#jmlFilterSection` select |
| `assets/js/tasks.js` (v95) | `currentJmlFilter`, `taskMatchesJml()`, `setJmlFilter()`, `refreshJmlFilter()`; `jml` in the saved-view functions |
| `lang/en/tasks.php` | `sidebar.jml`, `filter.jml_all` / `jml_hide` / `jml_only`, `help.board_jml_589` |
| `tests/starters.php` | the list marks the case and its steps; a view keeps `hide` / `only` |
| `tests/task-boards.php` | the cleaned config now includes `jml` |

**Design decisions (2026-12-20):** a dropdown like the Project filter, not two switches - it is the same kind of choice and sits in the same place. The default is All tasks (today's behaviour); it is a per-view choice, not a module setting, because it is one person's or one view's way of looking at the board. The filter does not wait for the parked question of whether a case should be one task with a checklist rather than subtasks (#589) - it is useful either way.

## 10. Clone a task (after 5.19.0, #441)

Stage 3 of the [design](Tasks-Boards-and-Links-Design). User side: [Tasks - Clone a task](Tasks#clone-a-task-after-5190-441). One service method, `TasksService::cloneTask()` in `includes/services/tasks.php`, behind `api/tasks/clone.php` (the right-click menu) and `POST /tasks/{id}/clone` (REST, `tasks.create`, answers 201 with the new task). Test: `tests/task-clone.php` (10).

**Through `createTask()`, never a raw `INSERT ... SELECT`.** The copy and each subtask are made by the same private method a new task uses, so they get the default status, a board position at the end of the column, the company rules, a history entry and the `task.created` workflow event - exactly like a task typed in by hand. Only the project and stage are written directly afterwards, because `createTask()` does not take them and the copy sits in the same company as the original:

```php
        // The project and stage it sat in - same company, so copied as they are.
        if (!empty($src['project_id'])) {
            $conn->prepare("UPDATE tasks SET project_id = ?, project_stage_id = ? WHERE id = ?")
                 ->execute([(int)$src['project_id'], $src['project_stage_id'] ?: null, $newId]);
        }
```

**An assignee who has left is dropped, not refused.** `createTask()` rejects an inactive analyst, which would make an old task impossible to clone; the copy is new work, so it goes unassigned instead:

```php
        $active = $conn->prepare("SELECT 1 FROM analysts WHERE id = ? AND is_active = 1");
        $assignee = function ($id) use ($active) {
            if (empty($id)) return '';
            $active->execute([(int)$id]);
            return $active->fetchColumn() ? (int)$id : '';
        };
```

**The link** is the stage 1 `taskLinkAdd($conn, $ctx, $newId, $taskId, 'cloned_from')` - so it is checked for company and access like any other link, and lands in both histories.

> ⚠️ **TRAP:** no transaction around the clone. `createTask()` fires `task.created`, and a workflow it starts can open its own transaction - PDO cannot nest them. Everything that could refuse (company scope through `loadTaskRow()`, "a subtask is cloned with its parent") is checked before the first row is written.

**The menu.** `#ctxClone` in `tasks/index.php` starts hidden; `tasks-ctx-menu.js` (v11) shows it only when the page passes `onClone` and the task has no parent. The board passes `onClone: id => cloneTask(id)`; the table and timeline pages do not, so they show no Clone.
## The traps

- **A status changed outside `saveTask()` must be announced** ([#266](Issue-266-Dragging-A-Task-Told-Nobody)). The board drag (`api/tasks/reorder.php`) and the REST move (`TasksService::moveTask()`) write the status themselves. Notifications, emails and workflows all hang off `WorkflowEngine::dispatch()`, so both call `TasksService::announceStatusMove($conn, $taskId, $oldStatusId, $newStatusId, $completing)` after their commit - `task.status_changed`, `task.completed` when open -> closed, then the calendar. It returns early when the status did not change, so a reorder within a column announces nothing. A new path that changes a task's status must call it too.

- **Do not change the shape of `subtasks` in `list.php`.** It is counts, read by the card bar and the table. Rows are `subtask_items`.
- **`board_position` means two things - and the Projects Plan no longer borrows it.** For a top-level task, its place in a status column; for a subtask, its place among siblings. Until 3.9.0 the Plan tab sorted by it too, so moving a card on this board reshuffled a project's stages; the Plan now has its own `tasks.project_position` ([#184](https://github.com/edmozley/freeitsm/issues/184), see [Projects schema](Projects-Internals-2-Schema)). Any code that re-packs positions must keep the `parent_task_id IS NULL` / `= ?` split (`moveTask()` re-packs only `parent_task_id IS NULL` rows; `reorder.php` is only ever sent the cards in a status column).
- **Reassigning from the board must go through the save.** It is tempting to write `assigned_analyst_id` directly in the drop handler; that would silently skip notifications, the task email and workflows.
- **Never rebuild the task window for a small edit.** Dates, ticks and new subtasks update in place; `openDetailPanel()` is for opening a task.
- **Never write `board_position` from the due-date order** (#191). It is the shared manual order; a display sort that saved itself would rearrange everyone's board. A due-date drop sends only the moved card, and only when it changes column.
- **Any new count that arrives late needs an event**, not a count at build time — see Documents.

---

## How it was verified

On a throwaway database and worktree (never Ed's real data), through the real endpoints and a headless-Chrome harness on the real page:

| Check | Result |
|---|---|
| Three subtasks created under one parent | positions 0, 1, 2 among siblings |
| `reorder_subtasks.php` with `[4,2,3,5]` where 5 is another task's | 4, 2, 3 re-ordered; task 5 untouched |
| `list.php` `subtask_items` | in the stored order; counts unchanged |
| Board | three rows under the card, 12px, tree lines drawn; clicking the first opened **that subtask** |
| Task window | heading row *Start Date / Due Date*; start column aligned across rows |
| Drag by handle (first row to the end) | stored order `One, Two, Three` |
| Drag not started on the handle | `dragstart` cancelled |
| Due date changed in place | saved; still on the *Subtasks* tab |
| Tabs | six tabs, all 207px wide; *Subtasks 3*, *Documents 2* (two links attached) |
| Preference on, all subtasks done | list hidden, count still *3/3*; a parent with an open subtask still lists it |
| Preferences page | switch renders, ticked from the stored value |

---

## Related

- [Tasks](Tasks) — the user-facing page
- [Checklists on tasks — Developer Guide](Checklists-on-Tasks-Developer-Guide) — including re-ordering checklists and steps
- [Notifications](Notifications) — the task-assigned email a board reassignment can trigger
- [People on a task — Developer Guide](People-on-a-Task-Developer-Guide) — the owner/involved model a board column is grouped by
- [Attached documents — Developer Guide](Attached-Documents-Developer-Guide) — the documents panel that now reports its count
