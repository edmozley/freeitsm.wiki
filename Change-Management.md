# Change Management

**Folder**: `change-management/`
**Colour**: Teal `#00897b`

ITIL-aligned change request tracking with risk assessment, multi-member CAB workflow, configurable form fields, an activity timeline, and a calendar view.

## Change Lifecycle

```
Draft → Pending Approval → Approved → In Progress → Completed
                                                  ↘ Failed
                                       → Cancelled
```

All transitions logged in the audit trail.

## Calendar View

Month / week / day views for visualising scheduled changes by their planned start/end window. Status-filterable (Draft, Pending Approval, Approved, In Progress, Completed, Failed, Cancelled). Click any event to open the change detail view.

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

## Settings

Configurable **form field visibility** — show/hide individual fields per section. Useful for simpler change cultures where the full ITIL field set is overkill, or stricter ones that need everything mandatory.

## Help

Interactive guide at `change-management/help.php` covering change types, lifecycle, recording changes, CAB review, risk assessment, post-implementation review.

## Key Tables

| Table | Purpose |
|-------|---------|
| `changes` | Core change record |
| `change_cab_members` | CAB reviewer assignments per change |
| `change_cab_votes` | Vote records |
| `change_audit` | Field-level change history |
| `change_comments` | Threaded comments on the activity timeline |
| `change_attachments` | File attachments |
