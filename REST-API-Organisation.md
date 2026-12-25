# 🏛️ REST API: Departments, teams and locations

The usage guide for **organisational data** in the [REST API](REST-API): the ticket departments, the teams that work them, and the locations (sites, buildings, floors, rooms) that assets and people sit in. Mirrors the interactive documentation at **System → API → Documentation**. Developer guide: [Organisational data API](Organisational-Data-API-Developer-Guide).

> [!NOTE]
> New to the API? The basics table on **[REST API: Tickets](REST-API-Tickets)** covers base URL, authentication, the response envelope, error codes, rate limits and PATCH semantics - identical across all modules.

**Why it exists.** When you move to FreeITSM from another service desk, your departments, teams and sites come with you. Until 7.9.0 they could be read through the API but only created on the screens (Tickets → Settings → Departments, System → Teams, System → Locations), so a migration meant typing them in. Now a script can create them, and run again without making duplicates.

| | |
|---|---|
| 🏢 **Departments and teams belong to the whole install** | Every company files tickets in the same departments, so creating or changing one needs a key **scoped to all companies**. Departments also need the key's analyst to be allowed to manage them (the `tickets.departments` permission, as on Tickets → Settings); teams need a **System administrator**, as on System → Teams. |
| 📍 **Locations belong to one company** | A location is made in `company_id`, or in the key's default company. A key for some companies works only in those: another company's location is 404, the same as an unknown id. **Shared** locations (a data centre several clients use) need a key for all companies. |
| 🔁 **Re-runnable** | A name that is already taken is **409 `duplicate`** with the existing record's id in `error.details.existing_id`, and the lists find records by name (`?name=`, ignoring case), so a migration that stops halfway can be run again. |
| 🔒 **What a team grants is not here** | Modules, companies, the sign-in method and members hand out access, so they stay on System → Teams and `PATCH /analysts/{id}/access`. These routes only hold a team's name, description, order and active flag. |

## 🚀 Quick start: migrate a department, its teams and a site

```bash
B="https://your-server/api/v1"; K="Authorization: Bearer fitsm_…"; J="Content-Type: application/json"

# 1. Teams first (an administrator key for all companies)
curl -s -H "$K" -H "$J" -X POST "$B/teams" -d '{"name": "Field engineers"}'          # -> id 7
curl -s -H "$K" -H "$J" -X POST "$B/teams" -d '{"name": "Service Desk"}'             # 409 if it exists:
#    {"error": {"code": "duplicate", "details": {"existing_id": 2}, ...}} - carry on with id 2

# 2. The department, then the teams that work it (the whole list)
curl -s -H "$K" -H "$J" -X POST "$B/departments" -d '{"name": "Facilities", "default_team_id": 7}'   # -> id 12
curl -s -H "$K" -H "$J" -X PUT  "$B/departments/12/teams" -d '{"team_ids": [2, 7]}'

# 3. Locations top down: create the parent, use its id for the child
curl -s -H "$K" -H "$J" -X POST "$B/asset-locations" -d '{"name": "Manchester office"}'            # -> id 40
curl -s -H "$K" -H "$J" -X POST "$B/asset-locations" -d '{"name": "Floor 2", "parent_id": 40}'
# For another company: add "company_id": 3. For one every company shares: "is_shared": true.

# Running it again? Look before you create:
curl -s -H "$K" "$B/departments?name=facilities"
curl -s -H "$K" "$B/asset-locations?name=Floor%202&parent_id=40"
```

## 📚 Endpoints

| Method | Path | Permission | What it does |
|---|---|---|---|
| `GET` | `/departments` | reference.read | Every department. `?name=` finds one by name, ignoring case. |
| `GET` | `/departments/{id}` | reference.read | One department with `display_order`, `default_sensitivity`, `default_team_id` and `team_ids`. |
| `POST` | `/departments` | departments.create | Create. `name` required (unique); `description`, `display_order`, `is_active`, `default_sensitivity` (`normal` / `confidential`), `default_team_id` optional. 201. |
| `PATCH` | `/departments/{id}` | departments.update | Change only the fields sent. |
| `PUT` | `/departments/{id}/teams` | departments.update | `{"team_ids": [...]}` - the whole list, replacing the old one (`[]` for none). |
| `GET` | `/teams` | reference.read | Every team with its `department_ids`. `?name=` (exact, ignoring case), `?active=` (`true`, `false` or `all` - the default). |
| `GET` | `/teams/{id}` | reference.read | One team. |
| `POST` | `/teams` | teams.create | Create. `name` required (not another team's); `description`, `display_order`, `is_active` optional. 201. |
| `PATCH` | `/teams/{id}` | teams.update | Change only the fields sent. |
| `GET` | `/asset-locations` | reference.read | The key's default company's locations, flat, each with its full `path`. `?name=` and `?parent_id=` (`0` = the top level). |
| `GET` | `/asset-locations/{id}` | reference.read | One location with `company_id` (`null` for a shared one), `is_shared`, `display_order` and `path`. |
| `POST` | `/asset-locations` | asset_locations.create | Create. `name` required; `parent_id`, `display_order`, `company_id`, `is_shared` optional. 201. |
| `PATCH` | `/asset-locations/{id}` | asset_locations.update | Change `name`, `parent_id`, `display_order` or `is_shared`. A location stays in its company: `company_id` is refused. |

**Errors:**
- **409 `duplicate`** - the name is another department's or team's (`error.details.existing_id`).
- **409 `conflict`** - switching off the department new tickets start in; unsharing a location while another company's assets are there, or while shared locations sit inside it.
- **422** - a missing name, a value too long or of the wrong type, an unknown team in `team_ids` (`error.details.missing_team_ids`), a parent the company cannot see, a move that would put a location inside itself, `company_id` on PATCH.
- **403** - the key is for some companies (departments, teams, shared locations), or its analyst may not do this on the screen.
- **404** - unknown, or a location in a company outside the key's.

## Things worth knowing

- **Making a department confidential marks the tickets already in it confidential** too, as on the screen. The answer says how many: `tickets_made_confidential`. Making it normal again changes no ticket - lowering is a person's decision, ticket by ticket ([Confidential tickets](Confidential-Tickets)).
- **Switching a team off can change how its members sign in**: members set to "Follow team" are updated, exactly as when you save on System → Teams.
- **A location's parent** must be one its company can see - its own, or a shared one. So a company can put its own rack inside a shared data centre, but a shared location must sit inside another shared one, or at the top.
- **The same rules as the screens.** The screens and these routes call the same code, so the API can never allow what the screen refuses (see the [developer guide](Organisational-Data-API-Developer-Guide)).

## Related

- [Locations](Locations) · [Shared asset locations](Shared-Asset-Locations-Developer-Guide) · [Team assignment](Team-Assignment-and-Escalation) · [Confidential tickets](Confidential-Tickets) · [REST API: Companies](REST-API-Companies) · [Migrating tickets through the API](REST-API-Tickets)
