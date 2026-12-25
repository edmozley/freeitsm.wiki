# PRs #620-#623 - upload limits, purchase order lists, contract rounding - review

Four pull requests by @cyber-nexus-75, merged 25 Dec 2026 - the same contributor as [PR #613](PR-613-PO-Filtering-Currency-Hardening-Review) and [PR #609](PR-609-Security-Fixes-Review). Each follows up a loose end from #613.

| PR | What | Verdict |
|---|---|---|
| [#620](https://github.com/edmozley/freeitsm/pull/620) | Server upload ceilings (PHP-FPM, Docker, nginx) raised so a 50 MiB portal screen recording reaches FreeITSM | **Merge + fix** (one test assertion) |
| [#621](https://github.com/edmozley/freeitsm/pull/621) | An unknown purchase order tile key shows no rows instead of every row | **Merge** |
| [#622](https://github.com/edmozley/freeitsm/pull/622) | Contract values rounded as exact decimal text, with the column's range enforced | **Merge** |
| [#623](https://github.com/edmozley/freeitsm/pull/623) | `GET /purchase-orders` says when its 500-row window was cut short (`meta.capped`) | **Merge** (conflict with #621 resolved) + schema documented |

## What was good - copy this

- **Each PR does one thing.** Four small, separately revertable changes instead of one large one - and each description ends with a *Merge Danger* note: which way the door swings, and how far a mistake would reach.
- **The facts were checked against the code, not assumed.** #620 reads the real 50 MB cap out of `api/self-service/upload_recording.php` and the real ceilings out of `docker/php.ini`, `.user.ini` and `deploy/nginx/freeitsm.conf`, and asserts the arithmetic between them; a change to any one of them fails the test.
- **Boundaries tested on both sides.** Exactly 50 MiB accepted and 50 MiB + 1 refused (#620); exactly 500 and 501 matches (#623); a value that rounds up across the 16-integer-digit edge of `DECIMAL(19,3)` (#622).
- **Fail closed, with every real case kept working.** #621 makes an unknown tile key match nothing - and the PR's test has positive controls for every key the Dashboard actually sends. I checked the Dashboard's own list (`DASHBOARD_TILES`, the `status:<id>` tiles, the cost-centre table's links) against `inTile()`: every key it can produce is handled, so nothing that works today changes.
- **Overlaps said up front.** #621 and #623 both edit `PurchaseOrdersService::list()`; both descriptions said so and how to combine them, and that is what I did.
- **No new dependency.** #622's exact rounding is about 100 lines of decimal-text arithmetic rather than requiring the BCMath extension.

## What changed on top, and why

### #620: the control assumed a clean JSON reply (Merge + fix)

`tests/api-uploads.php` sends a 53 MiB upload that must be refused, and expected FreeITSM's own JSON error. On my development server it failed with **400 and no JSON**. The cause is not FreeITSM: with PHP's `display_errors` on, PHP refuses an oversized body *before any FreeITSM code runs* and prints its warning into the reply in front of FreeITSM's JSON:

```
<b>Warning</b>:  PHP Request Startup: POST Content-Length of 55574826 bytes exceeds the limit of 8388608 bytes ...
{"error":{"code":"unauthenticated","message":"Invalid API key."}}
```

What the control proves is that the upload is **refused and nothing is stored** - so that is what it now asserts, with the error code checked only when the reply is JSON:

```php
    // TRAP: with PHP's display_errors on (a development server), PHP prints its
    // "POST Content-Length ... exceeds the limit" warning into the response before
    // FreeITSM runs, so the body is not JSON and $j is null. What this control proves
    // is that the upload is REFUSED and nothing is stored, so a refusal status with no
    // JSON passes; when there is JSON, its code must be one of FreeITSM's own.
    $controlRefused = ($c === 400 && ($j === null || $controlError === 'invalid_json'))
        || ($c === 413 && $j === null)
        || ($c === 422 && in_array($controlError, ['missing_file', 'invalid_file'], true));
```

The document count check is untouched, so an oversized upload that was *stored* still fails it.

### #621 + #623: one function, two changes

#623 turned `list()` into a wrapper over a new `listWithMeta()`; #621 had made the "is there a tile filter?" test strict (`empty()` reads the string `'0'` as *no filter*, which would show every PO). Merged in that order, the strict test moved into `listWithMeta()`:

```php
        // PR #621: a tile of '0' or an array is a filter (that matches nothing), never "no tile" -
        // empty() would read the string '0' as no filter and show every PO.
        $hasTile = array_key_exists('tile', $f) && $f['tile'] !== null && $f['tile'] !== '';
        if (empty($f['overdue']) && !$hasTile) {
```

The combined result passed both PRs' tests (tile keys 12/12, list pagination 8/8, the REST suite 45/45).

### #623: `meta.capped` documented

The OpenAPI document's shared `PaginationMeta` did not mention the new field; the live schema check does not look inside `meta`, so nothing would have caught it. It is now an optional, described property (`api/v1/lib/openapi.php`), and the document still validates against the OpenAPI 3.0 meta-schema.

## What each one changes for you

- **#620** - on **Docker**, and on **nginx / PHP-FPM** installs using the shipped config, a portal screen recording up to the 50 MB limit now uploads; a larger one gets FreeITSM's own "too large" message instead of a bare server error. Those installs now accept request bodies up to about 55 MB on every page - the recording feature needed that. Ordinary attachment limits are unchanged. **Apache with mod_php and IIS keep their own limits** (`php.ini`, and IIS's `maxAllowedContentLength`, 30 MB by default): raise them there if recordings are refused. See [Running on nginx](Running-on-nginx) and [Attachment size limits](Attachment-Size-Limits-and-Large-Emails-Developer-Guide).
- **#621** - nothing you can see, unless someone edits the address by hand: `?tile=` with a key that does not exist now shows an empty list rather than every purchase order.
- **#622** - a contract value is stored exactly as typed, to the currency's precision (JPY 0, GBP 2, KWD 3 decimals), rounding half away from zero. A value too large for the column (more than 16 digits before the point) is refused with a clear message instead of a database error, and the REST API refuses exponent text such as `"1e5"` in a string.
- **#623** - REST clients of `GET /purchase-orders` get `meta.capped`: `true` when more than the 500 matches looked through exist, so `meta.total` is not the install-wide count - narrow the filters to reach older rows.

## How it was tested

On the test install, after merging all four: the PRs' own tests - `recording-upload-limits` 11, `purchase-order-tile-keys` 12, `money` 106, `contract-value-decimals` 24, `purchase-order-list-pagination` 8, `purchase-orders-api` 45, `api-uploads` 53 (after the fix) - and every existing purchase order and contract suite: approvals 111, purchases orders 55, assistant 32 + 47, budgets 49, parties 49, companies 22, company workflow 40, cost centre billing 34, document view 15, lifecycle 30, lines 25, link search 20, money UI 28, party 24, send 23, tax 39, settings 19; contract notice 59, documents API 26, data protection 20, delete 7, assets 24, description lines 5, MCP contract tools 17. OpenAPI self-check PASS, OpenAPI 3.0 meta-schema valid, live schema check unchanged (the purchase order routes pass). The house guards all pass.

## Files

| | File | PR |
|---|---|---|
| 🟡 | `.user.ini`, `docker/php.ini`, `deploy/nginx/freeitsm.conf` | #620 |
| 🟢 | `tests/recording-upload-limits.php` | #620 |
| 🟡 | `tests/api-uploads.php` | #620 + my fix |
| 🟡 | `includes/services/purchase_orders.php` | #621, #623 |
| 🟢 | `tests/purchase-order-tile-keys.php` | #621 |
| 🟡 | `includes/money.php` (`Money::roundDecimal()`), `includes/services/contracts.php` | #622 |
| 🟡 | `tests/money.php`, `tests/contract-value-decimals.php` | #622 |
| 🟡 | `api/v1/resources/purchase_orders.php`, `api/v1/spec.json` | #622, #623 |
| 🟡 | `tests/purchase-order-list-pagination.php`, `tests/purchase-orders-api.php` | #623 |
| 🟡 | `api/v1/lib/openapi.php` (`PaginationMeta.capped`) | my addition |

Related: [Purchase orders - developer guide](Purchase-Orders-Developer-Guide) · [Running on nginx](Running-on-nginx) · [REST API: Contracts](REST-API-Contracts) · [PR #613 review](PR-613-PO-Filtering-Currency-Hardening-Review) · [Pull requests](Pull-Requests)
