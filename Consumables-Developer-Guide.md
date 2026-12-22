# 🛠️ Consumables - Developer Guide

The internals of [Assets → Consumables](Consumables) (5.8.0). Design and decisions: [Consumables - design](Consumables-Design).

**In one sentence:** one service, `ConsumablesService`, is the only writer of eleven tables; stock is an append-only ledger with a running total kept in step inside the same locked transaction, and every other feature - tickets, Watchtower, the bell, Forms, stock takes - reads or writes through that service.

---

## 1. 📁 Files

| File | What |
|---|---|
| 🟣 `includes/services/consumables.php` | `ConsumablesService` - items, types, the ledger (`move()`, `reverse()`), low stock (`checkLow()`), stock takes, the differences report, `verify()` |
| 🟣 `api/assets/consumables.php` | GET `list`, `item`, `meta`, `movements`, `people`, `counts`, `count`, `differences`, `verify`; POST `save_item`, `save_type`, `move`, `reverse`, `count_start`, `count_line`, `count_finish`, `count_cancel` |
| 🟣 `asset-management/consumables/index.php` + `assets/js/consumables.js` | The list, the item panel, the dialogs; `?item=`, `?status=low`, `?ticket=` |
| 🟣 `asset-management/consumables/deliveries.php` | Deliveries: the list, New (lines), one delivery with its Documents panel (inline script) |
| 🟣 `asset-management/consumables/stocktake.php` | Stock takes (inline script) |
| 🟣 `asset-management/consumables/report.php` | Differences, with an SVG chart drawn in the page - no library |
| 🎨 `assets/css/consumables.css` | All three pages; theme tokens only |
| 🟣 `asset-management/settings/index.php`, `manifest.php` | The Consumables tab; `Cap::ASSETS_CONSUMABLES` (the tab) and the `actions` entry for `Cap::ASSETS_CONSUMABLES_ADJUST` |
| 🟣 `includes/capabilities.php` | The two caps |
| 🟣 `includes/services/record_fields.php` | A third entity, `consumable`, scoped by `consumable_type_id` |
| 🟣 `system/custom-fields/index.php`, `api/system/custom_fields.php` | The Consumables tab, with a type per field |
| 🟣 `assets/js/inbox.js`, `lang/*/tickets.php` | **Link to... → Consumables** opens `consumables/?ticket=N` |
| 🟣 `includes/watchtower_queries.php`, `watchtower/index.php` | **Low stock** on the Assets card |
| 🟣 `includes/services/notifications.php`, `includes/entity_links.php` | `consumable.low_stock`; entity `consumable` → `asset-management/consumables/?item=N` |
| 🟣 `forms/fill.php` | Reads a Reorder hand-over from `sessionStorage` |
| 🗄️ `database/freeitsm.sql`, `includes/db_verify_schema.php`, `api/system/db_verify.php`, `includes/db_verify_indexes.php` (generated), `includes/db_verify_modules.php`, `includes/analyst_lifecycle.php` | The tables, keys, module and lifecycle rows |
| 🧪 `tests/consumables.php` | 37 checks on the ledger's rules |

## 2. 🗄️ The tables

| Table | Holds |
|---|---|
| `consumable_types` | Types; retired (`is_active = 0`), never deleted |
| `consumable_stores` | A store per company (`tenant_id`); `location_id` waits for stores per site |
| `consumable_items` | Items: company, type, name, part number, unit, supplier, `unit_cost`, notes |
| `consumable_stock` | `UNIQUE (item_id, store_id)`: `on_hand`, `min_level`, `reorder_point`, `low_notified_datetime` |
| `consumable_deliveries` | One order: store, company (`tenant_id`, for the documents' scope), supplier, `order_ref` (optional), invoice number and date, `received_date`, note |
| `consumable_movements` | **The ledger** - see below; a receipt (and its undo) carries `delivery_id` |
| `consumable_counts`, `consumable_count_lines` | Stock takes; per item `expected`, `counted`, `difference`, `unit_cost`, `value_difference`, `movement_id` |
| `consumable_audit` | Field-by-field changes to items, types and stock takes |
| `consumable_fields`, `consumable_field_options`, `consumable_field_values` | Custom fields (TypedFields) |

```sql
CREATE TABLE IF NOT EXISTS `consumable_movements` (
    `id`                INT NOT NULL AUTO_INCREMENT,
    `item_id`           INT NOT NULL,
    `store_id`          INT NOT NULL,
    `kind`              VARCHAR(12) NOT NULL,    -- receive | issue | return | adjust | count | reverse
    `quantity`          INT NOT NULL,            -- signed: + into the store, - out of it
    `balance_after`     INT NOT NULL,
    `unit_cost`         DECIMAL(12,2) NULL,      -- valued at this, for ever
    `ticket_id`, `recipient_user_id`, `supplier_id`, `invoice_ref`, `invoice_date`, `reason`,
    `reverses_id`       INT NULL,                -- the movement this one undoes
    `count_id`          INT NULL,                -- the stock take that posted it
    `analyst_id`        INT NULL,
    `source`            VARCHAR(20) NOT NULL DEFAULT 'app',   -- app | ticket | api
    `created_datetime`  DATETIME NOT NULL,       -- UTC
    UNIQUE KEY `uq_consumable_movements_reverses` (`reverses_id`),   -- undone once, never twice
    ...
);
```

The ledger's foreign keys are **RESTRICT**: an item or a store with history is retired, never deleted - deleting would take the books with it.

## 3. 📒 The ledger's rules

**TRAP: nothing updates or deletes a movement.** Not the service, not the API, not a migration. A mistake is undone with `reverse()`, which writes the opposite quantity with `reverses_id` pointing back; the unique key makes a second undo impossible even under a race.

Every change of stock goes the same way:

```php
$owns = !$conn->inTransaction();
if ($owns) $conn->beginTransaction();
$s = self::lockStock($conn, $itemId, $store);        // INSERT IGNORE, then SELECT ... FOR UPDATE
$after = (int)$s['on_hand'] + $signed;
if ($after < 0) throw new ServiceError('conflict', 'not_enough', 'Only ' . (int)$s['on_hand'] . ' in stock.');
$mid = self::insertMovement($conn, $ctx, [... 'quantity' => $signed, 'balance_after' => $after, 'unit_cost' => $cost ...]);
$conn->prepare("UPDATE consumable_stock SET on_hand = ? ... WHERE id = ?")->execute([$after, $s['id']]);
if ($owns) $conn->commit();
```

- **Locked**: two analysts issuing the last toner at once - the second waits, then sees 0 and is refused.
- **Never below zero** (Ed): the check is on the locked figure.
- **`balance_after`** lets anybody audit a single item's history line by line; the test checks it adds up.
- **`verify()`** returns every stock row whose `on_hand` differs from `SUM(quantity)` of its ledger. It never fixes anything; it is for the API's `?action=verify`, the tests, and anybody wondering.
- **Price**: a receipt with a unit cost different from the item's updates the item's `unit_cost` (recorded in `consumable_audit`) - Ed: value at the latest receipt. Every movement stores the cost it was valued at.

## 3b. 📦 Deliveries

**Every receipt belongs to a delivery.** `move('receive', ...)` without a `delivery_id` makes a one-line delivery inside its own transaction (`newDelivery()`); `receiveDelivery()` makes the delivery and calls `move()` per line with its `delivery_id`. The API's `move` action **unsets** `delivery_id`, so a browser cannot attach a receipt to somebody else's delivery - only `receive_delivery` creates that link.

```php
public static function receiveDelivery(PDO $conn, ActorContext $ctx, array $in): array
// lines [{item_id, quantity, unit_cost}] - every line's item, company, quantity and price is
// checked BEFORE anything is written, so a bad line never leaves half a delivery booked in -
// even when the caller holds the transaction (the test does) and cannot roll back.
```

- **One company per delivery**: every item must belong to the same company, whose store it goes into.
- **`reverseDelivery()`** reverses every receipt on it not already reversed, with one reason, all or nothing; each undo keeps the `delivery_id`, so a delivery's page shows both.
- **`saveDelivery()`** changes supplier, order number, invoice, dates and note, recording each change in `consumable_audit.delivery_id`.
- **Documents**: `documentEntityRegistry()['consumable_delivery']` - `can` checks the delivery's company with `analystCanAccessTenant()`, `filter` is `activeTenantFilter()` on `consumable_deliveries.tenant_id`, `title_sql` falls back to *Delivery #N* when there is no order number. The page calls `renderDocumentsPanel('consumable_delivery', $id)`; nothing else was needed.

## 3c. 🎫 Using consumables on tickets, and asking for them on forms

- **`ConsumablesService::ticketItems($ticketId)`** - the active items of the TICKET's company (not the analyst's active one) with on hand; `?action=ticket_items`. The right-click flyout `#ctxConsumablesSubmenu` (`populateContextConsumablesSubmenu()` in `inbox.js`) draws them and calls `FreeitsmSelectSearch.filterList(sub, ..., {cap: 10, always: true})` - `always` is new: the search box whatever the length. `select-search.js` is only loaded on multi-company pages, so `ensureSelectSearch()` fetches it the first time the menu needs it.
- **`issueToTicket($ticketId, $itemId, $qty)`** - `move('issue')` against the ticket, to `tickets.user_id`, `source = 'ticket'`; `POST action=issue_to_ticket`.
- **`move()` refuses an item from another company's stock than the ticket's** (`ticketTenant()`, NULL = Default) - a ticket only ever takes from its own company's store, whichever door was used.
- **`forTicket($ticketId)`** - `issued`: the ticket's issue / return / reverse movements; `requested`: the items named by a `lookup` answer on the `consumable` source in a form submission for the ticket (`form_submissions.ticket_id`, or `ticket_forms.submission_id`), each with `issued_here`. `loadTicketConsumables()` draws both in `#stripConsumablePills`; the ✕ on a used one calls `reverse` with a reason from `showConfirm({textarea})`.
- **Forms**: `FormsService::LOOKUP_SOURCES['consumable']` - `consumable_items`, label `name`, search `name` + `part_number`, `tenant_col` `tenant_id`, `where` `is_active = 1`, `portal_safe` true (item names are what a customer asks for). The builder's `LOOKUP_SOURCES` list and the AI form generator's prompt name it too. A lookup answer is stored `{"id", "label"}`, so a request keeps saying what was asked for even if the item is renamed.
- **Asking never moves stock** - deliberately no workflow or form action that issues: "issued" means a person handed it over.

## 4. 🔐 Who may do what

| Action | Check |
|---|---|
| Read anything | `requireModuleAccessJson('assets')` |
| Items, receive, issue, return, undo those, counting a line | plus `requireModuleWriteJson('assets')` (read-only Assets cannot) |
| Types | plus `requireCapabilityJson(Cap::ASSETS_CONSUMABLES)` |
| Adjust, undo an adjustment, **finish a stock take** | `Cap::ASSETS_CONSUMABLES_ADJUST` - checked **in the service** (`mayAdjust()`), so it holds whatever calls it |

`ASSETS_CONSUMABLES_ADJUST` is declared in the manifest's `actions` with **no `restrict`**: an always-restricted everyday-work capability. Administrators hold it (`is_admin` holds every capability); anybody else needs a role with it - System → Roles shows it as *Adjust consumable stock and finish stock takes*, sensitive.

Company scope: items carry `tenant_id`; lists use `activeTenantFilter()`; one item is checked with `analystCanAccessTenant()`; a ticket with `analystCanAccessTicket()`; a person with `analystCanAccessUser()`.

## 5. 🔔 Low stock

`checkLow()` runs after every movement and every save, and never stops the movement that caused it (it catches and logs):

- at or below `reorder_point` and `low_notified_datetime IS NULL` → notify everyone in `consumables_low_notify` (a list of analyst ids, ticked in Settings), then set it;
- above `reorder_point` → clear it, so the next dip tells again.

Watchtower's number is `ConsumablesService::lowCount()` - the same `listItems(['status' => 'low'])` the link opens, so the count and the list agree (the rule from [Watchtower links](Watchtower-Links-Developer-Guide)).

## 6. 🎫 From a ticket

`inbox.js` adds **Consumables** to **Link to...** (`linkAddChoose('consumables')`), opening `asset-management/consumables/?ticket=N` in a new tab. The page resolves the ticket on the server (`analystCanAccessTicket()`, its number, subject and requester `tickets.user_id`) and hands it to the script as `CONSUMABLES.ticket`; the rows get **Issue**, and the dialog sends `ticket_id`, the requester as `recipient_user_id`, and `source: 'ticket'`. `ticketNote()` writes a `ticket_audit` line (*Consumable issued*: "1 x USB mouse to Sam Taylor").

## 7. 🧾 Reorder

Settings stores `consumables_reorder_form` (a form id) and `consumables_reorder_map` (JSON `{item, part_number, supplier, quantity, unit_cost, note}` → form field ids), chosen from drop-downs - nothing typed. **Reorder**:

```js
const target = Math.max(item.reorder_point || 0, item.min_level || 0, 1) * 2;
const suggest = Math.max(1, target - item.on_hand);
sessionStorage.setItem('freeitsm.formPrefill.' + formId, JSON.stringify(answers));   // {field id: value}
location.href = '../../forms/fill.php?id=' + formId;
```

`forms/fill.php` (`loadForm()`) reads that key once, deletes it, and hands it to the existing `applyDraftValues()` - the function drafts already use. Same tab on purpose: `sessionStorage` does not follow a link opened with `noopener`.

## 8. 📋 Stock takes

- `startCount()` - one open stock take per store.
- `countLine()` - **expected is what the ledger says at that moment**; `difference = counted - expected` and its value are fixed then. Counting again replaces the line; both are in `consumable_audit`.
- `finishCount()` - posts each non-zero difference as a `count` movement. It posts the **difference**, not the counted figure, so stock issued between counting and finishing still comes out right. Clamped at zero (the movement's quantity is what actually changed; the reason keeps expected and counted).
- `differences()` - finished stock takes only; by month (built in **UTC with `DateTimeImmutable`** - `strtotime()` in the server's zone gave one month twice and lost another across summer time) and by item, losses and gains summed separately.

## 9. 🧩 Custom fields

`RecordFieldsService::ENTITIES['consumable']` with `scope_col => 'consumable_type_id'` (NULL = every type). `fieldsFor($conn, 'consumable', $typeId)` returns the shared fields plus that type's; `saveItem()` drops answers for fields the item's type does not have, and `write()` records each change in `consumable_audit`. The person entity's company scope works as before (`scope_col => 'tenant_id'`); `tests/record-fields.php` still passes.

## 11. 🏬 Stores and transfers (#594)

A company has a **first store** (`storeFor()` makes it, as it always has) and, since [#594](https://github.com/edmozley/freeitsm/issues/594), one more per office. Nothing new was needed in the ledger's shape - every stock row, movement, delivery and stock take already named its store. What was added:

| Piece | Where |
|---|---|
| `consumable_stores.location_id` (was unused), `UNIQUE (tenant_id, location_id)` | one store per System → Locations location |
| `consumable_movements.transfer_id` + kind `transfer` | the other half of a transfer, both ways |
| `storesReady()`, `stores()`, `storesFor()`, `multiStore()`, `pickStore()`, `saveStore()` | the stores, and the one check every store id goes through |
| `transfer()`, `reverseTransfer()` | moving stock between stores, and undoing it |
| `ticketStore()`, `ticketStoreMode()` | which store a ticket's items come from (`system_settings.consumables_ticket_store`: `location` default, or `first`) |
| `store_id` on `move()`, `receiveDelivery()`, `startCount()`, `issueToTicket()`, `saveItem()` (`levels[]`) | where it happens; **none = the first store**, which is what every caller got before |
| `store` filter on `listItems()`, `deliveries()`, `counts()`, `differences()` | 0 = every store of the company |

### Every store id goes through `pickStore()`

```php
    public static function pickStore(PDO $conn, int $tenantId, $storeId): int
    {
        $id = is_numeric($storeId) ? (int)$storeId : 0;
        if ($id <= 0) return self::storeFor($conn, $tenantId);
        $st = $conn->prepare("SELECT id FROM consumable_stores WHERE id = ? AND tenant_id = ? AND is_active = 1");
        $st->execute([$id, $tenantId]);
        if (!$st->fetchColumn()) throw new ServiceError('validation', 'invalid_field', 'That store does not exist, or is switched off.');
        return $id;
    }
```

The tenant is the **item's** (or the ticket's), never the analyst's - so a store of another company, or one switched off, is refused whatever a screen sends. "Nothing" means the first store, which is why an install with one store - and every existing caller (the PO line items into stock, demo data, the API without `store_id`) - behaves exactly as before.

### "All stores" adds up, and is low when any store is

```php
               LEFT JOIN " . ($all
                   // #594: every store of the company, added up; the item is low when ANY store is.
                   ? "(SELECT k.item_id, SUM(k.on_hand) AS on_hand, NULL AS min_level, NULL AS reorder_point,
                              SUM(CASE WHEN k.reorder_point IS NOT NULL AND k.on_hand <= k.reorder_point THEN 1 ELSE 0 END) AS low_stores
                         FROM consumable_stock k JOIN consumable_stores ks ON ks.id = k.store_id AND ks.tenant_id = ?
                        GROUP BY k.item_id) s ON s.item_id = i.id"
                   : "consumable_stock s ON s.item_id = i.id AND s.store_id = ?") . "
```

A total compared with one store's reorder point would mean nothing, so the aggregate carries `low_stores` instead and `itemRow()` reads it. `$all` is only true when the company has more than one active store - with one, the old single-store join runs.

### A transfer is two movements that point at each other

```php
            // TRAP: lock in id order whichever way the stock goes, or A->B and B->A at the same moment deadlock.
            $rows = [];
            foreach ([min($from, $to), max($from, $to)] as $sid) $rows[$sid] = self::lockStock($conn, $itemId, $sid);
            ...
            $outId = self::insertMovement($conn, $ctx, ['item_id' => $itemId, 'store_id' => $from, 'kind' => 'transfer', 'quantity' => -$qty, ...]);
            $inId = self::insertMovement($conn, $ctx, ['item_id' => $itemId, 'store_id' => $to, 'kind' => 'transfer', 'quantity' => $qty, ..., 'transfer_id' => $outId]);
            $conn->prepare("UPDATE consumable_movements SET transfer_id = ? WHERE id = ?")->execute([$inId, $outId]);   // the pair, both ways
```

Both at the item's unit cost, so the value leaves one store and arrives in the other and the company's figures do not move. The ledger stays append-only: setting `transfer_id` on the first half is the only update, inside the same transaction, before anything else can read it.

**Undo:** `reverse()` hands a `transfer` to `reverseTransfer()`, which writes a `reverse` for **both** halves in one transaction (locked in id order again) - refusing if the destination no longer holds what arrived. Undoing one half alone would leave stock in two places or none.

### A ticket's store: up the location tree

`ticketStore()` reads the ticket's `location_id` and walks `asset_locations.parent_id` until it meets a location that has an active store - Floor 2 → Building A → Cottbus - else the first store. With `consumables_ticket_store = first`, or one store, it returns the first store straight away. The right-click flyout (`assets/js/inbox.js`) shows *From Cottbus* and sends that store with the issue, so the item comes from the store that was listed.

### Screens mention stores only when there are several

`meta` carries `stores`, `multi_store` and every open stock take; the list's filter, the dialogs' Store field, the per-store table and level inputs, the Deliveries column, the Stock take picker and the Report filter all hide while `multi_store` is false. Levels are saved as `levels: [{store_id, min_level, reorder_point}]`; the history names the store (`reorder_point (Cottbus)`) once there is more than one.

### Traps

- **Lock two stock rows in id order** (transfer and its undo) - see above.
- **A comment on the same line as an index in `freeitsm.sql` becomes part of the index** - the generator reads to the end of the line, and Database Verification then reported "duplicate rows" for an index that could not be built. See [Code Traps](Code-Traps).
- **A store is never deleted** - movements, deliveries and stock takes point at it for ever.

### Decisions

On the design page: [Consumables - a store per office → Decisions](Consumable-Stores-Per-Office-Design#decisions).

## 10. 🧪 Tests

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/consumables.php
FREEITSM_TEST_DATABASE=<throwaway db> php tests/consumable-stores.php
```

`tests/consumable-stores.php` (#594) - 43 checks, also always rolled back: one store changes nothing; a store needs a name and a location and a location has one; every action names its store and an issue is limited to that store's stock; All stores adds up; levels and Low per store, the alert and the history naming the store; transfers (two linked movements, the total unchanged, refused beyond the store's stock or to itself, undone together and once); a store holding stock cannot be switched off and a switched-off one takes nothing in; a ticket's store by location, up the tree, or the first (the setting); stock takes per store; a delivery at a store and the lists per store; the report per store; the ledger adds up at the end.

57 checks, in a transaction that is always rolled back - including using one on a ticket (to its requester, listed as used, another company's item refused) and a form's lookup asking for one (listed, no stock moved, marked used once used), and deliveries: three lines booked in as one delivery with its order number and value, the order number from the item's side, all or nothing, a single Receive making its own delivery, the order number optional, a header change recorded, documents registered, the list finding a delivery by an item on it, and undoing a whole delivery once: fields per type and their history; receive, issue, the new price; too many refused; 0 and negatives refused; adjust needs the permission and a reason; undo once, an undo cannot be undone, the original never changes; the bell once per dip and again after recovering; one stock take at a time, expected/counted/difference/value, finishing posts the difference with stock issued in between, a stock take's posting cannot be undone, the report; on hand equals the ledger, `verify()` is clean, and `balance_after` adds up line by line.

## Related pages

- [Consumables](Consumables) · [Consumables - design](Consumables-Design)
- [Watchtower links - Developer Guide](Watchtower-Links-Developer-Guide) · [Custom fields - Developer Guide](Custom-Fields-Companies-People-Developer-Guide)
