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
| `logistics/index.php`, `view.php`, `help.php`, `settings/index.php`, `settings/manifest.php`, `includes/header.php` | the module's pages; the manifest declares the tabs and permissions |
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

## 7. Company scope

A shipment carries `tenant_id` (the analyst's active company when created). `load()` refuses one in a company the analyst cannot see; `addAssets()` refuses an asset of another company; each end is checked by `endOf()` - a Location through `recordLocationCheck()`, a person through `analystCanAccessUser()`.

## 8. Permissions

| Capability | What |
|---|---|
| module access | see shipments |
| `logistics.ship` | create and edit shipments, add assets, move states, record acknowledgement |
| `logistics.override` (sensitive) | change an asset while it is in transit - recorded on the shipment |
| `logistics.services`, `.purposes`, `.states` | the three settings tabs |
| `logistics.manage` | the umbrella |

## 9. Tests

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/logistics.php
```

37 checks: http(s)-only tracking pages and `{ref}`; a Transfer is Location to Location (and two different ones); a purpose fits its direction; nothing empty is dispatched; one open shipment per asset; assets only before dispatch; dispatch stamps the date and leaves the Location; THE LOCK (Location and holder refused, other fields allowed, the override recorded); no cancelling after dispatch; delivered changes nothing; no closing before receipt; on receipt the Location moves and it is recorded; the destination is then fixed; closed releases the lock and is final; to a person the asset is assigned and the Location left; acknowledgement when the purpose needs it; no closing in exception; a draft can be cancelled; Quick Track and the list's search.

## 10. Design decisions

On the design page: [Asset logistics - Design → Decisions](Asset-Logistics-Design#decisions).
