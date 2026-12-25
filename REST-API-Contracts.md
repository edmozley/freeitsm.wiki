# 📜 REST API: Contracts

The complete usage guide for the **Contracts module** of the [REST API](REST-API) — contracts, term tabs, suppliers and their contacts. Mirrors the interactive documentation at **System → API → Documentation** (with its live "Try it" tester).

> [!NOTE]
> New to the API? The basics table on **[REST API: Tickets](REST-API-Tickets)** covers base URL, authentication, the response envelope, error codes, rate limits and PATCH semantics — identical across all modules.

**What's distinctive about Contracts:**

| | |
|---|---|
| ⏳ **Renewal filters built in** | `expiring_within_days`, `notice_within_days` and `expired` are the module's own dashboard/Watchtower SQL shapes exposed as parameters — renewal reports are one call. |
| 🔢 **Contract numbers can't collide via the API** | The UI has no uniqueness check on `contract_number`; the API refuses duplicates with a `409` pointing at the existing contract. |
| 🏭 **Suppliers get their full record** | The lite picker list stays at `GET /suppliers` (under `reference.read`); the full CRUD — registration/VAT, address, questionnaire dates, contacts — lives under the new `suppliers` permission. The API can also set **`supplies_assets`** (the flag the Assets module filters suppliers by), which the UI never writes. |
| 📄 **Documents are links, not uploads** | The module stores external DMS URLs (`dms_link`, `dpia_dms_link`) — plain string fields, no file upload exists or is needed. |
| 🚪 **The RFP Builder is not exposed** | It's internal-only by design (suppliers never log in) and stays UI-only. |

---

## 🚀 Quick start

Register a supplier and its contract, with renewal tracking from day one:

```bash
B="https://your-server/api/v1"; K="Authorization: Bearer fitsm_…"

# 1. Supplier (flagged as an asset supplier so it appears in Assets pickers)
SUP=$(curl -s -X POST "$B/suppliers" -H "$K" -H "Content-Type: application/json" -d '{
  "legal_name": "Acme Print Ltd", "trading_name": "Acme Print", "supplies_assets": true
}' | jq -r '.data.id')

# 2. Contract with value, end date and notice date
curl -s -X POST "$B/contracts" -H "$K" -H "Content-Type: application/json" -d "{
  \"contract_number\": \"CN-2026-014\", \"title\": \"Managed print services\",
  \"supplier_id\": $SUP,
  \"contract_start\": \"2026-08-01\", \"contract_end\": \"2028-07-31\",
  \"notice_period_days\": 90, \"notice_date\": \"2028-05-02\",
  \"contract_value\": 24000, \"currency\": \"GBP\"
}"
```

---

## 📜 Contracts

### 🟢 `GET /contracts` — list / search &nbsp; `🔑 contracts.read`

| Parameter | Description |
|-----------|-------------|
| `q` | Search contract number, title, supplier names **and** customer company / person |
| `supplier_id` · `contract_status_id` · `contract_owner_id` · `payment_schedule_id` | Id filters |
| `party_type` | `supplier` / `customer` |
| `company_id` | Contracts belonging to one company (3.5.0) — `403` if the key cannot access it |
| `customer_company_id` · `customer_user_id` | Customer contracts for one company or one person |
| `is_active` | `true` / `false` |
| `expiring_within_days` | ⏳ Active contracts whose `contract_end` falls within N days (Watchtower's 30/90-day windows as a parameter) |
| `notice_within_days` | 🔔 Active contracts whose `notice_date` falls within N days — the *"act now or auto-renew"* report |
| `expired` | `true` = `contract_end` already passed |
| `ends_before` / `ends_after` | `YYYY-MM-DD` bounds |
| `sort` | `contract_end` (default), `contract_start`, `created_at`, `title`, `contract_number`, `contract_value`, `id` — prefix `-` for descending |
| `page` / `per_page` | Pagination — default 1 / 25, max 100 |

The contract shape:

```json
{ "id": 4, "contract_number": "CN-2026-014", "title": "Managed print services",
  "description": null,
  "supplier": { "id": 5, "name": "Acme Print" },
  "owner": { "id": 1, "name": "Administrator" },
  "status": { "id": 2, "name": "Active" },
  "payment_schedule": { "id": 1, "name": "Annual" },
  "dates": { "start": "2026-08-01", "end": "2028-07-31",
             "notice_date": "2028-05-02", "notice_period_days": 90 },
  "value": { "amount": 24000.0, "currency": "GBP" },
  "cost_centre": null, "cost_centre_id": null, "cost_centre_name": null, "dms_link": null,
  "governance": { "terms_status": null, "personal_data_transferred": false,
                  "dpia_required": false, "dpia_completed_date": null, "dpia_dms_link": null },
  "is_active": true, "created_at": "2026-07-03T15:40:52Z" }
```

### 🔵 `POST /contracts` — create &nbsp; `🔑 contracts.create`

`contract_number` + `title` required; everything else optional. **Who it is with:** `party_type` `supplier` (default) with `supplier_id`, or `customer` with `customer_tenant_id` (a company), `customer_user_id` (a person), or both — the key's analyst must be able to see that company, and the person must be in it. An unknown `party_type` is a `422`. Lookup ids validated (`422` naming the field), dates `YYYY-MM-DD`, currency a 3-letter code (lower-case is normalised). **`contract_value`** is stored at the currency's own precision (JPY 0, GBP 2, KWD 3 decimals), rounded half away from zero; send it as a plain decimal string (`"24000.50"`) for an exact value - a JSON number works too, with normal floating-point precision. Exponent text in a string (`"1e5"`) and a value with more than 16 digits before the point are `422` (since 7.9.0, [PR #622](PR-620-623-Upload-Limits-PO-Lists-Contract-Rounding-Review)). **`company_id`** — the company the contract belongs to (3.5.0): checked against the key (`403`), default the key's default company. **A `contract_number` already used in the same company → `409`**; two companies may share one. Returns **201**.

### 🟢 `GET /contracts/{id}` &nbsp; `🔑 contracts.read` · 🟠 `PATCH /contracts/{id}` &nbsp; `🔑 contracts.update`

Everything creatable is patchable; `null` clears; renaming to a `contract_number` in use → `409`. Set `is_active: false` to **retire** a contract without deleting it — usually the right move.

> [!NOTE]
> **Every contract belongs to a company** (3.5.0) — `company: {id, name}`, never null (the Default company when unset). A key whose company scope does not include it gets `404`, as for a contract that does not exist. `PATCH` with `company_id` moves a contract, refused (`409`) while it has assets, projects or RFPs in its current company. Who the contract is **with** is separate: `party_type` and, for a customer, `customer: {company: {id, name}, person: {id, name, email}}`. See [Contracts with customers](Customer-Contracts).

> **Cost centre (3.5.0).** `cost_centre` stays a string - the linked cost centre's **code**, or the free text recorded before 3.5.0 when none is linked - with `cost_centre_id` and `cost_centre_name` beside it. Write `cost_centre_id` (an **active** cost centre of the contract's company, `422` otherwise), or `cost_centre` as a **code** (`422` if no such code; `""` clears). Moving a contract with `company_id` while it holds a cost centre needs one of the new company's (or `null`) in the same request. See [Cost centres](Cost-Centres#charging-assets-contracts-and-people-350).

### 🔴 `DELETE /contracts/{id}` &nbsp; `🔑 contracts.delete`

> [!WARNING]
> **Permanent.** The contract and its term-tab contents are removed; tasks, calendar events and RFPs that referenced it are unlinked (kept, not deleted). Prefer `is_active: false` for retirement.

---

## 📑 Contract terms

Term *tabs* (Termination, Liability, …) are configured in Contracts → Settings; each contract stores its own content per tab.

### 🟢 `GET /contracts/{id}/terms` &nbsp; `🔑 contract_terms.read`

Every active tab with this contract's content (`null` where nothing recorded).

### 🔵 `POST /contracts/{id}/terms` &nbsp; `🔑 contract_terms.update`

```json
{ "terms": [ { "term_tab_id": 1, "content": "Termination requires 90 days written notice." } ] }
```

Per-tab upsert, exactly like the UI — only the tabs you send are touched. Returns the full term set.

---

## 📎 Documents *(next release, [#606](https://github.com/edmozley/freeitsm/issues/606))*

A contract's documents - the signed agreement, a schedule, a renewal quote - are the same documents as on the contract's **Documents** panel in the app, with the same rules. The routes match a project's ([REST API: Projects → Documents](REST-API-Projects#documents-510)).

| Route | Permission | What it does |
|---|---|---|
| 🟢 `GET /contracts/{id}/documents` | `contracts.read` | Metadata only, newest first, paged. `?client_reference=` finds an upload you are not sure arrived |
| 🔵 `POST /contracts/{id}/documents` | `contracts.update` | A file (multipart, part named `file`) or a link (JSON `external_url`); optional `title`, `description`, `client_reference` |
| 🔵 `POST /contracts/{id}/documents/{document_id}/link` | `contracts.update` | Attach a document already in FreeITSM (on a project, another contract...) |
| 🟢 `GET /contracts/{id}/documents/{document_id}/content` | `contracts.read` **and** `documents.download` | The file - or, for a link, its URL as JSON. Logged, and counted by the key's download limits |
| 🔴 `DELETE /contracts/{id}/documents/{document_id}` | `contracts.update` | Takes it off this contract; the last link deletes it, as in the app |

Upload a signed agreement:

```bash
curl -X POST "https://itsm.example.com/api/v1/contracts/14/documents" \
  -H "Authorization: Bearer fitsm_..." \
  -F "file=@support-agreement-2027.pdf" \
  -F "title=Signed support agreement 2027" \
  -F "client_reference=erp:contract-doc:2207"
```

- **201** with the document; **200** if the same `client_reference` and the same file were sent before (safe to retry); **409** if that reference already names something else.
- The install's allowed file types and size limit apply (System → Attachments), as for the panel. PHP's `upload_max_filesize` / `post_max_size` and any proxy limit apply to the request.
- A contract the key cannot reach - another company, or a customer contract for a company outside the key's - is **404**, and so is a document that is not on that contract.
- A new document belongs to the **contract's** company.
- Downloading needs `documents.download`, which no key has until an administrator ticks it, and goes through the [threat protection](API-Threat-Protection-Developer-Guide) (download limits, the access log).

---

## 🏭 Suppliers

### 🟢 `GET /suppliers/{id}` &nbsp; `🔑 suppliers.read`

The full record — registration/VAT numbers, address, questionnaire dates, type/status, `supplies_assets`, contract + contact counts, and the contact list inline.

### 🔵 `POST /suppliers` &nbsp; `🔑 suppliers.create` · 🟠 `PATCH /suppliers/{id}` &nbsp; `🔑 suppliers.update`

Only `legal_name` is required. All identity/address/questionnaire fields accepted, plus `supplies_assets` — set it `true` for hardware vendors so they appear in the Assets module's supplier pickers (the UI can't set this flag; it's normally only flipped by the asset-import migration).

### 🔴 `DELETE /suppliers/{id}` &nbsp; `🔑 suppliers.delete`

Deletes the supplier; its contracts, contacts and assets **keep their rows but are unlinked** (supplier set to none) — the same behaviour as the UI.

---

## 👤 Supplier contacts

| Endpoint | Permission | Notes |
|----------|-----------|-------|
| 🟢 `GET /suppliers/{id}/contacts` | `🔑 supplier_contacts.read` | The supplier's people |
| 🔵 `POST /suppliers/{id}/contacts` | `🔑 supplier_contacts.create` | `first_name` + `surname` required; email/mobile/job title/dial numbers optional |
| 🟠 `PATCH /suppliers/{id}/contacts/{contact_id}` | `🔑 supplier_contacts.update` | Send only what changes |
| 🔴 `DELETE /suppliers/{id}/contacts/{contact_id}` | `🔑 supplier_contacts.delete` | Removes the contact |

---

## 📚 Reference data

Under the shared `🔑 reference.read` permission (all populated via Contracts → Settings — empty on a fresh install):

| Endpoint | Returns |
|----------|---------|
| 🟢 `GET /contract-statuses` | Contract statuses |
| 🟢 `GET /payment-schedules` | Payment schedules |
| 🟢 `GET /supplier-types` · `GET /supplier-statuses` | Supplier lookups |
| 🟢 `GET /contract-term-tabs` | The configured term tabs |
| 🟢 `GET /suppliers` | The lite supplier picker list (id, name, `supplies_assets`) |

---

## 🧪 Worked example: renewal radar

A read-only key (`contracts: read`) feeds a monthly procurement report:

```bash
B="https://your-server/api/v1"; K="Authorization: Bearer fitsm_…"

# Contracts needing a renewal decision in the next 90 days, soonest first
curl -s -H "$K" "$B/contracts?expiring_within_days=90&sort=contract_end&per_page=100" \
  | jq -r '.data[] | [.contract_number, .dates.end, (.supplier.name // "-"),
                      ((.value.amount // 0) | tostring) + " " + (.value.currency // ""), .title] | @tsv'

# The urgent list: notice deadlines in the next 30 days (miss these and it auto-renews)
curl -s -H "$K" "$B/contracts?notice_within_days=30&sort=contract_end" \
  | jq -r '.data[] | "⚠️  \(.dates.notice_date)  \(.contract_number)  \(.title)"'
```

And the ERP direction — syncing supplier master data in:

```bash
SUP=$(curl -s -H "$K" "$B/suppliers?" ) # lite list via GET /suppliers (reference.read)
curl -s -X PATCH "$B/suppliers/5" -H "$K" -H "Content-Type: application/json" \
  -d '{"vat_number": "GB123456789", "supplier_status_id": 2}'
```

---

*Under the hood: **[REST API — How It Works](REST-API)** · Other modules: **[Tickets](REST-API-Tickets)** · **[Assets](REST-API-Assets)** · **[Problems](REST-API-Problems)** · **[Changes](REST-API-Changes)** · **[Knowledge](REST-API-Knowledge)** · **[Tasks](REST-API-Tasks)** · **[CMDB](REST-API-CMDB)** · Keys & permissions: **System → API** ([System](System) module) · Module docs: [Contracts](Contracts).*
