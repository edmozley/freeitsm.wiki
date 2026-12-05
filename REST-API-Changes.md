# 🟠 REST API: Changes

The complete usage guide for the **Change Management module** of the [REST API](REST-API) — every URL, method, parameter and response shape, **including the full CAB approval workflow**. Mirrors the interactive documentation at **System → API → Documentation** (with its live "Try it" tester).

> [!NOTE]
> New to the API? The basics table on **[REST API: Tickets](REST-API-Tickets)** covers base URL, authentication, the response envelope, error codes, rate limits and PATCH semantics — identical across all modules.

**What's distinctive about Changes:**

| | |
|---|---|
| 🏢 **Company-scoped** | Every change belongs to a company (`changes.tenant_id`; none recorded means Default), and a key's company scope restricts every list and every read and write by id - a change outside it is a 404. Matches the UI. |
| 🎲 **Risk is computed** | Send `risk_likelihood` and `risk_impact_score`; the API computes `score = likelihood × impact` and the level from the install's **risk policy**, exactly like the UI. On the built-in 5 × 5 (1–5 each): ≤4 Low · ≤9 Medium · ≤15 High · ≤20 Very High · else Critical. A saved policy has its own levels, words and matrix - `GET /change-risk-policy` returns it, and each change's `risk.policy` says which one it was rated under ([#246](https://github.com/edmozley/freeitsm/issues/246), [Change risk policies](Change-Risk-Policies)). |
| 🗳️ **CAB voting works over the API** | The key's acts-as analyst can vote, and the auto-transition mechanics are the UI's own: any required *Reject* sends the change back to Draft; the all/majority threshold of required members flips it to Approved. |
| 🧾 **Strict where it matters** | Unknown status/type/priority/impact names are a `422` (the UI silently falls back to defaults — machines deserve an error). |

---

## 🚀 Quick start

Raise a change, staff its CAB, submit it, and approve it — entirely over the API:

```bash
B="https://your-server/api/v1"; K="Authorization: Bearer fitsm_…"

# 1. Create (Draft by default; risk computed server-side)
CHG=$(curl -s -X POST "$B/changes" -H "$K" -H "Content-Type: application/json" -d '{
  "title": "Replace SFP on core switch uplink",
  "change_type": "Normal", "priority": "High",
  "reason_for_change": "Fixes PRB-00005 (recurring VPN drops).",
  "risk_likelihood": 2, "risk_impact_score": 4,
  "cab_required": true, "cab_approval_type": "all",
  "work_start_at": "2026-07-05T06:00:00", "work_end_at": "2026-07-05T08:00:00"
}' | jq -r '.data.id')

# 2. Staff the CAB
curl -s -X POST "$B/changes/$CHG/cab" -H "$K" -H "Content-Type: application/json" \
  -d '{"members": [{"analyst_id": 1, "is_required": true}, {"analyst_id": 2, "is_required": false}]}'

# 3. Submit for approval
curl -s -X PATCH "$B/changes/$CHG" -H "$K" -H "Content-Type: application/json" -d '{"status": "Pending Approval"}'

# 4. A CAB member's key casts the deciding vote → auto-Approved, workflow fires
curl -s -X POST "$B/changes/$CHG/cab/vote" -H "$K" -H "Content-Type: application/json" \
  -d '{"vote": "Approve", "comment": "Rollback plan looks solid."}'
```

Every step lands in the change's audit trail exactly as if it happened in the UI. 🧾

---

## 🟠 Changes

### 🟢 `GET /changes` — list / search &nbsp; `🔑 changes.read`

| Parameter | Description |
|-----------|-------------|
| `state` | `open` \| `closed` \| `all` (default `all`) — closed = Rejected/Completed/Failed/Cancelled |
| `status` / `status_id` | e.g. `Pending Approval`, by name or id |
| `change_type` / `change_type_id` | Standard / Normal / Emergency |
| `priority` / `priority_id` · `impact` / `impact_id` | By name or id |
| `category_id` · `requester_id` · `assigned_to_id` · `approver_id` | More id filters |
| `cab_required` | `true` / `false` |
| `risk_level` | The stored word: on the built-in policy `Low`, `Medium`, `High`, `Very High`, `Critical`; on a saved policy its own words |
| `q` | Search title — `CHG-0042` (or `chg42`) finds a change by its reference |
| `work_start_from` / `work_start_to` | 📅 Scheduled-work window, **local wall-clock** (`YYYY-MM-DD` or `YYYY-MM-DDTHH:MM:SS`, no `Z` — 400 on an offset) — the calendar shape |
| `created_since` / `modified_since` | ISO 8601 date-time bounds |
| `sort` | `created_at` (default, desc), `modified_at`, `id`, `title`, `work_start_at`, `risk_score`, `priority`, `status` — prefix `-` for descending |
| `page` / `per_page` | Pagination — default 1 / 25, max 100 |

The change shape (lists; detail adds bodies, PIR, attachments, linked problems):

```json
{ "id": 11, "change_number": "CHG-0011",
  "title": "Replace SFP on core switch uplink",
  "change_type": { "id": 2, "name": "Normal" },
  "status":      { "id": 4, "name": "Approved", "is_closed": false },
  "priority":    { "id": 3, "name": "High" },
  "impact":      { "id": 2, "name": "Medium" },
  "category":    null,
  "requester": null, "assigned_to": { "id": 1, "name": "Administrator" }, "approver": null,
  "approval_at": "2026-07-02T23:30:32Z",
  "cab":  { "required": true, "approval_type": "all" },
  "risk": { "likelihood": 2, "impact": 4, "score": 8, "level": "Medium",
            "policy": { "version_id": null, "builtin": true, "name": "Built-in 5 x 5", "levels": { "likelihood": 5, "impact": 5 } } },
  "schedule": { "work_start_at": "2026-07-05T06:00:00", "work_end_at": "2026-07-05T08:00:00",
                "outage_start_at": null, "outage_end_at": null },
  "created_by": { "id": 1, "name": "Administrator" },
  "created_at": "2026-07-02T23:30:12Z", "modified_at": "2026-07-02T23:30:32Z" }
```

### 🔵 `POST /changes` — create &nbsp; `🔑 changes.create`

Only `title` is required. Omitted lookups get the module defaults (**Normal / Draft / Medium / Medium**); a creation entry is written to the audit trail. Returns **201**.

| Field group | Fields |
|-------------|--------|
| **Lookups** (name or id) | `change_type` · `status` · `priority` · `impact` · `category_id` |
| **People** (analyst ids) | `requester_id` · `assigned_to_id` · `approver_id` |
| **Schedule** (local wall-clock — see below) | `work_start_at` · `work_end_at` · `outage_start_at` · `outage_end_at` |
| **Plans** (long text) | `description` · `reason_for_change` · `risk_evaluation` · `test_plan` · `rollback_plan` |
| **Risk** | `risk_likelihood` · `risk_impact_score` (1 to the policy's levels; 1–5 on the built-in) → score + level computed. On a change rated under an earlier policy, unchanged ratings leave it there; different ratings - or `risk_reassess: true` - re-assess it under the current policy, and then **both** are required (else `422`) |
| **CAB** | `cab_required` (bool) · `cab_approval_type` (`all` \| `majority`) |

### 🟢 `GET /changes/{id}` — get one &nbsp; `🔑 changes.read`

Everything above **plus** `description`, `reason_for_change`, `risk.evaluation`, `test_plan`, `rollback_plan`, the **PIR block** (`review`, `was_successful`, `actual_start_at`/`end_at`, `lessons_learned`, `follow_up`), the **attachments list** (name/size/type — files are managed in the UI), and **`linked_problems`** (problems this change fixes). After 5.19.0 it also carries **`configuration_items`** - `{id, name, class_name}` for each CMDB object the change works on ([#509](#-configuration-items-after-5190-509)).

Since 3.8.0 it also carries **`approval`** - the current approval round (`id`, `round_no`, `route`, `state`, `is_independent`, `content_changed`) and **`current_version`**, the fingerprint of the change's material content. Send `approval.id` and `approval.current_version` back as `approval_id` and `content_hash` when you vote or decide, so the record names what you read. `status` carries its **`stage`** (`draft`, `awaiting`, `approved`, `implementing`, `done`, `stopped`).

### 🟠 `PATCH /changes/{id}` — update &nbsp; `🔑 changes.update`

> 🕗 **The schedule and PIR times are wall-clock times** *(5.5.0, [#375](Issue-375-REST-API-Wall-Clock-Times))*: local, with no time zone — `2026-07-05T06:00:00` (or `2026-07-05 06:00`, or a bare date for midnight). They are stored and shown exactly as sent, to everyone, as in the app. A `Z` or an offset is refused (**422**), and they are returned without a `Z`. Every other date on this page (`created_at`, `approval_at`, …) is a UTC instant with a `Z`.

Everything creatable is patchable, plus the PIR fields (`pir_was_successful`, `pir_actual_start_at`, `pir_actual_end_at`, `pir_lessons_learned`, `pir_follow_up`). Send only what changes; `null` clears; identical PATCHes are idempotent.

Audit parity with the UI: human field labels ("Title", "Status", "Work Start", …), display names for lookups, `(empty)` placeholders, status changes marked `status_change`. The long plan bodies keep **every version in full** (3.8.0) - see `GET /changes/{id}/revisions` - with a one-line `text_edit` audit row pointing at each. Changing risk inputs recomputes score + level. A genuine transition **into Approved fires the `change.approved` workflow event**.

**Enforce approvals** (Change Management → Settings → Approvals, 3.8.0) applies to the API exactly as to the screen: a `PATCH` or `POST` into an Approved, Implementing or Done stage without a current approval is `409 approval_required`; changing the approver or CAB settings after submission is `409 approval_locked`; a material edit returns `200` with the change back in an awaiting status and a new round. A key acting as an analyst with **Read only** access to Change Management cannot write (`403 read_only`), whatever the key's own permissions.

> [!TIP]
> The lifecycle is: **Draft → Pending Approval → Approved → Scheduled → In Progress → Completed / Failed** (Rejected and Cancelled are terminal). Only the *Pending Approval → Approved/Draft* leg is automated (by CAB votes); every other transition is an explicit status PATCH, exactly like the UI.

### 🔴 `DELETE /changes/{id}` — delete &nbsp; `🔑 changes.delete`

> [!WARNING]
> **Permanent.** Deletes the change, removes its attachment files from disk, and cascades comments, CAB entries, the audit trail, text history and approval records — same as the UI. No restore.

Since 3.8.0 a change that has ever been submitted for approval answers **`409 change_has_approval_history`** where the approval rules keep such changes (always in Enforce mode). Cancel it instead.

### 🔵 `POST /changes/{id}/move-to-company` — move to another company &nbsp; `🔑 changes.update`

*(5.8.0, [#390](https://github.com/edmozley/freeitsm/issues/390), [PR #406](https://github.com/edmozley/freeitsm/pull/406))* Body: `{"company_id": 7}`. Moves the change, and **the tasks linked to it with their subtasks**, to another company in one transaction - the same `ChangesService::moveToCompany()` as **Move to company** on the list's right-click menu. Returns the change (in its new company) plus:

| Field | Meaning |
|---|---|
| `moved` | `1` when it moved; `0` when it was already in that company (nothing is written) |
| `tasks_moved` | how many linked tasks (with their subtasks) moved with it |
| `moved_task_ids` | their ids |

It **refuses, saying what is in the way**, rather than quietly fixing anything - nothing moves when it refuses:

| HTTP | code | When |
|---|---|---|
| 404 | not_found | no such change, or outside the key's companies |
| 422 | missing_field / invalid_field | `company_id` missing, not a positive integer, or no such company |
| 403 | forbidden | the company is outside the key's scope; or the change has linked tasks and the key's analyst has no write access to Tasks (moving them is a Tasks write too) |
| 422 | invalid_field | the install has only one company; the analyst cannot reach that company; a **linked ticket** is not in the target company (tickets stay put - unlink them first); a linked task is part of a **project** in another company, is a **subtask** whose parent stays behind in another company, is also linked to a **ticket, contract or another change** in another company, or is in a company the analyst cannot reach |
| 409 | conflict | the change changed while it was being moved - try again |

History: the change gets a **Company** row in its audit (as the screen writes), and every task that moves gets one in its own history.

**`company_id` is not changed by `PATCH`** *(5.8.0)*. It used to be ignored without a word, so the call looked like it worked; a different company is now a **422** naming this endpoint. Sending the company the change is already in is accepted, so a client that echoes the field back keeps working.

```bash
curl -s -X POST "$B/changes/42/move-to-company" -H "$K" -H "Content-Type: application/json" -d '{"company_id": 7}'
```

### 🔵 `POST /changes/{id}/cancel` &nbsp; `🔑 changes.update`

Body: `{"reason": "…"}`. Moves the change to the Stopped status chosen in Settings → Approvals (by default the last one, *Cancelled*), withdraws any open approval round with the reason, and keeps every record. Returns the change.

---

## 🗳️ CAB (Change Advisory Board)

### 🟢 `GET /changes/{id}/cab` &nbsp; `🔑 change_cab.read`

The roster with votes, plus live approval progress:

```json
{ "data": { "cab_required": true, "approval_type": "all",
    "members": [ { "analyst_id": 1, "name": "Administrator", "is_required": true,
                   "vote": "Approve", "vote_comment": "Rollback plan looks solid.",
                   "voted_at": "2026-07-02T23:30:32Z" } ],
    "progress": { "required_total": 1, "required_approved": 1, "required_rejected": 0 } } }
```

### 🔵 `POST /changes/{id}/cab` — set the roster &nbsp; `🔑 change_cab.manage`

Body: `{"members": [{"analyst_id": 1, "is_required": true}, …]}` — **replaces** the roster. Additions, removals and required↔optional switches are diffed and each writes its own audit entry (like the UI). Returns the updated roster.

### 🔵 `POST /changes/{id}/cab/vote` — cast a vote &nbsp; `🔑 change_cab.vote`

Body: `{"vote": "Approve" | "Reject" | "Abstain", "comment": "…", "approval_id": 12, "content_hash": "…"}`. The vote is cast **as the analyst the key acts as** — they must be a CAB member who hasn't voted in this round (`403` if not a member, `409` if already voted). Since 3.8.0 the change must have an open approval round (`409 not_awaiting_approval`), and `approval_id` / `content_hash` (from `GET /changes/{id}`) name the version you read: a vote against an edited change is recorded and marked, or refused with **`409 approval_stale`** where the approval rules say so (always in Enforce mode, where both fields are required - `400 missing_field` without them).

The auto-transition is the UI's exact mechanics, and only runs while a round is open:

- 🔴 Any counted **required** member votes *Reject* → the change goes to the rejection status chosen in Settings → Approvals (a Draft-stage status by default).
- 🟢 The threshold of counted **required** members approve (`all` = everyone; `majority` = more than half) → the change moves to the first Approved-stage status, `approval_at` is stamped, and the `change.approved` workflow event fires.
- ⚪ Optional members' votes are recorded but don't count; *Abstain* never transitions anything. In Enforce mode the change's own people's votes are recorded with `counted: false`.

The response tells you what happened: `{"vote": "Approve", "status_changed": true, "new_status": "Approved", "counted": true, "was_current": true}`. `new_status` is the status's name, which an administrator can rename - read the change's `status.stage` to know what it means.

---

## ✅ Approvals and text history (3.8.0)

### 🟢 `GET /changes/{id}/approvals` &nbsp; `🔑 change_approvals.read`

Every approval round, oldest first: `route` (`cab`, `approver`, `manual`, `emergency`, `override`, `pre_authorised`, `legacy`), `state` (`open`, `approved`, `rejected`, `withdrawn`, `superseded`), who opened and decided it and when, `is_independent`, the `snapshot` (material values, and the revision id of each long field it was given) and every vote with `is_counted` and `was_current`.

### 🔵 `POST /changes/{id}/approval/decide` &nbsp; `🔑 change_approvals.decide`

Body: `{"decision": "approve" | "reject", "note": "…", "approval_id": 12, "content_hash": "…"}`. The named approver's decision, as the analyst the key acts as - who must be the change's approver (`403 forbidden`), independent where the rules require it (`403 not_independent`), on a change with an open round and no CAB (`409`). Same version check as a vote.

### 🟢 `GET /changes/{id}/revisions` &nbsp; `🔑 change_revisions.read`

Every saved version of the long-text fields, newest first, **without content**: `id`, `field`, `editor_name`, `source` (`ui`, `api`, `system`, `upgrade` for the "as found" baseline, `deleted` for a deleted comment), `is_baseline`, `created_at`, `content_hash`, `length`. `?field=test_plan` filters.

### 🟢 `GET /changes/{id}/revisions/{revision_id}` &nbsp; `🔑 change_revisions.read`

One version **with** its full `content`, and `previous_id` - the version before it. The content is author-written HTML for the rich fields: sanitise it before you render it.

> [!NOTE]
> The new permissions start **unticked** on every existing key. A change can be raised from an approved standard-change template with `POST /changes` and `template_version_id`; pre-authorisation is decided on submission, as in the UI. Templates themselves are written and approved in the UI only.

---

## 💬 Comments & history

### 🟢 `GET /changes/{id}/comments` &nbsp; `🔑 change_comments.read`

Comments newest first, with the author.

### 🔵 `POST /changes/{id}/comments` &nbsp; `🔑 change_comments.create`

Body: `{"text": "…"}`. Always internal, attributed to the acts-as analyst, with a preview written to the audit trail. Comments can't be edited (parity with the UI) — only added and deleted.

### 🔴 `DELETE /changes/{id}/comments/{comment_id}` &nbsp; `🔑 change_comments.delete`

Removes the comment from the timeline. Since 3.8.0 its text, author and date are kept as a revision (`field=comment`) and the deletion is audited.

### 🟢 `GET /changes/{id}/audit` &nbsp; `🔑 change_audit.read`

Every audited event — field changes, status changes, CAB roster edits, votes, comment previews — with `action` (`field_change` / `status_change` / `cab_vote` / `comment`, and since 3.8.0 `text_edit`, `attachment`, `comment_deleted`, `evidence_export`), old/new values and the analyst, newest first.

---

## 🔗 Configuration items (after 5.19.0, [#509](https://github.com/edmozley/freeitsm/issues/509))

The CMDB objects a change works on. Same rules as the change page: the object must be in the change's company, and every link and unlink is in the change's audit (`field_name` `Configuration item`).

### 🟢 `GET /changes/{id}/configuration-items` &nbsp; `🔑 changes.read`

```json
{"data": {
  "ready": true,
  "configuration_items": [{"id": 525, "name": "SQL01", "class_name": "Server", "retired": false}],
  "could_affect": [{"id": 526, "name": "Payroll", "class_name": "Application"}],
  "overlapping_changes": [{"id": 260, "change_number": "CHG-0260", "title": "Move SQL01 to new storage",
                           "work_start_at": "2031-03-01T22:00:00", "work_end_at": "2031-03-02T01:00:00"}]
}}
```

`could_affect` is everything the linked objects' failure could reach (the union of each one's blast radius, without the linked objects themselves). `overlapping_changes` lists other **open** changes on the same objects whose work window overlaps this one's; both need a work start and end. `ready` is `false` before Database Verification. Schema: `ChangeConfigurationItems`.

### 🔵 `POST /changes/{id}/configuration-items` &nbsp; `🔑 changes.update`

`{"cmdb_object_id": 525}` - `201` with `{change_id, cmdb_object_id, linked: true}`. Another company's object -> `422`; already linked -> `409`.

### 🔴 `DELETE /changes/{id}/configuration-items/{cmdb_object_id}` &nbsp; `🔑 changes.update`

Removes the link only; `404` if it was not linked.

---

## 📎 Evidence attachments (3.12.0, [#194](https://github.com/edmozley/freeitsm/issues/194))

A pipeline can attach evidence - a test report, a scan, a sign-off - to a change **without being able to change anything else**. The key needs `change_attachments.create` (and `.read` to list and download); it does not need, and is not given by, `changes.update`, so it cannot edit, approve, vote, cancel or delete. Read only access to Change Management still refuses an upload, and company scope applies as everywhere.

### 🟢 `GET /changes/{id}/attachments` &nbsp; `🔑 change_attachments.read`

Every attachment on the change - added in the app or over REST - with `file_name`, `file_size`, `file_type`, `sha256`, `uploaded_by_id`, `uploaded_at`, `client_reference` and a `content_url`. Add **`?client_reference=report-1`** to ask "did my upload arrive?" without sending it again: the answer is the matching attachment, or an empty list.

### 🔵 `POST /changes/{id}/attachments` &nbsp; `🔑 change_attachments.create`

`multipart/form-data` with a **`file`** part and an optional **`client_reference`** (1-128 letters, digits, `.` `_` `:` `-`; case-sensitive). The same file rules as the app apply - allowed types, the content must match its extension, the size limit - and the upload writes the same History line. Returns **201**.

**Retries are safe.** Send the same `client_reference` with the same file name and the same bytes and you get the original attachment back with **200**; nothing is stored twice. The same reference with a different file is a **409** - a reference names one piece of evidence. References are kept per change and per analyst behind the key, so a rotated key can still retry, and two integrations cannot collide.

```bash
curl -X POST "$BASE/api/v1/changes/42/attachments" -H "Authorization: Bearer $KEY" \
  -F "file=@scan-report.pdf" -F "client_reference=build-1873-scan"
```

### 🟢 `GET /changes/{id}/attachments/{attachment_id}/content` &nbsp; `🔑 change_attachments.read`

The original bytes, as a download (`application/octet-stream`). Where the file is stored on the server is never shown.

> [!NOTE]
> Contributed by @Dr4inder in [PR #196](https://github.com/edmozley/freeitsm/pull/196) and merged with fixes - see [the review](REST-Inventory-and-Evidence-PR-Review). The app's own upload now goes through the same code (`ChangesService::uploadAttachment()`).

---
## 📚 Reference data

Under the shared `🔑 reference.read` permission:

| Endpoint | Returns |
|----------|---------|
| 🟢 `GET /change-statuses` | Draft, Submitted, Pending Approval, Approved, Rejected, Scheduled, In Progress, Completed, Failed, Cancelled — with `is_closed`, `is_default`, `colour` |
| 🟢 `GET /change-types` | Standard, Normal, Emergency (plus custom) |
| 🟢 `GET /change-priorities` | Low, Medium, High, Critical |
| 🟢 `GET /change-impacts` | Low, Medium, High |
| 🟢 `GET /change-categories` | Your configured categories (empty until set up) |
| 🟢 `GET /change-risk-policy` | The risk policy new ratings use: `likelihood` and `impact` levels (`value`, `label`, `criteria`), `results` (`label`, `colour`), and `matrix` - `matrix[likelihood - 1][impact - 1]` is an index into `results`. `builtin: true` for the built-in 5 × 5. Needs `reference.read` (#246) |

---

## 🧪 Worked example: change calendar feed

A read-only key (`changes: read`) feeds an external calendar or maintenance-window banner:

```bash
B="https://your-server/api/v1"; K="Authorization: Bearer fitsm_…"

# Everything scheduled in the next 14 days, soonest first
curl -s -H "$K" "$B/changes?work_start_from=$(date +%Y-%m-%dT%H:%M:%S)&work_start_to=$(date -d '+14 days' +%Y-%m-%dT%H:%M:%S)&sort=work_start_at&per_page=100" \
  | jq -r '.data[] | "\(.change_number)  \(.schedule.work_start_at)  [\(.risk.level // "-")]  \(.title)"'
```

And a pipeline check before deploys — *is anything risky approved for tonight?*

```bash
curl -s -H "$K" "$B/changes?status=Approved&risk_level=High" | jq '.meta.total'
```

---

*Under the hood: **[REST API — How It Works](REST-API)** · Other modules: **[Tickets](REST-API-Tickets)** · **[Assets](REST-API-Assets)** · **[Problems](REST-API-Problems)** · Keys & permissions: **System → API** ([System](System) module) · Module docs: [Change Management](Change-Management).*
