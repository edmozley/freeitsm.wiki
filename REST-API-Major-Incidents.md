# 🚨 REST API: Major incidents

The usage guide for the **Major incidents module** of the [REST API](REST-API) (25 Dec 2026): list and search major incidents, read one with its roles, criteria and timeline, declare one (on a ticket or with a new one), change the summary and meeting link, add updates, give out roles, resolve and stand down. The module itself: [Major incidents](Major-Incidents) · developers: [Major incidents - Developer Guide](Major-Incidents-Developer-Guide).

> [!NOTE]
> New to the API? The basics table on **[REST API: Tickets](REST-API-Tickets)** covers base URL, authentication, the response envelope, error codes, rate limits and PATCH semantics - identical across every resource.

**What's distinctive about Major incidents:**

| | |
|---|---|
| 🎫 **As visible as the ticket** | A major incident is seen exactly where its ticket is - the key's companies AND its analyst's departments. One outside them is a **404** on every by-id route, never a 403, so ids cannot be probed. |
| 🧭 **The screens' own rules** | Every call goes through `MajorIncidentsService`: one live major incident per ticket (`409 already_major`), required roles before Resolve (`422 roles_missing`, naming them), a reason to stand down, http(s) meeting links only, the ticket notes, the notifications and the workflow triggers. |
| 👤 **A key can do no more than its person** | Declaring needs `major_incidents.create` **and** the key's analyst to hold **Declare major incidents**; changing one needs `major_incidents.update` and that permission, or being its manager. Adding a timeline update needs only `update`, as on the screen anyone who can see it may. |
| 🗑️ **Nothing is deleted** | A major incident is resolved or stood down, and stays as history. |

Give a key the **Major incidents** permissions (read / create / update) under **System → API**.

---

## 🚀 Quick start

```bash
B="https://your-server/api/v1"; K="Authorization: Bearer fitsm_…"

# Anything live right now?
curl -s -H "$K" "$B/major-incidents?status=active" | jq '.data[] | {reference, summary, manager, declared_at}'

# Declare one on an existing ticket, with the criteria it meets
curl -s -H "$K" -H "Content-Type: application/json" -X POST "$B/major-incidents" \
  -d '{"ticket_id": 4821, "criteria_ids": [1, 2], "summary": "Email down for all sites", "meeting_link": "https://meet.example.com/mi"}'

# ...or with a new ticket in one step
curl -s -H "$K" -H "Content-Type: application/json" -X POST "$B/major-incidents" \
  -d '{"new_ticket": {"subject": "Email is down", "requester_email": "jo@example.com"}, "summary": "Email down for all sites"}'

# Add a line to the timeline, give the Communications lead role, resolve
curl -s -H "$K" -H "Content-Type: application/json" -X POST "$B/major-incidents/7/updates" -d '{"text": "Supplier confirms the fault"}'
curl -s -H "$K" -H "Content-Type: application/json" -X PUT  "$B/major-incidents/7/roles/2"   -d '{"analyst_id": 14}'
curl -s -H "$K" -H "Content-Type: application/json" -X POST "$B/major-incidents/7/resolve"   -d '{"note": "Supplier fixed the relay"}'
```

## 📚 Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| GET | `/major-incidents` | read | List / search: `status` (active, resolved, stood_down, closed), `q` (summary, ticket subject or number, `MI-0007`), `since` (YYYY-MM-DD), `page`, `per_page` |
| POST | `/major-incidents` | create | Declare: `ticket_id`, or `new_ticket {subject, description, requester_email, company_id}`; `criteria_ids`, `manager_analyst_id`, `summary`, `meeting_link` |
| GET | `/major-incidents/{id}` | read | One in full: ticket, criteria met, roles and holders, timeline |
| PATCH | `/major-incidents/{id}` | update | `summary`, `meeting_link` - only the fields sent |
| POST | `/major-incidents/{id}/updates` | update | `text` - a line on the timeline |
| PUT | `/major-incidents/{id}/roles/{role_id}` | update | `analyst_id`, or `null` to take the role away (the manager role cannot be emptied) |
| POST | `/major-incidents/{id}/resolve` | update | `note` (optional) |
| POST | `/major-incidents/{id}/stand-down` | update | `reason` (required) |
| GET | `/major-incident-roles` | read | The roles from Settings, the manager first |
| GET | `/major-incident-criteria` | read | The criteria offered when declaring |

Every write answers with the major incident in full, as `GET /major-incidents/{id}` does.

## ⚠️ Errors worth knowing

| Code | Slug | When |
|---|---|---|
| 404 | `not_found` | No such major incident, or its ticket is outside the key's companies or its analyst's departments |
| 403 | `forbidden` | The key's analyst has neither Declare major incidents nor the manager role on it |
| 409 | `already_major` | The ticket already has a live major incident |
| 422 | `roles_missing` | Resolve while a required role is held by nobody - the message names them |
| 422 | `not_active` | It has already been resolved or stood down |
| 503 | `not_ready` | Database Verification has not added the tables yet |

Tested over HTTP by `tests/api-major-incidents.php` (29 checks: a read-only key, a key without the module, another company's key).
