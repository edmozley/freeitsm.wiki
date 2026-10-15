# Approvals and evidence 1 - enforceable change approvals

> **Status: proposal, not built.** Part 1 of the [#180 design](Approvals-and-Evidence-Design). Anything marked **today** describes 3.7.0; everything else is the plan.

**What #180 asks for:**

- When enforcement is on, a change cannot enter *Approved* or a later stage without its approval requirement being met, **through every write path, UI and API**.
- An analyst cannot approve their own change through a status edit; changing who approves must follow the configured permissions.
- The approval identifies **the version that was reviewed**; a material edit needs a fresh approval.
- Exceptions (pre-authorised standard changes) are **explicit and traceable**, not a quiet status change.

---

## 1. How a change gets approved today

Every write to a change goes through one class, `ChangesService` in `includes/services/changes.php`, which both the UI endpoints and REST API v1 call ([Service Layer](Service-Layer-Architecture)). That is good news: there is exactly one place to put a rule.

| Path | Calls | What it lets you do to the status today |
|---|---|---|
| Edit form → Save (`api/change-management/save.php`) | `createChange()` / `updateChange()` | **Anything.** The status dropdown lists every active status |
| Right-click a change → Status (`setChangeStatusFromContext()` in `assets/js/change-management.js`) | `updateChange()` via `api/change-management/save.php` | **Anything** |
| Table view inline edit (`api/change-management/update_field.php`) | `updateChange()` | Nothing - status is deliberately not on its whitelist |
| CAB vote (`api/change-management/submit_cab_vote.php`) | `voteCab()` | Pending Approval → Approved (threshold met) or → Draft (a required Reject) |
| REST `POST /changes`, `PATCH /changes/{id}` | `createChange()` / `updateChange()` | **Anything**, including creating a change already *Completed* |
| REST `POST /changes/{id}/cab/vote` | `voteCab()` | As the UI vote |
| Create a change from a ticket (`assets/js/inbox.js`) | `createChange()` via `api/change-management/save.php` | Default status only |
| Analyst offboarding (`includes/analyst_lifecycle.php`) | `updateChange()` | Assignee only |
| Demo data import (`api/system/import_demo_data.php`) | direct `INSERT` | Seeds demo rows; not a user path |

Nothing else writes `changes.status_id`. No workflow action targets changes, there is no bulk edit, and the calendar is read-only.

`updateChange()` has no transition rules. The only approval logic in the product is the CAB threshold inside `voteCab()`, and it only runs while the status is literally named `'Pending Approval'`.

The named **Approver** (`changes.approver_id`) is a label. They have no button, and the help page's *"Approver or CAB signs off"* is not true for them.

---

## 2. The idea in one paragraph

An approval stops being *a status somebody picked* and becomes **a record**: a *round* that opens when a change is submitted, carries a snapshot of exactly what was submitted, collects votes or a decision, and closes as approved, rejected, withdrawn or superseded. The status follows the round, not the other way round. In **Record** mode (the default) nothing is refused - rounds are simply kept, including for a status set by hand, so the history is honest. In **Enforce** mode the status cannot reach an approved stage unless the current round is approved, and the check sits in `ChangesService`, which every path already goes through.

---

## 3. Statuses get a stage, not a name

**Today** the code identifies statuses by their English name, and Settings → Statuses lets anybody holding `changes.statuses` rename them (F3 on the [overview](Approvals-and-Evidence-Design#3-what-i-found-while-mapping-it)). Enforcement built on names would be one rename away from switching itself off.

So each status gets a **stage**, chosen in Settings → Statuses:

| Stage | Means | Seeded statuses | Enforce mode: may a change enter it without a current approval? |
|---|---|---|---|
| `draft` | being written | Draft, Submitted | yes |
| `awaiting` | submitted; a round is open | Pending Approval | yes - entering it **opens** the round |
| `approved` | authorised, not started | Approved | **no** |
| `implementing` | the work is happening | Scheduled, In Progress | **no** (Emergency route excepted) |
| `done` | finished, closed | Completed, Failed | **no** (Emergency route excepted) |
| `stopped` | ended without implementing, closed | Rejected, Cancelled | yes, always |

```php
// includes/db_verify_schema.php - change_statuses
'stage' => 'VARCHAR(20) NULL',   // draft|awaiting|approved|implementing|done|stopped; NULL = not yet classified
```

**Upgrade:** on the Database Verify run that adds the column (the one-time probe pattern used for `is_admin`), each status is classified from its seeded name, exactly as the table above. A status whose name matches none - a custom *"Peer review"*, or *Approved* renamed to *Authorised* - is left `NULL`.

**`NULL` is handled loudly, not guessed.** Settings → Statuses shows an amber *"Choose a stage"* marker on it, and **Enforce cannot be switched on while any active status has no stage**. The alternative, defaulting an unknown status to `draft`, would quietly turn *"Authorised"* into a status anybody could set - the one outcome enforcement exists to prevent.

**Which status does the code move a change to?** The first active status, by `display_order`, in the right stage: `approved` after a successful vote, `awaiting` on a resubmission. The CAB rejection target is a setting ([§5](#5-rounds-votes-and-decisions)). Two rules keep that well-defined: each of the `draft`, `awaiting` and `approved` stages must keep at least one active status (`api/change-management/delete_change_status.php` and `api/change-management/save_change_status.php` refuse the last one), and `is_closed` is set automatically for `done` and `stopped`.

**Every name literal goes:**

| File | Today | Becomes |
|---|---|---|
| `includes/services/changes.php` | `=== 'Approved'`, `'Pending Approval'`, `$statusIdFor('Draft')` | `stage === 'approved'`, `changeStatusForStage($conn, 'awaiting')` |
| `api/change-management/get_approvals.php` | `cs.name = 'Pending Approval'` ×4 | `cs.stage = 'awaiting'` |
| `assets/js/change-management.js` | `c.status === 'Pending Approval'` (vote panel), `'Completed' \|\| 'Failed'` (PIR) | `c.status_stage === 'awaiting'`, `=== 'done'` |
| `includes/watchtower_queries.php` | `cs.is_default = 0` as "submitted" | `cs.stage = 'awaiting'` |

This slice (A) is worth shipping on its own: it fixes F3 for everybody, whatever happens to the rest.

---

## 4. The two modes

Settings → Approvals → **Approval rules**:

| | **Record approvals** (default) | **Enforce approvals** |
|---|---|---|
| Who it is for | Teams who use changes as a record and trust each other | Teams who need the system to be the control, as in #180 |
| Setting a status by hand | Allowed, as today | Refused into `approved`, `implementing` or `done` without a current approval (409 `approval_required`) |
| A hand-set *Approved* | **Recorded** as a round with route `manual`, attributed to whoever set it, and `approval_datetime` stamped (fixes F1) | Not possible - approval comes from a vote or a decision |
| Approving your own change | Allowed, but the round is marked **not independent** and shows so | Refused (unless *Approving your own change* = Allowed) |
| Editing a material field after approval | Approval kept, marked *"approved against an earlier version"* | Approval superseded; the change goes back to awaiting approval |
| Editing the CAB roster or approver after submission | Allowed, audited | Refused outside the Draft stage |

**Why two modes and not a dozen toggles.** Every one of the Enforce rules on its own is a way round the others. Enforcement without the roster lock is beaten by adding yourself to the board; without re-approval on edit, by approving an empty plan and filling it in later. They are one control, so they are one switch. The settings that *do* stay separate (independence, the override, which fields are material) are the ones where a small team genuinely needs a different answer.

---

## 5. Rounds, votes and decisions

### The tables

```sql
CREATE TABLE change_approvals (           -- one row per approval round
  id               INT AUTO_INCREMENT PRIMARY KEY,
  change_id        INT NOT NULL,          -- FK changes ON DELETE CASCADE (as change_audit)
  round_no         INT NOT NULL,          -- 1, 2, 3… per change
  route            VARCHAR(20) NOT NULL,  -- cab | approver | pre_authorised | emergency | manual | override | legacy
  state            VARCHAR(20) NOT NULL,  -- open | approved | rejected | withdrawn | superseded
  is_independent   TINYINT(1) NULL,       -- NULL until decided; 0 = somebody approved their own change
  content_hash     CHAR(64) NULL,         -- sha256 of the material fields at submission
  snapshot         LONGTEXT NULL,         -- JSON: short material fields by value, long ones by revision id
  opened_by_id     INT NULL, opened_datetime  DATETIME NOT NULL,
  decided_by_id    INT NULL, decided_datetime DATETIME NULL, decision_note TEXT NULL,
  closed_reason    VARCHAR(255) NULL,     -- why withdrawn / superseded, in words
  UNIQUE KEY (change_id, round_no)
);

CREATE TABLE change_approval_votes (      -- every vote ever cast, never updated
  id               INT AUTO_INCREMENT PRIMARY KEY,
  approval_id      INT NOT NULL,          -- FK change_approvals ON DELETE CASCADE
  analyst_id       INT NULL,              -- FK analysts ON DELETE SET NULL (a vote outlives its voter)
  is_required      TINYINT(1) NOT NULL,
  is_counted       TINYINT(1) NOT NULL,   -- 0 when the voter is one of the change's own people
  vote             VARCHAR(20) NOT NULL,  -- Approve | Reject | Abstain
  comment          TEXT NULL,
  content_hash     CHAR(64) NOT NULL,     -- what they were looking at
  voted_datetime   DATETIME NOT NULL
);
```

And on `changes`: `approval_id INT NULL` - the current round, open or approved, or NULL.

**`change_cab_members` keeps its shape.** Its `vote` / `vote_comment` / `vote_datetime` columns become *"this member's vote in the current round"* and are cleared when a new round opens (fixing F2). That keeps `GET /changes/{id}/cab` byte-identical in shape. The append-only `change_approval_votes` is the history. Two writes per vote, one of them a log - the log is never read to decide anything, so the two cannot disagree in a way that matters.

### A round's life

```
                       submit (enter "awaiting" stage)
  Draft ─────────────────────────────────────────────────▶ round N: open
    ▲                                                        │   │   │
    │ back to Draft                     threshold met /      │   │   │ a material edit (Enforce)
    │ (round → withdrawn)               approver approves    │   │   └──────▶ round N: superseded
    │                                                        ▼   │                 + round N+1: open
    │                                         round N: approved  │
    │                                         approval_datetime  │ a required Reject /
    │                                         status → "approved"│ approver rejects
    │                                                            ▼
    └──────────────────────────────────────────────── round N: rejected
                                                     status → the rejection target
```

### Which route a round takes

Worked out when the round opens, from the change and its type:

```php
// includes/changes/approvals.php
function changeApprovalRoute(array $change, array $type): string {
    if ($type['approval_route'] === 'pre_authorised') return 'pre_authorised';
    if (!empty($change['cab_required']))             return 'cab';       // the board votes
    if (!empty($change['approver_id']))              return 'approver';  // one person decides
    return 'none';   // Record: fine, a manual approval will be recorded. Enforce: submission refused.
}
```

So the existing fields finally mean something: **Require CAB review** chooses a vote, and **Approver** gets an Approve / Reject of their own (new endpoint, [§13](#13-rest-api)). In Enforce mode a change with neither cannot be submitted: *"Choose an approver or tick Require CAB review before submitting."*

### The CAB threshold - unchanged, except what counts

`voteCab()` keeps today's arithmetic exactly - *all* = every required member approves; *majority* = more than half the required members; one required *Reject* rejects; *Abstain* never moves anything; optional members never count. Two differences:

1. **A vote needs an open round.** No open round → 409 *"This change is not awaiting approval."* Today a vote on a Draft is accepted and then counts later, against content that may have changed since. The UI never offered it (the panel only shows in Pending Approval), so this only affects API callers.
2. **A vote from one of the change's own people is not counted** in Enforce mode with independence on ([§7](#7-independence---approving-your-own-change)). It is still recorded, with `is_counted = 0`, so the board's discussion is complete.

**When the required members cannot reach the threshold** - for example every required member is the change's own person - Enforce mode refuses the submission with that reason rather than opening a round nobody can close.

**Where a rejection goes** is the setting *When a required CAB member rejects*: any status in the `draft` or `stopped` stage. Default *Draft*, which is today's behaviour; a team that wants a rejection to be final picks *Rejected*.

### One transaction, one lock

**Today** none of this is transactional (F5). Every write that can move an approval runs as:

```php
$conn->beginTransaction();
try {
    $row = self::lockChange($conn, $ctx, $changeId);  // SELECT … FOR UPDATE, with the company check
    // … the vote / decision / update, its revisions, its audit rows, the round …
    $conn->commit();
} catch (Throwable $e) {
    $conn->rollBack();
    throw $e;
}
self::afterCommit($events);   // workflow dispatch only after the commit, never inside it
```

The row lock is what makes *"two last votes land together"* safe: the second waits, then sees the round already approved and records its vote without a second transition. Workflow dispatch stays outside the transaction, as [Service Layer #10](Service-Layer-Architecture#watch-out-for-10--side-effects-belong-in-the-service-not-the-adapter) requires - a rolled-back email is still an email.

---

## 6. Material edits and re-approval

**A round remembers exactly what it was asked to approve.** When it opens, the snapshot records:

- the **short** material fields by value - type, impact, risk likelihood, risk impact (and the work window, if ticked);
- the **long** material fields by the id of their current revision in `change_text_revisions` ([Part 2](Approvals-and-Evidence-2-Change-Text-History)).

`content_hash` is the sha256 of that snapshot, serialised canonically. Every vote also stores the hash it was cast against.

**Which fields are material** is the tick list *Edits that need a fresh approval*. Defaults: description, reason for change, risk evaluation, risk likelihood, risk impact, test plan, rollback plan, change type, impact. Off by default: title (typo fixes), priority, assignee, the work window, the outage window. The PIR fields are never offered: they are written after the work, and a PIR that reopened an approval would be absurd.

The work window is a genuine judgement call. Some boards approve *"this change"*, some approve *"this change on Saturday night"*. That is why it is a tick box.

**What happens on a material edit** (`updateChange()`, inside its transaction, after it has worked out what changed):

| Current round | Record mode | Enforce mode |
|---|---|---|
| none | nothing | nothing |
| **open** | round kept; history marks *"edited while awaiting approval"* | round → `superseded` (*"Test plan edited by Sam"*), member votes cleared, **round N+1 opens** with a fresh snapshot, `change.resubmitted` fires so the board knows to look again |
| **approved** | round kept, approval kept; the change shows *"Approved against an earlier version - see what changed"* | round → `superseded`, `approval_datetime` cleared, status → first `awaiting` status, round N+1 opens |

**Why Record keeps the approval.** Clearing it would put the change back on Watchtower as *awaiting approval* and untick any Projects gate item that depends on it - a visible behaviour change on upgrade, which Record mode promises not to make. The marker is enough to be honest: the evidence shows what was approved and what changed afterwards. (This is open question 5 on the [overview](Approvals-and-Evidence-Design#5-open-decisions-before-anything-is-built).)

**Why Enforce re-submits automatically rather than refusing the edit.** Refusing would force people to drag the change back to Draft, edit, and resubmit - three steps that produce the same result, and teach people that the system is in the way. The edit is the resubmission. The person editing is told before saving: *"Saving this will withdraw the approval and send the change back to the board."*

> 🔑 **Supersede, never delete.** A superseded round keeps its snapshot and every vote. The history reads *"Approved 3 Oct by the board → test plan edited 4 Oct → re-approved 5 Oct"*, which is exactly the trail #180 wants and exactly what a quiet overwrite would destroy.

---

## 7. Independence - approving your own change

**Who counts as the change's own people** is a tick list: *Requester*, *Assigned to*, *Created by*, all ticked by default. Taken at the moment of the decision, from the change row.

| | Record mode | Enforce mode, *Not allowed* (default) | Enforce mode, *Allowed* |
|---|---|---|---|
| Their CAB vote | counted; round marked not independent | **recorded, not counted** | counted |
| They are the named approver deciding | allowed; round marked not independent | **refused** - *"You are the requester of this change, so you cannot approve it."* | allowed |
| A manual move to Approved | allowed; round `manual`, not independent | not possible in Enforce mode at all | not possible |

*Allowed* exists for the one-person IT department, where independence is impossible and the honest answer is a record that says so. Even then the round's `is_independent = 0` is stored and shown, so nobody reading the history later is misled.

**Administrators get no exemption.** `is_admin` bypasses Layer 2 permissions everywhere else; it must not bypass separation of duties, or *"make me an admin"* becomes the way round it. The administrator's only route is the explicit override in §8.

---

## 8. Exceptions that stay visible

Each exception is a **route on the round**, so it shows up in the history, the evidence export and the API exactly like an ordinary approval - with a different word on it.

### Pre-authorised (Standard changes)

Settings → Types → **How it is approved** = *Pre-authorised*. When a change of that type leaves the Draft stage, a round is recorded immediately as `route = pre_authorised`, `state = approved`, decided by nobody, with the type's name in `decision_note` (*"Pre-authorised: Standard"*). The change may go straight to *Scheduled* or *In Progress*.

Two rules stop it being a back door:

- **The route is taken at submission.** Changing an already-submitted change's type *to* a pre-authorised type is a material edit (type is ticked by default), so it supersedes rather than approves.
- **Only a holder of `changes.types` can mark a type pre-authorised** - it is configuration, guarded like the rest of the Types tab.

Honest limitation: anybody can still *choose* the Standard type for a new change. That is how standard changes work in most tools. The stronger form is a catalogue of pre-approved **templates**, where a change is standard because it was raised from an approved template, not because somebody picked a word. The schema already has an unused `change_templates` table for it. That is open question 6, and a later step.

### Emergency

*How it is approved* = *Emergency - approve afterwards*. The change may enter `implementing` and `done` without an approved round. A round still opens on submission (CAB or approver, as normal) with `route = emergency`, and stays open until decided. Watchtower gains a count: *Emergency changes awaiting retrospective approval*. Whether such a change may reach *Done* before the decision is open question 7.

### Administrator override

Off by default. When on, an administrator sees **Approve with override** on a change awaiting approval. It requires a written reason, records `route = override`, `decided_by_id`, the reason, `is_independent` as computed, and fires the same `change.approved` event. It is never silent and never the default action.

### Legacy

On upgrade, every change already in an `approved`, `implementing` or `done` stage gets one round: `route = legacy`, `state = approved`, `decided_datetime = approval_datetime` (often NULL), no snapshot. It reads *"Approved before FreeITSM kept approval records - no detail available."* Without it, switching Enforce on would strand every in-flight change. Changes already *Pending Approval* get an open `legacy` round with their existing votes copied across, so voting carries on where it was.

---

## 9. Who can set up the approval

#180: *"Changes to the approval requirement or approver assignment must also follow the configured permissions."*

The approval set-up of a change is: **Require CAB review**, **all / majority**, the **CAB roster** (and who is required), and the **Approver**.

1. **Locked once submitted** (Enforce). Outside the `draft` stage these fields cannot be changed (409 *"Withdraw the change to Draft to change its approvers"*). Withdrawing closes the round as `withdrawn`, so a mid-vote reshuffle is visible. This closes F4.
2. **Who may set them in Draft** is the setting *Who can choose a change's approvers*: anyone with Change Management (default, today), or only holders of the new everyday-work permission **Choose approvers** (`changes.choose_approvers`, [Part 3 §2](Approvals-and-Evidence-3-Approver-and-Reviewer-Access#2-roles-learn-everyday-work)). Somebody without it can still raise and edit changes; the approval fields are read-only for them, and a team lead or change manager fills them in.
3. **Independence still applies to the board itself**: adding yourself to your own change's CAB is allowed (you may want to see it), but your vote will not count.

In Record mode, roster and approver edits stay open as today, and every one is audited as it already is.

---

## 10. The one place the rule lives

All of this hangs off a single function, called from `createChange()`, `updateChange()`, `saveCab()`, `voteCab()` and the new `decideApproval()`, inside their transactions:

```php
// includes/changes/approvals.php - TRAP: the ONLY place a status move is judged. Every
// ChangesService write that can change status_id must call it, or that path is a way round.
function changeApprovalGuardMove(PDO $conn, array $change, ?array $round, array $from, array $to,
                                 ActorContext $ctx, array $cfg): void
{
    if ($cfg['mode'] !== 'enforce') return;                    // Record: never refuses
    if ($to['stage'] === null) {
        throw new ServiceError('conflict', 'status_unclassified',
            "The status '{$to['name']}' has no stage. Ask an administrator to set one in Settings → Statuses.");
    }
    if (!in_array($to['stage'], ['approved', 'implementing', 'done'], true)) return;   // draft/awaiting/stopped
    if ($round && $round['state'] === 'approved') return;      // approved and still current
    if ($round && $round['route'] === 'emergency' && $to['stage'] !== 'approved') return;
    throw new ServiceError('conflict', 'approval_required',
        "This change has not been approved, so it cannot move to '{$to['name']}'.");
}
```

`409 conflict` rather than `403`: the caller is allowed to change this change; the change is in the wrong state. That is the same distinction the API already draws for *"already voted"*.

> 🔑 **The UI is told, not trusted.** The status dropdown and the right-click menu offer only the statuses the guard would accept (`api/change-management/get.php` returns `allowed_statuses`), so people are not shown choices that will be refused. That is for comfort. The guard is what enforces it, and the API, which has no dropdown, meets the same guard.

**What a test must prove**: with Enforce on, *every* row of the table in [§1](#1-how-a-change-gets-approved-today) that can change a status is refused into an approved stage - the edit form, the right-click menu, `PATCH`, and `POST` creating a change straight into *Completed*. A guard that covers four paths out of five is a guard with a door in it.

---

## 11. Events

Added to `WorkflowEngine::availableTriggers()` **and** dispatched from `ChangesService` - both halves, or the event can never be heard (the trap that hid three catalogue-approval events, [Catalogue Request Approvals - Developer Guide](Catalogue-Request-Approvals-Developer-Guide#2-all-three-approval-events-fired-into-nothing)):

| Event | When | Payload adds |
|---|---|---|
| `change.submitted` | a round opens | `round` {no, route}, `notify_ids` = the required members or the approver |
| `change.resubmitted` | a round is superseded and a new one opens | `round`, `reason`, `notify_ids` |
| `change.rejected` | a round is rejected | `round`, `decided_by` |
| `change.approval_withdrawn` | back to Draft, or superseded after approval | `round`, `reason` |
| `change.approved` *(today)* | unchanged trigger; now also fired for `pre_authorised`, `override` and `manual` | `round.route`, so a rule can tell them apart |

`change.submitted` is what finally makes the help page's *"reviewers are notified to vote"* true: one workflow rule, *on change.submitted, email notify_ids*.

---

## 12. What people see

- **Change detail** - an **Approval** panel replacing the CAB panel: the current round (route, who is still to vote, who has, whether each vote counts and why not), and a collapsed **Previous rounds** list. A superseded round links to *"what changed since"*, a diff of its snapshot against the current revisions ([Part 2 §5](Approvals-and-Evidence-2-Change-Text-History#5-what-people-see)).
- **The approver** gets **Approve** and **Reject** buttons with a note, like a CAB member.
- **Approvals page** - unchanged filters, plus *Awaiting my decision* covering both voters and named approvers, and *Emergency - decide afterwards*.
- **Editor** - in Enforce mode, approval fields read-only outside Draft, with the reason; a confirm before a material edit to a submitted change.
- **Settings → Statuses** gains a *Stage* column; **Types** gains *How it is approved*; **Approvals** is a new tab.
- **Help page** - the *Lifecycle*, *CAB review* and *Change types* sections rewritten to say what is true in each mode, plus a new *Approval rules* section.

---

## 13. REST API

### Changes in Record mode (the default)

Additive, apart from two deliberate behaviour fixes:

| | Before | After |
|---|---|---|
| `PATCH` status → *Approved* | `approval_at` stays null | `approval_at` set; a `manual` round recorded (F1) |
| `POST …/cab/vote` with no open round | vote recorded | **409** `not_awaiting_approval` |
| `GET …/cab` after a resubmission | old votes still shown | votes of the current round only (F2) |
| `GET /changes/{id}` | | adds `approval` {round, route, state, is_independent, current_version} and `status.stage` |
| `GET /change-statuses` | | adds `stage` |

Both fixes ship with a line in the release notes. The parity harness ([Service Layer #8](Service-Layer-Architecture#watch-out-for-8--the-parity-harness-and-its-traps)) must show these as the **only** differences.

### Changes in Enforce mode

| Call | Result |
|---|---|
| `PATCH` / `POST` into an `approved` / `implementing` / `done` status without a current approval | **409** `approval_required` |
| `PATCH` of CAB / approver fields outside Draft, or `POST …/cab` | **409** `approval_locked` |
| `PATCH` of a material field on a submitted or approved change | **200**; the response shows the new round and the `awaiting` status |
| Decision by one of the change's own people | **403** `not_independent` |

### New

| Endpoint | Permission | |
|---|---|---|
| `GET /changes/{id}/approvals` | `change_approvals.read` | every round, its snapshot and its votes |
| `POST /changes/{id}/approval/decide` | `change_approvals.decide` | `{"decision": "approve"\|"reject", "note": "…"}` - the named approver only |

New permissions start unticked on every existing key, as always.

---

## 14. Upgrade, step by step

What Database Verify does on the first run after the upgrade:

1. Adds `change_statuses.stage` and classifies seeded names (§3). Unrecognised names stay NULL.
2. Adds `change_types.approval_route`, default `review`, for every type - **nothing becomes pre-authorised by itself**, even a type called Standard.
3. Creates `change_approvals`, `change_approval_votes`, `changes.approval_id`.
4. Writes the **legacy** rounds (§8) - one per change in an approved-or-later stage, one open round per change awaiting approval, with existing votes copied.
5. Leaves the mode on **Record**.

The visible result on the day: Watchtower stops counting hand-approved changes as awaiting (F1), and changes stuck by an old *Reject* become votable again (F2). Nothing is refused.

Switching to **Enforce** is refused, with the reason, while any active status has no stage. The Approvals tab lists the statuses in the way, with a link to each. It also shows, before the switch, how many changes are currently in an approved-or-later stage with only a `legacy` round, so the administrator knows those were approved before records were kept.

---

## 15. The files

Colour key: 🗄️ schema · ⚙️ engine · 🔌 API · 🖥️ UI · 🌍 i18n · 📄 docs · 🧪 test

| 🎨 | File | What changes |
|---|---|---|
| 🗄️ | `includes/db_verify_schema.php` · `database/freeitsm.sql` | `change_statuses.stage`, `change_types.approval_route`, `changes.approval_id`, the two new tables; the one-time classification + legacy rounds |
| ⚙️ | `includes/changes/approvals.php` *(new)* | `changeApprovalRoute()`, `changeApprovalGuardMove()`, `changeApprovalOpenRound()`, `changeApprovalSnapshot()`, `changeApprovalIsIndependent()`, `changeStatusForStage()`, `changeApprovalSettings()` |
| ⚙️ | `includes/services/changes.php` | every write in a transaction with `lockChange()`; the guard on every status move; rounds opened, superseded, withdrawn; `voteCab()` counts per round; new `decideApproval()`; name literals gone |
| ⚙️ | `workflow/includes/engine.php` | four new triggers and their condition fields |
| ⚙️ | `includes/watchtower_queries.php` | `stage` instead of `is_default`; the emergency count |
| 🔌 | `api/change-management/save.php` · `api/change-management/update_field.php` · `api/change-management/save_cab_members.php` · `api/change-management/submit_cab_vote.php` | unchanged adapters; they surface the new 409 messages |
| 🔌 | `api/change-management/decide_approval.php` · `api/change-management/get_approval_rounds.php` *(new)* | the approver's decision; the round history |
| 🔌 | `api/change-management/get.php` · `api/change-management/get_approvals.php` | `allowed_statuses`, `approval`, `status_stage`; stage-based filters |
| 🔌 | `api/change-management/save_change_status.php` · `api/change-management/delete_change_status.php` · `api/change-management/save_change_type.php` · `api/change-management/save_approval_settings.php` *(new)* | stage and route; the last-status-in-a-stage rule; the new tab, behind `Cap::CHANGES_APPROVALS` |
| 🔌 | `api/v1/resources/changes.php` · `api/v1/lib/routes.php` · `api/v1/lib/permissions.php` · `api/v1/lib/openapi.php` | the two new endpoints and `change_approvals` permissions; `approval` and `stage` in the serialisers |
| 🖥️ | `assets/js/change-management.js` · `assets/css/change-management.css` | the Approval panel, Approve/Reject for the approver, filtered status choices, confirm before a material edit |
| 🖥️ | `change-management/approvals.php` · `change-management/settings/index.php` · `change-management/settings/manifest.php` | new filters; Stage and route columns; the Approvals tab |
| ⚙️ | `includes/capabilities.php` | `Cap::CHANGES_APPROVALS`, `Cap::CHANGES_CHOOSE_APPROVERS` |
| 🖥️ | `change-management/help.php` | rewritten sections (§12) |
| 🌍 | `lang/en/change-management.php` (+ the locales) | new strings |
| 📄 | wiki: [Change Management](Change-Management), [REST API: Changes](REST-API-Changes), [Webhooks](Webhooks), this page | |
| 🧪 | `tests/change-approvals.php` *(new)* | see §16 |

**What does not change:** `change_cab_members`' shape, the CAB arithmetic, the change list and calendar, and the table view's inline edit (status was never on it).

---

## 16. How it will be tested

Against the dev database, which is real data: every test creates a `ZZ-` change and deletes it, rounds and revisions with it, in a `finally`.

| Test | Proves |
|---|---|
| Enforce on: try each status-changing path in §1 into *Approved*, *In Progress*, *Completed* | all refused, **and** a negative control: switch to Record and the same calls succeed |
| CAB *all* with three required members, two concurrent final votes | one transition, one `change.approved`, two votes recorded |
| Required *Reject*, resubmit, then approve | approves (F2 regression test) |
| Edit the test plan after approval, Enforce | round superseded, status awaiting, new round's snapshot has the new revision id |
| Same, Record | approval kept, marked *earlier version*, Watchtower unchanged |
| Requester votes on their own change, Enforce | recorded with `is_counted = 0`; threshold not met |
| Rename *Approved* to *Authorised* | CAB auto-approval still lands on it (F3) |
| Pre-authorised type | round `pre_authorised`; switching type after submission supersedes instead |
| Administrator without override | refused like anybody else |
| Parity harness, Record mode | only the two documented differences |

Every HTTP check reads the response **body**, not only the status: a PHP fatal is served as a 200.
