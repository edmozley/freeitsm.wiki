# 🛠️ Purchase orders - Developer Guide

How the Purchase orders module (7.0.0, [discussion #559](https://github.com/edmozley/freeitsm/discussions/559)) is built. For what it does, see [Purchase orders](Purchase-Orders); for the decisions behind it, [Purchase orders - design](Purchase-Orders-Design); for the API contract, [REST API: Purchase orders](REST-API-Purchase-Orders).

The one idea to hold on to: **`PurchaseOrdersService` is the only thing that decides who sees a PO.** The screens, the hover preview, the recent trail, Ctrl+K, the panels on other records, the REST API and the AI tools all ask it - none of them has its own copy of the rule.

---


> Approvals (stage 2, 7.0.0) have their own guide: [Purchase order approvals - developer guide](Purchase-Orders-Approvals-Developer-Guide).
## Files

| File | What |
|---|---|
| `includes/services/purchase_orders.php` | 🔴 `PurchaseOrdersService` - settings, numbering profile, statuses, visibility (`scopeSql`, `canSee`), list / dashboard / get / summary / save / delete, history, links (`linkedTo`), documents (managed Files folder), `filesLevels`, `spend`, `totals` |
| `includes/numbering_engine.php` | 🔴 `NumberingEngine` - the number builder shared with Projects (extracted from `includes/projects/numbering.php`) |
| `includes/files/managed.php` + `includes/files/acl.php` (`withManaged`) | 🔴 Module-managed folders: who may open a PO's documents comes from the PO module, worked out at each access |
| `api/purchase-orders/po.php`, `settings.php` | The screens' endpoints - thin, every action through the service |
| `api/v1/resources/purchase_orders.php` | 🟡 REST `/purchase-orders` - serialiser + handlers over the service |
| `includes/mcp/tools.php` (`mcpToolSearchPurchaseOrders` ...) | 🟡 The three read-only AI tools (Talk and MCP) |
| `purchase-orders/index.php`, `view.php`, `edit.php`, `help.php`, `settings/` | The pages (page shell, action row) |
| `assets/js/purchase-orders.js`, `purchase-orders-settings.js`, `assets/css/purchase-orders.css` | Their scripts and styles |
| `assets/js/po-links.js` + `assets/css/po-links.css` | 🟢 `PoLinks` - the Purchase orders panel other modules mount |
| `api/system/global_search.php`, `includes/recent_trail.php`, `includes/record_preview.php` | 🟢 Ctrl+K, Recently viewed, the hover preview - registered as type `purchase_order` |
| `includes/people.php` + `people/includes/render.php` | 🟢 The supplier page's Purchase orders card |
| `database/demo-data/purchase-orders.json` | Demo POs (numbers issued by `demoAfterPurchaseOrders`) |
| `includes/feature_bingo/cards/purchase-orders.php` | Feature Bingo |
| `tests/purchase-orders.php`, `-api.php`, `-settings.php` | Service end to end (55), REST over HTTP (24), settings over HTTP (19) |

🔴 the rules · 🟡 adapters · 🟢 other modules showing POs

---

## The data

| Table | What |
|---|---|
| `purchase_orders` | One PO: `tenant_id`, `number` (UNIQUE, NULL until issued), `number_issued_datetime`, `direction` received\|issued, `party_type` supplier\|customer\|other with `supplier_id` / `customer_tenant_id` + `customer_user_id` / `party_name`, `their_reference`, `po_date`, `title`, `notes`, `currency`, `total`, `status_id`, `status_changed_datetime`, `cost_centre_id`, `contract_id`, `files_folder_id`, `original_item_id`, `registered_by_analyst_id`, `is_demo` |
| `purchase_order_lines` | Optional lines (Settings -> General -> Use line items) |
| `purchase_order_statuses` | Name, colour, order, and `stage` - the fixed meaning: new, documents, approval, returned, rejected, approved, archived |
| `purchase_order_links` | `entity_type` ticket\|change\|project\|asset\|software_licence + `entity_id` |
| `purchase_order_audit` | Every change: field, old, new, who, source |
| `purchase_order_number_lists`, `_list_values`, `_values`, `_counters` | The numbering engine's tables for POs |

A NULL `tenant_id` is the Default company, as everywhere.

**Code reads `stage`, never a status name.** Names belong to the install; `WAITING_STAGES = ['new', 'documents', 'approval', 'returned']` is what *overdue* is measured in.

---

## Who sees what: one rule

```php
private static function scopeSql(PDO $conn, int $analystId, ?array $narrow = null): array
{
    return readerCompanySql($conn, ['analyst_id' => $analystId, 'company_scope' => $narrow], 'po.tenant_id');
}

/** May this reader see this PO? Module access and company (narrowed by $narrow), nothing else. */
public static function canSee(PDO $conn, int $analystId, int $poId, ?array $narrow = null): bool
{
    if ($poId <= 0 || !analystCanAccessModule($conn, $analystId, 'purchase-orders')) return false;
    [$sql, $args] = self::scopeSql($conn, $analystId, $narrow);
```

- `$narrow` is an API key's own company list (`ActorContext::companyScope`). `readerCompanySql()` **narrows only** - it cuts the list back to the analyst's companies, so no caller can hand the service more. `list()` passes `$ctx->companyScope`, `mustSee()` does the same, so REST and the AI tools are scoped exactly like the screens.
- Before 7.0.0 shipped this used `allAccessibleTenantsFilter()`, which ignored a key's narrower list - fixed in the same release (changelog 3584).

Everything that only has an analyst id, not an ActorContext (the preview, the trail), goes through `summary()`:

```php
public static function summary(PDO $conn, int $analystId, int $id): ?array
{
    if (!self::canSee($conn, $analystId, $id)) return null;
    $st = $conn->prepare(self::baseSelect() . " WHERE po.id = ?");
    $st->execute([$id]);
    $r = $st->fetch(PDO::FETCH_ASSOC);
    return $r ? self::shape($r, self::settings($conn)['overdue_days']) : null;
}
```

One answer - `null` - for "does not exist" and "may not see", so ids cannot be probed.

---

## Numbering: the shared engine

The PO number is built by `NumberingEngine`, the Projects builder made into one engine (7.0.0). Each module gives it a **profile** - which settings, which tables, which columns:

```php
public static function numberingProfile(): array
{
    return [
        'settings'   => ['enabled' => 'po_number_enabled', 'format' => 'po_number_format',
                         'separator' => 'po_number_separator', 'scope' => 'po_number_scope',
                         'reset' => 'po_number_reset', 'year' => 'po_number_year'],
        // ON by default, unlike Projects: every PO needs a number from the first one.
        'defaults'   => [
            'po_number_enabled'   => '1',
            'po_number_format'    => '[{"t":"text","v":"PO"},{"t":"year"},{"t":"seq","digits":4}]',
```

POs add one part of their own through `extra`: the **direction**, with the team's codes, and `scoped => true` so a received and an issued PO count separately when the direction is in the number. Numbers are claimed atomically (`INSERT ... ON DUPLICATE KEY UPDATE next_value = LAST_INSERT_ID(next_value + 1)`), one counter per combination and year, issued once. `tests/project-numbering.php` (47) proves Projects behaves exactly as before the extraction.

---

## Documents: module-managed folders in Files

A PO's papers live in Files (`Purchase orders / 2026 / PO-2026-0042`), but Files' own rule - *private until shared* - is the wrong one: whoever may see the PO should see its papers, and nobody else. So Files has **module-managed folders**: `files_folders.managed_module` + `managed_record_id`, and a resolver per module.

```php
function filesManagedResolvers(): array
{
    return [
        'purchase-orders' => function (PDO $conn, int $analystId, array $folders): array {
            require_once __DIR__ . '/../services/purchase_orders.php';
            return PurchaseOrdersService::filesLevels($conn, $analystId, $folders);
        },
    ];
}
```

`FilesAcl::withManaged()` asks the resolver at each access, drops any hand-made grant on a managed folder, and caps the result at Download - every change goes through the PO page, which protects the original:

```php
foreach (($resolvers[$module])($conn, $analystId, $folders) as $fid => $lvl) {
    $lvl = min((int)$lvl, self::DOWNLOAD);
    // TRAP: array_key_exists, never isset - a module's own top and year folders map
    // to NULL (no record), and isset() is false for null, which hid them from everyone.
    if ($lvl > 0 && array_key_exists($fid, $folders)) $own[(int)$fid] = $lvl;
}
```

`filesLevels()` gives View on the module's top and year folders (to browse) and Download on a PO's folder the person may see. `api/files/permissions.php` refuses to share a managed folder by hand. The original (`original_item_id`) is never replaced: a later upload with the same name is kept beside it.

> [!WARNING]
> **The `isset()` trap bit once** (fixed before 7.0.0 shipped, changelog 3587): `$folders` is `[folderId => recordId|null]`, and the top and year folders carry `null`. `isset($folders[$fid])` is false for them, so nobody could browse down to the PO folders in Files. `tests/purchase-orders.php` now checks the year folder is View for someone with the module and 0 for someone without.

---

## POs on other records

### `linkedTo()` - one entry point for every panel

```php
public static function linkedTo(PDO $conn, int $analystId, string $type, int $entityId): array
{
    if ($entityId <= 0 || !self::ready($conn) || !analystCanAccessModule($conn, $analystId, 'purchase-orders')) return [];
    [$scope, $args] = self::scopeSql($conn, $analystId);
    if ($type === 'contract' || $type === 'supplier') {
        // TRAP: the column is chosen from these two literals only - never from $type itself.
        $col = $type === 'contract' ? 'po.contract_id' : 'po.supplier_id';
```

A ticket, change, project, asset or licence is found through `purchase_order_links`; a contract and a supplier through the PO's own columns. Any other `$type` returns `[]` before reaching SQL.

### `PoLinks` - the panel

`assets/js/po-links.js`, laid out like `ProjectLinks` so the two sit together. **List only**: a PO is linked from its own page, where Register is checked.

```js
PoLinks.mount(document.getElementById('relatedPurchaseOrdersList'), { kind: 'contract', id: currentContract.id, base: window.CT_BASE, bare: true, totals: true,
    value: currentContract.contract_value ? { amount: Number(currentContract.contract_value), currency: currentContract.currency } : null });
```

| Host | Gate | How |
|---|---|---|
| Ticket Links strip | `window.TICKETS_SHOW_POS` | `loadTicketPurchaseOrders()` in `inbox.js` fills `#stripPurchaseOrderPills`, then `syncLinksStripEmpty()` |
| Asset | `window.ASSET_SHOW_POS` | a Purchase orders tab, `PoLinks.mount(..., { kind: 'asset', bare: true })` |
| Change | `window.CHG_SHOW_POS` | `PoLinks.mount(..., { kind: 'change', hideEmpty: true })` |
| Contract | `window.CT_SHOW_POS` | a related section with `totals: true` and the contract's value |
| Supplier (People) | `$can('purchase-orders')` | server-drawn: `peopleSupplierPurchaseOrders()` + `pplSectionPurchaseOrders()`, spend by year from `totals()` |

Each gate is `analystCanAccessModule($conn, $analystId, 'purchase-orders')` on the host page; the endpoint applies the company rule.

**`totals: true` is for contracts only.** On an asset or a change the PO's total covers more than that one record, so "spent so far" there would mislead.

### `totals()` - spend that adds up

```php
foreach ($pos as $p) {
    if ($p['stage'] === 'rejected' || $p['total'] === null) continue;
    $year = $byYear ? substr((string)($p['po_date'] ?: $p['created']), 0, 4) : null;
    $key = $year . '|' . $p['currency'];
```

Rejected POs were never spent; currencies are never added together. `spend()` follows the same rule (it counted rejected POs until changelog 3584).

---

## Search, Recently viewed, the preview

Registered as type `purchase_order`, module `purchase-orders`:

- **Ctrl+K** - `api/system/global_search.php` calls `PurchaseOrdersService::list($conn, ActorContext::fromSession($conn), ['q' => $q, 'limit' => $perType])`, so it finds exactly what the PO list would (number, their number, title, notes, party, line text). `command-palette.js` needs the type in its group list - **a type missing from that list is silently dropped**.
- **Recently viewed** - `RECENT_TRAIL_MODULES['purchase_order']`; `view.php` calls `entityVisit()` only after `canSee()`.
- **Preview** - `RECORD_PREVIEW_MODULES['purchase_order']` + `recordPreviewPurchaseOrder()`, through `summary()`.

Not yet: the full-text **See all results** page (`includes/search/records.php` and nine other registration points). Ctrl+K covers line text already; the full-text page is a later job.

---

## REST API

`api/v1/resources/purchase_orders.php`. Handlers are thin; every one goes through the service with `ActorContext::fromApiKey($apiKey)`. Writes check the analyst's capability as well as the key's permission:

```php
function apiPurchaseOrdersCreate(PDO $conn, array $apiKey, array $params, array $body): void {
    apiPurchaseOrdersReady($conn);
    apiPurchaseOrdersNeed($conn, $apiKey, Cap::PURCHASE_ORDERS_REGISTER, 'Register and edit purchase orders');
    $ctx = ActorContext::fromApiKey($apiKey);
    try {
        $id = PurchaseOrdersService::save($conn, $ctx, apiPurchaseOrderInput($body));
```

PATCH and DELETE load the PO first (404 before 403, so ids cannot be probed). Registered in `routes.php`, `permissions.php` (`purchase_orders` read/create/update/delete), `modules.php` (`purchase-orders`), the `index.php` route list, a **Purchase orders** section in `spec.json` and typed schemas (`PurchaseOrder`, `PurchaseOrderStatus`, `PurchaseOrderHistoryEntry`, `PurchaseOrderSpend`) in `openapi_schemas.php`. `php api/v1/lib/openapi_check.php` passes; `openapi_verify.php` against prtest: 0 failed.

`spec.json` was edited with PHP after proving a decode + `json_encode(JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE)` reproduces the file byte for byte - so the diff is only the new section.

---

## The AI tools

`search_purchase_orders`, `get_purchase_order`, `purchase_order_spend` in `includes/mcp/tools.php` - read only, `module => 'purchase-orders'`, `company_safe => true` (the service scopes itself). Talk uses the same tools (`mcpToolsFor()`), with a label each in `lang/en/talk.php`.

```php
function mcpPurchaseOrderReader(int $analystId, array $apiKey): ActorContext
{
    require_once __DIR__ . '/../services/purchase_orders.php';
    return new ActorContext($analystId, $apiKey['company_scope'] ?? null, 'api', 'en', (string)($apiKey['analyst_name'] ?? ''));
}
```

A PO's **notes** go through `aiUntrustedWrap()` - they are often pasted from a supplier's email. The AI also reads a PO's approval and lists what is waiting for you - see [Purchase order approvals - developer guide](Purchase-Orders-Approvals-Developer-Guide#the-ai). It does not decide anything; deciding stays on the screens, the portal and REST.

---

## The help page

`purchase-orders/help.php` is drawn from `lang/<locale>/purchase-orders.php` `help.*`: 46 sections in six groups, each section's body built from the order and prefixes of its English keys (paragraphs, steps, lists, definitions, cards, notes, and the flows of "The life of a purchase order"). The pattern and the span-in-cards trap: [Help page house style - A help page drawn from its strings](Help-Page-House-Style#a-help-page-drawn-from-its-strings-19-dec-2026). It was rewritten on 19 Dec 2026 for the [help assistant](Help-Assistant): one job per section, the way there written out, `data-cap` on the administrator sections; `tests/help-search-questions.php` has ten purchase order questions, all reaching a right section.

## The Dashboard and one organisation (7.0.0)

Two screens, one set of figures. `purchase-orders/dashboard.php` (`PO_PAGE = 'dashboard'`) holds the tiles and every PO at a glance; the list (`index.php`) shows one organisation's panel when its name in **From / to** is clicked. Both are drawn by `partySummaryHtml()` + `wirePartySummary()` in `assets/js/purchase-orders.js` from the same summary shape.

| Piece | Where |
|---|---|
| `PurchaseOrdersService::partySummary($conn, $ctx, $party)` | one organisation: `supplier_id`, `customer_tenant_id` or `party_name` (a one-off, exact match) |
| `PurchaseOrdersService::overview($conn, $ctx)` | every PO the reader can see, plus `top` per currency |
| `summarise()` (private) | the shared figures: count, open, waiting, `years`, `months`, `money[]`, `statuses[]` |
| `allRows()` (private) | pages through `listPage()` (the raw SQL pages) so nothing stops at 500, then applies the tile / overdue / mine filters once |
| `po.php?action=party_summary` / `overview` / `dashboard` | the endpoints (the last is the tiles) |
| `--chart-series-1` / `--chart-series-2` in `theme.css` | issued / received, validated for both themes |

**Every row, not the latest 500.** A SQL page holds at most 500, which made the tiles and any total quietly wrong on a busy install. `allRows()` reads the raw pages through `listPage()`, then filters once, and says when it gave up:

```php
private const ROWS_CAP = 20000;
private static function allRows(PDO $conn, ActorContext $ctx, array $f, int $rowCap = self::ROWS_CAP): array
{
    $cap = max(1, $rowCap);
    $rows = [];
    $capped = true;
    for ($offset = 0; $offset < $cap; $offset += 500) {
        $limit = min(500, $cap - $offset);
        $page = self::listPage($conn, $ctx, array_merge($f, ['limit' => $limit, 'offset' => $offset]));
        $rows = array_merge($rows, $page);
        if (count($page) < $limit) { $capped = false; break; }
    }
    if ($capped) {
        // A full final page is not proof of another row: probe once so an
        // exactly-at-the-cap result is not reported as truncated.
        $probe = self::listPage($conn, $ctx, array_merge($f, ['limit' => 1, 'offset' => $cap]));
        $capped = count($probe) > 0;
    }
    return [self::filterListRows($conn, $ctx, $rows, $f), $capped];
}
```

`$rowCap` is a test seam (PR #623): production callers always use `ROWS_CAP`.

**`list()` and `listWithMeta()` (PR #623).** `list()` returns `listWithMeta($f)['rows']`, unchanged for its many callers. `listWithMeta()` adds `capped` (the 20,000-row fetch found more) and `has_more` (known on the filtered path; `null` on the plain SQL window, which `GET /purchase-orders` probes with one extra row only when it holds exactly 500). The REST list sends `meta.capped`. `dashboard()`, `partySummary()` and `byCostCentre()` return `capped` too.

**Tile keys fail closed (PR #621).** `inTile()` matches `status:<digits>` exactly and ends `return false;` - an unknown or malformed key shows no rows, never every row - and "is there a tile?" is `array_key_exists` + not null + not `''`, because `empty()` reads the string `'0'` as no filter. Every key the Dashboard can send is handled (`DASHBOARD_TILES`, the `status:` tiles, the cost-centre table's links). See [the review](PR-620-623-Upload-Limits-PO-Lists-Contract-Rounding-Review).

> **TRAP (PR #613, 25 Dec 2026):** the tile, *overdue* and *mine* filters need the shaped row, so they cannot go in the SQL `WHERE` - and they must run on the WHOLE result, never on one page. Filtering a page made older matches unreachable (a tile counted them, its list showed none), and stopped this loop early whenever a filtered page held fewer than 500 rows. `list()` sends a filtered request through `allRows()` and slices afterwards. See [the review](PR-613-PO-Filtering-Currency-Hardening-Review).

Because it goes through `listPage()`, company scope (`scopeSql()`) applies with no extra code - the Dashboard can never count a PO the reader could not open. `overview()` returns `capped` and the page says so.

**The month list is arithmetic, not dates.** The first version built it with `strtotime("-N months")` (local time) and `gmdate()` (UTC); across the October clock change one month came out twice and October vanished. The test caught it:

```php
[$cy, $cm] = [(int)gmdate('Y'), (int)gmdate('n')];
for ($i = 11; $i >= 0; $i--) { $k = $cy * 12 + ($cm - 1) - $i; $months[] = sprintf('%04d-%02d', intdiv($k, 12), $k % 12 + 1); }
```

**Money is per currency, never added together**, and a rejected PO is never value (the same rule as `spend()` and `totals()`); it still counts in `statuses`. The busiest organisations are keyed the way the list filters them, so each one links straight to its panel:

```php
if ($r['party_type'] === 'supplier' && $r['supplier_id']) $party = ['supplier_id' => $r['supplier_id']];
elseif ($r['party_type'] === 'customer' && $r['customer_tenant_id']) { $party = ['customer_tenant_id' => $r['customer_tenant_id']]; $customerIds[$r['customer_tenant_id']] = true; }
elseif ($r['party_type'] === 'other' && trim((string)$r['party_name']) !== '') $party = ['party_name' => trim((string)$r['party_name'])];
```

A customer's row says "Company - the person on this PO", so the company names are looked up once from `tenants` for the top list.

**The tiles are links now.** On the Dashboard each tile is `<a href="index.php?tile=...">`; the list reads `?tile=` (and `?supplier_id=` / `?customer_tenant_id=` / `?party_name=`) on load and only fetches the tile's label for the *Showing:* line. `setParty()` keeps the address in step with `history.replaceState`, so a filtered list can be bookmarked.

**The charts** follow the dataviz rules: bars by month with a legend only when both series are present, a `title` tooltip per bar, horizontal bars by status with the status's own colour as a dot beside its name (never as the bar), and **Show the figures** as the table view. The status names sit in a `minmax(0, 15em)` column and ellipsis past that; the full name is in the tooltip.

## Complete, Bill to and the Dashboard by cost centre (#614)

[#614](https://github.com/edmozley/freeitsm/issues/614) (@acelr22) asked three things: how to close a PO, cost centres as billing locations, and the Dashboard by cost centre. Cost centres and the list's cost centre filter existed already; this added the missing parts.

### Complete - `completeStatus()` and `complete()`

The page asks the server where Complete would go (`complete_status` on `action=get`) and only shows the button when there is an answer. `complete()` goes through `save()`, so History, the delivered-date stamp, budgets and workflows see an ordinary status change:

```php
    public const COMPLETABLE_STAGES = ['approved', 'ordered', 'part_delivered', 'delivered'];

    /**
     * The status Complete would move this PO to - its company's first status meaning Completed -
     * or null when the PO cannot be completed now (not yet approved, already finished) or the
     * company has no such status. The PO page offers Complete only when this is not null.
     *
     * @return ?array{id: int, name: string}
     */
    public static function completeStatus(PDO $conn, int $id): ?array
    {
        $po = self::summaryRow($conn, $id);
        if (!$po || !in_array($po['stage'], self::COMPLETABLE_STAGES, true)) return null;
        foreach (self::statusesFor($conn, $po['tenant_id'] !== null ? (int)$po['tenant_id'] : null) as $s) {
            if ($s['stage'] === 'closed') return ['id' => (int)$s['id'], 'name' => (string)$s['name']];
        }
        return null;
    }

    /**
     * Marks a PO Completed (GH #614: "how do we close a PO once the purchasing is finished?").
     * One click on the PO page instead of Edit -> Status. Goes through save(), so the history,
     * the delivered date, budgets and workflows see an ordinary status change.
     */
    public static function complete(PDO $conn, ActorContext $ctx, int $id): void
    {
        self::mustSee($conn, $ctx, $id);
        $to = self::completeStatus($conn, $id);
        if (!$to) {
            $po = self::summaryRow($conn, $id);
            throw new ServiceError('validation', 'invalid_field', $po && in_array($po['stage'], self::COMPLETABLE_STAGES, true)
                ? 'There is no status meaning Completed for this company - add one in Purchase orders -> Settings -> Statuses.'
                : 'Only an approved, ordered or delivered purchase order can be marked completed.');
        }
        self::save($conn, $ctx, ['status_id' => $to['id']], $id);
    }
```

`statusesFor()` is the PO's company's statuses (#603), so a company with its own Completed status gets its own. The endpoint's `case 'complete'` sits after `requireCapabilityJson(Cap::PURCHASE_ORDERS_REGISTER)`, like every other write.

### Bill to - `CostCentresService::billTo()`

`get()` adds `bill_to`; the PO page shows it beside Cost centre and `supplierPdf()` prints it under From. See [Cost centres - Developer Guide](Cost-Centres-Developer-Guide#billing-details-billto-614) for the walk up the hierarchy.

```js
        // GH #614: Bill to - the cost centre's billing details (or its parent's), so the supplier
        // invoices the right site. Nothing is printed when the cost centre has none.
        const bill = po.bill_to ? [po.bill_to.name].concat(String(po.bill_to.address || '').split('\n')).filter(v => v && v.trim()) : [];
        if (bill.length) {
            doc.setFont('helvetica', 'bold'); doc.text(S('pdf_bill_to'), 15, y);
            doc.setFont('helvetica', 'normal');
            const billText = doc.splitTextToSize(bill.join('\n'), 85);
            doc.text(billText, 15, y + 5);
            y += 9 + 5 * billText.length;
        }
```

### The Dashboard by cost centre

`dashboard()` and `overview()` take an optional `cost_centre_id` (an id, or `none`); `costCentreFilter()` turns it into `list()` filters. A site **includes the cost centres under it** - `cc_children`, which only the screens send, so the REST API's `cost_centre_id` still means that one cost centre alone:

```php
        // GH #614: cc_children - a cost centre AND the ones under it (a site with its departments), as the
        // list and the Dashboard ask. Without it (the REST API, reports) cost_centre_id means that one alone.
        if (!empty($f['cc_children']) && (int)($f['cost_centre_id'] ?? 0) > 0) {
            $ids = self::costCentreTree($conn, (int)$f['cost_centre_id']);
            $where .= ' AND po.cost_centre_id IN (' . implode(',', array_fill(0, count($ids), '?')) . ')';
            array_push($args, ...$ids);
            unset($f['cost_centre_id']);
        }
```

`byCostCentre()` groups every PO this reader can see (through `allRows()`, so the 500-row page of `list()` never cuts it short) by its own cost centre - each counted on its own, **No cost centre** last.

### TRAP: `PO_ROOT`

The list's cost centre filter (7.1) never offered a cost centre: `index.php` and `dashboard.php` did not set `window.PO_ROOT`, so the options came from `undefinedapi/cost-centres/options.php`, failed, and the `catch` kept the box at All / No cost centre - silently. Both pages set it now, and the script defaults it:

```js
    // TRAP: PO_ROOT was only set on some pages - on the list and the Dashboard the cost centre
    // options went to 'undefinedapi/...' and the filter silently offered nothing (GH #614). Every page
    // lives one folder down, so '../' is always right.
    if (!window.PO_ROOT) window.PO_ROOT = '../';
```

### Tests

`tests/purchase-order-cost-centre-billing.php` - 34 checks: billing details cleaned and inherited (name and address from the same cost centre), a PO's `bill_to`, Complete (offered, refused before approval and once finished, history), the Dashboard narrowed to a department, to a site (its departments included) and to no cost centre, `list()` with and without `cc_children`, By cost centre, and the endpoints and pages over HTTP.

## Our customer number (#601)

[#601](https://github.com/edmozley/freeitsm/issues/601) - the number a supplier knows you by. **One column, `suppliers.customer_number VARCHAR(100) NULL`, and every screen reads it from there**; no PO, contract or email keeps a copy. User side: [Contracts → Our customer number](Contracts#our-customer-number).

| File | What it does with it |
|---|---|
| `includes/services/contracts.php` | `saveSupplier()` saves it (trimmed, 100 characters); `supplierCustomerNumberReady()` / `supplierCustomerNumberSql()` |
| `api/contracts/get_suppliers.php`, `contracts/suppliers/index.php`, `contracts/suppliers/view/index.php` | The field on both supplier pages |
| `api/contracts/get_contract.php`, `contracts/view.php` | `supplier_customer_number` beside the supplier on a contract |
| `includes/services/purchase_orders.php` | `baseSelect()` + `shape()` → `supplier_customer_number` on every PO |
| `api/purchase-orders/po.php` (`suppliers`) | The picker: the number as `sub`, and searchable |
| `assets/js/purchase-orders.js` | The PO page fact, and the supplier PDF's facts table |
| `includes/services/address_suggest.php`, `assets/js/address-suggest.js` | Under a supplier's service desk and contacts when emailing from a ticket |
| `includes/people.php`, `people/supplier.php` | People's supplier page |
| `api/v1/resources/contracts.php`, `api/v1/resources/purchase_orders.php` | REST: `customer_number` (supplier), `supplier_customer_number` (PO, read-only) |

The PO read joins the supplier already (`LEFT JOIN suppliers sp`), so the number is one more column - guarded, because before Database Verification it does not exist:

```php
    private static function supplierCustomerNumberCol(PDO $conn): string
    {
        require_once __DIR__ . '/../tenancy.php';
        return tenancyColumnExists($conn, 'suppliers', 'customer_number') ? 'sp.customer_number' : 'NULL';
    }
```

`shape()` only passes it on for a supplier PO, so a customer or one-off PO can never show a stale supplier's number:

```php
            // #601: only for a supplier PO - the number this supplier knows us by.
            'supplier_customer_number' => $r['party_type'] === 'supplier' && ($r['supplier_customer_number'] ?? '') !== '' ? (string)$r['supplier_customer_number'] : null,
```

The PDF puts it straight after the PO number and date (`facts` drops empty rows, so a supplier without one shows nothing):

```js
        const facts = [[S('pdf_number'), po.number], [S('pdf_date'), date(po.po_date)], [S('pdf_customer_number'), po.supplier_customer_number || ''], [S('pdf_their_ref'), po.their_reference || ''],
                       [S('pdf_delivery'), date(po.expected_delivery_date)]].filter(f => f[1]);
```

**Why not a field on the PO?** Daniel's ask was a number to *reference* on POs, contracts and support requests - one fact about the supplier. A copy per PO would drift the day the supplier renumbers your account, and would need its own edit. A PO already sent keeps the number it went with inside the filed PDF, which is the record that matters. *(Decided 22 Dec 2026, me - stored once, like the service desk address.)*

`tests/supplier-customer-number.php` - 17 checks: saved and trimmed, 100 characters, kept when other fields are saved, the supplier list and REST shape, a contract, a PO (and that `purchase_orders` has no copy), changing it on the supplier changes an existing PO, a one-off PO has none, the picker shows and finds it, the service desk suggestion carries it, clearing it.

## Tests

| Test | What | Run |
|---|---|---|
| `tests/purchase-orders.php` | 55: numbering, statuses, Files managed folders (incl. the year folder control), links, preview/summary, panels' `linkedTo` + `totals`, spend, AI tools and who is offered them | `FREEITSM_TEST_DATABASE=freeitsm_prtest php tests/purchase-orders.php` from the test install |
| `tests/purchase-orders-api.php` | 33 over HTTP: create/list/filter/get/patch/history/spend/statuses/delete; read-only key 403; a full key for an analyst without Register 403 (with a positive control); the approval routes - send, the registrar refused, a typed name required, approve, the signed record, reopen needs Register | `+ FREEITSM_TEST_URL=http://localhost/freeitsm-prtest` |
| `tests/purchase-orders-settings.php` | 19 over HTTP: the settings page's API | as above |
| `tests/purchase-order-party.php` | 23: one organisation's summary (counts, open, waiting, per-currency money, this year and last, the 12 months, statuses, the People link), the list filtered by supplier / customer / one-off, the Dashboard's `overview()` (every PO, the busiest organisations), module access refused | `FREEITSM_TEST_DATABASE=freeitsm_prtest php tests/purchase-order-party.php` from the test install |
| `tests/purchase-order-link-search.php` | 20: `linkSearch()` for each record type - by number, name, make/model; the ones already linked left out; scope | as above |
| `tests/supplier-customer-number.php` | 17 (#601): our customer number saved on the supplier and read by the supplier list, REST, a contract, a PO, the picker and the ticket email suggestions; no copy on the PO; cleared | `+ FREEITSM_TEST_URL=http://localhost/freeitsm-prtest`, from the test install |

## Traps

- **`isset()` on a `[id => null]` map** - see Documents above.
- **The palette's type list** - a search result type not listed in `command-palette.js` is dropped with no error.
- **`totals: true` on contracts only** - elsewhere "spent so far" would overstate.
- **Read `stage`, not a status name.**
- **Never build SQL from `linkedTo()`'s `$type`** - the contract/supplier column comes from two literals.

## Related

- [Purchase orders](Purchase-Orders) · [Purchase orders - design](Purchase-Orders-Design) · [REST API: Purchase orders](REST-API-Purchase-Orders)
- [Project numbering - Developer Guide](Project-Numbering-Developer-Guide) - the builder the engine came from
- [Files](Files) · [How AI fits together](How-AI-Fits-Together) · [Code traps](Code-Traps)
