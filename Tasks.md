# Tasks

**Folder**: `tasks/`

Kanban-style task management for tracking internal work — separate from tickets, which represent end-user-raised issues. Tasks are for the IT team's own work: project follow-ups, admin items, things spawned out of a ticket but tracked separately.

<img width="600" height="350" alt="tasks_1" src="https://github.com/user-attachments/assets/50c1a896-3c93-4a39-941a-949a5b23d361" />

## Views

- **Board view** — three-column Kanban (To Do / In Progress / Done) with drag-and-drop card movement
- **List view** — sortable table with all task fields

## Quick Create

Inline task creation from each board column header. Type a title, press Enter, done. Open the detail panel later for description, assignees, etc.

## Detail Panel

Slide-in panel with:
- Inline editing with auto-save (no save button)
- TinyMCE rich-text description
- Status, priority, due date
- Assigned analyst, assigned team
- Linked ticket / change (searchable dropdowns)
- Threaded comments

## Subtasks

Two-level hierarchy. Parent cards on the board show a progress indicator (e.g. *3/5*) as subtasks complete. Each subtask is a checkbox; toggle directly from the detail panel.

## Linking

Tasks can be linked to:
- **Tickets** — useful when a ticket spawns an internal action (e.g. *"raise a PO for the cable"*)
- **Changes** — pre-implementation prep tasks tied to a [change request](Change-Management)

The link is bidirectional: from the linked ticket / change you can see the tasks attached to it.

## Filtering

Filter the board by:
- Team
- Analyst
- *Personal* (just yours)

## Watchtower Integration

Overdue and due-today counts appear on the [Watchtower](Watchtower) attention dashboard so unfinished work surfaces alongside open tickets and pending changes.

## Contracts Integration

The Contracts module's view page has *Create Task* and *Add to Calendar* buttons that open inline modals — they prefill sensible defaults from the contract (title, description, due date = notice date or end date, assignee = contract owner) and link the new task back to the contract via `contract_id`. See [Contracts](Contracts).

## Key Tables

| Table | Purpose |
|-------|---------|
| `tasks` | Core task record |
| `task_subtasks` | Two-level subtask records |
| `task_comments` | Threaded comments |
| `task_audit` | Field-level change history |
