# Working on a task without leaving the page - Design

**Status: PROPOSAL** (17 Dec 2026) - for [#556](https://github.com/edmozley/freeitsm/issues/556), raised by @BWS-Support. Nothing is built yet.

## The request

The guided task work view ([#190](https://github.com/edmozley/freeitsm/issues/190) - subtasks, checklist, evidence, Complete) lives in Tasks, but the work starts elsewhere. A leaver case is one task with 7 subtasks; ticking each step means opening Tasks and coming back. Asked for: open the task work view **in place** on **Projects, Starters & leavers, Changes and Tickets** (a side panel or an expanding area), do everything the Tasks module does there (subtasks, checklist, evidence, comment, status, Complete), update the host page's progress (*3/7*) at once, same permissions (read-only if you cannot edit). Acceptance: a 7-step case closed without leaving it; a project task's checklist filled and completed without leaving the project; Tasks unchanged; evidence the same in both places.

## What exists today

- **`tasks/embedded.php`** - the real Tasks detail editor in a frame, saving through the real Tasks endpoints. Used by a ticket workspace's **Work** tab ([Tasks on tickets](Tasks-on-Tickets-Developer-Guide), PR #212) and, in *full* mode, by the Tasks quick panel ([#219](https://github.com/edmozley/freeitsm/issues/219)).
- **`assets/js/task-embed-bridge.js`** - the frame tells its host `ready`, `resize`, `dirty`, `changed`, `error`, `closed`, and answers "may I close you?" after flushing saves; every message is origin-checked and carries the ids.
- The [Task work view](Task-Work-View) is part of that editor, so the embed already contains it.

## The proposed shape

**One shared side panel, reused on every host page** - not four copies:

1. **`assets/js/task-side-panel.js`**: `TaskSidePanel.open(taskId, { host: 'projects' | 'starters' | 'changes' | 'tickets', hostId, onChanged })` opens a right-hand panel (the existing quick-panel look, wide enough for the work view; full screen on a phone) holding `tasks/embedded.php?host=<host>&task=<id>`, and closes through the bridge's "may I close you?" so nothing unsaved is lost.
2. **The bridge's `changed` message** carries the task's new progress (`subtasks_done`, `subtasks_total`, `status`), so the host updates its *3/7* and status pill **without a reload**.
3. **Host pages:**
   - **Starters & leavers** - the case's task and its steps open in the panel; the case's progress bar updates.
   - **Projects** - a task on the plan / board opens in the panel (in place of today's jump), progress and status update on the plan.
   - **Changes** - linked tasks open in the panel.
   - **Tickets** - linked tasks open in the panel; the workspace **Work** tab stays as it is.
4. **Permissions** - exactly the Tasks ones, because the frame is the Tasks editor: read-only for someone who cannot edit. A task in a company the viewer cannot see does not open (the embed already refuses).
5. **Tasks is unchanged**; evidence, comments and history are the task's own, so they are the same in both places by construction.

## Settings

| Setting | Level | Default |
|---|---|---|
| Open a task in place, or go to Tasks | User preferences (extends the existing *Open tasks in* choice) | In place |

*(Question 2 below: whether this should be a preference at all.)*

## What changes for existing installs

Clicking a task on these pages opens the panel instead of leaving the page. Nothing else.

## Stages

1. `TaskSidePanel` + the bridge's progress message, on Starters & leavers (the case from the request).
2. Projects.
3. Changes and Tickets.
4. Help, wiki, tests (the acceptance criteria as headless tests).

## Not in this

- A different, lighter editor - the panel is the real one, on purpose (one task, one place).
- Checklists on changes themselves - that is [#558](Change-Checklists-Design).

## Questions

1. **Panel or inline expanding area?** *My recommendation: the side panel - the host page stays visible, and it is one component for every page.*
2. **Should "go to Tasks" stay available** as a preference, or always open in place with a *Open in Tasks* link in the panel? *My recommendation: always in place, with the link - fewer settings.*
3. **Starters & leavers:** when the last step is completed in the panel, should the case offer to close straight away? *My recommendation: yes, a prompt, never automatic.*
4. **Phones:** full-screen panel (my proposal) or go to Tasks?

## Decisions

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 17 Dec 2026 | Reuse `tasks/embedded.php` and its bridge | new lighter view / the real editor | the real editor | one task, one place - evidence and permissions cannot drift | me, house rule (consistency) |
