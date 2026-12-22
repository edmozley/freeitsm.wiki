# 🚚 REST API: Logistics

The usage guide for the **Logistics module** of the [REST API](REST-API) (22 Dec 2026): list and search shipments, read one with its assets, links and history, create, change, move through its states, add and remove assets, link it to a ticket, purchase order or starter, record acknowledgement, track a reference, and the lists to pick from. Mirrors the interactive documentation at **System → API → Documentation**.

> [!NOTE]
> New to the API? The basics table on **[REST API: Tickets](REST-API-Tickets)** covers base URL, authentication, the response envelope, error codes, rate limits and PATCH semantics - identical across all modules.

**What's distinctive about Logistics:**

| | |
|---|---|
| 🧭 **The screens' own rules** | Every call goes through `LogisticsService`, the code behind the Logistics screens: the in-transit lock, receipt moving the assets, no cancelling after dispatch, no closing before receipt, the history rows - and the [notifications](Logistics#notifications) and [workflow triggers](Logistics#workflows) fire exactly as they do on screen. |
| 👤 **A key can do no more than its person** | The key needs `logistics` create / update **and** its analyst needs **Create and edit shipments, add assets to them and move them through their states**, exactly as on the screens. Otherwise **403 forbidden**. |
| 🏢 **Company-scoped** | Lists cover every company the key's analyst may see, narrowed by the key's own companies; a shipment outside them is a **404** on every by-id route, so ids cannot be probed. A new shipment goes into `company_id` (checked) or the analyst's active company. |
| 🗑️ **Nothing is deleted** | As on screen, a shipment is cancelled (before it leaves) rather than deleted, so there is no `DELETE /shipments/{id}`. |
| ✏️ **PATCH changes only what you send** | Every field you leave out keeps its value. |

Give a key the **Logistics** permissions (read / create / update) under **System → API**.

---

## 🚀 Quick start

```bash
B="https://your-server/api/v1"; K="Authorization: Bearer fitsm_…"

# What needs chasing: delivery exceptions, and the ones past their expected date
curl -s -H "$K" "$B/shipments?filter=exception" | jq '.data[] | {reference, title, state: .state.name, tracking_url}'
curl -s -H "$K" "$B/shipments?filter=overdue"   | jq '.data[] | {reference, expected_date, courier}'

# A parcel arrived with a tracking number on it - whose is it?
curl -s -H "$K" "$B/shipments/track?ref=1Z999AA10123456784" | jq '.data.shipments[] | {reference, to}'

# Send a laptop to a new starter: create, add the asset, dispatch
curl -s -H "$K" -H "Content-Type: application/json" -X POST \
     -d '{"direction":"out","purpose_id":1,"title":"Laptop for a new starter","to_type":"person","to_user_id":42,"service_id":3,"tracking_ref":"NL4471902","expected_date":"2027-01-08"}' \
     "$B/shipments"
curl -s -H "$K" -H "Content-Type: application/json" -X POST -d '{"asset_ids":[1122]}' "$B/shipments/78/assets"
curl -s -H "$K" -H "Content-Type: application/json" -X POST -d '{"state_id":3}' "$B/shipments/78/state"
```

---

## 📋 The endpoints

| Method and path | Permission | What it does |
|---|---|---|
| `GET /shipments` | `logistics.read` | List / search: `q` (reference, tracking reference, what is in it, a person, an asset's hostname, tag or serial), `filter` (`open`, `preparing`, `in_transit`, `arrived`, `exception`, `awaiting_ack`, `overdue`, `closed_30` - the [Dashboard](Logistics#the-dashboard)'s tiles), `state_id`, `direction`, `page`, `per_page` |
| `GET /shipments/track?ref=` | `logistics.read` | Quick Track: the shipments with that tracking reference, and every courier service's tracking page for it |
| `GET /shipments/{id}` | `logistics.read` | One shipment with `assets`, `links` (the records it is linked to that the key can see) and `history` |
| `POST /shipments` | `logistics.create` | Create - in the state new shipments start in |
| `PATCH /shipments/{id}` | `logistics.update` | Change the fields sent. A received shipment's destination is fixed; a closed or cancelled one cannot change |
| `POST /shipments/{id}/state` | `logistics.update` | Move it: `{"state_id": 3}` (see the rules below) |
| `POST /shipments/{id}/assets` | `logistics.update` | Add assets before it leaves: `{"asset_ids": [1122, 1123]}` |
| `DELETE /shipments/{id}/assets/{asset_id}` | `logistics.update` | Take one out, before it leaves |
| `POST /shipments/{id}/acknowledge` | `logistics.update` | Record that the person confirmed receipt |
| `POST /shipments/{id}/links` | `logistics.update` | Link to a `ticket`, `purchase_order` or `jml_case` (a Starters & leavers case): `{"type":"ticket","ref":"SUP-1234"}` or `{"type":"jml_case","entity_id":12}` |
| `DELETE /shipments/{id}/links/{link_id}` | `logistics.update` | Remove a link (from both sides) |
| `GET /shipment-states` | `logistics.read` | The states in order, each with its `meaning` |
| `GET /shipment-purposes` | `logistics.read` | The purposes, per direction, and whether each needs acknowledgement |
| `GET /courier-services` | `logistics.read` | Each courier's services and tracking page address |

### The fields you send

`direction` (`in`, `out`, `transfer`), `purpose_id`, `title`, `mode` (`door_pickup`, `courier_dropoff`, `office`, `handover`), each end as `from_type` / `to_type` (`location`, `person`, `address`) with `…_location_id`, `…_user_id` or `…_address`, `service_id`, `tracking_ref`, `expected_date` (and `dispatched_date`, `delivered_date`, `received_date`, which the states usually stamp for you), `notes`, and on create only `company_id`.

### The rules a move follows (409 conflict, with the reason)

- **Dispatch** (a state meaning In transit) needs assets, or a note of what is in it; it stamps the dispatched date and **locks** the assets.
- A shipment that has left **cannot be cancelled** - move it to a state meaning Exception instead.
- It **cannot close** before it is delivered or received, before it is received when it goes to a Location, before acknowledgement when its purpose asks for it, or while it is in exception.
- **Received** moves the assets to the To Location, or assigns them to the To person - once.

---

## Related

- [Logistics](Logistics) (the user guide) · [Logistics - Developer Guide](Logistics-Developer-Guide#11-rest-api)
- [REST API](REST-API) · [REST API: Tickets](REST-API-Tickets) (the basics) · [How the OpenAPI document is kept correct](REST-API-OpenAPI-Standards)
