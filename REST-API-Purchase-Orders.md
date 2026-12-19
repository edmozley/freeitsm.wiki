# 🧾 REST API: Purchase orders

The usage guide for the **Purchase orders module** of the [REST API](REST-API) (7.0.0): list and search, read one with its lines, links and documents, register, change, delete, history, spend totals, statuses and [approvals](#approvals). Mirrors the interactive documentation at **System → API → Documentation**.

> [!NOTE]
> New to the API? The basics table on **[REST API: Tickets](REST-API-Tickets)** covers base URL, authentication, the response envelope, error codes, rate limits and PATCH semantics - identical across all modules.

**What's distinctive about Purchase orders:**

| | |
|---|---|
| 🧭 **The screens' own rules** | Every call goes through `PurchaseOrdersService`, the code behind the Purchase orders screens - the same validation, numbering and history rows. The API can never be more generous than the screens. |
| 👤 **A key can do no more than its person** | The key needs `purchase_orders` create / update / delete **and** its analyst needs **Register and edit purchase orders** (or **Delete purchase orders for good**), exactly as on the screens. Otherwise **403 forbidden**. |
| 🏢 **Company-scoped** | Lists are filtered to the key's companies, never wider than its analyst's; a PO outside them is a **404** on every by-id route, so ids cannot be probed. A new PO goes into `company_id` (checked) or the analyst's active company. |
| 📎 **Documents listed, not served** | `GET /purchase-orders/{id}` lists each document's name, size, version, SHA-256 and whether it is the original. Downloading goes through the PO's page, where Files records who opened what. |
| 💷 **Spend that adds up** | `GET /purchase-orders/spend` leaves rejected POs out and never adds currencies together. |
| ✍️ **Approvals as the key's person** | Send, decide, withdraw, resubmit and reopen go through the same approval rules as the screen, acting as the key's analyst: a decision only counts if the step is waiting on that person. An administrator's **Override is screen-only**. |

Give a key the **Purchase orders** permissions (read / create / update / delete) under **System → API**.

---

## 🚀 Quick start

```bash
B="https://your-server/api/v1"; K="Authorization: Bearer fitsm_…"

# Everything waiting too long
curl -s -H "$K" "$B/purchase-orders?overdue=true" | jq '.data[] | {number, title, party, status: .status.name, waiting_working_days}'

# Register a PO received from a supplier
curl -s -H "$K" -H "Content-Type: application/json" -X POST \
     -d '{"title":"Ten laptops","direction":"received","party_type":"supplier","supplier_id":12,"their_reference":"Q-4471","po_date":"2026-12-03","total":3240,"currency":"GBP"}' \
     "$B/purchase-orders"

# What did we spend with each supplier this year?
curl -s -H "$K" "$B/purchase-orders/spend?by=supplier&from=2026-01-01" | jq '.data[] | {group, currency, total}'
```

---

## Endpoints

| Method | Path | Permission | What |
|---|---|---|---|
| GET | `/purchase-orders` | purchase_orders.read | List / search, paged |
| POST | `/purchase-orders` | purchase_orders.create | Register a PO *(+ the analyst's Register permission)* |
| GET | `/purchase-orders/spend` | purchase_orders.read | Totals by supplier, cost centre, contract, month or status |
| GET | `/purchase-orders/budgets` | purchase_orders.read | Budgets with approved, committed, spent and remaining *(7.0.0 stage 3; `year`, `q`)* |
| GET | `/purchase-orders/budgets/{id}` | purchase_orders.read | One budget and the POs counted against it, with how each counts |
| POST | `/purchase-orders/{id}/received` | purchase_orders.update | How many of each line arrived; `mark_delivered` moves it to Delivered once all are in *(+ Register; needs "Received quantity per line")* |
| GET | `/purchase-orders/{id}` | purchase_orders.read | One PO with its lines, links and documents |
| PATCH | `/purchase-orders/{id}` | purchase_orders.update | Change fields *(+ Register)* |
| DELETE | `/purchase-orders/{id}` | purchase_orders.delete | Delete *(+ the analyst's Delete permission)* |
| GET | `/purchase-orders/{id}/history` | purchase_orders.read | Every change, oldest first |
| GET | `/purchase-order-statuses` | purchase_orders.read | The statuses, each with its stage |
| GET | `/purchase-orders/{id}/approval` | purchase_orders.read | Where its approval stands |
| POST | `/purchase-orders/{id}/approval` | purchase_orders.update | Send it for approval *(+ Register)* |
| POST | `/purchase-orders/{id}/approval/decision` | purchase_orders.update | Approve, return or reject the current step *(only if it waits on the key's analyst)* |
| POST | `/purchase-orders/{id}/approval/withdraw` | purchase_orders.update | Take it out of approval *(+ Register)* |
| POST | `/purchase-orders/{id}/approval/resubmit` | purchase_orders.update | Send a returned PO back into approval *(+ Register)* |
| POST | `/purchase-orders/{id}/approval/reopen` | purchase_orders.update | Reopen an approved PO to change it *(+ Register)* |

### Filters on `GET /purchase-orders`

| Parameter | What |
|---|---|
| `q` | Words in the number, their number, title, notes, the other party or the lines |
| `status_id` / `stage` | One status, or every status with a stage: `new`, `documents`, `approval`, `returned`, `rejected`, `approved`, `archived` |
| `direction` | `received` or `issued` |
| `supplier_id`, `cost_centre_id`, `contract_id` | One of each |
| `from`, `to` | PO date range, `YYYY-MM-DD` |
| `overdue` | `true` for POs waiting longer than the overdue setting (working days) |
| `page`, `per_page` | Paging (per_page up to 100). One call looks through up to 500 matches |

---

## The fields

| Field | Notes |
|---|---|
| `number` | The internal number, `null` until one is issued |
| `direction` | `received` or `issued` |
| `party_type` | `supplier`, `customer` or `other` (a one-off organisation named in `party_name`) |
| `party` | The other party as the screens show it |
| `supplier` / `customer_company_id` / `customer_user_id` / `party_name` | Who it is with - one set, by `party_type` |
| `their_reference`, `po_date`, `title`, `notes` | As entered |
| `currency`, `total` | With line items switched on, `total` is added up from `lines` |
| `status` | `{id, name, stage}` - the **stage** is the fixed meaning; names are the install's own |
| `waiting_working_days`, `overdue` | How long it has waited in a waiting stage, and whether that is past the setting |
| `cost_centre`, `contract` | `{id, name}` or null |
| `requested_by` | `{id, name}` or null - the person (in People) who asked for it; a manager approval step goes to their manager *(7.0.0)* |
| `category` | `{id, name}` or null - one of the install's purchase order categories *(7.0.0)* |
| `expected_delivery_date` | `YYYY-MM-DD` or null *(7.0.0)* |
| `tax_rate`, `tax_percent`, `total_net`, `total_tax`, `prices_include_tax` | Tax *(stage 3)*. `total` stays the gross; the percent is the one it was saved with. All null when no tax applies |
| `budget` | `{id, name}` or null - the budget an issued PO counts against *(stage 3)* |
| `actual_cost`, `actual_net` | What it finally cost, gross and net *(stage 3)* |
| `delivered_date` | Stamped when it reached a Delivered status *(stage 3)* |
| `lines`, `links`, `documents` | On the full record only (get, create, update). A line has its `id`, its tax, `received_qty`, `assets_made` and `stock_booked` |

On create and update, send the writable fields by the same names, with `supplier_id`, `customer_tenant_id`, `status_id`, `cost_centre_id`, `contract_id`, `requested_by_user_id` and `category_id` as ids, `expected_delivery_date` as `YYYY-MM-DD`, and `lines` as an array of `{id, description, quantity, unit_price, tax_rate_id}` - send each line's `id` back to keep it (and what was made from it); a line without one is new, and a line not sent is deleted. **Stage 3:** `tax_rate_id` (on the total; `total` is then the amount as typed - net, or gross when the PO's prices include tax), `budget_id` (an issued PO, same company and currency - left out, the cost centre's only budget is picked) and `actual_cost`. A PO cannot move between companies: `company_id` on PATCH is a 422.

While a PO waits for an approver, PATCH cannot change its `total`, `currency`, `category_id`, `cost_centre_id`, `requested_by_user_id`, `direction`, the other party or `status_id` (422 `in_approval`) - withdraw it, or have it returned, first. Once it is approved, the same fields except the status are refused with 422 `approved_locked`, unless Purchase orders -> Settings -> Approvals allows changes after approval; reopen it first.

---

## Approvals

A PO's approval (7.0.0) goes through the same service as the Approval card on its page, acting as the key's analyst. How approvals work: [Purchase orders - Approvals](Purchase-Orders#approvals); how they are built: [Purchase orders approvals - Developer Guide](Purchase-Orders-Approvals-Developer-Guide).

- **Sending, withdrawing, resubmitting and reopening** need the key's `purchase_orders.update` permission **and** its analyst's **Register and edit purchase orders**, as on screen. Otherwise 403.
- **Deciding** needs the key's `purchase_orders.update` and the analyst's access to Purchase orders, but not Register - only that the current step waits on them **now**: the named person, a member of the team who has not voted yet, never the person who registered or sent the PO or its Requested by (unless the chain allows it). Anything else is 422 `approval` with the reason.
- A **manager** or **cost centre owner** step is decided by a person on the self-service portal, never through a key.
- The sign-off records the **connection's own IP address**, never a header the caller sets.
- **Override is screen-only**: an administrator overrides a stuck step on the PO's page. There is no route for it.

Every approval route answers with the approval as it now is.

### `GET /purchase-orders/{id}/approval`

Where the approval stands. `status` is `null` when the PO has never been sent; `chains` lists the active chains it could be sent to.

```json
{
  "data": {
    "id": 18,
    "status": "pending",
    "chain": "Supervisor, then manager",
    "round": 2,
    "step": { "no": 2, "name": "Finance team" },
    "steps": [
      { "no": 1, "name": "Supervisor", "who": "person", "state": "passed", "skip_detail": null },
      { "no": 2, "name": "Finance team", "who": "team", "state": "current", "skip_detail": null },
      { "no": 3, "name": "Big spend", "who": "person", "state": "skipped", "skip_detail": "Total was 1200" },
      { "no": 4, "name": "Manager", "who": "manager", "state": "waiting", "skip_detail": null }
    ],
    "waiting_on": ["Alex Example", "Sam Example"],
    "votes": { "approvals": 1, "needed": 2 },
    "stuck": false,
    "stuck_reason": null,
    "started_at": "2026-12-19T09:12:04Z",
    "finished_at": null,
    "signoffs": [
      { "step_no": 1, "step": "Supervisor", "round": 1, "decision": "approved", "by": "Jo Example", "portal": false,
        "typed_name": "Jo Example", "comment": null, "ip_address": "203.0.113.7", "override": false, "at": "2026-12-19T09:40:11Z" },
      { "step_no": 2, "step": "Finance team", "round": 2, "decision": "approved", "by": "Chris Example", "portal": false,
        "typed_name": "Chris Example", "comment": "Quote checked", "ip_address": "203.0.113.9", "override": false, "at": "2026-12-19T10:02:37Z" }
    ],
    "record": null,
    "changed_since_approval": [],
    "chains": [ { "id": 3, "name": "Supervisor, then manager" } ]
  }
}
```

| Field | Notes |
|---|---|
| `status` | `pending`, `returned`, `approved`, `rejected`, `withdrawn`, `reopened` - or `null`, never sent |
| `step` | The current step `{no, name}`, or null |
| `steps[].state` | `passed`, `current`, `waiting` (not reached yet), `skipped` (its *Only when* was not met - `skip_detail` says why), or the approval's status on the step where it ended (`returned`, `rejected`...) |
| `waiting_on` | The names it is waiting on now - staff, or the person on the portal |
| `votes` | On a team step: `{approvals, needed}`; otherwise null |
| `stuck`, `stuck_reason` | Nobody can decide the step any more (`no_approver`, `approver_inactive`, `approver_is_requester`, `no_members`, `not_enough_members`, `no_requester`, `no_manager`, `no_cost_centre`, `no_owner`); an administrator overrides it on screen |
| `signoffs` | Every sign-off, oldest first: the step, the round, the decision (`approved`, `returned`, `rejected`), who (`portal: true` for a person on the portal), the typed name, the note, the IP address, whether it was an override, and when |
| `record` | Once it has ended approved (or rejected, when that setting is on): `{file_id, sha256, pdf_file_id}` - the signed record the server wrote into the PO's documents, its SHA-256, and the PDF copy once one has been kept |
| `changed_since_approval` | With "allow changes, with a warning" set: `[{field, approved, now}]` for each field changed since it was approved |

### `POST /purchase-orders/{id}/approval`

Sends the PO to the first step of the chain whose *Use this chain when* fits it, or the chain named. **201** with the approval.

```bash
curl -s -H "$K" -H "Content-Type: application/json" -X POST -d '{}' "$B/purchase-orders/42/approval"
# or a chain by hand, from chains on GET .../approval
curl -s -H "$K" -H "Content-Type: application/json" -X POST -d '{"chain_id":3}' "$B/purchase-orders/42/approval"
```

| Body | |
|---|---|
| `chain_id` | Optional. A chain from `chains` on `GET .../approval`; leave out to use the one that fits |

Refused with 422 `approval` when it is already in approval, when no chain fits ("Add one in Settings -> Approvals"), or when the chain named is not available. An approved PO must be reopened first.

### `POST /purchase-orders/{id}/approval/decision`

The key's analyst signs the current step off.

```bash
curl -s -H "$K" -H "Content-Type: application/json" -X POST \
     -d '{"decision":"returned","typed_name":"Jo Example","comment":"Please attach the signed quote"}' \
     "$B/purchase-orders/42/approval/decision"
```

| Body | |
|---|---|
| `decision` | Required: `approved`, `returned` or `rejected` |
| `typed_name` | Required: the full name of the person signing |
| `comment` | A note - **required** to return or reject |

On a team step an approval is a vote: the answer shows `votes` going up, and the step only moves when enough have approved. Signing the same step twice in a round is a 422 ("You have already signed this step."). The registrar or requester trying to decide gets "You cannot approve something you sent or asked for."; anyone else the step is not waiting on gets "It is not waiting on you."

### `POST /purchase-orders/{id}/approval/withdraw`

```bash
curl -s -H "$K" -H "Content-Type: application/json" -X POST -d '{"reason":"Wrong supplier"}' "$B/purchase-orders/42/approval/withdraw"
```

`reason` is required. Works while it is waiting or returned; the PO goes back to the status it had before it was sent, and the sign-offs so far stay on record.

### `POST /purchase-orders/{id}/approval/resubmit`

```bash
curl -s -H "$K" -H "Content-Type: application/json" -X POST -d '{"note":"Signed quote attached"}' "$B/purchase-orders/42/approval/resubmit"
```

For a PO **returned for corrections**. `note` (what was corrected) is optional. It goes back into approval as a new round - from the step that returned it, or from the first step when Purchase orders -> Settings -> Approvals says so.

### `POST /purchase-orders/{id}/approval/reopen`

```bash
curl -s -H "$K" -H "Content-Type: application/json" -X POST -d '{"reason":"Supplier changed the price"}' "$B/purchase-orders/42/approval/reopen"
```

For an **approved** PO. `reason` is required. The answer's `status` is `reopened`; the PO is back at the status it had before it was sent, can be changed, and is sent again with `POST .../approval`. The signed record of the old approval stays in its documents.

---

## Errors worth knowing

| Code | Slug | When |
|---|---|---|
| 403 | `forbidden` | The key lacks the permission, **or** its analyst lacks Register / Delete in Purchase orders |
| 404 | `not_found` | No such PO, or it is in a company outside the key's scope |
| 422 | `invalid_field` | A field is missing or not valid - the message says which; or `company_id` sent on PATCH |
| 422 | `in_approval` | PATCH changing what a PO waiting for approval was decided on, or its status |
| 422 | `approved_locked` | PATCH changing what an approved PO was approved on (Settings locks it); reopen it first |
| 422 | `approval` | An approval route the approval rules refuse - not waiting on the key's analyst, a typed name or reason missing, already in approval, no chain fits, the wrong state. The message says which |
| 503 | `not_ready` | Database Verification has not added the purchase order tables yet |

## Related

- [Purchase orders](Purchase-Orders) - the module
- [Purchase orders - Developer Guide](Purchase-Orders-Developer-Guide) - how the resource is built
- [Purchase orders approvals - Developer Guide](Purchase-Orders-Approvals-Developer-Guide) - how approvals are built
- [REST API: OpenAPI](REST-API-OpenAPI) - the machine-readable spec, which includes these endpoints with typed schemas
