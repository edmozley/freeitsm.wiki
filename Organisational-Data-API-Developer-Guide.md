# 🛠️ Organisational data API - Developer Guide

How the REST routes for **departments, teams and locations** are built (7.9.0). User guide: [REST API: Departments, teams and locations](REST-API-Organisation).

**Why it exists.** The enterprise readiness work asks that a migration from another service desk can bring its organisational data with it. Departments and locations could be listed through the API but only created on the screens, so a migration meant typing them in. The answer to the migration row "organisational data" was *Partially Compliant* for exactly that reason.

## The shape: three services, two doors

Before this, each rule lived in the screen's endpoint (`api/tickets/save_department.php`, `save_team.php`, `api/assets/save_asset_location.php`). Copying those rules into a REST adapter would have made two versions that drift apart - the classic way an API ends up allowing what the screen refuses. So the rules moved, **unchanged and with the screen's own messages**, into services that both doors call:

| | Service | Screen endpoint (thin now) | REST adapter |
|---|---|---|---|
| 🟢 | `includes/services/departments.php` - `DepartmentsService::save()`, `setTeams()`, `get()`, `teamIds()` | `api/tickets/save_department.php`, `save_department_teams.php` | `api/v1/resources/org_data.php` |
| 🟢 | `includes/services/teams.php` - `TeamsService::save()`, `applySignIn()`, `get()`, `departmentIds()` | `api/tickets/save_team.php` | `org_data.php` |
| 🟢 | `includes/services/asset_locations.php` - `AssetLocationsService::save()` | `api/assets/save_asset_location.php` | `org_data.php` |
| 🟡 | `api/v1/lib/routes.php`, `permissions.php` (`departments`, `teams`, `asset_locations`), `modules.php`, `index.php` | | |
| 🟡 | `api/v1/spec.json` (section *Departments, teams and locations*), `openapi_schemas.php` (`Department`, `Team`, `AssetLocationDetail`) | | |
| 🟡 | `api/v1/resources/reference.php` (`?name=` on `GET /departments`), `assets.php` (`?name=`, `?parent_id=` on `GET /asset-locations`) | | |
| 🧪 | `tests/api-org-data.php` (64 checks, REST **and** the three screen endpoints) | | |

Each service follows the house pattern ([Service layer](Service-Layer-Architecture)): it is given the facts it needs, validates, writes, and throws `ServiceError` - never HTTP. The screen turns the error into `{success: false, error}`; REST turns it into a status with `apiFailFromService()`.

### 🔑 Only the fields sent change

The REST routes are PATCH: only what is sent changes. The screens always send every field. So each service reads the stored row first and overlays what was sent:

```php
        $name = array_key_exists('name', $in) ? trim((string)$in['name']) : (string)($cur['name'] ?? '');
        $description = array_key_exists('description', $in) ? trim((string)($in['description'] ?? '')) : (string)($cur['description'] ?? '');
        $order = array_key_exists('display_order', $in) ? (int)$in['display_order'] : (int)($cur['display_order'] ?? 0);
        $active = array_key_exists('is_active', $in) ? ((int)(bool)$in['is_active']) : (int)($cur['is_active'] ?? 1);
```

⚠️ **TRAP - the Locations screen and `is_shared`.** The screen's "Shared" tick is sent on every save, and *unticked means unshare*. If the screen endpoint left `is_shared` out when it was unticked, the service would keep the stored value and a shared location could never be unshared from the screen. So `save_asset_location.php` always passes it:

```php
    // TRAP: the screen sends all four fields every time, and an unticked "Shared"
    // means unshare - so is_shared is always passed, never left out.
    $in = [
        'name'          => $data['name'] ?? '',
        'parent_id'     => (isset($data['parent_id']) && $data['parent_id'] !== '') ? (int)$data['parent_id'] : null,
        'display_order' => isset($data['display_order']) ? (int)$data['display_order'] : 0,
        'is_shared'     => !empty($data['is_shared']),
    ];
```

## 🔴 Who may write: two checks, both from the screens

**1. Companies.** Departments and teams have no `tenant_id`: one list for the whole install. A key for one client must not rename the department every other client files tickets in, so their writes need a key scoped to all companies - the rule `companies.php` already uses:

```php
function apiOrgRequireAllCompanies(array $apiKey, string $what): int
{
    if ($apiKey['company_scope'] !== null) {
        apiError(403, 'forbidden', "Changing $what needs a key scoped to all companies: they belong to the whole install, not one company.");
    }
    if (empty($apiKey['analyst_id'])) {
        apiError(403, 'forbidden', "Changing $what needs a key that acts as an analyst.");
    }
    return (int)$apiKey['analyst_id'];
}
```

Locations are one company's own (`asset_locations.tenant_id`; the Default company owns the `NULL` rows), so a key works only in its companies. An unknown id and another company's location give the **same 404**, so ids cannot be probed:

```php
function apiLocationVisible(PDO $conn, array $apiKey, int $id): ?array
{
    $shared = assetLocationsSharedReady($conn);
    $st = $conn->prepare("SELECT id, name, parent_id, display_order, tenant_id" . ($shared ? ", is_shared" : ", 0 AS is_shared")
        . " FROM asset_locations WHERE id = ?");
    $st->execute([$id]);
    $row = $st->fetch(PDO::FETCH_ASSOC);
    if (!$row) return null;
    if ((int)$row['is_shared'] === 1) return $row;   // every company's
    $owner = $row['tenant_id'] === null ? getDefaultTenantId($conn) : (int)$row['tenant_id'];
    return apiKeyCanAccessTenant($conn, $apiKey, $owner) ? $row : null;
}
```

The service then needs to know *which company the caller acts for*. The screen passes its active company; REST passes `company_id` on create (else `apiKeyDefaultTenantId()`), and on change the company that owns the row:

```php
    // Act as the company that owns it (a shared one: the Default company, whose view
    // includes every shared location - the service then asks for the all-companies right).
    $company = ($row['tenant_id'] === null) ? getDefaultTenantId($conn) : (int)$row['tenant_id'];
```

Sharing needs `apiLocationsCanShare()`: a key for all companies **and** an analyst with `analystHasAllTenantAccess()` - the screen's rule, plus the key.

**2. The analyst.** A key acts as an analyst and may do only what that analyst may do on the screen: departments need `Cap::TICKETS_DEPARTMENTS` (`analystHasCapability()`, which is always true for an administrator); teams need `analystIsAdmin()` (System → Teams is admin-only, issue #34); locations need an administrator, or Assets plus `Cap::ASSETS_LOCATIONS` (#311).

### What a team grants stays out

`TeamsService` holds only a team's name, description, order and active flag. Module access, company access, the sign-in method and members **hand out access**; they stay on System → Teams (`save_team.php` keeps that code after its call to the service) and the analyst access API. A REST key that can create teams can therefore not use one to give anyone anything.

`applySignIn()` is separate from `save()` on purpose: `save_team.php` changes the team's sign-in method *after* saving the fields and must apply the "Follow team" members once, at the end. The REST routes call it straight after `save()`.

## Behaviour that changed on the screens (deliberately small)

| Screen | Before | Now |
|---|---|---|
| Departments - a name already used | A raw database error (the unique key) | *"A department with that name already exists."* |
| Departments - an unknown team id in the team list | A raw foreign-key error | *"No team with id N."*, list unchanged |
| Teams - a new or changed name that is another team's | Allowed: two teams with one name | *"A team with that name already exists."* Only when the name is set or changed, so an install that already has two keeps editing them |
| Locations, departments - a name over 100 characters | A database error in strict mode | A plain sentence |

Everything else - every message, the GH #218 guard, confidential departments, the default team, shared locations, the cycle check - is the same code moved, and `tests/api-org-data.php` drives the screen endpoints to prove their answers.

## Re-runnable migrations

A migration that fails halfway must be safe to run again. Two things make it so: a taken name answers **409 `duplicate` with `error.details.existing_id`**, so a script can carry on with the record it made last time; and the lists find by name - `GET /departments?name=`, `GET /teams?name=`, `GET /asset-locations?name=&parent_id=` (two sites can share a name under different parents, so locations are matched by name *and* parent).

## Tests

`tests/api-org-data.php` (64 checks, over real HTTP, a ZZ second company so the install is multi-company): every refusal beside a positive control - a key for one company refused on departments and teams, a non-manager refused, a taken name 409 with its id, an unknown team 422 with the list unchanged; locations made in the key's company or `company_id`, another company's location 404 and unchangeable, another company's location refused as a parent, a move into its own subtree 422, `company_id` on PATCH 422; shared locations made only by an all-companies key, seen and built under by company B, not changeable by it, unsharing with a shared child 409; and the three screen endpoints saving and refusing with their old sentences. `tests/locations-system.php` (23) still passes unchanged.

## Design decisions (25 Dec 2026)

| Decision | Options | Chosen, and why | Who |
|---|---|---|---|
| Is the API multi-company? | Everything per company / follow the data | **Follow the data**: departments and teams are install-wide, so their writes need an all-companies key; locations are per company and fully scoped | Ed asked; agreed |
| Where the rules live | Copy into the REST adapter / move into services | **Services**, so the screen and the API cannot drift | House rule ([Service layer](Service-Layer-Architecture)) |
| Team access grants on REST | Include / leave out | **Leave out**: they hand out access; the analyst access API and System → Teams already own them | Me, following the RBAC rules |
| Team members on REST | Include / later | **Later**, for the same reason; members can also come from SSO group mapping | Me |
| Upsert routes | `POST .../upsert` like companies / 409 with `existing_id` + `?name=` | **409 + `?name=`**: names are the natural key here, and a 409 that names the existing record is enough to re-run | Me |
| Duplicate team names | Keep allowing / refuse new ones | **Refuse new or renamed duplicates** only - existing pairs still edit freely | Me |

Related: [REST API: Departments, teams and locations](REST-API-Organisation) · [Locations](Locations-Developer-Guide) · [Shared asset locations](Shared-Asset-Locations-Developer-Guide) · [Team sign-in method](Team-Sign-In-Method-Developer-Guide) · [Confidential tickets](Confidential-Tickets-Developer-Guide) · [Admin access control](Admin-Access-Control)
