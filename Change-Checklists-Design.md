# Checklists on changes and standard change templates - Design

**Status: AGREED (18 Dec 2026) - BUILT (20 Dec 2026), in the next release** - for [#558](https://github.com/edmozley/freeitsm/issues/558), raised by @HerrBausW. User page: [Checklists on a change](Change-Management#checklists-on-a-change-558); internals: [developer guide](Change-Management-Developer-Guide#checklists-on-a-change-558); [guide with screenshots (PDF)](https://github.com/edmozley/freeitsm/wiki/guides/Checklists-On-Changes-Guide.pdf).

## The request

A **Standard Change template** can only describe its steps as free text, so nobody can see later which steps were done. Asked for:

1. A template can reference **one checklist template** from the Checklists module.
2. A change created from it gets **a copy** of the checklist (later edits to the template don't alter closed changes).
3. Steps answered on the change: **done / failed / not applicable**, optional comment.
4. Optional setting: a change cannot be **Completed** while steps are unanswered.
5. The answered checklist shows in the **post-implementation review** and in the change's history / export.
6. Any change (not only from a template) can **attach a checklist** by hand, as tickets and tasks can.

Example: *Renew TLS certificate for the web portal (quarterly)* with six steps.

## What exists today

- Tickets and tasks: checklists from the Checklists module's templates, copied onto the record (`ticket_checklists` / `task_checklists` and their items), each step pass / fail / not applicable with a comment ([#271](https://github.com/edmozley/freeitsm/issues/271)), closure rules (`ticket_checklist_closure_mode`).
- Changes: a simple built-in list, `change_checklist_items` (description, done or not) - no templates, no fail / N/A.
- Standard change templates: `change_templates`.

## The proposed shape

1. **`change_checklists` + `change_checklist_items`-style answers**, the same shape as `ticket_checklists` (a copy of the template at the time, its version number, each item's answer, comment, who and when) - reusing the ticket/task checklist service rather than a third copy.
2. **On a standard change template:** a *Checklist* dropdown (the Checklists module's active templates). A change created from the template gets the copy straight away.
3. **On any change:** *Attach checklist* in the change, as on a ticket or a task; several checklists allowed, like tickets.
4. **Answering:** the same control as tickets and tasks - Done / Failed / N/A, comment.
5. **Closing rule:** Changes -> Settings -> *A change cannot be completed while checklist steps are unanswered* - Off / On (mirrors the ticket setting). A **failed** step does not block completion, but shows on the change and in the review.
6. **Review and export:** the post-implementation review shows the answered checklist (counts plus each failed / N/A step with its comment); the change's history records attach / answer / remove; the change export (PDF / CSV) includes it.
7. **The old simple list stays** as it is for changes that use it; nothing is migrated.

## What changes for existing installs

Nothing: no template has a checklist, the closing rule is off.

## Settings

| Setting | Level | Default |
|---|---|---|
| Checklist on a standard change template | Per template | None |
| Completing needs every step answered | Changes -> Settings | Off |

## Stages

1. Tables, attach by hand, answering, history.
2. The template's checklist and the copy on create.
3. Closing rule, review, export, help and wiki.

## Not in this

- Working on the checklist without opening the change - that is [#556](Task-Work-In-Place-Design).
- Converting the old simple list into the new checklists.

## Questions

1. **One checklist per template (as asked), or several?** *My recommendation: one on the template (simple), several by hand on the change.*
2. **Should a failed step stop completion?** *Closest to ITIL (change enablement: a failed implementation step is a reason to back out or review): show it prominently and require a comment, but do not block - the change may legitimately complete with a known failure that has its own follow-up. My recommendation: as described.*
3. **Who may answer steps** - the change's implementer and assignee only, or anyone who can edit the change? *My recommendation: anyone who can edit it; who answered each step is recorded.*
4. **Should the old simple checklist be hidden** once a change has a template checklist, to avoid two lists? *My recommendation: show the old one only when it has items.*

## Decisions

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 17 Dec 2026 | Reuse the ticket/task checklist shape and service | new design / reuse | reuse | consistency over bespoke; one answering control everywhere | me, house rule |
| 18 Dec 2026 | One checklist per template; several by hand on a change | one / several on the template | one on the template, several by hand | simple to approve and read; more can be attached | @HerrBausW (agreed my recommendation) |
| 18 Dec 2026 | A failed step needs a comment and does not block completion | block / warn / show | show prominently, comment required, never blocks | *Closest to ITIL* (change enablement): a failed step is a reason to review or back out, and a change may legitimately complete with a known failure that has its own follow-up | @HerrBausW |
| 18 Dec 2026 | Who answers steps | implementer and assignee / anyone who can edit | anyone who can edit the change; who answered is recorded | matches tickets and tasks; the record shows who | @HerrBausW |
| 18 Dec 2026 | The old simple list | hide / show when it has items | show only when it has items | it turned out no screen draws it today, so nothing to hide; its table is left alone, nothing migrated | @HerrBausW |
| 20 Dec 2026 | The template's checklist lives in the approved version content | a plain template column / version content | version content (`checklist_template_id`) | an approved standard change's steps cannot be swapped without a new approval | me, while building |
| 20 Dec 2026 | Where the completion setting lives | Changes -> Settings general / Approvals tab | Settings -> Approvals | it is a rule about when a change may move on, beside the other completion and approval rules | me, while building |
| 20 Dec 2026 | Every change step asks Done / Failed / N/A | per-step result mode (as tasks) / always | always | a change step is evidence; a plain tick says less than an answer | me, while building |
| 20 Dec 2026 | Separate tables, not a third set of ticket/task columns | shared table / own tables | `change_checklists` + `change_checklist_steps`, same shape, same service class | the ticket and task tables have their own foreign keys and closure rules; one service keeps the code in one place | me, while building |
| 20 Dec 2026 | Only mandatory steps hold up completion; Failed and N/A count as answered | all steps / mandatory | mandatory, any answer | optional steps are optional; see the failed-step decision | me, following the ticket rule |
