# Access services - Developer Guide

> How [access services](Access-Services) work inside (GH #505, stage 1 - 5.19.0). The design and its decisions: [Access-Services-Design](Access-Services-Design).

## The files

| File | What it does |
|---|---|
| `includes/services/access_services.php` | `AccessServicesService` - the rules, once: services and their groups, grant / remove, running each change, settling a grant's state, retry / done / cancel, the task hook, the directory comparison, telling people about failures |
| `includes/access_ldap.php` *(stage 2)* | Active Directory: `ldapImportGroups()` (the group import), `accessLdapChange()` (add / remove one person), `accessLdapColumnsReady()` |
| `api/system/save_ldap_access.php` *(stage 2)* | The LDAP connection's **Groups & access** tab - its own save, so the connection's save (which rebuilds every column) never needs to know |
| `includes/access_entra.php` | Graph writes: the write app's config, `accessEntraChange()` (add / remove one person), `accessEntraWriteTest()` (reads the token's `roles`) |
| `api/forms/access_services.php` | The screen's endpoint: `options` (any Forms user - the editor's list), `list`, `people`, `members`, and the POST actions. Everything but `options` needs `Cap::FORMS_ACCESS_SERVICES` |
| `api/system/test_entra_write.php` | Test on the Directory writes tab - admin only, changes nothing |
| `assets/js/forms-access-services.js`, `assets/css/forms-access-services.css` | The tab, the editor, the Members and Remove windows. Classes are `asv-*` - the approval-step editor on the same page already owns `as-*` |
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

`finishChange()` with `failed` calls `tellFailure()`: the bell type `access.change_failed` (entity `access_service`, opening `forms/settings/?tab=access_services&service=ID`) to every analyst holding `Cap::FORMS_ACCESS_SERVICES` and to the analyst who triggered it. `failedRecently()` feeds Watchtower's Workflows card (`access_failed`, red).

## Stage 2 and 3 hooks

- **LDAP / Workflow:** built in stage 2 (above).
- **Portal pages:** built in stage 3 (above).

## See also

- [Access services](Access-Services) - the user page
- [Catalogue approval steps - Developer Guide](Catalogue-Approval-Steps-Developer-Guide)
- [Catalogue portal approvals - Developer Guide](Catalogue-Portal-Approvals-Developer-Guide)
- [Entra directory sync - Developer Guide](Entra-Directory-Sync-Developer-Guide)
