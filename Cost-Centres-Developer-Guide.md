# Cost centres — Developer Guide

**Since 3.1.0 · [#160](https://github.com/edmozley/freeitsm/issues/160) stage 1 · User guide: [Cost centres](Cost-Centres) · API: [REST API: Cost centres](REST-API-Cost-Centres)**

---

## Files

| File | Role |
|---|---|
| `includes/services/cost_centres.php` | `CostCentresService` — every rule, once: create, update, delete, list, `sync()` |
| `api/system/cost_centres.php` | The screen's endpoint (list, save, delete, import preview/apply, export) |
| `api/v1/resources/cost_centres.php` | REST: reads + serialiser here, every write through the service |
| `includes/spreadsheet.php` | Pure-PHP .xlsx read/write and CSV — reusable |
| `system/cost-centres/index.php`, `system/help/cost-centres.php` | The screen and its help |
| `cost_centres` | `tenant_id` NOT NULL, `code`, `name`, `description`, `parent_id`, `is_active`, `is_demo` |
| `database/demo-data/cost-centres.json` | 24 demo codes for the Default company |
| `tests/cost-centres.php` | 38 checks, rolled back |

## The rules

- **Always one company's.** `tenant_id` is NOT NULL — there's no "install-wide" cost centre. Every by-id method starts with `load()`, which 404s one outside the caller's companies (never 403, so ids can't be probed).
- **The code is text.** Trimmed and nothing else — never cast, padded or upper-cased. Unique per company **ignoring case**: the column's collation does that, and so does every comparison in the service.
- **The code is the sync key.** `sync()` matches on lower-cased code, so the same file or API call can be sent every night without duplicating anything.
- **Inactive means "not for new assignments".** Whatever is already charged keeps it (stage 2). Delete is refused while a cost centre has children.
- **A parent is in the same company**, and is never the cost centre itself or anything below it — `sync()` and `update()` both refuse a loop.
- **Owner and deputy (5.10.0, #160 Part B)** - `owner_user_id` / `owner_group_id` (a person OR a people group, `knowledge_user_groups`) and `deputy_user_id`, all through **`resolvePeopleInput()`**, which `create()`, `update()` and `sync()` share: by id or by email / group name, a person active and in the cost centre's company, never both owner kinds, the deputy not the owner, an unknown one refused. An ABSENT key changes nothing - a sync file without the columns must never wipe owners. `peopleReady()` guards every read and write until Database Verification has added the columns. `responsibleFor($userId)` feeds the People page. Tests: `tests/cost-centre-owners.php` (18, the service), `tests/api-cost-centre-owners.php` (7, REST over HTTP).

## `sync()` — the import and the API share it

`CostCentresService::sync($conn, $actor, $tenantId, $rows, ['dry_run' => …, 'deactivate_missing' => …])`

1. Load the company's current list, keyed by lower-cased code.
2. Validate **every** row first (codes, lengths, `Active` values, parents that exist in the file or the list, loops), collecting every error with its line.
3. Any error → return the errors and write **nothing**.
4. Otherwise plan `create` / `update` / `unchanged` (and `deactivate` for codes missing from the list, if asked), then apply in one transaction unless `dry_run`: every row is written first, then the parent links in a second pass, so a child can name a parent that comes later in the file.

The screen's Preview is `dry_run`; the REST `/cost-centres/sync` is the same call with JSON rows.

## The screen's Preview and Import send the same bytes (#557)

`system/cost-centres/index.php` (and its twin `system/accounts/index.php`) take a copy of the chosen file at Preview with `fileSnapshot()` from `assets/js/file-snapshot.js`, and Import sends **that copy** - never `input.files[0]` again:

```js
async function runImport(apply) {
    let f = apply ? previewed : null;
    if (!f) {
        const chosen = $('ccFile').files[0];
        if (!chosen) { toast(T('import_choose'), 'warning'); return null; }
        try {
            f = await fileSnapshot(chosen);
        } catch (e) {
            $('ccFile').value = ''; previewed = null; importStep(1);
            toast(T('import_changed', { file: chosen.name }), 'warning');
            return null;
        }
        previewed = f;
    }
```

A `File` from a file input is a reference to the disk. Read twice, a file saved in between is either imported unpreviewed or refused by Chrome (`ERR_UPLOAD_FILE_CHANGED`) - and the old screen could only say "The import failed". `fileSnapshot()` rejects with `err.code === 'changed'` when the disk copy changed since it was chosen; the screen then clears the choice and asks for the file again by name (`system.cost_centres.import_changed`). Guarded by `tests/import-file-snapshot.php`, in CI. Story: [#557](Issue-557-Import-Kept-The-Old-File).

## `includes/spreadsheet.php`

The Docker image has **no `zip` extension**, so .xlsx (a zip of XML) is read and written in pure PHP: a minimal zip reader/writer and just enough SpreadsheetML. CSV detection handles commas, semicolons (Excel in much of Europe) and tabs. Codes are written to the .xlsx as **text cells**, so a round trip through Excel keeps leading zeros; a numeric cell with a `0000` format is read the way it's shown. Reuse this for any future import or export rather than adding a library.

## Observers, and cost centres on reports *(7.1)*

Three pieces, asked for by a team that follows spending by cost centre (Controlling, a research office, third-party funding): who observes which cost centre, a report of only one team's orders, and the orders with no cost centre.

| File | What |
|---|---|
| `cost_centre_observers` (`database/freeitsm.sql`, `includes/db_verify_schema.php`, FKs in `api/system/db_verify.php`) | `cost_centre_id` -> `group_id` (`knowledge_user_groups`), unique pair, both cascade |
| `includes/services/cost_centres.php` | `observersReady()`, `observers()`, `setObservers()`, `observeAllGroups()` / `setObserveAllGroups()` (setting `cost_centre_observe_all_groups`), `observedCostCentreIds()` |
| `api/system/cost_centres.php` | the list returns `observers` per row, `observers_ready` and `observe_all`; save takes `observer_group_ids`; action `observe_all` |
| `system/cost-centres/index.php` | the Observers ticks in the Edit window, the observe-all panel |
| `includes/report_packs/blocks_purchase_orders.php` | `rpPoCostCentreClause()`, used by `rpPoScope()` and `rpPoFinishedApprovals()` |
| `includes/report_packs/blocks.php` | `rpPoCostCentreOpts()` on the four PO blocks; the `cost_centres` option source |
| `includes/services/purchase_orders.php`, `purchase-orders/index.php`, `assets/js/purchase-orders.js` | `list()` takes `cost_centre_id` `'none'`; the list's Cost centre filter, kept in the address |

**The rule the observers' view will use** - one function, so the view (portal or staff screen) cannot get it wrong:

```php
public static function observedCostCentreIds(PDO $conn, string $memberType, int $memberId): ?array
```

`null` = every cost centre (they are in an observe-all group); an array = the cost centres one of their **active** groups observes, **plus every cost centre beneath them** (walked down `parent_id`, bounded); `[]` = none. `$memberType` is `'analyst'` or `'user'` - People groups hold either. Records with **no** cost centre are never in an observer's list; only observe-all groups (and administrators) see those.

**The report blocks** - `rpPoCostCentreClause()` adds one condition to the scope every PO block already uses:

```php
$mode = $o['cc_mode'] ?? 'all';
if ($mode === 'none') return [" AND $col IS NULL", []];
if ($mode !== 'chosen') return ['', []];
$ids = array_values(array_unique(array_filter(array_map('intval', (array)($o['cost_centres'] ?? [])), fn($i) => $i > 0)));
if (!$ids) return [' AND 1 = 0', []];
```

TRAP: *chosen* with nothing ticked returns `1 = 0` - nothing, never everything. A pack meant for one team's cost centres must not quietly become every cost centre because the list was left empty.

**Design decisions (2026-12-20):** observers are **People groups** (the owner's kind of group), so they work for portal users and staff alike - the question of which the teams are is still open; **several groups per cost centre** answers "OR or AND?" either way; a parent's observer sees its children, like a parent's owner answers for its budget; the observe-all groups are a setting rather than ticking Controlling on every cost centre; *chosen* with nothing ticked fails closed. The observers' own view waits for the client's answers (which records, portal or staff, which fields).

**Feature Bingo:** card `system.cost_centre_observers` (lights when any cost centre has an observer group).

**Tests:** `tests/cost-centre-observers.php` (17) - several groups per cost centre, a parent's observer sees its child, AND as well as OR, analysts and portal users, a switched-off group counts for nothing and cannot be added, observe-all = every cost centre, removing, deleting a group cascades, the endpoint lists and saves. `tests/report-packs-po-cost-centres.php` (10) - every PO by default, ticked = it and those beneath, no cost centre, nothing ticked = nothing, the spend chart and figures follow, the choices. `tests/purchase-order-party.php` - the list's *none* filter.

## Billing details: `billTo()` (#614)

Two columns, `billing_name` VARCHAR(150) and `billing_address` VARCHAR(1000), both NULL; saved through `resolveBillingInput()` from the screen (`api/system/cost_centres.php`) and the REST API (POST / PATCH). Read by a purchase order (`PurchaseOrdersService::get()` -> `bill_to`):

```php
    public static function billTo(PDO $conn, ?int $costCentreId): ?array
    {
        if (!$costCentreId || !self::billingReady($conn)) return null;
        $st = $conn->prepare("SELECT id, code, name, parent_id, billing_name, billing_address FROM cost_centres WHERE id = ?");
        $seen = [];
        for ($id = $costCentreId; $id && !isset($seen[$id]) && count($seen) < 20; ) {
            $seen[$id] = true;
            $st->execute([$id]);
            $r = $st->fetch(PDO::FETCH_ASSOC);
            if (!$r) return null;
            if (trim((string)$r['billing_name']) !== '' || trim((string)$r['billing_address']) !== '') {
                return ['name' => $r['billing_name'], 'address' => $r['billing_address'], 'from_code' => (string)$r['code'], 'from_name' => (string)$r['name']];
            }
            $id = $r['parent_id'] !== null ? (int)$r['parent_id'] : 0;
        }
        return null;
    }
```

**TRAP: name and address come from the same cost centre.** Taking a child's name and its parent's address would print a bill-to that exists nowhere, so the walk stops at the first cost centre with either.

## Traps

- **`api/v1/lib/openapi_schemas.php` has hand-written comments.** Never round-trip it through `var_export` (`api/v1/dev/openapi_fix.php` does exactly that on write) — add schemas by text insertion. The same for `api/v1/spec.json`: a JSON re-encode isn't byte-identical.
- **Excel turns `0010` into `10` in a CSV** before FreeITSM sees it, and it can't be detected afterwards. The help steers people to the .xlsx export.

## Stage 2 — charging things to a cost centre (3.5.0)

`assets`, `contracts` and `users` each have `cost_centre_id` (FK `ON DELETE SET NULL` as a backstop, added by Database Verification). **All the rules are in `includes/cost_centre_assign.php`**, and every path goes through it:

| Function | Use |
|---|---|
| `costCentreCheck($conn, $tenantId, $value, $currentId)` | The save rule: an **active** cost centre of the record's company, or the one it already holds (so an inactive one is kept, and a save that doesn't touch it still works). Throws `ServiceError`. Another company's id reads as *unknown*. |
| `costCentreOptions($conn, $tenantId, $keepId)` | The picker list - active ones, plus `$keepId` when it's the record's current one. Served by `api/cost-centres/options.php?company_id=&keep=` (any of Assets / Contracts / Tickets, company must be reachable). |
| `costCentreRecordTenant($conn, $tenantId)` | A record's company for this purpose: NULL → Default. `cost_centres.tenant_id` is never NULL, so always compare against the effective id. |
| `costCentreByCode($conn, $tenantId, $code)` | By code (the column's collation ignores case). The asset import and the contracts API use it — **never `ctype_digit` → id**: codes like `0010` are digits too. |
| `costCentreSelectSql($conn, $table, $alias)` | `, a.cost_centre_id, (…) AS cost_centre_label` for any SELECT — NULLs before Verification. |
| `costCentreUsage($conn, $id)` | Counts per kind (assets, contracts, people, project budget lines, leases, domains). `CostCentresService::delete()` refuses while it's non-empty. *Leases had the column and foreign key but were not counted until 3.9.0, so deleting a cost centre a lease used reached the database's own refusal; domains were added with `domains.cost_centre_id` ([#188](https://github.com/edmozley/freeitsm/issues/188)) - `DomainsService::normaliseCostCentre()` follows the contracts rules, and `db_verify.php` links old domain text to a code once, like contracts.* |

Where it is wired:

- **Assets** — `AssetsService::fieldMap()` kind `cost_centre`, checked in `updateFields()` *and* `createAsset()` (where the company is known — `validateField()` has no context). `update_asset_field.php` allows it; `get_assets.php` adds `cost_centre_id` + `cost_centre_label` (and to the GROUP BY); Assets → Table column `cost_centre_label`; the import's `CORE_TARGETS` + `resolveLookups()`; REST `lifecycle.cost_centre` and `?cost_centre_id=`.
- **Contracts** — `ContractsService::costCentreFor()` returns `[id, legacy text]`: `cost_centre_id` (checked), or `cost_centre` as a **code** (the API's old field), or neither (unchanged — but moving company with the old company's cost centre is refused). The free-text column stays for text that matched nothing; choosing a cost centre clears it. The first Verification links text that equals a code in the contract's company (`$contractsCcColWasMissing`). REST keeps `cost_centre` a **string** (the code, or the old text) and adds `cost_centre_id` / `cost_centre_name`, so existing integrations don't break.
- **People** — `api/tickets/save_user.php` (the shared person editor, `includes/person_editor.php`, refills the box when the company changes), `get_person.php`, the People page (`includes/people.php`), REST `cost_centre` + `cost_centre_id` (`apiUserCostCentre()` in `api/v1/resources/users.php`).

`tests/cost-centre-assign.php` covers the rules on every service path with positive controls, in a rolled-back transaction.

**Still not built** (Daniel's original list): order cost, order date and depreciation on assets; service bookings. Domains keep their free-text `cost_centre`.

---

**See also:** [Cost centres](Cost-Centres) · [REST API: Cost centres](REST-API-Cost-Centres) · [Demo Data — Developer Guide](Demo-Data-Developer-Guide)
