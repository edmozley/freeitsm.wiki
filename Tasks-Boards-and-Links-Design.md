# Tasks - several boards, and links between tasks - Design

**Status: AGREED** (5 December 2026) - @pappas81 answered every question with the recommended option; Ed asked for no decision beyond his. Building in the order of the stages below.

*Requested in [#441](https://github.com/edmozley/freeitsm/issues/441) by @pappas81.*

## The request, in short

1. **Several task boards** - so quick "status is the data" work (*Waiting on supplier*) and data-carrying work (forms, subtasks) are not mixed on one board.
2. **Links between tasks**, like Jira's issue links: *relates to*, *blocks / is blocked by* (with a "prevents closing" tick), *duplicates*, *clones*, *causes*, *parent / child* - shown on the card with an icon and a tooltip, kept in step from both ends, in the REST API too.

## What exists today

- **One board**, a column per task status (or per analyst), filtered by the left panel; **saved table views** for the table; tags; projects with their own plans.
- **Parent / child** already exists: **subtasks** (`tasks.parent_task_id`, two levels), with progress on the card.
- **Blocks / is blocked by** already exists, inside Projects: **dependencies** (`task_dependencies`, finish-to-start, "waits for", with a gap, loops refused, *Waiting on 1* on the plan).
- A task links to one ticket, one change, a contract, and projects.

So two of the six link types are there already; the proposal builds on them rather than adding a second copy.

## Proposal

### 1. Links between tasks

On a task, a **Links** section (and *Link to… → Task* where tasks already have a Links area):

| Link | Read from the other end | How it is stored |
|---|---|---|
| **Waits for** / **Blocks** | Is blocked by / Blocks | the existing `task_dependencies` - now usable on any task, not only inside a project, and shown on the board |
| **Parent of / Child of** | | the existing **subtasks** - a link of this kind *is* "make it a subtask" |
| **Relates to** | Relates to | new `task_links` row, `kind = relates` |
| **Duplicates** | Is duplicated by | `task_links`, `kind = duplicates` |
| **Cloned from** | Cloned to | `task_links`, `kind = clones` (also set automatically by *Clone*) |
| **Causes** | Is caused by | `task_links`, `kind = causes` |

- **One row per link, read from both ends** with each end's own wording - the pattern the CMDB's relationships and ticket links already use - so nothing can get out of step.
- **On the card:** a small icon per kind present (🔗 relates, ⛔ blocked, ⧉ duplicate…) with a tooltip naming the other task (`#215 Order the PSU`). A card that is **blocked by an unfinished task** shows that most prominently.
- **"Prevents closing"** (your one rule): a tick on a *blocks* link - the blocked task cannot be completed while the blocking one is open (the same kind of refusal a checklist's Critical steps already give). Off by default.
- Same company only; a task cannot link to itself; links go with a deleted task; every change is in both tasks' history.
- **REST:** `GET/POST/DELETE /tasks/{id}/links`; links in `GET /tasks/{id}`.

### 2. Several boards

Two possible shapes - this is the main question:

- **a) Boards as saved board views** *(recommended)*: a **board** is a name, the filter (tags, team, people, project, company) and **which statuses are its columns**. *Supplier follow-ups* shows only the *Waiting on supplier* / *Chased* / *Answered* columns for tasks tagged *Supplier*; *Data work* shows the rest. Tasks stay one pool, so reporting, the bell, workflows and the REST API are unchanged; boards are shared like saved views (yourself, a team, everyone). Small to build, nothing migrates.
- **b) Separate boards, each with its own statuses**: a task belongs to one board, and each board has its own status list. Closer to Jira, but it changes what a status means everywhere (reports, workflows, the API, Watchtower, archiving) - a large rework.

### Build stages

1. Links between tasks (table, panel, card icons, REST) - independent of boards. **Built** after 5.19.0 - see [Task board - Developer Guide §8](Task-Board-and-Subtasks-Developer-Guide#8-links-between-tasks-after-5190-441).
2. Boards (shape a). **Built** after 5.19.0 - see [Task board - Developer Guide §9](Task-Board-and-Subtasks-Developer-Guide#9-saved-boards-after-5190-441).
3. *Prevents closing* and the *Clone* action. **Built** after 5.19.0: *prevents closing* became the setting in stage 1 (decision below); *Clone* - see [Task board - Developer Guide §10](Task-Board-and-Subtasks-Developer-Guide#10-clone-a-task-after-5190-441). All three stages are built.

### Not included

Jira-style link schemes per project, link types you define yourself (unless question 3 says so), cross-company links.

## Questions

1. **Boards: is shape (a) enough** - a named board choosing its columns and filter over the one pool of tasks - or do you need (b), boards with their own separate status lists?
   - a) **Saved boards over one pool of tasks.** *(Recommended - no migration, everything else keeps working.)*
   - b) Separate boards with their own statuses.
2. **Blocks: should the existing project dependencies become the "blocks" link everywhere** (one concept, shown on the board and the plan), rather than a second, separate "blocks"?
   - a) **Yes, one concept.** *(Recommended.)*
   - b) Keep them separate.
3. **The six kinds: fixed, or editable** (Tasks -> Settings -> Link types, like CMDB relationship types)?
   - a) **Fixed for now**, the six you listed. *(Recommended - add editing if teams ask.)*
   - b) Editable.
4. **"Prevents closing": blocks only, or any kind** you tick?
   - a) **Blocks only.** *(Recommended.)*
   - b) Any kind.

ITIL has nothing specific to say about task boards; the closest practice is *work management / service request management* - keeping dependencies visible so work is not closed while something it relies on is open, which question 4 covers.

## Decisions

| Date | Decision | Who |
|---|---|---|
| 2026-12-05 | Boards are **saved board views over one pool of tasks** (shape a) - "different boards *are* filtered views" | @pappas81 |
| 2026-12-05 | **One "blocks" concept**: the existing dependencies, on any task. What it must do: a blocked task cannot be completed while what it waits for is open. Because project dependencies do not stop completion today, that rule is a **Tasks setting** (*A task cannot be completed while a task it waits for is open*), default **off** so existing installs keep today's behaviour | @pappas81, me (setting) |
| 2026-12-05 | **The six link kinds are fixed** for now; editable kinds only if teams ask | @pappas81 |
| 2026-12-05 | **No separate "prevents closing" tick** - with fixed kinds it only makes sense on *blocks*, which the setting above covers | @pappas81 |
| 2026-12-05 | No decision needed from Ed beyond these | Ed |
| 2026-12-18 | [#584](https://github.com/edmozley/freeitsm/issues/584): the sidebar is grouped into **View** (how) and **Filter** (which), the saved boards at the top of View, Save / Update / Edit / Delete in a **&#8943;** menu. Boards are called **saved views** on screen; the table and keys keep the name `task_boards` (renaming them would touch the schema for no user gain) | @Dr4inder (mock-up), me |
| 2026-12-18 | **A saved view also keeps the View group** - Board/List, Columns by, Hide done, Card order, Subtasks - so Save saves exactly what View shows (question 1). Views saved earlier keep none and leave those settings alone, so nothing changes on upgrade | @Dr4inder |
| 2026-12-18 | The default entry is **Default** (German *Standard*), not *No saved view* (question 2) | @Dr4inder |
| 2026-12-18 | A changed view shows **Changed - not saved** and offers **Update this view**; nothing saves itself (question 3). The marker is worked out on every redraw, never stored | @Dr4inder, me (how) |
| 2026-12-18 | No setting: the grouping is a layout, and everything a person could set before is still there in the same form | me (house rule: settings only where teams would want it to differ) |
