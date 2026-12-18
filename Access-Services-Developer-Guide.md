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
| `includes/services/access_reviews.php` *(access reviews)* | `AccessReviewsService` - the settings and their defaults, who reviews (`reviewerFor()`), starting a review (`start()`, `flagsFor()`), deciding (`decide()`, `keepAll()`, `carryOutRemoval()`), finishing (`settleItem()`), reassigning, the CSV, and the scheduled run with its emails (`runScheduled()`) |
| `api/access/reviews.php`, `api/access/settings.php` *(access reviews)* | Access -> Reviews (`list`, `campaign`, `item`, `csv`, `start`, `reassign`, `review_decide`, `review_keep_all`) and Access -> Settings (GET with the dry-run preview, POST save) - Access module + `Cap::ACCESS_SERVICES` |
| `access/reviews.php`, `access/settings/index.php`, `assets/js/access-reviews.js`, `assets/js/access-settings.js`, `assets/js/access-review-item.js` *(access reviews)* | The two screens, and the one review renderer the module and the portal share (`AccessReviewItem.render(host, data, {api, keepAll, reasonKeep, onChanged})`) |
| `cron/access_reviews.php` *(access reviews)* | The `access_reviews` job - CLI only, daily, `--dry-run` |
| `tests/access-reviews.php` *(access reviews)* | 41 checks - who reviews, starting, the flags, deciding, Keep everyone, finishing, Keep at least, the schedule, the settings, the portal endpoint |
| `includes/report_packs/blocks_access.php` *(stage 3)* | The Report Pack Access blocks |
| `access/leavers.php`, `assets/js/access-leavers.js` *(stage 3)* | Access -> Leavers |
| `tests/access-audit.php`, `tests/access-stage3.php`, `tests/access-stage4.php` | 14, 29 and 32 checks: the audit trail; sensitivity, leavers, Watchtower, Report Packs, MCP; the how-to article, People, limited time, a policy first |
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

## Access for somebody else (after 6.8.0, #572)

Design and decisions: [Access-Request-For-Someone-Else-Design](Access-Request-For-Someone-Else-Design) (@Dr4inder). User side: [Access services - For somebody else](Access-Services#for-somebody-else-after-680-572). Test: `tests/access-request-for-someone.php` (31, incl. 2 over HTTP).

**Two columns, both labels-or-snapshots, the house pattern:**

| Column | Holds | Why that shape |
|---|---|---|
| `forms.access_recipient_question` | the LABEL of a People question, or NULL (= the requester) | a step's cost-centre question is named by label too: field ids change with every form version. Carried to a new version by `copyForForm()` |
| `form_submissions.access_recipient_user_id` | the person chosen, as asked; NULL = the requester | a snapshot, like the service and the price - a later edit of the item never changes who an approval gives to |

`recipientReady()` guards both; before Database Verification nothing is read or written and every request gives to the requester, as before.

**Checked when it is asked for, not after the approvals.** `recipientForRequest()` (called from `FormsService::submitForm()` right after the service is known) finds the answer by label, then refuses somebody who has left or belongs to another company with a `ServiceError` - the same two checks `grant()` makes at the end, moved to the front so a head of department hears at once:

```php
        if ($id <= 0 || $id === $requesterId) return null;
        $svc = self::loadRow($conn, $serviceId);
        ...
        if (!(int)$person['is_active']) throw new ServiceError('validation', 'invalid_field', $name . ' has been deactivated, so cannot be given ' . ($svc['name'] ?? 'this access') . '.');
        if ($svc && self::personCompany($conn, $person['tenant_id'] !== null ? (int)$person['tenant_id'] : null) !== (int)$svc['tenant_id']) {
            throw new ServiceError('validation', 'invalid_field', $name . ' belongs to another company than ' . $svc['name'] . ', so cannot be given it.');
        }
```

**The grant goes to the recipient.** `afterApproval()` reads the recipient from the row when the caller did not pass it:

```php
            // TRAP: read the recipient from the row when the caller did not pass it - a
            // decision hands over the locked form_submissions row, the no-approval path a
            // hand-built array. Falling back to the requester here would give the access
            // to the wrong person, silently.
```

A recipient who has left by the time it is approved is still refused by `grant()` and the service's people are told (decision 1).

**Nobody decides access for themselves - three places, one rule:**

- *People steps* - `catalogueStepPeople()` and `catalogueOwnerPeople()` exclude `access_recipient_user_id` wherever they exclude the requester (the `$active` closures and the owner-group loop).
- *Staff steps* - `catalogueAnalystIsRequester()` now matches an analyst against the requester **or** the recipient (same email rule).
- *Forced* - a named-person step can turn *Exclude the requester* off. For a request with a recipient that tick is overridden where every step is reached:

```php
    $forced = (int)($sub['access_recipient_user_id'] ?? 0) > 0;
    $cols = catalogueStepColumns($step);
    if ($forced) $cols['approval_exclude_requester'] = 1;
```

(`catalogueReachStep()`, also applied to the fallback columns; the single-policy gate in `submitForm()` does the same.)

**"The recipient's manager" is its own kind on the request.** The step JSON keeps `who: manager, manager_of: recipient`, but `catalogueStepColumns()` snapshots `approver_kind = 'manager_rcpt'`. Why not read `manager_of` from the step list? Because the first step is reached in `catalogueStepsPlan()` **before** the step list is stored on the request - the kind has to carry it. `catalogueStepPeople()` reads it as a manager step (`'kind' => 'manager'`, `'of' => 'recipient'`), so every screen that knows manager steps keeps working:

```php
    if ($kind === 'manager' || $kind === 'manager_rcpt') {
        $ofRecipient = $kind === 'manager_rcpt' && $recipient > 0;
        $out['kind'] = 'manager';
        $out['of'] = $ofRecipient ? 'recipient' : 'requester';
```

When that manager is the requester, `$active()` refuses them, `decide` is empty, and the step goes to its fallback or Stuck - @Dr4inder's note, now in the help.

**Told when it is given.** `settleGrant()` calls `tellRecipient()` when a grant turns `active` after an add. It sends `access.given` to the person's **portal** bell only when the request named them and somebody else asked. The type is `portal_only` in `NotificationsService::types()` (a new flag: an analyst's Preferences never offers it), links to `self-service/my-access.php`, and is labelled in `lang/*/common.php` (`notifications.event.access.given`, `notifications.pref.access.given` - `tests/notification-labels.php` checks every language). `AccessPortal::myAccess()` adds `requested_by` / `request_id` for the *requested for you by* line.

**It needs a People question on the portal** - which the staff directory never was. That is [Forms lookup fields - Developer Guide §6b](Forms-Lookup-Fields-Developer-Guide#6b--people-on-the-portal-after-680-330-572).

| File | What changed |
|---|---|
| `includes/services/access_services.php` | `recipientReady()`, `recipientQuestionForForm()`, `recipientForRequest()`, `afterApproval()` to the recipient, `saveForForm()` / `copyForForm()` carry the question, `tellRecipient()` from `settleGrant()` |
| `includes/services/forms.php` | `submitForm()` resolves and snapshots the recipient, forces exclusion on the single gate |
| `includes/catalogue_approval_people.php` | recipient excluded; `manager_rcpt`; routing label *The recipient's manager* |
| `includes/catalogue_approval_steps.php` | `manager_of` kept; `manager_rcpt` kind; exclusion forced in `catalogueReachStep()` |
| `includes/catalogue_approvals.php` | `catalogueAnalystIsRequester()` matches the recipient too |
| `includes/services/notifications.php` | `access.given` (`portal_only`), its portal link and module |
| `includes/services/access_portal.php`, `self-service/my-access.php` | *requested for you by* |
| `forms/edit/index.php`, `api/forms/get_form.php` | the **To** select, filled from the form's People questions |
| `assets/js/forms-approval-steps.js` (v6), `forms/settings/index.php` | the manager step's *Of the person who asks / Of the person the access is for* |

## Access approvers and finer permissions (after 6.8.0, #574, #566)

Design and decisions: [Access-Approvers-And-Permissions-Design](Access-Approvers-And-Permissions-Design). Tests: `tests/access-permissions-split.php` (22) and `tests/access-approvers.php` (25).

### Four narrower permissions (#566)

`Cap::ACCESS_CONFIGURE`, `ACCESS_CONFIGURE_HIGH`, `ACCESS_MEMBERS`, `ACCESS_MEMBERS_HIGH` are **everyday actions** in `access/settings/manifest.php` (deny by default - safe, because they only ever add a power). They are read in **one** place, `accessRights()` in `includes/access_module.php`, never one by one:

```php
    $full = $on && analystHasCapability($conn, $analystId, Cap::ACCESS_SERVICES);
    $cfgHigh = $full || ($on && analystHasCapability($conn, $analystId, Cap::ACCESS_CONFIGURE_HIGH));
    $memHigh = $full || ($on && analystHasCapability($conn, $analystId, Cap::ACCESS_MEMBERS_HIGH));
    $cfg = $cfgHigh || ($on && analystHasCapability($conn, $analystId, Cap::ACCESS_CONFIGURE));
    $mem = $memHigh || ($on && analystHasCapability($conn, $analystId, Cap::ACCESS_MEMBERS));
```

Written out one guard call per grant on purpose: `tests/cap-enum-usage.php` (not in CI - run it) wants every check handed a `Cap::X` directly, and a helper closure failed it. `accessMayConfigure()` / `accessMayChangeMembers()` add the sensitivity rule.

`api/forms/access_services.php` asks per action, on the service **as stored** - and for `save`, on the sensitivity asked for too:

```php
            $sid = (int)($in['id'] ?? 0);
            if ($sid > 0) $needConfigure($sensOf($sid));
            if (array_key_exists('sensitivity', $in) || $sid <= 0) {
```

> ⚠️ **TRAP:** check BOTH. Checking only the new sensitivity lets a low/medium configurer lower a high service and then add people; checking only the stored one lets them raise a service they could not then manage.

The pages open for any of the five (`access/index.php`, `service.php`, the header); Reviews, Leavers, Settings and Leavers' *remove all* stay with `ACCESS_SERVICES`. `window.ACCESS_RIGHTS` lets `forms-access-services.js` hide what a person cannot use (`canCfg()`, `canMem()`); the server refuses it anyway.

### Access approvers (#574)

`access_service_approvers` (`service_id`, `member_type` user | group, `member_id`) - saved by `save()` through `storeApprovers()` (people must be active and in the service's company), read by `approversOf()`. Who may approve **now** is `approverPeople($conn, $serviceId, $exclude)` - the people plus the current, unexpired members of the groups, active only, minus the requester and the recipient. Worked out at every decision, like a team's members.

The step `who: svc_approvers` (`catalogue_approval_steps.php`) is a people kind like `svc_owner`. `catalogueStepPeople()`:

```php
        $out['owners'] = AccessServicesService::approverPeople($conn, $sid, [$requester, $recipient]);
        $out['decide'] = $out['owners'];
        if (!$out['decide']) {
            $dep = (int)($svc['deputy_user_id'] ?? 0);
            if ($active($dep)) { $out['deputy'] = $dep; $out['deputy_decides'] = true; $out['decide'] = [$dep]; }
            else $out['reason'] = 'no_approver';
        }
```

**Approve only** falls out of what already exists: deciding a step gives nothing else, and *Services I own* is keyed to the owner columns, not to approvers. `catalogueUserIsApprover()` gives them the portal Approvals tab; the card says *as an access approver of {service}* (`'as' => 'approver'`).

### Changes need an approved request (#574)

`access_services.changes_need_request` (default 0), read by `needsRequest()`.

- **The owner** (`AccessPortal::ownerChange()`, add only): an `access_requests` row with `waits_for = 'approvers'` - the table the owner's line-manager approval already used. `requestsFor($conn, $uid, 'approvers')` and `decide()` both go through `mayApprove()` = `approverPeople()` minus the requester and the person, so the list and the decision agree. They show on **My access** beside the second approvals; `hasMyAccess()` counts them.
- **The service desk** (`grant` in the API): refused with code `needs_request`, unless `emergency` - the Access umbrella (`Cap::ACCESS_MANAGE`), a reason, then `emergencyAdded()`: an `access_audit` row `emergency_add` (*person - reason*) and the portal bell `access.emergency_add` (`portal_only`, links to *Services I own*) for the owner, the owner group's members and the deputy.

| File | What changed |
|---|---|
| `includes/capabilities.php`, `access/settings/manifest.php` | the four caps, as everyday actions |
| `includes/access_module.php` | `accessRights()`, `accessMayConfigure()`, `accessMayChangeMembers()` |
| `api/forms/access_services.php` | per-action checks; `approvers_ready`; the emergency add |
| `includes/services/access_services.php` | `approversReady()`, `approversOf()`, `approverPeople()`, `needsRequest()`, `storeApprovers()`, `emergencyAdded()`; `save()` and the row shape |
| `includes/catalogue_approval_steps.php`, `catalogue_approval_people.php` | `svc_approvers`; the Approvals tab and card |
| `includes/services/access_portal.php` | `waits_for = 'approvers'`, `mayApprove()` |
| `access/includes/service_editor.php`, `access/service.php`, `assets/js/forms-access-services.js` (v19) | approvers chips, the tick, the emergency reason, hidden buttons |
| `assets/js/forms-approval-steps.js` (v7), `forms/settings/index.php`, `self-service/approvals.php` | the step option and its labels |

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

## Access reviews (Access-Module-Design, stage 2)

Every so often each service's owner confirms, person by person, who still needs the access ([design](Access-Module-Design#3-part-b---access-reviews), [user page](Access-Services#access-reviews)). Built on top of grants: a review never changes a grant itself - **Remove** calls the same removal everything else uses.

### The tables

A **campaign** (one round), an **item** per service in it (its reviewer, and how far the list can be trusted), and a **decision** row per person who had the access when it started:

```sql
-- Access reviews (Access-Module-Design, stage 2): a round of review, one item per service in
-- it, and one decision row per person who had the access when it started - written once
-- (pending -> keep | remove) and never changed after: the auditors' record.
CREATE TABLE IF NOT EXISTS `access_review_campaigns` (
    `id`                    INT NOT NULL AUTO_INCREMENT,
    `name`                  VARCHAR(150) NOT NULL,
    `due_date`              DATE NOT NULL,
    `state`                 VARCHAR(10) NOT NULL DEFAULT 'open',   -- open | closed
    `is_auto`               TINYINT(1) NOT NULL DEFAULT 0,          -- started by the schedule, not by hand
    `started_by_analyst_id` INT NULL,
    `started_datetime`      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `closed_datetime`       DATETIME NULL,
    `is_demo`               TINYINT(1) NOT NULL DEFAULT 0,
    PRIMARY KEY (`id`),
    KEY `idx_arc_state` (`state`, `due_date`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE IF NOT EXISTS `access_review_items` (
    `id`                        INT NOT NULL AUTO_INCREMENT,
    `campaign_id`               INT NOT NULL,
    `service_id`                INT NOT NULL,
    `reviewer_kind`             VARCHAR(10) NOT NULL,          -- user | group | managers
    `reviewer_user_id`          INT NULL,
    `reviewer_group_id`         INT NULL,
    `reviewer_rule`             VARCHAR(20) NOT NULL,          -- which rule chose them: owner | deputy | owner_group | fallback | managers | reassigned
    `trust`                     VARCHAR(10) NOT NULL,          -- directory (compared after each import) | record (FreeITSM's record only)
    `state`                     VARCHAR(10) NOT NULL DEFAULT 'open',   -- open | done
    `completed_datetime`        DATETIME NULL,
    `notified_datetime`         DATETIME NULL,
    `reminded_datetime`         DATETIME NULL,
    `chased_datetime`           DATETIME NULL,
    `manager_notified_datetime` DATETIME NULL,
    `reassigned_by_analyst_id`  INT NULL,
    `is_demo`                   TINYINT(1) NOT NULL DEFAULT 0,
    PRIMARY KEY (`id`),
    UNIQUE KEY `uq_ari_campaign_service` (`campaign_id`, `service_id`),
    KEY `idx_ari_service` (`service_id`),
    KEY `idx_ari_reviewer` (`reviewer_user_id`, `state`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE IF NOT EXISTS `access_review_decisions` (
    `id`                    INT NOT NULL AUTO_INCREMENT,
    `item_id`               INT NOT NULL,
    `campaign_id`           INT NOT NULL,
    `service_id`            INT NOT NULL,
    `grant_id`              INT NOT NULL,
    `user_id`               INT NOT NULL,
    `person_name`           VARCHAR(255) NULL,             -- kept, so the record outlives the person
    `flags`                 VARCHAR(100) NULL,             -- left,moved,never,directory,self - when the review started
    `source_at_review`      VARCHAR(10) NULL,
    `decision`              VARCHAR(10) NOT NULL DEFAULT 'pending',   -- pending | keep | remove (written once)
    `reason`                VARCHAR(500) NULL,
    `via_keep_all`          TINYINT(1) NOT NULL DEFAULT 0,
    `decided_by_user_id`    INT NULL,
    `decided_by_analyst_id` INT NULL,
    `decided_datetime`      DATETIME NULL,
    `removal_state`         VARCHAR(10) NULL,              -- pending | done | failed | request (waits for the owner)
    `is_demo`               TINYINT(1) NOT NULL DEFAULT 0,
    PRIMARY KEY (`id`),
    UNIQUE KEY `uq_ard_item_grant` (`item_id`, `grant_id`),
    KEY `idx_ard_campaign` (`campaign_id`),
    KEY `idx_ard_grant` (`grant_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Plus `access_services.review_months` (0 = never, 1, 3 - the default - 6 or 12). Every column is read behind `AccessReviewsService::ready()` (the three tables) and `AccessServicesService::reviewColReady()`, so the pages work before Database Verification.

### Settings

`system_settings` rows, read through `AccessReviewsService::settings()`, which lays them over `DEFAULTS`; saved by `saveSettings()` (Access -> Settings), which checks every value and writes an `access_review_settings` row to `system_logs` with the old and new values.

| Key | Default | Read by |
|---|---|---|
| `access_reviews_enabled` | `0` - **off on upgrade**, so no install emails every owner the day it updates | `runScheduled()`, the job's `needed` |
| `access_review_schedule_mode` / `access_review_all_months` | `service` / `3` | `dueServiceIds()` |
| `access_review_days` | `14` | `start()` - the due date |
| `access_review_remind_before` / `access_review_chase_every` | `3` / `7` (0 = never) | `runScheduled()` |
| `access_review_manager` / `access_review_manager_days` | `0` / `7` | `runScheduled()` - the reviewer's manager, once |
| `access_review_keep_all` | `0` | `keepAll()`, the renderer's button (with a confirm box) |
| `access_review_removal` | `direct` (or `giveup`) | `carryOutRemoval()` |
| `access_review_fallback` | `{}` - JSON, company id -> portal user id | `reviewerFor()` |
| `access_review_rules` | `["owner","deputy","owner_group","fallback","managers"]` | `reviewerFor()` |
| `access_review_reason_keep` | `0` | `decide()` |
| `access_review_analysts_decide` | `0` | `analystMayDecide()` |

### Who reviews

The rules in the saved order; the first that gives somebody who can act wins. `managers` (the Access managers, in the module) always ends the list, so an item is never left with nobody:

```php
    public static function reviewerFor(PDO $conn, array $svc, array $settings): array
    {
        $active = function (?int $uid) use ($conn): bool {
            if (!$uid) return false;
            $s = $conn->prepare('SELECT 1 FROM users WHERE id = ? AND is_active = 1');
            $s->execute([$uid]);
            return (bool)$s->fetchColumn();
        };
        $fallback = json_decode($settings['access_review_fallback'] ?? '{}', true) ?: [];
        foreach (self::rules($settings) as $rule) {
            switch ($rule) {
                case 'owner':
                    if ($active((int)$svc['owner_user_id'] ?: null)) return ['user', (int)$svc['owner_user_id'], null, 'owner'];
                    break;
                case 'deputy':
                    if ($active((int)$svc['deputy_user_id'] ?: null)) return ['user', (int)$svc['deputy_user_id'], null, 'deputy'];
                    break;
                case 'owner_group':
                    if (!empty($svc['owner_group_id'])) {
                        try {
                            $g = $conn->prepare('SELECT 1 FROM knowledge_user_groups WHERE id = ? AND is_active = 1');
                            $g->execute([(int)$svc['owner_group_id']]);
                            if ($g->fetchColumn()) return ['group', null, (int)$svc['owner_group_id'], 'owner_group'];
                        } catch (Throwable $e) { /* no people groups */ }
                    }
                    break;
                case 'fallback':
                    $uid = (int)($fallback[(int)$svc['tenant_id']] ?? 0);
                    if ($active($uid ?: null)) return ['user', $uid, null, 'fallback'];
                    break;
                case 'managers':
                    return ['managers', null, null, 'managers'];
            }
        }
        return ['managers', null, null, 'managers'];
    }
```

### Starting a review, and the flags

`start()` writes the campaign, an item per service and a `pending` decision row per `active` grant (someone still being added is not reviewed yet), with the flags the reviewer sees, worked out **once, when the review starts** (and kept, so the record says what the reviewer was shown):

```php
    private static function flagsFor(PDO $conn, array $g, ?int $reviewerUserId): array
    {
        $f = [];
        if ((int)$g['is_active'] !== 1) $f[] = 'left';
        if (!empty($g['granted_datetime'])) {
            try {
                $m = $conn->prepare("SELECT 1 FROM user_audit WHERE user_id = ? AND field_name IN ('department', 'manager_id') AND created_datetime > ? LIMIT 1");
                $m->execute([(int)$g['user_id'], $g['granted_datetime']]);
                if ($m->fetchColumn()) $f[] = 'moved';
            } catch (Throwable $e) { /* no history */ }
        }
        $p = $conn->prepare("SELECT 1 FROM access_review_decisions WHERE grant_id = ? AND decision <> 'pending' LIMIT 1");
        $p->execute([(int)$g['id']]);
        if (!$p->fetchColumn()) $f[] = 'never';
        if ($g['source'] === 'directory') $f[] = 'directory';
        if ($reviewerUserId && (int)$g['user_id'] === $reviewerUserId) $f[] = 'self';
        return $f;
    }
```

`trustFor()` marks the item `directory` only when **every** group of the service is an Entra or AD group with a directory group behind it - anything By hand or through a Workflow makes it `record` (honesty rule 1).

### Deciding - written once

```php
        $st = $conn->prepare("UPDATE access_review_decisions
                                 SET decision = ?, reason = ?, via_keep_all = ?, decided_by_user_id = ?, decided_by_analyst_id = ?, decided_datetime = UTC_TIMESTAMP(),
                                     removal_state = ?
                               WHERE id = ? AND decision = 'pending'");
        $st->execute([$decision, $reason !== '' ? $reason : null, $viaKeepAll ? 1 : 0, $by['user'] ?? null, $by['analyst'] ?? null,
                      $decision === 'remove' ? 'pending' : null, $decisionId]);
        if ($st->rowCount() === 0) throw new ServiceError('conflict', 'already', 'This has already been decided.');
```

The `WHERE decision = 'pending'` is the whole guarantee: a second click, two reviewers at once, or a replayed request finds no row to change and is refused. Before that `decide()` checks who is deciding - the item's reviewer or anyone who answers for the service on the portal (`AccessPortal::owns()`), never their own access (the `self` flag, or the person deciding is the person on the row); an analyst only with `Cap::ACCESS_SERVICES` and *Analysts can decide* on, or always for a reviewer's own access. A Remove needs a reason; a Keep needs one when the setting says so. `keepAll()` calls `decide()` for each pending row except `self`, marking each `via_keep_all` - one audited decision per person.

### Remove means removed

```php
    private static function carryOutRemoval(PDO $conn, array $d, array $item, string $reason, array $by, array $settings): void
    {
        $svc = self::serviceRow($conn, (int)$d['service_id']);
        $byOwner = in_array($item['reviewer_rule'], ['owner', 'deputy', 'owner_group'], true) && isset($by['user']);
        $hold = ($settings['access_review_removal'] === 'giveup' && !$byOwner) || AccessPortal::belowMinimum($conn, $svc);
        if ($hold && !empty($svc['owner_user_id'])) {
            AccessPortal::requestFromReview($conn, $svc, (int)$d['grant_id'], (int)$d['user_id'], (int)($by['user'] ?? $svc['owner_user_id']), 'Access review: ' . $reason);
            $conn->prepare("UPDATE access_review_decisions SET removal_state = 'request' WHERE id = ?")->execute([(int)$d['id']]);
            return;
        }
        try {
            $r = AccessServicesService::remove($conn, (int)$d['grant_id'], ['source' => 'review', 'reason' => 'Access review: ' . $reason,
                'by_user_id' => $by['user'] ?? null, 'by_analyst_id' => $by['analyst'] ?? null]);
            $state = ($r['state'] ?? '') === 'removed' || !empty($r['already']) ? 'done' : (($r['ok'] ?? false) ? 'pending' : 'failed');
        } catch (Throwable $e) {
            error_log('access review removal: ' . $e->getMessage());
            $state = 'failed';
        }
        $conn->prepare("UPDATE access_review_decisions SET removal_state = ? WHERE id = ?")->execute([$state, (int)$d['id']]);
    }
```

`AccessServicesService::remove()` gained `'review'` as a removal source. It does **not** check *Keep at least* (only the portal did), so `carryOutRemoval()` asks `AccessPortal::belowMinimum()` and holds such a removal for the owner, the same as a give-up; with no owner, `decide()` refuses the Remove before writing anything.

### Finishing - honesty rule 2

```php
    public static function settleItem(PDO $conn, int $itemId): void
    {
        $conn->prepare("UPDATE access_review_decisions d JOIN access_grants g ON g.id = d.grant_id
                           SET d.removal_state = CASE WHEN g.state = 'removed' THEN 'done' WHEN g.state = 'failed' THEN 'failed' ELSE d.removal_state END
                         WHERE d.item_id = ? AND d.decision = 'remove' AND d.removal_state IN ('pending', 'failed', 'request')")->execute([$itemId]);
        $left = $conn->prepare("SELECT COUNT(*) FROM access_review_decisions WHERE item_id = ? AND (decision = 'pending' OR (decision = 'remove' AND removal_state <> 'done'))");
        $left->execute([$itemId]);
        if ((int)$left->fetchColumn() === 0) {
            $conn->prepare("UPDATE access_review_items SET state = 'done', completed_datetime = UTC_TIMESTAMP() WHERE id = ? AND state = 'open'")->execute([$itemId]);
        }
        // A review is closed when all its items are done.
        $c = $conn->prepare("SELECT campaign_id FROM access_review_items WHERE id = ?");
        $c->execute([$itemId]);
        $cid = (int)$c->fetchColumn();
        if ($cid) {
            $conn->prepare("UPDATE access_review_campaigns SET state = 'closed', closed_datetime = UTC_TIMESTAMP()
                             WHERE id = ? AND state = 'open' AND NOT EXISTS (SELECT 1 FROM access_review_items WHERE campaign_id = ? AND state = 'open')")->execute([$cid, $cid]);
        }
    }
```

An item is done only when nothing is pending **and** every removal is done - a by-hand task still open, or a failed change, keeps it open. `settleItem()` runs after each decision and at every scheduled run (never in a dry run).

### The scheduled run and its emails

`cron/access_reviews.php` (job `access_reviews`, daily, CLI only; registered in `includes/job_registry.php`, needed while reviews are on or an item is open, and switched off with the Access module). `runScheduled()` starts reviews for services that are due, settles open items, and sends, per item, at most one of: *a review is waiting* (`notified_datetime`), *a reminder* before the due date (`reminded_datetime`), *chasing* once overdue (`chased_datetime`, repeated every N days) - and the manager's notice once (`manager_notified_datetime`). Each send is claimed first:

```php
    private static function sendClaimed(PDO $conn, int $itemId, string $col, array $emails, array $msg, bool $dryRun, array &$out): void
    {
        if ($dryRun) { $out['sent'] += count($emails); return; }
        $prev = $conn->prepare("SELECT $col FROM access_review_items WHERE id = ?");
        $prev->execute([$itemId]);
        $was = $prev->fetchColumn();
        $claim = $conn->prepare("UPDATE access_review_items SET $col = UTC_TIMESTAMP() WHERE id = ? AND " . ($was === null ? "$col IS NULL" : "$col = ?"));
        $claim->execute($was === null ? [$itemId] : [$itemId, $was]);
        if ($claim->rowCount() === 0) return;   // another run got there first
        require_once __DIR__ . '/../self_service_email.php';
        $any = false;
        foreach ($emails as $e) {
            $ok = false;
            try { $ok = ssSendSystemEmail($conn, $e, $msg['subject'], $msg['body'], 'access_review'); } catch (Throwable $ex) { $ok = false; }
            $ok ? $out['sent']++ : $out['failed']++;
            $any = $any || $ok;
        }
        if (!$any) $conn->prepare("UPDATE access_review_items SET $col = ? WHERE id = ?")->execute([$was === false ? null : $was, $itemId]);
    }
```

The claim's `WHERE` matches the value that was read, so two runs at once send once; when every send fails the column is put back and the next run tries again. Every send goes through `ssSendSystemEmail()` under the email log route `access_review` (*Access review*). `--dry-run` (and the preview on Access -> Settings, which is a GET) counts what would happen and writes nothing.

### The portal

`api/self-service/access.php` gained `view=reviews`, `view=review&item=`, `review_decide` and `review_keep_all` (named so they never meet the owner's existing `decide` action on requests). Its module gate is now `access` (it was `forms`), and so are the portal header's *My access* / *Services I own* entries; *Services I own* also shows to someone with only a review to do (a fallback reviewer). Each row comes back with `may_decide`, worked out on the server.

### Demo data

`database/demo-data/access.json` adds two reviews: a closed one from last quarter and an open, overdue one, with decisions in every state.

## The audit trail (stage 2a)

One table, `access_audit`, for a service's own settings and for Access -> Settings (`service_id` NULL):

```sql
-- The Access module's audit trail: one row per field changed on a service (field 'created' /
-- 'deleted' for the whole service), and per Access -> Settings value (service_id NULL).
-- No foreign key on purpose: the trail outlives a deleted service, so its name is kept too.
CREATE TABLE IF NOT EXISTS `access_audit` (
    `id`               INT NOT NULL AUTO_INCREMENT,
    `service_id`       INT NULL,
    `service_name`     VARCHAR(150) NULL,
    `analyst_id`       INT NULL,                       -- NULL: not a person (the REST API without one, a script)
    `field_name`       VARCHAR(60) NOT NULL,
    `old_value`        VARCHAR(500) NULL,
    `new_value`        VARCHAR(500) NULL,
    `source`           VARCHAR(10) NOT NULL DEFAULT 'ui',   -- ui | api
    `created_datetime` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `is_demo`          TINYINT(1) NOT NULL DEFAULT 0,
    PRIMARY KEY (`id`),
    KEY `idx_aa_service` (`service_id`, `created_datetime`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- GH #329: translations uploaded under System -> Translations - the master copy. Pages
```

`AccessServicesService::save()` takes a snapshot of the service in words (`auditSnapshot()` - names, not ids; enum fields keep their code and the History tab shows the editor's own label) before and after, and writes one row per field that changed - **after the commit**, so a refused save leaves nothing:

```php
        // The audit trail (after the commit): a new service is one 'created' row; an edit, a row
        // per field that changed.
        $after = self::auditSnapshot($conn, $id);
        $rows = [];
        if (!$current) {
            $rows[] = ['created', null, $after['name'] ?? $name];
        } else {
            foreach ($after as $f => $v) {
                if (array_key_exists($f, $before) && (string)$before[$f] !== (string)$v) $rows[] = [$f, $before[$f], $v];
            }
        }
        self::audit($conn, $id, $after['name'] ?? $name, $actor->actorId ?: null, $actor->source, $rows);
        return $id;
```

`delete()` writes a `deleted` row; `AccessReviewsService::saveSettings()` writes its changes too (the fallback reviewers by name, `fallbackNames()`), next to the `system_logs` row it always wrote. Read by `auditTrail()`: `api/forms/access_services.php?action=history&id=` (after `load()`, the company check) for the service's **Audit trail** tab, and `api/access/settings.php?view=history` for Settings -> History.

## Stage 3: privileged access, leavers, Watchtower, Report Packs, MCP

### Sensitivity

`access_services.sensitivity` (`low` | `medium` | `high`, default `medium`), read behind `sensColReady()`. A new service takes `access_new_sensitivity` when none is sent. The review rules ask two helpers, used by `decide()`, `keepAll()` and both endpoints' `options`:

```php
    public static function reasonKeepNeeded(array $settings, string $sensitivity): bool
    {
        return $settings['access_review_reason_keep'] === '1' || ($sensitivity === 'high' && $settings['access_high_reason_keep'] === '1');
    }
    public static function keepAllAllowed(array $settings, string $sensitivity): bool
    {
        return $settings['access_review_keep_all'] === '1' && !($sensitivity === 'high' && $settings['access_high_no_keep_all'] === '1');
    }
```

### Leavers

`leaversHolding()` lists active grants of users with `is_active = 0`, per person, in the companies the actor can reach; `removeAllFor()` removes each through `remove()`:

```php
    public static function removeAllFor(PDO $conn, ActorContext $actor, int $userId, string $reason): array
    {
        $u = $conn->prepare('SELECT is_active FROM users WHERE id = ?');
        $u->execute([$userId]);
        $active = $u->fetchColumn();
        if ($active === false) throw new ServiceError('not_found', 'not_found', 'That person was not found.');
        if ((int)$active === 1) throw new ServiceError('conflict', 'still_active', 'This person\'s account is still active - remove their access service by service.');
        $reason = trim($reason) !== '' ? $reason : 'Has left';
        $out = ['started' => 0, 'failed' => 0];
        foreach (self::leaversHolding($conn, $actor) as $p) {
            if ($p['user_id'] !== $userId) continue;
            foreach ($p['services'] as $g) {
                $r = self::remove($conn, $g['grant_id'], ['source' => 'analyst', 'reason' => $reason, 'by_analyst_id' => $actor->actorId ?: null]);
                $r['ok'] ? $out['started']++ : $out['failed']++;
            }
        }
        return $out;
    }
```

Page `access/leavers.php` + `assets/js/access-leavers.js`; actions `leavers` (GET) and `remove_all` (POST) on `api/forms/access_services.php`.

### Watchtower

`AccessServicesService::watchtower($conn, $scopeSql, $scopeArgs)` returns the counts; `getWatchtowerData()` gates and scopes it, and `wtCardRegistry()` has `'access' => ['element' => 'wtAccess', 'module' => 'access']`:

```php
    // -- Access (Access-Module-Design stage 3) --
    //
    // What needs somebody to act: reviews overdue, removals a review decided that have not
    // happened, changes still failed, leavers still holding access, services nobody owns,
    // privileged access given this week. Scoped like Domains - by company and by the
    // module - and also by the permission, because the card links to who has what. Counts
    // only: never a name (the design's rule that no summary lists who has which access).
    $acAllowed = true;
    $accessWt = ['show' => false];
    try {
        require_once __DIR__ . '/services/access_services.php';
        require_once __DIR__ . '/rbac.php';
        $acAllowed = $analystId <= 0 || (analystCanAccessModule($conn, $analystId, 'access') && analystHasCapability($conn, (int)$analystId, Cap::ACCESS_SERVICES));
        if ($acAllowed) {
            [$acT, $acA] = $analystId > 0 ? activeTenantReadFilter($conn, (int)$analystId, 's') : ['', []];
            $accessWt = AccessServicesService::watchtower($conn, $acT, $acA);
        }
    } catch (Throwable) {
        $accessWt = ['show' => false];   // never break the dashboard
    }
    $accessWt['allowed'] = $acAllowed;
```

`renderAccess()` on `watchtower/index.php` draws it; labels `watchtower.access.*`, `cards.access`, `settings.card_access(_desc)`.

### Report Packs

`includes/report_packs/blocks_access.php`: `access.kpis`, `access.trend`, `access.reviews`, `access.privileged` (area `access`). Who holds which access is its own permission, so a handler can now name a capability as well as a module, and every place that offers or fetches a block asks one function:

```php
function rpBlockAllowed(PDO $conn, int $analystId, array $h): bool
{
    if (!analystCanAccessModule($conn, $analystId, $h['module'])) return false;
    if (!empty($h['cap'])) {
        require_once __DIR__ . '/../rbac.php';
        return analystHasCapability($conn, $analystId, $h['cap']);
    }
    return true;
}
```

Ask AI over a pack (`includes/report_packs/ai.php`) reads a table's headings and row count, never its cells - so the *Privileged access* table naming people never reaches an AI.

### MCP

`access_overview` in `includes/mcp/tools.php` (`module` access, `capability` access.services, company-safe: it narrows to the key's companies itself). It answers from `watchtower()` plus the open reviews' names and progress - counts only, by design (section 6 of the design).

## Stage 4: limited time, a policy first, How to use it, People

### Access for a limited time

`access_services.default_days` (NULL = until removed) and, on the grant, `access_grants.expires_at` (00:00 of the day the access ends) and `expiry_reminded_datetime`; guarded by `expiryReady()`. `grant()` works out the end date - the giver's `until`, else the service's default:

```php
        // Stage 4: when it ends - the giver's date, else the service's "Access lasts", else never.
        $ends = null;
        if (self::expiryReady($conn)) {
            $ends = self::cleanEndDate($why['until'] ?? '');
            if ($ends === null && !empty($svc['default_days'])) $ends = gmdate('Y-m-d', strtotime('+' . (int)$svc['default_days'] . ' days'));
        }
```

`setEnd()` changes one grant's date (analyst: `set_end`; owner on the portal: `AccessPortal::setEnd()`, refused when `owner_change_mode` is `manager`) and writes an `access_ends` audit row with the person's name. The daily run (`AccessReviewsService::runExpiry()`, called at the end of `runScheduled()`) sends the reminder - claimed on the grant and given back if every send fails, like the review emails - and removes what has ended:

```php
        // 2. Access whose end date has come.
        $due = $conn->prepare("SELECT id, expires_at FROM access_grants WHERE state IN ('active', 'adding') AND expires_at IS NOT NULL AND expires_at <= ?");
        $due->execute(["$today 00:00:00"]);
        foreach ($due->fetchAll(PDO::FETCH_ASSOC) as $g) {
            $out['ended']++;
            if ($dryRun) continue;
            try {
                $r = AccessServicesService::remove($conn, (int)$g['id'], ['source' => 'expired',
                    'reason' => 'Access ended on ' . date('j F Y', strtotime(substr((string)$g['expires_at'], 0, 10) . ' UTC')) . ' (its end date).']);
                if (!($r['ok'] ?? false)) $out['failed']++;
            } catch (Throwable $e) {
                error_log('access expiry: ' . $e->getMessage());
                $out['failed']++;
            }
        }
```

TRAP: Keep at least is not applied to an ending - the end date was chosen when the access was given. The job is `needed` while any grant has an end date. Email route `access_expiry` (*Access ending*); settings `access_expiry_remind_days` (7) and `access_expiry_tell_person` (1).

### A policy to accept first

`access_services.policy_course_id` names an active LMS policy course. `grant()` asks `policyAccepted()` (a counting acceptance of the version in force - `lmsPolicyLatestAcceptance()`); if not, the grant waits in the new state `policy`:

```php
            // Stage 4: a policy to accept first. The access waits (state 'policy', no change to
            // any group), the policy is assigned to the person in the LMS - so it reaches them
            // with its reminders - and afterPolicyAccepted() gives the access once they accept.
            if ($waitPolicy) {
                $conn->prepare("UPDATE access_grants SET state = 'policy' WHERE id = ?")->execute([$grantId]);
                $conn->prepare("INSERT IGNORE INTO lms_course_assignments (course_id, target_type, group_id, deadline, assigned_by_id)
                                VALUES (?, 'user', ?, ?, ?)")
                     ->execute([(int)$svc['policy_course_id'], $userId, gmdate('Y-m-d 23:59:59', strtotime('+14 days')), $why['by_analyst_id'] ?? null]);
                $conn->commit();
                return ['grant_id' => $grantId, 'ok' => true, 'state' => 'policy'];
            }
```

`lmsPolicyAccept()` (`includes/lms/policies.php`) then gives every waiting grant - after its own commit, so the acceptance can never be undone by an access failure:

```php
    // Access waiting for this policy (Access-Module-Design stage 4) is given now. After the
    // commit, and never able to undo the acceptance: a failure is logged and shows as a
    // failed change on the access service, like any other.
    if (!$learner->isAnalyst()) {
        try {
            require_once __DIR__ . '/../services/access_services.php';
            AccessServicesService::afterPolicyAccepted($conn, $learner->id(), $courseId);
        } catch (Throwable $e) {
            error_log('policy accepted -> access: ' . $e->getMessage());
        }
    }
```

`afterPolicyAccepted()` queues the group changes as `grant()` would. TRAPs: `settleGrant()` returns early for a `policy` grant (it has no changes and would otherwise read as `adding`); `remove()` of a waiting grant just closes it; a retired or missing policy makes `policyAccepted()` true, so nothing waits for ever.

### How to use it, and People

`access_services.knowledge_article_id`; My access returns `article_id` only when `portalCanReadArticle()` says the person may read it. `api/knowledge/knowledge_articles.php` now opens to the Access module too (the picker). `AccessServicesService::forPerson()` feeds the **Access** section of `personDetail()` (`includes/people.php`), gated by the module and `Cap::ACCESS_SERVICES`, narrowed by `readerCompanyScope()`.

### Access -> Settings in tabs

The manifest has tabs `reviews`, `privileged`, `expiry` and `history` (plus `services`, the module's main page, left out of the settings bar). The page draws them with the shared `renderSettingsTabBar()`, so `assets/js/settings-view.js` gives it Tabs / One page like every module.

## Stage 2 and 3 hooks

- **LDAP / Workflow:** built in stage 2 (above).
- **Portal pages:** built in stage 3 (above).
- **Access reviews:** built (above); the audit trail (stage 2a) and stage 3 too (above). Stage 4 is built too (above).

## See also

- [Access services](Access-Services) - the user page
- [Catalogue approval steps - Developer Guide](Catalogue-Approval-Steps-Developer-Guide)
- [Catalogue portal approvals - Developer Guide](Catalogue-Portal-Approvals-Developer-Guide)
- [Entra directory sync - Developer Guide](Entra-Directory-Sync-Developer-Guide)
