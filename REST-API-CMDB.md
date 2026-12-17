# 🗄️ REST API: CMDB

The complete usage guide for the **CMDB module** of the [REST API](REST-API) — classes, typed properties, configuration items, relationships, impact analysis and ticket links. Mirrors the interactive documentation at **System → API → Documentation** (with its live "Try it" tester).

> [!NOTE]
> New to the API? The basics table on **[REST API: Tickets](REST-API-Tickets)** covers base URL, authentication, the response envelope, error codes, rate limits and PATCH semantics — identical across all modules.

**What's distinctive about the CMDB:**

| | |
|---|---|
| 🧬 **Schema-driven** | Every class defines typed properties (`text`, `number`, `date`, `boolean`, `dropdown`, `object_ref`, and since 5.3.0 the record types `person`, `analyst`, `team`, `location`, `company`, `supplier`, `contract`). Read the class first (`GET /cmdb/classes/{id}`), then write objects with a friendly `property_key → value` map — the API validates types, required flags, dropdown options and object_ref target classes. |
| 🌳 **Hierarchy + graph** | Objects nest via `parent_id` (cycle-guarded) *and* connect via directed relationships with verb/inverse-verb pairs ("depends on" / "is depended on by"). |
| 💥 **Deletes take the tree** | Deleting an object removes its whole descendant tree, properties, relationships and ticket links (the module's design). Check `GET .../impact` first — the response tells you `deleted_descendants`. |
| 🛡️ **Ticket links are company-scoped** | The internal CMDB screen reads linked tickets unscoped (a known multi-tenancy gap); the API deliberately does **not** reproduce that — `GET /cmdb/objects/{id}/tickets` honours the key's company scope, and link/unlink gate the ticket. |
| 🎛️ **Classes are read-only in v1** | Class design (properties, options, icons) stays an admin activity in the UI; the API reads definitions so integrations can build valid writes. |

---

## 🚀 Quick start

Discover the shape, then create a CI with validated properties:

```bash
B="https://your-server/api/v1"; K="Authorization: Bearer fitsm_…"

# 1. What does a "server" need?
curl -s -H "$K" "$B/cmdb/classes" | jq '.data[] | {id, class_key, name}'
curl -s -H "$K" "$B/cmdb/classes/12" | jq '.data.properties[] | {property_key, type, is_required}'

# 2. Create it (required properties enforced; dropdowns validated against the option list)
curl -s -X POST "$B/cmdb/objects" -H "$K" -H "Content-Type: application/json" -d '{
  "name": "SQL01", "class_key": "server",
  "properties": { "hostname": "sql01.corp.local", "os": "Windows Server 2022" }
}'

# 3. Wire it into the graph
curl -s -X POST "$B/cmdb/objects/44/relationships" -H "$K" -H "Content-Type: application/json" \
  -d '{"to_object_id": 12, "verb": "depends on"}'
```

---

## 🧬 Classes

### 🟢 `GET /cmdb/classes` &nbsp; `🔑 cmdb_classes.read`

All CI classes with `class_key`, icon, active flag and object counts.

### 🟢 `GET /cmdb/classes/{id}` &nbsp; `🔑 cmdb_classes.read`

The class plus its full property definitions — everything needed to build a valid write:

```json
{ "data": { "id": 12, "class_key": "server", "name": "Server",
    "properties": [
      { "id": 40, "property_key": "hostname", "label": "Hostname", "type": "text",
        "is_required": true, "target_class": null, "options": [] },
      { "id": 41, "property_key": "os", "label": "OS", "type": "dropdown",
        "is_required": false, "target_class": null,
        "options": [ { "value": "Windows Server 2022", "colour": null }, … ] } ] } }
```

---

## 🗄️ Objects

### 🟢 `GET /cmdb/objects` — list / search &nbsp; `🔑 cmdb_objects.read`

| Parameter | Description |
|-----------|-------------|
| `class_id` / `class_key` | Filter by class |
| `q` | Search by name |
| `parent_id` | Children of an object · `top_level=true` for roots |
| `is_planned` | `true` / `false` — planned vs live CIs |
| `sort` | `name` (default), `id`, `created_at`, `updated_at` — prefix `-` for descending |
| `page` / `per_page` | Pagination — default 1 / 25, max 100 |

### 🔵 `POST /cmdb/objects` — create &nbsp; `🔑 cmdb_objects.create`

`name` + `class_id`/`class_key` required. `properties` is a map keyed by `property_key`. Validation mirrors the UI exactly — plus one improvement:

- required properties enforced on create (`422` naming the missing label)
- `number` must be numeric · `date` must parse (ISO 8601) · `boolean` coerces sensibly
- `object_ref` must exist, can't self-reference, and must match the property's target class
- a record type (`person`, `analyst`, `team`, `location`, `company`, `supplier`, `contract`) takes the record's integer id. It must exist and be active (unless it is the value already stored), and a person, location or contract must belong to the CI's company (or be a shared location); a company must be one the key can reach. See [CMDB record references](CMDB-Record-References-Developer-Guide)
- **dropdown values must be one of the property's options** (the UI stores anything — the API doesn't)

The class is **immutable** after creation, like the UI. Returns **201**.

### 🟢 `GET /cmdb/objects/{id}` — get one &nbsp; `🔑 cmdb_objects.read`

Fully hydrated: every class property with its typed value (`object_ref` values come with an embedded `{id, name, class_name}` card; record types with `value_record` `{id, type, name, state}` - state `ok`, `inactive`, `removed` or `hidden` for a company the key cannot reach), `parent`, `children`, `relationships.outgoing`/`incoming` with natural-reading verbs, and the cached `ai_summary`.

### 🟠 `PATCH /cmdb/objects/{id}` — update &nbsp; `🔑 cmdb_objects.update`

Update `name`, `parent_id` (existence + **cycle-walk** guard — you can't parent an object to its own descendant), `is_planned`, and any subset of `properties` — only the keys you send are touched (required checks apply only to sent properties, matching the UI's inline edit). Empty/`null` clears a property.

> **Retiring** *(after 5.19.0, [#510](https://github.com/edmozley/freeitsm/issues/510))*: `PATCH /cmdb/objects/{id}` with `{"retired": true}` retires the object and everything beneath it (`"retire_descendants": false` for just this one); `{"retired": false}` returns them to service. Every object carries `retired` and `retired_at`. `GET /cmdb/objects` leaves retired objects out unless `?include_retired=1`. A retired object keeps everything; use DELETE only for objects made by mistake.

### 🔴 `DELETE /cmdb/objects/{id}` — delete &nbsp; `🔑 cmdb_objects.delete`

> [!WARNING]
> **Takes the whole tree.** The object, all its descendants, their property values, relationships and ticket links are permanently removed (object_ref properties elsewhere that pointed at them are cleared). The response reports `deleted_descendants` — run `GET .../impact` first if you're not sure.

### 🟢 `GET /cmdb/objects/{id}/impact` — impact analysis &nbsp; `🔑 cmdb_objects.read`

The blast radius before you touch something:

```json
{ "data": { "descendants": [ { "id": 45, "name": "NODE1", "class_name": "Server", "depth": 1 } ],
    "referenced_by_property": [ { "id": 7, "name": "Payroll", "class_name": "Application", "property": "Runs on" } ],
    "incoming_relationships": [ { "id": 45, "name": "NODE1", "class_name": "Server", "relationship": "is depended on by" } ],
    "blast_radius": [ { "id": 312, "name": "CRM", "class_name": "Application",
        "via_from": 308, "via_kind": "relationship", "via_label": "depends on", "via_rel_id": 94, "via_type_id": 1,
        "via_name": "CRM_DB", "depth": 1, "grade": "affected", "grade_via": null, "unknown_via": [] } ],
    "blast_radius_truncated": false,
    "blast_radius_grades": { "used": false,
        "counts": { "affected": 1, "may_be_interrupted": 0, "redundancy_reduced": 0, "unknown": 0 }, "limits": [] } } }
```

The first three lists are what is attached **directly**. `blast_radius` is everything ultimately affected - each object once, at its shortest `depth`, with the hop that reached it (`via_kind`: `child`, `relationship` or `property`; `via_label` is the verb or property label). If `blast_radius_truncated` is `true` the walk hit its depth or size limit and the list is incomplete - say so rather than presenting it as the whole picture.

**Grades (#199, #523):** when a relationship type is marked as redundant membership, placement with failover or redundant supply, each `blast_radius` entry also has `grade` (`affected`, `may_be_interrupted`, `redundancy_reduced`, `unknown`), `grade_via` and `unknown_via`, and `blast_radius_grades` gives `used`, `counts` and `limits` - see [CMDB](CMDB#clusters-failover-and-the-four-grades-199).

### 🟢 `GET /cmdb/impact?objects=12,15` — if these failed &nbsp; `🔑 cmdb_objects.read`

*(after 6.8.0, [#523](https://github.com/edmozley/freeitsm/issues/523))* One walk from several CIs that fail **at the same time**, graded together - not the union of each one's own blast radius. With a relationship type marked *redundant supply*, a server fed by two UPSs is `redundancy_reduced` when either fails alone and `affected` when both are in `objects`.

```json
{ "data": { "objects": [ { "id": 12, "name": "UPS-A", "class_name": "UPS" }, { "id": 15, "name": "UPS-B", "class_name": "UPS" } ],
    "blast_radius": [ { "id": 31, "name": "SERVER-A", "depth": 1, "grade": "affected", "...": "as above" } ],
    "blast_radius_truncated": false,
    "blast_radius_grades": { "used": true, "counts": { "affected": 1, "may_be_interrupted": 0, "redundancy_reduced": 0, "unknown": 0 },
        "limits": [ "quorum", "storage", "capacity", "placement_rules", "supply_switching" ] } } }
```

Every object must be within the key's companies (`404` otherwise) and all in the same company (`422`); at most 20. The objects themselves are not listed in `blast_radius`.

### 🟢 `GET /cmdb/objects/{id}/history` — change history &nbsp; `🔑 cmdb_objects.read`

*(after 5.19.0, [#508](https://github.com/edmozley/freeitsm/issues/508))* Every change to the object, newest first: `kind` (`created`, `deleted`, `name`, `parent`, `planned`, `property`, `relationship`), `when` (UTC), `who`, `source` (`app`, `api`, `discovery`, `assistant`, `workflow`), `field` / `label` (the property), `old` / `new`, and for a relationship `verb` (as read from this object), `other_id`, `other_name` and `action` (`added` / `removed`). Works for a **deleted** object too - its history is kept. Other objects are named only within the key's companies. Changes made through this API are recorded with `source: "api"`. Schema: `CmdbHistoryEntry`.

### 🟢 `GET /cmdb/objects/{id}/changes` — linked changes &nbsp; `🔑 changes.read`

*(after 5.19.0, [#509](https://github.com/edmozley/freeitsm/issues/509))* The changes this object is linked to, open ones first: `id`, `change_number`, `title`, `status`, `is_closed`, `work_start_at`, `work_end_at` (local wall-clock, as on `/changes`). Both the object and each change are limited to the key's companies. Link and unlink from the change: [`/changes/{id}/configuration-items`](REST-API-Changes#-configuration-items-after-5190-509). Schema: `CmdbLinkedChange`.

### 🟢 `GET /cmdb/objects/{id}/asset-link` — the linked asset &nbsp; `🔑 asset_ci_links.read`

The asset this CI is the same equipment as ([#201](Asset-CI-Link)), and every earlier period, the same shape as [`GET /assets/{id}/ci-link`](REST-API-Assets#-the-configuration-item-link-gh-201). With `assets.read`, `current` includes `details` read live from the asset (which ones: CMDB → Settings → Asset card). Without it, the asset end is `{"restricted": true}`. `GET /cmdb/objects/{id}` also carries a read-only `linked_asset`: `{id, name}`, restricted, or `null`. Linking and unlinking are on the asset: `POST` / `DELETE /assets/{id}/ci-link`.

---

## 🔗 Relationships

### 🔵 `POST /cmdb/objects/{id}/relationships` &nbsp; `🔑 cmdb_relationships.create`

Creates a **directed** edge from this object: `{"to_object_id": 12, "verb": "depends on"}` (or `relationship_type_id`). No self-links (`422`); the same from/to/type triple twice → `409`. The other side automatically reads with the inverse verb.

### 🔴 `DELETE /cmdb/objects/{id}/relationships/{rel_id}` &nbsp; `🔑 cmdb_relationships.delete`

Removes the edge — it must involve this object (either direction).

---

## 🎫 Ticket links

### 🟢 `GET /cmdb/objects/{id}/tickets` &nbsp; `🔑 cmdb_ticket_links.read`

The tickets linked to this CI — **scoped to the key's companies** (deliberately tighter than the internal endpoint).

### 🔵 `POST /cmdb/objects/{id}/tickets` &nbsp; `🔑 cmdb_ticket_links.create`

Body: `{"ticket_id": 141}`. The ticket must be within the key's company scope (`404` otherwise); already linked → `409`.

### 🔴 `DELETE /cmdb/objects/{id}/tickets/{ticket_id}` &nbsp; `🔑 cmdb_ticket_links.delete`

Removes the link.

---

## 📚 Reference data

| Endpoint | Permission | Returns |
|----------|-----------|---------|
| 🟢 `GET /cmdb-relationship-types` | `🔑 reference.read` | Verb + inverse-verb pairs (seeded: depends on, connects to, managed by) |

---

## 🧪 Worked example: discovery-tool sync

A network-discovery job upserting CIs and wiring dependencies (`cmdb_classes: read` + `cmdb_objects: read/create/update` + `cmdb_relationships: create`):

```bash
B="https://your-server/api/v1"; K="Authorization: Bearer fitsm_…"

# Upsert-by-name within the server class
ID=$(curl -s -H "$K" "$B/cmdb/objects?class_key=server&q=sql01" | jq -r '.data[0].id // empty')
if [ -n "$ID" ]; then
  curl -s -X PATCH "$B/cmdb/objects/$ID" -H "$K" -H "Content-Type: application/json" \
    -d '{"properties": {"os": "Windows Server 2022"}}'
else
  ID=$(curl -s -X POST "$B/cmdb/objects" -H "$K" -H "Content-Type: application/json" \
    -d '{"name":"SQL01","class_key":"server","properties":{"hostname":"sql01.corp.local"}}' | jq -r '.data.id')
fi

# The app depends on the freshly-synced server
curl -s -X POST "$B/cmdb/objects/$APP_ID/relationships" -H "$K" -H "Content-Type: application/json" \
  -d "{\"to_object_id\": $ID, \"verb\": \"depends on\"}"
```

And change-risk enrichment — *what breaks if we reboot this?*

```bash
curl -s -H "$K" "$B/cmdb/objects/$ID/impact" \
  | jq -r '.data.incoming_relationships[] | "\(.class_name): \(.name) (\(.relationship))"'
```

---

*Under the hood: **[REST API — How It Works](REST-API)** · Other modules: **[Tickets](REST-API-Tickets)** · **[Assets](REST-API-Assets)** · **[Problems](REST-API-Problems)** · **[Changes](REST-API-Changes)** · **[Knowledge](REST-API-Knowledge)** · **[Tasks](REST-API-Tasks)** · Keys & permissions: **System → API** ([System](System) module) · Module docs: [CMDB](CMDB).*
