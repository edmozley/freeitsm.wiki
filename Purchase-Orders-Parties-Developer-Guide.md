# Purchase orders: organisations, contacts and statuses per company - developer guide

*Discussion [#603](https://github.com/edmozley/freeitsm/discussions/603), parts 1 and 4 - built 23 December 2026.* The user's view: [Purchase orders](Purchase-Orders#contacts-and-other-organisations) · [Contracts -> Contact roles](Contracts#contact-roles). Why it is shaped this way: [the design and its decisions](Pur}-Orders-Parties-And-Workflow-Design).

Three pieces, each in its own commit:

| Piece | Commit | Where |
|---|---|---|
| Statuses per company (answer 2a) | `b4361ca7` | `PurchaseOrdersService::statuses() / statusesFor() / statusIdFor() / hideStatus()` |
| Dashboard tiles you choose | `b4361ca7` | `PurchaseOrdersService::DASHBOARD_TILES`, `dashboard()` |
| Contacts and other organisations (answer 1a) | `98a7d828` | `PurchaseOrderParties` (`includes/services/purchase_order_parties.php`), `includes/contact_roles.php` |

---

## 1. Statuses per company

One shared list, tailored per company - the **add + hide** model ticket types and asset statuses already use:

- `purchase_order_statuses.tenant_id` - `NULL` = shared by every company; set = that company's own.
- `tenant_config_hidden` rows with `entity_type = 'po_status'` - a company that does not use a shared status.

`statuses()` returns every row with both facts on it, so a screen can filter without asking again:

```php
    /**
     * Every status. Discussion #603 (answer 2a - one shared list, tailored per company): each
     * also says whose it is (tenant_id: NULL = shared by every company, set = one company's own)
     * and which companies hide it (hidden_in - a shared one only, kept in tenant_config_hidden
     * as entity_type 'po_status', the add + hide model ticket types and asset statuses use).
     * statusesFor() is one company's list.
     */
    public static function statuses(PDO $conn, bool $activeOnly = false): array
    {
        $own = self::statusCompaniesReady($conn);
        try {
            $rows = $conn->query("SELECT id, name, stage, colour, is_default, display_order, is_active" . ($own ? ', tenant_id' : ', NULL AS tenant_id') . ",
                                         (SELECT COUNT(*) FROM purchase_orders po WHERE po.status_id = s.id) AS in_use
                                    FROM purchase_order_statuses s ORDER BY display_order, id")->fetchAll(PDO::FETCH_ASSOC);
        } catch (Throwable $e) {
            return [];
        }
        $hidden = [];
        if ($own) {
            try {
                foreach ($conn->query("SELECT entity_id, tenant_id FROM tenant_config_hidden WHERE entity_type = 'po_status'")->fetchAll(PDO::FETCH_ASSOC) as $h) {
                    $hidden[(int)$h['entity_id']][] = (int)$h['tenant_id'];
                }
            } catch (Throwable $e) { /* no hide layer yet: nothing hidden */ }
        }
        $out = [];
        foreach ($rows as $r) {
            if ($activeOnly && !(int)$r['is_active']) continue;
            $out[] = ['id' => (int)$r['id'], 'name' => $r['name'], 'stage' => $r['stage'], 'colour' => $r['colour'],
                      'is_default' => (bool)$r['is_default'], 'display_order' => (int)$r['display_order'],
                      'is_active' => (bool)$r['is_active'], 'in_use' => (int)$r['in_use'],
                      'tenant_id' => $r['tenant_id'] !== null ? (int)$r['tenant_id'] : null,
                      'hidden_in' => $hidden[(int)$r['id']] ?? []];
        }
        return $out;
    }
```

`statusesFor()` is ONE company's list. Single-company installs get the whole list, exactly as before:

```php
    /**
     * The statuses ONE company uses (#603): the shared ones it has not hidden, and its own.
     * TRAP: every status a PO is MOVED to (send -> Ordered, receiving, approvals, a new PO's
     * default) comes from here with the PO's company - never the first row of the whole table,
     * or a company that hid "Ordered" for its own "Placed with supplier" gets the shared one.
     *
     * @param ?int $tenantId  the PO's company; null = the Default company
     * @param ?int $keep  a status that stays in the list although hidden - the one the PO has now
     */
    public static function statusesFor(PDO $conn, ?int $tenantId, bool $activeOnly = true, ?int $keep = null): array
    {
        $all = self::statuses($conn, $activeOnly);
        if (!isMultiTenant($conn)) return $all;   // one company: the whole list, as before
        $tid = $tenantId ?: getDefaultTenantId($conn);
        return array_values(array_filter($all, function ($s) use ($tid, $keep) {
            if ($keep && $s['id'] === $keep) return true;
            return $s['tenant_id'] === null ? !in_array($tid, $s['hidden_in'], true) : $s['tenant_id'] === $tid;
        }));
    }
```

**TRAP:** every status a PO is *moved* to goes through it, with the PO's company. Before, four places asked for "the first active status with this meaning" from the whole table - so a company that hid *Ordered* for its own *Placed with supplier* would still have been sent to the shared one. Now:

```php
    /** The first status in use with this meaning in a PO's company, or null when it has none. */
    public static function statusIdFor(PDO $conn, string $stage, ?int $tenantId): ?int
    {
        foreach (self::statusesFor($conn, $tenantId) as $s) if ($s['stage'] === $stage) return $s['id'];
        return null;
    }

    /** A new PO's status: the default, else the company's first (#603: a company may hide the default). */
    private static function defaultStatusId(PDO $conn, ?int $tenantId = null): ?int
    {
        $list = self::statusesFor($conn, $tenantId);
        foreach ($list as $s) if ($s['is_default']) return $s['id'];
        return $list ? $list[0]['id'] : null;
    }
```

| Mover | Asks |
|---|---|
| A new PO's starting status (`save()`) | `defaultStatusId($conn, $tenantId)` |
| Send -> Ordered (`sendToSupplier()`) | `statusIdFor($conn, 'ordered', $po['tenant_id'])` |
| Receiving -> Partially delivered / Delivered (`receiveLines()`) | `statusIdFor($conn, $to, $po['tenant_id'])` |
| The approvals (`approvalChanged()`) | the step's status only if the company uses it, else `statusIdFor($conn, $stage, $tid)` |

`save()` refuses a status the PO's company does not use - but never the one the PO already has, so hiding a status strands nothing:

```php
            // #603: a status the PO's company uses - its own or a shared one it has not hidden.
            // The one it already has is always allowed, so hiding a status strands nothing.
            $had = $before && $before['status_id'] !== null ? (int)$before['status_id'] : null;
            if ($statusId !== $had && !in_array($statusId, array_column(self::statusesFor($conn, $tenantId !== null ? (int)$tenantId : null, false), 'id'), true)) {
                throw new ServiceError('validation', 'invalid_field', 'That status is not used in this purchase order\'s company. Choose one from the list.');
            }
```

Hiding is its own action, refused for a company's own status and while that company's approvals depend on the status (`statusNeededBy()` now counts "the last one" in that company's list when given a company):

```php
    /**
     * Hides a SHARED status from one company, or shows it again (#603, answer 2a). Nothing
     * else changes: POs of that company already in it keep it (statusesFor's $keep), and the
     * other companies still see it. Refused while that company's approvals depend on it - the
     * same rule as switching it off (statusNeededBy).
     */
    public static function hideStatus(PDO $conn, int $id, int $tenantId, bool $hidden): void
    {
        if (!self::statusCompaniesReady($conn)) throw new ServiceError('validation', 'not_ready', 'Run System -> Database Verification first.');
        $st = $conn->prepare("SELECT stage, tenant_id FROM purchase_order_statuses WHERE id = ?");
        $st->execute([$id]);
        $s = $st->fetch(PDO::FETCH_ASSOC);
        if (!$s) throw new ServiceError('not_found', 'not_found', 'That status no longer exists.');
        if ($s['tenant_id'] !== null) throw new ServiceError('validation', 'invalid_field', 'Only a shared status is hidden from a company - a company\'s own one is switched off or deleted.');
        $t = $conn->prepare("SELECT 1 FROM tenants WHERE id = ?");
        $t->execute([$tenantId]);
        if (!$t->fetchColumn()) throw new ServiceError('validation', 'invalid_field', 'Choose a company from the list.');
        if ($hidden) {
            $why = self::statusNeededBy($conn, $id, (string)$s['stage'], $tenantId);
            if ($why !== null) throw new ServiceError('conflict', 'in_use', $why);
            $conn->prepare("INSERT IGNORE INTO tenant_config_hidden (tenant_id, entity_type, entity_id) VALUES (?, 'po_status', ?)")->execute([$tenantId, $id]);
        } else {
            $conn->prepare("DELETE FROM tenant_config_hidden WHERE tenant_id = ? AND entity_type = 'po_status' AND entity_id = ?")->execute([$tenantId, $id]);
        }
    }
```

**Settings -> Statuses** (`assets/js/purchase-orders-settings.js`): on several-company installs a **Company** picker. *Every company* edits the shared list as before; a company shows the shared rows with Hide / Show and its own rows with edit, delete and move, and **Add** makes one for that company (`save_status` with `tenant_id`). A shared status is never edited from a company's view, and only a shared one can be the default. Moving swaps the two rows' `display_order` values instead of renumbering by position, because the screen does not show other companies' own statuses.

The PO form filters `look.statuses` by the PO's company in the browser (keeping its current status); the service checks again on save. `GET /purchase-order-statuses` (REST) adds `company_id` and `hidden_for_company_ids`.

---

## 2. Dashboard tiles you choose

```php
    /**
     * The Dashboard's tiles, in their order (#603: each can be switched off - Settings ->
     * General -> Dashboard tiles). 'approval' is the group of one tile per In approval status.
     */
    public const DASHBOARD_TILES = ['mine', 'open', 'received', 'new', 'approval', 'returned', 'overdue', 'approved', 'ordered', 'delivered', 'closed'];
    /** The meanings a tile counts - with none of them in use, and nothing in it, a tile hides itself (#603). */
    private const TILE_STAGES = ['new' => ['new', 'documents'], 'returned' => ['returned'], 'approved' => ['approved'],
                                 'ordered' => ['ordered', 'part_delivered'], 'delivered' => ['delivered'], 'closed' => ['closed']];
```

- The install's choice: `system_settings.po_dashboard_tiles` - a JSON list of the tiles switched **off** (so a tile added later shows by default). `''` = every tile, today's dashboard.
- A company's own: `purchase_order_company_settings.dashboard_tiles` - `NULL` = the install's.
- `dashboard()` uses the company being worked in (`getActiveTenantId()`), or the install's choice in the all-companies view. The approval tiles come from that company's statuses.
- A tile whose meanings (`TILE_STAGES`) have no status in use, and which counts nothing, hides itself.

```php
                // A tile for a meaning with no status in use, and nothing in it, says nothing - hide it.
                if ($n === 0 && isset(self::TILE_STAGES[$k]) && !array_intersect(self::TILE_STAGES[$k], $inUse)) continue;
                $tiles[] = ['key' => $k, 'count' => $n];
```

`tileList()` keeps only known keys, for the stored value and what the screen sends alike.

---

## 3. Contacts and other organisations

Answer **1a**: only the supplier is paid on a PO. **TRAP:** nothing that counts money - totals, tax, budgets, a supplier's spend, the Report Pack blocks - reads `purchase_order_parties`. Keep it that way: a second supplier paid is a second PO.

### Tables

| Table | What |
|---|---|
| `contact_roles` | Contracts -> Settings -> Contact roles: name, description, order, in use. Seeded Account manager, Sales, Service and support, Accounts and billing |
| `contact_role_links` | contact <-> role, `UNIQUE (contact_id, role_id)`, both sides `CASCADE` |
| `purchase_order_org_roles` | Purchase orders -> Settings -> Organisation roles. Seeded Reseller, Manufacturer, Service provider, Installer, Finance company |
| `purchase_order_parties` | the other organisations on a PO: `role_id`, a directory `supplier_id` + `contact_id`, or a one-off `name` + `contact_name / contact_email / contact_phone`. PO `CASCADE`; role, supplier, contact `SET NULL` (a deleted supplier leaves the row showing, as "A supplier since deleted") |
| `purchase_orders.main_contact_id` | the PO's main contact - one of its supplier's contacts. `SET NULL` |

### Contact roles (`includes/contact_roles.php`)

Shared by Contracts (the Contacts dialog, `api/contracts/save_contact.php` `role_ids`, `get_contacts.php` `roles`) and Purchase orders (the Contacts card). A retired role stays on the contacts who have it but is not newly given:

```php
    if ($want) {
        $st = $conn->prepare("SELECT id, is_active FROM contact_roles WHERE id IN (" . implode(',', array_fill(0, count($want), '?')) . ")");
        $st->execute($want);
        $found = [];
        foreach ($st->fetchAll(PDO::FETCH_ASSOC) as $r) $found[(int)$r['id']] = (bool)$r['is_active'];
        foreach ($want as $rid) {
            if (!isset($found[$rid])) throw new InvalidArgumentException('Choose roles from the list.');
            if (!$found[$rid] && !in_array($rid, $had, true)) throw new InvalidArgumentException('That role is no longer in use.');
        }
    }
```

`save_contact.php` only touches roles when `role_ids` is sent, so an older caller (or the dialog when the roles list failed to load) leaves them alone.

### The main contact

```php
    /** The PO's main contact - one of its supplier's contacts - or none (null). */
    public static function setMainContact(PDO $conn, ActorContext $ctx, int $poId, ?int $contactId): void
    {
        self::need($conn);
        PurchaseOrdersService::mustRegister($conn, $ctx, $poId);
        $st = $conn->prepare("SELECT po.party_type, po.supplier_id, po.main_contact_id, TRIM(CONCAT(c.first_name, ' ', c.surname)) AS old_name
                                FROM purchase_orders po LEFT JOIN contacts c ON c.id = po.main_contact_id WHERE po.id = ?");
        $st->execute([$poId]);
        $po = $st->fetch(PDO::FETCH_ASSOC);
        $new = null;
        if ($contactId) {
            if ($po['party_type'] !== 'supplier' || !$po['supplier_id']) throw new ServiceError('validation', 'invalid_field', 'Only a purchase order with a supplier from your list has contacts.');
            $new = self::supplierContact($conn, (int)$po['supplier_id'], $contactId);
        }
        if ((int)$po['main_contact_id'] === (int)$contactId) return;
        $conn->prepare("UPDATE purchase_orders SET main_contact_id = ? WHERE id = ?")->execute([$contactId ?: null, $poId]);
        PurchaseOrdersService::audit($conn, $poId, $ctx, 'main_contact', $po['old_name'] ?: null, $new ? $new['name'] : null);
    }
```

`save()` clears it when the supplier changes (it was the old supplier's). Send puts it first and the PDF names it:

```php
            // #603: the PO's main contact first - the address Send fills in - and named on the PDF.
            $main = PurchaseOrderParties::ready($conn) ? (int)$conn->query("SELECT COALESCE(main_contact_id, 0) FROM purchase_orders WHERE id = " . (int)$id)->fetchColumn() : 0;
            $c = $conn->prepare("SELECT id, TRIM(CONCAT(first_name, ' ', surname)) AS name, email FROM contacts WHERE supplier_id = ? AND (is_active = 1 OR id = ?) AND email IS NOT NULL AND email <> ''
                                  ORDER BY id = ? DESC, first_name, surname");
            $c->execute([(int)$po['supplier_id'], $main, $main]);
            foreach ($c->fetchAll(PDO::FETCH_ASSOC) as $x) {
                if ((int)$x['id'] === $main) $attention = $x['name'];
                $to[] = ['name' => $x['name'], 'email' => $x['email']];
            }
```

### Other organisations

`PurchaseOrderParties::save()` checks, in order: the setting (new ones only - an existing row can still be changed), the role (one in use, or the one it already has; required while any role is in use), a directory supplier that exists and is not the PO's own supplier, a contact of THAT supplier, or a one-off's name and a valid email, and no duplicate organisation in the same role. Every add, change and removal is written to the PO's history (`org_added`, `org_changed`, `org_removed`) as "Role: Organisation (Contact)".

**Add to suppliers** reuses a supplier of the same name (the form's `matchSupplier()`, which ignores *Ltd*, *Limited* and the like) before making one, and makes the typed contact a Contacts entry (the one with that email, if there is one):

```php
    /** The supplier with this name (exactly, or the same apart from "Ltd" and the like), or a new one. */
    private static function directorySupplier(PDO $conn, string $name): array
    {
        $m = PurchaseOrdersService::matchSupplier($conn, $name);
        if ($m) return [(int)$m['id'], true];
        $conn->prepare("INSERT INTO suppliers (legal_name, is_active) VALUES (?, 1)")->execute([mb_substr(trim($name), 0, 255)]);
        $id = (int)$conn->lastInsertId();
        if (function_exists('wf_emit')) wf_emit('supplier', 'created', $id, trim($name));
        return [$id, false];
    }
```

`ownToSupplier()` does the same for the PO's own one-off organisation. It writes the row directly rather than through `save()`: it is the same organisation, so an approved PO's lock (which guards what it was approved on) does not stand in the way.

### Where they show up

| Where | How |
|---|---|
| The PO's page | `get()` adds `contacts`, `main_contact_id`, `parties`; `assets/js/purchase-orders.js` draws the Contacts and Other organisations cards (`contactsCardHtml`, `partiesHtml`, `partyDialog`) |
| The list's search and Ctrl+K | `list()` adds an `EXISTS` on `purchase_order_parties` (one-off name, supplier legal and trading name) - global search goes through `list()` |
| A supplier's page | `linkedTo('supplier', ...)` also returns the POs it is involved in, each with `involved_as` (the roles); `contracts/suppliers/view/` mounts `PoLinks` without totals |
| Send | `supplierSendInfo()` returns `copy` (`PurchaseOrderParties::copyTo()`); the dialog's ticks add them; the limit is 10 addresses |
| REST | `GET /purchase-orders/{id}` adds `main_contact` and `other_organisations`, read-only |

### Endpoints

| Action | File | Permission |
|---|---|---|
| `supplier_contacts`, `main_contact`, `party_save`, `party_remove`, `party_to_supplier`, `own_to_supplier` | `api/purchase-orders/po.php` | the module; the writes Register (`mustRegister()`) |
| `view=org_roles`, `org_role_save / _delete / _move` | `api/purchase-orders/settings.php` | `purchase_orders.org_roles` |
| `get_contact_roles`, `save_contact_role`, `delete_contact_role` | `api/contracts/` | the module; the writes `contracts.contact_roles` |

The settings script draws Categories and Organisation roles with one function, `simpleList()` - the same shape (name, order, in use, delete while unused).

---

## Settings

| Setting | Key / where | Default | Read by |
|---|---|---|---|
| Dashboard tiles | `po_dashboard_tiles` (JSON of keys switched off); a company's in `purchase_order_company_settings.dashboard_tiles` | `''` - every tile; companies `NULL` | `dashboard()` |
| Other organisations on a PO | `po_other_orgs` | `1` | `PurchaseOrderParties::save()` (new ones), the PO page |
| A company's statuses | `purchase_order_statuses.tenant_id`, `tenant_config_hidden` `'po_status'` | none - the shared list | `statusesFor()` |

## Tests

| Test | Checks |
|---|---|
| `tests/purchase-order-company-workflow.php` (40) | statuses per company: hide, own, every mover, the guards, the default; the tile choice; the Settings endpoint over HTTP |
| `tests/purchase-order-parties.php` (49) | contact roles; the main contact; other organisations and every refusal; search; the supplier's page; Send's copy; Add to suppliers; the role list; the endpoints over HTTP |

Both make a ZZ second company or ZZ suppliers and remove everything in `finally` - [Developer tests: System](Developer-Tests-System).

## Traps

- **Statuses**: move a PO with `statusIdFor($conn, $stage, $po['tenant_id'])`, never "the first status with this meaning" from the table.
- **Money**: `purchase_order_parties` carries none. Do not add it to a total.
- **Hidden is not gone**: a PO keeps a status its company has since hidden - `statusesFor(..., $keep)` and `save()` allow the one it has.
