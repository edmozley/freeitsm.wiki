# 🛠️ Global Search - Developer Guide

*User page: [Global Search](Global-Search). Design and decisions D1-D13: [Global Search - design](Global-Search-Design). The index, permissions and the service (PR 1): [Global Search PR 1 - review](Global-Search-PR-1-Review) and [Search corpus - Developer Guide](Search-Corpus-Developer-Guide). This page covers PR 2 ([#538](https://github.com/edmozley/freeitsm/pull/538), [review](Global-Search-PR-2-Review)): the switches, the page, Ctrl-K, previews, REST and MCP.*

## The shape

```
 System → Search  ── global_search_enabled / global_search_home_box (switch.php)
        │
 page  search/?q=          ─▶ api/search/query.php ─┐
 Ctrl-K "See all results"  ─▶ search/?q=            │   searchScopeForAnalystAllCompanies()
 home box (search-box.js)  ─▶ search/?q=            ├─▶ GlobalSearchService::search(scope, q, opts)
 REST GET /api/v1/search   ─▶ api/v1/resources/search.php ─ searchScopeForApiKey($key)
 MCP / Talk global_search  ─▶ mcpToolGlobalSearch() ─ searchScopeForApiKey($key, false, $textLevel)
```

**One service, many front doors, each with its own scope.** `GlobalSearchService::search()` never reads the session; a door builds a scope saying who is asking and what they may reach, and the service answers inside it. The same query through two doors with the same reach gives the same answer.

## Files

| File | Role |
|---|---|
| `includes/search/switch.php` | The two settings, `globalSearchEnabled()`, `globalSearchHomeBox()`, `globalSearchAvailableFor()` - small, because Ctrl-K loads it on every page |
| `includes/search/global.php` | `searchScopeForAnalystAllCompanies()`, **`searchScopeForApiKey()`** (REST and MCP), `globalSearchPickerData()` |
| `includes/search/search.php` | The scope keys applied in SQL - including `exclude_source_types` and `exclude_confidential_tickets` |
| `includes/services/search.php` | `GlobalSearchService::search()` (PR 1), `MAX_QUERY_LENGTH` |
| `search/index.php`, `search/help.php`, `search/includes/header.php` | The results page and its help |
| `assets/js/global-search.js`, `assets/js/search-box.js`, `assets/css/global-search.css` | The page; the box and its chips and pickers (shared with the home page) |
| `api/search/query.php` | The page's endpoint (session) |
| `api/system/global_search_settings.php`, `system/search/index.php` | System → Search's Global Search panel (administrators, CSRF) |
| `includes/waffle-menu.php`, `assets/js/command-palette.js` | `CP_GLOBAL_SEARCH` and the *See all results* row; `renderCommandPalette()` lifted out so the home page can load the palette |
| `index.php` | The optional home page box |
| `includes/record_preview.php`, `api/system/record_preview.php`, `assets/js/record-preview.js` | Previews for projects and documents; the Open link fix |
| `api/v1/resources/search.php`, `api/v1/lib/routes.php`, `api/v1/spec.json` | `GET /api/v1/search` |
| `includes/mcp/tools.php` | The `global_search` tool |

## The switches

```php
// includes/search/switch.php
function globalSearchAvailableFor(PDO $conn, int $analystId): bool
{
    if (!globalSearchEnabled($conn)) return false;
    $grants = modulesWithoutSwitchedOff($conn, getAnalystAllowedModules($conn, $analystId));
    return $grants === null || (bool)array_intersect(array_keys(searchApiModuleResources()), $grants);
}
```

- **Off by default**: unset means off, so an upgrade changes nothing (design D6).
- Every door checks `globalSearchEnabled()` itself - the page and its endpoint (404), Ctrl-K's row (`CP_GLOBAL_SEARCH`), REST (404, and not listed by `GET /api/v1/`), MCP (`available`).
- `global_search_home_box` only takes effect, and can only be **saved**, while Global Search is on: `api/system/global_search_settings.php` ignores `home_box` while the search is off, so a stale page cannot set it. A save that leaves out `enabled` leaves the switch alone.

## Ctrl-K's row: only after the server answers

```js
// assets/js/command-palette.js
if (window.CP_GLOBAL_SEARCH && q.length >= 2 && serverResults !== undefined) {
    ...
    pending.push(function () { window.location.href = BASE + 'search/?q=' + encodeURIComponent(typed); });
}
```

**TRAP:** the palette is a jump list. Typing `LT-001` and pressing Enter must open the asset; if *See all results* were added before the server answered, it would be the only row and Enter would open the results page instead.

## The REST and MCP scope - `searchScopeForApiKey()`

```php
// includes/search/global.php
function searchScopeForApiKey(PDO $conn, array $apiKey, bool $byKeyPermissions = true, ?string $ticketText = null): array
```

- **Modules** = the analyst's grants now ∩ the modules whose REST resource the key may `read` (`searchApiModuleResources()`). MCP passes `$byKeyPermissions = false`: an MCP key holds `mcp.read`, not resource permissions, so the analyst's modules decide, as for every other MCP tool.
- **Companies** = `readerCompanyScope($conn, $analystId, $keyScope)` - the shared *narrow, never widen* rule (6.1.0) - and then `searchScopeForAnalyst()` cuts to the analyst's companies once more (R1). A key scope that is neither null nor a list gives **no** companies: fail closed.
- **Internal notes** need `ticket_notes.read`; **documents** need `documents.read` (otherwise `SEARCH_NO_DOCUMENTS_CLAUSE`).
- **Knowledge** is judged with `KnowledgeViewer::forApiKey()`, as the REST Knowledge endpoints do.
- **What MCP searches follows the key's ticket text level** (`mcpTicketTextLevel()`): `none` searches a ticket's subject only, `notes` adds staff notes, `messages` adds the customer's messages and attachments - `exclude_source_types`. A key must not learn by searching what `ticket_summary` would not show it.
- **Confidential tickets and AI** - added on top of PR 2 ([review](Global-Search-PR-2-Review#what-was-fixed-on-top-and-why)):

```php
// includes/search/global.php - MCP and Talk (a ticket text level is given)
if ($ticketText !== null) {
    require_once __DIR__ . '/../ticket_sensitivity.php';
    $overrides['exclude_confidential_tickets'] = ticketAiExclusionSql($conn) !== '';
}

// includes/search/search.php - applied in the query
if (!empty($scope['exclude_confidential_tickets'])) {
    $sql .= " AND ($alias.ticket_id IS NULL OR NOT EXISTS (SELECT 1 FROM tickets ct WHERE ct.id = $alias.ticket_id AND ct.sensitivity = 'confidential'))";
}
```

  Under Tickets → Settings' default *block* policy, every row of a confidential ticket - subject, messages, notes, attachments - is left out of an AI's search. **TRAP:** even a reference alone would tell the AI which tickets hold the words searched for; a search is a way to *read* by asking. The page (an analyst) and REST (a key, not an AI) are unchanged.

## The MCP tool

`global_search` (`includes/mcp/tools.php`) - `'module' => null`, `'company_safe' => true`, `'sensitive' => true` (Ed, 7 December 2026: it starts off for Talk and Warbot until ticked on System → AI tools; MCP keys are unaffected), and an `available` callback: listed only while Global Search is on and the scope has at least one group. One line per record: `- [group] REF Title - Company - link`; no snippets, no record text. On System → AI tools it sits under *Other* (it spans modules).

## Previews for projects and documents

Two functions in `includes/record_preview.php`, reached through `recordPreview()`, written the file's way ([Record previews - Developer Guide](Record-Previews-Developer-Guide)):

- `recordPreviewProject()` - gate `analystCanAccessProject()` (members-only first, then the company); health from `projectDecorate()`, as every screen shows it.
- `recordPreviewDocument()` - gate `documentCanView()`, the download endpoint's own rule; lists only the parent records the reader may see (`documentVisibleParents()`). A document has no module of its own, so `RECORD_PREVIEW_MODULES['document']` is `null` and the module gate is applied per parent. Its Open link goes through `api/documents/download.php`, which authorises and logs; a **link** document has no Open link (that endpoint answers it with JSON).
- The preview endpoint now calls `Tz::init()` (dates in the reader's zone and format) and no longer returns exception text.

### The Open link fix

`entityLink()` returns paths relative to the **app** (`tickets/?ticket_id=1`). `record-preview.js` put them in `href` unchanged, so from `/change-management/` Open went to `/change-management/tickets/...`. Now:

```js
// assets/js/record-preview.js
var href = p.url && !/^(?:[a-z][a-z0-9+.-]*:|\/)/i.test(p.url) ? ROOT + p.url : p.url;
```

Absolute URLs and root-relative ones are left alone. `record-preview.js?v=2` on every page that loads it.

## Traps

- **Every door checks the switch itself** - there is no single gate in front of them.
- **The palette row waits for the server** (above).
- **A search is a read**: whatever a door may not show, it must not let anyone *search* either - ticket text levels for MCP, confidential tickets for AI, documents without `documents.read`.
- **`isMultiTenant()` is cached for a run** - tests make their companies first ([Developer tests - Knowledge](Developer-Tests-Knowledge#global-search-tests)).

## Tests

| Test | Checks | What it pins |
|---|---|---|
| `global-search-ui.php` | 40 | The page, endpoint and Ctrl-K row off and on; the home box (off, ticked while off, unset, on); the settings rule (kept while off, administrators only, never saved by GET, a partial save); an analyst with no covered module; an array `q`; no session; the badges |
| `global-search-previews.php` | 26 | Project and document previews, each refusal with a positive control: members-only project, another company, deleted, orphan and other-company documents, a parent the reader cannot see left unnamed, no module; a link document has no Open link |
| `api-global-search.php` | 22 | REST scope by key permission and company, 404 while off, the `GET /` listing, the OpenAPI check |
| `global-search-service.php` | 54 | PR 1's checks, plus the switch, the MCP text levels, document modules, the Default company, `doc_kind`, the query cut, and **confidential tickets left out for MCP under block** (positive controls: the ordinary ticket, the page, REST, the *allow* policy) |

See [Developer tests - Knowledge](Developer-Tests-Knowledge#global-search-tests).
