# 🚀 REST API: Projects

The complete usage guide for the **Projects module** of the [REST API](REST-API) - projects, their stages and gate decisions, scope, RAID log and budget. Mirrors the interactive documentation at **System → API → Documentation** (with its live "Try it" tester).

> [!NOTE]
> New to the API? The basics table on **[REST API: Tickets](REST-API-Tickets)** covers base URL, authentication, the response envelope, error codes, rate limits and PATCH semantics - identical across all modules.

**What's distinctive about Projects:**

| | |
|---|---|
| 👤 **The key acts as its analyst** | The module's own rules apply unchanged: who may create a project, who may change one (its team, or everyone - **Projects → Settings → General**), and that only the project manager, the creator or someone who manages Projects may delete one. A key with `projects.update` whose analyst is not on the team gets **403** with the module's own words. |
| 📝 **Proposals** *(3.3.0)* | `approval` - `null` (needed none), `pending`, `approved` or `rejected` - on every project; `estimated_cost` and `estimated_benefit` are writable on create and PATCH. Approving and rejecting happen in the app. A pending proposal refuses any status but `proposed` or `cancelled` (422). |
| 🏷️ **Priority** *(3.3.0)* | `priority` - `low`, `medium` (default), `high` or `critical` - on every project, and writable on create and PATCH. The words a screen shows for each are a setting; the API always uses these four keys. |
| 🩺 **Health is worked out, never stored** | `health` is what the portfolio shows - set by hand, or worked out from tasks, dates, asset targets, linked tickets and tolerances. `health_mode` says which. `?health=red` filters on that worked-out value. |
| 🔁 **Same code as the screens** | Every write goes through the services the Projects screens use, so a change made through the API gets the same validation, history (with `source: api`), workflow events, Calendar entries and bell alerts. |
| 🏢 **Company-scoped** | The list is limited to the key's companies; a project outside them is a **404**, never a 403. Stages, scope, RAID and budget lines are reached only through their project, so they share its scope. |
| 💷 **Currencies are never added** | Budget amounts are in the project's own currency. A budget line naming a contract in another currency shows it with `currency_mismatch: true` and does not count it. |

---

## 🚀 Quick start

```bash
B="https://your-server/api/v1"; K="Authorization: Bearer fitsm_…"

# A project, already planned from a built-in template
P=$(curl -s -X POST "$B/projects" -H "$K" -H "Content-Type: application/json" -d '{
  "name": "Leeds office move", "template": "builtin:office_move", "start_date": "2026-11-02"
}' | jq -r '.data.id')

# Its stages; start the first one
curl -s "$B/projects/$P/stages" -H "$K"
curl -s -X PATCH "$B/projects/$P/stages/118" -H "$K" -H "Content-Type: application/json" -d '{"status": "active"}'

# Log a risk, then record spend
curl -s -X POST "$B/projects/$P/raid" -H "$K" -H "Content-Type: application/json" \
  -d '{"type": "risk", "title": "Landlord delays access", "probability": 3, "impact": 4}'
curl -s -X POST "$B/projects/$P/budget-lines" -H "$K" -H "Content-Type: application/json" \
  -d '{"title": "40 replacement laptops", "category": "hardware", "planned": 36000, "actual": 34250}'

# Close the stage at its gate - the next one starts
curl -s -X POST "$B/projects/$P/stages/118/gate" -H "$K" -H "Content-Type: application/json" \
  -d '{"decision": "go_with_conditions", "notes": "Label the patch panels before move day"}'

# Every live project that is off track
curl -s "$B/projects?status=proposed,active&health=red" -H "$K"
```

---

## Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| GET | `/projects` | `projects.read` | List and filter: `status`, `health`, `methodology`, `project_manager_id`, `company_id`, `q`, `sort`, paging; *(6.4.0)* `code` (a PRJ- code or an issued number) and `parent_id` (what sits directly inside a project) |
| POST | `/projects` | `projects.create` | Create; `template` (`builtin:<key>` / `saved:<id>`) starts it already planned |
| GET | `/projects/{id}` | `projects.read` | One project: health, progress, active stage, exceptions, budget totals |
| PATCH | `/projects/{id}` | `projects.update` | Change any field; only what is sent changes |
| DELETE | `/projects/{id}` | `projects.delete` | Delete; its tasks are kept and detached (`tasks_detached`) |
| POST | `/projects/{id}/move-to-company` | `projects.update` | *(5.5.0, #370)* `{company_id}` - move it, its tasks and their subtasks; returns `project`, `moved_tasks`, `location_cleared`. 422 naming what is in the way (the project manager or a member cannot see that company, or a task links a ticket or change elsewhere); 403 outside the key's companies |
| GET / POST | `/projects/{id}/stages` | read / update | Its phases, stages or sprints; add one |
| PATCH / DELETE | `/projects/{id}/stages/{stage_id}` | `projects.update` | Change or delete a stage (its tasks stay in the project) |
| POST | `/projects/{id}/stages/{stage_id}/gate` | `projects.update` | Record `go`, `go_with_conditions` (notes required) or `stop` |
| GET / POST | `/projects/{id}/items` | read / update | Scope: deliverables with MoSCoW (`must`, `should`, `could`, `wont`); `contributes_to` - the objective item ids, in projects above, each contributes to ([#592](Projects#lining-deliverables-up-with-the-strategy-592)) |
| PATCH / DELETE | `/projects/{id}/items/{item_id}` | `projects.update` | Change or delete a deliverable |
| GET / POST | `/projects/{id}/raid` | read / update | The RAID log (`?type=`, `?status=`); log an entry. 3.3.0: `type` may be `dependency`; a decision takes `decided_by`, `decided_date`, `rationale`; each entry returns `escalation` (or null) and `actions` (its follow-up tasks) |
| PATCH / DELETE | `/projects/{id}/raid/{raid_id}` | `projects.update` | Change or delete an entry |
| GET | `/projects/{id}/budget` | `projects.read` | Planned, actual, remaining, *(3.3.0)* `forecast` and `cost_basis`, labour (with `to_come_hours` / `to_come_cost`) and every line (with `planned_date`, `spent_date`, `forecast`, `forecast_entered`) |
| POST | `/projects/{id}/budget-lines` | `projects.update` | Add a budget line - *(3.3.0)* also `planned_date`, `spent_date` (not in the future) and `forecast` |
| GET | `/projects/by-account` | `projects.read` | *(5.1.0)* Costs and income by account across every project the key may see (`?status=` comma-separated, `?company_id=`): an array, **one breakdown per currency**, accounts matched on code, each with `projects` - how many projects are in it |
| POST | `/projects/{id}/income-lines` | `projects.update` | *(5.1.0)* Add income: `title`, `planned`, `received`, `planned_date`, `received_date` (not in the future), `account_id` (an active **income** account of the project's company), `notes` |
| PATCH / DELETE | `/projects/{id}/income-lines/{line_id}` | `projects.update` | Change (fields left out keep their values) or delete |
| GET / PATCH | `/projects/{id}/tasks/{task_id}/accounts` | read / update | *(5.1.0)* Where a task's (or subtask's) logged time counts: `accounts` (null = none of its own), `parent_accounts`, `history` of dated versions. PATCH `{accounts: [] | [{account_id}] | [{account_id, percent}, ...]}` - percentages only |
| PATCH | `/projects/{id}/budget` | `projects.update` | *(5.1.0)* The project's default accounts: `labour_account_id`, `other_account_id` (`null` = the install's default). Answers with the budget |
| PATCH / DELETE | `/projects/{id}/budget-lines/{line_id}` | `projects.update` | Change (send `actual: null` to go back to the contract's value) or delete |
| GET | `/projects/{id}/tasks` | `projects.read` | Its top-level tasks - change them through [/tasks](REST-API-Tasks) |
| GET | `/projects/{id}/links` | `projects.read` | What it is connected to, by kind |
| GET | `/projects/{id}/history` | `projects.read` | Every change, newest first, paged |

## Documents *(5.1.0)*

A project's **Documents** panel, through the API ([#287](https://github.com/edmozley/freeitsm/issues/287) - proposed by @cloudcogsio). The same rules as the panel; the key acts as its analyst, and only documents that analyst can see are listed or served.

| Method | Path | Permission | Does |
|---|---|---|---|
| GET | `/projects/{id}/documents` | `projects.read` | Newest first, paged - **metadata only**: `id`, `kind` (`file`/`link`), `title`, `description`, `original_name`, `mime_type`, `size_bytes`, `sha256`, `external_url`, `client_reference`, `uploaded_by` `{id, name}`, `uploaded_at`, `content_url`. `?client_reference=` finds an upload without sending it again. |
| POST | `/projects/{id}/documents` | `projects.update` | Multipart `file` (+ `title`, `description`, `client_reference`), or JSON `external_url` (+ the same) for a link. **201** new; **200** a retry with the same `client_reference` and the same content; **409** `reference_conflict` if the reference names something else. The install's allowed file types and size limit apply; links must be http(s). |
| POST | `/projects/{id}/documents/{document_id}/link` | `projects.update` | Attach a document that already exists (on another project, a contract, an asset...) - the key's analyst must already be able to see it. 201, or 200 if it was already here. |
| GET | `/projects/{id}/documents/{document_id}/content` | `projects.read` **+ `documents.download`** | The file as an attachment, or `{kind: "link", external_url}` for a link - never a redirect. Logged with the key, address and bytes, and counted against the key's download limits ([API threat protection](API-Threat-Protection)): `429 download_limit` at the limit, or the key is switched off. |
| DELETE | `/projects/{id}/documents/{document_id}` | `projects.update` | Takes it off the project; `document_deleted: true` when that was its last link. |

- **`documents.download` is its own permission** - no key has it unless an administrator ticks it, and *Select all* never does. A key that only files paperwork does not need it.
- A document is only ever reached **through its project**: one on another project, or a project the key's analyst cannot see (another company, or members-only), is **404**.
- `client_reference` is unique **per uploader** (the key's analyst), 1-128 ASCII letters, digits, dots, underscores, colons or hyphens.
- The AI assistant (MCP `project_overview`) lists document **titles** only, never contents.

## Rules worth knowing

- *(5.5.0)* **`company_id` is create-only.** `PATCH` with a different one is a **422** that names `POST /projects/{id}/move-to-company` (it used to be ignored without a word); the company it is already in is accepted.
- *(4.1.0)* **People must be able to see the project's company.** On an install with more than one company, a `project_manager_id`, a member analyst or a member team that cannot see it is a **422** - as a Person from another company always was. Being on a project never gives access past its company; see [Projects → People and roles](Projects#people-and-roles).
- **Changing a sub-resource is changing the project** - stages, scope, RAID and budget lines all need `projects.update`, and the key's analyst must be allowed to change that project.
- **A stage's `kind`** (`phase`, `stage`, `sprint`) follows the project's way of running. Staged and Agile projects allow one active stage at a time.
- **A gate on a planned stage** is refused; `go` closes a stage that is still open and starts the next planned one.
- **A RAID entry's linked ticket**, and a budget line's **contract** and **cost centre**, are checked as on screen: the ticket must be one the key's analyst can open in the project's company; the contract must be linked to the project and the analyst must have Contracts; the cost centre must be active and in the project's company.
- *(5.1.0)* **Accounts** ([chart of accounts](REST-API-Accounts)): every budget line returns `accounts` - `[{id, code, name, kind, percent}]`, empty when it names none - and `account_split` (`percent` / `amount` / `null`). On POST/PATCH send `accounts` as `[{account_id}]` for one account, `[{account_id, percent}, ...]` adding up to 100, or `[{account_id, amount}, ...]` with `account_split: "amount"` adding up to the line's planned (else actual, else forecast) amount; `[]` removes them, and **leaving `accounts` out keeps them**. Only active accounts of the project's company (a line keeps one since made inactive). `GET /projects/{id}/budget` also returns `default_accounts` - `{labour, other}`, each with `source` `project` or `install` - `income`: `{planned, received, lines}` (never part of `planned` / `actual`) - and `labour_by_account`: `[{account, minutes, cost, is_default}]`, `account` null for time not assigned to an account, `is_default` for time counted in the project's account for time. And `by_account` - the Budget tab's *Costs and income by account*: `{currency, sections: {expense, fixed_asset, payroll, income}, unassigned, costs, income, net}`, each section `{rows: [{account, planned, actual, forecast, minutes}], planned, actual, forecast, minutes}`; `costs` equals the budget's planned / actual / forecast, `net` = income less costs, and labour in hours mode has `minutes` but no money (`null` when the chart of accounts is not switched on).
- **Budget amounts** take at most two decimals. **Labour** in `/budget` follows Projects → Settings → Budget; `cost` is `null` when labour is shown in hours. The API never returns one person's hourly rate.
- **History** rows written through the API carry `source: "api"`.
- *(6.4.0)* **The second catalogue** ([Chart of accounts → A second catalogue](Chart-of-Accounts#a-second-catalogue-640)): `GET /projects/{id}/budget` returns `by_catalogue` - the same `by_account` breakdown grouped by the catalogue, a row's `account` being `{id, code, name, catalogue: true}` or `{not_mapped: true}` - and `catalogue_name`; both are `null` until the catalogue is named. `GET /projects/by-account?by=catalogue` groups the portfolio by it (**409** when it is not set up). The totals are always the same as by account.
- *(6.4.0)* **Nested projects** ([Projects inside projects](Projects#projects-inside-projects-640)): every project returns `parent` - `{id, code, name}`, or `null` at the top **or when the key's analyst may not open the parent** (it is never named to them). Set it with `parent_project_id` on `POST` or `PATCH` (`null` takes it out). It is refused with a **422** unless the parent is one the key's analyst can see and change, in the same company, not this project or one beneath it, and at most 4 levels deep counting what sits beneath this one. Deleting a project with sub-projects is a **422**, and so is moving a project in a tree to another company.

---

*See also: [Projects](Projects) · [Projects - Developer Guide](Projects-Developer-Guide) · [REST API](REST-API) · [REST API: Tasks](REST-API-Tasks)*
