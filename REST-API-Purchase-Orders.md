# 🧾 REST API: Purchase orders

The usage guide for the **Purchase orders module** of the [REST API](REST-API) (7.0.0): list and search, read one with its lines, links and documents, register, change, delete, history, spend totals and statuses. Mirrors the interactive documentation at **System → API → Documentation**.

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
| GET | `/purchase-orders/{id}` | purchase_orders.read | One PO with its lines, links and documents |
| PATCH | `/purchase-orders/{id}` | purchase_orders.update | Change fields *(+ Register)* |
| DELETE | `/purchase-orders/{id}` | purchase_orders.delete | Delete *(+ the analyst's Delete permission)* |
| GET | `/purchase-orders/{id}/history` | purchase_orders.read | Every change, oldest first |
| GET | `/purchase-order-statuses` | purchase_orders.read | The statuses, each with its stage |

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
| `lines`, `links`, `documents` | On the full record only (get, create, update) |

On create and update, send the writable fields by the same names, with `supplier_id`, `customer_tenant_id`, `status_id`, `cost_centre_id` and `contract_id` as ids, and `lines` as an array of `{description, quantity, unit_price}` (it replaces every line). A PO cannot move between companies: `company_id` on PATCH is a 422.

---

## Errors worth knowing

| Code | Slug | When |
|---|---|---|
| 403 | `forbidden` | The key lacks the permission, **or** its analyst lacks Register / Delete in Purchase orders |
| 404 | `not_found` | No such PO, or it is in a company outside the key's scope |
| 422 | `invalid_field` | A field is missing or not valid - the message says which; or `company_id` sent on PATCH |
| 503 | `not_ready` | Database Verification has not added the purchase order tables yet |

## Related

- [Purchase orders](Purchase-Orders) - the module
- [Purchase orders - Developer Guide](Purchase-Orders-Developer-Guide) - how the resource is built
- [REST API: OpenAPI](REST-API-OpenAPI) - the machine-readable spec, which includes these endpoints with typed schemas
