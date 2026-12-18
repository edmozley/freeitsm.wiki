# 🎫 Licence seats and software by hand - Developer Guide

*[GitHub #437](https://github.com/edmozley/freeitsm/issues/437), raised by @bbieganski · Software, Assets, People, portal · built after 5.12.1 (#3242-#3246)*

Who uses each licence, and software recorded on a device by hand. For how to use it, start at [Software → Seats](Software#seats-437).

## Decided

| When | Question | Decision |
|---|---|---|
| 29 Nov 2026 | Licence seats, software by hand, or both? | **Both** (Ed). @bbieganski confirmed that some of his devices can't run the agent or Intune, so software by hand earns its place next to seats |
| 29 Nov 2026 | Over the quantity - refuse or allow? | **Allow and flag.** By the time anyone records a seat, the software is usually already in use and a true-up is on order. A refusal would only make the record wrong. The list shows it in red |
| 29 Nov 2026 | Who can a licence's seats go to? | **By how it is counted:** *Per User* goes to people, *Per Device* to devices, and *Site*, *Concurrent*, *Other* or unset to either |
| 29 Nov 2026 | The portal? | **Behind a setting, off by default.** Requesters were never shown licences before. Names only - never a key or a cost |

## Seats

`software_licence_assignments`: one row per seat, with exactly one of `user_id` (a person) or `asset_id` (a device). A row with `removed_datetime` NULL counts as **used**. A removed row is kept, and the licence shows it under *Earlier holders*.

```php
// includes/services/software_seats.php
SoftwareSeats::assign($conn, $analystId, $licenceId, 'person', $userId);   // -> [seat_id, used, quantity, over]
SoftwareSeats::remove($conn, $analystId, $seatId);                         // kept as history
SoftwareSeats::used($conn, $licenceIds);                                   // licence id => seats in use
SoftwareSeats::forPerson($conn, $userId);   // their seats AND those of a device they hold (users_assets)
SoftwareSeats::forAsset($conn, $assetId);
```

- **TRAP: over the quantity is never refused.** `assign()` returns `over: true`, and the licence list and the licence window show it in red.
- **Licences belong to no company, but people and assets do.** A seat can only go to someone or something the analyst can see (`analystCanAccessUser` / `analystCanAccessAsset`), and the search uses `activeTenantReadFilter`. A seat held in another company is counted, but shown as *In a company you cannot see*, with no name and no Remove.
- **The same holder twice is refused** (`conflict`).
- **Deleting a licence deletes its seats** (`fk_sla_licence ... ON DELETE CASCADE`, in `freeitsm.sql` and Database Verification).
- Both `*_by_analyst_id` columns are in the analyst lifecycle registry as **history**.

`api/software/licence_seats.php`:

```
GET  ?licence_id=N                         -> { licence: {used, quantity, over, takes}, seats, history }
GET  ?search=person|asset&q=...            -> { results: [{id, name, detail}] }
POST { action: assign, licence_id, kind, holder_id, note }
POST { action: remove, seat_id }
```

`get_licences.php` returns `seats_used` per licence for the **Used** column, or null before Database Verification.

## Software on a device by hand

The inventory agent and Intune record what is installed and keep it right. For a machine neither can reach, the device's Software tab can **Add software by hand**:

- **It is a normal inventory row.** Each one is a `software_inventory_detail` row with `source = 'manual'`, so every screen, report and API that reads inventory already shows it.
- **No source touches another source's rows.** `AssetInventoryService` and `intune.php` only reconcile their own rows, so the agent never deletes a manual one. The test checks this the other way round too: an agent row can't be removed by hand.
- **One application once.** The same application can only be added by hand once per device.

```
api/assets/manual_software.php
GET  ?q=...                                  applications to choose from
POST { action: add,    asset_id, app_id, version }
POST { action: remove, asset_id, app_id }    only a manual row
```

`get_asset_software.php` also returns `licences` (the device's seats, with translated type names, when the analyst can use Software) and `can_add`.

## Where it shows

| Where | What |
|---|---|
| Software → Licences | **Used** column; a licence's **Seats** - search, Add, Remove, earlier holders. `?licence=N` opens one |
| People → a person | **Licences they use** - their own seats, and those on a device they hold |
| Assets → a device → Software | *Added by hand* rows with Remove; *Licences on this asset* |
| Portal → My equipment | With `self_service_show_my_licences`: licences on each device, software added by hand, and *Your licences* |

## 📁 Files

| File | Change |
|---|---|
| 🟢 `includes/services/software_seats.php` | `SoftwareSeats` |
| 🟢 `api/software/licence_seats.php`, `api/assets/manual_software.php` | The endpoints |
| 🟡 `api/software/get_licences.php`, `api/assets/get_asset_software.php` | Seats used; a device's licences |
| 🟡 `software/licences/index.php` | Used column, Seats panel |
| 🟡 `asset-management/index.php` | Add by hand, Remove, licences |
| 🟡 `includes/people.php`, `people/includes/render.php` | The person's Licences card |
| 🟡 `api/self-service/get_my_assets.php`, `self-service/my-equipment.php`, `includes/self_service_settings.php`, `system/self-service/index.php` | The portal and its setting |
| 🟣 `database/freeitsm.sql`, `includes/db_verify_schema.php`, `api/system/db_verify.php`, `includes/db_verify_indexes.php` (generated) | `software_licence_assignments`, its FK and indexes |
| 🟢 `tests/licence-seats.php` | 29 checks |

## How it was proved

`tests/licence-seats.php` runs through the real endpoints on a test install and checks:
- **Which kind of holder each licence takes**, including the refusals.
- **Duplicates** are refused.
- **Over the quantity** is allowed, and reported as over.
- **The licence list's count** agrees.
- **Removal** is kept as history.
- **A person's licences** include those on a device they hold.
- **Software by hand**, with the agent's row as the control.
- **The portal**, with the setting off (the control) and on, and never a licence key.
- **The lifecycle entries** and **the cascade** on delete.

The licence list, the Seats panel, a person's card and a device's Software tab were also checked in a browser.

## Seats filled from directory groups *(after 6.8.0, [#578](https://github.com/edmozley/freeitsm/issues/578))*

Design and decisions: [Licence-Seats-From-Groups-Design](Licence-Seats-From-Groups-Design) (@BWS-Support). Test: `tests/licence-seats-groups.php` (19).

**Two schema pieces.** `software_licence_groups (licence_id, group_id)` names the directory groups that fill a licence; `software_licence_assignments.source_group_id` marks a seat that came from one. NULL means given by hand, and that is the whole safety rule. Both are behind `SoftwareSeatGroups::ready()`.

**One service, `includes/services/software_seat_groups.php`.** `syncLicence()` brings one licence in step: the active members of its active groups (direct members, as `directory_group_members` records them) against its live seats:

```php
            if ($s['source_group_id'] !== null && !isset($members[$uid])) {
                $conn->prepare('UPDATE software_licence_assignments SET removed_datetime = UTC_TIMESTAMP(), removed_by_analyst_id = NULL
                                 WHERE id = ? AND removed_datetime IS NULL')->execute([(int)$s['id']]);
```

> ⚠️ **TRAP:** only rows with a `source_group_id` are ever removed. A hand-given seat stays whatever the groups say (decision 1), and a member who has one gets no second.

New seats are given with `assigned_by_analyst_id = NULL` and the person's first group. The screen shows *From group ...* and *Directory sync* for the missing analyst. Over the quantity is filled, never refused (decision 3).

**When it runs:** `addGroup()` and `removeGroup()` sync at once, and `syncProvider($conn, $providerId)` runs after every directory import for the licences filled from that provider's groups. It is called from `includes/entra_sync.php` and `includes/directory_sync.php`, beside `AccessServicesService::reconcileProvider()`, and adds *Licence seats from groups: N given, M taken back.* to the import's message. It never throws: a failure is logged and the import carries on.

**Removing a group seat by hand is refused** in `SoftwareSeats::remove()`, with why. The next import would only give it back, so the fix is the person's group membership, or removing the group from the licence. The screen hides **Remove** on those seats.

**API** (`api/software/licence_seats.php`): `GET ?search=group&q=` (active directory groups by name), `POST {action: add_group|remove_group, licence_id, group_id}` → `{added, removed}`. `forLicence()` adds `groups_ready`, `groups` (each with its active member count) and `group_members` (distinct people across them), and each seat's `from_group`.

| File | What changed |
|---|---|
| `includes/services/software_seat_groups.php` | new - add / remove a group, `syncLicence()`, `syncProvider()`, the group search |
| `includes/services/software_seats.php` | `forLicence()` - groups, member total, `from_group`; `remove()` refuses a group seat |
| `includes/entra_sync.php`, `includes/directory_sync.php` | the sync after each import |
| `api/software/licence_seats.php` | group search, add / remove |
| `software/licences/index.php` | *Fill from directory groups* under the seats |

## Related

- [Software](Software)
- [Cloud applications & renewals](Cloud-Applications-and-Renewals)

## Reads shared with the AI doors *(after 6.0.2)*

Two read functions in `SoftwareSeats` serve the Software screens and the MCP / Talk tools `licence_status` and `who_uses` ([MCP Server](MCP-Server)) - one answer, no second copy:

| Function | Answers | Used by |
|---|---|---|
| `licenceStatus($conn, $f)` | Licences with seats used and free, over or not, renewal date - install-wide, names nobody. Filters `q`, `renewing_within`, `over_only`, `include_inactive` | `licence_status` |
| `machinesFor($conn, $reader, $appId, $version)` | The machines an application is installed on: the reader's companies' named, the rest counted (`hidden`) | `api/software/get_app_machines.php`, `api/software/get_software_drilldown.php`, `who_uses` |

`machinesFor()` follows the rule this page already sets for seats - **every machine counted, only the reader's named** - with the reader's companies from `readerCompanySql()` (`includes/tenancy.php`), so an API key limited to some companies narrows it and can never widen it. The screens show the count as *"and 3 more in companies you cannot see"* (`software.inventory.hidden_machines` / `hidden_only`).

```php
[$cSql, $cArgs] = readerCompanySql($conn, $reader, 'h.tenant_id');
$all = $conn->prepare("SELECT COUNT(DISTINCT d.host_id) FROM software_inventory_detail d INNER JOIN assets h ON h.id = d.host_id WHERE $where");
...
return ['rows' => $rows, 'hidden' => max(0, (int)$all->fetchColumn() - $seen)];
```

`who_uses` reads seats through `forLicence()` (named where the analyst may see the holder) and machines through `machinesFor()`; it is `analyst_scoped`, like `person_summary`. Test: `tests/mcp-software-tools.php` (25).
