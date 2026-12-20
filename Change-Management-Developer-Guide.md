# Change Management - Developer Guide

**How Change Management is built.** For what it does and how to use it, start with the user page: **[Change Management](Change-Management)**.

## In plain words

A change is one row in `changes`. Every write to it - from the change page, the table view, the right-click menu or the REST API - goes through one class, `ChangesService` (`includes/services/changes.php`). That class keeps the audit trail, the full history of the long-text fields, the approval rounds and the workflow events, all inside one transaction per write.

The approval rules (stages, Record / Enforce, rounds, votes, templates) live in three helper files under `includes/changes/`. They were designed in the three-part **Approvals and evidence** series; this page summarises them and links there for the detail.

The front end is one big script, `assets/js/change-management.js`, behind `change-management/index.php`. The Calendar, Table and Approvals pages are thin pages with their own small scripts.

## The files

| Area | File | What it is |
|---|---|---|
| ⚙️ Service | `includes/services/changes.php` | `ChangesService` - every write rule for a change |
| ⚙️ Approvals | `includes/changes/approvals.php` | stages, approval settings, rounds, the guard on status moves |
| ⚙️ Text history | `includes/changes/revisions.php` | `ChangeRevisions` - every saved version of the long-text fields |
| ⚙️ Templates | `includes/changes/templates.php` | `ChangeTemplates` - standard-change templates and their approved versions |
| 🖥️ Page | `change-management/index.php` | the list, detail view and editor (one page, three views) |
| 🖥️ Page | `change-management/new/index.php` | `/change-management/new/` - sets `$openCreateOnLoad` and includes `../index.php` |
| 🖥️ Page | `change-management/calendar.php` + `assets/js/change-calendar.js` | month / week / day calendar |
| 🖥️ Page | `change-management/table.php` + `assets/js/change-table.js` | full-screen grid on the shared data-table engine |
| 🖥️ Page | `change-management/approvals.php` | the approvals queue (its script is inline) |
| 🖥️ Page | `change-management/evidence.php` | the server-rendered, printable evidence export |
| 🖥️ Page | `change-management/settings/index.php` + `manifest.php` | Settings tabs and the capability each needs |
| 🖥️ Script | `assets/js/change-management.js` | the main front end (see [below](#the-front-end)) |
| 🖥️ Script | `assets/js/change-revisions.js` | the text-history viewer (`get_revisions.php`, `get_revision.php`) |
| 🔌 UI API | `api/change-management/*.php` | session endpoints - thin adapters over the service |
| 🔌 REST | `api/v1/resources/changes.php` | `/api/v1/changes...` - the same service, from an API key |
| 📁 Files | `change-management/attachments/<change id>/` | uploaded files; never served directly (`.htaccess` + `web.config` deny), only through `get_attachment.php` |

## Tables

All in `includes/db_verify_schema.php` and `database/freeitsm.sql`.

| Table | Holds |
|---|---|
| `changes` | the change: lookups (`change_type_id`, `status_id`, `priority_id`, `impact_id`, `category_id`), people (`requester_id`, `assigned_to_id`, `approver_id`, `created_by_id`), work and outage windows, the six rich-text bodies, risk (`risk_likelihood`, `risk_impact_score`, `risk_score`, `risk_level`, `risk_policy_version_id`), PIR fields, `cab_required` / `cab_approval_type`, `approval_id` (the current round), `approval_datetime`, `template_version_id`, `tenant_id` |
| `change_statuses` | name, colour, `stage`, `is_closed`, default / order / active |
| `change_types` | the same, plus `approval_route` (`review` or `emergency`) |
| `change_priorities`, `change_impacts`, `change_categories` | plain lookups |
| `change_field_sections`, `change_field_layout` | the configurable form (which section each fixed field sits in, its order, visible or not) |
| `change_cab_members` | the CAB roster, and each member's vote in the **current** round |
| `change_approvals` | one row per approval round - `route`, `state`, `snapshot`, `content_hash`, who decided, `is_independent`, `closed_reason` |
| `change_approval_votes` | every vote ever cast - `is_counted`, `content_hash`, `was_current` |
| `change_text_revisions` | every saved version of a long-text field, and the text of deleted comments |
| `change_audit` | the audit trail - `action_type`, `field_name`, `old_value`, `new_value` |
| `change_comments` | comments on the timeline |
| `change_attachments` | files, with `sha256` and `client_reference` (REST idempotency) |
| `change_tickets` | tickets of any type linked to a change (the screen said "incidents" until 4.9.0, #245) |
| `change_cmdb_objects` | CMDB objects a change works on (after 5.19.0, #509) - [below](#configuration-items-after-5190-509) |
| `change_templates`, `change_template_versions`, `change_template_teams` | standard-change templates: the working draft, its versions, who may use it |
| `change_relations` | a change's link to a problem - written from Problem Management, not from this module |

`change_checklist_items` and `change_notifications` are in the schema but nothing in the module reads or writes them; only the analyst offboarding map (`includes/analyst_lifecycle.php`) mentions them.

> ⚠️ **TRAP:** `change_approvals` is `ON DELETE RESTRICT` from `changes` - a change with rounds is evidence. `deleteChange()` deletes the rounds itself, deliberately, before the change row. Votes cascade from their round.

## The service: `ChangesService`

Each UI endpoint and each REST handler turns its caller into an `ActorContext` plus an input array and calls one method. The service validates, writes and returns an id or a small result array, or throws `ServiceError`; it never sends HTTP. See [Service Layer Architecture](Service-Layer-Architecture) for the pattern.

### Public methods

| Method | What it does |
|---|---|
| `createChange($conn, $ctx, $tenantId, $in)` | Inserts a change in the company the adapter chose. Lookups by name or `<key>_id`, strict (an unknown one is a 422); defaults from `lookupDefault()`. Computes risk. Writes the "Created as ..." audit row and a first text revision for each long field. With `template_version_id` it fills in the template's values and may pre-authorise. Created straight into an awaiting stage opens a round; straight into approved records a `manual` round. Fires `change.created`. |
| `updateChange($conn, $ctx, $changeId, $in)` | Partial update - absent keys are left alone, so the table's inline edit (`update_field.php`) is the same method with one key. Writes one audit row per changed field, a revision per changed long field, recomputes risk, then moves the approval round with the status (see [Lifecycle](#the-lifecycle-in-code)). |
| `cancelChange($conn, $ctx, $changeId, $in)` | Moves the change to the Stopped-stage status `changeCancelTarget()` picks, with an optional reason, and withdraws an open round. What a change with approval history gets instead of Delete. |
| `deleteChange($conn, $ctx, $changeId)` | Refused (409 `change_has_approval_history`) where the settings keep submitted changes. Otherwise deletes the rounds, attachment rows and the change in one transaction, and the files only after it has committed. Fires `change.deleted`. |
| `decideApproval($conn, $ctx, $changeId, $in)` | The named approver's Approve / Reject, on a change with no CAB. Checked against the version on screen and for independence. |
| `overrideApproval($conn, $ctx, $changeId, $in)` | An administrator approves without the vote, with a written reason. Only when Settings → Approvals allows override; recorded as an `override` round. |
| `createComment()`, `deleteComment()` | A comment is always internal. Deleting copies the text, author and date into `change_text_revisions` (source `deleted`) first, then audits the deletion. |
| `saveCab($conn, $ctx, $changeId, $members)` | Replaces the CAB roster by diff (add / remove / required-optional), one audit row each. Fixed once submitted in Enforce mode. |
| `voteCab($conn, $ctx, $changeId, $in)` | The acting analyst votes `Approve`, `Reject` or `Abstain`. Needs an open round and a roster place, and refuses a second vote. Writes the member row and a `change_approval_votes` row, then counts the round. |
| `moveToCompany($conn, $ctx, $changeId, $targetTenantId)` | 5.8.0, [#390](https://github.com/edmozley/freeitsm/issues/390). The one place a change changes company - the right-click item (`api/change-management/move_to_company.php`) and `POST /changes/{id}/move-to-company` both call it. Locks the change first, refuses (naming what is in the way) when a linked ticket is in another company or a linked task cannot follow, then moves the change and its linked tasks with their subtasks in one transaction, with a Company row in the change's and each task's history. Moving tasks needs Tasks write access too. Modelled on `TasksService::moveTaskToCompany()`. |
| `linkTicket()`, `unlinkTicket()` | Link / unlink a ticket (any type) in `change_tickets`; same company required on a multi-company install; audited. |
| `uploadAttachment($conn, $ctx, $changeId, $file, $reference)` | Stores the file through `uploadStoreFile()` (`includes/uploads.php`), hashes it, and inserts the row - in its **own** transaction (it throws if one is already open, because a rollback cannot undo a file move). A repeated `client_reference` with the same name and bytes returns the existing id with `replayed: true`. |
| `auditAttachment()` | The audit row for a file added or removed, with the start of its sha256. `delete_attachment.php` calls it. |

### Rules every write follows

- **One transaction, one row lock.** `inTransaction()` runs the work (or joins the caller's transaction - analyst offboarding moves many records at once), and `lockRow()` takes `SELECT ... FOR UPDATE` on the change. Two last votes landing together used to both tip the threshold; now the second waits.
- **Events after commit.** The `apply*()` methods return closures; `afterCommit()` fires them. A rolled-back save never sends its email.
- **Company scope in one place.** `loadJoined()` 404s a change outside the actor's company scope, the same as one that does not exist. NULL `tenant_id` counts as the Default company. See [Multi-Tenancy Developer Guide](Multi-Tenancy-Developer-Guide).
- **Read only is refused in the service too.** `assertCanWrite()` refuses an actor whose module level is `read`, so an API key acting as a read-only analyst cannot write either. It is deliberately **not** called by `voteCab()` or `decideApproval()`: approving is identity, not a write, so a read-only approver can still approve.
- **Risk** (since #246). Ratings are validated and assessed by `ChangeRiskPolicy` (`includes/changes/risk_policy.php`) on a **risk policy**: the change's own version, or the one in use for a first rating. The result is read from the policy's matrix - never by banding the score, which is still likelihood x impact. `risk_level` stores the result's word: on the built-in 5 x 5 the same **English word** as before (Low ... Critical), which the front end translates for display; on a saved policy the organisation's own word, shown as typed. `risk_policy_version_id` (NULL = built-in) records the scale. A full-form save that sends a change's own ratings back leaves an older change on its scale; different ratings or `risk_reassess` move it to the current policy. The whole model is in [Change risk policies - Developer Guide](Change-Risk-Policy-Developer-Guide).
- **Dates** go through `parseDate()` to UTC `Y-m-d H:i:s`; an unparseable one is a 400.
- **People** must exist and be active (`resolveAnalyst()`); the audit trail names them, not their ids.

## The lifecycle in code

A status's name means nothing to the code - its **stage** does. `CHANGE_STAGES` in `includes/changes/approvals.php` is `draft`, `awaiting`, `approved`, `implementing`, `done`, `stopped`; `stageOf()` reads it, and a NULL stage means "not classified yet". When the code needs to move a change it asks `changeStatusForStage($conn, $stage)` for the first active status in that stage - never a name. Why: [Part 1 §3](Approvals-and-Evidence-1-Change-Approvals#3-statuses-get-a-stage-not-a-name).

What `applyUpdate()` does when the stage changes:

| Move | What happens to the round |
|---|---|
| into `awaiting` | `changeApprovalGuardSubmit()` checks somebody independent can decide it (Enforce); the old round is closed (`withdrawn` or `superseded`), CAB votes are cleared, a new round opens. Fires `change.submitted` or `change.resubmitted`. |
| into `approved` by hand | Stamps `approval_datetime` and records a `manual` round, so the history never shows a vote that did not happen. Fires `change.approved` with route `manual`. |
| back to `draft`, or past the decision by hand | The round is `withdrawn` (an emergency round stays open into Implementing and Done). Fires `change.approval_withdrawn`. |
| a material edit while a round stands | Where an edit withdraws approval (Enforce, or Settings say so): the round is superseded, an approved change goes back to awaiting, and a new round opens. Otherwise nothing is written and the panel says "approved against an earlier version". |

**The guard.** In Enforce mode every path that sets `status_id` calls `changeApprovalGuardMove(?array $round, array $to, array $cfg)`, which refuses (409 `approval_required`) a move into Approved, Implementing or Done without an approved round, except an open emergency round going into Implementing or Done. Record mode never refuses. The editor's status dropdown disables what the guard would refuse, from `allowed_status_ids` (`changeApprovalAllowedStatuses()`, returned by `get.php`) - comfort only.

> ⚠️ The code sketch in [Part 1 §10](Approvals-and-Evidence-1-Change-Approvals#10-the-one-place-the-rule-lives) shows the design-time signature with `$conn`, `$change` and `$from`. The function as built takes `(?array $round, array $to, array $cfg)`, and the row lock is `lockRow()`.

**Settings** come from `changeApprovalSettings()`: the `system_settings` keys in `CHANGE_APPROVAL_DEFAULTS` (every default is the pre-3.8.0 behaviour), normalised into `$cfg`. In Enforce mode `edit_withdraws`, `stale_refused` and `delete_refused` are always true.

## CAB and approvers

`changeApprovalRoute()` picks the route for a new round: `cab` when `cab_required`, `approver` when there is a named approver, else `manual`. `routeFor()` makes it `emergency` for a type whose `approval_route` is `emergency`. The other routes - `override`, `pre_authorised`, `legacy` - are written by the code that records them.

`applyVote()` counts only **this round's** counted votes from `change_approval_votes`:

- one counted required **Reject** → the round is rejected and an awaiting change moves to `rejectTarget()` (the Settings choice if it is still an active Draft or Stopped status, else the first Draft one);
- `all`: every counted required member approves; `majority`: more than half → approved, and an awaiting change moves to the first approved-stage status;
- Abstain never moves anything; optional members never count;
- `voteCounts()`: in Enforce mode the change's own people (`changeApprovalOwnPeople()`) are recorded but not counted, unless Settings allows it. In Record mode they count and the round is marked not independent.

A vote or decision carries the round id and `content_hash` the page was drawn with; `changeApprovalCheckVersion()` marks it `was_current = 0` or refuses it. Full design: [Part 1 §5](Approvals-and-Evidence-1-Change-Approvals#5-rounds-votes-and-decisions) and [§7](Approvals-and-Evidence-1-Change-Approvals#7-independence---approving-your-own-change).

**Who may set up the approval.** Setting the approver, `cab_required`, `cab_approval_type` or the roster needs `analystMayAct($conn, $actorId, Cap::CHANGES_CHOOSE_APPROVERS)`, which only bites when Settings → Approvals restricts it. See [Part 3](Approvals-and-Evidence-3-Approver-and-Reviewer-Access).

## Standard changes (templates)

`ChangeTemplates` (`includes/changes/templates.php`). The Templates tab edits the working draft in `change_templates`; `submitVersion()` freezes it as a `change_template_versions` row; `approveVersion()` approves it (superseding the previous approved one; the version's author cannot approve it unless Settings allows approving your own); `retire()` retires the template. `mayUse()` reads `change_template_teams` (no rows = everyone with the module).

In the service, `preAuthorise()` calls `ChangeTemplates::check()`: the version must be approved and not retired, templates must be switched on, the person must be allowed to use it, and the sha256 of the template's **fixed** fields must still match the change (`fixedHash()`). If so, it records an approved `pre_authorised` round and moves an awaiting change on to Approved. If not, the change takes the normal route. With templates switched off they still pre-fill a change; they never approve one. Design: [Part 1 §8](Approvals-and-Evidence-1-Change-Approvals#standard-changes---from-an-approved-template).

## Text history and evidence

`ChangeRevisions::FIELDS` lists the eight long-text fields that keep every version: the six rich-text bodies plus `pir_lessons_learned` and `pir_follow_up`. `write()` stores the whole new value in the same transaction as the save; `ensureBaseline()` first stores the old value as a baseline ("as found when history began") for a change older than the feature. The audit row is `text_edit` with `Revision #<id>`. Design: [Part 2](Approvals-and-Evidence-2-Change-Text-History).

`change-management/evidence.php` renders the evidence pack on the server: the change, every round and vote, every text version, the audit trail, comments including deleted ones, and attachments with sha256. Taking it writes an `evidence_export` audit row. Every stored text is printed through `sanitiseUserHtml()` or escaped. The share menu's **PDF** option is a different, client-side export (`shareChangePdf()` / `buildPdfContent()` / `changePdfDocument()`): html2canvas draws the content off screen at the printable width and the picture is cut into A4 pages, each placed in the PDF by FreeITSM's shared PDF writer (`FitsmPdf.create()`, on PDFKit since #254 - see [PDF writer - Developer Guide](PDF-Writer-Developer-Guide)). Until 4.1.0 html2pdf did this with its own older copy of jsPDF bundled inside it; the three steps then moved into `changePdfDocument()` so the install had one, current jsPDF, and since #254 there is no jsPDF at all. The text colour is set there too - inherited from a dark theme it came out pale grey on the white page.

## The UI endpoints

All need a session and `requireModuleAccessJson('changes')`. Writes also call `requireModuleWriteJson('changes')` (Read only access is refused there and in the service). Voting (`submit_cab_vote.php`) and the approver decision (`decide_approval.php`) deliberately do not.

| Group | Endpoints |
|---|---|
| Read | `list.php` (status and search filters, counts; `?analysts=1` for the people list), `get.php` (the change plus `approval`, `approval_rounds`, `approval_rules`, `template`, `allowed_status_ids`), `get_calendar_changes.php`, `get_approvals.php` (`filter` = `all`, `assigned`, `requested`, `cab`), `get_audit.php`, `get_comments.php`, `get_revisions.php`, `get_revision.php`, `get_attachment.php`, `get_field_layout.php`, `get_usable_templates.php`, `list_linkable_tickets.php` |
| Write | `save.php` (create or full update - maps the UI's date keys to the service's `*_at` keys), `update_field.php` (one field), `cancel.php`, `delete.php`, `save_comment.php`, `delete_comment.php`, `save_cab_members.php`, `upload_attachment.php`, `delete_attachment.php`, `link_ticket.php`, `unlink_ticket.php`, `move_to_company.php`, `send_share_email.php`, `override_approval.php` |
| Approve | `submit_cab_vote.php`, `decide_approval.php` |
| Settings | `save_/delete_change_status.php`, `_priority`, `_type`, `_impact` (each behind its own `Cap::CHANGES_*`), `save_field_layout.php` (`Cap::CHANGES_FIELDS`, against the fixed catalogue in `_field_catalogue.php`), `get_/save_approval_settings.php` (`Cap::CHANGES_APPROVALS`), `get_templates.php` / `save_template.php` (`Cap::CHANGES_TEMPLATES`), `template_action.php` (`action` = `approve` or `retire`, `requireActionJson(Cap::CHANGES_TEMPLATES_APPROVE, $conn)`) |

The file list in [Part 1 §15](Approvals-and-Evidence-1-Change-Approvals#15-the-files)) names `approve_template_version.php`, `retire_template.php` and `get_approval_rounds.php`. As built, the first two are `template_action.php`, and the rounds come back inside `get.php`.

## The front end

`assets/js/change-management.js` is split into regions by `// ============ Name ============` comments. The ones worth knowing:

| Region | Main functions |
|---|---|
| Initialization | the `DOMContentLoaded` handler - loads layout, lookups, analysts and the list; opens `?change_id=` (also `open`, `change`, `id`) or create mode for `/new/` |
| Form Layout | `loadFormLayout()`, `isFieldVisible()`, `refreshFormLayout()` - places the fixed fields into the configured sections |
| Data Loading | `loadStatuses()`, `loadChanges()` (`list.php`), `updateCounts()` |
| View Change Detail | `viewChange()` (`get.php`), `renderChangeDetail()` |
| Linked tickets (function names kept from when it said "incidents") | `renderLinkedIncidents()`, `linkChangeIncident()`, `unlinkChangeIncident()` |
| Risk Matrix / PIR | `renderPirDetail()`, `updateRiskScore()`, `updatePirVisibility()`, and since #246 `setEditorRiskScale()` / `reassessRisk()`. The matrix, badges, level names and colours come from `window.ChangeRisk` in `assets/js/change-risk.js`, drawn on the version each change was rated under; the old browser copy of the bands (`riskLevelForScore()`) and `renderRiskMatrix()` are gone - both sides read the same matrix. `change-table.js` names the level through `ChangeRisk` too. See [Change risk policies - Developer Guide](Change-Risk-Policy-Developer-Guide#the-screen-assetsjschange-riskjs). 4.8.0, #231: the rating guide (`#riskGuide`, opened by the `.cm-risk-help-btn` buttons) is static markup in `index.php`, toggled by a small block beside `updateRiskScore()`; Escape is caught in the capture phase so it closes the guide without closing the editor |
| Activity Timeline | `loadActivityTimeline()` - fetches `get_audit.php` and `get_comments.php` in parallel and merges them newest first; `renderActivityTimeline()`, `postComment()` |
| Create / Edit | `openCreateChange()`, `editCurrentChange()`, `loadChangeTemplatePicker()`, `applyChangeTemplate()`, `applyApprovalEditorRules()` (disables statuses and locks the approval set-up), `savingWithdrawsApproval()` (warns before a material edit) |
| Save / Delete | `saveChange()` (saves, then the CAB roster when CAB is on), `deleteCurrentChange()`, `confirmDelete()` |
| Attachments | `setupFileUpload()`, `uploadFiles()`, `deleteAttachment()` |
| TinyMCE / tabs | `initEditors()`, `destroyEditors()`, `switchTab()` - the six rich-text fields share one tabbed widget |
| CAB editor | `toggleCabConfig()`, `addCabMember()`, `renderCabMemberChips()` |
| CAB Review Panel | `renderApprovalPanel()`, `renderCabReviewPanel()`, `submitCabVote()`, `submitApproverDecision()`, `handleStaleApproval()`, `openOverrideDialog()`, `cancelCurrentChange()` |
| Share | `shareChangeLink()`, `shareChangePdf()`, `sendShareEmail()`, `buildPdfContent()`, `changePdfDocument()` |
| Context menu | `openChangeContextMenu()`, `saveChangeFieldFromContext()` (status, priority, type, impact through `update_field.php`), `moveChangeToCompanyFromContext()` |

The table view's inline edit (`change-table.js`) posts one field to `update_field.php`; status is not editable there.

## Linked tickets (4.9.0, [#245](https://github.com/edmozley/freeitsm/issues/245))

Changelog #2730, commit `41fa6fd43`. Any ticket - an incident, a request, a problem report, whatever types the install has - could always be linked to a change; nothing in the code ever filtered by type. The screen just called them all "incidents". 4.9.0 changed the wording to "tickets" in every locale and shows each linked ticket's type. The table, the API field and the stored audit marker were deliberately left alone, and that is most of what a developer needs to know here.

### The table

`change_tickets` in `database/freeitsm.sql`:

```sql
CREATE TABLE IF NOT EXISTS `change_tickets` (
    `id`               INT NOT NULL AUTO_INCREMENT,
    `change_id`        INT NOT NULL,
    `ticket_id`        INT NOT NULL,
    `created_by_id`    INT NULL,
    `created_datetime` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`id`),
    UNIQUE KEY `uq_change_ticket` (`change_id`, `ticket_id`),
    KEY `ix_ctickets_ticket` (`ticket_id`),
    CONSTRAINT `fk_ctickets_change` FOREIGN KEY (`change_id`) REFERENCES `changes` (`id`) ON DELETE CASCADE,
    CONSTRAINT `fk_ctickets_ticket` FOREIGN KEY (`ticket_id`) REFERENCES `tickets` (`id`) ON DELETE CASCADE
```

A plain many-to-many: a ticket can be linked to several changes and a change to several tickets, once each (`uq_change_ticket`). There is no type column, and none is needed - the type is the ticket's own `ticket_type_id`, read through a join when it is shown. The link goes with either side when that side is deleted.

### Choosing a ticket: `list_linkable_tickets.php`

`api/change-management/list_linkable_tickets.php?change_id=&q=` feeds the **Link ticket** picker. It builds its `WHERE` in steps:

```php
// Scope to the change's own company (matches the same-company rule in link_ticket).
$where = " WHERE t.deleted_datetime IS NULL AND t.closed_datetime IS NULL";
$params = [];
if (isMultiTenant($conn)) {
    $ct = $conn->prepare("SELECT tenant_id FROM changes WHERE id = ?");
    $ct->execute([$changeId]);
    $cten = $ct->fetchColumn();
    $eff = ($cten === null || $cten === false) ? getDefaultTenantId($conn) : (int) $cten;
    if ($eff === getDefaultTenantId($conn)) {
        $where .= " AND (t.tenant_id = ? OR t.tenant_id IS NULL)";
        $params[] = $eff;
    } else {
        $where .= " AND t.tenant_id = ?";
        $params[] = $eff;
    }
}

// Exclude already-linked.
$where .= " AND t.id NOT IN (SELECT ticket_id FROM change_tickets WHERE change_id = ?)";
$params[] = $changeId;
```

- **Open, not trashed.** `deleted_datetime IS NULL` drops the ticket trash; `closed_datetime IS NULL` drops closed tickets. A status that is not `is_closed` (such as a *Resolved* status set up that way) is still offered.
- **The change's company, not the analyst's.** On a multi-company install the picker lists only tickets in the same company as the **change**, because the service would refuse anything else (below). A change with a NULL `tenant_id` belongs to the Default company, and Default-company tickets can have NULL too, hence the `OR t.tenant_id IS NULL` branch. A single-company install skips the block entirely.
- **Not already linked**, through the `NOT IN` subquery on this change's own links.
- An optional `?q=` adds `t.ticket_number LIKE ? OR t.subject LIKE ?`.

The select is where #245 added the type:

```php
$sql = "SELECT t.id, t.ticket_number, t.subject, t.created_datetime,
               ts.name AS status, tt.name AS ticket_type, COALESCE(NULLIF(TRIM(u.display_name),''), u.email) AS requester
        FROM tickets t
        LEFT JOIN ticket_statuses ts ON ts.id = t.status_id
        LEFT JOIN ticket_types tt ON tt.id = t.ticket_type_id
        LEFT JOIN users u ON u.id = t.user_id
        $where
        ORDER BY t.created_datetime DESC
        LIMIT 200";
```

`LEFT JOIN`, not `JOIN`: `tickets.ticket_type_id` is nullable, and a ticket with no type (or a type since deleted) must still be offered, just without a pill. The requester falls back from a blank display name to the email address.

### Showing the links: `get.php`

`api/change-management/get.php` returns the links inside the change:

```php
// Linked tickets - any type, not only incidents (GH #245); the key stays 'incidents'
// because the screen and older callers read it. Degrades to [] if the table isn't present yet.
$change['incidents'] = [];
try {
    $incSql = "SELECT t.id, t.ticket_number, t.subject, ts.name AS status, tt.name AS ticket_type
               FROM change_tickets ct
               JOIN tickets t ON t.id = ct.ticket_id
               LEFT JOIN ticket_statuses ts ON ts.id = t.status_id
               LEFT JOIN ticket_types tt ON tt.id = t.ticket_type_id
               WHERE ct.change_id = ? AND t.deleted_datetime IS NULL
               ORDER BY t.created_datetime DESC";
```

Unlike the picker, closed tickets **are** shown - a link made while a ticket was open stays visible after it closes. Trashed tickets are hidden but the link row survives, so restoring the ticket from the trash brings the link back.

> **TRAP: the response key is `incidents` and stays `incidents`.** `renderLinkedIncidents()` reads `c.incidents`, and anything outside the screen that reads `get.php` may too. The field was not renamed with the wording; it now holds tickets of every type.

### Writing the links: `ChangesService::linkTicket()` / `unlinkTicket()`

`api/change-management/link_ticket.php` and `unlink_ticket.php` are thin adapters (they also accept a `ticket_number`, looked up to an id). The rules are in `includes/services/changes.php`:

```php
// Same-company rule: NULL normalises to Default.
if (isMultiTenant($conn)) {
    $default = getDefaultTenantId($conn);
    $cTid = $change['tenant_id'] === null ? $default : (int)$change['tenant_id'];
    $tTid = $ticket['tenant_id'] === null ? $default : (int)$ticket['tenant_id'];
    if ($cTid !== $tTid) {
        throw new ServiceError('validation', 'invalid_field', 'That ticket belongs to a different company than this change.');
    }
}
```

Before that, `linkTicket()` calls `assertCanWrite()`, loads the change through `loadJoined()` (a change outside the actor's company scope is a 404), and checks the actor can see the ticket too (`canAccessTenantRow($conn, $ctx, 'tickets', $ticketId)`). The same-company rule is a separate, stricter check: an analyst who can see both companies still cannot link a ticket in one to a change in the other. A duplicate is refused with a `conflict` before the insert, so the unique key is never the thing that answers.

Then the link and its audit row:

```php
$conn->prepare("INSERT INTO change_tickets (change_id, ticket_id, created_by_id, created_datetime) VALUES (?, ?, ?, UTC_TIMESTAMP())")
     ->execute([$changeId, $ticketId, $actorId]);
// TRAP: 'Linked incident' is a stored marker, not wording - the timeline matches it
// (change-management.js) and shows the translated "linked ticket". Renaming it would
// orphan every existing history row; the screen went neutral in GH #245, this stays.
self::auditWrite($conn, $changeId, $actorId, 'field_change', 'Linked incident', null, $ticket['ticket_number']);
```

`unlinkTicket()` reads the ticket number first (falling back to `#<id>`), deletes the row (404 `Link not found.` when nothing was deleted), and writes the mirror image: the same `field_name`, with the number in `old_value` and `new_value` NULL:

```php
self::auditWrite($conn, $changeId, $ctx->actorId, 'field_change', 'Linked incident', $ticketNumber, null);
```

Both touch `changes.modified_datetime`.

### TRAP: `'Linked incident'` is a marker, not a label

The audit trail stores `field_name = 'Linked incident'` for both directions. The activity timeline in `assets/js/change-management.js` (`renderActivityTimeline()`) recognises the rows by that exact string and draws them in the reader's language:

```js
} else if (entry.field_name === 'Linked incident') {
    description = entry.new_value
        ? `${window.t('change-management.detail.linked_incident')} <span class="new-val">${escapeHtml(entry.new_value)}</span>`
        : `${window.t('change-management.detail.unlinked_incident')} <span class="old-val">${escapeHtml(entry.old_value)}</span>`;
```

`new_value` set means linked, `old_value` set means unlinked. The keys kept their old names too; their English is now `'linked_incident' => 'linked ticket'` and `'unlinked_incident' => 'unlinked ticket'` in `lang/en/change-management.php`.

**Do not rename the stored string.** Every change on every install already has rows saying `Linked incident`. Change the service to write `Linked ticket` and the old rows stop matching, falling through to the generic `changed <strong>Linked incident</strong> to ...` line, while new rows show differently from old ones. To change the wording, change the translation, never the marker. The same reasoning kept the JS function names (`renderLinkedIncidents()`, `linkChangeIncident()`, `unlinkChangeIncident()`) and the CSS classes (`.linked-incidents-table` and friends).

### The screen: `renderLinkedIncidents()` and the type pill

Each linked ticket's row now carries its type beside the number, only when there is one:

```js
<td><a href="../tickets/index.php?ticket_id=${i.id}" target="_blank" rel="noopener">${escapeHtml(i.ticket_number || ('#' + i.id))}</a>${i.ticket_type ? ` <span class="linked-ticket-type">${escapeHtml(i.ticket_type)}</span>` : ''}</td>
```

The type name is set by an administrator, so it is escaped like everything else in the row. The picker (`loadLinkableIncidents()`) shows it in the meta line between the number and the status: `${t.ticket_type ? ' &middot; ' + escapeHtml(t.ticket_type) : ''}`.

The pill, in `assets/css/change-management.css`, uses theme variables with light fallbacks so it follows dark mode:

```css
.linked-ticket-type {
    display: inline-block;
    margin-left: 6px;
    padding: 1px 8px;
    border-radius: 10px;
    background: var(--surface-2, #f3f4f6);
    border: 1px solid var(--border, #e5e7eb);
    color: var(--text-muted, #6b7280);
    font-size: 12px;
    font-weight: 500;
    white-space: nowrap;
}
```

### Testing it

No test in `tests/` covers linked tickets. By hand, on a test install:

1. Link a ticket of a non-incident type to a change: the picker shows its type in the meta line, the row shows the pill, and the timeline says *linked ticket*. Unlink it: *unlinked ticket*.
2. A change whose history has links from before 4.9.0 still shows them as *linked ticket* lines, not as `changed Linked incident` - the marker check.
3. A ticket with no type links and shows with no pill.
4. Multi-company: a change in company A lists only company A's tickets; posting another company's ticket id to `link_ticket.php` is refused.
5. Switch to dark mode and check the pill is readable.

## Configuration items *(after 5.19.0, [#509](https://github.com/edmozley/freeitsm/issues/509))*

Changelog #3357. A change names the CMDB objects it works on; the change page then shows what else those objects could take down and whether another change is on them at the same time. User side: [Change Management](Change-Management#configuration-items-on-a-change-after-5190-509).

### Files

| File | What it does |
|---|---|
| `includes/services/changes.php` | `ciLinksReady()`, `linkCi()`, `unlinkCi()`, `ciPicture()` - every rule |
| `api/change-management/change_cis.php` | the change page's endpoint: GET the picture, POST `action` link / unlink (`requireModuleWriteJson('changes')`) |
| `api/cmdb/get_object_changes.php` | the CI page's Changes card - gated on CMDB access to the CI, then Changes access, then `activeTenantFilter` on each change |
| `assets/js/change-management.js` | `loadChangeCis()`, `cmCiSearch()`, `linkChangeCi()` / `unlinkChangeCi()` - the section is a placeholder `#cmCisSection` filled after the detail view is drawn |
| `cmdb/object.js` | `loadCiChanges()` + `changesHtml()` - the Changes card |
| `api/v1/resources/changes.php`, `api/v1/resources/cmdb.php` | `apiChangeCisList/Link/Unlink`, `apiCmdbObjectChanges` |
| `tests/change-cmdb-links.php` | 18 checks - see [Developer tests: Changes](Developer-Tests-Changes#testschange-cmdb-linksphp) |

### The table

```sql
CREATE TABLE IF NOT EXISTS `change_cmdb_objects` (
    `id`               INT NOT NULL AUTO_INCREMENT,
    `change_id`        INT NOT NULL,
    `cmdb_object_id`   INT NOT NULL,
    `created_by_id`    INT NULL,
    `created_datetime` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`id`),
    UNIQUE KEY `uq_change_cmdb_objects` (`change_id`, `cmdb_object_id`),
    KEY `idx_change_cmdb_objects_ci` (`cmdb_object_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

The same shape as `change_tickets` and `ticket_cmdb_objects`: once per pair (`uq_change_cmdb_objects`), and a key on the CI for the CI page and the overlap query. No foreign keys, like the rest of the CMDB link tables; the deletes below clean up instead. `created_by_id` is in the analyst offboarding map (`includes/analyst_lifecycle.php`, kind `history`).

### Linking: the same-company rule

`linkCi()` refuses an object the actor cannot see (`canAccessTenantRow` - "not found"), then one whose company differs from the change's, with `NULL` normalised to the Default company - the rule ticket links already follow. A duplicate is caught from the unique key (MySQL 1062) and becomes a `conflict` (409 over REST) rather than a check-then-insert race. Each link and unlink writes a `change_audit` row with `field_name` `Configuration item` and the CI's name, so the Activity timeline needs no new code.

### What else it could affect

```php
        $affected = [];
        foreach ($linked as $id) {
            $blast = cmdbBlastRadius($conn, $id, cmdbImpactTenantScope($conn, $id));
            foreach ($blast['nodes'] as $n) {
                $nid = (int)$n['id'];
                if (in_array($nid, $linked, true) || isset($affected[$nid])) continue;
                $affected[$nid] = ['id' => $nid, 'name' => $n['name'], 'class_name' => $n['class_name'] ?? null];
            }
        }
```

One `cmdbBlastRadius()` per linked CI - the engine behind *If this failed* ([CMDB impact analysis](CMDB-Impact-Analysis-Developer-Guide)) - within that CI's company (`cmdbImpactTenantScope`), merged by id. The linked CIs themselves are left out: they are the change, not its side effects. Retired CIs never appear, because the walk already skips them (#510). The screen groups the result by class:

```js
    // Group what else is affected by class, as the request asked.
    const byClass = {};
    affected.forEach(a => { (byClass[a.class_name || '-'] = byClass[a.class_name || '-'] || []).push(a); });
```

It is **information only**: nothing writes to the change's Impact or risk score. That was deliberate - the request asked to *see* what a change could affect, and the risk policy ([Change Risk Policies](Change-Risk-Policies)) belongs to the analyst.

### Overlapping changes

Another change counts when it is linked to one of the same CIs, is not in a closed status, and its work window overlaps this one's (`start < our end AND end > our start` - touching windows do not overlap). Both changes need a work start and end. It is a warning on the page, never a block: two changes on one server at once can be planned.

```php
            // TRAP: a CI with no company can be linked from changes in several companies -
            // never name another company's change here.
            $scoped = $ctx->companyScope !== null && isMultiTenant($conn);
            $def = $scoped ? getDefaultTenantId($conn) : 0;
            foreach ($ov->fetchAll(PDO::FETCH_ASSOC) as $o) {
                $tid = $o['tenant_id'] === null ? $def : (int)$o['tenant_id'];
                unset($o['tenant_id']);
                if (!$scoped || in_array($tid, $ctx->companyScope, true)) $overlaps[] = $o;
            }
        }
```

> ⚠️ **TRAP:** the overlap query starts from the CI, not from the change, so it can reach changes in **other companies** when a CI has no company. The loop above drops them for a company-scoped actor. Never return the query's rows straight to the screen.

### Deletes

`deleteChange()` removes the change's rows (`if (self::ciLinksReady($conn))`), and `CmdbService::deleteObject()` removes the links of every CI it deletes:

```php
            // GH #509: and its links to changes (the change's audit keeps the name).
            try { $conn->prepare("DELETE FROM change_cmdb_objects WHERE cmdb_object_id IN ($ph)")->execute($ids); }
            catch (PDOException $e) { if (($e->errorInfo[1] ?? 0) != 1146) throw $e; }   // before Database Verification
```

The 1146 guard is for an install whose CMDB delete runs before Database Verification has created the table. The change's audit keeps the CI's name after the CI is gone.

### Who sees it

- The change page section shows only when `window.CHG_SHOW_CMDB` is true - `analystCanAccessModule(..., 'cmdb')` in `change-management/index.php`. Without CMDB access the analyst could not open the objects it links to.
- With Read only access to Changes (`MODULE_LEVEL === 'read'`) the list shows, the search box and the unlink buttons do not; `change_cis.php` refuses a POST anyway.
- The CI page card shows only when the endpoint says `ready` and not `no_access` (the analyst cannot open Changes).

### REST

`GET` / `POST /changes/{id}/configuration-items` and `DELETE /changes/{id}/configuration-items/{cmdb_object_id}` (scopes `changes.read` / `changes.update`) call the same service methods with `ActorContext::fromApiKey()`. `GET /cmdb/objects/{id}/changes` (scope `changes.read`, since it lists changes) loads the CI with the key's company check, then filters the changes with `apiKeyTenantFilter`. OpenAPI: `ChangeConfigurationItems`, `ChangeCiLinkResult`, `CmdbLinkedChange`; catalogue entries in `api/v1/spec.json`.

### Decisions

| Decision | Why | Who |
|---|---|---|
| Links are made on the change; the CI page only lists them | the change is where the person planning the work is; one place to add avoids two half-used pickers | Me, from the request |
| "Could affect" is shown, never written into Impact or the risk score | the request asked to see it; the risk policy and Impact stay the analyst's judgement | Me |
| Overlaps warn, never block | two changes on one server in one window are often planned together | Me |
| Only open changes count as overlapping | a closed change is not going to happen | Me |
| No new settings | nothing here changes behaviour until someone links a CI, and the section is hidden from analysts without CMDB access | Me |

## The list's labelled columns *(5.8.0, #3060)*

User page: [Change Management](Change-Management). The list used to end each row with four unlabelled pills - risk, type, priority, status - and because risk and priority share words, *"MEDIUM ... Medium"* was risk then priority with nothing to say which. `renderChangeList()` in `assets/js/change-management.js` now draws a header row and one cell per column:

```js
const colLabel = k => window.t('change-management.table.col_' + k);
// A status's own colour from Settings (statuses are configurable; a custom one has no CSS class).
const statusColourStyle = name => {
    const st = changeStatuses.find(x => x.name === name);
    return st && /^#[0-9a-f]{3,8}$/i.test(st.colour || '') ? ` style="color:${st.colour}"` : '';
};
const cell = (k, html) => `<span class="chg-cell chg-cell-${k}"><span class="chg-cell-label">${escapeHtml(colLabel(k))}</span>${html || '<span class="chg-cell-none">-</span>'}</span>`;
const head = `<div class="chg-list-head" aria-hidden="true"><span>${escapeHtml(colLabel('ref'))}</span><span>${escapeHtml(colLabel('title'))}</span>`
    + ['risk', 'priority', 'type', 'status'].map(k => `<span>${escapeHtml(colLabel(k))}</span>`).join('') + `</div>`;
```

- **The labels are the table's** (`change-management.table.col_*`), so the list and the Table view can never call a column two different things.
- **One grid for the header and every row** on a desktop (`#changeList .chg-list-head, #changeList .change-card { display: grid; grid-template-columns: 90px minmax(0, 1fr) 120px 110px 110px 160px; }`, with `.change-card-badges { display: contents; }` so its cells join the row's grid). On a phone (`max-width: 768px`) the header is hidden and each cell shows its `.chg-cell-label` with a colon.
- **The values keep their colour classes** (`risk-badge`, `priority-badge high`, `status-badge in-progress`...) - the same ones the detail view and the table use - but the list's CSS, scoped to `#changeList`, draws them as coloured text with a dot (`::before`, `background: currentColor`) instead of a filled pill. A dark theme lifts them with `filter: brightness(1.45) saturate(1.1)`, except Critical, whose `--danger-accent` is already the dark theme's own red.
- **`statusColourStyle()`**: statuses are configurable, so a custom one has no CSS class. Its colour from Settings is applied inline - after a strict hex check, because it lands in a `style` attribute.
- **An empty value shows `-`.** A change with no type, priority or status used to stop the whole list drawing (`null.toLowerCase()`): the count updated and no rows appeared. The class names are now built with `String(c.x || '')`.

### Coloured or plain: `change_list_labels`

A per-person preference (Ed, 2026-11-20), in **Preferences** beside the Watchtower choices, saved through `api/system/set_user_preference.php` like the others and listed in `includes/preference_templates.php` (`'change-labels' => ['change-management.list_labels.heading', ['change_list_labels']]`) so it travels with preference templates. Values: empty (coloured, the default) or `plain`.

`change-management/index.php` reads it once and puts a class on `<body>`:

```php
$chgPlain = false;
try {
    $__cp = connectToDatabase()->prepare("SELECT preference_value FROM user_preferences WHERE analyst_id = ? AND preference_key = 'change_list_labels' LIMIT 1");
    $__cp->execute([(int)($_SESSION['analyst_id'] ?? 0)]);
    $chgPlain = $__cp->fetchColumn() === 'plain';
} catch (Throwable $e) { $chgPlain = false; }
$__bodyClasses = trim(($cmLevel === 'read' ? 'module-read-only' : '') . ($chgPlain ? ' chg-plain-labels' : ''));
```

and the CSS does the rest - no JavaScript branch, so nothing re-renders differently:

```css
body.chg-plain-labels #changeList .change-card-badges .status-badge { color: var(--text, #333) !important; font-weight: 400; }
body.chg-plain-labels #changeList .change-card-badges .status-badge::before { display: none; }
```

> **TRAP:** the `!important` is there to beat `statusColourStyle()`'s inline colour. Everything is scoped to `#changeList`: the detail view, the Table and the PDF keep their pills whatever the preference says.

## The PDF *(5.8.0, #3062)*

**Share → Export as PDF** and the PDF attached by **Email link and PDF** both come from `changePdfDocument(buildPdfContent())`. Since GH #254 the writer is the shared `FitsmPdf` (`assets/js/pdf-writer.js`); `changePdfDocument()` draws the content with html2canvas at the printable width and slices it into A4 pages.

### Branding: `window.CHG_BRAND`

```php
// change-management/index.php
<script>window.CHG_BRAND = <?php echo json_encode(['logo' => brandingCustomLogoUrl(), 'name' => systemName()], JSON_HEX_TAG | JSON_HEX_AMP | JSON_HEX_APOS | JSON_HEX_QUOT); ?>;</script>
```

`brandingCustomLogoUrl()` (`includes/branding.php`) returns the organisation's own logo from System → Branding, or **null** when only the bundled one is set - an exported document never carries FreeITSM's logo (GH #254). `buildPdfContent()` puts the logo on the left and the system name with *Generated ...* on the right, above the reference and title. `changePdfDocument()` waits for every `<img>` in the content to load before drawing, or the header comes out blank.

### Everything the change shows, from the view's own renderers

After the summary table and the written sections, the PDF appends what the detail view shows, **built by the same functions**, so the PDF can never disagree with the screen:

```js
if (c.risk_likelihood && c.risk_impact_score) html += `<div style="margin-top: 20px;">${ChangeRisk.matrix(c)}</div>`;
if (c.status_stage === 'done' && (c.pir_was_successful !== null || c.pir_actual_start || c.pir_lessons_learned)) html += renderPirDetail(c);
try { html += renderApprovalPanel(c); } catch (e) { /* approvals not in use */ }
html += renderLinkedIncidents(c);
// + attachment names, and the activity timeline copied from #activityTimeline as it is on screen
```

Then a document has nothing to click, so the controls those renderers draw are stripped:

```js
container.querySelectorAll('button, input, textarea, select, .comment-input-area, .share-dropdown, [contenteditable="true"]').forEach(el => el.remove());
```

> **TRAP:** html2canvas cannot draw rotated text or CSS outlines. The risk matrix's *Likelihood* label is rotated and the change's own square is marked with an outline/box-shadow, so `buildPdfContent()` lays the label flat above the grid and gives the active cell a real `3px solid` border.

### Always light: the `onclone` trick

The reused renderers style themselves with theme tokens, which are pale on a dark theme - the approvals panel came out dark in dark mode (Ed, 2026-11-20). A PDF page is white whatever the screen is, so:

```js
const canvas = await html2canvas(content, { scale: 2, backgroundColor: '#ffffff', onclone: doc => {
    doc.documentElement.setAttribute('data-theme', 'default');   // the built-in light theme (Theme::DEFAULT_THEME)
    doc.documentElement.setAttribute('data-theme-mode', 'light');
} });
```

html2canvas draws a **copy** of the document, and `onclone` changes only that copy - the person's screen never flickers to light. Belt and braces, the off-screen holder also sets the light values of the tokens the sections use (`--text`, `--surface-2`, `--border`...) inline.

## The pinned header *(5.8.0, #3064)*

Scrolling a change keeps `.change-detail-sticky-header` (`position: sticky`) in view. It used to hold the details grid too - up to 13 items - which stayed pinned and left a sliver of the change visible on a laptop. Now only the actions, the reference with its status badges and the title are inside it; the grid is rendered just **after** the sticky block, with its own class:

```js
        ${v('title') ? `<div class="change-detail-title">${escapeHtml(c.title)}</div>` : ''}
    </div>
    ${metaItems ? `<div class="detail-meta-grid chg-meta-below">${metaItems}</div>` : ''}
```

`.detail-meta-grid.chg-meta-below { margin-top: 0; }` takes away the gap the grid had when it was the header's last child. The rule `.change-detail-sticky-header .detail-meta-grid` still exists for anything else that puts a grid inside the header; it no longer matches the change's own.

## AI reads - `change_summary`, `upcoming_changes`, `my_approvals` *(after 6.1.0, MCP expansion Wave 2)*

The AI tools (MCP keys, Talk) read changes through `ChangesService`, never their own SQL - the rule from [MCP expansion - design](MCP-Expansion-Design). Each read takes a **reader** `['analyst_id' => int, 'company_scope' => ?int[]]` and scopes itself with `readerCompanySql()`: the analyst's companies, narrowed by the key's companies, never widened.

| Function | Answers | Used by |
|---|---|---|
| `reference($id)` / `idFromReference($ref)` | `CHG-0042` and back; `42`, `chg-42`, `CHG-0042` all read as 42, anything else 0 | the tools |
| `canRead($conn, $reader, $id)` | the company rule for one change | `summaryFor()` |
| `summaryFor($conn, $reader, $id)` | one change in full, or `null` | `change_summary` |
| `upcomingFor($conn, $reader, $days)` | open changes in their work window now, or starting within `$days` (1-90) | `upcoming_changes` |
| `awaitingFor($conn, $reader)` | changes awaiting approval where the reader is the approver, or a CAB member who has not voted | `my_approvals` (its SQL moved here from `includes/mcp/tools.php`) |

`upcomingFor()` keeps a change that has **started and not ended** as well as one starting soon, and flags it, so the tool can say "in their work window now" first:

```php
(c.work_start_datetime <= UTC_TIMESTAMP() AND (c.work_end_datetime IS NULL OR c.work_end_datetime >= UTC_TIMESTAMP())) AS in_window
...
WHERE COALESCE(cs.is_closed, 0) = 0 AND c.work_start_datetime IS NOT NULL
  AND c.work_start_datetime <= UTC_TIMESTAMP() + INTERVAL ? DAY
  AND (c.work_end_datetime IS NULL OR c.work_end_datetime >= UTC_TIMESTAMP())$cSql
```

`summaryFor()` returns names, not ids, and three things that need care:

- **Text as plain text.** `description`, `reason_for_change` and `rollback_plan` are HTML; they come back as `description_text`, `reason_text`, `rollback_text` (tags stripped, entities decoded). The tool sends them inside `aiUntrustedWrap()` - a rollback plan is text someone typed and may read like an instruction.
- **Linked tickets follow the ticket rules, not the change's.** Seeing a change does not mean seeing every ticket on it, so the linked tickets go through `ticketDepartmentScopeSql()` and the reader's companies, and carry `sensitivity`:

```php
[$dSql, $dArgs] = ticketDepartmentScopeSql($conn, (int)$reader['analyst_id'], 't');
[$tSql, $tArgs] = readerCompanySql($conn, $reader, 't.tenant_id');
$sens = ticketSensitivityReady($conn) ? 't.sensitivity' : "'normal'";
```

  The tool then shows a confidential ticket as "Confidential ticket" by number only, unless Tickets -> Settings' AI policy is `allow` (`ticketAiAllowed()`).
- **Configuration items** come back as `['count', 'names']`; `names` is `null` when the reader has no CMDB access, so the tool says how many and not which.

The design page also said "any freeze" for `upcoming_changes`. FreeITSM has no change freeze periods, so there is nothing to read; the tool lists what is scheduled. If freezes are ever added, `upcomingFor()` is where they belong.

Tests: [`tests/mcp-change-tools.php`](Developer-Tests-Integrations#testsmcp-change-toolsphp).

## Checklists on a change (#558)

User page: [Checklists on a change](Change-Management#checklists-on-a-change-558). Design and decisions: [Change-Checklists-Design](Change-Checklists-Design). Guide with screenshots: [PDF](https://github.com/edmozley/freeitsm/wiki/guides/Checklists-On-Changes-Guide.pdf).

The ticket and task checklists' shape, keyed on a change: attaching **copies** a Checklists template's steps, so editing the template never changes a change already worked. Every step asks for a result (Done / Failed / N/A).

### Files

| File | What |
|---|---|
| `includes/services/checklists.php` | The change section of `ChecklistsService`: `changeChecklistsReady`, `changeChecklists`, `attachTemplateToChange`, `setChangeItemResult`, `removeChangeChecklist`, `changeUnansweredSteps`, `assertChangeCompletionAllowed`, private `changeAudit` |
| `api/change-management/change_checklists.php` | GET `?change_id` (lists, active templates, `can_write`, `required`); POST `attach` / `result` / `remove` - each behind `requireModuleWriteJson('changes')` and `analystCanAccessChange` |
| `assets/js/change-checklists.js` | `ChangeChecklists.mount(el, {changeId})` - the section, the comment dialog (`showConfirm` with `textarea`), and the review summary (`#pirChecklistSummary`) |
| `includes/changes/templates.php` | `draftContent()` freezes `checklist_template_id` into a version |
| `includes/services/changes.php` | Copy on create; the completion rule in `updateChange` |
| `api/change-management/get_templates.php`, `save_template.php`, `change-management/settings/index.php` | The template editor's *Checklist* field |
| `includes/changes/approvals.php`, `save_approval_settings.php` | `change_checklist_require_answers` -> `$cfg['checklist_required']` |
| `change-management/evidence.php`, `assets/js/change-management.js` | Evidence export table; PDF; timeline `checklist` rows |
| `tests/change-checklists.php`, `tests/schema-table-names-unique.php` | Tests (below) |

### Tables

```sql
CREATE TABLE change_checklists (id, change_id, template_id, template_version, title, created_by_id, created_datetime)
CREATE TABLE change_checklist_steps (id, change_checklist_id, title, description, is_mandatory, sort_order,
    result VARCHAR(10) NULL,   -- pass (Done) | fail | na; NULL = not answered
    exception_note TEXT NULL,  -- the comment; required for fail
    answered_by_id, answered_by_name, answered_datetime)
ALTER TABLE change_templates ADD checklist_template_id INT NULL
```

> **TRAP:** the steps table is `change_checklist_STEPS`. `change_checklist_items` is the **older simple list** on a change (description + done), still in the schema. The first build reused that name: `db_verify_schema.php` is one PHP array, so the second key silently replaced the first, and Database Verification grew the old table on the test install with nine columns and a foreign key. `tests/schema-table-names-unique.php` (Schema drift Action) now fails on any table defined twice. See [Code traps](Code-Traps).

### Attaching: a copy, inside the caller's transaction

```php
$own = !$conn->inTransaction();
if ($own) $conn->beginTransaction();
try {
    $conn->prepare("INSERT INTO change_checklists (change_id, template_id, template_version, title, created_by_id, created_datetime)
                    VALUES (?, ?, ?, ?, ?, UTC_TIMESTAMP())")
         ->execute([$changeId, $templateId, self::templateVersionNo($conn, $templateId), (string)$t['title'],
                    $ctx->actorId > 0 ? $ctx->actorId : null]);
    ...
    $ins = $conn->prepare("INSERT INTO change_checklist_steps (change_checklist_id, title, description, is_mandatory, sort_order)
                           VALUES (?, ?, ?, ?, ?)");
```

It opens a transaction only when there is none - because `createChange` calls it **inside** the change's own create transaction (below), and a nested `beginTransaction()` throws.

### The template's checklist is frozen into the version

```php
// includes/changes/templates.php - draftContent()
if (!empty($t['checklist_template_id'])) $content['checklist_template_id'] = (int)$t['checklist_template_id'];
```

Only when set, so a template without one freezes exactly the content (and hash) it always did. A change raised from a version gets that version's checklist - choosing another is a content change and needs a new approval, which is the point of an approved standard change.

```php
// includes/services/changes.php - applyCreate(), after template_version_id is stored
$chkId = (int)($templateVersion['content']['checklist_template_id'] ?? 0);
if ($chkId > 0 && ChecklistsService::changeChecklistsReady($conn)) {
    try {
        ChecklistsService::attachTemplateToChange($conn, $ctx, $changeId, $chkId, true);
    } catch (ServiceError $e) {
        error_log('[changes] change ' . $changeId . ' template checklist ' . $chkId . ': ' . $e->getMessage());
    }
}
```

A checklist deleted since the version was approved is skipped and logged - the change is still created.

### The completion rule

```php
// includes/services/changes.php - updateChange()
if ($targetStage === 'done' && $oldStage !== 'done' && $cfg['checklist_required']) {
    ChecklistsService::assertChangeCompletionAllowed($conn, $changeId, true);
}
```

By **stage**, not status name, so a renamed or added done-stage status is covered. Only the move **into** done: a completed change stays editable. `changeUnansweredSteps()` counts `is_mandatory = 1 AND result IS NULL` - a `fail` is an answer (the requester's decision: show it, don't block). The refusal is `ServiceError('validation', 'checklist_unanswered', ...)` naming up to five steps; the UI shows it as a toast. Because the rule sits in the service, the REST API, the right-click status menu and the AI tools all obey it.

### History

`changeAudit()` writes `change_audit` rows with `action_type = 'checklist'`, `field_name` = the checklist's title, `new_value` = `"step": Done|Failed|Not applicable - comment`. `change_audit.analyst_id` is NOT NULL, so a system actor (id 0) writes no row. The timeline branch in `renderActivityTimeline()` turns them into "attached the checklist X" / "answered a step on X: ...".

### Settings

| Setting | Where | Key | Default | Read by |
|---|---|---|---|---|
| Completing a change with a checklist | Settings -> Approvals | `change_checklist_require_answers` (`system_settings`) | `0` - allowed with steps unanswered | `changeApprovalSettings()['checklist_required']` -> `updateChange` |
| Checklist | Settings -> Templates (per template) | `change_templates.checklist_template_id` | none | `draftContent()` -> version content |

### Tests

`tests/change-checklists.php` (24 checks, ZZ rows removed in `finally`): attach copies in order, skip-if-attached, the copy ignores later template edits, the history row; Failed without a comment refused, an unknown answer refused, counts, who answered, Clear; the setting off completes with blanks, on refuses an unanswered mandatory step (control: with the rule removed those two checks fail), a failed answer and an unanswered optional step still complete, a completed change stays editable; Remove deletes steps; a template's version freezes the checklist and a change raised from it starts with it, a template without one freezes no key. Screen-tested on the test install: answer through the dialog, the history line, the template field saved through the editor, the refusal through `save.php`.

## REST API

`api/v1/resources/changes.php` registers its routes in `api/v1/lib/routes.php` and calls the same `ChangesService` methods with `ActorContext::fromApiKey($apiKey)`, so every rule above applies to the API too. Changes are company-scoped there as well (`changes.tenant_id`). Usage: [REST API: Changes](REST-API-Changes).

## Elsewhere in the product

- **Watchtower** (`includes/watchtower_queries.php`) counts awaiting changes by stage and open emergency rounds through `changeApprovalEmergencyOpenCount()`.
- **Problem Management** links a change to a problem through `change_relations`.
- **Projects** read changes for their links and the "change approved" gate (`includes/projects/gatecheck.php`, `includes/projects/links.php`).
- **Workflows** hear `change.created`, `change.approved`, `change.submitted`, `change.resubmitted`, `change.rejected`, `change.approval_withdrawn` and `change.deleted` - see [Part 1 §11](Approvals-and-Evidence-1-Change-Approvals#11-events) and [Workflows](Workflows).
- **Service Status** - a change announces its outage as planned maintenance (`status_planned.change_id`, `ChangesService::announce()`). See also: [Change Service Status announcements - Developer Guide](Change-Service-Status-Announcements-Developer-Guide).

## Related pages

- [Change Management](Change-Management) - the user page
- [Approvals and evidence - design](Approvals-and-Evidence-Design) · [Part 1 - approvals](Approvals-and-Evidence-1-Change-Approvals) · [Part 2 - text history](Approvals-and-Evidence-2-Change-Text-History) · [Part 3 - approver and reviewer access](Approvals-and-Evidence-3-Approver-and-Reviewer-Access)
- [REST API: Changes](REST-API-Changes) · [Mobile: Change Management](Mobile-Friendly-Change-Management) · [Saved table views - Developer Guide](Saved-Table-Views-Developer-Guide)
- [Module Access Control](Module-Access-Control) · [Roles and Permissions](Roles-and-Permissions)
- [Change Service Status announcements - Developer Guide](Change-Service-Status-Announcements-Developer-Guide)
