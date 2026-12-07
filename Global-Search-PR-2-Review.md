# Global Search PR 2 - review (#538)

[PR #538](https://github.com/edmozley/freeitsm/pull/538) by @cloudcogsio, "Global Search: results page, switches, previews, REST and MCP (Global Search PR 2)", tracking issue [#536](https://github.com/edmozley/freeitsm/issues/536). Merged 7 December 2026 (merge commit `85df59910`). Verdict: **Merge + fix**.

The second of the two PRs the [design](Global-Search-Design) planned (D10), on top of [PR 1](Global-Search-PR-1-Review). User page: [Global Search](Global-Search). Developer guide: [Global Search - Developer Guide](Global-Search-Developer-Guide).

## What it set out to do

The search itself, **off until an administrator switches it on** (System → Search):

- a **results page** (`search/?q=`), grouped by module with counts, previews, chips for `in:`, `after:`, `before:` and `company:`, and **More**;
- Ctrl-K's last row, **See all results for "…"**, and an optional **box on the home page**;
- **previews for projects and documents**, and a fix to every preview's **Open** link;
- **`GET /api/v1/search`** and the MCP tool **`global_search`**, both only while it is on;
- help (`search/help.php`, System help → Search), `lang/en` strings, three new test files and additions to two more.

## Verdict: Merge + fix

The design was followed point by point, every door checks the switch itself, and the scope for API keys is built from the shared rules rather than new ones. The one thing added on top is a gap between the search and FreeITSM's rule for confidential tickets and AI, which the PR could not easily have known about. All 17 related test files and the OpenAPI self-check passed on the merged code before the fix, and again after it.

## What was good - copy this

- **Off until switched on, at every door.** The page, its endpoint, Ctrl-K's row, the home box, REST (404 and not listed) and MCP each check `globalSearchEnabled()` themselves. A setting saved by a stale page is ignored while the search is off.
- **The API scope reuses the shared rules.** `searchScopeForApiKey()` takes companies from `readerCompanyScope()` (narrow, never widen), Knowledge from `KnowledgeViewer::forApiKey()`, and cuts to the analyst once more through `searchScopeForAnalyst()`. No new permission was invented.
- **"A search is a read."** What an MCP key may search follows its ticket text level - a key that may not read messages cannot find tickets by words only in their messages either. That is exactly the kind of thinking that keeps a search from becoming a side door.
- **The palette row waits for the server**, so `LT-001` + Enter still jumps to the asset. A small detail that would otherwise have broken a habit everyone has.
- **Found and fixed a real bug on the way**, in its own commit so it could be taken separately: every preview's Open link was relative to the current page.
- **Previews use each module's own gate** - `analystCanAccessProject()` and the download endpoint's `documentCanView()` - not a company filter of their own.
- **Every denial in the tests has a positive control**, and the PR reports **negative controls**: with the preview gates removed, the previews test fails 5 checks; with the home-box gate inverted, the UI test fails 3. That proves the tests can fail.
- **Honest about what it left**: questions for a decision (the MCP tool's sensitivity) and the tests already failing on `main`, listed rather than hidden.

## What was fixed on top, and why

### 1. Confidential tickets stay out of an AI's search (`d5e9809a1`)

FreeITSM's rule for AI is that a **confidential** ticket is never sent to an AI provider unless Tickets → Settings → General allows it. Every AI feature that reads many tickets leaves them out (`ticketAiExclusionSql()`); the ticket tools show one as "Confidential ticket". `global_search` had no such rule: through MCP or Talk, an AI could search words and get back a confidential ticket's reference and subject - and, even with the subject hidden, **a match alone tells the AI which tickets contain the words it searched for**.

So for MCP and Talk (the scope is given a ticket text level), under the default *block* policy, every row of a confidential ticket is left out:

```php
// includes/search/global.php - searchScopeForApiKey()
if ($ticketText !== null) {
    require_once __DIR__ . '/../ticket_sensitivity.php';
    $overrides['exclude_confidential_tickets'] = ticketAiExclusionSql($conn) !== '';
}
// includes/search/search.php - applied in the query
if (!empty($scope['exclude_confidential_tickets'])) {
    $sql .= " AND ($alias.ticket_id IS NULL OR NOT EXISTS (SELECT 1 FROM tickets ct WHERE ct.id = $alias.ticket_id AND ct.sensitivity = 'confidential'))";
}
```

The page and REST are unchanged: an analyst sees what they may open, and a REST key is not an AI. Tested in `global-search-service.php` (5 checks: the confidential ticket not found even by its note; positive controls for the ordinary ticket, the page, REST and the *allow* policy). With the fix switched off, the first check fails.

**The lesson:** a search tool for an AI is subject to the **same AI rules** as any tool that reads tickets - check `ticket_sensitivity.php` alongside module and company scope.

### 2. The System → Search panel's text size (`System -> Search: the Global Search panel's description ...`)

The panel's two descriptions used `srch-muted`, a class that sets only a colour, so they took the page's larger default size in the faintest grey. They now use the standard description size and grey (`--font-size-md` / `--font-size-sm`, `--text-muted`), like other System panels.

## Decisions

| # | Question in the PR | Answer |
|---|---|---|
| 1 | Should `global_search` start off for Talk (sensitive)? | **Kept as proposed: on by default** (my recommendation, for Ed to confirm) - it returns references, titles, companies and links, like `my_tickets`, and with confidential tickets now left out it carries nothing the other default tools do not. An administrator can untick it on System → AI tools. |

## How it was tested

On prtest (`freeitsm_prtest`), the merge before the fix and again after:

| Test | Result |
|---|---|
| `global-search-ui` | 40 / 40 |
| `global-search-previews` | 26 / 26 |
| `api-global-search` | 22 / 22 |
| `global-search-service` | 49 / 49, then **54 / 54** with the confidential checks |
| `global-search-rebuild`, `-indexing`, `-permissions`, `-query`, `-keywords` | 21, 38, 42, 21, 20 - all pass |
| `record-preview-security`, `document-project-members`, `ai-door-tools`, `module-access-coverage`, `mcp-person-tools`, `mcp-task-tools`, `browser-extension-keys`, `talk` | all pass |
| OpenAPI self-check | PASS |
| Guards (colours, font sizes, escaping, inline handlers, web exposure, `.htaccess`, GET writes, div balance, ids, notification labels) | all pass |
| GitHub Actions on the merge + fix | all five green |

The screen was checked in Chrome: the System → Search panel, the home page box, a results page for *vpn* (Knowledge, Tickets and Tasks groups), a ticket preview opened from a result, and Ctrl-K's *See all results* row.

## Files

| File | |
|---|---|
| `search/index.php`, `search/help.php`, `search/includes/header.php` | The results page and help |
| `assets/js/global-search.js`, `search-box.js`, `assets/css/global-search.css` | Page, box, chips |
| `api/search/query.php`, `api/system/global_search_settings.php` | Page endpoint; System → Search panel |
| `includes/search/switch.php`, `global.php`, `search.php`; `includes/services/search.php` | Switches; scopes; the SQL; the service |
| `includes/record_preview.php`, `api/system/record_preview.php`, `assets/js/record-preview.js` | Previews, Open link fix |
| `api/v1/resources/search.php`, `routes.php`, `openapi_schemas.php`, `spec.json` | REST |
| `includes/mcp/tools.php` | MCP `global_search` |
| `includes/waffle-menu.php`, `assets/js/command-palette.js`, `index.php` | Ctrl-K row, home box |
| `tests/global-search-ui.php`, `-previews.php`, `api-global-search.php` (+ service, rebuild) | Tests |

## What this means for users

Nothing changes until an administrator switches it on. Then: one search box (Ctrl-K, the home page, or `search/`) finds a word across eight kinds of record at once, shows only what the person may open, and previews each result in place. Other systems get it through the REST API, AI assistants through MCP and Talk - leaving confidential tickets out.
