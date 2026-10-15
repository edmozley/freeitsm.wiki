# Change Management

**Folder**: `change-management/`
**Colour**: Teal `#00897b`

ITIL-aligned change request tracking with risk assessment, multi-member CAB workflow, a fully data-driven form builder (sections + fields, drag-and-drop), an activity timeline, and a calendar view.

The **Table** view supports [saved views](Saved-Table-Views): save the columns, sort and filters under a name, share it with a team or everyone, and set one as the view the table opens with.

> 📐 **Planned:** enforceable approvals, full history of the long-text fields, and read-only / approver-only access are designed in **[Approvals and evidence - design (#180)](Approvals-and-Evidence-Design)**. Not built yet.

## Change Lifecycle

```
Draft → Pending Approval → Approved → In Progress → Completed
                                                  ↘ Failed
                                       → Cancelled
```

All transitions logged in the audit trail. The status / priority / type / impact lookups themselves are admin-configurable — add a new type or rename a status without touching code.

## Calendar View

Month / week / day views for visualising scheduled changes by their planned start/end window. Status-filterable (Draft, Pending Approval, Approved, In Progress, Completed, Failed, Cancelled). Click any event to open the change detail view.

## Table View (`table.php`)

Full-screen Excel-style grid of all changes (ref, title, type, status, priority, risk, assignee, work dates and more) with column show/hide + drag-reorder (persisted per analyst), click-to-sort, search, per-column tickbox filters, and CSV export.

**Inline editing** — the low-risk list fields (type, priority, impact and assignee) are editable directly in the grid, each saved field-at-a-time via `update_field.php` (one column, one audit-trail entry). Status and the detailed fields (description, plans, risk, CAB) stay in the full change form, which you reach by clicking a row.

## Approvals Page

Lists changes pending approval, filterable by:
- **All** — every pending change
- **Assigned to me** — changes I own
- **Requested by me** — changes I raised
- **My CAB reviews** — changes where I'm a CAB member with a pending vote

## CAB (Change Advisory Board)

Multi-member approval workflow:

- **Required vs Optional** reviewers — Required reviewers must vote before the change can transition; Optional reviewers can vote but their approval isn't gating
- **Configurable threshold**: all required reviewers must approve, or majority
- **Auto-status transitions** on vote — once threshold reached, the change moves from *Pending Approval* to *Approved* automatically (or to a configured rejected state on a No vote)
- **CAB review panel** in the detail view: colour-coded vote cards per member, inline voting buttons for members with a pending vote

## Risk Assessment

5x5 colour-coded matrix:
- **Likelihood** (1–5) × **Impact** (1–5) → risk score (1–25) → risk level (Low / Medium / High / Critical)
- Auto-calculated as soon as both axes are set
- Threshold colours tuned to standard ITIL palettes

## Post-Implementation Review

For Completed and Failed changes, fields capture:
- What worked / what didn't
- Lessons learnt
- Actual vs planned duration

These are mandatory before a change can move to a fully-closed state.

## Activity Timeline

Single timeline in the detail view combining:
- **Comments** — inline commenting box, threaded
- **Audit trail entries** — every field change with who and when

Both render chronologically so the change's whole story sits in one column.

## Configurable Form Layout

The change form itself is data-driven — sections and field placement are managed under **Settings → Form fields**, not hardcoded.

### Sections

- **Add / rename / reorder / delete sections** — each section is its own card with a drag handle. Rename inline by clicking the title. Delete prompts you to pick a destination section for that section's fields so nothing is orphaned.
- **Drag fields between sections** — each field is a row inside its section card with its own drag handle and a *Visible* toggle. Drop it into another section to re-home it; the change form picks up the new placement on next render.
- **Auto-save** — every change (add section, rename, reorder, toggle visibility, move a field) debounces at 350ms and saves the whole layout in one transaction. No *Save* button to forget.
- **Unplaced fields** — catalogue keys that aren't in any section yet (e.g. after a future field-catalogue addition) surface as their own row under the section list so an admin can drag them into place.
- **Empty sections auto-hide** on the change form, so toggling every field off in a section hides the section heading too.

### Field width pairing

Each field in the catalogue has a fixed **width**: `half` or `full`. Dropdowns, datetime pickers and short text fields are `half`; textareas, composite widgets (CAB, risk-scoring) and headline fields like *Title* are `full`. The change form is a flex-wrap row per section, so:

- Two `half` fields next to each other in display order **pair on one row**
- A `half` field whose neighbour is `full` (or which trails at the end of a section) stretches back to full width — no awkward whitespace
- **Reordering in settings controls the pairing** — put two halves adjacent to pair them, or drop a full between two halves to break them apart

The field's width is a property of the field, not the slot, so moving a field to a different section keeps its width.

## Settings

Five tabs:

- **Form fields** — configurable sections + field placement (see above)
- **Statuses** — workflow states the change can be in; *Closed* flag drives terminal-state behaviour (reports, watchtower counters); exactly one is the default for new changes
- **Priorities** — priority bands shown on change records
- **Types** — categories of change request (typically Standard, Normal, Emergency)
- **Impacts** — impact bands describing how widely a change affects the business; combines with priority to drive risk scoring

Each of the four lookup tabs (Statuses / Priorities / Types / Impacts) uses the canonical sentence-case settings layout with a single-word *Add* button and pencil / trash row icons.

## Help

Interactive guide at `change-management/help.php` covering change types, lifecycle, recording changes, CAB review, risk assessment, post-implementation review.

## Key Tables

| Table | Purpose |
|-------|---------|
| `changes` | Core change record |
| `change_statuses` / `change_priorities` / `change_types` / `change_impacts` | Configurable lookups (Name, Colour, IsDefault, IsActive, DisplayOrder; statuses also carry `is_closed`) |
| `change_field_sections` | Configurable form sections (id, name, display_order) |
| `change_field_layout` | Per-field placement (field_key, section_id, display_order, is_visible) — unique on field_key, FK to `change_field_sections` with `ON DELETE CASCADE` |
| `change_cab_members` | CAB reviewer assignments per change |
| `change_cab_votes` | Vote records |
| `change_audit` | Field-level change history |
| `change_comments` | Threaded comments on the activity timeline |
| `change_attachments` | File attachments |
