# Access services - Developer Guide

> How [access services](Access-Services) work inside (GH #505, stage 1 - 5.19.0). The design and its decisions: [Access-Services-Design](Access-Services-Design).

## The files

| File | What it does |
|---|---|
| `includes/services/access_services.php` | `AccessServicesService` - the rules, once: services and their groups, grant / remove, running each change, settling a grant's state, retry / done / cancel, the task hook, the directory comparison, telling people about failures |
| `includes/access_ldap.php` *(stage 2)* | Active Directory: `ldapImportGroups()` (the group import), `accessLdapChange()` (add / remove one person), `accessLdapColumnsReady()` |
| `api/system/save_ldap_access.php` *(stage 2)* | The LDAP connection's **Groups & access** tab - its own save, so the connection's save (which rebuilds every column) never needs to know |
| `includes/access_entra.php` | Graph writes: the write app's config, `accessEntraChange()` (add / remove one person), `accessEntraWriteTest()` (reads the token's `roles`) |
| `api/forms/access_services.php` | The screen's endpoint - it stayed here when the screen moved: `options` (the form designer's list - Access **or** Forms module), `list`, `people`, `members`, and the POST actions, which need the **Access** module and `Cap::ACCESS_SERVICES` |
| `access/index.php`, `access/help.php`, `access/includes/header.php`, `access/settings/manifest.php`, `assets/css/access.css` *(Access module)* | The module's page (the services list, moved from Forms -> Settings), its help, header and the manifest that owns `Cap::ACCESS_SERVICES` |
| `access/service.php`, `access/includes/service_editor.php`, `access/includes/service_modals.php` *(Access module)* | One service on its own page - facts at the top, tabs **Members** (search + state filter), **Changes**, **Who had it before** and **Details** (the editor, on the page; `?new=1` is the New page) - replacing the members window and the editor dialog. Only *Remove somebody* is still a dialog. `access/?service=ID` and the old Forms tab forward here; `entityLinkPath('access_service')` points here. The editor and remove dialogs are shared by both pages |
| `includes/access_module.php` *(Access module)* | `accessModuleUpgrade()` - the one-time move of permissions, run by Database Verification |
| `database/demo-data/access.json` *(Access module)* | System -> Demo data -> Access; every group *By hand* |
| `tests/access-module-move.php` *(Access module)* | 23 checks: permissions, the upgrade (with controls), the data through the endpoint, the gates, the old address |
| `api/system/test_entra_write.php` | Test on the Directory writes tab - admin only, changes nothing |
| `assets/js/forms-access-services.js`, `assets/css/forms-access-services.css` | The services screen (on Access -> Services since the Access module; the endpoint path comes from `window.ACCESS_SERVICES_API`), the editor, the Members and Remove windows. Classes are `asv-*` - the approval-step editor on the same page already owns `as-*` |
| `forms/help/access-services.php` | The in-app help topic |
| `tests/access-portal.php` *(stage 3)* | 19 checks over the portal endpoint as a member, the owner and the owner's manager |
| `tests/access-services-stage2.php` *(stage 2)* | 19 checks: the AD refusals, validation, the Workflow round trip over REST, the trigger |
| `tests/access-services.php` | 50 checks, service layer and end to end (submit -> owner approves on the portal -> grant) |

Touched: `includes/services/forms.php` (save, `createVersion`, submit), `includes/catalogue_approvals.php` (grant after an approval), `includes/catalogue_approval_steps.php` + `catalogue_approval_people.php` (the `svc_owner` step), `includes/entra_sync.php` (group flags, the comparison), `includes/services/tasks.php` (the task hook), `includes/watchtower_queries.php` + `watchtower/index.php`, `system/sso/entra.php` + `api/system/save_entra_sync.php` (Directory writes tab), `includes/services/notifications.php` + `includes/entity_links.php` (the bell).

## The tables

```sql
access_services        -- id, tenant_id (NOT NULL: one company's), name, description,
                       -- owner_user_id | owner_group_id, deputy_user_id,
                       -- removal_mode none|owner|form, removal_form_id, min_members,
                       -- owner_change_mode immediate|manager   (read by stage 3)
                       -- grant_without_approval: an item with NO approval gives it at once (default 0)
access_service_groups  -- service_id, directory_group_id (NULL only for a by-hand label),
                       -- method entra|manual (ldap|workflow in stage 2), label, manual_team_id
access_grants          -- one row per person per SPELL of access; removed rows are history
                       -- state adding|active|removing|removed|failed
                       -- source request|analyst|owner|directory, submission_id, *_by_*, removal_source,
                       -- removed_reason, expires_at (empty until time-limited access)
access_changes         -- the work queue AND the log: one row per group per add/remove
                       -- state pending|waiting|done|failed|cancelled, method, task_id, attempts,
                       -- http_status, server_response (the directory's own words), message
```

New columns: `forms.access_service_id` (the item gives it), `form_submissions.access_service_id` (snapshot at submit, like the price), `directory_groups.on_prem_synced` / `role_assignable`, `auth_providers.graph_write_enabled` / `graph_write_client_id` / `graph_write_client_secret`.

> 🔴 **TRAP: `forms.access_service_id` must be carried by `createVersion()`** - `AccessServicesService::copyForForm()` is called beside `catalogueRoutingCopy()`. Left out, pressing Save on the item would quietly stop it giving access. `tests/access-services.php` checks it.

Every reader is guarded for an install that has not run Database Verification: `ready()`, `formsReady()`, `groupFlagsReady()`, `accessEntraWriteColumnsReadyLight()`. Proven by dropping the tables and columns in a test database and loading every touched screen.

## A grant, end to end

```php
// includes/catalogue_approvals.php - catalogueAfterDecision(), AFTER the commit
if ($decision === 'approved') {
    require_once __DIR__ . '/services/access_services.php';
    AccessServicesService::afterApproval($conn, $sub);   // never throws
}
```

`grant()` writes the grant (`adding`) and one `pending` change per group **in a transaction**, commits, then runs each change with `runChange()` **outside** it - a slow or failing directory can never undo the decision. `runChange()` never throws: anything that goes wrong becomes a `failed` change with a message.

```php
// runChange(), by the group's method
'entra'  -> accessEntraChange($conn, $directoryGroupRow, $userId, 'add'|'remove')
            // ok -> mirrorMembership(): directory_group_members updated now, not at the next import
'manual' -> startTask(): TasksService::saveTask() as a system actor, assigned to the group's team;
            // the change goes to 'waiting' with task_id
```

`settleGrant()` works out the grant's state from its latest action's changes: all `done` -> `active` / `removed`; any `failed` -> `failed`; else `adding` / `removing`. A re-grant of a failed or half-removed spell reuses the row (its old changes are `cancelled`), so there is only ever one live grant per person per service.

### The task hook

`TasksService::completedDispatch()` (every open -> closed move, by save, drag or API) calls `AccessServicesService::taskStatusChanged()`. Closed in **the status one-click Complete uses** (`completeStatusId()` - "Done") = the change was made; closed in any other closed status ("Cancelled") = a **failed** change, never left waiting.

### Entra

```php
// includes/access_entra.php
POST   /groups/{gid}/members/$ref   {"@odata.id": ".../directoryObjects/{oid}"}
DELETE /groups/{gid}/members/{oid}/$ref
```

- 🔴 **The object id is `user_sso_identities.source_ref` for the group's provider - never `subject`** (the [identity trap](Entra-Directory-Sync-Developer-Guide#-identity)). A person with no `source_ref` fails with "has not been imported from the connection".
- Refused before any call: writes off, no write app, a synced group, a role-assignable group.
- "Already a member" (400) and "not a member" (404 that does not name the group) are success. A 404 naming the group means the group has gone - a failure.
- 429 / 5xx retried with Retry-After, as `entraGet()` does.
- `graph_write_*` is a separate app on purpose; `save_entra_sync.php` refuses the sign-in or import client id there.

### Active Directory (stage 2)

@bigtrodat's on-premises groups are all synced to Entra, and Entra refuses to change a synced group (`on_prem_synced`), so they are changed where they live:

```php
// includes/access_ldap.php - accessLdapChange()
$ok = $action === 'add' ? @ldap_mod_add($ds, $groupDn, ['member' => [$userDn]]) : @ldap_mod_del($ds, $groupDn, ['member' => [$userDn]]);
...
if ($action === 'add' && $errno === LDAP_RESULT_VALUE_EXISTS) return ['ok' => true, ..., 'message' => 'Already a member.'];
if ($action === 'remove' && $errno === LDAP_RESULT_NO_SUCH_ATTRIBUTE) return ['ok' => true, ..., 'message' => 'Already not a member.'];
```

- **Where a write goes:** the group's DN, kept in `directory_groups.ldap_dn` by the import (`external_id` is the stringified `objectGUID`, stable across renames; the DN is refreshed every run). The person's DN is `user_sso_identities.source_ref` for the same connection - the people import already keeps it.
- **Refused before connecting:** writes off (`ldap_write_enabled`), an unencrypted connection (anything but `ldaps` / `starttls`), a group with no DN yet, a person the connection never imported.
- **The account:** `ldap_write_bind_dn` / `ldap_write_bind_password` (encrypted) when set, else the service account. Result 50 (insufficient access) says to delegate *Write Members*; 32 (no such object) says the group moved and to import again.
- **The import** runs at the end of a live people import when `ldap_import_groups` is on (`directorySyncRun()`), searching the group base DN (else the base DN) with `ldap_import_group_filter` (default `(objectClass=group)`). Big groups come in ranges (`member;range=0-1499`), so `accessLdapAllValues()` keeps asking until the range ends in `*`. Members are matched by DN, case-insensitive; groups not found are switched off, never deleted (a service may name one). A failure there is said in the run's message and never fails the people import. Then `reconcileProvider()`, exactly as after Entra.

> ⚠️ **TRAP:** the import's own filter is **not** `ldap_group_filter` - that one is the sign-in membership test and contains `%s` (the user's DN).

### Workflow (stage 2)

For any system FreeITSM has no connection to. `startWorkflow()` checks an active workflow listens on `access.change_approved` **first** (none = a failed change saying so, never one waiting for ever), sets the change **waiting**, then fires the event with `access_change` (id, action, service, group, `request_id`, `report_to`), `person` (id, email, username, name, `employee_id`, `directory_ids` per connection) and `access_service` - the record a company-scoped workflow is matched by (`workflowEventRecordTables()`).

> ⚠️ **TRAP:** *waiting* is written **before** the dispatch: a workflow can call the REST API inside the same request, and its report must find the change waiting.

The other system reports with `POST /access-changes/{id}/result` (`{"result": "done" | "failed", "message": "..."}`, permission `access_changes.update`) -> `AccessServicesService::reportResult()`: done finishes the change (and mirrors the group, as *By hand* does), failed records the reason and tells people (`tellFailure()`); then `settleGrant()`. Only a `workflow` change that is waiting (or failed, to correct it) takes a report - 409 otherwise.

### The portal (stage 3)

`includes/services/access_portal.php` (`AccessPortal`), behind `api/self-service/access.php` and the pages `self-service/my-access.php` and `services-i-own.php`. Everything is decided from the session's person: their own grants, the services they own, the requests waiting for them - never by an id they were not given.

- **Who owns:** `ownedServiceIds()` - `owner_user_id`, `deputy_user_id`, or an unexpired member of the owning people group (`knowledge_user_group_members`, as `catalogueOwnerPeople()` reads it).
- **A decision waiting** is a row in `access_requests` (`waits_for` = `owner` or `manager`, `approver_user_id` for the manager). Approved, `apply()` calls stage 1's `grant()` / `remove()` - so directory changes, records and failures are identical to an approved catalogue request.
- **Giving it up** (`askRemove()`): `removal_mode` `none` -> `remove()` at once unless `belowMinimum()`; `owner` -> a request; `form` -> `{form_id}` and the page opens `catalogue.php?id=`.
- **The owner's change** (`ownerChange()`): `owner_change_mode` `immediate` -> at once; `manager` -> a request for the owner's `users.manager_id`, refused with `no_manager` when there is none (never a request waiting for nobody). An owner never decides their own request.

```php
    private static function belowMinimum(PDO $conn, array $svc): bool
    {
        $min = (int)($svc['min_members'] ?? 0);
        if ($min <= 0) return false;
        $s = $conn->prepare("SELECT COUNT(*) FROM access_grants WHERE service_id = ? AND state IN ('active', 'adding')");
        $s->execute([(int)$svc['id']]);
        return ((int)$s->fetchColumn() - 1) < $min;
    }
```

The nav caps `has_access` and `owns_service` (`self-service/includes/header.php`) show the tabs; each page asks again before the header (a hidden tab is not a permission). The service editor gained *Giving it up*, *Keep at least* and *When the owner adds or removes someone* - stored and validated since stage 1.

## The owner step (`svc_owner`)

A third people-kind beside `manager` and `cc_owner`. `catalogueStepPeople()` reads the service from the **request's snapshot** (`form_submissions.access_service_id`) and hands owner / group / deputy to `catalogueOwnerPeople()` - the cost-centre owner rules, now shared: never the requester, the people group's current members, the deputy as an equal or only as cover. No service -> reason `no_service` -> the step's fallback, as for any step that finds nobody. The portal list adds `step_service` so the card says "as the owner of {service}".

## After an import

`entraSyncRun()` (live runs only) calls `AccessServicesService::reconcileProvider()` after the groups. For each service following an active imported group:

- people in **every** followed group with no live grant -> a grant with `source = 'directory'`, `active`;
- an `active` grant whose person is not in every followed group -> `removed`, `removal_source = 'directory'`.

Grants still `adding` / `removing` are left alone - the import may predate the change. A retired service records no newcomers. FreeITSM never removes anybody from a group because a comparison said so.

## Failures are never silent

`finishChange()` with `failed` calls `tellFailure()`: the bell type `access.change_failed` (entity `access_service`, opening `access/?service=ID` - `entityLinkPath()`) to every analyst holding `Cap::ACCESS_SERVICES` and to the analyst who triggered it. `failedRecently()` feeds Watchtower's Workflows card (`access_failed`, red).

## The Access module (Access-Module-Design, stage 1)

Access services moved from Forms -> Settings into their own module, **Access** ([design](Access-Module-Design)). The data did not move: the same five tables, `AccessServicesService` and endpoint. What moved is the screen (`access/index.php`, the tab's markup unchanged) and the permission.

### The permission

`Cap::ACCESS_SERVICES` (`access.services`) replaced `forms.access_services`. It is declared by `access/settings/manifest.php`, so `capRegistry()` puts it under the Access module and the Access umbrella (`access.manage`) covers it - no longer the Forms umbrella. Two layers keep everyone's access:

**1. An alias** (`capAliases()`, `includes/capabilities.php`) - a role still holding the old key keeps the power from the moment the code is updated:

```php
        // Access services moved from Forms to the Access module (Access-Module-Design). The
        // alias keeps a role's old grant working from the moment the code is updated - before
        // Database Verification rewrites it (accessModuleUpgrade()).
        'forms.access_services' => 'access.services',
```

**2. A one-time upgrade** (`accessModuleUpgrade()`, `includes/access_module.php`, run by Database Verification behind the marker setting `access_module_upgraded`). The alias cannot reach the Forms **umbrella**, which used to cover access services - so the umbrella's roles are given the new key, and the old key is rewritten:

```php
        // 1. Roles: the old key becomes the new one; the Forms umbrella also gets it.
        $ins = $conn->exec(
            "INSERT IGNORE INTO rbac_role_capabilities (role_id, capability_key, is_demo)
             SELECT role_id, 'access.services', MAX(is_demo)
               FROM rbac_role_capabilities
              WHERE capability_key IN ('forms.access_services', 'forms.manage')
              GROUP BY role_id"
        );
        $conn->exec("DELETE FROM rbac_role_capabilities WHERE capability_key = 'forms.access_services'");
```

It then adds `access` beside `forms` in `analyst_modules` / `team_modules`, at the same access level, for restricted analysts and teams who hold the permission - and nobody else. TRAP: guarded by the marker, never by "is an old key left?", so an administrator who later takes Access away is never overruled.

### The endpoint and the old address

```php
// The form designer's "Give access to" list (action=options) is read from Forms; managing
// services is the Access module's (Access-Module-Design) - gated again below.
requireAnyModuleAccessJson(['access', 'forms']);
```

`forms/settings/index.php` forwards the old tab before its own module check, so someone with Access but not Forms is forwarded, not refused:

```php
// Access services moved to their own module (Access-Module-Design): bookmarks, help
// links and bell notifications that still point here are sent on, ?service= and all.
// TRAP: before requireModuleAccess('forms') - someone with Access but not Forms must
// still be forwarded, not refused.
if (($_GET['tab'] ?? '') === 'access_services') {
    $svc = (int)($_GET['service'] ?? 0);
    header('Location: ../../access/' . ($svc > 0 ? '?service=' . $svc : ''));
    exit;
}
```

### One script, two pages

`assets/js/forms-access-services.js` drives both. The page sets `window.ACCESS_ROOT` (the app root from the page) and, on a service's page, `window.ACCESS_SERVICE_ID`; `SERVICE_PAGE` (and `NEW_PAGE` for `?new=1`) then switches `load()` to `renderServiceHead()` and `refreshMembers()` to `paintServicePanes()`, which redraws the three tabs from the last GET (the search and filter never ask the server again). TRAP: links to other modules are built from `ROOT` - the screen was written two folders deep in Forms, and its catalogue item, request and task links pointed nowhere once it moved.

### Demo data

`database/demo-data/access.json` (in `DEMO_MODULES`): four services, 13 members, a removed member, a failed change and a waiting request. It declares the Core people and teams it uses as `_skip_insert` match rows, like every module file. TRAP: every group is `manual` (By hand) so an import can never change a real directory. All five tables have `is_demo`.

## Stage 2 and 3 hooks

- **LDAP / Workflow:** built in stage 2 (above).
- **Portal pages:** built in stage 3 (above).

## See also

- [Access services](Access-Services) - the user page
- [Catalogue approval steps - Developer Guide](Catalogue-Approval-Steps-Developer-Guide)
- [Catalogue portal approvals - Developer Guide](Catalogue-Portal-Approvals-Developer-Guide)
- [Entra directory sync - Developer Guide](Entra-Directory-Sync-Developer-Guide)
