# Code traps

Some code in FreeITSM looks as if it could be simpler, and isn't. Usually a real install once proved why: a bug that lost data, leaked across companies or broke silently. Those rules are marked in the code itself, in one shape, so they're hard to miss and easy to find.

```php
// TRAP: never trust a serviceUrl the token does not vouch for.
//   Replies are POSTed to it WITH THE BOT'S ACCESS TOKEN, so an activity that
//   could name its own serviceUrl could collect that token.
```

- **`TRAP:`** then the rule, in one sentence, as an instruction.
- Then **why**, in a line or two — what goes wrong if you ignore it.
- The full story, if there is one, lives in the developer guide the file's header points to, not in the comment.

## Finding them

```bash
git grep -n "TRAP:"                         # every trap in the codebase
git grep -n "TRAP:" -- includes/messaging   # the ones in one area
```

**Before changing a file, read its `TRAP:` lines.** They are written for people and for AI coding assistants alike: a trap is the thing a confident edit is most likely to undo.

## A trap that applies everywhere

- **A file that throws `ServiceError` loads `includes/service_context.php` itself** - never relies on its caller. A missing class is a fatal error, not an exception, so the one caller that hadn't loaded it took a whole page down ([#288](Issue-288-Change-Failed-To-Open-With-Enforce-Approvals)). `tests/service-error-loaded.php` enforces it.

- **A centred row that can scroll uses `justify-content: safe center`**, never plain `center`. Centred content wider than its box spills past both edges, and the part past the start edge is outside the scroll range - no scrolling reaches it - and is not counted in `scrollWidth`, so a "does the container fit?" test passes while a button is lost ([#411](Issue-411-Header-Buttons-Out-Of-Reach)). Check each item's rectangle, not the container's width.

- **To get text out of HTML in the browser, parse with `DOMParser`, never `innerHTML` on an element of the page.** An element made by `document.createElement` belongs to the live document: even detached, it loads `<img src>` and fires `onerror`, so a stored `<img onerror>` runs on the page. A `DOMParser` document is inert ([#405](Tasks-ID-And-Hover-Card-PR-Review)). Where the HTML has already been through the sanitiser this is belt and braces; where it has not, it is the only safe way.

- **PHP keeps one `header_register_callback()` per request** - a second one silently replaces the first. `includes/login_return.php` uses it to add the return address to every redirect to the sign-in page; anything else that needs a header callback must chain to it ([#407](Login-Return-PR-Review)).

- **Anything that walks a workflow's `actions` must walk into branches** (`branch_if` / `branch_switch` hold their own action lists). Webhook encryption looked only at the top level, so a webhook inside a branch would have been stored in plain text - and the editor would have got it back still encrypted and encrypted it again on the next save. Use `webhookMapWebhooks()` or `WorkflowEngine::mapActionTree()` ([#364](Workflow-Branching-Developer-Guide-3-Safety-and-Tests#4-the-two-quiet-breakages)).

- **A war room column added in a release is read only through `warRoomHasCol()`** (`includes/warroom.php`). One unguarded clause in the channel list's unread count - `wm.thread_root_id` - returned HTTP 500 for the whole war room on an install that had not yet run Database Verification. Without the column, the feature switches off and administrators get a notice ([War Room - Developer Guide §7f](War-Room-Developer-Guide#7f--before-database-verification-590)). The same rule is worth following in any module: a page should never depend on a column that only Database Verification makes.

- **The shared header (`includes/waffle-menu.php`) is on every analyst page, so one wrong tag in it breaks them all.** A stray `</div>` after a dialog closed each page's own layout box in 5.12.0: Tickets → Settings drew nothing ([#453 / #454](Issue-453-454-Stray-Div-Broke-Page-Layout)). `tests/template-div-balance.php` (CI) checks every template's divs balance; `tests/page-div-balance.php` checks 124 real pages on a test install.

- **An element id in `includes/waffle-menu.php` is an id on every analyst page, so no page may reuse one.** `getElementById()` finds the header's element first: the signed-in devices window named its list `devicesList`, and the asset page's Devices tab, which already had that id, drew into the hidden window and spun for ever from 5.12.0 ([PR #520](Asset-Type-Layouts-Developer-Guide#11--the-shared-headers-ids-are-every-pages-ids-pr-520)). `tests/header-ids-unique.php` (CI) fails on any page that shares an id with the header; give a new header id a prefix of its own (`signedInDevicesList`).
- **Job logs: failures are always logged, and the log folder is never typed on a page.** `JobLog::levels()` adds `error` back whatever was saved; the folder is `FREEITSM_LOG_DIR` or `logs/` only. And `clearstatcache()` before reading a log's size, or a second read in one process misses new lines. See [Background jobs - Developer Guide §2b](Background-Jobs-Developer-Guide#2b-job-logs---a-file-per-run-630).
- **Ask AI about a job run has a fixed door: the three tool names in `mcpToolAllowed()` (`door === 'job_ask'`) ARE its permission.** Adding a name there hands that tool to Ask AI without the System -> AI tools tick that Talk and Warbot need - only ever a read tool about job runs or Knowledge. And never send log lines to an AI except through `jobRunDigestForAi()`, which cleans and fences them ([Background jobs - Developer Guide §2c](Background-Jobs-Developer-Guide#2c-problems-and-ask-ai-about-a-run-640)).
- **A background job's failure says where: pass it through `JobRun::where()`** - what failed, its address, the connection and the screen where it is set. A provider's own words ("Failed to connect to localhost port 8092") never say which of your connections that was. And a job's email reaches its log **outside** the `email_send_log` try in `emailLogRecord()`, so a send that table could not record is still in the run's log ([Background jobs - Developer Guide §2d](Background-Jobs-Developer-Guide#2d-a-failure-says-where-640)).
- **A header that draws the waffle button must also print its script.** `renderWaffleMenuButton()` draws `onclick="toggleWaffleMenu()"`, defined only by `renderWaffleMenuJS()`; the Global Search header had the first without the second from 6.0.0 to 6.2.0 and its waffle did nothing. `tests/waffle-script-present.php` fails any file that does that.
- **Global Search's *Newest first* sorts by the RECORD's created date, not `search_documents.source_datetime`.** A ticket's email and note rows and an article's row carry other dates; `searchRecordCreatedSql()` reads tickets and articles from their own tables. See [Global Search - Developer Guide](Global-Search-Developer-Guide#the-results-pages-two-layouts-630).

- **No `autofocus` on a page that is shown inside another page's frame.** The browser scrolls the outer page to show the focused field: System → Branding opened scrolled past its heading because its sign-in preview autofocused the email box. The sign-in pages skip it when `?preview=1`.

- **Ticket audit lines are written by the server, in the save - never from the browser.** `logAudit()` in `inbox.js` is a deliberate no-op and `log_ticket_audit.php` writes nothing ([#430](Complete-History-Developer-Guide)). Bringing either back writes every line twice; a new ticket field is audited in `TicketsService::updateTicket()`'s `$audits`.

- **A folder that holds stored files is created through the function that guards it, even when it is only a cache.** On an S3 install a custom Files storage folder may never have been created, so the first offline copy's plain `mkdir` made `<root>/offline` with no `.htaccess` or `web.config`. `copyKey()` and `keepUploadCopy()` now call `filesStorageRoot()` first, which runs `uploadPrepareDir()` ([PR #488](Files-Offline-PR-Review)). `filesOfflineRoot()` must stay side-effect free - every S3 download calls it.

- **"Live folders only" in Knowledge goes through `knowledgeLiveFolderSql()`**, never a hand-written `is_deleted = 0` (`includes/knowledge/visibility.php`). `knowledge_folders.is_deleted` arrives with Database Verification but the code arrives with the upgrade, so one bare `is_deleted = 0` fails every Knowledge request on an install that has not verified yet. The helper adds the clause only once the column exists ([#492](Knowledge-Folder-Soft-Delete-Developer-Guide#the-readiness-probe)).

- **A list that can be longer than one page is filtered, searched and paged by the server — never capped, then filtered in the browser.** The import preview loaded the first 1,000 rows and its chips hid or showed those, so on a 3,000-person directory the updates and skips sorted after row 1,000 could never be seen, though their counts were right ([#529](Issue-529-Import-Preview-Stopped-At-1000-People); `api/system/get_directory_sync_log.php`, `assets/js/directory-run-detail.js`).

- **Never set `X-CSRF-Token` yourself, and never keep a copy of the token.** `assets/js/csrf.js` adds it to every same-origin request, and when the page's token goes out of date (the session changed under an open tab) it fetches the new one and sends the request again - but only for a request whose token it added. A script that copied the token at load, or set the header itself, keeps failing until a reload ([#507](Issue-507-Restored-Tab-Refused-Every-Save); [CSRF protection §7.1](CSRF-Protection-Developer-Guide#71-a-token-that-went-out-of-date-gh-507)).

- **Table names are case-sensitive on Linux: write them exactly as `database/freeitsm.sql` creates them.** MySQL and MariaDB on Windows ignore the case of table names, so a wrong case passes every test on a Windows machine and fails on Docker, a Raspberry Pi or any Linux server. The War Room / MCP tool `morning_checks` read `morningchecks_results` (the table is `morningChecks_Results`) and so failed everywhere but Windows until after 6.1.0 ([Morning check schedules - Developer Guide](Morning-Check-Schedules-Developer-Guide#-the-ai-tool-morning_check_history-after-610-mcp-expansion-wave-2)). `tests/mcp-history-tools.php` scans for that spelling.

- **Anything written into `logs/` goes through `appLogPath()`** (`includes/app_logs.php`), never a path built from `__DIR__`. The folder is in the document root; the Intune syncs created it with a bare `mkdir()` and their logs were readable over the web from 1.0.0 to 6.1.0 ([write-up](Intune-Logs-Readable-December-2026)). `tests/app-logs-protected.php` fails on a hand-built path.

- **What failed inside a job run is a `details` reader, never extra `job_run_sources` rows.** Health treats each source's newest row as its current state, so a device written as a failing source stays "failing" until a success row is written for it - every item, every run. Read the job's own tables instead (`includes/job_registry.php` `details`, called through `jobRunDetails()`; [Background jobs - Developer Guide §2a](Background-Jobs-Developer-Guide#2a-what-failed-inside-a-run---the-details-reader-630)).

## Writing one

Add a `TRAP:` when you fix something that a sensible-looking change would bring back — and a test that fails if it does. Keep it short: a trap that runs to a paragraph is a design note, and belongs in the wiki.

Older code marks the same kind of rule with `🔴` or `⚠️` and a longer explanation. Those are just as binding; new ones use `TRAP:` so they can be listed.

---

**See also:** [Teams and Mattermost — Developer Guide](Teams-and-Mattermost-Developer-Guide) (where the convention started) · [Telegram — Developer Guide: the traps](Telegram-Channel-Developer-Guide#the-traps)

- **A test transaction does not cover the workflow engine** *(found 2026-12-05, [#426](Form-Submission-Actions-Developer-Guide#6b-the-way-back-to-the-request-gh-426))*: `WorkflowEngine` (`runActionList()`, `dispatch()`) writes through its own connection, so `$conn->beginTransaction()` ... `rollBack()` in a test neither sees what an action created nor removes it - a test left real tasks behind. Name test rows (`ZZ...`), delete them in `finally`, and check none are left.

- **`display: flex` (or grid, or block) beats the `hidden` attribute** *(hit again 2026-12-05, [#468](Knowledge-Feedback-Developer-Guide#8-%EF%B8%8F-traps-found-building-it))*: an element with a class that sets `display` stays visible when `hidden` is set, because the browser's `[hidden] { display: none }` is weaker. Add `.your-class[hidden] { display: none; }` beside the rule, or toggle a class instead.

- **A PHP arrow function (`fn() =>`) captures variables by value** *(found 2026-12-05, [#509](Change-Management-Developer-Guide#configuration-items-after-5190-509))*: `$mk = fn($t) => $made[] = create($t);` adds to a copy of `$made`, so the test's `finally` found nothing to delete and left two changes behind. When a helper must add to a list the clean-up reads, write `function (...) use (&$made) { ... }`.

- **A REST handler passes `apiRespond()` the payload, never `['data' => ...]`** *(found 2026-12-05, [#509](Change-Management-Developer-Guide#configuration-items-after-5190-509))*: `apiRespond()` wraps it in `data` itself, so `apiRespond(['data' => $rows])` answers `{"data": {"data": [...]}}` - and the OpenAPI self-check does not see it. Every new route also needs its entry in `api/v1/spec.json`; run `php api/v1/lib/openapi_check.php` before pushing.

- **A search scope's company list may only narrow, never widen** *(review of [PR #537](Global-Search-PR-1-Review), 2026-12-06)*: `searchScopeForAnalyst()` (`includes/search/search.php`) cuts `tenant_ids`, `tenant_id` and `include_default` back to `getAccessibleTenantIds()` after the caller's overrides, and `ticketScopeFilterForCompanies()` and `documentVisibilityClause()` intersect their lists the same way. Keep the cut where the scope is built, not in each caller: a REST or MCP front door that forgot it would let an API key name a company its analyst cannot reach ([Search corpus §12.2](Search-Corpus-Developer-Guide#122-the-scope-keys)).

- **Never search on behalf of a person with a hand-built scope** *(review of [PR #537](Global-Search-PR-1-Review), 2026-12-06)*: a scope array without `record_clause` judges no task, change, problem, contract or project at all - members-only projects and other companies' records included. Always build it with `searchScopeForAnalyst()` or `searchScopeForAnalystAllCompanies()`; a raw array is for tests and scripts that want every row (`TRAP:` in `searchScopeToSql()`).

- **A test never looks a company (or any row) up by name, and fills every required column** *(found 2026-12-06, [PR #537](Global-Search-PR-1-Review#3-test-fixtures-for-mysql-strict-mode-and-for-any-install-8aebd62cc))*: the Knowledge visibility harnesses looked up two companies by the names they have on one developer's install, so everywhere else id 0 went into foreign keys and they died before their first check; they now make their own with `kvCompanies()`. And under MySQL strict mode an `INSERT` that skips a NOT NULL column with no default fails (error 1364) where a lenient server quietly fills in a blank - a contract without `contract_number`, a task without `created_by_id`. Make your own ZZ rows, and name every required column.

- **`isMultiTenant()` is cached for the whole run** *(found 2026-12-06, [PR #537](Global-Search-PR-1-Review#1-a-company-list-can-narrow-never-widen-97cb3279c))*: a test that adds companies must ask it **after** its fixtures. Asked first on a single-company install, the answer stays "single company" for the rest of the run and every cross-company check fails falsely (`tests/global-search-permissions.php`).

- **A documents registry entry's list rules are exactly as narrow as its `can`** *(found 2026-12-06, [Listed to colleagues who could not open it](Listed-But-Not-Allowed-To-Open-December-2026))*: `documentEntityRegistry()` in `includes/documents.php` gives each parent type `can` (may you have the document) and `filter` / `companies` (what a list may show). If `can` calls a helper that checks more than the company - members-only projects did - the list rules must check it too, or titles and snippets reach people who cannot open them.

- **An endpoint that accepts a Software (`apikeys`) key for an inventory agent calls `extStampAgentUse()`** *(found 2026-12-06, [shared keys and machine lists](Shared-Keys-And-Machine-Lists-December-2026))*: the browser extension refuses a key once an agent has used it, because agent keys sit on every PC. An agent endpoint that forgets the stamp leaves its keys able to open the Watchtower summary.
- **A list of machines names only the reader's companies' and counts the rest** *(found 2026-12-06, same write-up)*: `SoftwareSeats::machinesFor()` - the Software machine lists and the `who_uses` tool share it. A new machine list reads it rather than its own query.
- **A counter is claimed in ONE statement** *(6.4.0, [Project numbering](Project-Numbering-Developer-Guide#4-claiming-a-counter---one-statement))*: `INSERT ... ON DUPLICATE KEY UPDATE next_value = LAST_INSERT_ID(next_value + 1)`, reading `rowCount()` before `lastInsertId()`. A SELECT then an UPDATE lets two records saved in the same second share a number; ticket numbers, asset tags and project numbers all follow this.
- **The second catalogue only REGROUPS** *(6.4.0, [Second account catalogue](Second-Account-Catalogue-Developer-Guide#5-the-regroup---the-whole-idea-in-one-function))*: `projectBreakdownByCatalogue()` moves rows of an existing breakdown under their catalogue account and never works an amount out again - that is why both views always total the same. Build the catalogue view from the same `by_account` object (budget.php does), and never drop an unmapped account: it goes on **Not mapped**.
- **A full-height System page has ONE scrolling container** *(6.4.0)*: on System → Chart of Accounts `.ac-container` is `flex: 1` and scrolls; a second panel given the same class took half the window and squashed the accounts table to one row. Put extra panels inside it.
- **Seeing a project is inherited downwards, changing it is not** *(6.4.0, [Nested projects](Nested-Projects-Developer-Guide#5-changing-deliberately-untouched))*: the team of a parent may SEE a members-only sub-project (`projectAncestorTeamHas()` / `projectAncestorTeamSql()` in visibility.php), but `projectCanChange()` / `projectIsTeam()` must never look upwards - a director on the directorate's project can view its department projects and change only those they have a role on. And a roll-up adds only the sub-projects the viewer may open, or a public parent's totals give away a members-only budget.
- **`projectListRows()` names its columns** *(6.4.0)*: a new `projects` column is not on the portfolio until it is added to that SELECT (with a has-column guard). `parent_project_id` was missed at first and the cards said nothing.
- **A project's `PRJ-` code is never retired** *(6.4.0)*: `projectIdFromRef()` finds a project by its PRJ- code, its id or its issued number, because the PRJ- code is in old emails, calendar entries and reports.
- **Every query that reads the `tickets` table adds the department rule itself** *(found 2026-12-06, [People pages listed tickets from other departments](People-Tickets-Ignored-Departments-December-2026))*: `ticketDepartmentScopeSql()` sits beside the company rule, never inside it (the company helpers also serve tables with no department). A ticket list or count that applies only the company rule shows subjects, statuses and owners the reader cannot open.
