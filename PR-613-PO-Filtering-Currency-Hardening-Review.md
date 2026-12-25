# PR #613 - Purchase order filtering, currency handling and config hardening - review

[PR #613](https://github.com/edmozley/freeitsm/pull/613) by @cyber-nexus-75, merged 25 Dec 2026. Same contributor as [PR #609](PR-609-Security-Fixes-Review).

## What the PR set out to do

Five things, across 30 files:

1. **Purchase order lists filtered before they are paged.** A Dashboard tile, the *Overdue* list and *Waiting on me* were filtered after the database had already returned one page of 500 rows.
2. **No guessed currency.** An amount with no currency was shown as pounds (`cur || 'GBP'`).
3. **Contract values keep their currency's precision** - three-decimal currencies (KWD, BHD, OMR...) were rounded to two.
4. **A cleanup bug** in the self-service recording upload.
5. **Config hardening** for nginx, IIS and the Docker image.

## Verdict, and why

**Merge + fix.** Every change is right and comes with its own test; the contributor also wrote down what they had *not* been able to run (no PHP or Docker on their machine), which made checking it straightforward. What I did on top was mechanical: the merge with the same day's Purchase orders work (`window.PO_ROOT`, the theme version, the cost centre filter) and a new script version.

## What was good

- **The real bug was found and explained precisely**, with the row count that shows it (507 rows) and a test that builds exactly that case.
- **Additive, reversible schema change**: Database Verification widens the column only from the exact old type, `decimal(18,2)`, and leaves anything else alone.
- **One formatter, not nine copies**: every page that shows PO money now loads the shared `Money` helper, and the fallbacks in the three scripts agree with it.
- **Honest evidence**: the PR lists what was run, what was not, and the blast radius - copy this.

## Area by area

### `includes/services/purchase_orders.php` - accepted

**What was wrong:** the tile and overdue filters ran on one SQL page. With 500 newer purchase orders that are not overdue, the overdue list was empty even though the Dashboard tile counted the older ones.

```php
// Before - inside list(), after LIMIT $limit OFFSET $offset:
$rows = array_map(function ($r) use ($days) { return self::shape($r, $days); }, $st->fetchAll(PDO::FETCH_ASSOC));
if (!empty($f['overdue'])) $rows = array_values(array_filter($rows, function ($r) { return $r['overdue']; }));
```

```php
// After - list() pages the WHOLE filtered result:
public static function list(PDO $conn, ActorContext $ctx, array $f = []): array
{
    if (empty($f['overdue']) && empty($f['tile'])) {
        return self::listPage($conn, $ctx, $f);
    }
    $limit  = max(1, min(500, (int)($f['limit'] ?? 200)));
    $offset = max(0, (int)($f['offset'] ?? 0));
    [$rows] = self::allRows($conn, $ctx, $f);
    return array_slice($rows, $offset, $limit);
}
```

`allRows()` had a second, quieter fault: it stopped as soon as a *filtered* page came back with fewer than 500 rows. It now reads raw pages through `listPage()` and filters once at the end. It also used `$f + ['limit' => 500, ...]`, which keeps a caller's own `limit`; `array_merge()` now overrides it. `ROWS_CAP` (20,000) still bounds the filtered path.

### Money: `assets/js/purchase-orders.js`, `purchase-orders-budgets.js`, `po-links.js` and nine pages - accepted

```js
// Before
try { return new Intl.NumberFormat(undefined, { style: 'currency', currency: cur || 'GBP' }).format(n); }
// After
if (window.Money) return cur ? window.Money.format(n, cur) : window.Money.number(n);
```

A blank currency now shows the number alone - never someone else's symbol. The nine pages that show PO money (`purchase-orders/` index, dashboard, view, the asset, change and supplier pages) load `Money::scriptTag()` and `money.js`.

### Contract values: `includes/services/contracts.php`, `contracts/edit.php`, the schema - accepted

The value is stored at its currency's precision from the currency registry; the form's number step follows the currency chosen. `contracts.contract_value` is `DECIMAL(19,3)` in `database/freeitsm.sql` and `includes/db_verify_schema.php`, and `api/system/db_verify.php` widens an existing install:

```php
if (is_string($cvType) && strtolower($cvType) === 'decimal(18,2)') {
    $conn->exec("ALTER TABLE `contracts` MODIFY `contract_value` DECIMAL(19,3) NULL");
```

Checked on the test install: Database Verification reported `contract_value: DECIMAL(18,2) -> DECIMAL(19,3)` and the column changed.

### `api/self-service/upload_recording.php` - accepted

After a database failure the cleanup deleted `$destPath`, a variable that does not exist there; it now deletes `$stored['path']`, the file actually written.

### `deploy/nginx/freeitsm.conf`, `web.config`, `.dockerignore` - accepted

- **nginx** 404s `/engineering-wiki/` and `/docs/` (Apache and IIS already guard those folders) and `.ldif` / `.mso` files.
- **IIS** hides any `.git` path segment.
- **Docker** leaves Markdown out at every depth. I checked what reads `.md` at run time before accepting it: only the Engineering wiki (`includes/engineering_wiki/`), which the exceptions keep, together with the demo files and TinyMCE's licences. `releases/*.md` are read only by a developer script, never by the running app.

### What I changed on top

| What | Why |
|---|---|
| Merged with the same day's work in `purchase-orders/{index,dashboard,edit,view}.php` and `contracts/suppliers/view/index.php` | Both sides changed the same lines: the PR's Money tags were kept beside `window.PO_ROOT` (#614) and `theme.css?v=33` |
| `purchase-orders.js?v=40` on every page | Both sides changed the script; the PR said 38 and `main` was already at 39 |

## How it was tested

On the test install, after Database Verification: `contract-value-decimals` 11/11, `purchase-order-list-pagination` 3/3, `purchase-order-money-ui` 28/28 (the PR's own), `mcp-contract-tools` 17, `security-report-2026-10-part2` 72, `purchase-orders` 55, `purchase-order-lifecycle` 30, `purchase-orders-api` 40, `purchase-order-send` 23, `purchase-order-cost-centre-billing` 34, `contract-notice` 59, `web-exposure-guard` 45, and every guard.

## What this means for you

- Dashboard tiles and the Overdue / Waiting on me lists now always agree, however many purchase orders you have.
- An amount with no currency no longer shows a £.
- Contracts in three-decimal currencies keep their third decimal.
- **After upgrading, run System -> Database Verification** (it widens the contract value column). On nginx reload the config; on Docker rebuild the image.
