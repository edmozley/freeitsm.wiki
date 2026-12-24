# Demo Data — Developer Guide

How the demo-data importer works, and how to add demo data for a new module. The user-facing page is [Demo Data](Demo-Data).

The design goal: **a module's sample data is a single JSON file of plain rows**, and one generic importer turns it into a correct, cross-referenced, repeatable database seed. Adding demo data should mean writing JSON — not code.

---

## 1. 📁 The files involved

Colour key: 📋 data · ⚙️ importer · 🖥️ UI · 🔌 diagnostic · 📄 docs

| | File | What it does |
|---|---|---|
| 📋 | `database/demo-data/<module>.json` | the sample rows for one module (e.g. `core.json`, `tickets.json`) |
| ⚙️ | `includes/demo_import.php` | **the engine** (6.9.0, moved out of the endpoint): `demoImportModule($conn, $module)` loads the JSON, resolves references + tokens, inserts in a transaction |
| 🔌 | `api/system/import_demo_data.php` | the Import button's endpoint - admin + CSRF checks, then `demoImportModule()` |
| ⌨️ | `scripts/demo_data_cli.php` | the same import from the command line, for unattended installs - see [Unattended install](Unattended-Install) |
| 📋 | `includes/demo_data.php` | `DEMO_MODULES`, `DEMO_BONUS_MODULES`, `demoImportOrder()`, and the per-module before/after hooks |
| 🖥️ | `system/demo-data/index.php` | the **System → Demo Data** page — one card/button per module |
| 🔌 | `api/system/debug-tools/D001_demo_core_import.php` | the *Demo Core Data Import* diagnostic (traces a failing core import) |
| 📄 | this wiki | you are here |

There is **no per-module import code** — the importer is generic. Everything specific to a module lives in its JSON.

---

## 2. The shape of a demo file

A demo file is an object of **tiers**, each tier an object of **tables**, each table a list of **rows**:

```json
{
  "tier1": {
    "departments": [
      { "_ref": "it", "name": "IT Support", "is_active": 1, "display_order": 1 }
    ]
  },
  "tier2": {
    "teams": [
      { "_ref": "servicedesk", "name": "Service Desk", "is_active": 1 }
    ]
  },
  "tier3": {
    "analyst_teams": [
      { "analyst_id": "@analysts.jsmith", "team_id": "@teams.servicedesk" }
    ]
  }
}
```

- **The table key is the real database table name.** Row fields are its columns. The importer builds the `INSERT` from whatever keys are present — so a row is just "the columns I want to set".
- **Tiers are ordering buckets**, processed `tier1 → tier5`. Their only job is dependency order: a row that references another must live in a **later** tier (or a later position in the same tier) than the row it points at. Name them for meaning if you like, but the importer only cares about order.

---

## 3. Meta fields (underscore-prefixed)

These are stripped before insert — they control the importer, they are not columns.

| Field | Purpose |
|---|---|
| `_ref` | Name this row so others can reference it. Becomes `@<table>.<ref>` (see §4). |
| `_skip_insert` + `_match_by` + `_match_value` | **Don't insert — match an existing row and map its id.** Used for the admin account: `{ "_ref": "admin", "_skip_insert": true, "_match_by": "username", "_match_value": "admin" }`. The row is looked up, its id recorded under `@<table>.<ref>`, and it is **preserved** when the table is cleared. |
| *Remove (24 Dec 2026)* | Not a JSON option: `demoRemoveModule()` (`includes/demo_import.php`, the Remove button, `api/system/import_demo_data.php` with `action=remove`) clears a pack through the same `demoClearModule()` as a re-import - `is_demo` rows only, foreign keys on, children first, one transaction. `demoBlockingModules()` now counts only links that **refuse** a delete (`RESTRICT` / `NO ACTION`): a cascading link (a major incident on a ticket) never blocks, and naming its pack sent people to remove packs that were never in the way. When no pack blocks but your own rows do, `demoRealRowsMessage()` names the table and count. `demoBeforeImport('tickets')` deletes the demo tickets' `ticket_audit` rows, as permanently deleting a ticket does. |
| `_match_demo` *(24 Dec 2026)* | **Only another module's demo row will do.** Added to a `_skip_insert` lookup, it adds `AND is_demo = 1`: `{ "_ref": "email", "_skip_insert": true, "_match_demo": true, "_match_by": "subject", "_match_value": "Email delivery delays to external recipients" }`. Use it whenever the match is on something a real row could share - a ticket's subject above all - so a demo never hangs its rows off real data. Major incidents uses it; older packs that match demo tickets by subject (Problems) predate it. |

---

## 4. Cross-references — `@table.ref`

Any string value of the form `@<table>.<ref>` is replaced with the real primary-key id of the row that declared that `_ref`, at insert time:

```json
{ "analyst_id": "@analysts.jsmith", "team_id": "@teams.servicedesk" }
```

Because ids are assigned as rows insert, **the referenced row must already have been inserted** — hence tiers. An unresolved reference throws and rolls back the whole import, so a typo fails loudly rather than writing a bad row.

> 🔑 Referencing rows in the **same** table you're currently inserting works too, as long as the target appears earlier in the list.

---

## 5. Tokens — computed values

Any string value matching one of these is expanded per row:

| Token | Expands to |
|---|---|
| `__BCRYPT:secret__` | a bcrypt hash of `secret` (demo passwords — the analysts use `__BCRYPT:demo1234__`) |
| `__RELATIVE_DATE:-60d__` | a UTC datetime N days from now; optional hours: `__RELATIVE_DATE:-60d+3h__` |
| `__RELATIVE_DATEONLY:-7d__` | a UTC date (no time) N days from now |
| `__NOW__` | the current UTC datetime |
| `__GENERATE__` | a fresh demo ticket number (tickets only) |
| `__UNIQUE__` | replaced with a `uniqid()` (embed it in a larger string) |

Relative dates are why a freshly imported ticket looks recent: **stamp demo dates relatively, never with a literal date.**

---

## 6. String → id translation for normalised tables

Some tables store a status/priority/etc. as an **id** into a lookup table, but the demo JSON is written with the human-readable **name** for legibility. The importer swaps them using a small table in `import_demo_data.php`:

```php
$lookupTranslations = [
    'tickets' => [
        ['status',   'status_id',   'ticket_statuses'],
        ['priority', 'priority_id', 'ticket_priorities'],
    ],
    // changes, tasks, status_incidents, ...
];
```

So `"status": "Open"` in `tickets.json` becomes `status_id = <id of 'Open'>`. An unknown name throws. **If your new module normalises a field into a lookup table, add a row here** — otherwise write the real `*_id` (or an `@ref`) in the JSON.

A couple of bespoke cases live near it: `morningChecks_Results` resolves `Status` via `Label` (not `name`), and `tickets` drops legacy `requester_email` / `requester_name`. Follow that pattern only if a table genuinely needs it.

---

## 7. What the importer guarantees

- **One transaction.** Any error → full rollback, nothing changes. The response is `{ success, imported: {table: count}, total }`.
- **Repeatable.** Before inserting, every table that has insertable rows loses its **previous demo rows** (`DELETE ... WHERE is_demo = 1`, reverse tier order, FK checks ON - a delete that would strand a real row fails and rolls the import back). Every inserted row is stamped `is_demo = 1`; `_skip_insert` rows are matched, never created or removed - that's how the admin account survives.
- **Primary keys.** Ids are mapped via `demoPrimaryKeyColumn()` (`includes/demo_import.php`), which defaults to `id`. Override it there for a table whose PK isn't `id` (e.g. `morningChecks_Checks` → `CheckID`), or map to `null` for a pure join table with no id worth referencing.

---

## 8. ✅ Adding demo data for a new module

1. **Write** `database/demo-data/<module>.json` — tiers, tables, rows, using `_ref` / `@refs` / tokens above. Order tables so referenced rows insert first.
2. **Allowlist it** — add `<module>` to `DEMO_MODULES` in `includes/demo_data.php` (the import refuses any module not on this list). Its position matters: `demoImportOrder()` - used by `scripts/demo_data_cli.php --all` - imports in that order, so put it after every module its `_optional` rows point at. A pack that only joins other modules' data goes in `DEMO_BONUS_MODULES` instead, so it is imported last.
3. **Add a card** for it in `system/demo-data/index.php` so it appears on the Demo Data page, with a one-line description of what it seeds.
4. **Lookup translations (only if needed)** — if the module stores a name-as-id, add its columns to `$lookupTranslations` (§6).
5. **Primary key (only if needed)** — if a table's PK isn't `id`, add it to `demoPrimaryKeyColumn()` (§7).
6. **Test** on a fresh install (a throwaway [Docker](Installation) instance is ideal): import Core Data first, then your module. Confirm the counts, and that re-importing gives a clean copy, not duplicates.

> 🔑 **Core Data first, always.** Nearly every module references analysts, teams, departments or users by `@ref`, and those refs are only in scope once `core.json` has been imported in the same database. Document any cross-module dependency in the module's Demo Data card.

If a **core** import misbehaves, the **D001 — Demo Core Data Import** debug tool (**System → Debug tools**) runs the whole thing in-process and reports table-by-table what happened, including a write-probe inside a rolled-back transaction.

---

## 8a. JSON plus a history: Consumables (5.8.0)

A stock history has to **add up** - each movement's `balance_after`, the stock on hand, a stock take's *expected* figure, a delivery's lines - so it cannot be written as JSON rows. **Consumables** is split:

| Part | Where | What |
|---|---|---|
| The catalogue | `database/demo-data/consumables.json` | types, toner custom fields and their options, 15 items, their field values - plain inserts, cleared and stamped by the importer like any module |
| The history | `demoAfterConsumables()` in `includes/demo_data.php` | stock levels, then a timeline (deliveries, uses, an adjustment, a mistake undone, two stock takes) played through `ConsumablesService` - `receiveDelivery()`, `move()`, `reverse()`, `countLine()`, `finishCount()` - so the audit and the balances are exactly what a person would have written |
| The clean-up | `demoBeforeImport()` in `includes/demo_data.php`, called by the importer **before** its own `DELETE ... WHERE is_demo = 1` | the history's rows, children first: ticket notes, bells, audit, count lines, movements `ORDER BY id DESC` (an undo is newer than what it undoes - `reverses_id` is RESTRICT), counts, deliveries, stock |

**Dating it.** The service writes `UTC_TIMESTAMP()`. After each step the hook moves every row made since the last step (`id >` a mark per table) back to that step's day - movements, audit, deliveries, counts (started and finished), count lines and the ticket notes.

**Stamping it.** At the end every row made since the hook began gets `is_demo = 1` (ticket notes only where `field_name LIKE 'Consumable%'`), plus the demo items' `consumable_stock` rows. The store is **not** demo data: it is the company's, made by `storeFor()` on first use, and a real store must survive a re-import.

**Things it borrows, never owns.** Demo people (`users.is_demo`), demo tickets of the default company (only those raised by the day of the use) and the *TechDirect* supplier from the Contracts demo - each optional. `ticket_id` and `recipient_user_id` have no foreign keys, so re-importing Tickets or Core afterwards does not fail; those uses simply point at nothing until Consumables is imported again.

**Quiet.** It runs inside `NotificationsService::duringBulk()`, so nobody's bell rings for low stock during an import. Stock takes are inserted straight into the **default** company's store, not via `startCount()`, which uses the analyst's active company. The adjustment and the stock takes need `Cap::ASSETS_CONSUMABLES_ADJUST` and are skipped without it (the importer is admin-only, and admins hold it).

**Checked by** `ConsumablesService::verify()` returning nothing after an import, and `tests/demo-data-ownership.php`.

## 8b. A code-driven module: Virtualisation

Some data only means anything once it has been through the real services. A Hyper-V estate needs the ingest (identity, placements, reviews, *not seen*), the CMDB sync (source-bound CIs and the relationships it owns) and the asset <-> CI link rules - a JSON file of finished rows would skip all of them and drift the moment one changes. So **Virtualisation** is code, not JSON:

| File | Role |
|---|---|
| `includes/demo_virtualisation.php` | `demoVirtImport()` (removes any earlier copy, then `demoVirtBuild()`), `demoVirtRemove()`, `demoVirtStatus()` |
| `api/system/demo_virtualisation.php` | GET counts; POST `action=import` / `remove` (admins only, POST only) |
| `system/demo-data/index.php` | its card, with **Import** and **Remove** (`virtDemo()`, `virtLoad()`) |
| `tests/demo-virtualisation.php` | builds it, checks the walkthrough's cases, removes it and asserts **every table is back to its count** |

It is **not** in `DEMO_MODULES`; the JSON importer never sees it.

**How it finds its own rows.** `is_demo = 1` on the rows it writes (connections, links, Proxmox / Cloud Director / vCenter VMs, assets, CIs). That alone is not enough: the Assets and CMDB JSON modules set `is_demo` on `assets`, `asset_types` and `cmdb_classes` too, and a re-import of either deletes `WHERE is_demo = 1`. So the asset types, classes and relationship types it creates also carry `DEMO_VIRT_MARK` as their description, and removal keys off that. Assets are found by their demo type, CIs by their demo class or a binding to the demo connection.

**Not one transaction.** `VirtualEstateService::submit()`, `CmdbService::deleteObject()` and the rest commit their own. So a failure part way through the build calls `demoVirtRemove()` and rethrows, and every removal step looks for what is left, so Remove can simply be run again.

**Reused, not owned.** `VirtualEstateCmdbService::suggest()` reuses a class or relationship type that already exists. Only what it created during the import (ids above the maximum before) is marked as demo, so your own *Server* class or *depends on* type is never removed.

---

## 8c. Every module covered: Problems, Purchase orders, Files, War Room (after 6.9.0)

These four packs closed the last gaps - every module now has demo data. Each one shows a pattern worth reusing.

### Using another pack's rows without writing its table

**Two packs must never write the same table**: an import clears the demo rows of every table it inserts into, so a second writer would have its rows deleted by the first (and the ownership test, `tests/demo-data-ownership.php`, fails). Purchase orders needs suppliers, which the **Contracts** pack owns - so it matches them instead of inserting them, and marks the rows that need them `_optional`:

```json
"suppliers": [
  { "_ref": "sup1", "_skip_insert": true, "_match_by": "legal_name", "_match_value": "TechDirect Solutions Ltd" }
],
...
{ "_ref": "laptops", "_optional": true, "party_type": "supplier", "supplier_id": "@suppliers.sup1", ... }
```

Without the Contracts demo the match finds nothing, `@suppliers.sup1` does not resolve, and those POs are left out - the four POs with a one-off organisation (`party_type: other`) always import. Problems links to the Tickets demo's incidents the same way (`_skip_insert` on `tickets.subject`, `_optional` on each `problem_tickets` row).

### Values known only after insert: `demoAfterImport()`

A problem's number is `PRB-` and its id, so it is set once the rows are in (`includes/demo_data.php`):

```php
if ($module === 'problems') {
    $conn->exec("UPDATE problems SET problem_number = CONCAT('PRB-', LPAD(id, 5, '0')) WHERE is_demo = 1 AND problem_number IS NULL");
    return;
}
```

Purchase order numbers come from the **shared NumberingEngine**, so they follow the install's own format and use its counter - a demo PO can never take a number a real one will want. `demoAfterPurchaseOrders()` calls `NumberingEngine::issueIfReady()` for each demo PO, oldest first, then writes the history row registering would have written. The engine opens no transaction of its own, so it is safe inside the import's. A re-import deletes the demo POs but not the counter, so the numbers carry on - as they would after a real deletion.

Status (both modules) and priority (Problems) are written by **name** and translated by `$lookupTranslations` in `includes/demo_import.php` - the `problems` and `purchase_orders` entries.

### Real files: Files

Folders and permissions are plain JSON (`files.json`). The **documents** are real files in `database/demo-data/files/<folder name>/`, stored by `demoAfterFiles()` through `filesStoreLocalFile()` - the path an upload takes - so each has stored bytes, a SHA-256 fingerprint, a version and history. A file named `<name> (v1).<ext>` is stored first under `<name>.<ext>`, then the file itself on top of it, so one document shows a version history. Everything made is stamped `is_demo = 1` by id above a mark taken first (`files_items`, `files_versions`, `files_audit`), and dated back over the last six weeks.

Stored bytes live outside the database, so the clean-up has to remove them too - `demoBeforeFiles()`, called by `demoBeforeImport()`:

```php
$paths = $conn->query("SELECT v.storage_path FROM files_versions v JOIN files_items i ON i.id = v.item_id WHERE i.is_demo = 1")->fetchAll(PDO::FETCH_COLUMN);
$conn->exec("DELETE FROM files_audit WHERE is_demo = 1");
$conn->exec("DELETE FROM files_items WHERE is_demo = 1");
foreach ($paths as $p) {
    try { filesPurgeBytesIfUnused($conn, (string)$p); }
    catch (Throwable $e) { error_log('demo files: could not remove stored bytes ' . $p . ': ' . $e->getMessage()); }
}
```

`filesPurgeBytesIfUnused()` deletes a stored copy only when nothing else points at it. Files gives an administrator no automatic access, so the pack grants the `admin` account Full control on its four folders - otherwise the person evaluating the demo could not see the restricted one.

> ⚠️ **TRAP:** if an import rolls back after `demoAfterFiles()` has stored bytes, those bytes stay on disk with nothing pointing at them. Harmless, and Files' storage check reports orphans like any other - but it is why the clean-up never assumes the stored file is there.

### War Room: what is never seeded

Team channels (one per team) and direct messages (one per pair) are unique, and a real person may already have opened one for a demo team or pair - so the War Room pack seeds only two public **custom** rooms, with members, messages, reactions and pins.

### The `is_demo` columns

Every table a pack inserts into needs `is_demo` - the importer's only way to tell its rows from yours. These packs added it to `problems`, `problem_notes`, `problem_tickets`, `problem_audit`, the five `warroom_*` tables they write, `files_folders`, `files_items`, `files_versions`, `files_audit` and `files_permissions` (and the old System Wiki's `wiki_*` tables, before that module was marked for retirement - its PowerShell scanner is being removed in favour of the PHP [Engineering wiki](Engineering-Wiki-Scanner-Developer-Guide)). Tables no pack writes - logs, settings, lookup lists, caches - do not need it, and `tests/demo-data-ownership.php` checks the ones that do.

## 9. Worked example — the RBAC seed (#48)

`core.json` seeds a realistic role-based-access example purely as data — no importer changes were needed, which is the whole point of the generic design. It:

- sets demo analysts non-admin with `can_access_all_modules = 0`;
- gives the **Escalation Team** `can_access_all_modules = 1` and an *Escalation Team* `rbac_role` holding **every** capability (`rbac_role_capabilities`, one row per key from `capAll()`);
- scopes the **Service Desk** team to a 12-module subset via `team_modules`, with a **blank** *Service Desk* role;
- links roles to teams via `rbac_team_roles`.

All of it is `@ref` wiring across `rbac_roles`, `rbac_role_capabilities`, `rbac_team_roles`, `team_modules`, `teams` and `analysts` — a good template for any permissions-related demo. See the [Demo Data](Demo-Data#the-role-based-access-example) user page for what it looks like in the UI.

---

## 10. From the command line (6.9.0)

`scripts/demo_data_cli.php` imports demo data with no browser - for hosted demos, Docker images and test servers. The user-facing page is [Unattended install](Unattended-Install). The design points:

**One importer.** The import used to live inline in `api/system/import_demo_data.php`. In 6.9.0 it moved, unchanged, into `includes/demo_import.php` as `demoImportModule()`; the endpoint keeps its admin and CSRF checks and calls it, and so does the script. A deploy script therefore cannot produce different data from the button - `tests/demo-data-cli.php` fails if the endpoint grows an importer of its own again.

```php
// api/system/import_demo_data.php (after the admin, CSRF and module checks)
$result = demoImportModule(connectToDatabase(), $module);
```

**One order.** `--all` imports `demoImportOrder()`: Core, then `DEMO_MODULES` in order, then the bonus packs (`DEMO_BONUS_MODULES`: software installations, dashboards), then the virtualisation demo, which is code rather than JSON and goes through `demoVirtImport()` with `ActorContext::system('Demo data (command line)')`.

```php
function demoImportOrder(): array {
    $main = array_values(array_filter(DEMO_MODULES, function ($m) {
        return $m !== 'core' && !in_array($m, DEMO_BONUS_MODULES, true);
    }));
    return array_merge(['core'], $main, DEMO_BONUS_MODULES);
}
```

**Idempotent, not replacing.** `--all` skips modules whose `demoRowCount()` is above zero, so a deploy can run it every time. It never tries to replace everything: re-importing Core while other modules' demo rows point at it is refused by the foreign keys (deliberately left on, §7), so a "replace all" would fail at the first step. `--module=x` replaces one module, as the button does.

**Safety:** preview is the default (`--apply` to change anything), the first statement refuses anything but `PHP_SAPI === 'cli'`, and `scripts/` is denied by `.htaccess`, `web.config` and the nginx sample - see [Web exposure tests](Developer-Tests-Web-Exposure).

| Test | What it proves |
|---|---|
| `tests/demo-data-cli.php` | static: the CLI guard is the first statement, preview is the default, both the button and the script use `demoImportModule()`, `--all` covers every module once (Core first, bonus packs last, dependencies in order) |
| `tests/demo-data-cli.php --run` | against an install: status and preview run, the preview changes nothing, bad arguments exit 2; with `FREEITSM_TEST_URL` set, the web server refuses the script |

The full fresh-install run was checked by hand on a throwaway database (empty database, then `db_verify_cli.php --apply`, then `demo_data_cli.php --all --apply`: 26 imports, about 2,700 rows, about 2 seconds; a second run imports nothing).
