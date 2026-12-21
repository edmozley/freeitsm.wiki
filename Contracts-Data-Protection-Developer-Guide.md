# Contracts data protection - developer guide

How the DPA, TOMs and third-country transfers on suppliers and contracts are built (7.2.0, [#569](https://github.com/edmozley/freeitsm/issues/569)), and the shared ⓘ explanation component that came with them. User page: [Contracts - Data protection](Contracts#data-protection-720-569). Design and decisions: [Contracts-Data-Protection-Fields-Design](Contracts-Data-Protection-Fields-Design).

## Files

| File | What it does |
|---|---|
| `includes/contracts/data_protection.php` | The rules: allowed values, validation (`contractDpCheck`), writers, `contractDpEffective()` (what applies and what is open), `contractDpOpenSql()` (the same rules in SQL for the list filter) |
| `includes/contracts/dp_fields.php` | The form markup for the supplier dialog and the contract form, and `contractDpBootstrap()` (countries and safeguards for the JS) |
| `assets/js/contract-dp.js` | `ContractDp.fillSupplier/readSupplier/fillContract/readContract/viewHtml` |
| `assets/css/contract-dp.css` | Groups, greyed supplier values, the open pills, the settings box |
| `api/contracts/dp_settings.php` | GET / POST the TOMs review interval (POST needs `Cap::CONTRACTS_CONTRACT_TERMS`) |
| `includes/services/contracts.php` | `saveSupplier` / `saveContract` call `contractDpCheck()` before any write, then the writers; workflow payload gains `data_protection_open` and `data_protection_open_items` |
| `api/v1/resources/contracts.php` | `governance.data_protection` on read, the fields on write |
| `includes/info_tip.php`, `assets/js/info-tip.js`, `assets/css/info-tip.css` | The ⓘ component - usable on any page |
| `tests/contracts-data-protection.php` | 20 checks; see [Developer-Tests-Assets](Developer-Tests-Assets#testscontracts-data-protectionphp) |

## Schema

- `suppliers`: `dpa_required`, `dpa_status`, `dpa_signed_date`, `dpa_link`, `toms_status`, `toms_reviewed_date`, `toms_link`.
- `contracts`: the same seven, plus `dpa_own` and `toms_own` (the override switches) and `transfer_state` (`not_assessed` / `yes` / `no`).
- `contract_transfers`: `contract_id` (FK `fk_contract_transfers_contract`, cascade), `country_code` (ISO 3166-1 alpha-2), `mechanism` (`adequacy` / `scc` / `bcr` / `derogation` / `other`, or null), `link`.
- Setting `contracts_toms_review_months` in `system_settings` (default 12, 0 = off).

There is **no country table**: codes are validated against the list intl knows, and each reader sees the name in their own language through `Locale::getDisplayRegion()`.

## What applies, and what is open

One function decides both, so the contract page, the REST API and workflows can never disagree:

```php
function contractDpEffective(array $contract, ?array $supplier, array $transfers, int $reviewMonths, ?string $today = null): array
{
    $today = $today ?? gmdate('Y-m-d');
    $pick = function (string $kind) use ($contract, $supplier) {
        $own = !empty($contract[$kind . '_own']) || $supplier === null;
        $src = $own ? $contract : $supplier;
        ...
    };
    ...
    if ($dpa['required'] === 'yes' && $dpa['status'] !== 'signed') $open[] = 'dpa_unsigned';
    if (in_array($toms['status'], ['requested', 'received'], true)) $open[] = 'toms_unreviewed';
    if ($toms['review_due'] !== null && $toms['review_due'] <= $today) $open[] = 'toms_review_due';
    if ($state === 'yes') {
        if (!$transfers) $open[] = 'transfer_no_country';
        foreach ($transfers as $t) if (empty($t['mechanism'])) { $open[] = 'transfer_no_mechanism'; break; }
    }
```

`$supplier === null` (a customer contract, or no supplier) means the contract's own values always apply.

The list filter cannot call PHP per row, so the **same rules are written again in SQL**:

```php
function contractDpOpenSql(PDO $conn): string
{
    if (!contractDpReady($conn)) return '';
    $m = contractTomsReviewMonths($conn);
    $own = fn(string $k, string $field) => "CASE WHEN c.{$k}_own = 1 OR s.id IS NULL THEN c.$field ELSE s.$field END";
    ...
    return "(($dpaReq = 'yes' AND COALESCE($dpaSt, '') <> 'signed')"
         . " OR $toms IN ('requested', 'received')$due"
         . " OR (c.transfer_state = 'yes' AND (NOT EXISTS (SELECT 1 FROM contract_transfers ct WHERE ct.contract_id = c.id)"
         . "     OR EXISTS (SELECT 1 FROM contract_transfers ct WHERE ct.contract_id = c.id AND (ct.mechanism IS NULL OR ct.mechanism = '')))))";
}
```

> **TRAP:** two copies of one rule drift. `tests/contracts-data-protection.php` builds a set of ZZ contracts covering every rule and asserts that the PHP and the SQL pick exactly the same ones - change one, change both, and run it.

`$m` is an integer from `contractTomsReviewMonths()` (cast, clamped), never user text, which is why it can sit in the SQL.

## Validate before writing

`contractDpCheck($in)` runs at the very start of `saveSupplier` / `saveContract`, before the main row is written, so a bad transfer row can never leave a half-saved contract. Blank transfer rows (no country) are skipped; an unknown country, an unknown safeguard or a link that is not `http(s)://` is refused with a `validation` error.

## The ⓘ component

```php
function infoTipHtml(string $key, string $text): string
{
    $id = 'tip-' . preg_replace('/[^a-z0-9_-]/i', '', $key);
    $label = function_exists('t') ? t('common.info_tip.more') : 'More about this';
    return '<button type="button" class="info-tip" aria-label="' . htmlspecialchars($label) . '" aria-describedby="' . $id . '" aria-expanded="false" data-tip="' . $id . '">i</button>'
         . '<span role="tooltip" id="' . $id . '" class="info-tip-pop" hidden>' . htmlspecialchars($text) . '</span>';
}
```

To use it on another page: `require_once includes/info_tip.php`, echo `infoTipHtml('unique-key', t('...'))` beside the label, and load `assets/css/info-tip.css` and `assets/js/info-tip.js`. The JS is one delegated listener, so tips drawn later (in a dialog, after a fetch) work without set-up.

Three traps, each with a `TRAP:` comment in `info-tip.js`:

1. **Mouse press then click.** A press focuses the button (focusin opens the tip) before the click arrives, and the click would toggle it shut. `focusOpenedAt` ignores a click within 400 ms of a focus-open.
2. **Esc refocuses the button**, which would fire focusin and reopen it - the `refocusing` flag.
3. **Clipped forms.** The contract form card has `overflow: hidden`, which hid an open tip completely (found while taking the guide's screenshots). On open the tip moves to `<body>`, is `position: fixed` beside its button, follows any scroll, and sits at `z-index: 3500` - above dialogs (2000, previews 3200).

## Tests

```
php tests/contracts-data-protection.php
```

Against a TEST install: it makes a ZZ569 supplier and contracts through the real service and deletes them in `finally`.

## Design decisions

See the [decisions table](Contracts-Data-Protection-Fields-Design#decisions) - DPA and TOMs on the supplier with a per-contract override, transfers per contract, a fixed safeguard list, the 12-month reminder, the section always shown, and the decisions made while building.
