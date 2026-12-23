# 🛠️ Purchase orders stage 3 - Developer Guide

Stage 3 of [Purchase orders](Purchase-Orders) (7.0.0): **tax**, **budgets** ([discussion #533](https://github.com/edmozley/freeitsm/discussions/533)), **Ordered / Delivered and the actual cost**, **an issued PO emailed to its supplier**, **line items into assets and stock**, and **several companies**. Why each works the way it does: [Purchase orders - design](Purchase-Orders-Design), section *Stage 3* and the Decisions table. Stage 1 is in the [Purchase orders - Developer Guide](Purchase-Orders-Developer-Guide); approvals in the [approvals developer guide](Purchase-Orders-Approvals-Developer-Guide).

Everything below lives in the service layer ([Service-Layer-Architecture](Service-Layer-Architecture)): the screens, REST v1 and the AI tools all call the same methods with an `ActorContext`.

## Files

| File | What it holds |
|---|---|
| `includes/services/purchase_order_tax.php` | `PurchaseOrderTax` - the rates list, `split()`, `checkRate()`, rates kept to companies |
| `includes/services/purchase_order_budgets.php` | `PurchaseOrderBudgets` - the budget year, `figures()`, `checkPo()` / `enforce()` / `enforceAmount()`, `forPoSave()`, the budget id profile |
| `includes/services/purchase_orders.php` | `taxFor()` in `save()`, lines saved in place, Ordered/Delivered, `supplierSendInfo()` / `sendToSupplier()`, `companyFrom()` / `sendSettingsFor()`, `assetsFromLine()` / `stockFromLine()` / `receiveLines()` |
| `includes/numbering_engine.php` | `counter_optional` - a format with no counter (budgets only) |
| `includes/mailbox_send.php` | `mailboxSendSimple(..., $parts)` - an attachment through SMTP, Gmail or Graph |
| `api/purchase-orders/budgets.php`, `purchase-orders/budgets.php`, `assets/js/purchase-orders-budgets.js` | The Budgets page |
| `assets/js/purchase-orders.js` | `taxSplit()` (a preview only), the budget picker, `supplierPdf()` / `wireSend()`, `wireLines()` |
| `assets/js/purchase-orders-settings.js` | `numberingEditor()` - one editor for PO numbers and budget ids; Tax rates, Budgets, the companies' sending table |
| `api/v1/resources/purchase_orders.php` | REST: new fields, `GET /purchase-orders/budgets(/{id})`, `POST /purchase-orders/{id}/received` |
| `includes/mcp/tools.php` | `get_purchase_order` stage 3 facts, `purchase_order_budgets` |

## Tables and columns

| Table / column | Why |
|---|---|
| `purchase_order_tax_rates` | name, percent, is_default, display_order, is_active |
| `purchase_order_tax_rate_companies` (rate_id, tenant_id) | a rate kept to some companies; no rows = every company |
| `purchase_orders.tax_rate_id, tax_percent, total_net, total_tax, prices_include_tax` | **stored**, never worked out on reading; `total` stays the gross |
| `purchase_order_lines.tax_rate_id, tax_percent, line_net, line_tax, received_qty` | per-line tax and what arrived |
| `purchase_order_budgets` (+ `_number_lists`, `_number_list_values`, `_number_values`, `_number_counters`) | budgets and their own numbering tables |
| `purchase_orders.budget_id, actual_cost, actual_net, delivered_date` | the budget, what it finally cost, when it arrived |
| `purchase_order_links.line_id, quantity` | an asset or a stock delivery made from a line |
| `purchase_order_company_settings` (tenant_id PK) | a company's own sending mailbox and terms |
| `purchase_order_statuses` stages `ordered`, `delivered` | seeded once per missing **meaning** by `api/system/db_verify.php` |

---

## Tax

### One calculation

```php
/**
 * Net, tax and gross from an amount as typed.
 *
 * @param float      $amount  what was typed (a total, or quantity x unit price)
 * @param float|null $percent the rate; NULL = no tax (net = gross = amount, tax 0)
 * @param bool       $gross   true when $amount already includes tax
 * @return array{net: float, tax: float, gross: float}
 *
 * Rounded to cents at each step, the way an invoice is: with gross typed, the net is
 * rounded first and the tax is what is left, so net + tax is always exactly the gross
 * that was typed (never a cent out).
 */
public static function split(float $amount, ?float $percent, bool $gross): array
{
    $amount = round($amount, 2);
    if ($percent === null || $percent == 0.0) return ['net' => $amount, 'tax' => 0.0, 'gross' => $amount];
    if ($gross) {
        $net = round($amount / (1 + $percent / 100), 2);
        return ['net' => $net, 'tax' => round($amount - $net, 2), 'gross' => $amount];
    }
    $tax = round($amount * $percent / 100, 2);
    return ['net' => $amount, 'tax' => $tax, 'gross' => round($amount + $tax, 2)];
}
```

With gross typed, the net is rounded first and the tax is what is left - so net + tax is always exactly what was typed. The browser's `taxSplit()` in `purchase-orders.js` is a copy **for the preview only**; the server works it out again on save.

### What a save stores

`PurchaseOrdersService::save()` calls `taxFor()` once. The amount sent is the amount **as typed** - net, or gross when the PO's `prices_include_tax` says so - and the stored `total` becomes the gross:

```php
/**
 * The tax columns for a save (7.0.0 stage 3), or [] to leave them as they are.
 *
 *  - line items on and lines sent: each line split at its own rate; the PO's total is the
 *    sum of the gross amounts, its net and tax the sums too (header rate NULL);
 *  - line items off: the total split at the PO's rate - when the total or the rate is sent
 *    (or it is a new PO);
 *  - no rate anywhere: every tax column NULL and the total is what was typed, as before
 *    stage 3.
 * $lines is filled in by reference with each line's net, tax and percent.
 * The returned 'total' (when present) replaces the PO's total: the gross.
 */
private static function taxFor(PDO $conn, array $settings, array $in, ?array $before, ?float $total, ?array &$lines, ?int $id, ?int $tenantId = null): array
{
    if (!PurchaseOrderTax::ready($conn)) {
        if ($lines !== null) foreach ($lines as &$l0) { $l0['tax_percent'] = $l0['line_net'] = $l0['line_tax'] = null; }
        return [];
    }
    $map = PurchaseOrderTax::percentMap($conn);
    $incl = ($before && $before['prices_include_tax'] !== null) ? (bool)$before['prices_include_tax'] : $settings['amounts_entered'] === 'gross';
    $none = ['tax_rate_id' => null, 'tax_percent' => null, 'total_net' => null, 'total_tax' => null];

    if ($settings['lines_enabled'] && $lines !== null) {
        // A retired rate may stay on a line that already had it.
        $kept = [];
        if ($id) {
            $st = $conn->prepare("SELECT DISTINCT tax_rate_id FROM purchase_order_lines WHERE purchase_order_id = ? AND tax_rate_id IS NOT NULL");
            $st->execute([$id]);
            $kept = array_map('intval', $st->fetchAll(PDO::FETCH_COLUMN));
        }
        $any = false; $net = $tax = $gross = 0.0;
        foreach ($lines as &$l) {
            $p = PurchaseOrderTax::checkRate($map, $l['tax_rate_id'], in_array((int)$l['tax_rate_id'], $kept, true) ? $l['tax_rate_id'] : null, $tenantId);
            $s = PurchaseOrderTax::split($l['line_total'], $p, $incl);
            $l['tax_percent'] = $p;
            $l['line_net'] = $p !== null ? $s['net'] : null;
            $l['line_tax'] = $p !== null ? $s['tax'] : null;
            if ($p !== null) $any = true;
            $net += $s['net']; $tax += $s['tax']; $gross += $s['gross'];
        }
        unset($l);
        if (!$any) return $none + (count($lines) ? ['total' => round($gross, 2)] : []);
        return ['tax_rate_id' => null, 'tax_percent' => null, 'total_net' => round($net, 2), 'total_tax' => round($tax, 2),
                'prices_include_tax' => (int)$incl, 'total' => round($gross, 2)];
    }
    if ($lines !== null) foreach ($lines as &$l1) { $l1['tax_percent'] = $l1['line_net'] = $l1['line_tax'] = null; }
    unset($l1);
    if ($settings['lines_enabled']) return [];   // line items on, lines not sent: nothing changes

    if ($before && !array_key_exists('total', $in) && !array_key_exists('tax_rate_id', $in)) return [];
    $rateId = array_key_exists('tax_rate_id', $in) ? $in['tax_rate_id'] : ($before['tax_rate_id'] ?? null);
    // Not sent: the amount as it was typed, so changing only the rate never re-taxes a gross.
    if ($before && !array_key_exists('total', $in) && $before['total'] !== null) {
        $total = ($before['total_net'] !== null && !$incl) ? (float)$before['total_net'] : (float)$before['total'];
    }
    $p = PurchaseOrderTax::checkRate($map, $rateId, $before['tax_rate_id'] ?? null, $tenantId);
    // No rate: no tax, and the total is the amount as typed (a net-typed PO drops its tax).
    if ($p === null || $total === null) return $none + ($total !== null ? ['total' => round($total, 2)] : []);
    $s = PurchaseOrderTax::split($total, $p, $incl);
    return ['tax_rate_id' => (int)$rateId, 'tax_percent' => $p, 'total_net' => $s['net'], 'total_tax' => $s['tax'],
            'prices_include_tax' => (int)$incl, 'total' => $s['gross']];
}
```

> **TRAP:** the percent is **copied** onto the PO and its lines. Nothing reads the rates table to show an old PO's tax, so a rate changed next year never rewrites it. And `prices_include_tax` is **stamped** on the PO the first time tax applies - changing "Amounts are entered" later only changes new POs.

### Rates kept to companies

```php
/**
 * A rate id a PO or line may be given: it exists, and is switched on unless it is the
 * one the record already has (a retired rate stays on the POs that used it).
 * Returns its percent, or NULL for "no tax".
 */
public static function checkRate(array $map, $rateId, $keepId = null, ?int $tenantId = null): ?float
{
    $rateId = (int)$rateId;
    if (!$rateId) return null;
    if (!isset($map[$rateId])) throw new ServiceError('validation', 'invalid_field', 'Choose a tax rate from the list.');
    $kept = $rateId === (int)$keepId;
    if (!$map[$rateId]['active'] && !$kept) throw new ServiceError('validation', 'invalid_field', 'That tax rate has been retired. Choose another.');
    // Several companies: a rate kept to some companies is not offered to the others.
    if (!$kept && $tenantId !== null && !empty($map[$rateId]['companies']) && !in_array($tenantId, $map[$rateId]['companies'], true)) {
        throw new ServiceError('validation', 'invalid_field', 'That tax rate is not used by this purchase order\'s company. Choose another.');
    }
    return $map[$rateId]['percent'];
}
```

---

## Budgets

### The budget year

```php
/**
 * The first and last day of budget year $year (named by the calendar year it starts in),
 * for a year starting on $month/$day. A day past the month's end (31 in a 30-day month)
 * is the month's last day.
 */
public static function yearBounds(int $year, int $month, int $day): array
{
    $month = max(1, min(12, $month));
    $dim = (int)(new DateTimeImmutable(sprintf('%04d-%02d-01', $year, $month)))->format('t');
    $start = new DateTimeImmutable(sprintf('%04d-%02d-%02d', $year, $month, max(1, min($dim, $day))));
    $nextDim = (int)(new DateTimeImmutable(sprintf('%04d-%02d-01', $year + 1, $month)))->format('t');
    $next = new DateTimeImmutable(sprintf('%04d-%02d-%02d', $year + 1, $month, max(1, min($nextDim, $day))));
    return [$start->format('Y-m-d'), $next->modify('-1 day')->format('Y-m-d')];
}
```

A budget **stamps** `starts_on` / `ends_on` when it is made (or when its year changes), so moving the year's start later never moves an old budget.

### Committed, spent, remaining

```php
/**
 * Committed, spent and remaining for these budgets, keyed by id. $exceptPo leaves one
 * PO out (what is left BEFORE it - the over-budget check adds it back itself).
 */
public static function figures(PDO $conn, array $budgetIds, ?int $exceptPo = null): array
{
    $out = [];
    $ids = array_values(array_unique(array_filter(array_map('intval', $budgetIds))));
    if (!$ids || !self::ready($conn)) return $out;
    $s = PurchaseOrdersService::settings($conn);
    $amt = self::amountSql($s);
    $actual = self::hasActual($conn);
    $spentAmt = $actual ? ($s['budget_counts'] === 'gross' ? "COALESCE(po.actual_cost, $amt)" : "COALESCE(po.actual_net, $amt)") : $amt;
    $commit = self::COMMIT_STAGES[$s['budget_commit']] ?? self::COMMIT_STAGES['approved'];
    $in = implode(',', $ids);
    $cIn = "'" . implode("','", $commit) . "'";          // constants above, never input
    $sIn = "'" . implode("','", self::SPENT_STAGES) . "'";
    // Spent = delivered (the stamp survives archiving); committed = in a committing status and not yet delivered.
    $isSpent = $actual ? "po.delivered_date IS NOT NULL" : "st.stage IN ($sIn)";
    $sql = "SELECT b.id, b.amount,
                   COALESCE(SUM(CASE WHEN NOT ($isSpent) AND st.stage IN ($cIn) THEN $amt END), 0) AS committed,
                   COALESCE(SUM(CASE WHEN $isSpent THEN $spentAmt END), 0) AS spent,
                   COUNT(po.id) AS po_count
              FROM purchase_order_budgets b
              LEFT JOIN purchase_orders po ON po.budget_id = b.id AND po.direction = 'issued' AND po.currency = b.currency"
          . ($exceptPo ? " AND po.id <> " . (int)$exceptPo : "") . "
              LEFT JOIN purchase_order_statuses st ON st.id = po.status_id
             WHERE b.id IN ($in)
             GROUP BY b.id, b.amount";
    foreach ($conn->query($sql)->fetchAll(PDO::FETCH_ASSOC) as $r) {
        $committed = round((float)$r['committed'], 2); $spent = round((float)$r['spent'], 2);
        $out[(int)$r['id']] = ['committed' => $committed, 'spent' => $spent,
                               'remaining' => round((float)$r['amount'] - $committed - $spent, 2),
                               'po_count' => (int)$r['po_count']];
    }
    return $out;
}
```

- Only **issued** POs in the budget's **own currency** count (no exchange rates - a sum across currencies would be wrong).
- **Spent** is `delivered_date IS NOT NULL`, not "the status is Delivered" - archiving a delivered PO keeps it spent; moving it back clears the date.
- Net or gross follows Settings -> Budgets (`po_budget_counts`); the actual cost is stored both ways (`actual_net`, `actual_cost`) so either works.

### Warn or block

`enforce()` runs in `sendForApproval()` and `resubmitApproval()`; marking a PO **Ordered** in `save()` calls `enforceAmount()` with the PO's *new* amount:

```php
/**
 * The same check for a PO being SAVED (marking it Ordered - stage 3 slice 3): its new
 * amount, against what the budget has left without it.
 */
public static function enforceAmount(PDO $conn, int $budgetId, ?int $exceptPo, float $amount, string $currency): void
{
    if (!self::ready($conn) || PurchaseOrdersService::settings($conn)['budget_over'] !== 'block') return;
    $st = $conn->prepare("SELECT code, name, currency FROM purchase_order_budgets WHERE id = ?");
    $st->execute([$budgetId]);
    $b = $st->fetch(PDO::FETCH_ASSOC);
    if (!$b || $b['currency'] !== $currency) return;
    $f = self::figures($conn, [$budgetId], $exceptPo)[$budgetId] ?? null;
    if ($f && round($f['remaining'] - $amount, 2) < 0) self::refuse($b['code'] ?: $b['name'], round($amount - $f['remaining'], 2), $f['remaining'], $currency);
}
```

### Which budget a PO gets

```php
/**
 * The budget_id a PO save should store - checked - or the one picked for it.
 * Picked for it: an issued PO saved WITHOUT budget_id (REST, workflows) and no budget yet,
 * whose cost centre has exactly one budget it may use.
 *
 * @param array|null $before the PO row before the save
 */
public static function forPoSave(PDO $conn, array $in, ?array $before, ?int $tenantId, string $direction, string $currency, ?string $date, ?int $costCentre): ?int
{
    if (!self::ready($conn)) return null;
    $keep = $before && $before['budget_id'] !== null ? (int)$before['budget_id'] : null;
    if ($direction !== 'issued') {
        if (!empty($in['budget_id'])) throw new ServiceError('validation', 'invalid_field', 'Only issued purchase orders count against a budget.');
        return null;
    }
    if (!array_key_exists('budget_id', $in)) {
        if ($keep || !$costCentre) return $keep;
        $mine = array_values(array_filter(self::optionsFor($conn, $tenantId, $currency, $date), function ($b) use ($costCentre) { return $b['cost_centre_id'] === $costCentre && $b['is_active']; }));
        return count($mine) === 1 ? $mine[0]['id'] : null;
    }
    $id = (int)$in['budget_id'];
    if (!$id) return null;
    $st = $conn->prepare("SELECT tenant_id, currency, is_active FROM purchase_order_budgets WHERE id = ?");
    $st->execute([$id]);
    $b = $st->fetch(PDO::FETCH_ASSOC);
    // One in another company reads as unknown, like one that does not exist.
    if (!$b || ($b['tenant_id'] === null ? null : (int)$b['tenant_id']) !== $tenantId) throw new ServiceError('validation', 'invalid_field', 'Choose a budget from the list.');
    if ($b['currency'] !== $currency) throw new ServiceError('validation', 'invalid_field', 'That budget is in ' . $b['currency'] . ' - a purchase order only counts against a budget in its own currency.');
    if (!(int)$b['is_active'] && $id !== $keep) throw new ServiceError('validation', 'invalid_field', 'That budget has been closed. Choose another.');
    return $id;
}
```

### Budget ids: the numbering engine with no counter

Budgets have their own NumberingEngine profile (own lists and counters) with `counter_optional => true`, so `BDGT-2026-SW_LIC` (text, the budget year, a list value) is a valid format. `validate()` still refuses a counter-less format for every other profile, and a clash is **refused**, never renumbered:

```php
// No counter in the format (counter_optional profiles only): the parts alone, once.
// A clash cannot be wound on - it is refused, and the record keeps no number.
if (!array_filter($cfg['parts'], function ($x) { return ($x['t'] ?? '') === 'seq'; })) {
    $number = self::build($cfg, $vals, $codes, $year, 0, $extraCodes);
    try {
        $upd = $conn->prepare("UPDATE {$pf['records']} SET {$pf['number_col']} = ?, {$pf['issued_col']} = UTC_TIMESTAMP() WHERE id = ? AND {$pf['number_col']} IS NULL");
        $upd->execute([$number, $recordId]);
    } catch (PDOException $e) {
        if ((string)$e->getCode() !== '23000') throw $e;
        throw new ServiceError('conflict', 'duplicate_number', 'There is already a ' . $pf['noun'] . ' numbered ' . $number . '. Choose different values, or add the counter to the format.');
    }
    if ($upd->rowCount() !== 1) return null;
    if ($onIssued) $onIssued($recordId, $number);
    return $number;
}
```

`PurchaseOrderBudgets::save()` deletes a **new** budget when that conflict is thrown, so nothing half-made is kept. On the settings page one `numberingEditor({p, root, which})` draws both the PO and the budget editors; `api/purchase-orders/settings.php`'s numbering actions take `which=po|budget` and use that profile's tables and permission.

---

## Lines saved in place

Before stage 3 a save deleted every line and inserted them again, so nothing could point at a line. Now a line sent with its `id` is updated; one without is new; one no longer sent is deleted and its links lose their `line_id` (the assets stay on the PO):

```php
// 7.0.0 stage 3: lines are UPDATED in place by id, so the assets and stock made
// from a line - and how many arrived - stay attached to it. A line sent without an
// id is new; one not sent any more is deleted (what was made from it stays linked
// to the PO, just not to a line).
$keep = $conn->prepare("SELECT id FROM purchase_order_lines WHERE purchase_order_id = ?");
$keep->execute([$id]);
$existing = array_map('intval', $keep->fetchAll(PDO::FETCH_COLUMN));
$sent = array_values(array_filter(array_map(function ($l) { return $l['id']; }, $lines), function ($x) use ($existing) { return $x && in_array($x, $existing, true); }));
$gone = array_diff($existing, $sent);
if ($gone) {
    $in2 = implode(',', array_map('intval', $gone));
    $conn->exec("UPDATE purchase_order_links SET line_id = NULL WHERE line_id IN ($in2)");
    $conn->exec("DELETE FROM purchase_order_lines WHERE id IN ($in2)");
}
$upd = $conn->prepare("UPDATE purchase_order_lines SET line_no = ?, description = ?, quantity = ?, unit_price = ?, line_total = ?, tax_rate_id = ?, tax_percent = ?, line_net = ?, line_tax = ? WHERE id = ? AND purchase_order_id = ?");
$ins = $conn->prepare("INSERT INTO purchase_order_lines (purchase_order_id, line_no, description, quantity, unit_price, line_total, tax_rate_id, tax_percent, line_net, line_tax) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)");
foreach ($lines as $l) {
    $rate = $l['tax_percent'] !== null ? $l['tax_rate_id'] : null;
    if ($l['id'] && in_array($l['id'], $sent, true)) $upd->execute([$l['line_no'], $l['description'], $l['quantity'], $l['unit_price'], $l['line_total'], $rate, $l['tax_percent'], $l['line_net'], $l['line_tax'], $l['id'], $id]);
    else $ins->execute([$id, $l['line_no'], $l['description'], $l['quantity'], $l['unit_price'], $l['line_total'], $rate, $l['tax_percent'], $l['line_net'], $l['line_tax']]);
}
```

A REST call that sends lines **without** ids behaves exactly as before.

## Into assets and stock, and what arrived

```php
/**
 * Makes assets from a line: one per item in $units [{hostname, serial}], of $typeId in
 * $statusId. Stops at the first refusal (a hostname in use) and says how many were made.
 * Returns the new asset ids.
 */
public static function assetsFromLine(PDO $conn, ActorContext $ctx, int $id, int $lineId, array $units, ?int $typeId, ?int $statusId): array
{
    [$po, $line] = self::lineFor($conn, $ctx, $id, $lineId);
    $units = array_values(array_filter($units, function ($u) { return is_array($u) && trim((string)($u['hostname'] ?? '')) !== ''; }));
    if (!$units) throw new ServiceError('validation', 'missing_field', 'Give each asset a hostname (a placeholder is fine - the serial number is what an inventory agent matches).');
    if (count($units) > 200) throw new ServiceError('validation', 'invalid_field', 'At most 200 assets at a time.');
    $names = array_map(function ($u) { return mb_strtolower(trim((string)$u['hostname'])); }, $units);
    if (count(array_unique($names)) !== count($names)) throw new ServiceError('validation', 'invalid_field', 'Two of the assets have the same hostname.');
    require_once __DIR__ . '/assets.php';
    [$cost, $basis] = self::unitCost($po, $line);
    $tenantId = $po['tenant_id'];
    $made = [];
    foreach ($units as $u) {
        $in = ['hostname' => trim((string)$u['hostname']), 'order_number' => $po['number'], 'purchase_cost' => $cost, 'purchase_cost_basis' => $basis,
               'purchase_date' => $po['delivered_date'] ?: ($po['po_date'] ?: null)];
        if (trim((string)($u['serial'] ?? '')) !== '') $in['service_tag'] = trim((string)$u['serial']);
        if ($typeId) $in['asset_type_id'] = $typeId;
        if ($statusId) $in['asset_status_id'] = $statusId;
        if ($po['party_type'] === 'supplier' && $po['supplier_id']) $in['supplier_id'] = $po['supplier_id'];
        if ($po['cost_centre_id']) $in['cost_centre_id'] = $po['cost_centre_id'];
        try {
            $aid = AssetsService::createAsset($conn, $ctx, $in, 'From purchase order ' . $po['number'], $tenantId);
        } catch (ServiceError $e) {
            if ($made) self::audit($conn, $id, $ctx, 'assets_made', null, count($made) . ' - ' . $line['description']);
            throw new ServiceError($e->kind, $e->errorCode, ($made ? count($made) . ' made, then: ' : '') . '"' . $in['hostname'] . '" - ' . $e->getMessage());
        }
        $conn->prepare("INSERT IGNORE INTO purchase_order_links (purchase_order_id, entity_type, entity_id, linked_by, line_id) VALUES (?, 'asset', ?, ?, ?)")
             ->execute([$id, $aid, $ctx->actorId ?: null, $lineId]);
        $made[] = $aid;
    }
    self::audit($conn, $id, $ctx, 'assets_made', null, count($made) . ' - ' . $line['description']);
    return $made;
}
```

> **TRAP:** an asset needs a unique hostname, and inventory agents match a machine by its **serial** first. The dialog pre-fills a placeholder hostname (`PO-2026-0042-1-1`) and asks for serials - with neither, the agent would later report a second asset.

`stockFromLine()` goes through `ConsumablesService::receiveDelivery()` (the same code as Assets -> Consumables) with `order_ref` = the PO number, then links the delivery with its `line_id` and quantity. `receiveLines()` records `received_qty` per line and, with "mark it delivered", saves the first Delivered status once every line is in.

---

## Sending a PO to its supplier

The PDF is drawn **in the browser** (`supplierPdf()`, the same `pdf-writer.js` as the signed approval record) from the PO's own data; the server files and emails exactly those bytes:

```php
/**
 * Sends the issued PO's PDF (made by the browser from the PO's own data) to $to, from the
 * mailbox Settings names; moves it to Ordered first (a budget on Block may refuse that),
 * files the PDF in its folder and records who it went to. Returns ['to', 'item_id'].
 */
public static function sendToSupplier(PDO $conn, ActorContext $ctx, int $id, string $bytes, string $to, string $message = ''): array
{
    self::mustRegister($conn, $ctx, $id);
    $info = self::supplierSendInfo($conn, $id);
    if ($info['blocked']) throw new ServiceError('validation', 'not_sendable', $info['blocked']);
    $s = self::settings($conn);
    if (!$info['mailbox']) throw new ServiceError('validation', 'no_mailbox', 'Choose the mailbox purchase orders are sent from in Settings -> General first.');
    $addresses = array_values(array_unique(array_filter(array_map('trim', preg_split('/[;,]/', $to)))));
    if (!$addresses || count($addresses) > 5) throw new ServiceError('validation', 'invalid_field', 'Type the email address to send it to (up to 5, separated by ;).');
    foreach ($addresses as $a) if (!filter_var($a, FILTER_VALIDATE_EMAIL)) throw new ServiceError('validation', 'invalid_field', "\"$a\" is not an email address.");
    if (strncmp($bytes, '%PDF-', 5) !== 0 || strlen($bytes) > 10 * 1024 * 1024) throw new ServiceError('validation', 'not_pdf', 'That is not a PDF.');
    if (mb_strlen($message) > 4000) throw new ServiceError('validation', 'invalid_field', 'The message is up to 4,000 characters.');
    $po = self::summaryRow($conn, $id);

    // 1. Ordered - before anything leaves, so a budget on Block stops it here.
    $before = (int)$conn->query("SELECT COALESCE(status_id, 0) FROM purchase_orders WHERE id = " . (int)$id)->fetchColumn();
    $moved = false;
    if (!in_array($po['stage'], ['ordered', 'delivered', 'archived'], true)) {
        $ord = (int)$conn->query("SELECT id FROM purchase_order_statuses WHERE stage = 'ordered' AND is_active = 1 ORDER BY display_order LIMIT 1")->fetchColumn();
        if ($ord) { self::save($conn, $ctx, ['status_id' => $ord], $id); $moved = true; }
    }

    // 2. Send.
    require_once __DIR__ . '/../mailbox_send.php';
    require_once __DIR__ . '/../mailbox_graph.php';
    require_once __DIR__ . '/../i18n.php';
    $mb = $conn->prepare('SELECT * FROM target_mailboxes WHERE id = ? AND is_active = 1');
    $mb->execute([self::sendSettingsFor($conn, $po['tenant_id'])['mailbox_id']]);
    $row = $mb->fetch(PDO::FETCH_ASSOC);
    $mailbox = $row ? decryptMailboxRow($row) : null;
    $fileName = 'Purchase order ' . $po['number'] . '.pdf';
    $err = (!$mailbox || !mailboxCanSend($mailbox)) ? 'The mailbox cannot send mail - check it in System -> Mailboxes.' : null;
    if (!$err) {
        $e = function ($v) { return htmlspecialchars((string)$v, ENT_QUOTES, 'UTF-8'); };
        $html = '<p>' . $e(t('purchase-orders.send.email_intro', ['number' => $po['number'], 'org' => $info['org']])) . '</p>'
              . '<p><strong>' . $e($po['title']) . '</strong></p>'
              . (trim($message) !== '' ? '<p>' . nl2br($e(trim($message))) . '</p>' : '');
        $subject = t('purchase-orders.send.email_subject', ['number' => $po['number'], 'org' => $info['org']]);
        $err = mailboxSendSimple($conn, $mailbox, implode(';', $addresses), $subject, $html, 'po_to_supplier', null,
            [['@odata.type' => '#microsoft.graph.fileAttachment', 'name' => $fileName, 'contentType' => 'application/pdf', 'contentBytes' => base64_encode($bytes)]]);
    }
    if ($err !== null) {
        // Nothing left: put the status back as it was. The failure is already in the send log.
        if ($moved) { try { self::save($conn, $ctx, ['status_id' => $before ?: null], $id); } catch (Throwable $x) { error_log('PO send: status not put back: ' . $x->getMessage()); } }
        throw new ServiceError('validation', 'send_failed', 'It was not sent: ' . $err);
    }

    // 3. File what was sent, and say so.
    $itemId = null;
    $tmp = tempnam(sys_get_temp_dir(), 'posup');
    file_put_contents($tmp, $bytes);
    try {
        require_once __DIR__ . '/files_save.php';
        $folder = self::ensureFolder($conn, $ctx, $id);
        $res = filesStoreLocalFile($conn, $ctx->actorId, $folder, $tmp, $fileName, 'rename');
        $itemId = (int)$res['item_id'];
    } catch (Throwable $x) {
        error_log('PO send: sent, but the PDF was not filed: ' . $x->getMessage());   // sent is sent - the history still says so
    } finally {
        @unlink($tmp);
    }
    self::audit($conn, $id, $ctx, 'sent_to_supplier', null, implode(', ', $addresses));
    return ['to' => $addresses, 'item_id' => $itemId];
}
```

- Order matters: **Ordered first** (so a budget on Block refuses before anything leaves), then the email, then the file. A failed send puts the status back.
- With approval chains set up, only a **fully approved** PO is sent (`supplierSendInfo()`'s `blocked`).
- `mailboxSendSimple()` takes optional Graph-shaped `$parts`; SMTP and Gmail build MIME from the same shape, Graph gets `message.attachments`.

> **TRAP:** the Send button's id is `poSupplierSend`, **not** `poSend` - that is the approval card's Send for approval button. Both on one page opened both dialogs (found in the screen test).

## Several companies

```php
/** Who an issued PO is from: its company's name, logo (else the organisation's) and tax ID. */
public static function companyFrom(PDO $conn, $tenantId): array
{
    require_once __DIR__ . '/../branding.php';
    require_once __DIR__ . '/../system_name.php';
    $tid = $tenantId ? (int)$tenantId : getDefaultTenantId($conn);
    $st = $conn->prepare("SELECT name, logo_path, tax_id FROM tenants WHERE id = ?");
    $st->execute([$tid]);
    $t = $st->fetch(PDO::FETCH_ASSOC) ?: [];
    $logo = null;
    $rel = (string)($t['logo_path'] ?? '');
    if ($rel !== '' && strpos($rel, '..') === false && file_exists(__DIR__ . '/../../' . $rel)) $logo = (defined('BASE_URL') ? BASE_URL : '/') . $rel;
    if (!$logo) $logo = brandingCustomLogoUrl($conn);
    // A single-company install's one company is often still called "Default" - the
    // organisation's own name reads better there.
    $name = (string)($t['name'] ?? '');
    if ($name === '' || (!isMultiTenant($conn) && function_exists('systemName'))) $name = function_exists('systemName') ? systemName() : $name;
    return ['name' => $name, 'logo' => $logo, 'tax_id' => ($t['tax_id'] ?? '') !== '' ? $t['tax_id'] : null];
}
```

> **TRAP:** a PO is from **its own company**. It said the install's name until Ed spotted it - never use `systemName()` for a multi-company PO.

```php
/**
 * The mailbox and terms a company's POs are sent with (several companies, Ed 19 Dec 2026):
 * its own when set (purchase_order_company_settings), else the install's (Settings -> General).
 */
public static function sendSettingsFor(PDO $conn, $tenantId): array
{
    $s = self::settings($conn);
    $out = ['mailbox_id' => $s['send_mailbox_id'], 'terms' => $s['send_terms']];
    $tid = $tenantId ? (int)$tenantId : getDefaultTenantId($conn);
    try {
        $st = $conn->prepare("SELECT send_mailbox_id, send_terms FROM purchase_order_company_settings WHERE tenant_id = ?");
        $st->execute([$tid]);
        if ($r = $st->fetch(PDO::FETCH_ASSOC)) {
            if ($r['send_mailbox_id'] !== null) $out['mailbox_id'] = (int)$r['send_mailbox_id'];
            if ($r['send_terms'] !== null && $r['send_terms'] !== '') $out['terms'] = (string)$r['send_terms'];
        }
    } catch (Throwable $e) { /* before Database Verification: the install's */ }
    return $out;
}
```

Company is also an approval condition: `approvalFieldLabels()` lists it and `approvalFields()` answers with the company's name.

---

## After Ordered: Partially delivered and Completed (discussion #603)

> The rest of #603 - statuses per company, the dashboard tile choice, contacts and other organisations - has its own guide: [Purchase orders: organisations, contacts and statuses per company](Purchase-Orders-Parties-Developer-Guide).

[Discussion #603](https://github.com/edmozley/freeitsm/discussions/603) asked for the rest of a PO's life. Two meanings joined `PurchaseOrdersService::STAGES`, in the order a PO lives them:

```php
    public const STAGES = ['new', 'documents', 'approval', 'returned', 'rejected', 'approved', 'ordered', 'part_delivered', 'delivered', 'closed', 'archived'];
    /** Awaiting delivery: sent to the supplier, not all of it here yet (#603). */
    public const DELIVERY_STAGES = ['ordered', 'part_delivered'];
```

**One rule for "open".** Before #603 the dashboard counted Delivered as finished and the AI tools counted it as open. Every "open" now asks one function, and a setting decides Delivered:

```php
    public static function isOpenStage(?string $stage, string $finishedAt): bool
    {
        if (in_array($stage, ['rejected', 'closed', 'archived'], true)) return false;
        return !($stage === 'delivered' && $finishedAt !== 'closed');
    }
```

Callers: `dashboard()` (the Open tile), `inTile()` (the list behind it), `summarise()` (the *still open* figure) and `search_purchase_orders` in `includes/mcp/tools.php`.

**The delivered date** is what budgets count as spent. Completed stamps it when a PO skipped Delivered, or the PO would leave its budget altogether: Completed is neither committed nor, undated, spent.

```php
            $delivered = $before['delivered_date'] ?? null;
            if (in_array($newStage, ['delivered', 'closed'], true) && !$delivered) $delivered = gmdate('Y-m-d');
            elseif (!in_array($newStage, ['delivered', 'closed', 'archived'], true)) $delivered = null;
```

**Budgets:** `PurchaseOrderBudgets::COMMIT_STAGES` counts `part_delivered` as committed, like `ordered`.

**Receiving** (`receiveLines()`, with *Move its status along* ticked): all lines in means Delivered (unless already Delivered, Completed or Archived); some lines in on an Ordered PO means Partially delivered. A missing status of that meaning means no move, as before. Nothing moves backwards.

**Seeding** (`api/system/db_verify.php`): one status per missing meaning, as stage 3 did. Partially delivered is placed straight after the last Ordered status and Completed straight after the last Delivered one; the statuses after them move down one place.

**Also:** Send moves a PO to Ordered only from before Ordered. The delivery calendar drops Completed POs. The REST schema and the AI tool's `status` enum list the two new meanings.

## Settings

| Setting | Key | Default | Read by |
|---|---|---|---|
| Amounts are entered | `po_amounts_entered` | net | `taxFor()` (stamped per PO) |
| Budget year starts on | `po_budget_year_month`, `po_budget_year_day` | 1, 1 | `PurchaseOrderBudgets::yearBounds()` |
| When a PO would take a budget over | `po_budget_over` | warn | `enforce()`, `enforceAmount()` |
| Count a PO once it is | `po_budget_commit` | approved | `figures()` |
| Budgets count | `po_budget_counts` | net | `figures()`, `checkPo()` |
| Budget id format | `po_budget_number_*` | `BDGT-<year>-<4 digits>` | NumberingEngine |
| Send purchase orders from | `po_send_mailbox_id` (+ per company) | none | `sendSettingsFor()` |
| Your logo / terms | `po_send_logo`, `po_send_terms` (+ per company) | on, none | `supplierSendInfo()` |
| Received quantity per line | `po_received_qty` | off | `receiveLines()`, the PO page |
| A purchase order is finished when it is (#603) | `po_finished_at` | delivered | `isOpenStage()` - the Open tile, *still open*, the AI tools |

Permissions: `purchase_orders.tax`, `purchase_orders.budget_settings` (tabs), `purchase_orders.budgets` (add and change budgets - sensitive).

## Tests

| Test | Covers |
|---|---|
| `tests/purchase-order-tax.php` | the split, rates, stamping, retired rates, per line |
| `tests/purchase-order-budgets.php` | the year, ids with and without a counter, which POs count, committed/spent, warn/block, Ordered/Delivered, actual cost |
| `tests/purchase-order-send.php` + `tests/helpers/smtp-sink.php` | sending through a local SMTP catcher - the attachment, Ordered, filing, failure puts the status back, Block stops it first |
| `tests/purchase-order-lines.php` | lines in place, assets and stock from a line, received quantities |
| `tests/purchase-order-lifecycle.php` | #603: the meanings in order, the seeds, the open rule and its setting, the tiles, the delivered date, receiving moving it along |
| `tests/purchase-order-document-view.php` | #603: documents in the viewer - inline types, SVG never inline, sandbox CSP, audited as a view |
| `tests/purchase-order-companies.php` | from its own company, rates kept to companies, the Company condition, per-company mailbox and terms |
| `tests/purchase-orders-api.php` | REST: tax, budget, actual cost, budgets endpoints, received |

Run them on prtest with `FREEITSM_TEST_DATABASE=freeitsm_prtest` (and the URL variables for the API test) - see [Developer-Tests-System](Developer-Tests-System).
