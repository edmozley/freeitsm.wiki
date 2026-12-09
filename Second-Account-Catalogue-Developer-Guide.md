# Second account catalogue - Developer Guide *(6.4.0)*

How an install reports its spending under a **second set of codes** - a lender's, or the public budget codes - with each of its own accounts mapped to one of them. The user's view is [Chart of accounts → A second catalogue](Chart-of-Accounts#a-second-catalogue-640); the design and its decisions, dated, are on [Numbering, nested projects, second catalogue - design](Project-Numbering-Nesting-Accounts-Design) - this is its **stage 3**. It sits on top of the chart of accounts ([Chart of accounts - Developer Guide](Chart-of-Accounts-Developer-Guide)), and changes nothing in it.

---

## 1. The rules, and why

| Rule | Why |
|---|---|
| **A mapping, not a second account on every cost** | Decision 7 (the requester, 30 Nov 2026): "one or more accounts are mapped to a main account". Nobody enters anything twice. |
| **Many to one**, stored on the account (`accounts.catalogue_account_id`) | Each of our accounts rolls up to exactly one catalogue account; several can share one. |
| **One company's**, like accounts; a mapping never crosses companies | The chart of accounts is per company (#282). |
| **The catalogue's name is one install-wide setting**, `accounts_catalogue_name`; empty = not set up | An install that does not use it sees nothing new - no column, no switch, no option. |
| **The catalogue view only REGROUPS the breakdown** | Every total is the accounts view's by construction - the two can never disagree (tested). |
| **Unmapped accounts land on "Not mapped"**, never dropped | Shown, so the gap gets fixed (the house rule: show incomplete records). |
| **A mapped catalogue account cannot be deleted**; no foreign key | Deleting it would silently move costs to "Not mapped". Switch it off instead. |
| **Sections stay by kind** in the catalogue view | Kind belongs to our own account; the catalogue has none. |

## 2. Files

| File | What it holds |
|---|---|
| `includes/services/catalogue_accounts.php` *(new)* | `CatalogueAccountsService`: `ready`, `name` / `setName`, `listForCompany`, `load`, `create`, `update`, `delete` (refused while mapped), `mapAccount`, `mapFor` |
| `includes/projects/accounts.php` | `projectBreakdownByCatalogue()` (the regroup), `projectAccountPortfolio(..., $byCatalogue)`, sheet rows label "Not mapped" |
| `includes/projects/budget.php` | `projectBudgetDetail()` returns `by_catalogue` and `catalogue_name` beside `by_account` |
| `api/system/accounts.php` | `list` returns `catalogue` and each account's `catalogue_account_id`; `save` maps; `catalogue_name`, `catalogue_save`, `catalogue_delete` |
| `system/accounts/index.php` | the column, the **Maps to** field, the **Second catalogue** panel and its dialog |
| `api/projects/portfolio_charts.php` | `accounts_catalogue` and `catalogue_name` |
| `api/projects/export.php` | `?by=catalogue` on `what=accounts` and `accounts_portfolio` |
| `assets/js/projects-accounts.js`, `projects-budget.js`, `projects-portfolio.js` | the table's "Not mapped" label and the **Show by** switch (remembered in `localStorage` as `prjAccView`) |
| `includes/report_packs/blocks.php`, `blocks_projects.php` | the `by` option on `projects.accounts` |
| `api/v1/resources/accounts.php`, `projects.php`, `spec.json`, `lib/openapi_schemas.php` | `catalogue_account` / `catalogue_account_id`, `by_catalogue`, `?by=catalogue` |
| `system/help/accounts.php` + `_registry.php` | the **A second catalogue** help section |
| `tests/second-catalogue.php` *(new)* | 27 checks - see [Developer Tests - System](Developer-Tests-System) |

## 3. Schema

```sql
-- accounts gains the mapping (no FK - see the rules)
`catalogue_account_id` INT NULL,
KEY `ix_accounts_catalogue` (`catalogue_account_id`),

CREATE TABLE IF NOT EXISTS `catalogue_accounts` (
    `id`        INT NOT NULL AUTO_INCREMENT,
    `tenant_id` INT NOT NULL,
    `code`      VARCHAR(50) NOT NULL,       -- TEXT, like accounts.code
    `name`      VARCHAR(150) NOT NULL,
    `is_active` TINYINT(1) NOT NULL DEFAULT 1,
    ...
    UNIQUE KEY `uq_catalogue_accounts_code` (`tenant_id`, `code`),
    CONSTRAINT `fk_catalogue_accounts_tenant` FOREIGN KEY (`tenant_id`) REFERENCES `tenants` (`id`) ON DELETE CASCADE
);
```

`CatalogueAccountsService::ready()` checks both, so before Database Verification nothing about the catalogue appears.

## 4. The mapping

```php
/**
 * Map one of the company's own accounts to a catalogue account, or null to unmap.
 * The catalogue account must be the account's own company's.
 */
public static function mapAccount(PDO $conn, ActorContext $actor, int $accountId, $catalogueId): void
{
    $acc = AccountsService::load($conn, $actor, $accountId);
    $cid = $catalogueId === null || $catalogueId === '' || (int)$catalogueId === 0 ? null : (int)$catalogueId;
    if ($cid !== null) {
        $st = $conn->prepare("SELECT tenant_id FROM catalogue_accounts WHERE id = ?");
        $st->execute([$cid]);
        $t = $st->fetchColumn();
        if ($t === false || (int)$t !== (int)$acc['tenant_id']) {
            throw new ServiceError('validation', 'invalid_field', 'That catalogue account is not in this account\'s company.');
        }
    }
    $conn->prepare("UPDATE accounts SET catalogue_account_id = ? WHERE id = ?")->execute([$cid, $accountId]);
}
```

The breakdown asks for the mapping of all its accounts at once:

```php
/**
 * The mapping for a set of accounts, for the breakdown: account id => catalogue {id, code, name}
 * (accounts with no mapping are left out). One query.
 *
 * @param int[] $accountIds
 */
public static function mapFor(PDO $conn, array $accountIds): array
{
    $ids = array_values(array_unique(array_filter(array_map('intval', $accountIds))));
    if (!$ids || !self::ready($conn)) return [];
    $st = $conn->prepare("SELECT a.id AS account_id, c.id, c.code, c.name FROM accounts a JOIN catalogue_accounts c ON c.id = a.catalogue_account_id
                           WHERE a.id IN (" . implode(',', array_fill(0, count($ids), '?')) . ")");
    $st->execute($ids);
    $out = [];
    foreach ($st->fetchAll(PDO::FETCH_ASSOC) as $r) $out[(int)$r['account_id']] = ['id' => (int)$r['id'], 'code' => $r['code'], 'name' => $r['name']];
    return $out;
}
```

Delete is refused while anything maps to it:

```php
/** Delete one - refused while any account maps to it (switch it off instead). */
public static function delete(PDO $conn, ActorContext $actor, int $id): void
{
    self::load($conn, $actor, $id);
    $st = $conn->prepare("SELECT COUNT(*) FROM accounts WHERE catalogue_account_id = ?");
    $st->execute([$id]);
    if (($n = (int)$st->fetchColumn()) > 0) {
        throw new ServiceError('conflict', 'in_use', "Accounts mapped to it: $n. Map them elsewhere, or switch it off instead of deleting it.");
    }
    $conn->prepare("DELETE FROM catalogue_accounts WHERE id = ?")->execute([$id]);
}
```

## 5. The regroup - the whole idea in one function

```php
/**
 * A breakdown regrouped by the SECOND CATALOGUE (6.4.0, includes/services/catalogue_accounts.php):
 * each account row moves to the catalogue account its account maps to, rows landing on the
 * same catalogue account are added together, and an account with no mapping lands on one
 * "not mapped" row per section - shown, never hidden, so the gap gets fixed.
 *
 * 🔑 It only REGROUPS: no amount is worked out again, so every section total, the costs,
 *   income and net are exactly the breakdown's - the two views can never disagree
 *   (tests/second-catalogue.php checks it). Sections stay by kind: kind belongs to the
 *   install's own account. `unassigned` (no account at all) is untouched.
 * A catalogue row's account is {id, code, name, catalogue: true}; the not-mapped row's is
 * {id: 0, code: '', name: '', not_mapped: true}.
 *
 * @param array $b  a breakdown from projectAccountBreakdown()
 */
function projectBreakdownByCatalogue(PDO $conn, array $b): array
{
    require_once __DIR__ . '/../services/catalogue_accounts.php';
    $ids = [];
    foreach ($b['sections'] as $sec) foreach ($sec['rows'] as $r) if ($r['account']) $ids[] = (int)$r['account']['id'];
    $map = CatalogueAccountsService::mapFor($conn, $ids);
    foreach ($b['sections'] as $kind => $sec) {
        $rows = [];
        foreach ($sec['rows'] as $r) {
            $cat = $r['account'] ? ($map[(int)$r['account']['id']] ?? null) : null;
            $key = $cat ? 'c' . $cat['id'] : 'none';
            $acc = $cat ? $cat + ['catalogue' => true] : ['id' => 0, 'code' => '', 'name' => '', 'not_mapped' => true];
            $rows[$key] = $rows[$key] ?? ['account' => $acc, 'planned' => 0.0, 'actual' => 0.0, 'forecast' => 0.0, 'minutes' => 0];
            foreach (['planned', 'actual', 'forecast', 'minutes'] as $c) $rows[$key][$c] += $r[$c] ?? 0;
        }
        uasort($rows, fn($x, $y) => !empty($x['account']['not_mapped']) <=> !empty($y['account']['not_mapped'])
            ?: strnatcasecmp($x['account']['code'], $y['account']['code']));
        foreach ($rows as &$r) foreach (['planned', 'actual', 'forecast'] as $c) $r[$c] = round($r[$c], 2);
        unset($r);
        $b['sections'][$kind]['rows'] = array_values($rows);
    }
    $b['by'] = 'catalogue';
    return $b;
}
```

The Budget tab gets it from the **same** breakdown object - never worked out twice:

```php
'by_account'      => $byAccount = ($accountsReady && projectTaskAccountsReady($conn) && projectIncomeReady($conn) ? projectAccountBreakdown($conn, $project) : null),
// 6.4.0: the SAME breakdown regrouped by the second catalogue (never worked out again), when it is set up (named).
'catalogue_name'  => $catName = (function () use ($conn) { require_once __DIR__ . '/../services/catalogue_accounts.php'; return CatalogueAccountsService::name($conn); })(),
'by_catalogue'    => $byAccount && $catName !== '' ? projectBreakdownByCatalogue($conn, $byAccount) : null,
```

The portfolio regroups each project before combining, so rows match on the **catalogue's** code:

```php
// 6.4.0: each project regrouped by the second catalogue first, then combined on catalogue code.
if ($byCatalogue) $b = projectBreakdownByCatalogue($conn, $b);
```

## 6. The screens

The JavaScript table needed one change - the label for the unmapped row:

```js
// 6.4.0: a catalogue view's unmapped row says so - shown, never hidden, so it gets fixed.
const acc = a => !a ? '<em>' + esc(T('not_assigned')) + '</em>' : (a.not_mapped ? '<em>' + esc(T('ba_not_mapped')) + '</em>' : esc(a.code + ' ' + a.name));
```

The **Show by** switch appears only when `catalogue_name` is set; the choice is kept per browser (`localStorage['prjAccView']`), shared by the Budget tab and the portfolio, and the export link carries `&by=catalogue`. On **System → Chart of Accounts** the catalogue panel sits inside the page's one scrolling container (`.ac-container`), under the accounts panel.

## 7. Traps

- **The catalogue panel must sit INSIDE `.ac-container`.** That container is `flex: 1` and scrolls; a second `.ac-container` beside it took half the window and squashed the accounts table to one row. It is a plain `div` inside the first.
- **A catalogue row's `account` is not one of our accounts.** It carries `catalogue: true`, or `not_mapped: true` with `id: 0` - REST serialises those as `{id, code, name, catalogue: true}` / `{not_mapped: true}`, never through `apiAccountRef()` (which expects a `kind`).
- **Tests with arrow functions**: `fn() => $ids[] = ...` captures `$ids` by value, so cleanup never saw the ids. The test's `$mk` is a `function () use (&$accounts)`.

## 8. Tests

`tests/second-catalogue.php` (27): the name (not set up, trimmed, too long refused); add / change / duplicate code refused ignoring capitals; mapping many to one, the mapped counts, delete refused while mapped, a catalogue account that does not exist refused; the regroup (two accounts together, one alone, the unmapped one on "Not mapped" last in its section); **every section total, the costs, income, net and not-assigned identical to the accounts view**, and a control that the rows add up to the same amount; the portfolio by catalogue (two projects on one code) with the same totals; unmapping; deleting an unmapped catalogue account. Over HTTP (forged admin session): the page's list, adding, mapping through `save`, the refused delete with its reason, and a **control**: without the security token nothing changes. Run: `FREEITSM_TEST_DATABASE=freeitsm_prtest php tests/second-catalogue.php http://localhost/freeitsm-prtest`.
