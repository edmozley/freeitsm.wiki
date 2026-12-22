# 🚚 Logistics - Developer Guide

How the Logistics module works (stage 1 of [#554](https://github.com/edmozley/freeitsm/issues/554), [design](Asset-Logistics-Design)). User side: [Logistics](Logistics).

## 1. Files

| File | What |
|---|---|
| `includes/services/logistics.php` | `LogisticsService` - every rule; the only writer of `logistics_*` |
| `includes/services/assets.php` | `assertNotInTransit()` - THE LOCK, called first by the five methods that change status, Location, holder or company |
| `includes/services/asset_merge.php` | `logistics_shipment_assets` in `REFERENCES` - a merged asset's shipments follow it |
| `api/logistics/shipments.php` | list, get, meta, quick, assets, people; save, state, add_assets, remove_asset, acknowledge (`Cap::LOGISTICS_SHIP`) |
| `api/logistics/settings.php` | services, purposes, states - each under its tab's capability |
| `includes/mcp/tools.php` (Logistics section), `tests/logistics-ai-tools.php` | the AI tools (section 9) |
| `includes/report_packs/blocks_logistics.php`, `tests/report-packs-logistics.php` | the Report Pack blocks (section 10) |
| `logistics/index.php`, `dashboard.php`, `view.php`, `help.php`, `settings/index.php`, `settings/manifest.php`, `includes/header.php` | the module's pages; the manifest declares the tabs and permissions |
| `assets/js/logistics.js`, `logistics-settings.js`, `assets/css/logistics.css` | the screens |
| `lang/en/logistics.php` | strings |
| registration | `includes/functions.php` (module registry), `waffle-menu.php`, `module-colors.php`, `capabilities.php` (`LOGISTICS_*`), `db_verify_modules.php`, `feature_bingo.php`, `lang/*/common.php` |
| `tests/logistics.php` | 37 checks, in a transaction always rolled back |

## 2. Tables

| Table | What |
|---|---|
| `logistics_services` | a courier's service: `supplier_id` (Contracts), `name`, `tracking_url` with `{ref}`, `is_default` |
| `logistics_purposes` | `direction` in / out / transfer, `needs_ack` |
| `logistics_states` | `meaning` (draft, ready, in_transit, delivered, received, exception, closed, cancelled), `asset_status_id`, `colour`, `is_default` |
| `logistics_shipments` | direction, purpose, state, mode, `from_type`/`to_type` + `_location_id` / `_user_id` / `_address`, service + supplier, `tracking_ref`, four dates, `acknowledged_datetime`, `received_applied` |
| `logistics_shipment_assets` | `(shipment_id, asset_id)`, cascade with the shipment |
| `logistics_audit` | every change, field by field |

Purposes and states are seeded by `api/system/db_verify.php` into empty tables only. The reference people see is computed, never stored: `LogisticsService::reference()` → `SHP-00042`.

## 3. States have a MEANING

Teams rename and add states; the code reads only `meaning`. The sets that matter:

```php
    /** The shipment has the asset: no change to it elsewhere until the shipment closes. */
    public const LOCKED = ['in_transit', 'delivered', 'received', 'exception'];
    /** Meanings the shipment may still be cancelled from - nothing has left yet. */
    public const CANCELLABLE = ['draft', 'ready'];
    /** Meanings in which assets may be added or taken out. */
    public const EDITABLE = ['draft', 'ready'];
```

`setState()` enforces the transitions that matter and leaves the rest free: nothing after closed or cancelled; cancelled only from CANCELLABLE ("a delivered shipment should not be cancellable" - the request); closed only from delivered or received, never from exception, only with `received_applied` when To is a Location, and only with `acknowledged_datetime` when the purpose has `needs_ack`.

## 4. THE LOCK

`AssetsService` asks before it changes an asset's status, Location, holder or company:

```php
    private static function assertNotInTransit(PDO $conn, ActorContext $ctx, int $assetId, string $what): void
    {
        require_once __DIR__ . '/logistics.php';
        if (LogisticsService::ready($conn)) LogisticsService::assertAssetFree($conn, $ctx, $assetId, $what);
    }
```

It is the first call in `updateFields()` (only when `asset_status_id` or `location_id` is in the change), `assignUser()`, `assignAnalyst()`, `unassignUser()`, `unassignAnalyst()` and `moveToCompany()`. `assertAssetFree()` decides:

```php
        if ($ctx->source === 'logistics') return;
        $sh = self::openShipmentFor($conn, $assetId);
        if (!$sh || !in_array($sh['meaning'], self::LOCKED, true)) return;
        if ($ctx->actorId > 0 && analystHasCapability($conn, $ctx->actorId, Cap::LOGISTICS_OVERRIDE)) {
            self::audit($conn, $ctx, $sh['id'], 'override', null, 'Asset #' . $assetId . ' changed while in transit: ' . $what);
            return;
        }
        throw new ServiceError('conflict', 'in_transit', 'This asset is in shipment ' . $sh['reference'] . ' (' . $sh['state'] . ') and cannot be changed until the shipment is closed.');
```

Logistics' own changes pass because `setState()` hands `AssetsService` a **clone of the context with `source = 'logistics'`**. An administrator holds every capability, so their edits pass too - and are recorded on the shipment.

**TRAP:** a new `AssetsService` method that changes one of those four must call `assertNotInTransit()` first. Two writers sit outside the service and are not locked: the CSV import's status column (`asset_import.php`) and the inventory agent's hardware fields (which never touch status, Location or holder). The import is the one to close in a later stage.

## 5. On receipt, never on dispatch

Agreed with the requester on 21 Dec: the asset record changes when the shipment reaches a **received** state, once (`received_applied`), and its Location only when the To end **is** a Location:

```php
            $applyReceipt = $m === 'received' && (int)$s['received_applied'] !== 1;
            foreach ($ids as $aid) {
                $fields = [];
                if ($to['asset_status_id'] !== null) $fields['asset_status_id'] = (int)$to['asset_status_id'];
                // ON RECEIPT, NEVER ON DISPATCH - and the Location only when To IS a Location (agreed 21 Dec).
                if ($applyReceipt && $s['to_type'] === 'location' && $s['to_location_id'] !== null) $fields['location_id'] = (int)$s['to_location_id'];
                if ($fields) AssetsService::updateFields($conn, $lx, $aid, $fields);
                if ($applyReceipt && $s['to_type'] === 'person' && $s['to_user_id'] !== null) {
                    try { AssetsService::assignUser($conn, $lx, $aid, ['user_id' => (int)$s['to_user_id']]); }
                    catch (ServiceError $e) { if ($e->errorCode !== 'conflict' && $e->errorCode !== 'already_assigned') throw $e; }
                }
            }
```

Going through `AssetsService` (not straight SQL) means the asset's own history, audit and retirement rules all apply. Once received, `saveShipment()` refuses to change the To end - the assets have already moved there.

## 6. Tracking pages

```php
    public static function trackingUrl(?string $pattern, ?string $ref): ?string
    {
        $pattern = trim((string)$pattern);
        $ref = trim((string)$ref);
        if ($pattern === '' || $ref === '' || !preg_match('~^https?://~i', $pattern)) return null;
        return str_contains($pattern, '{ref}') ? str_replace('{ref}', rawurlencode($ref), $pattern) : $pattern . rawurlencode($ref);
    }
```

**TRAP:** `saveService()` accepts only `http(s)://` patterns - the address is opened for people from FreeITSM, so `javascript:` or `data:` would run here. The reference is URL-encoded. Quick Track (`quickTrack()`) looks the reference up in the active company's shipments and builds every active service's link, for a parcel nobody has recorded yet.

## 7. The Dashboard (22 Dec 2026)

`logistics/dashboard.php` draws eight tiles and Quick Track (moved off the list so the Shipments list uses the whole screen, as Purchase orders' list does). Each tile is a count AND the list filter its link opens (`index.php?tile=<key>`). Both come from ONE condition per tile, so the number on a tile is always the number of rows the list then shows - `tests/logistics.php` checks exactly that for every tile:

```php
    private static function tileSql(string $tile): string
    {
        $m = "COALESCE(ls.meaning, 'draft')";
        switch ($tile) {
            case 'open':         return "$m NOT IN ('closed', 'cancelled')";
            case 'preparing':    return "$m IN ('draft', 'ready')";
            case 'in_transit':   return "$m = 'in_transit'";
            case 'arrived':      return "$m = 'delivered'";   // the courier says so; nobody has confirmed it yet
            case 'exception':    return "$m = 'exception'";
            case 'awaiting_ack': return "COALESCE(lp.needs_ack, 0) = 1 AND sh.acknowledged_datetime IS NULL AND $m IN ('delivered', 'received')";
            case 'overdue':      return "sh.expected_date IS NOT NULL AND sh.expected_date < UTC_DATE() AND $m IN ('draft', 'ready', 'in_transit')";
            case 'closed_30':    return "$m = 'closed' AND sh.closed_datetime >= UTC_TIMESTAMP() - INTERVAL 30 DAY";
        }
        return '1 = 0';
    }

    /** The Dashboard: every tile's count, for the active company, in one query. */
```

`dashboard()` puts every condition in one `SUM(CASE WHEN ... THEN 1 ELSE 0 END)` query over the active company; `listShipments()` adds `AND (tileSql($tile))` when `tile` is one of `TILES` (anything else is ignored). In `logistics.js` the list reads `?tile=`, unticks **Open only** (Closed in the last 30 days would otherwise always be empty), and shows **Showing: <tile> - Show all**; Show all drops the parameter with `history.replaceState`. Endpoint: `GET api/logistics/shipments.php?action=dashboard`.

## 8. The settings page and the help page

Settings follows the house settings layout (UI-Style-Guide, "Layout of a settings page"): `renderSettingsTabBar()`, a `.tab-content` per tab, a table with edit and up/down arrows, and Add/Edit in the shared `.modal`. The tab bar's buttons call `window.switchTab()` - the page must define it:

```js
    window.switchTab = function (tab) {
        document.querySelectorAll('.tabs .tab').forEach(b => b.classList.toggle('active', b.dataset.tab === tab));
        document.querySelectorAll('.tab-content').forEach(c => c.classList.toggle('active', c.id === tab + '-tab'));
        history.replaceState(null, '', '?tab=' + tab);
    };
```

**TRAP:** without `window.switchTab` the first tab shows and the others never open - the first build of this page had none, and Purposes and States looked broken. Order is swapped with the neighbour and both rows saved with `display_order` `(i+1)*10`. Nothing is deleted - **In use** is unticked instead.

`logistics/help.php` is built like `purchase-orders/help.php` (wiki Help-Page-House-Style): `$groups` of sections with their `data-cap`, every word in `lang/en/logistics.php` `help.*`, drawn by key prefix through `helpRich()` / `helpBody()`. The accent comes from `--lgx-accent` (theme.css, light and dark).

**Which suppliers are couriers (22 Dec 2026).** The service dialog's Courier list is `LogisticsService::courierSuppliers()`: active suppliers whose `supplier_type_id` is in the setting `logistics_courier_supplier_types` (system_settings, a JSON list of ids, ticked under the Couriers' services table and saved by `save_courier_types` under `logistics.services`), plus any supplier that already has a service. If no active supplier has one of those types, it returns every active supplier with `filtered: false` and the dialog says so - the list is never empty. Database Verification writes the setting once (only while it has never been written): it reuses a type called Courier/Couriers or adds one, and ticks it. **TRAP:** by type id, never by name - teams rename their types.

## 9. AI tools (MCP and Talk)

*(22 Dec 2026)* Three read-only tools in `includes/mcp/tools.php`, so an MCP client and Talk (the microphone in the header) can answer about shipments:

| Tool | Handler | Reads through |
|---|---|---|
| `search_shipments` | `mcpToolSearchShipments()` | `listShipments()` - `q`, `direction`, and `filter` = one of `TILES` (default `open`) or `all` |
| `get_shipment` | `mcpToolGetShipment()` | a reference or number (through the scoped list), else `quickTrack()` by tracking reference, then `getShipment()` |
| `logistics_attention` | `mcpToolLogisticsAttention()` | `dashboard()`, then `listShipments()` for exception, overdue, arrived, awaiting_ack |

Each is `'module' => 'logistics'` (offered only with the module) and `company_safe` - because the service scopes a non-screen read itself:

```php
    private static function companyWhere(PDO $conn, ActorContext $ctx): array
    {
        if ($ctx->source === 'ui') return ["COALESCE(sh.tenant_id, ?) = ?", [getDefaultTenantId($conn), self::tenantFor($conn, $ctx)]];
        [$sql, $args] = readerCompanySql($conn, ['analyst_id' => $ctx->actorId, 'company_scope' => $ctx->companyScope], 'sh.tenant_id');
        return ['1 = 1' . $sql, $args];
    }
```

The handlers build the reader with `mcpLogisticsReader()`: an `ActorContext` with source `'api'` and the key's company scope. **TRAP:** the screens use the company the analyst is working in, but that is a session choice - a tool falling back to it would answer a company-limited key from whatever company its analyst last switched to. `load()` checks the same scope for one shipment.

`asset_lookup` (shared with Warbot, `includes/warbot/tools.php`) adds `, in shipment SHP-00012 (In transit, locked while under way)` from `openShipmentFor()` for a reader with the Logistics module. Talk's "checking ..." labels are `lang/*/talk.php` `tools.search_shipments` / `get_shipment` / `logistics_attention`, in every locale.

Tests: `tests/logistics-ai-tools.php` makes a second ZZ company **before** anything counts companies (`tenantCount()` caches), then proves a key for every company sees both, a key for one company sees only its own (with a positive control), an empty scope sees nothing, the screen list still shows only the active company, and `asset_lookup` names the shipment (locked only once under way). `tests/logistics.php` checks the three tools on a single-company install.

## 10. Report Pack blocks

*(22 Dec 2026)* `includes/report_packs/blocks_logistics.php`, registered in `includes/report_packs/blocks.php` (handlers `lgx.*`, module `logistics`; toolbox items `lgx_*` in the **logistics** area) - and the area in `AREAS` in `assets/js/report-packs/designer.js` (**TRAP**, [Report Packs - Developer Guide](Report-Packs-Developer-Guide#traps-for-the-next-person)).

| Handler | Function | Counts |
|---|---|---|
| `lgx.kpis` | `rpLgxKpis()` | created / closed by timestamp, dispatched / arrived by date, late of judged, average days, in exception now |
| `lgx.couriers` | `rpLgxCouriers()` | shipments dispatched in the period, per courier service |
| `lgx.breakdown` | `rpLgxBreakdown()` | created in the period, by purpose (with direction) or direction |
| `lgx.trend` | `rpLgxTrend()` | created in the period, bucketed by `rpTimeBuckets()`, one series per direction |
| `lgx.delivery_times` | `rpLgxDeliveryTimes()` | arrived in the period |
| `lgx.list` | `rpLgxList()` | created in the period, or now: open / exception / overdue (the Dashboard's conditions) |

One definition of **arrived** and **late** is shared by every block, as SQL:

```php
const RP_LGX_ARRIVED = 'COALESCE(sh.delivered_date, sh.received_date)';
            SUM($A BETWEEN ? AND ? AND sh.expected_date IS NOT NULL AND $A > sh.expected_date) AS late,
            SUM($A BETWEEN ? AND ? AND sh.expected_date IS NOT NULL) AS judged,
            AVG(CASE WHEN $A BETWEEN ? AND ? AND sh.dispatched_date IS NOT NULL AND $A >= sh.dispatched_date THEN DATEDIFF($A, sh.dispatched_date) END) AS avg_days,
```

Arrived falls back to the received date because a shipment handed over in person is received without ever being "delivered". The pack's company is `rpTenantClause()` on `sh.tenant_id`, as for every block. Labels live under `reporting.packs.lgx.*` (not `logistics.*`, which a pack does not load).

Tests: `tests/report-packs-logistics.php` - six ZZ shipments in March 2001 with every figure worked out by hand (27 + the area guard); `tests/report-packs-blocks.php` runs every handler and variant and checks the module gate.

## 11. Company scope

A shipment carries `tenant_id` (the analyst's active company when created). `load()` refuses one in a company the analyst cannot see; `addAssets()` refuses an asset of another company; each end is checked by `endOf()` - a Location through `recordLocationCheck()`, a person through `analystCanAccessUser()`.

## 12. Permissions

| Capability | What |
|---|---|
| module access | see shipments |
| `logistics.ship` | create and edit shipments, add assets, move states, record acknowledgement |
| `logistics.override` (sensitive) | change an asset while it is in transit - recorded on the shipment |
| `logistics.services`, `.purposes`, `.states` | the three settings tabs |
| `logistics.manage` | the umbrella |

## 13. Tests

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/logistics.php
```

46 checks: http(s)-only tracking pages and `{ref}`; a Transfer is Location to Location (and two different ones); a purpose fits its direction; nothing empty is dispatched; one open shipment per asset; assets only before dispatch; dispatch stamps the date and leaves the Location; THE LOCK (Location and holder refused, other fields allowed, the override recorded); no cancelling after dispatch; delivered changes nothing; no closing before receipt; on receipt the Location moves and it is recorded; the destination is then fixed; closed releases the lock and is final; to a person the asset is assigned and the Location left; acknowledgement when the purpose needs it; no closing in exception; a draft can be cancelled; Quick Track and the list's search; which suppliers are couriers (only real types kept, the list filtered, an existing service's courier kept, never empty); the Dashboard (every tile counted, each tile's number equals the rows its list shows, an unknown tile ignored).

## 14. Design decisions

On the design page: [Asset logistics - Design → Decisions](Asset-Logistics-Design#decisions).
