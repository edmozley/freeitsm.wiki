# ⚙️ REST API: Workflow

The complete usage guide for the **Workflow module** of the [REST API](REST-API) — automation rules, test-firing, the engine's run history, and the machine-readable trigger/action catalogues. Mirrors the interactive documentation at **System → API → Documentation** (with its live "Try it" tester).

> [!NOTE]
> New to the API? The basics table on **[REST API: Tickets](REST-API-Tickets)** covers base URL, authentication, the response envelope, error codes, rate limits and PATCH semantics — identical across all modules.

**What's distinctive about Workflow:**

| | |
|---|---|
| 📚 **The engine's catalogues are the contract** | `trigger_event`, condition operators and action types are validated at write time against the engine's own catalogues — **nothing unexecutable can be stored**. Unknown operators are a 422 (the UI stores them and the condition then silently fails at run time). |
| 🔥 **Test-fire over the API** | `POST /workflows/{id}/fire` is the editor's "Test fire" button: synthetic payload in, real actions out, the full per-step log back — and production run stats (`run_count`, `last_run`) stay untouched. |
| 🧾 **Run history that survives deletion** | Executions are the engine's audit trail. Deleting a workflow keeps its runs — they're detached (`workflow.id` becomes `null`) but stay attributable via a name snapshot taken at run time. `?orphaned=true` finds them. |
| 🐞 **A debugging surface the UI only hints at** | A single execution read returns the complete step log: every condition with the actual value it saw and whether it passed, every action with its result or error. The editor's sidebar shows only the last 20 runs' summaries. |
| ⚠️ **Powerful grants** | Workflow actions run with engine privileges — they create tickets, send email from the ticket's mailbox, assign analysts. Treat `workflows.create` / `workflows.update` / `workflows.fire` as admin-level permissions and scope them to trusted keys. |

---

## 🚀 Quick start — build a rule, test it, watch it run

```bash
B="https://your-server/api/v1"; K="Authorization: Bearer fitsm_…"

# What can I trigger on, and what can I do? (no guessing — ask the engine)
curl -s "$B/workflow-triggers" -H "$K"
curl -s "$B/workflow-actions"  -H "$K"

# Create a rule: note every urgent ticket
WF=$(curl -s -X POST "$B/workflows" -H "$K" -H "Content-Type: application/json" -d '{
  "name": "Flag urgent tickets",
  "trigger_event": "ticket.created",
  "conditions": [ { "field": "ticket.subject", "op": "contains", "value": "urgent" } ],
  "actions": [ { "type": "add_ticket_note",
                 "args": { "ticket_id": "{{ticket.id}}", "note": "Auto-flagged as urgent." } } ]
}' | jq '.data'); ID=$(echo "$WF" | jq -r '.id')

# Test-fire it with a synthetic payload — real actions, stats untouched
curl -s -X POST "$B/workflows/$ID/fire" -H "$K" -H "Content-Type: application/json" \
  -d '{ "payload": { "ticket": { "id": 123, "subject": "urgent: server down" } } }'

# Watch it run for real
curl -s "$B/workflows/$ID/executions" -H "$K"
```

---

## ⚙️ Workflows

### 🟢 `GET /workflows` &nbsp; `🔑 workflows.read`

All rules, most recently updated first, with run stats and `conditions_count` / `actions_count` (the full rule bodies come on the single read). Filters: `trigger_event`, `is_active=true|false`, `q` (names + descriptions), `company` (a company id, or `shared`). Each workflow has a `company` - see [Companies](#-companies).

### 🔵 `POST /workflows` &nbsp; `🔑 workflows.create`

`name` and `trigger_event` required. `conditions` is an array of `{field, op, value}` (AND semantics — **empty means always fire**); `actions` is an ordered array of `{type, args}`. Zero actions is allowed (draft-friendly, matching the editor). Action args support `{{dot.path}}` template variables resolved from the event payload — `"ticket_id": "{{ticket.id}}"` is the idiom that binds an action to the triggering ticket.

Everything is validated against the engine's catalogues: unknown triggers, operators and action types are a **422** pointing you at `GET /workflow-triggers` / `GET /workflow-actions`.

### 🟢 `GET /workflows/{id}` &nbsp; `🔑 workflows.read`

The full rule — decoded `conditions` and `actions`, creator, run stats:

```json
{ "data": { "id": 7, "name": "Flag urgent tickets", "trigger_event": "ticket.created",
    "is_active": true, "created_by": { "id": 1, "name": "Administrator" },
    "conditions": [ { "field": "ticket.subject", "op": "contains", "value": "urgent" } ],
    "actions": [ { "type": "add_ticket_note", "args": { "ticket_id": "{{ticket.id}}", "note": "…" } } ],
    "last_run": { "at": "2026-07-04T08:42:44Z", "status": "success" }, "run_count": 12 } }
```

### 🟠 `PATCH /workflows/{id}` &nbsp; `🔑 workflows.update`

Partial update — sent fields are validated like create. `{"is_active": false}` pauses a rule without losing it; the engine only picks up active workflows on dispatch.

### 🔴 `DELETE /workflows/{id}` &nbsp; `🔑 workflows.delete`

Hard delete. **Execution history survives** — runs are detached (`workflow.id` → `null`) but keep the workflow's name via the snapshot, so the audit trail stays readable forever.

### 🔵 `POST /workflows/{id}/fire` &nbsp; `🔑 workflows.fire`

Runs the workflow **immediately** with a synthetic payload — the editor's Test fire. The payload is whatever your conditions and `{{templates}}` read (`{ "payload": { "ticket": { "id": 123, "subject": "…" } } }`). Actions really execute (a `create_ticket` action really creates a ticket), but `run_count` / `last_run` are untouched so test runs don't pollute production stats. Returns the execution result inline:

```json
{ "data": { "execution_id": 17, "status": "success",
    "step_log": [
      { "kind": "condition", "field": "ticket.subject", "op": "contains",
        "value": "urgent", "actual": "urgent: server down", "passed": true },
      { "kind": "action", "type": "add_ticket_note", "status": "success",
        "result": { "ticket_id": 123, "note_length": 24 } } ] } }
```

A run whose conditions don't match returns `"status": "skipped"` with the failing condition's actual value in the log — the fastest way to debug a rule that "never fires".

---

## 🧾 Executions

Read-only — only the engine writes these. Statuses: `running`, `success`, `failed`, `skipped` (conditions didn't match), `aborted` (loop protection stepped in).

### 🟢 `GET /workflows/{id}/executions` &nbsp; `🔑 workflow_executions.read`

One workflow's runs, newest first, paginated. Filters: `status`, `trigger_event`, `started_since` (ISO 8601).

### 🟢 `GET /workflow-executions` &nbsp; `🔑 workflow_executions.read`

The install-wide run history — including **orphaned runs whose workflow has since been deleted** (`?orphaned=true`), which the module's UI never surfaces. Same filters plus `workflow_id`.

### 🟢 `GET /workflow-executions/{id}` &nbsp; `🔑 workflow_executions.read`

Full detail: the `trigger_payload` snapshot the engine saw, and the complete `step_log` — every condition evaluated (with the actual value read from the payload) and every action's result or error message.

---

## 📚 Catalogues (reference data)

### 🟢 `GET /workflow-triggers` &nbsp; `🔑 reference.read`

Every trigger event with its condition fields — each field's dotted payload path, its type (`lookup` / `numeric` / `text`) and **the operators valid for it**. There are dozens - every module's events, the time-based ones and a created / updated / deleted trio per entity - so ask the endpoint rather than a list here. On an install with companies every trigger also offers `company.id`.

### 🟢 `GET /workflow-actions` &nbsp; `🔑 reference.read`

Every action type with its full args spec — labels, required flags, defaults, lookup sources and whether an arg supports `{{template}}` variables. Twenty-two today, among them `assign_ticket_team`, `set_ticket_department` and `set_ticket_category` (4.1.0) and `set_ticket_type` (4.8.0).

*5.1.0.* Each arg also carries `options` (a `select`'s fixed choices, `[{value, label}]` — send the `value`), `new_default` (what a **newly added** action starts with when it differs from `default`, e.g. `add_ticket_note.write_to` starts as `note` while a saved action with no `write_to` stays history-only) and `show_when` (the arg only matters when another arg has one of the listed values). **The engine does not fill a missing arg in at run time** — send every arg you mean, defaults included.

---

## 🏢 Companies

*4.1.0.* A workflow's `company` is `null` when it is **shared** - it runs for every company (and every workflow from before 4.1.0 is one) - or `{id, name}` when it runs for one company's events only. A run's `company` is the company its event belonged to (`null` = none known). On a single-company install `company` is always `null` and nothing below applies.

| | A key that reaches every company | A key scoped to some companies |
|---|---|---|
| `GET /workflows` | all | shared + its companies' own |
| `POST /workflows` without `company_id` | shared (as before) | its default company |
| `company_id: null` (shared) on POST / PATCH | yes | **403** |
| `PATCH` / `DELETE` / `fire` a shared workflow | yes | **403** - it acts on every company |
| another company's workflow by id | - | **404** |
| runs | all | those whose event belonged to its companies; a run with no company is 404 |

A company's own workflow acts only on that company's records: an action naming another company's ticket fails, and the run's `step_log` says so. `company_id` on PATCH moves a workflow; the key needs the company it leaves and the one it goes to.

## 📌 Notes & gotchas

- **Actions run synchronously** — a fire request returns when the actions finish (a webhook only queues). Keep test payloads realistic but small.
- **Loop protection is request-scoped**: a workflow can't re-enter itself, chains cap at depth 10, and 100 runs per request — blocked runs are recorded as `aborted` executions, visible in the history.
- **The AI compose endpoints stay UI-only** (Workflow → editor → AI compose) — like every AI feature in the API so far.
- The **`fire` permission is separate from `update`** precisely so you can hand a monitoring script the ability to trigger a runbook workflow without letting it rewrite the rule.

---

*See also: **[REST API](REST-API)** (how it all works) · **[Workflows](Workflows)** (the module itself) · the other module guides linked from the sidebar.*
