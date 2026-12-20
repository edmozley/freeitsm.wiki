# Change Management

**Folder**: `change-management/`
**Colour**: Teal `#00897b`

ITIL-aligned change request tracking with risk assessment, multi-member CAB workflow, a fully data-driven form builder (sections + fields, drag-and-drop), an activity timeline, and a calendar view.

The **Table** view supports [saved views](Saved-Table-Views): save the columns, sort and filters under a name, share it with a team or everyone, and set one as the view the table opens with.

> 🛡️ **Approvals and evidence (3.8.0):** approvals recorded as rounds tied to exactly what was approved, an optional **Enforce** mode, full history of the long-text fields, an evidence export, approved standard-change templates, and read-only / approver-only access. Summary in [Approvals and evidence](#approvals-and-evidence) below; the full design and its internals in **[Approvals and evidence - design (#180)](Approvals-and-Evidence-Design)**.

## Change Lifecycle

```
Draft → Pending Approval → Approved → In Progress → Completed
                                                  ↘ Failed
                                       → Cancelled
```

All transitions logged in the audit trail. The status / priority / type / impact lookups themselves are admin-configurable — add a new type or rename a status without touching code.

**Every status has a stage** (3.8.0): *Draft*, *Awaiting approval*, *Approved*, *Implementing*, *Done* or *Stopped*, chosen in Settings → Statuses. The approval rules, the CAB vote, the Approvals page and Watchtower go by the **stage**, never the name, so renaming *Approved* to *Authorised* changes nothing. *Closed* follows the stage (Done and Stopped are closed). A status with no stage is marked in amber; Enforce cannot be switched on while one exists. The Draft, Awaiting approval and Approved stages always keep at least one active status, because the code moves changes into them.

## The Changes list *(5.8.0)*

The list has **labelled columns** - Ref, Title, **Risk, Priority, Type, Status** - with a header row on a desktop and a small label before each value on a phone. They used to be four unlabelled pills side by side, and because risk and priority share words, *"MEDIUM … Medium"* was risk then priority with nothing to say which was which (Ed, 20 November 2026).

- **Coloured or plain text** - each person chooses under **Preferences → Change list labels**. *Coloured* (the default) shows each value in its colour with a dot; the status takes its own colour from Change Management → Settings, so a custom status is coloured too. *Plain text* drops the colour and the dots.
- The change detail and the Table view are unchanged.
- A change with no type, priority or status no longer stops the whole list drawing (it used to: the count updated and no cards appeared).

Internals: [Change Management - Developer Guide](Change-Management-Developer-Guide#the-lists-labelled-columns-580-3060).

## Exporting a change to PDF *(5.8.0)*

**Share → PDF** on a change gives the whole change, branded: your organisation's own logo (from System → Branding - never FreeITSM's) and the system name at the top with the date it was made, then the summary (with the risk level and when it was approved), every written section, the **risk assessment with its coloured matrix** (the change's own square outlined), the approvals panel with each approver and their decision, the post-implementation review, linked tickets, attachments and the activity history. It is always drawn light, whatever theme you use; buttons and the comment box are left out.

Internals - the branding, the reused renderers and why it is always light: [Developer Guide](Change-Management-Developer-Guide#the-pdf-580-3062).

## Calendar View

Month / week / day views for visualising scheduled changes by their planned start/end window. Status-filterable (Draft, Pending Approval, Approved, In Progress, Completed, Failed, Cancelled). Click any event to open the change detail view.

## Table View (`table.php`)

**New** is at the right of the action row under the module header on the list, the Calendar and the Table *(3.13.0, [#185](https://github.com/edmozley/freeitsm/discussions/185))*; Read only access shows the row without it.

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
- **Auto-status transitions** on vote — once the threshold is reached, the change moves to the first *Approved*-stage status; a required *Reject* moves it to the rejection status chosen in Settings → Approvals (the first *Draft*-stage status by default)
- **Votes belong to an approval round** (3.8.0) — resubmitting starts a fresh vote, so an old *Reject* no longer sends the next submission straight back to Draft; every vote is kept in the round's history with whether it counted and the version it was cast against
- **The named Approver decides** (3.8.0) — on a change with an approver and no CAB, the approver gets *Approve* / *Reject* on the change
- **Approval panel** in the detail view: the current round, colour-coded vote cards per member, inline voting buttons for members with a pending vote, and the earlier rounds

## Risk Assessment

A colour-coded likelihood × impact matrix. Out of the box it is the built-in 5 × 5:
- **Likelihood** (1–5) × **Impact** (1–5) → risk score (1–25) → risk level (Low / Medium / High / Very High / Critical)

**Impact and Risk impact are different fields.** In the change form, **Risk impact** (with **Risk likelihood**) is what the risk policy scores. **Impact**, near the top of the form, is the Low / Medium / High band from **Settings → Impacts** - how widely the change reaches, one team or the whole organisation - and does not change the risk score or level. Each field has a line under it saying so. *(Clarified by [PR #290](Change-Impact-Wording-PR-Review); the Impacts settings used to claim impact fed risk scoring, which it never did.)*

**Your own risk policy** (4.10.0, [#246](https://github.com/edmozley/freeitsm/issues/246)): **Settings → Risk policy** sets your own likelihood and impact levels with what each means, your own results and colours, and the result for every combination - four levels, five, or whatever your policy says. Each save is a new version, and a change keeps the version it was rated under; **Re-assess** moves an older change onto the current one. See [Change risk policies](Change-Risk-Policies).

On the built-in 5 × 5:
- Auto-calculated as soon as both axes are set
- Threshold colours tuned to standard ITIL palettes; each cell of the matrix is coloured by its score's level (4.8.0 - before, the two cells scoring 4 were coloured Medium although 4 is Low)
- The level is shown in the reader's language on the list, the table, the change and the matrix (4.8.0); it is still stored as the English word, so reports and the API are unchanged

### How to rate the risk (4.8.0)

*([#231](https://github.com/edmozley/freeitsm/issues/231), suggested by @Dr4inder.)* A **?** beside **Risk likelihood** and **Risk impact** in the change form opens a short guide under the two fields, with the field you asked about marked:

- **Likelihood** - how likely the change is to cause an unwanted disruption or another bad outcome, judged from similar changes, test results, complexity and dependencies.
- **Impact** - if that happens, how serious it would be: the processes and people affected, how long, whether there is a workaround, and any data or security consequences.
- Both describe **the same thing going wrong**. A planned restart inside a maintenance window is intended, not a risk; the service failing to start afterwards is the risk.
- A table of what 1 to 5 might look like for each, and a worked example (a tested update: likelihood 2, impact 4, score 8).
- A reminder that these are examples, not a policy, that the score is not an approval, and that assumptions and safeguards belong under **Risk evaluation**.

It is closed until asked for, so the form stays compact. It works the same with a mouse, the keyboard (Tab to the **?**, Enter to open, Escape to close) and touch, and on a phone it sits under the fields. Nothing about the ratings, the score, the levels or approvals changed.

## Post-Implementation Review

For changes in a *Done*-stage status (Completed, Failed), fields capture:
- What worked / what didn't
- Lessons learnt
- Actual vs planned duration

They are optional: nothing stops a change closing without them.

If the change has [checklists](#checklists-on-a-change-558), the review ends with their summary: the counts, and every failed and not-applicable step with its comment (#558).

## Linked Tickets

The **Linked tickets** section of a change lists the tickets connected to it. These might be the incidents it caused or fixes, or the requests it delivers. Any type of ticket can be linked. Each ticket shows its type beside its number, so you can tell an incident from a request at a glance (4.9.0, [#245](https://github.com/edmozley/freeitsm/issues/245)).

- **Link ticket** searches the open tickets by number or subject. On a multi-company install it only offers tickets from the change's own company.
- The **&#9432;** beside each ticket shows a read-only summary card. **Open** opens the ticket itself, and **Unlink** removes the link without deleting the ticket.
- Linking and unlinking both appear in the change's activity timeline.

Before 4.9.0 this section was called *Linked incidents*. It always accepted any ticket, so only the wording changed. The data, the API and the history are untouched.

## Checklists on a change (#558)

*In the next release - [#558](https://github.com/edmozley/freeitsm/issues/558), asked for by @HerrBausW.* A step-by-step guide with screenshots, following a quarterly TLS certificate renewal from start to finish: **[Checklists on changes - how to use it (PDF)](https://github.com/edmozley/freeitsm/wiki/guides/Checklists-On-Changes-Guide.pdf)**.

A change can carry the same checklists tickets and tasks use: a copy of a template from the **Checklists** module, answered step by step as the work happens.

- **Attach** - in the change's **Checklists** section, *Choose a checklist* -> **Attach**. A change can have several. **Remove** takes one off again with its answers (it asks first).
- **Answer** - every step has **Done**, **Failed** and **N/A**, each with a comment. The comment is optional for Done and N/A and **required for Failed**. A failed step shows in red with its comment; the heading counts it ("5 of 7 answered - 1 failed - 1 not applicable"). **Clear** takes an answer back. Each answer shows who gave it and when.
- **Who** - anyone who can edit the change can answer. People with Read only access to Change Management see the answers and no buttons.
- **From a standard change template** - Settings -> Templates -> **Checklist** names one. It is part of the template's approved content: every change raised from an approved version starts with a copy, and choosing a different checklist needs a new version approved.
- **A copy, not a link** - editing the checklist in the Checklists module later never changes a change that already has it.
- **Completing** - by default a change completes with steps unanswered. **Settings -> Approvals -> Completing a change with a checklist -> Needs every mandatory step answered** refuses the move into a done-stage status (Completed, Failed...) while a mandatory step is blank, naming the steps left. A **Failed** or **N/A** answer counts as answered - a failed step never blocks completion, it stays on the record. Only the move into done is checked; a completed change stays editable.
- **On the record** - every attach, answer and removal goes into the change's **Activity**; the **post-implementation review** ends with each checklist's counts and every failed and N/A step with its comment; the change's **PDF** shows the checklists and the **evidence export** lists every step with its answer, comment, who and when.

Why it works this way: [Checklists on changes - design](Change-Checklists-Design). Internals: [developer guide](Change-Management-Developer-Guide#checklists-on-a-change-558).

## Configuration items on a change *(after 5.19.0, [#509](https://github.com/edmozley/freeitsm/issues/509))*

Below Linked tickets, **Configuration items** lists the servers, applications, switches - anything in the [CMDB](CMDB) - that the change works on.

- **Link one**: type its name in the box and pick it. On a multi-company install only the change's own company is offered, and retired objects are not offered at all.
- **Could affect N other configuration items** opens to show everything else that depends on what you linked, grouped by class - the same walk as *If this failed* on the object's own page. It is information for judging **Impact** and who to tell; the change's Impact and risk score are still yours to set.
- **Heads up**: when another open change works on one of the same objects and its work window overlaps this one's, a yellow note names it, with its window. It is a warning, never a block - two changes on one server at once may be planned.
- **Unlink** (the cross) removes the link only. Linking and unlinking both appear in the change's Activity timeline.
- The object's own page has a **Changes** card listing every change it is linked to, open ones first ([CMDB](CMDB#changes-after-5190-509)).
- The section shows to people who can open the CMDB. With Read only access to Change Management it lists the objects but offers no link or unlink.
- Deleting the change, or the object, removes the link. Needs Database Verification.
- REST: `GET` / `POST /changes/{id}/configuration-items` and `DELETE /changes/{id}/configuration-items/{cmdb_object_id}` ([REST API - Changes](REST-API-Changes#-configuration-items-after-5190-509)).

![A change with SQL01 linked: what else it could affect, grouped by class, and a note about another change on SQL01 at an overlapping time](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/509-change-cis.png)

How it works: [Change Management - Developer Guide](Change-Management-Developer-Guide#configuration-items-after-5190-509).

## Announcing a change's outage on Service Status

📄 **Step-by-step guide with screenshots:** [Announcing a change's outage on Service Status (PDF)](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/guides/Change-Service-Status-Announcements-Guide.pdf)

*Built by @Dr4inder in [PR #511](https://github.com/edmozley/freeitsm/pull/511).* A change that will take a service down - "Phone system firmware upgrade, Saturday 08:00 to 10:00" - can tell people before it happens. **Announce** puts the outage on [Service Status](Service-Status) as **[planned maintenance](Service-Status#planned-maintenance-320)**, the same thing **Plan** makes on the Service Status board, and the change keeps a list of what it announced.

### Where it is and who sees it

A change has a **Service Status** section under **Linked tickets**. It lists the change's announcements, each with its title, its window (*Sat 08:00 to Sat 10:00*, or *From Sat 08:00* when it has no end), the services it affects with their impact, and where it has got to:

| State | Meaning |
|---|---|
| **Upcoming** | Announced, not started yet. Shows on Service Status as upcoming; the services are unchanged. |
| **In progress** | Its start has passed: it is now an ordinary incident on those services. |
| **Finished** | Its end has passed and the incident was resolved. |
| **Withdrawn** | Taken off Service Status before it started. |

- **Only analysts who can open Service Status see the section.** Anyone else sees the change exactly as before.
- **Read only access to Changes** shows the section without the **Announce** button or the withdraw cross.
- **No Announce button?** Service Status has no active services yet - add one in **Service Status → Settings → Services** first.

### Announcing

1. Open the change and press **Announce** in its **Service Status** section.
2. The dialog is filled in from the change: the **Title** is the change's title, and **Starts** and **Ends** are its expected outage window - or its work window, when no outage start is set. Customers read the title, so reword it for them ("Phones unavailable" rather than "Firmware 4.2 rollout").
3. Leave **Ends** empty if you would rather resolve the incident yourself when the work is done.
4. **Details for customers** is optional. It becomes the incident's first external update when the maintenance starts.
5. Under **Affected services**, pick a service and its impact. The impact starts on **Maintenance** (strictly, the most serious level that is neither the healthy level nor one that counts as downtime). **Add** gives another row; the cross removes one.
6. Press **Announce**.

From then on it behaves exactly like planned maintenance made on Service Status: upcoming at once, an incident on the chosen services at its start (dated from the planned start even if nobody was looking), resolved at its end. A start that has already passed starts it straight away.

Announcing goes into the change's **Activity** ("announced on Service Status *Phones unavailable*").

### Withdrawing, moving and editing

- **The change is not going ahead?** Press the cross on an **Upcoming** row and confirm. It is withdrawn from Service Status, customers no longer see it, and the change's Activity records it. Once it has started there is no cross: it is an incident, so resolve it on Service Status.
- **The change moved?** Edit the announcement on Service Status (**Edit** on its row under Planned maintenance). It stays linked to the change, and the change's section shows the new window. Editing the change's own outage window does **not** move the announcement.
- Edits and withdrawals made **on Service Status** are not written into the change's Activity; only what is done from the change is.
- Deleting a change leaves its announcements on Service Status: the outage is real work on real services. They simply stop saying which change they came from.

### What customers and other analysts see

- **On Service Status**, the planned maintenance row says **From the change CHG-0183**, a link to the change (shown only to analysts who can open Change Management).
- **On the self-service portal**, upcoming maintenance and the incident it becomes show only if **System → Service status on the portal** is switched on. Customers see the title, the window, the services and your details - never the change itself.

Projects can do the same from their Connections tab: see [Announcing disruption on Service Status](Projects#announcing-disruption-on-service-status). How it is built: [Change Service Status announcements - Developer Guide](Change-Service-Status-Announcements-Developer-Guide).

## Moving a change to another company

*5.8.0, [#390](https://github.com/edmozley/freeitsm/issues/390), built by @cloudcogsio.* Filed under the wrong company? Right-click the change and choose **Move to company**, or use `POST /api/v1/changes/{id}/move-to-company` with `{"company_id": N}` (permission `changes.update`). You need write access to Changes and access to both companies.

- **Linked tasks move with it**, with their subtasks - a task's change decides its company. That is a Tasks write too, so it needs write access to Tasks (a change with no linked tasks does not ask).
- **Linked tickets do not move** - a ticket belongs to its requester and can be linked to other changes. They must already be in the new company; the refusal names any that are not, so unlink them first.
- **It refuses rather than guessing**, and says what is in the way: a linked task in a project, or linked to a ticket, contract or another change, in another company; a linked subtask whose parent stays behind. Nothing moves when it refuses.
- The move is recorded in the change's activity timeline and in each moved task's history.
- `PATCH /changes/{id}` with a different `company_id` is now a 422 pointing at this endpoint (it used to be ignored without a word), the same as projects and domains.

Single-company installs see nothing new.

## Activity Timeline

Single timeline in the detail view combining:
- **Comments** — inline commenting box, threaded
- **Audit trail entries** — every field change with who and when
- **Text edits** (3.8.0) — "edited the Test plan - View", opening the full text history
- **Attachments added and removed**, **deleted comments** and **evidence exports** (3.8.0)

Both render chronologically so the change's whole story sits in one column.

## Approvals and evidence

Built in 3.8.0 from [#180](https://github.com/edmozley/freeitsm/issues/180). Every rule is a setting whose default is the behaviour before 3.8.0; the record-keeping starts on upgrade whatever the settings.

- **Approval rounds** — submitting a change opens a round holding a snapshot of exactly what was submitted (long text by revision). It closes as approved, rejected, withdrawn or superseded. A hand-set *Approved* is recorded as a *set by hand* round. Changes past submission on upgrade get a one-time *before approval records* round.
- **Votes against the version on screen** — a vote or approver decision carries the round and content version its page was drawn with; one from an out-of-date page is recorded and marked, or refused (always in Enforce).
- **Record or Enforce** (Settings → **Approvals**) — Enforce refuses a move into Approved, Implementing or Done without a current approval on every path, including the REST API; refuses a submission nobody independent could decide; fixes the approvers once submitted; does not count the change's own people's votes (administrators included); and sends a materially edited change back for approval.
- **Emergency** — a type set to *Emergency - approve afterwards* may go ahead with its round open; Watchtower shows it until decided.
- **Administrator override** — optional, with a written reason, recorded as such.
- **Text history** — every saved version of the eight long-text fields, in full, with a viewer that compares any two. Pre-upgrade text is "as found when history began".
- **Export evidence** — the change's share menu: a printable pack of the change, every round and vote, every text version, the audit trail, comments (deleted ones included) and attachments with sha256.
- **Cancel instead of Delete** — where Settings (and always Enforce) keep submitted changes, *Delete* becomes *Cancel*.
- **Standard changes from approved templates** (Settings → **Templates**) — see [Part 1 §8](Approvals-and-Evidence-1-Change-Approvals#standard-changes---from-an-approved-template).
- **Read only** access (System → Modules) and **Choose approvers** (Roles) — see [Module Access Control](Module-Access-Control) and [Roles & Permissions](Roles-and-Permissions).

## Configurable Form Layout

The change form itself is data-driven — sections and field placement are managed under **Settings → Form fields**, not hardcoded.

### Sections

- **Add / rename / reorder / delete sections** — each section is its own card with a drag handle. Rename inline by clicking the title. Delete prompts you to pick a destination section for that section's fields so nothing is orphaned.
- **Drag fields between sections** — each field is a row inside its section card with its own drag handle and a *Visible* toggle. Drop it into another section to re-home it; the change form picks up the new placement on next render.
- **Auto-save** — every change (add section, rename, reorder, toggle visibility, move a field) debounces at 350ms and saves the whole layout in one transaction. No *Save* button to forget.
- **Unplaced fields** — catalogue keys that aren't in any section yet (e.g. after a future field-catalogue addition) surface as their own row under the section list so an admin can drag them into place.
- **Empty sections auto-hide** on the change form, so toggling every field off in a section hides the section heading too.

### Renaming a field *(5.11.0)*

*([#435](https://github.com/edmozley/freeitsm/issues/435), asked for by @davecorda.)* If your organisation calls a field something else - *Implementation Plan* rather than *Description*, *Importance* rather than *Priority* - click the **pencil** beside the field in **Settings → Form fields** and type the name you use. Leave it blank to go back to the standard name.

- **It is shown everywhere the field's name appears:** the change form, the detail view, the PDF, the column headings in the list and the table view, the change history, and the approval and template settings.
- **Only the name changes.** It is the same field underneath, so everything that uses it keeps working: the calendar, approvals (editing it after approval still sends the change back), templates, filters and sorting, the REST API and workflows all use it exactly as before.
- **One name, as typed, for everyone** - the same as status, type and section names. The standard names are translated into each person's language; a name you type is shown as you typed it. Most installs work in one language, so you simply type the word your team uses.
- **CAB** and **Attachments** cannot be renamed: they are composite parts of the form rather than a box with a name.

**Rename, or add a field?** Renaming is for *the same thing, called something else*. If you need something the form does not have - an implementation plan **as well as** a description - renaming *Description* would lose the description; that needs a new field, which the change form does not support yet. Hiding a built-in field and using a look-alike is not a substitute either: the calendar, approvals and templates only know the built-in fields.

### Field width pairing

Each field in the catalogue has a fixed **width**: `half` or `full`. Dropdowns, datetime pickers and short text fields are `half`; textareas, composite widgets (CAB, risk-scoring) and headline fields like *Title* are `full`. The change form is a flex-wrap row per section, so:

- Two `half` fields next to each other in display order **pair on one row**
- A `half` field whose neighbour is `full` (or which trails at the end of a section) stretches back to full width — no awkward whitespace
- **Reordering in settings controls the pairing** — put two halves adjacent to pair them, or drop a full between two halves to break them apart

The field's width is a property of the field, not the slot, so moving a field to a different section keeps its width.

## Settings

Tabs:

- **Form fields** — configurable sections + field placement (see above)
- **Statuses** — workflow states the change can be in, each with its **stage**; *Closed* follows the stage; exactly one is the default for new changes
- **Priorities** — priority bands shown on change records
- **Types** — categories of change request (typically Standard, Normal, Emergency), each with **How it is approved**: *Needs review* or *Emergency - approve afterwards*. A type never pre-approves a change; only an approved template does
- **Impacts** — impact bands describing how widely a change affects the business. A classification of its own: it does not feed the risk score, which comes from the risk ratings
- **Risk policy** — the likelihood and impact levels, results and matrix changes are rated on; see [Change risk policies](Change-Risk-Policies)
- **Templates** (3.8.0, `changes.templates`) — standard-change templates and their versions; visible to template approvers too
- **Approvals** (3.8.0, `changes.approvals`, sensitive) — the approval rules, and *Completing a change with a checklist* (#558, default: allowed with steps unanswered)

Each of the four lookup tabs (Statuses / Priorities / Types / Impacts) uses the canonical sentence-case settings layout with a single-word *Add* button and pencil / trash row icons.

## Asking AI about changes

Through [Talk](Talk) or an AI assistant connected through MCP *(after 6.1.0)*:

- **"Tell me about CHG-0042"**, **"What is the rollback plan for change 42?"** - `change_summary`: the change in full - type, status, risk, the work and outage windows, who asked for it, who is doing it, the approver and each CAB vote, its description, reason and rollback plan, the linked tickets (a confidential one by number only) and how many configuration items it touches.
- **"What changes are happening this week?"**, **"Is anything going on tonight?"** - `upcoming_changes`: changes in their work window now, then those starting in the next few days, saying which are not yet approved.
- **"What is waiting for my approval?"** - `my_approvals`.

FreeITSM has no change freeze periods, so there is no freeze for these to report.

The tools only read, and answer as the person asking: only what they could open on screen, in their companies. See [Talk](Talk) and [MCP server](MCP-Server); which tools Talk and Warbot may use is chosen on [System → AI tools](AI-Tools-Settings).

## Help

Interactive guide at `change-management/help.php` covering change types, lifecycle, recording changes, CAB review, risk assessment, post-implementation review, and (3.8.0) approvals and evidence.

## Key Tables

| Table | Purpose |
|-------|---------|
| `changes` | Core change record |
| `change_statuses` / `change_priorities` / `change_types` / `change_impacts` | Configurable lookups (Name, Colour, IsDefault, IsActive, DisplayOrder; statuses also carry `is_closed`) |
| `change_field_sections` | Configurable form sections (id, name, display_order) |
| `change_field_layout` | Per-field placement (field_key, section_id, display_order, is_visible) — unique on field_key, FK to `change_field_sections` with `ON DELETE CASCADE` |
| `change_cab_members` | CAB reviewer assignments per change, and each member's vote in the **current** round |
| `change_approvals` | Approval rounds (3.8.0) - route, state, snapshot, content fingerprint, who decided; `ON DELETE RESTRICT` from `changes` |
| `change_approval_votes` | Every vote ever cast (3.8.0) - counted or not, version it was cast against |
| `change_text_revisions` | Every saved version of the long-text fields, and deleted comments (3.8.0) |
| `change_templates` / `change_template_versions` / `change_template_teams` | Standard-change templates: the working draft, its approved versions, who may use it (3.8.0) |
| `change_audit` | Field-level change history |
| `change_comments` | Threaded comments on the activity timeline |
| `change_attachments` | File attachments |
| `change_cmdb_objects` | Configuration items linked to a change (after 5.19.0, #509) |
