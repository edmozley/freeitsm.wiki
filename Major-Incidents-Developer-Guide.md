# 🚨 Major incidents - Developer Guide

How the [Major incidents](Major-Incidents) module is built: a major incident is a record **on top of a ticket**, run through one service, and **never more visible than its ticket**. Stage 1 shipped as a preview in 7.7.0; the New-Module-Checklist rows were added on 25 Dec 2026. Design and decisions: [Major-Incidents-Design](Major-Incidents-Design). REST: [REST API: Major incidents](REST-API-Major-Incidents).

## 1. Files

| File | What it is |
|---|---|
| `includes/services/major_incidents.php` | `MajorIncidentsService` - every read and write: declare, roles, details, updates, close, get, lists, dashboard, Watchtower, notices |
| `api/major-incidents/incidents.php`, `settings.php` | The screens' endpoints - thin, through the service |
| `major-incidents/{index,dashboard,view,help}.php`, `settings/{index,manifest}.php` | The pages (house layout copied from Purchase orders) |
| `assets/js/major-incidents.js`, `major-incidents-settings.js`, `major-incident-ticket.js` | List / dashboard / record page; settings; the ticket banner and Declare button (loaded by `tickets/index.php`) |
| `assets/css/major-incidents.css`, `--mi-*` tokens in `assets/css/theme.css` | Styles; the module's own light and dark accent set |
| `api/v1/resources/major_incidents.php` | REST API v1 |
| `includes/mcp/tools.php` (`search_major_incidents`, `get_major_incident`) | AI tools for MCP and Talk |
| `includes/report_packs/blocks_major_incidents.php` | Report Pack blocks |
| `includes/feature_bingo/cards/major-incidents.php` | Feature Bingo |
| `database/demo-data/major-incidents.json` | Demo pack (needs Core + Tickets) |
| `lang/*/major-incidents.php` | Strings, 22 locales |

## 2. Tables

| Table | Holds |
|---|---|
| `major_incidents` | One per declaration: `ticket_id`, `status` (`active` / `resolved` / `stood_down`), `summary`, `bridge_url`, declared / ended by and when, `stood_down_reason` |
| `major_incident_criteria` | The criteria list (Settings) |
| `major_incident_criteria_met` | The criteria ticked when declaring - **the name is copied**, so retiring or renaming a criterion never rewrites history |
| `major_incident_roles` | The roles list; `is_manager` (exactly one, cannot be removed), `is_required` |
| `major_incident_role_holders` | Who holds which role on which major incident |
| `major_incident_events` | The timeline |

Every table has `is_demo` (Ed: demo data uses `is_demo` columns in new tables).

## 3. The one rule: as visible as its ticket

There is no separate permission to *see* a major incident. Every read goes through the ticket's own access check, so company and department scope come for free and can never drift:

```php
/** The major incident row, if this analyst may see its ticket; not found otherwise. */
private static function loadForActor(PDO $conn, ActorContext $ctx, int $id): array
{
    $st = $conn->prepare("SELECT * FROM major_incidents WHERE id = ?");
    $st->execute([$id]);
    $mi = $st->fetch(PDO::FETCH_ASSOC);
    if (!$mi) throw new ServiceError('not_found', 'not_found', 'Major incident not found.');
    if ($ctx->actorId > 0 && !analystCanAccessTicket($conn, $ctx->actorId, (int)$mi['ticket_id'])) {
        throw new ServiceError('not_found', 'not_found', 'Major incident not found.');
    }
    return $mi;
}
```

Lists use `ticketScopeFilter($conn, $analystId, 't')` on the joined ticket. The places outside the service that need a yes/no use the public `canSee()`:

```php
public static function canSee(PDO $conn, int $analystId, int $id): bool
{
    if ($id <= 0 || !self::ready($conn)) return false;
    $st = $conn->prepare("SELECT ticket_id FROM major_incidents WHERE id = ?");
    $st->execute([$id]);
    $t = $st->fetchColumn();
    return $t !== false && analystCanAccessTicket($conn, $analystId, (int)$t);
}
```

`canSee()` is what gates the recently-viewed trail, the hover preview (`recordPreviewMajorIncident()` in `includes/record_preview.php`) and `entityVisit()` on `view.php`. A missing major incident and an unseen one give the same answer.

**Who may change one:** `canDeclare()` (the `Cap::MAJOR_INCIDENTS_DECLARE` capability) or `canRun()` - that, or holding the manager role on this one. Anyone who can see it may add a timeline update.

## 4. Search, the palette, links, person and asset pages

- **Global Search / command palette** (`api/system/global_search.php`) calls `listFor($conn, $analystId, ['q' => $q], $perType)`, type `major_incident`, group and icon in `assets/js/command-palette.js`. `listFor()` recognises a reference:

```php
// "MI-0007", "mi7" or "7" finds the major incident by its own reference too.
$refId = preg_match('/^(?:mi-?)?0*(\d{1,9})$/i', $q, $rm) ? (int)$rm[1] : 0;
```

- **Linked records / addresses:** `entityLink('major_incident', $id)` -> `major-incidents/view.php?id=`, and `major_incident` is in `entityLinkTypes()`.
- **Person and asset pages** read `involving()` - the count and the rows from the same conditions, so they always agree; rows come back through `listFor(['ids' => ...])` so they are shaped once:

```php
if ($kind === 'person') {
    $cond = 't.user_id = ?';
} elseif ($kind === 'asset') {
    $cond = 'EXISTS (SELECT 1 FROM ticket_assets ta WHERE ta.ticket_id = t.id AND ta.asset_id = ?)';
}
```

  The person page shows a card (`peopleMajorIncidents()` / `pplSectionMajorIncidents()`); the asset page's Tickets tab gets `major_incident` on each ticket row from `api/assets/get_asset_tickets.php` and draws a pill (`.asset-ticket-mi`, `.is-active` solid in the module accent).

## 5. Notifications

Two types in `NotificationsService`: `major_incident.role` (given a role - the manager at declare too, but not when the role was already yours) and `major_incident.ended` (resolved or stood down, to every role holder). One helper; never the actor, and a notice never undoes the change:

```php
foreach (array_unique(array_map('intval', $analystIds)) as $to) {
    if ($to <= 0 || $to === $ctx->actorId || !NotificationsService::typeEnabled($conn, $to, $type)) continue;
    NotificationsService::notify($conn, ['analyst_id' => $to, 'event_type' => $type, 'entity_type' => 'major_incident',
        'entity_id' => $miId, 'entity_ref' => $ref, 'title' => mb_substr($title, 0, 250),
        'body' => $body, 'actor_id' => $ctx->actorId ?: null, 'actor_name' => $ctx->actorName ?: null]);
}
```

> **TRAP (tests):** an unread notice about the same record within the coalesce window is **updated**, not added - so "given a role" followed seconds later by "ended" leaves ONE row whose `event_type` is `major_incident.ended`. `tests/major-incidents.php` reads the role notice before Resolve for that reason.

## 6. Workflows

Three triggers in `workflow/includes/engine.php`: `major_incident.declared`, `.resolved`, `.stood_down`, with `major_incident.*` fields (reference, status, summary, bridge_url, manager...). The service calls `self::dispatch()` after the change and its ticket note.

> **TRAP:** the workflow engine writes through its **own** connection, so the tests that declare cannot run in a transaction - they make ZZ rows and delete them in `finally`.

## 7. Watchtower

`MajorIncidentsService::watchtowerSummary()` - live now, live with a required (or the manager) role nobody holds, ended in 30 days - read in `includes/watchtower_queries.php`, drawn by `renderMajorIncidents()` in `watchtower/index.php` and mirrored for the browser extension by `wtExtMajorIncidents()`. The card is in the "never narrows to a person or team" list in `includes/watchtower_settings.php`: a live major incident is everybody's.

```php
AND EXISTS (SELECT 1 FROM major_incident_roles r
             WHERE r.is_active = 1 AND (r.is_required = 1 OR r.is_manager = 1)
               AND NOT EXISTS (SELECT 1 FROM major_incident_role_holders h
                                WHERE h.major_incident_id = m.id AND h.role_id = r.id))
```

## 8. Report Packs

`blocks_major_incidents.php`: `mi.kpis`, `mi.trend`, `mi.list`, area `major_incidents` (in `AREAS` in `assets/js/report-packs/designer.js` - a block in an unlisted area never shows). Counted one way: by the **ticket's** company and the reader's departments:

```php
function rpMiScope(PDO $conn, int $analystId, $tenant): array
{
    [$tSql, $tP] = rpTenantClause($conn, $analystId, $tenant, 't.tenant_id');
    require_once __DIR__ . '/../ticket_department_scope.php';
    [$dSql, $dP] = ticketDepartmentScopeSql($conn, $analystId, 't');
    return [' AND t.deleted_datetime IS NULL' . $tSql . $dSql, array_merge($tP, $dP)];
}
```

Time to resolve averages only those **resolved** in the period - a stood-down one was not a real major incident.

## 9. AI tools (MCP and Talk)

`search_major_incidents` and `get_major_incident` read the tables directly through `mcpTicketScopeSql()` (the key's companies and the analyst's departments) and follow the ticket AI rules. Under the block policy a confidential ticket's subject is masked by `ticketAiSubjectSql()`, and the major incident's own summary, meeting link and timeline - written *about* that ticket - stay home too:

```php
$conf = ticketAiExclusionSql($conn, 't') !== '';   // the block policy is on and the column exists
$summary = $conf ? "CASE WHEN t.sensitivity = 'confidential' THEN NULL ELSE m.summary END" : 'm.summary';
```

A word search never matches the hidden parts of a confidential one (a match alone would tell the AI the words are there), and the timeline is fenced with `aiUntrustedWrap(..., 'major incident')` because updates are often pasted from outside.

## 10. REST API

`api/v1/resources/major_incidents.php`, permission group `major_incidents` (read / create / update). Every route is gated FIRST by the key's view of the ticket - a 404, never a 403, so ids cannot be probed - and then every write goes through the service (Declare permission or manager, required roles, http(s) links, one live per ticket = `409 already_major`):

```php
function apiMajorIncidentGate(PDO $conn, array $apiKey, int $id): int {
    $st = $conn->prepare("SELECT ticket_id FROM major_incidents WHERE id = ?");
    $st->execute([$id]);
    $t = $st->fetchColumn();
    if ($t === false || !apiKeyCanAccessTicket($conn, $apiKey, (int)$t)) {
        apiError(404, 'not_found', 'Major incident not found.');
    }
    return (int)$t;
}
```

Routes in `api/v1/lib/routes.php`, the section in `spec.json`, schemas `MajorIncident` / `MajorIncidentRole` / `MajorIncidentCriterion` in `openapi_schemas.php`; `php api/v1/lib/openapi_check.php` passes. Endpoint reference: [REST API: Major incidents](REST-API-Major-Incidents).

## 11. Dark mode: the module's own accent

`includes/module_accent.php` points a module's `--accent` at its own hand-tuned set only if the module is in `MODULE_ACCENT_PREFIX`. Major incidents (`mi`) and Logistics (`lgx`) were missing, so their pages used the header colour as the accent - too dark to read as text in dark mode. Fixed 25 Dec 2026; `tests/module-accent.php` now fails if any `--<x>-accent` set in `theme.css` is unmapped.

## 12. Tests

| Test | Checks |
|---|---|
| `tests/major-incidents.php` | 74 - declare, roles, resolve / stand down, visibility, search, preview, links, person / asset, Watchtower, notifications, the endpoints and pages over HTTP |
| `tests/major-incidents-ai-tools.php` | 17 - company scope, the confidential block and allow policies, status |
| `tests/report-packs-major-incidents.php` | 14 - the three blocks on fixed March 2001 data, the toolbox |
| `tests/api-major-incidents.php` | 29 - REST over HTTP: read-only key, no-module key, another company's key |

```bash
FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_TEST_URL=http://localhost/freeitsm-prtest php tests/major-incidents.php
```

## 13. Design decisions

On the [design page](Major-Incidents-Design#decisions), dated: a module on top of a ticket; a capability to declare; suggest-only signals; a playbook designer, not a blank process designer; stage 1 shipped as a preview in 7.7.0; the playbook designer kept as stage 5.
