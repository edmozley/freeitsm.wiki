# Tasks

**Folder**: `tasks/`

Kanban-style task management for tracking internal work — separate from tickets, which represent end-user-raised issues. Tasks are for the IT team's own work: project follow-ups, admin items, things spawned out of a ticket but tracked separately.

<img width="600" height="350" alt="tasks_1" src="https://github.com/user-attachments/assets/50c1a896-3c93-4a39-941a-949a5b23d361" />

Tasks can **repeat** — daily, weekly, monthly or yearly, on chosen weekdays, on a day of the month including the last, or on a named weekday such as the third Monday — either when you complete the last one or on a fixed schedule. See [Repeating tasks](Recurring-Tasks).

> 🔴 A repeat set to a **fixed schedule** needs `cron/task_recurrence.php` running. Without it nothing is created and nothing warns you — see [Scheduled tasks](Scheduled-Tasks).

The **Table** view opens a task from the **open** icon at the start of each row, or **Open** on the right-click menu: the panel the Calendar and Timeline use slides in over the table, so the filters, sort and scroll position stay put. It is a quick look (status, dates, assignee, the description) with an **Edit** button that turns it into the **full task** in the same panel - the board's own editor, with subtasks, checklists, forms and comments. To always get the full task from the Table, Calendar and Timeline, choose **The full task** under **Preferences → Opening a task** (per analyst; the quick look is the default). Its launch icon goes to the task on the board. Developers: the full task is `tasks/embedded.php?host=tasks` in a frame - the ticket workspace's embedded editor with no ticket, checked by `analystCanAccessTask()` - and `TasksQuickPanel` asks it before closing (`freeitsm:task-embed:leave`), so an unsaved edit is never dropped. Ctrl- or middle-click the icon to open the full task in a new tab. Clicking a cell still edits it in place ([#219](https://github.com/edmozley/freeitsm/issues/219)). Developers: the open link is the shared table engine's `rowOpen` option (`assets/js/data-table.js`) - a real link, with a plain click handed to `onOpen` - so any other table can have one; `tests/data-table-row-open.php` covers it.

The **Table** view supports [saved views](Saved-Table-Views): save the columns, sort and filters under a name, share it with a team or everyone, and set one as the view the table opens with.

## Views

The same tasks are presented through four views. A change made in one is reflected in all of them.

- **Board** (`tasks/`) — a Kanban board with **one column per status** (see below), drag-and-drop card movement, and drag-to-reorder columns
- **List** (`tasks/`, View toggle) — a sortable table; click any column header to sort, click again to reverse
- **Calendar** (`tasks/calendar/`) — a month grid placing tasks by due date, coloured by status
- **Timeline** (`tasks/timeline/`) — a Gantt-style chart, one bar per task from start date to due date

## The Board

### Columns are statuses

The board generates **one column per active status** from Settings → Statuses, in display order, each headed with the status's colour. Adding a status adds a column — there is no separate "column" concept. The three hardcoded To Do / In Progress / Done columns were replaced by this dynamic model, so custom statuses (e.g. *Blocked*, an *Icebox*) get their own column and nothing silently falls off the board.

### Or columns by analyst (2.10.0)

**Columns → Analyst** in the left panel, under View, shows one column per person with tasks in view instead - yours first, *Unassigned* last - and each card carries a chip with its status. **Dragging a card to another person's column assigns the task to them**, through the same save as changing the assignee in the panel, so notifications and workflow events behave the same way. A task still assigned to an analyst who no longer exists sits under *Former analyst #id* rather than disappearing.

The choice is per analyst and remembered (`user_preferences.tasks_board_group`); nothing in the schema changed. Dragging columns to reorder them and the quick-add **+** are status features, so they are off in this mode. How it is built: [Task board and subtasks — Developer Guide](Task-Board-and-Subtasks-Developer-Guide#1-columns-by-analyst).

### Card order: manual or by due date (3.12.0)

**Card order** in the left panel, under View, chooses how cards sit inside each column:

- **Manual** (the default) - the order cards were dragged into. This order is shared: everyone sees the same one.
- **Due date** - overdue work first, then work due today, then the rest by date; tasks with no due date come after those, and done tasks after everything open. Tasks with the same due date keep their manual order between them. On the board by analyst the date decides and status only breaks a tie.

Due date is a personal view (`user_preferences.tasks_board_sort`). It orders the display only - the shared manual order (`tasks.board_position`) is never rewritten, so switching back to Manual shows it exactly as it was. While sorted by due date, dragging a card to **another column** still moves it (it joins the end of that column's manual order); dropping it in the **same column** changes nothing, because its place there is decided by its date. To rearrange cards within a column, switch to Manual. Changing a task's due date moves its card straight away. How it is built: [Task board and subtasks — Developer Guide](Task-Board-and-Subtasks-Developer-Guide#7-card-order-by-due-date-3120-191).

### Several boards *(after 5.19.0, [#441](https://github.com/edmozley/freeitsm/issues/441))*

One board does not suit every kind of work - quick "status is the data" jobs (*Waiting on supplier*) sit badly beside tasks full of forms and subtasks. A **saved board** is a name, the columns it shows and its filter, over the same tasks:

On screen these are called **saved views** (since [#584](https://github.com/edmozley/freeitsm/issues/584), below).

1. Set the board up the way you want it: the **View** settings (Board or List, columns by, Hide done, card order, subtasks on cards) and the **Filter** (**My Tasks** or **All Tasks**, a **Tag**, a **Project**).
2. At the top of **View** in the left panel, click **&#8943;** beside the list and choose **Save as new view**.
3. Give it a name, tick the **Columns** it should show (the ones on screen are ticked to start with) and choose who sees it - **Only me**, **A team** (one of your own teams) or **Everyone**.
4. **Save**. It is chosen straight away.

Choosing a view from the list shows only its columns, with its filter and its View settings; **Default** is the board as the View settings describe it, with every column. The view you last chose opens next time (a personal preference). **Update this view**, **Edit...** and **Delete** are in the **&#8943;** menu on views you own; an administrator can change anyone's. Deleting a view never touches a task.

Boards are views, not separate piles of tasks: a task appears on every board whose filter and columns it fits, and statuses, reports, workflows and the REST API work exactly as before. A board naming a tag or project you cannot see simply shows nothing for it. Nothing changes for anyone until they save a board.

![Saving a board: its name, the columns it shows and who sees it](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/441-board-form.png)

![A saved board chosen: only its columns, with its filter](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/441-board.png)

How it is built: [Task board and subtasks - Developer Guide §9](Task-Board-and-Subtasks-Developer-Guide#9-saved-boards-after-5190-441).

#### View and Filter, and what a saved view keeps *(after 6.8.0, [#584](https://github.com/edmozley/freeitsm/issues/584))*

> 📘 Walk-through with screenshots: [Access for someone else, approvers and saved views - how it works (PDF)](https://github.com/edmozley/freeitsm/wiki/guides/Access-For-Someone-Else-And-Approvers.pdf), section 8.

The left panel is in two groups. **View** decides *how* tasks are shown: the saved view picker, Board or List, **Columns by** (Status or Analyst), **Hide done**, **Card order** and **Subtasks on cards**. **Filter** decides *which* tasks: My or All, Team, Analyst, Project, Contractor, Tag, and the **Archived** link at the bottom. The phone's filter sheet has the same two groups.

- **A saved view keeps the View settings too.** Save one with *Hide done* on and choosing it turns *Hide done* on. Views saved before 6.8.0 keep only their columns and filter and leave the View settings as they are, until you update them.
- **Changed - not saved.** Change any setting while a view is chosen and *Changed - not saved* appears under the list. **&#8943; &rarr; Update this view** keeps the change (the name, columns and sharing stay); choosing the view again puts it back as it was. Nothing saves itself.
- **Columns** only apply on the board with columns by **Status**. By Analyst, and in the List, the view's filter and View settings apply.

| Before | After |
|---|---|
| ![The left panel before: Board, View, Columns, Filter, Show mixed together](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/584-before.png) | ![The left panel after: a View group with the saved view and its menu, then a Filter group](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/584-view-menu.png) |

![On a phone, the filter sheet with the same View and Filter groups](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/584-phone.png)

Why it works this way: [Tasks-Boards-and-Links-Design - Decisions](Tasks-Boards-and-Links-Design#decisions). How it is built: [Developer Guide §9a](Task-Board-and-Subtasks-Developer-Guide#9a-saved-views-keep-the-view-group-after-680-584).

Drag a **column header** left or right to reorder the columns — this rewrites the underlying `task_statuses.display_order` (via `reorder_task_statuses.php`), so the board and the Settings tab stay in sync.

### Cards

- **Drag** a card to another column to change its status, or up/down within a column to reorder. Dropping into a *Closed* status stamps the completion time. A drag to another status tells the people on the task and runs workflows, exactly as changing the status from its menu does; reordering within a column tells nobody. *(Before [#266](Issue-266-Dragging-A-Task-Told-Nobody), dragging told nobody.)*
- **New** *(3.13.0, [#185](https://github.com/edmozley/freeitsm/discussions/185))* — at the right of the action row under the module header, on every Tasks view (Board, List, Calendar, Timeline, Table). It asks for a title, creates the task in the default status assigned to you, and opens it. Hidden for Read only access.
- **Quick create** — the `+` on a column header opens an inline box; type a title, press Enter, and the task is created in that column's status, assigned to you.
- **Right-click** any card for a context menu — assign analyst, assign team, change status, change priority, or create a subtask — without opening the card.
- **Configurable card fields** — Settings → Card chooses which extras each card shows: assignee initials, team, start date, due date, a description excerpt (first 250 chars), subtask progress, and a linked-item indicator. **Priority** is chosen separately, below.
- **Subtasks under the card** *(2.10.0)* — a task's subtasks are listed beneath its card like branches of a tree, ticked or not, with a due date when one is set and not yet done. **Click a subtask to open it** (not its parent). They ride on the same *subtask progress* card setting as the 3/5 bar. Which ones are listed is each analyst's choice ([#184](https://github.com/edmozley/freeitsm/issues/184)): **Subtasks on cards** in the sidebar (also in Preferences) is **All**, **Open** — only the ones still to do — or **None**, just the count. **Click a card's count** (e.g. *1/4*) to show or hide that one card's subtasks whatever the setting; both are remembered. *Open* replaced the older Preferences switch *Hide them once all are complete*, and anybody who had that on starts on *Open*.

### Priority on a card

Requested in [discussion #108](https://github.com/edmozley/freeitsm/discussions/108). **Settings → Card** offers four placements for a task's priority, rather than a simple on/off:

| Placement | What appears |
|---|---|
| **Hidden** | Nothing |
| **Dot** | A coloured dot — the default |
| **Dot and name** | The dot, with the priority's name beside it |
| **Left edge** | A coloured stripe down the left side of the card |

The choice follows the task everywhere it is drawn — the board, the timeline, and the subtask list inside a task — so all three read the same way. The list view is the one exception: it always shows the dot and the name, because that view is a table with a column headed *Priority*.

A **live preview** sits under the options, built from the real card markup so it cannot drift from the board. It previews **your own default priority**, so you see your names in your colours.

The colour is the one set against each priority under **Settings → Priorities**. Nothing is derived from the priority's *name*, so renaming or translating your priorities — or adding new ones — keeps the indicator working. This was not always true: see [the priority dot was invisible if you had renamed your priorities](Issue-108-Priority-Dot-Invisible-When-Renamed).

### Search

A search box at the top of the sidebar filters the board and list **as you type**, matching task title and description (and tag names, if enabled). Multi-word queries are AND-matched. Filtering is client-side on the loaded task set, so it is instant.

**Hide done** *(3.9.0, [#184](https://github.com/edmozley/freeitsm/issues/184))* — a tick in the sidebar's **Show** section leaves out every task in a closed status, on the board and the list. On the status board the closed columns (*Done*, *Cancelled*) went too until 5.13.0, which kept them ([#442](https://github.com/edmozley/freeitsm/issues/442)); 5.17.0 makes it a setting ([#460](https://github.com/edmozley/freeitsm/issues/460)) - see below. Remembered per analyst, like Board/List. A done task never shows **Overdue** or **Due today** anyway — before 3.9.0 the card and the list said *Overdue* for a task finished late.

### The task ID and the details card *(5.8.0)*

*[#405](https://github.com/edmozley/freeitsm/issues/405), built by @cloudcogsio.*

- **Every task shows its number.** Board cards show `#ID` before the title, so does each row of a task's **Subtasks** list, the List view has an ID column (sorted as a number), and the Table offers **ID** under Columns - so "can you look at task 214?" is quick to find and quick to quote back.
- **Company in the Table.** With more than one company, the Table's Columns drawer also offers **Company**, so "All companies" can show which company each task belongs to. Both are hidden until you turn them on.
- **Hover for details.** Rest the pointer on a task in the Calendar (Month or Week) or on a Timeline bar or task name, and a card shows its number, status, priority, assignee, team, project, contractor, dates (with Overdue), subtask progress, tags and the start of the description. It stays inside the window, and does not appear while you drag a bar or on a touch screen. The Day view already lists these details, so it has no card.

Review: [Task ID and hover card - review](Tasks-ID-And-Hover-Card-PR-Review). Internals: [Task ID, Company column and the hover card - Developer Guide](Tasks-ID-And-Hover-Card-Developer-Guide).

## Calendar View

A month grid (Monday-first) with prev / next / today navigation and a status-colour legend. How a **multi-day task** (start date earlier than due date) is drawn is configurable per-install in Settings → Calendar:

| Mode | Behaviour |
|------|-----------|
| **Deadline chip** (default) | One chip on the due date only — tidiest |
| **Spanning bar** | One continuous bar across the range, wrapping at week rows, lane-stacked so bars never overlap |
| **Every day** | A chip in every day cell the task covers |

A task with only a due date always shows as a single chip whatever the mode. Clicking a task deep-links to the board with its panel open (`?task=N`).

## Timeline View

A Gantt-style chart. Each task with at least one date is a horizontal bar from its start date to its due date (a due-date-only task is a single-day bar). Rows group by **assignee**, **status**, or flat; a dashed marker shows today; the task-name column and date header stay put while scrolling; and a zoom control switches the day-column width.

## Detail Panel

A slide-in panel; every field auto-saves the moment it changes (no save button):

- **Title**, **Status**, **Priority** — status/priority dropdowns are built from the configured lookups
- **Assignee** and **Team**
- **Start Date** and **Due Date** — together they define the span shown on the calendar and timeline
- **Estimate (hours)** *(3.3.0)* — how long the work should take. Optional; [Projects](Projects#estimates-and-capacity) reads it for estimate-against-logged and the Capacity page
- **Tags** — a type-to-filter picker (see below)
- **Description** — TinyMCE rich text. *(5.12.0, [PR #450](Task-Description-Article-Picker-PR-Review))* To link a Knowledge article, select the words, click **Link**, then the folder icon beside *URL*, and pick the article - only articles you may read are listed, and the icon is there only if you can open Knowledge. The link works from the board, the Table, Calendar and Timeline, and inside a ticket's Work tab
- **Links** — searchable attach of related tickets / changes
- **Subtasks** and **Comments**
- **Work starts / Work ends** and **All day** — when the task is *planned* for. Naive wall-clock values: a 2pm slot reads 2pm for everybody, exactly like a ticket's scheduled work
- **Time** — how long the work actually took, as many sittings as it needed, each with a note, totalled. A parent also shows the total *including its subtasks*. Unlike the fields above, these are real instants and convert to each reader's timezone

The delete button removes the task and all its subtasks (with confirmation). An occurrence of a repeat can be refused deletion, or kept as **Removed** in its evidence - see Settings → Evidence.

### Work, forms and procedures *(#190)*

With **Settings → Checklists → Forms on tasks** on, a task can need forms from the Forms module - Required, Required (warn) or Optional - filled in for that occurrence, with a shared draft, linked automatically and checked before the task completes. A repeating task's occurrences each start unanswered. See [Forms on tasks](Forms-on-Tasks). A **Work** section (the Work tab, in the tabs layout) brings the task's instructions, Knowledge **procedures** (whose text is kept when the task is completed), checklists and forms together with progress and **Complete** - see [The Work view](Task-Work-View).

### History *(#181)*

A **History** tab (or section, in the panel) lists everything that happened to the task, newest first: who created it - a person or the repeat - status changes, **who completed it**, reopening, due-date, start-date and assignee changes, skips, checklists attached and removed, and every checklist step tick, untick, value and result. It cannot be edited, and it outlives the task. See [Repeating task evidence](Repeating-Task-Evidence).

### Panel or large window

The panel slides in from the right by default, which keeps the board visible behind it. The **expand** button in its corner swaps to a **large, nearly full-screen window** that lays the same content out in two columns — description, subtasks and comments on the left, the short fields down a narrow right-hand column, the title across the top. It collapses back the same way.

The choice is **remembered per analyst** and can also be set at *System → Preferences → Opening a task*. Both write the same `tasks_detail_view` preference, so they always agree. Below 1100px the window falls back to a single column, and on a phone it fills the screen. In the **tabs** layout (the button beside expand), the Details tab fits as many fields to a row as the window allows - six on a wide screen - with the people involved, tags, checklist, repeats and the description each on a full row, so the description is on screen without scrolling *(3.9.0)*.

### Right-click a card

Most of the panel is reachable without opening the task:

| | |
|---|---|
| **Open** | Opens the task in whichever view you prefer |
| **Assign to me** | One click, no submenu |
| **Involve me** / **Stop being involved** | Follow a task without owning it ([People on a task](People-on-a-Task)); not shown on your own tasks |
| **Assign analyst / team**, **Change status / priority** | Submenus built from the configured lookups |
| **Due date** | Today, tomorrow, next Monday, or clear it |
| **Log time** | Opens the task with the cursor in the minutes box. Absent where Settings → Time excludes that kind of task |
| **Create subtask**, **Copy link**, **Delete** | Delete names the task and asks first |

### Live updates *([#267](https://github.com/edmozley/freeitsm/issues/267))*

The board and the open task catch up with other people's changes within about 15 seconds; a card being dragged, an open menu or a field being typed in is never redrawn from under you. See [Live updates](Live-Updates).

### Changed by a workflow *([#274](https://github.com/edmozley/freeitsm/issues/274))*

A [workflow](Workflows#task-workflows-and-their-ticket-274) can set a task's status, give it an owner or add a comment. A comment from a workflow shows as written by **System**, and the task's **History** says a workflow made the change, naming it. Completing a task from a workflow follows the same rules as completing it yourself: required checklist steps or forms set to block stop it.

## Tags

Multi-value labels for cross-cutting themes — e.g. *Security*, *ISO*, *Environment* (seeded as defaults). Status answers "what stage?", priority "how urgent?", and a tag "what is this *about*?" A task can carry any number of tags.

Tags are managed in **Settings → Tags** (each a name + colour). Five **Display options** there govern tagging:

- **Allow new tags from a task** — off = a fixed, governed vocabulary (tags added only in Settings); on = analysts can create tags inline from the task picker
- **Card chips** — coloured tag chips on board/list cards
- **Sidebar filter** — a tag filter dropdown in the board/list sidebar
- **Search matching** — the search box also matches tag names
- **Calendar & timeline** — small tag dots on task bars in those views

## Subtasks

Two-level hierarchy (a subtask is a `tasks` row with a `parent_task_id`). Parent cards show a progress indicator (e.g. *3/5*) and, since 2.10.0, list the subtasks themselves (see *Cards* above).

Inside the task, each subtask is a row: a **⋮⋮ handle**, the tick box, its **number** (`#215`), its priority and title, who has it, and its **Start** and **Due** dates in two columns that line up down the list. Where that does not fit — the side panel, a phone — each subtask takes two lines: its name across the full width, then who has it and the two dates under their headings ([#184](https://github.com/edmozley/freeitsm/issues/184): before 3.9.0 the side panel squeezed the name out entirely).

- **Each subtask shows its number** before its name, in the same small grey type as the `#ID` on a board card (PR #526, by @cloudcogsio, [#489](https://github.com/edmozley/freeitsm/issues/489)). A subtask is a task in its own right, with its own number, so that is the number to quote - "task 215 is waiting on the supplier" - without opening the subtask to find it.
- **Tick** the box to complete it; **click** the row to open the subtask.
- **Change a date in place.** Saving one does not rebuild the window, so you stay where you were (and on the *Subtasks* tab, if you use tabs).
- **Drag a row by its handle** to change the order. The board lists them in the same order. Only the handle starts a drag, so clicking a row or selecting its text behaves as before.
- **Adding one**: type a title, optionally give a start and a due date, press Enter or **Add**. A new subtask goes to the bottom of the list.

How it is built: [Task board and subtasks — Developer Guide](Task-Board-and-Subtasks-Developer-Guide).

**Subtasks or a checklist?** A subtask is a piece of work with its own owner and due date. A [checklist](Checklists-and-SOPs#-using-one-on-a-task) is the steps of one job, ticked off by whoever is doing it - and it can stop the task being completed until its Critical steps are done. Checklists on tasks are off until switched on (see Settings below).

## Linking

A task can be attached to:

- **A ticket** — when a ticket leads to follow-up work (*"order the replacement PSU"*)
- **A change** — pre-implementation prep tied to a [change request](Change-Management)
- **A contract** — work carried out under a support agreement

A task belongs to **at most one** ticket. A ticket, though, can have as many tasks as it needs — the link is a column on the task, so several tasks can point at the same ticket.

### From the ticket (discussion #83)

Tickets show their tasks, and can create them. In the **Links** bar at the top of a ticket — the same bar that holds problems, changes, equipment and CMDB objects — choose **Link to… → Task**:

- **One box does both jobs.** Typing searches your existing tasks *and* offers to create a task with exactly what you typed. You see the near matches as you type, which is what stops a second copy of a task that already exists.
- **A task created here is assigned to you** and takes the ticket's company, so it lands on your own list and alongside that client's work.
- **The pill shows progress** — `☐` while outstanding, `☑` once done, and a fraction such as `2/5` when the task has subtasks.
- **Right-click a ticket in the list** and choose *Link to task…* to attach one without opening the ticket.
- **The ✕ unlinks, it does not delete.** The task stays in the Tasks module; deleting is done from the task itself.
- **Closing a ticket with unfinished tasks warns you**, but never blocks — the outstanding work is often somebody else's by then.

> A task and the ticket it is attached to must belong to the **same company**. That holds even for staff who can reach both, because a scope check alone would happily let one client's task be attached to another's ticket. See [Multi-Tenancy Progress](Multi-Tenancy-Progress).

### From the change or contract

The link is visible **from the task**, in its detail panel. Changes and contracts do not yet list the tasks attached to them — only tickets do. That is the obvious next step if it turns out to be wanted.
### Linked tasks *(after 5.19.0, [#441](https://github.com/edmozley/freeitsm/issues/441))*

Under **Links** in a task, **Linked tasks** connects it to other tasks. Pick what the link means, then type the other task's number or title:

| From this task | The other task reads |
|---|---|
| **Relates to** | Relates to |
| **Waits for** | Blocks |
| **Duplicates** | Duplicated by |
| **Causes** | Caused by |
| **Cloned from** | Cloned to |

- Each link shows on **both** tasks, with the right word for each, and is written in both tasks' **history**. The × removes it from both.
- Same company only; a task cannot link to itself; a loop of *waits for* (A waits for B, B waits for A) is refused.
- **On the board**, a card waiting for an open task shows &#9940;; a card with other links shows &#128279; and how many.
- **Waits for** is the same link the [project plan](Projects) uses - one idea, wherever it was made.
- **Tasks -> Settings -> Involved -> A task cannot be completed while a task it waits for is open** turns the warning into a rule, on every way of completing a task (the panel, dragging to a done column, the REST API). Off by default, as before.
- *Parent / child* is [subtasks](#subtasks), as always. REST: [REST API: Tasks - Links](REST-API-Tasks#-links-between-tasks-after-5190-441).

![Linked tasks in a task: waits for, causes, relates to - and the row to add one](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/441-links-panel.png)

![Board cards: the task waiting for an open one shows the red sign, the others a link count](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/441-cards.png)

Several boards (saved board views) are the next stage - [design](Tasks-Boards-and-Links-Design).

### Clone a task *(after 5.19.0, [#441](https://github.com/edmozley/freeitsm/issues/441))*

Right-click a task on the board and choose **Clone** for a fresh copy of the same work - handy for jobs that come round again with the same steps and people. The copy opens straight away and is linked **Cloned from** the original (the original reads **Cloned to**).

| Copied | Not copied |
|---|---|
| Title, description, priority, team, start and due dates, estimate, tags | Comments, time logged, history, forms, files |
| The assignee (if they are still active) | Other links, the repeat, the contractor |
| The ticket, change or contract it belongs to; its project and stage | The status - the copy starts in the first status |
| Its subtasks, re-made as new open steps | |

A subtask is cloned with its parent, so the menu does not offer Clone on a subtask. REST: `POST /tasks/{id}/clone`.

![Clone in the right-click menu](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/441-clone-menu.png)

## Filtering

Every view shares the sidebar filters:

- **My Tasks** / **All Tasks**
- **Team**
- **Analyst**
- **Tag** (when the sidebar-filter tag option is enabled)
- **Project** (3.2.0) - All projects, Not in a project, or one project; shown only when a task on the board belongs to a project
- **Starters & leavers** *([#589](https://github.com/edmozley/freeitsm/issues/589))* - All tasks, **Hide starters & leavers** or **Only starters & leavers**. Each [Starters & leavers](Starters-and-Leavers) case is one task with its steps as subtasks, so a few cases at once can fill the board; Hide takes the case and its steps off it. Shown only when a task on the board belongs to a case, and kept by a [saved view](#several-boards-after-5190-441), so a team can keep a view without them. All tasks is the default, so nothing changes until someone picks it.

**Hide done** leaves out every task in a closed status. On the board the Done columns stay, empty, with a count of what is hidden, so a card can still be dragged into them *([#442](https://github.com/edmozley/freeitsm/issues/442))*. Where those empty columns cost the open work its width, **Tasks → Settings → Archive → With Hide done on, the Done and Cancelled columns** can be set to **Leave the board**: Hide done then drops them, and the number of hidden tasks shows beside the switch - *Hide done (12)*. A task is still finished from its right-click menu (**Status**) or its panel. The setting is for everyone; **Stay on the board** is the default *([#460](https://github.com/edmozley/freeitsm/issues/460), by @Dr4inder)*. Code: `taskHideDoneColumns()` in `includes/task_archive.php`, `hideDoneDropsColumns()` and `updateHideDoneCount()` in `assets/js/tasks.js`; test `tests/tasks-hide-done-columns.php`. Full detail: [Tasks: what Complete sets, and Hide done's columns - Developer Guide](Tasks-Board-Settings-5-16-Developer-Guide).

## Archiving done tasks *([#442](https://github.com/edmozley/freeitsm/issues/442))*

A done or cancelled task can leave the board without being deleted:

- **By hand:** **Archive** from its right-click menu, or the archive button on a Done column, which archives every task the column shows (it asks first, with the count).
- **By itself:** a set number of days after it was finished - **Tasks → Settings → Archive**: Never, or 7 to 365 days (30 unless you change it).

**Archived** in the sidebar lists them for the current filter, searchable by number or title, with **Restore** to put one back. A restored task stays on the board for another full period. Reopening a task brings it back too.

Archiving only tidies the board and the list (and the table, calendar and timeline). The task keeps its history, still counts in the evidence report and its project, and its links and follow-ups still open it. How it works: [Archiving done tasks - Developer Guide](Tasks-Archive-Developer-Guide).

## Projects (3.2.0)

A [project](Projects)'s work items are ordinary tasks, so they stay on this board for the people doing them. A card that belongs to a project shows a chip with the project's name in its colour, and the task window has a **Project** field for top-level tasks (a picker for analysts who can open Projects, plain text for everyone else). Deleting a project never deletes its tasks. See [Projects](Projects#project-tasks-are-ordinary-tasks).

## Contractors (3.3.0)

When an outside firm does the work, give the task to a **contractor**: in the task window, **Contractor** is a supplier from [Contracts](Contracts) and **Contact there** is a person at that supplier (optional). The **Assignee** stays the person here who owns the task and chases them. Choosing a contractor needs access to Contracts; anyone who can see the task sees the firm's name.

**Hiding the contractor fields** *(4.9.0)*. Under **Tasks -> Settings -> Involved -> Contractor fields on tasks**, choose *Hide* - for the whole install, or per company. The Contractor and Contact there fields and the sidebar Contractor filter disappear from the task screen; the assignee stays. A task that already has a contractor still shows it, read-only, with a note, and saving anything else on the task never touches it. This only tidies the task screen: Projects and the REST API can still assign contractors. To switch contractors off entirely, turn off the Contracts module. **With many companies** *(after 5.19.0, [#398](https://github.com/edmozley/freeitsm/issues/398))*: the per-company table lists only the companies with their own setting, says how many others follow the setting above, and has *Give a company its own setting* (search by name, Add) and **Remove** on each row - as on Tickets -> Settings.

The card shows the firm (and person), and a **Contractor** filter appears in the left panel once any task has one: one firm, **With a contractor** or **Not with a contractor**. Projects can email the person at the firm when they are given a task and when it is due - off unless someone turns it on. See [Projects - Contractors](Projects#contractors-330).

## Account *(5.1.0)*

For a task in a project, when your finance department's [chart of accounts](Chart-of-Accounts) is in FreeITSM, the task window shows **Account**: where the time logged on the task counts. **Change** sets one account, or a split by percentage - *70% Computer Equipment, 30% Professional Services* - with a running total that turns green at 100%. Remove every row to go back: a task to the project's account for time, a subtask to its parent's.

- **A subtask uses its parent's** unless it has its own - set it once per piece of work.
- **Changing it later:** the note under the field says what happens, from **Projects → Settings → Budget → When a task's account changes** - *all of its time moves* (the default) or *only time logged from then on*.
- Changing it needs the right to change the project. The change goes in the project's History.

Where the time ended up shows on the project's Budget tab, under **Time by account**. See [Projects → Accounts](Projects#accounts-510).

## Settings

`tasks/settings/` has these tabs:

| Tab | Configures |
|-----|-----------|
| **Statuses** | Workflow states (= board columns) — name, colour, display order, default, *Closed* flag, active flag |
| **Priorities** | Priority bands — name, colour, default. The colour set here is the colour drawn on cards, the timeline and subtasks |
| **Calendar** | Multi-day render mode — deadline chip / spanning bar / every day |
| **Card** | Which extra fields appear on board cards, and how priority is shown — hidden, dot, dot and name, or a left-edge stripe |
| **Tags** | The tag list, plus the five tag display options |
| **Time** | Where scheduled work and time entries are offered: tasks, subtasks, both, or nowhere |
| **Involved** | Whether each person on a task ticks off their own part (GH #89) |
| **Checklists** | Whether tasks can carry checklists from the Checklists module (off by default, 2.10.0) - see [Checklists on tasks](Checklists-and-SOPs#-using-one-on-a-task) |
| **Archive** | When done tasks archive themselves - Never, or 7 to 365 days after they were finished (#442) - see [Archiving done tasks](#archiving-done-tasks) |
| **Evidence** | Whether a completed task's checklist can still change, whether an occurrence of a repeat can be deleted, the status a skipped occurrence moves to, and who can run the evidence report (#181) - see [Repeating task evidence](Repeating-Task-Evidence#6-settings---tasks--settings--evidence) |

Module options (`tasks_calendar_span_mode`, `tasks_card_fields`, `tasks_tag_settings`, `tasks_time_scope`, `tasks_collaborator_completion`, `tasks_checklists_enabled`, `tasks_evidence_*`, `tasks_archive_after_days`) are stored as keys in the shared `system_settings` table.

## Read only access *(#181)*

Tasks can be granted at the **Read only** level (System → Module access), like Change Management and Forms: the person can open every task and its history and change nothing. With the **Run the evidence report** permission that makes an **Auditor** role. See [Repeating task evidence](Repeating-Task-Evidence#7-an-auditor-role).

## Internationalisation

The whole module — PHP pages and JavaScript — runs through the shared i18n system. Strings resolve through `t('tasks.*')`, with `lang/<locale>/tasks.php` files for **all 24 supported locales** and per-key fallback to English. The active language follows the analyst's interface-language preference. Date formatting follows the page locale, so month and weekday names localise too.

## Help Guide

`tasks/help.php` — a built-in scroll-spy guide (reachable from the **Help** link in the module header) covering the board, list, calendar, timeline, the task panel, tags and settings.

## Watchtower Integration

Overdue and due-today counts appear on the [Watchtower](Watchtower) attention dashboard so unfinished work surfaces alongside open tickets and pending changes.

## Contracts Integration

The Contracts module's view page has *Create Task* and *Add to Calendar* buttons that open inline modals — they prefill sensible defaults from the contract (title, description, due date = notice date or end date, assignee = contract owner) and link the new task back to the contract via `contract_id`. See [Contracts](Contracts).

## Key Tables

| Table | Purpose |
|-------|---------|
| `tasks` | Core task record (subtasks are rows with `parent_task_id`; `tenant_id` is the owning company, `NULL` = Default) |
| `task_statuses` | Status lookup — drives the board columns |
| `task_priorities` | Priority lookup |
| `task_comments` | Threaded comments |
| `task_tags` | Tag lookup (name, colour) |
| `task_tag_map` | Task ↔ tag many-to-many junction |
| `task_boards` | *(#441)* Saved boards - name, owner, who sees it (`private` / `team` + `team_id` / `public`), and `config` (JSON: status ids, my/all, tag, project) |
| `task_links` | *(#441)* Links between tasks other than *waits for* (that is `task_dependencies`) |
| `task_time_entries` | Time recorded against a task — one row per sitting. Mirrors `ticket_time_entries` |
| `tasks.archived_datetime` / `restored_datetime` | *(#442)* Archived by hand / brought back - [developer guide](Tasks-Archive-Developer-Guide) |
| `tasks.assigned_supplier_id` / `assigned_contact_id` | *(3.3.0)* The contractor doing the task - a supplier and a person there (`suppliers`, `contacts`); `includes/task_contractors.php` |

---


## Completing a task (5.16.0)

*Developers: [Tasks: what Complete sets, and Hide done's columns - Developer Guide](Tasks-Board-Settings-5-16-Developer-Guide).*

Two things finish a task in one click: the **Complete** button in a task's Work view, and the **tick box** on a subtask. Both set the status chosen under **Tasks → Settings → Statuses → Completing a task sets**.

Left on **Automatic** it is the first closed status in your order - *Done* on a standard install, as it always was. Choose one if you reorder your statuses: before this setting, moving *Cancelled* above *Done* made them cancel tasks instead (GH [#495](https://github.com/edmozley/freeitsm/issues/495)). The board's right-click menu used to have **Mark complete / Reopen** too; it was removed, because it saved the same field as **Status**, which lists every status with the current one ticked - as the table and timeline menus always did.

For developers: `TasksService::completeStatusId()` is the one rule (chosen, if still an active closed status; otherwise the first closed by `display_order`). `get_task_statuses.php` flags that status `is_completion`, which the Work view (`completeFromWork()` in `tasks.js`) looks for; `api/tasks/toggle_subtask.php` asks the service directly. Tested by `tests/tasks-complete-status.php`.

## Reading tasks: the shared read functions *(after 6.0.2)*

The first module moved to the [MCP expansion design](MCP-Expansion-Design): the questions people ask about tasks are answered by `TasksService` (`includes/services/tasks.php`), and every door asks it - the Tasks screen's task view (`api/tasks/get.php`), and the MCP and Talk tools `my_tasks`, `tasks_due`, `task_summary` ([MCP Server](MCP-Server)).

| Function | Answers |
|---|---|
| `canRead($conn, $reader, $taskId)` | May this reader see this task? (get.php's gate) |
| `listFor($conn, $reader, $f)` | Tasks for a reader - `who` mine (assigned or collaborating) / team / any, open only unless `include_done`, by `due` (overdue, today, week) or within `days`; archived left out as on the board. Returns `total` and the first page |
| `summaryFor($conn, $reader, $taskId)` | One task: header, plain-text description, subtasks, collaborators, project and stage (named only if the reader may see the project), ticket by number (only if the reader may open it), the latest history |

A **reader** is `['analyst_id' => int, 'company_scope' => ?int[]]`. `company_scope` narrows - an API key limited to some companies - and is cut back to the analyst's own companies inside, so no caller can widen it:

```php
public static function canRead(PDO $conn, array $reader, int $taskId): bool
{
    if ($taskId <= 0) return false;
    [$cSql, $cArgs] = readerCompanySql($conn, $reader, 't.tenant_id');
    $st = $conn->prepare("SELECT 1 FROM tasks t WHERE t.id = ? $cSql");
    $st->execute(array_merge([$taskId], $cArgs));
    return (bool)$st->fetchColumn();
}
```

`readerCompanySql()` / `readerCompanyScope()` are in `includes/tenancy.php`; the REST API's `apiEffectiveCompanyScope()` now delegates to the same function.

> ⚠️ **TRAP:** a task is seen by whoever Tasks lets see it - its company. A task on a members-only project is **not** hidden by the project (Projects internals §8), so these reads must not hide it either, or the AI would disagree with the board. Only the project's name is held back.

Test: `tests/mcp-task-tools.php` (37) - see [Developer tests - integrations](Developer-Tests-Integrations).

## Working on a task without leaving the page (#556)

*In the next release - [#556](https://github.com/edmozley/freeitsm/issues/556). Step-by-step with screenshots: [Working on a task without leaving the page (PDF)](https://github.com/edmozley/freeitsm/wiki/guides/Task-Work-In-Place-Guide.pdf).*

On a **Starters & leavers case**, a **project** (plan, timeline, lists), a **change** and a **ticket**, clicking a task opens it in a panel on the right of the page instead of taking you to Tasks.

- It is the **same task window** as in Tasks: subtasks, checklist, forms, evidence, comments, status and **Complete**, with the same permissions (read only if you cannot edit the task). One task, one place - whatever you do here is on the task in Tasks.
- The page behind **updates as you work**: a case's progress bar, a project's plan, a change's task list, a ticket's task pills.
- **Open in Tasks** at the top of the panel goes to the task in Tasks; **Ctrl-click** or a middle click on a task still opens it in a new tab.
- Closing never loses work: a save in progress is waited for, and anything unsaved is asked about.
- On a **Starters & leavers case**, closing the panel with every step done **offers** to mark the case done - it never closes on its own.
- A **change** now lists its linked tasks (status and subtasks done), only when it has some.
- On a **ticket**, with the workspace switched on, a task opens in the workspace's Work tab as before.
- On a **phone** the panel fills the screen.

Nothing to switch on. Internals: [developer guide](Task-Work-In-Place-Developer-Guide).

## Related pages

- [Projects](Projects) - plans, phases and health built on top of tasks

- [Task board and subtasks — developer guide](Task-Board-and-Subtasks-Developer-Guide) — columns by analyst, subtasks under cards, re-ordering, the date columns, the tabs and their counts
- [Time on tasks — developer guide](Time-On-Tasks-Developer-Guide) — how the scheduled slot and the time entries are built, and the traps in the way
- [Tasks on tickets — developer guide](Tasks-on-Tickets-Developer-Guide)
- [Record previews](Record-Previews) — the **ⓘ** beside a task's linked ticket or change
- [Scheduled work in your own calendar](Ticket-Calendar-Sync#4-tasks) — putting a task's work slot or its due date into Outlook, and what changes come back
- [Timezones and time handling](Timezones-and-Time-Handling)

## One ticket, one change

A task links to **at most one ticket and one change** — `tasks.ticket_id` and `tasks.change_id` are single columns, not join tables. The search boxes stay visible once something is linked and offer to link one *instead*, and choosing a different record asks first, naming what would be unlinked.

The same warning appears from the other end: attaching a task that already belongs to another ticket **moves** it, so the Tickets picker marks such a row *currently on TICKET-x* and asks before doing it. Both sides of the relationship confirm, because it is one event and they should not disagree about whether it is worth confirming.

---

## The large window: one page, or tabs

A task opens in the side panel by default; the ⤢ button in its header switches to a **large window**, and remembers which you prefer.

Inside the large window there is a second button, offering two shapes for the same task:

| Layout | What it does | |
|---|---|---|
| **Two columns** | The description, subtasks and comments down the left, the short fields stacked on the right. | *the default* |
| **Tabs** | Details · Subtasks · Time · Comments · Links · Documents. | |

A task carries a lot now — its fields, the people [involved](People-on-a-Task), tags, a description, repeats, links, subtasks, time recorded, comments and any [attached documents](Attached-Documents) — so reaching the comments can mean scrolling past all of it. Tabs put each part one click away.

Neither is imposed, and columns stay the default: one long page is genuinely better when you want to take the whole task in at once.

- **Tabs holding a list carry a count** — *Subtasks (3)*, *Comments (2)*, *Documents (6)* — so three subtasks behind a tab are never mistaken for none. The Documents count arrives a moment after the window opens, once the documents have loaded.
- **They look like tabs** *(2.10.0)*: each one a raised tab on a line, the open one joined to the page below it, and all the **same width**, so the strip is evenly spaced whatever the labels say.
- **An empty tab is not drawn.** A subtask cannot have subtasks of its own, so it simply shows fewer tabs.
- The button appears **only in the large window** — there is nothing in the side panel it could apply to.
- On a phone the strip scrolls sideways rather than wrapping into three rows.

The choice is remembered per analyst, so it does not affect anybody else.
