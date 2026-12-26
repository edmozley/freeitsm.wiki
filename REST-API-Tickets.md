# 🎫 REST API: Tickets

The complete usage guide for the **Tickets module** of the [REST API](REST-API) — every URL, method, parameter and response shape. This mirrors the interactive documentation built into the product (**System → API → Documentation**), where each endpoint also has a live "Try it" tester.

> [!NOTE]
> This is the first of the per-module API guides. As the API grows (assets, problems, changes…), each module gets its own page like this one.

---

## 🚀 Quick start

**1.** Create a key under **System → API** (grant it only what it needs — for the example below, just *Tickets: create*).
**2.** Copy the key when it's shown — that's the only time you'll see it.
**3.** Call the API:

```bash
curl -X POST "https://your-server/api/v1/tickets" \
  -H "Authorization: Bearer fitsm_your_key_here" \
  -H "Content-Type: application/json" \
  -d '{
        "subject": "Disk space low on SQL01",
        "requester_email": "alerts@example.com",
        "description": "C: drive below 5% free.",
        "priority": "High"
      }'
```

That's a ticket in the inbox — with the description as its opening message, an audit entry, and any matching workflows already fired. 🎉

### The basics

| | |
|---|---|
| **Base URL** | `https://your-server/api/v1` — shown on the System → API page for your install. No mod_rewrite? Use `…/api/v1/index.php/<path>` instead; identical behaviour. |
| **Authentication** | `Authorization: Bearer fitsm_…` on every request (`X-Api-Key: fitsm_…` also accepted). |
| **Format** | JSON in, JSON out (UTF-8). Timestamps are always **ISO 8601 UTC**: `2026-07-02T22:18:22Z`. |
| **Success** | `{"data": …}` — plus `"meta"` (pagination) on list endpoints. Status `200`, or `201` on creation. |
| **Errors** | `{"error": {"code": "…", "message": "…"}}` with a real status: `401` bad key · `403` missing permission (named in the message) · `404` not found/not visible · `405` wrong verb · `409` conflict · `422` invalid input · `429` rate limited. |
| **Rate limit** | 60 requests/min per key by default (per-key override available). Watch `X-RateLimit-Remaining`; a `429` means slow down. |
| **Permissions** | Each endpoint below shows its required permission as a badge, e.g. `🔑 tickets.read`. |
| **Companies (MSP)** | On multi-company installs a key only sees its scoped companies. `null` company fields mean the Default company. Single-company installs can ignore everything about `company_id`. |
| **PATCH semantics** | Send **only the fields you want to change**. Omitted = untouched; explicit `null` (or `""`) = cleared. Re-sending the same PATCH is safe — no duplicate audit rows or emails. |
| **Name or id** | Lookups accept either: `"priority": "High"` *or* `"priority_id": 3`. |

---

## 🤝 Getting started endpoints

### 🟢 `GET /ping` — check a key works &nbsp; `🔑 none`

Verifies authentication and returns what the key can do — its name, the analyst it acts as, its permission map, company scope and expiry. Any valid key can call it.

```json
{ "data": { "ok": true,
    "key": { "name": "Monitoring", "acts_as": "Administrator",
             "permissions": { "tickets": ["read", "create"] },
             "companies": null, "expires_at": null },
    "server_time": "2026-07-02T22:18:09Z" } }
```

### 🟢 `GET /` — endpoint index &nbsp; `🔑 none`

The API version and the full list of routes.

---

## 🎟️ Tickets

### 🟢 `GET /tickets` — list / search &nbsp; `🔑 tickets.read`

Trash is excluded unless `deleted=true`. Results are limited to the key's company scope.

| Parameter | Description |
|-----------|-------------|
| `state` | `open` \| `closed` \| `all` (default `all`) |
| `status` / `status_id` | Filter by status name (e.g. `In Progress`) or id |
| `priority` / `priority_id` | Filter by priority name or id |
| `assigned_analyst_id` | Filter by assignee · `unassigned=true` finds unassigned tickets |
| `requester_email` / `user_id` | Filter by requester |
| `ticket_type_id` · `origin_id` · `department_id` · `company_id` | More id filters |
| `q` | Search subject **and** ticket number |
| `created_since` · `created_before` · `updated_since` · `closed_since` | ISO 8601 date-time bounds |
| `deleted` | `true` lists the trash instead |
| `sort` | `created_at`, `updated_at`, `closed_at`, `id`, `subject`, `ticket_number`, `priority`, `status` — prefix `-` for descending (default `-created_at`) |
| `page` / `per_page` | Pagination — default 1 / 25, max `per_page` 100 |

```
GET /tickets?state=open&priority=High&updated_since=2026-07-01T00:00:00Z&sort=-updated_at&per_page=50
```

```json
{ "data": [ { "id": 139, "ticket_number": "WBK-509-34271",
              "subject": "API test - printer jam",
              "status":   { "id": 2, "name": "In Progress", "is_closed": false },
              "priority": { "id": 3, "name": "High" },
              "ticket_type": null, "origin": null, "department": null,
              "assigned_analyst": { "id": 1, "name": "Administrator" },
              "requester": { "id": 173, "email": "jane@example.com", "name": "Jane Smith" },
              "company":   { "id": 1, "name": "Default" },
              "first_time_fix": null, "it_training_provided": null,
              "created_at": "2026-07-02T22:18:22Z", "updated_at": "2026-07-02T22:18:47Z",
              "closed_at": null, "work_start_at": null, "deleted_at": null } ],
  "meta": { "page": 1, "per_page": 50, "total": 1, "total_pages": 1 } }
```

### 🔵 `POST /tickets` — create &nbsp; `🔑 tickets.create`

Creates a ticket exactly like the UI: the requester is **found or created by email**, the description becomes the ticket's opening message (so it reads like any other ticket in the inbox), an audit entry is written, and the workflow engine fires `ticket.created`. Defaults: status **Open**, priority **Normal**, unassigned, the key's default company. Returns **201** with the full ticket.

| Field | Required | Description |
|-------|:--------:|-------------|
| `subject` | ✅ | Ticket subject |
| `requester_email` | ✅ | Requester's email — found or created automatically |
| `requester_name` | | Display name, used if the requester is new |
| `description` | | The request text (plain text; becomes the ticket body) |
| `status` / `status_id` | | Override the default Open |
| `priority` / `priority_id` | | Override the default Normal |
| `ticket_type_id` · `origin_id` · `department_id` | | Optional classification |
| `assigned_analyst_id` | | Assign on creation |
| `company_id` | | File under a specific company (must be in the key's scope) |
| `mailbox_id` | | Send-from mailbox for later replies (validated against the company) |
| `sensitivity` | | `normal` or `confidential`. A confidential department or mailbox makes it confidential whatever is sent. See [Confidential tickets](Confidential-Tickets) |

### 📦 Migrating tickets in &nbsp; `🔑 tickets.import` *(after 7.3.0)*

For bringing tickets over from another service desk. **tickets.import** is a separate permission - no key has it until you tick it in **System -> API** - because back-dating a ticket changes SLA figures and reports.

**Original dates on `POST /tickets`.** With `tickets.import`, a create may also send:

| Field | Rule |
|---|---|
| `created_at` | ISO 8601, e.g. `2024-03-01T09:30:00Z` or with an offset; not in the future. The ticket, its opening message and its *Ticket Created* history row take this date |
| `closed_at` | Not before `created_at`, not in the future, and only with a **closed** status (`status` / `status_id`) - a ticket is never "closed" while open |

Without the permission either field is a `403`, and a bad date a `422` - checked before the ticket exists, so a refusal leaves nothing behind. Every migrated ticket gets one **Imported** history row naming the key and the dates.

```json
POST /tickets
{ "subject": "Printer jam on floor 2", "requester_email": "sam@example.com",
  "description": "Imported from the old desk", "status_id": 5,
  "created_at": "2024-03-01T09:30:00Z", "closed_at": "2024-03-04T16:00:00Z" }
```

**`POST /tickets/{id}/attachments`** - one file, base64-encoded, on the ticket's opening message:

```json
{ "filename": "invoice.pdf", "content_base64": "JVBERi0xLjQK..." }
```

The file goes through the same checks as every upload: its extension **and** its content, the install's blocked types and its quarantine policy (**System -> Settings**). A blocked type is refused (`422`) or, when the install keeps blocked files, stored **quarantined** under a name of FreeITSM's own that can never run - the answer says `"quarantined": true`. The answer: `id`, `filename`, `content_type`, `size`, `quarantined`. Read them back with `GET /tickets/{id}/attachments`.

Test: `tests/api-ticket-import.php` (21 checks, through the web server). Code: `includes/ticket_import.php`.

### 🟢 `GET /tickets/{id}` — get one &nbsp; `🔑 tickets.read`

Everything in the list shape **plus** `description_html` — the original request body. Every ticket also carries `sensitivity`: `normal` or `confidential`, and `workspace`: `true` when someone has turned it into a [workspace](Ticket-Workspace) (`false` before Database Verification has added the column).

#### 📦 `include` - the whole ticket in one call *([discussion #319](https://github.com/edmozley/freeitsm/discussions/319))*

`GET /tickets/42?include=notes,thread,attachments` (or `include=all`) adds the parts under `included`, each exactly as its own endpoint answers - so a client can fetch a full ticket in one request instead of up to ten:

```json
"included": {
  "notes":  { "data": [ ... ], "meta": { "page": 1, "per_page": 25, "total": 3, "total_pages": 1 } },
  "thread": { "data": [ ... ], "meta": { ... } },
  "audit":  { "error": { "code": "forbidden", "message": "This API key does not have the 'ticket_audit.read' permission." } }
}
```

Parts: `notes`, `thread`, `attachments`, `watchers`, `participants`, `forms`, `checklists`, `audit`, `sla`, `time_entries`. **Each needs its own permission**, as if you called it: a part the key may not read comes back as `{error}` and never fails the response; an unknown part is `unknown_part`. List parts give their first page - page through the separate endpoint for more. Without `include` the response is unchanged.

#### 🔗 `related` — what is on the ticket, and what it is linked to *(5.2.0, [#328](https://github.com/edmozley/freeitsm/issues/328))*

So you know which of the endpoints below are worth calling - without calling five of them to find four empty:

```json
"related": {
  "counts": { "notes": 3, "messages": 5, "attachments": 2, "forms": 1,
              "checklists": 0, "watchers": 2, "time_entries": 0 },
  "links": [
    { "type": "task",    "id": 41,  "name": "Order laptop" },
    { "type": "problem", "id": 7,   "reference": "PRB-0007", "name": "VPN drops" },
    { "type": "ticket",  "id": 990, "reference": "TKT-0990", "relation": "duplicate_of" },
    { "type": "external_issue", "provider": "jira", "reference": "OPS-12",
      "url": "https://example.atlassian.net/browse/OPS-12", "status": "In Progress" }
  ]
}
```

| | |
|---|---|
| **counts** | One per sub-endpoint: `notes` (`/notes`), `messages` (`/thread`), `attachments` (`/attachments`), `forms`, `checklists`, `watchers`, `time_entries`. **A count is there only if the key has `read` on that endpoint's permission** - a key with `tickets.read` alone gets `{}`. |
| **links** | `type` is `task`, `problem`, `change`, `project`, `asset`, `cmdb_object`, `ticket` or `external_issue`, with the record's `id` (to call its own endpoint) and `name`. **A link is there only if the key may read that kind of record, in that company.** |
| **ticket links** | `relation` is from this ticket's point of view: `parent_of`, `child_of`, `duplicate_of`, `duplicated_by`, `related`, or `merged_into_this` (a ticket merged into this one - it is in the trash, `GET /tickets/{id}` with `deleted=true` finds it). They carry the ticket number, **never the subject** - the other ticket may be confidential. |
| **external issues** | An issue in Jira or another [connected tracker](Issue-Trackers): its key, its address and its status there. |

The same `related` block is on the ticket's **Full record** [webhook](Webhooks) (with every count and link - whoever set up the workflow chose to send the record). On `GET /tickets` it is there only with **`?include=related`**, because a page of 100 tickets would otherwise run 100 sets of counts.

### 🟠 `PATCH /tickets/{id}` — update &nbsp; `🔑 tickets.update`

**Change the requester** *(5.2.0, [#308](https://github.com/edmozley/freeitsm/issues/308))*: send `user_id` - a person the key's analyst can see, in the ticket's company. It is always written to the ticket's history, as *Requester*.

Updates any combination of fields, with full UI parity: closing sets `closed_at` (and reopening clears it), assignment keeps the owner in sync **and sends the assignment email**, closing **sends the closure email and can auto-trigger a CSAT survey**, every change lands in the audit log, and the workflow engine fires `ticket.status_changed` / `ticket.priority_changed` / `ticket.assigned`. Returns the updated ticket.

| Field | Notes |
|-------|-------|
| `subject` | Cannot be blanked |
| `status` / `status_id` | By name or id |
| `priority` / `priority_id` | `null` clears |
| `ticket_type_id` · `origin_id` · `department_id` | `null` clears |
| `assigned_analyst_id` | `null` unassigns |
| `first_time_fix` · `it_training_provided` | Booleans |
| `work_start_at` / `work_end_at` | Scheduled work, a **local wall-clock** time with no time zone — `2026-07-05T06:00:00` — stored and shown exactly as sent (`null` clears). *(5.5.0, [#375](Issue-375-REST-API-Wall-Clock-Times))* A `Z` or offset is refused (**422**), and both come back without a `Z`; `created_at` and the other dates stay UTC instants |
| `company_id` | **Move to another company** — the key must be scoped to *both* sides |
| `sensitivity` | `normal` or `confidential`. The only way to make a confidential ticket normal again; moving a ticket into a confidential department makes it confidential |
| `workspace` | Boolean - More → Make workspace, over the API. Audited as *Workspace: off → on*. **Changing only this fires no workflow and sends no email** - it changes how the ticket is shown, not the work. Refused until Database Verification has added the column. Whether anyone actually sees a workspace still depends on the install setting and their own preference - see [Ticket workspace](Ticket-Workspace) |

```json
{ "status": "In Progress", "priority": "High", "assigned_analyst_id": 1 }
```

> [!WARNING]
> A ticket in the trash answers `409 conflict` to updates — restore it first.

### 🧾 Custom fields

`GET /tickets/{id}`, `POST /tickets` and `PATCH /tickets/{id}` carry `custom_fields`: an object keyed by each field's **key** (shown under each field's name on Tickets → Settings → Custom fields: the name lower-cased with underscores when it was created, e.g. `start_date`, and it never changes), holding every field this ticket has, `null` when unanswered. See [Custom ticket fields](Custom-Ticket-Fields).

| Kind | Value |
|---|---|
| Text, dropdown, web / email address | a string; a dropdown only accepts one of its options |
| Number | a number |
| Yes / no | `true` / `false` (send `true`, `false`, `1` or `0`) |
| Date | `"2026-11-03"`; date and time `"2026-11-03T09:00:00"`; time `"09:00"` |

```json
"custom_fields": { "start_date": "2026-11-03", "username": "amorgan", "remote_worker": true }
```

- **POST:** a field the ticket's type requires **when logged** must be sent, or the call is refused with 422 `missing_field`. Fields that do not apply to the type, or a value of the wrong kind, are 422 `invalid_field`.
- **PATCH:** only the keys you send are touched; `""` clears one (not one required when logging). A field required **before closing** that is still empty follows the Mandatory fields rule when the PATCH closes the ticket - and filling it in the same PATCH counts.

### 🔴 `DELETE /tickets/{id}` — trash &nbsp; `🔑 tickets.delete`

Soft-deletes (moves to the trash — same as the UI, fully restorable). Already trashed → `409`.

### 🔵 `POST /tickets/{id}/restore` — restore &nbsp; `🔑 tickets.restore`

Brings a ticket back from the trash and returns it.

---

## 💬 Notes, conversation & history

### 🟢 `GET /tickets/{id}/notes` &nbsp; `🔑 ticket_notes.read`

All notes, oldest first — `is_internal: true` marks private analyst notes.

### 🔵 `POST /tickets/{id}/notes` &nbsp; `🔑 ticket_notes.create`

| Field | Required | Description |
|-------|:--------:|-------------|
| `text` | ✅ | The note text |
| `is_internal` | | `false` = public note (default `true`) |

The note is attributed to the analyst the key acts as. Returns **201**.

`GET /tickets/{id}/notes` also gives `edited_at` / `edited_by` and `deleted_at` / `deleted_by` (a deleted note's `text` is empty) *(after 7.9.0, #626)*.

### 🟠 `PATCH /tickets/{id}/notes/{note_id}` &nbsp; `🔑 ticket_notes.update` *(after 7.9.0, #626)*

| Field | Required | Description |
|-------|:--------:|-------------|
| `text` | ✅ | The new text |

The key's analyst must also hold the Tickets permission *Edit and delete the notes and replies you wrote* (for their own note) or *Edit and delete anyone's notes and replies* - otherwise **403**. A deleted note answers **409**. Returns `{ "id", "ticket_id", "edited_at" }`.

### 🔴 `DELETE /tickets/{id}/notes/{note_id}` &nbsp; `🔑 ticket_notes.delete` *(after 7.9.0, #626)*

Removes the note's text and deletes its files; it stays in `GET /notes` with `deleted_at` and `deleted_by`. The same Tickets permissions as PATCH. Already deleted: **404**. Returns `{ "id", "ticket_id", "deleted": true }`. How it works: [Ticket notes - developer guide, 8](Ticket-Notes-Developer-Guide#8-editing-and-deleting-a-note-or-a-sent-reply-gh-626).

### 🟢 `GET /tickets/{id}/thread` &nbsp; `🔑 ticket_thread.read`

The full conversation — inbound emails / channel messages (`channel` is `email`, `whatsapp`, …) and outbound replies — oldest first, with HTML bodies:

```json
{ "data": [ { "id": 512, "direction": "Inbound", "is_initial": true, "channel": "email",
              "subject": "Printer jam", "from": { "address": "jane@example.com", "name": "Jane Smith" },
              "to": "support@company.com", "cc": null,
              "body_preview": "Paper jam error, tray 2.", "body_html": "<p>Paper jam error, tray 2.</p>",
              "received_at": "2026-07-02T09:14:03Z" } ] }
```

### 🟢 `GET /tickets/{id}/attachments` &nbsp; `🔑 ticket_attachments.read` *(5.2.0, #328)*

Everything attached to the ticket: files on its messages and documents on its notes. Inline pictures inside an email body (a signature's logo) are left out.

```json
{ "data": [
  { "source": "message", "source_id": 512, "id": 88, "kind": "file", "name": "quote.xlsx",
    "content_type": "application/vnd.ms-excel", "size_bytes": 20480, "created_at": "2026-11-13T09:14:03Z" },
  { "source": "note", "source_id": 301, "id": 54, "kind": "file", "name": "diagram.pdf",
    "content_type": "application/pdf", "size_bytes": 1234, "created_at": "2026-11-13T10:02:11Z" }
] }
```

`source_id` is the message id from `/thread` or the note id from `/notes`. `kind` is `file`, `link` (with its `url`) or `files` - a link to a file in the [Files](Files) module, given without its name because the API does not check Files permissions. Download one with the next route.

### 🟢 `GET /tickets/{id}/attachments/{attachment_id}/content?source=message|note` &nbsp; `🔑 ticket_attachments.read` **+ `documents.download`** *(#627)*

The file itself, for one row of the list above: its `id` and its `source`. **`source` is required** - a message's files and a note's documents are numbered separately, so the same number can be one of each.

```bash
curl -s -H "$K" "$B/tickets/42/attachments" | jq '.data[] | {source, id, name}'
curl -s -H "$K" -o quote.xlsx "$B/tickets/42/attachments/88/content?source=message"
curl -s -H "$K" -o diagram.pdf "$B/tickets/42/attachments/54/content?source=note"
```

- A **message** file always downloads as `application/octet-stream` with its filename - never under the content type its sender gave it (an email can claim anything, and a file opened as SVG could run script).
- A **note** document downloads as it does from a project; a note's link document answers `{kind: "link", external_url}` as JSON, never a redirect.
- `documents.download` is the permission no key has until an administrator ticks it. Every download is logged with the key, the address and the bytes, and counted against the key's download limits ([API threat protection](API-Threat-Protection)): `429 download_limit` at the limit, or the key is switched off.
- `404` for a file not on this ticket (another ticket's, an inline picture in an email body), `410` for one recorded but missing from storage, `400` without `source`.

### 🟢 `GET /tickets/{id}/audit` &nbsp; `🔑 ticket_audit.read`

Every audited change with old/new values and who made it:

```json
{ "data": [ { "id": 120, "field": "Status", "old_value": "Open", "new_value": "In Progress",
              "analyst": { "id": 1, "name": "Administrator" },
              "created_at": "2026-07-02T22:18:47Z" } ] }
```

### 🟢 `GET /tickets/{id}/sla` &nbsp; `🔑 ticket_sla.read`

The **live SLA computation** — the same engine the UI uses: response/resolution targets from the ticket's priority, elapsed and remaining business minutes against the SLA calendar (with paused statuses honoured), percentages and breach flags.

---

## 👀 Watchers *(#277)*

Analysts watching a ticket are told about it as if it were theirs, through their own notification settings, for the events chosen under Tickets → Settings → General → Watching tickets.

### 🟢 `GET /tickets/{id}/watchers` &nbsp; `🔑 ticket_watchers.read`

```json
{ "data": [ { "analyst": { "id": 7, "name": "Sam Patel" }, "added_by": { "id": 3, "name": "Ed" }, "added_at": "2026-11-11T10:02:00Z" } ] }
```

Active analysts only. A deactivated analyst is never listed or notified; whether their watches are kept for if they come back or removed is **Tickets → Settings → General → When a watcher is deactivated** (5.0.0).

### 🔵 `POST /tickets/{id}/watchers` &nbsp; `🔑 ticket_watchers.create`

`{ "analyst_id": 7 }` - or no body for the key's own analyst. **201** when added, **200** when they were already watching (it returns the watcher either way). `422 invalid_field` when the analyst does not exist, is inactive, or cannot see the ticket.

### 🔴 `DELETE /tickets/{id}/watchers/{analyst_id}` &nbsp; `🔑 ticket_watchers.delete`

Takes them off. **404** when they were not watching.

---

## 📋 Forms *(#272)*

The forms on a ticket - the ticket twin of [the forms a task needs](REST-API-Tasks#-forms-a-task-needs-190), with the same shapes. Empty while Tickets → Settings → Checklists → Forms on tickets is off. Both need the Tickets **and** Forms modules switched on.

### 🟢 `GET /tickets/{id}/forms` &nbsp; `🔑 ticket_forms.read`

```json
{ "data": [ { "id": 7, "form_id": 88, "title": "New starter equipment", "required": true, "requirement": "block",
              "submission_id": 512, "submitted_by": "Sam Patel", "submitted_at": "2026-11-11T10:02:00Z",
              "has_draft": false, "revision": 3,
              "answers": [ { "field_id": 901, "question": "Device", "answer": "Laptop", "exception": false } ] } ] }
```

`requirement` is `block`, `warn` or `optional`. **`answers` is absent** (not empty) unless the key's analyst may read form answers: Forms access, or the **Read the form answers on tickets you can see** permission.

### 🔵 `POST /tickets/{id}/forms/{ticket_form_id}/submissions` &nbsp; `🔑 ticket_forms.create`

`{ "data": { "901": "Laptop", "902": "2026-11-16" }, "client_reference": "starter-1042", "revision": 3 }` - the same validation as the Forms page. **201** with `{ ticket_id, ticket_form_id, submission_id, revision, replayed: false }`; the same `client_reference` again is **200** with `replayed: true` and the same submission. `revision` is optional; sent, a save made since is **409**. A requirement that is not on this ticket is **404**. The key's analyst needs write access to Forms. Submitting again replaces the earlier submission on the ticket, which is kept in Forms.

---

## ✅ Checklists *(#273)*

The checklists on a ticket, and answering their steps. **The same shape as on tasks** - since [#271](https://github.com/edmozley/freeitsm/issues/271) tickets and tasks share one checklist engine, so an integration reads and answers a step the same way on either. Writes go through the same rules as the app: a step that asks for a value needs one, a step that asks for a result is answered rather than ticked, and a fail needs a note.

Each change writes the step's note on the ticket - `✅ Checklist step completed: [New starter] "Asset tag" — Response: AT-4471 (via the API)` - as the key's analyst, exactly as a tick in the ticket's panel does (and it fires `ticket.note_added` the same way).

### 🟢 `GET /tickets/{id}/checklists` &nbsp; `🔑 ticket_checklists.read`

```json
{ "data": [ {
    "id": 31, "title": "New starter", "template_id": 4, "template_version": 3,
    "closure": "block", "steps_done": 1, "steps_total": 3,
    "steps": [
      { "id": 318, "title": "Asset tag", "description": null, "mandatory": true, "suggested_role": "Desktop",
        "asks_for": "value", "value_prompt": "The laptop's tag", "completed": true, "value": "AT-4471",
        "result": null, "note": null, "completed_by": "Sam Patel", "completed_at": "2026-11-11T10:02:00Z" },
      { "id": 319, "title": "Backups verified", "description": "Check last night's job.", "mandatory": true,
        "suggested_role": null, "asks_for": "result", "value_prompt": null, "completed": false, "value": null,
        "result": null, "note": null, "completed_by": null, "completed_at": null }
    ] } ] }
```

- `asks_for` is how the step is answered: `tick`, `value` (a tick with a text answer) or `result` (`pass`, `fail` or `na`).
- `closure` is what closing / completing does with **mandatory** steps still outstanding, after the company setting: `warn` (allowed, and recorded) or `block` (refused). A step with a result - **including a fail** - is not outstanding.

### 🟠 `PATCH /tickets/{id}/checklists/steps/{step_id}` &nbsp; `🔑 ticket_checklists.update`

Send **either** `completed` **or** `result`:

| Body | Does |
|---|---|
| `{ "completed": true }` | Tick a `tick` step |
| `{ "completed": true, "value": "AT-4471" }` | Tick a `value` step with its answer |
| `{ "completed": false }` | Untick - clears the value and any result |
| `{ "result": "pass" }` / `{ "result": "na" }` | Answer a `result` step |
| `{ "result": "fail", "note": "Job 42 failed overnight" }` | A fail, with what went wrong (required) |

Returns the step as it now stands. Errors: `404` - the ticket or step does not exist, is outside the key's companies, or the step is on another ticket; `422 missing_field` - a value or a fail's note is missing, or a `result` step was sent `completed`; `422 invalid_field` - neither or both of `completed` and `result`, a `completed` that is not `true` / `false`, or an unknown result.

---

## ⏱️ Time tracking

### 🟢 `GET /tickets/{id}/time-entries` &nbsp; `🔑 ticket_time_entries.read`

Active time entries with analyst, minutes, notes and timestamp.

### 🔵 `POST /tickets/{id}/time-entries` &nbsp; `🔑 ticket_time_entries.create`

| Field | Required | Description |
|-------|:--------:|-------------|
| `minutes` | ✅ | Positive integer |
| `notes` | | What the time was spent on |
| `entry_at` | | When the work happened, ISO 8601 (default now) |

### 🔴 `DELETE /tickets/{id}/time-entries/{entry_id}` &nbsp; `🔑 ticket_time_entries.delete`

Soft-deletes the entry (same as the UI).

---

## 👤 Requesters

End users who raise tickets (distinct from analysts). `POST /tickets` creates requesters automatically — these endpoints are for lookups and directory sync.

### 🟢 `GET /users` &nbsp; `🔑 users.read`

| Parameter | Description |
|-----------|-------------|
| `q` | Search email and names |
| `email` | Exact email lookup |
| `page` / `per_page` | Pagination |

### 🟢 `GET /users/{id}` &nbsp; `🔑 users.read`

One requester, plus their ticket counts (within the key's company scope):

```json
{ "data": { "id": 173, "email": "jane@example.com", "display_name": "Jane Smith",
            "preferred_name": null, "created_at": "2026-07-02T22:18:22Z",
            "tickets": { "total": 12, "open": 2 } } }
```

### 🔵 `POST /users` &nbsp; `🔑 users.create`

`email` (required, unique — duplicate → `409`), `display_name`, `preferred_name`, `cost_centre_id` (3.5.0 — an **active** cost centre of their company; no company = the Default company's; `422` otherwise). Returns **201**.

### 🟠 `PATCH /users/{id}` &nbsp; `🔑 users.update`

Change `email` (uniqueness enforced), `display_name`, `preferred_name`, `is_active` (3.5.0 - `false` = *marked as left*: kept on record, can't sign in to the portal by any route, and an open portal session ends), `cost_centre_id` (`null` clears; one they already hold may be kept after it's made inactive). Changing `tenant_id` while they hold a cost centre needs a `cost_centre_id` of the new company (or `null`) in the same request.

Every requester carries `cost_centre: {id, code, name}` or `null` (3.5.0).

**`acts_for`** *(after 5.19.0, [#398](https://github.com/edmozley/freeitsm/issues/398))* - the other companies a person may raise portal requests for, besides their own: `[{id, name, is_active}]` on `GET /users/{id}` and on the `PATCH` response, only companies the key can reach. `PATCH` with `"acts_for": [12, 15]` replaces the whole list (`[]` clears it); a company the key is not scoped to is `403`, an unknown one `422`. Their own company is never on it, and each ticket still belongs to the one company chosen on the portal. See [One company supporting another](One-Company-Supporting-Another#one-person-raising-requests-for-several-companies-after-5190-398).

---

## 📚 Reference data

Everything an integration needs to build valid writes — grab these once and cache them.

| Endpoint | Permission | Returns |
|----------|-----------|---------|
| 🟢 `GET /analysts` | `🔑 analysts.read` | Active analysts (`id`, `name`, `email`, `is_active`) — assignment targets. `?email=` / `?include_inactive=1` and creating analysts and setting their access: see **[REST API: Analysts](REST-API-Analysts)** |
| 🟢 `GET /companies` | `🔑 companies.read` | The companies this key can see (`id`, `name`, `is_default`) |
| 🟢 `GET /statuses` | `🔑 reference.read` | Statuses with `is_closed`, `is_default`, `pauses_sla`, `colour` |
| 🟢 `GET /priorities` | `🔑 reference.read` | Priorities with SLA response/resolution targets (minutes) |
| 🟢 `GET /ticket-types` | `🔑 reference.read` | Ticket types — pass `?company_id=` to apply that company's add/hide overrides |
| 🟢 `GET /origins` | `🔑 reference.read` | Ticket origins — `?company_id=` as above |
| 🟢 `GET /departments` | `🔑 reference.read` | Departments (`?name=`). Create and change them: [Departments, teams and locations](REST-API-Organisation) |

---

## 🧪 Worked example: monitoring integration

A typical "alert → ticket → auto-resolve" round trip using a key with just `tickets: read, create, update`:

```bash
B="https://your-server/api/v1"; K="Authorization: Bearer fitsm_…"

# 1. Alert fires → raise a High ticket
TICKET=$(curl -s -X POST "$B/tickets" -H "$K" -H "Content-Type: application/json" -d '{
  "subject": "[ALERT] SQL01 disk C: below 5%",
  "requester_email": "alerts@example.com",
  "description": "Datastore free space 4.2%. Threshold 5%.",
  "priority": "High"}' | jq -r '.data.id')

# 2. Alert recovers → find our open ticket and close it with a note*
curl -s -X PATCH "$B/tickets/$TICKET" -H "$K" -H "Content-Type: application/json" \
  -d '{"status": "Closed"}'
```

\* closing via the API sends the closure email and fires your workflows, exactly as if an analyst clicked it. Give the key `ticket_notes: create` too if you want the recovery details on the ticket.

---

*Under the hood: **[REST API — How It Works](REST-API)**. Keys & permissions: **System → API** in the product ([System](System) module). Live tester: **System → API → Documentation**.*

## Related

- [🛠️ Checklists in the REST API - Developer Guide](Checklists-REST-API-Developer-Guide)
