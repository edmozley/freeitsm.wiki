# Search corpus — Developer Guide

How searching inside tickets works underneath, and the handful of things about it that will bite you if nobody tells you.

The user-facing page is [Searching inside tickets](Searching-Inside-Tickets). The design reasoning — including the options that were **rejected** — is on [Full-text search](Full-Text-Search).

---

## 1. 📁 The files involved

Colour key: 🗄️ schema · ⚙️ shared service · 🔌 API · 🖥️ page · 🎨 CSS · 🧰 script · 🩺 diagnostics · 🧪 tests · 🌍 i18n

| 🎨 | File | What it does |
|---|---|---|
| 🗄️ | `database/freeitsm.sql` | `search_documents` — the corpus table, its two full-text indexes and the cascade foreign key |
| 🗄️ | `includes/db_verify_schema.php` | The same table as columns + PK, so an existing install gains it on Verification |
| 🗄️ | `includes/db_verify_indexes.php` | *Generated.* Carries the index **type** (`key` / `unique` / `fulltext`) |
| 🗄️ | `includes/db_verify_index_parse.php` | The shared parser, and `dbVerifyIndexTypeOf()` |
| 🗄️ | `scripts/gen_db_verify_indexes.php` | Regenerates the index list from `database/freeitsm.sql` |
| ⚙️ | `includes/search/search.php` | **THE search function.** Query parsing, scope→SQL, the two-query search, snippets |
| ⚙️ | `includes/search/corpus.php` | **The only writer.** Upsert/delete, HTML→plaintext, the scope constants |
| ⚙️ | `includes/search/indexer.php` | **`searchIndexTicket()` / `searchIndexArticle()` — the one definition of each source's corpus rows**, plus the dispatch subscriber that keeps tickets current |
| ⚙️ | `includes/search/extract.php` | Attachment text, tier 1. Its own guide: [Attachment text extraction](Attachment-Text-Extraction-Developer-Guide) |
| 🗄️ | `attachment_text` (table) | The **durable** extracted text. `search_documents` holds a derived copy |
| ⚙️ | `includes/services/knowledge.php` | `reindexForSearch()` — articles are indexed from here, by direct call. See §9a |
| ⚙️ | `includes/search/backfill.php` | Walks tickets then articles, calling the indexer. Batching and commits only |
| 🧰 | `scripts/search_backfill.php` | CLI wrapper — `--limit`, `--prune`, `--stats` |
| ⚙️ | `includes/ticket_events.php` | `ticketDispatchCreated()` — the one place `ticket.created` is announced from |
| ⚙️ | `workflow/includes/engine.php` | Where the subscriber is hooked in, next to the notification bell's |
| 🔌 | `api/tickets/search_content.php` | The inbox's content search. Builds a scope; decides nothing itself. **Tickets only** — it skips corpus rows with no `ticket_id` |
| 🔌 | `api/system/global_search.php` | ⌘K. Seven name-matching sources, then content hits as their own trailing group |
| 🎨 | `assets/js/command-palette.js` | `ticket_content` / `article_content` groups, rendered last |
| 🖥️ | `system/search/index.php` | **System → Search** — index status and the Rebuild button |
| 🔌 | `api/system/search_status.php` | Read-only counts, coverage and the server's minimum word length |
| 🔌 | `api/system/search_rebuild.php` | One **slice** of a rebuild per call. See §10 |
| ⚙️ | `system/includes/areas.php` | The `search/` card on the System landing page |
| 🖥️ | `tickets/index.php` | One new field in the search modal |
| 🎨 | `assets/js/inbox.js` | `performContentSearch()` and `renderContentSearchResults()` |
| 🎨 | `assets/css/inbox.css` | `.search-result-snippet`, `.search-field-hint`, `.search-results-note` |
| 🩺 | `api/system/debug-tools/D007_search_corpus.php` | Health check — table, indexes, FK, server settings, a live search |
| ⚙️ | `includes/search/records.php` | *Global Search (PR #537).* `searchRecordTypes()` - the registry of tasks, changes, problems, contracts and projects - their indexer, and `searchRecordVisibilityClause()`. See §12 |
| ⚙️ | `includes/search/global.php` | *Global Search.* The index version, `searchScopeForAnalystAllCompanies()`, `company:` resolution |
| ⚙️ | `includes/search/keywords.php` | *Global Search.* `searchExtractKeywords()` - `in:`, `after:`, `before:`, `company:`. Pure |
| ⚙️ | `includes/services/search.php` | *Global Search.* `GlobalSearchService::search()` - the one service every front door will call |
| 🧪 | `tests/search/run.php` | 41 assertions on parsing, scope and results |
| 🧪 | `tests/global-search-*.php`, `tests/support/global-search-fixtures.php` | Global Search: indexing, permissions, query, keywords, rebuild, service ([Developer Tests](Developer-Tests-Knowledge#global-search-tests)) |
| 🧪 | `tests/db-verify-indexes/run.php` | 27 assertions that the index list understands FULLTEXT |
| 🌍 | `lang/{en,pt-BR,nb,nn}/tickets.php` | `search_modal.content*`, `part_*`, `found_in`, `too_short`, `not_indexed` |

---

## 2. One corpus, not an index per table

`search_documents` holds **one row per searchable unit** — a ticket subject, a message, a note, and later an attachment's extracted text. They are all the same shape.

The temptation is a `FULLTEXT` index on `emails`, another on `ticket_notes`, and a `UNION`. Do not:

- **Relevance scores from different full-text indexes are not comparable.** Each is computed against its own index's corpus statistics, so there is no meaningful way to sort a note hit against an attachment hit.
- **Pagination then has nothing coherent to page by.**
- **Every new searchable thing** is another branch in the query, and another place to re-express the permission rules.

Adding a source is now an `INSERT` with a new `source_type`, not a new query path.

> **The duplication objection, answered:** yes, body text is copied. But `emails.body_content` is HTML, and indexing markup makes every ticket "contain" `div`, `span` and `style` — so a stripped plaintext copy is needed *anyway*. Derived text is being stored either way; the only question is whether it lives in one table or three.

---

## 3. ⚠️ `tenant_scope` — because NULL means opposite things

The single most important column to understand.

- A **ticket** with `tenant_id IS NULL` belongs to the **default company** — `activeTenantFilter()` only includes it when the caller's active company *is* the default.
- A **knowledge article** with `tenant_id IS NULL` is **shared with every company** — the exact opposite.

A nullable `tenant_id` alone would therefore make a row's scope depend on which `source_type` produced it. Instead the meaning is resolved at index time and written down:

| `tenant_scope` | Means |
|---|---|
| `company` | visible to `tenant_id` only |
| `default` | the source's NULL meant *the default company* |
| `shared` | the source's NULL meant *every company* |

Use `searchCorpusTicketScope()` / `searchCorpusArticleScope()` rather than deciding this at each call site.

---

## 4. The permission predicate goes *into* the query

`searchCorpusQuery()` takes a **scope structure**, never SQL:

```php
$scope = searchScopeForAnalyst($conn, $analystId, ['include_internal' => true]);
$res   = searchCorpusQuery($conn, $query, $scope, ['limit' => 25]);
```

`searchScopeToSql()` is the **only** place that becomes SQL. Two reasons, and the first is not stylistic:

**Post-filtering starves results.** If you search first and remove what the caller may not see afterwards, the index returns its top N by relevance, you discard most of it, and hand back three rows — while hundreds the caller *was* entitled to never made the top N. It fails worst for the least privileged user, who is also the least likely to be the one testing it. A portal user, who can see only their own tickets, would get an empty page almost every time.

**A SQL fragment in the interface welds it to MySQL.** FreeITSM computes the predicate; the backend merely applies it. Replicating *policy* into a second system is dangerous — passing a *computed filter* to a dumb store is ordinary.

⚠️ **An unspecified scope fails closed.** Leave `include_internal` unset and internal notes are hidden, not exposed. `tests/search/run.php` asserts this deliberately rather than relying on it.

---

## 5. Query translation is not pass-through

⚠️ **The single most surprising thing in this feature.**

MySQL will not index words below `innodb_ft_min_token_size`. In boolean mode, **requiring a term that is not in the index makes the entire query match nothing** — so passing a user's words through verbatim as `+word` turns "printer in the office" into zero results.

`searchParseQuery()` therefore:

- reads the server's minimum **at runtime** (it is not the same everywhere — WAMP ships `0`, stock MySQL is `3`)
- **drops** terms below it and returns them in `dropped`, so the UI can say *"ignored: in, of"* rather than showing an empty page
- strips any boolean operators the user typed — they are ours to add, not theirs to inject
- adds a **trailing wildcard** to each term, the documented mitigation for MySQL having no stemmer: `printer` then finds *printers*. It over-matches on short stems, which is the accepted trade

Keep the user-facing language tiny — words, `"phrases"`, `-exclusion`. The moment engine syntax reaches the UI, the engine has leaked into the product.

⚠️ **Exclusion is per-document, not per-ticket.** `battery -swells` still returns a ticket whose *subject* matches without the excluded word; a ticket only disappears when every one of its matching documents is excluded.

---

## 6. Two queries, in this order

```
1. rank    GROUP BY ticket, MAX(score), LIMIT n
2. detail  fetch the matching documents for just those tickets
```

The other order — fetch documents, collapse afterwards — reintroduces a top-N distortion, because the top 200 documents may collapse to a handful of tickets.

`MATCH()` must name **exactly** the columns of a full-text index, which is why there are two: `ft_search_docs (title, body)` and `ft_search_docs_title (title)`. Searching titles alone is impossible without the second one.

There is **no field weighting** inside a MySQL full-text index. Ranking a subject hit above a body hit means composing the score by hand.

---

## 7. ⚠️ InnoDB and uncommitted rows

**Rows written inside an uncommitted transaction are invisible to `MATCH ... AGAINST`.** The full-text cache is flushed at commit.

Consequences you will meet:

- An indexer **cannot write a row and search for it in the same transaction.**
- A test that inserts, searches and rolls back returns zero for *everything* — and will appear to pass its negative control while proving nothing.
- `searchBackfillRun()` therefore commits in batches, and D007 writes a real probe row and deletes it in a `finally` block rather than using a rollback.

---

## 8. 🩺 Settings that break search silently

Three server variables decide which words exist at all. None errors when wrong.

| Variable | Stock | If wrong |
|---|---|---|
| `innodb_ft_max_token_size` | 84 | Words **longer** than it are unindexed — *authentication*, *configuration* |
| `innodb_ft_min_token_size` | 3 | Words **shorter** than it are unindexed — short codes, abbreviations |
| `innodb_ft_enable_stopword` | ON | Common words dropped from the index |

⚠️ **WAMP ships `max_token_size=10`**, in the `[wampmysqld64]` section of `my.ini` — *not* `[mysqld]`, which is at the bottom of that file and unused. Every FreeITSM install on WAMP has long words silently unfindable until it is changed.

**D007 reads all three and says the fix in plain English.** Prefer running it to re-deriving any of this.

⚠️ After changing them, existing full-text indexes must be rebuilt.

---

## 9. Staying current — the dispatch subscriber

`includes/search/indexer.php` subscribes to `WorkflowEngine::dispatch`, alongside the notification bell, in its own try/catch. An index that cannot be written must not cost somebody their ticket.

### It reindexes the WHOLE ticket, on purpose

Every interesting event rebuilds the ticket's subject row, all its message rows and all its note rows, rather than the one row that changed. That looks wasteful and is the right trade:

- **Ordering-immune.** Some paths announce before the opening message is written and some after. Indexing "the row that just changed" would need every caller to fire at exactly the right moment, forever.
- **Self-healing.** Anything a missed or failed event left stale is rewritten by the next event on that ticket.
- **Cheap.** A ticket is a handful of rows and every write is an upsert.

The listened-for events are deliberately few: `ticket.created`, `ticket.note_added`, `ticket.reply_received`, `ticket.subject_changed`, `ticket.restored`, `ticket.deleted`. A status or priority change moves no words about, so indexing on it would be pure cost.

### ⚠️ Announce AFTER the commit

Both new call sites dispatch once their transaction has committed. Two reasons, and the second is the one that bites: a rolled-back ticket must never announce itself, and **InnoDB does not expose uncommitted rows to `MATCH...AGAINST`** (§7), so an indexer running inside the transaction writes rows that the very next search cannot see.

### 🔑 One definition, or results depend on how a ticket got indexed

`searchIndexTicket()` is the single description of what a ticket's corpus rows are, and **`searchBackfillRun()` calls it** — the backfill is now just "walk the tickets, batch, commit". The document construction used to be written out in both places.

If those two ever drifted, a search result would depend on whether a ticket happened to be indexed live or by a rebuild. That is close to undebuggable, because both paths look correct in isolation.

---

## 9a. Knowledge articles are indexed by a DIRECT CALL, not the seam

Deliberately different from tickets, and the difference is the point.

Tickets need the dispatch seam because **three** separate paths create them and share no code. Articles are the opposite: `KnowledgeService` is the only thing that writes `knowledge_articles`, so calling `searchIndexArticle()` from its five write points (save-update, save-create, archive, restore, purge) is both complete and obvious.

The events would also be the **wrong hook**. A newly created *draft* fires nothing at all — `knowledge.published` is withheld on purpose so a workflow does not announce a page nobody can open — yet a draft still needs indexing, because the palette deliberately shows analysts their own work in progress. *"The text changed"* and *"tell people about it"* are different questions for articles in a way they are not for tickets.

Two traps live in `searchIndexArticle()`:

- 🔑 **`NULL` tenant_id on an article means shared with EVERY company** — the exact opposite of a ticket, where it means the Default company. This is the entire reason `searchCorpusArticleScope()` exists separately from `searchCorpusTicketScope()`. It had been written and never called.
- 🔒 **`audience` maps onto `is_internal` failing CLOSED.** Anything not explicitly opened to `customer` or `public` counts as internal, so a future portal-facing search cannot leak an internal article by default.

Archived articles have their row **removed** rather than flagged, because the command palette has always excluded them — a search that disagreed with the rest of the product would be worse than one that finds less.

---

## 9b. ⚠️ `ticket.created` did not fire for most tickets

Worth knowing, because the same trap will catch anything else that subscribes here.

Until #1070, `ticket.created` was dispatched from exactly one place — `TicketsService::create()`, the analyst path. The self-service portal and the inbound-email ingest both write their own raw `INSERT INTO tickets` and never went near that service, so the event fired for a **minority** of tickets on any real service desk.

The mailbox file even documents the mistaken belief: its `ticket.reply_received` dispatch is deliberately suppressed for the opening message because *"ticket.created already covers that one"*. It did not, so a new emailed ticket announced nothing at all.

`includes/ticket_events.php` now builds the payload once from the stored row, and all three callers use it. Two fields are passed in rather than read, because they describe the **act** of creating rather than the ticket and legitimately differ per channel: `created_by` (analyst id, portal user id, or `null` for email — nobody signed in created it) and `requester_email`.

> **This changed behaviour beyond search.** A workflow triggered on `ticket.created` that had silently never run for emailed or portal tickets starts running. Check what is configured before updating a busy install.

---

## 9c. Adding a new source

1. Add a `SEARCH_SOURCE_*` constant in `includes/search/corpus.php`.
2. Call `searchCorpusUpsert()` with the right `tenant_scope` (§3) and `is_internal`.
3. Add it to `searchIndexTicket()` if it hangs off a ticket, so live indexing and the backfill both pick it up.
4. Add a `part_*` translation key in **every complete locale**, in the same commit.

Nothing in `includes/search/search.php` needs touching — that is the point of one corpus.

---

## 10. System → Search, and why the rebuild is chunked

`system/search/index.php` is the administrator-facing view of the corpus. Everything on it was already obtainable from **D007 — Search corpus health**, but D007 is a *diagnostic*: it lives under Debug Tools, prints a wall of environment detail, and is not where anyone looks to answer "is search working?".

The screen reports entries, tickets indexed against tickets total, articles indexed against articles total, when the index last changed, a breakdown by kind, and — importantly — **the server's minimum word length**, which is invisible from the application and is the single most common cause of a search that finds nothing.

### ⚠️ The rebuild runs in slices

`api/system/search_rebuild.php` indexes **one slice per call** (200 rows) and returns where it stopped. Since PR #537 the rebuild walks **stages**: the client sends `{stage, since_id}`, and each answer names the next `stage` and `since_id` to send, until `done`. The stages, and the old `since_ticket_id` protocol kept for an out-of-date page, are in §12.4.

The rebuild is the one operation here that scales with the size of the installation. A single request over years of tickets would run past `max_execution_time` and die halfway, leaving a partly-built index **and no way to tell how far it got**. Slicing also gives an honest progress bar rather than a spinner that cannot say whether anything is happening.

Three details that make it work:

- **`searchBackfillRun()` returns `last_ticket_id` and `tickets_remaining`.** Without the first the caller cannot resume; without the second it cannot show progress or know when to stop.
- **Knowledge articles ride on the final stage only**, via the `articles` option. They are not keyed by ticket id, so including them in every slice would re-index all of them every time.
- **The prune runs once, in the final stage.** One sweep over trashed tickets, records whose row is gone and Knowledge articles that no longer exist (§12.5), not per-slice work.

Rebuilding is always safe to repeat: every write is an upsert on `(source_type, source_id)`, so a slice that runs twice updates in place.

### What this screen deliberately does NOT have

The design in [Full-text search](Full-Text-Search) §8.4 puts two selectors here — *document extraction* and *search backend*. Neither is built, because each would offer exactly **one** option today. A dropdown with a single choice is furniture that implies a capability the product does not have. They belong here when there is something to choose between.

---

## 11. What is deliberately not built

- ~~Attachment text~~ — **built, both tiers.** See **[Attachment text extraction — Developer Guide](Attachment-Text-Extraction-Developer-Guide)**: `.docx`/`.xlsx`/`.pptx` and text formats with no dependency, PDFs and OCR through Apache Tika. That page also explains why a pure-PHP PDF reader is the wrong turn, and the two queue bugs worth learning from.
- **The two selectors on System → Search.** Extraction and backend, from §8.4. Deferred until either has a second option — see §10.
- **A second search backend.** The seam is built so it *could* be added; the argument for not writing one until an install needs it is §8.5 there.
- **Portal search.** `is_internal` is stored, but whether requesters get content search at all is an open product question — nothing here should be read as sufficient to expose it.

---

## 12. Global Search: records, scope keys and the service (PR #537)

[PR #537](Global-Search-PR-1-Review) by @cloudcogsio, the first of two Global Search PRs ([design](Global-Search-Design)). It puts five more kinds of record into the same corpus, judges them inside the query like everything else here, and adds the service that PR 2's results page, REST and MCP will all call. There is no screen yet; the only visible changes are Ctrl-K following Knowledge access lists (D9) and the staged rebuild.

### 12.1 Five record types, one registry

Tasks, changes, problems, contracts and projects get **one corpus row per record**: the title, and the record's text fields joined into a plain-text body. Which table, which columns and which module is written down once:

```php
function searchRecordTypes(): array
{
    return [
        SEARCH_SOURCE_TASK => [
            'table' => 'tasks', 'title' => 'title', 'body' => ['description'],
            'module' => 'tasks', 'group' => 'tasks', 'link' => 'task',
        ],
        // ... change, problem, contract, project
        SEARCH_SOURCE_PROJECT => [
            'table' => 'projects', 'title' => 'name',
            'body' => ['summary', 'goal', 'business_case', 'estimated_benefit', 'approval_notes', 'health_note'],
            'module' => 'projects', 'group' => 'projects', 'link' => 'project',
        ],
    ];
}
```

The indexer (`searchIndexRecord()`), the rebuild (`searchBackfillRecords()`), the permission clause (`searchRecordVisibilityClause()`), the module-to-type map (`searchModuleTypeClause()`) and the service all read it, so they cannot disagree about what a type is. Adding a type later is one entry here plus its index hooks.

All five tables read a NULL company as the Default company, as tickets do, so their rows get `searchCorpusTicketScope()` (§3).

**Keeping the rows current.** Each service calls `searchIndexRecordSafe()` after its own commit (projects once, in `ProjectsService::afterChange()`), and so do the writes that bypass the services: workflow task creation, task clones and their subtasks, repeat occurrences, the starters task text refresh, `ticketsFollowCompanyMove()`, tasks moved with a change, and template clean-up. It never throws:

```php
function searchIndexRecordSafe(PDO $conn, string $type, int $id): void
{
    try {
        if (defined('SEARCH_INDEX_FORCE_FAIL') && SEARCH_INDEX_FORCE_FAIL) {
            throw new RuntimeException('forced failure (test)');
        }
        if (!searchCorpusReady($conn)) return;
        searchIndexRecord($conn, $type, $id);
    } catch (Throwable $e) {
        error_log('[searchIndex] ' . $type . ' ' . $id . ': ' . $e->getMessage());
    }
}
```

`SEARCH_INDEX_FORCE_FAIL` exists so `tests/global-search-indexing.php` can prove a failed index still saves the record. A missed hook leaves a row **stale, never leaky**: who may see a record is judged on its live table (12.2), and the rebuild repairs the text.

### 12.2 The scope keys

The scope is still data, and `searchScopeToSql()` is still the only place it becomes SQL (§4). PR #537 added these keys:

| Key | What it does |
|---|---|
| `tenant_ids` | Every company the caller may see, instead of one active company. An empty list matches nothing, not even shared rows. `include_default` keeps its meaning (NULL rows of the Default company) |
| `allowed_modules` | Existing key, now also limits **source types** through `searchModuleTypeClause()`: ticket rows need Tickets, articles Knowledge, each record type its registry module. A type the map does not know is left out. Applied only when the key is present, so a raw scope (a test, a script) filters no types, as before |
| `record_clause` | Built by `searchRecordVisibilityClause()` in `searchScopeForAnalyst()`, so **every** corpus search gets it. Judges each record and each Knowledge article on its own table now (below) |
| `created_from_utc` / `created_to_utc` | The parent record's created date (from inclusive, to exclusive, UTC). A ticket's messages count by when the ticket was opened, so a ticket is never split across a range |
| `exclude_internal_notes` | Internal ticket notes out, everything else as it is. For API keys without `ticket_notes.read` (PR 2) |
| `knowledge_viewer` | The `KnowledgeViewer` to judge articles with, for an explicit company list |

`record_clause` is one part per type, each "not this type, OR this type and still visible":

```php
$sql .= " AND ($alias.source_type <> ? OR EXISTS (SELECT 1 FROM `{$def['table']}` x"
      . " WHERE x.id = $alias.source_id" . $cSql . $extra . $dSql . "))";
```

`$cSql` is the record's company **now** (`searchScopeCompanySql()` on its `tenant_id`), so a record moved to another company stops being found at once. For projects `$extra` is `projectVisibleSql()`, which keeps members-only projects hidden. `$dSql` is the date range. Knowledge articles get the same shape with `knowledgeVisibilitySql()` and lifecycle `unarchived` (drafts in, archived out), which is what makes Ctrl-K follow access lists (D9). A part that cannot be built becomes "not this type at all": fail closed, per type.

Ctrl-K's content block (`api/system/global_search.php`) asks only for ticket rows and articles (`source_types`), so the new types cannot take its few places.

#### ⚠️ A company list narrows, never widens

`searchScopeForAnalyst()` takes `$overrides`, and since PR 2 adds REST and MCP, a company list can arrive from an API key. So, after the overrides are merged, the list is cut down to what the analyst can reach, in the one place every scope is built (review follow-up `97cb3279c`):

```php
// TRAP: a caller's company list NARROWS, never widens (hardening from the
// PR #537 review). ...
if (function_exists('isMultiTenant') && isMultiTenant($conn)) {
    $reach   = array_map('intval', getAccessibleTenantIds($conn, (int)$analystId));
    $default = getDefaultTenantId($conn);
    if (isset($scope['tenant_ids']) && is_array($scope['tenant_ids'])) {
        $scope['tenant_ids'] = array_values(array_intersect(array_map('intval', $scope['tenant_ids']), $reach));
        $scope['include_default'] = !empty($scope['include_default']) && in_array($default, $scope['tenant_ids'], true);
    } elseif (empty($scope['tenant_id'])) {
        // tenant_id null with no list would render as "no company filter at all".
        $scope['tenant_ids'] = $reach;
        $scope['include_default'] = !empty($scope['include_default']) && in_array($default, $reach, true);
    } elseif ((int)$scope['tenant_id'] !== -1 && !in_array((int)$scope['tenant_id'], $reach, true)) {
        $scope['tenant_id'] = -1;
        $scope['include_default'] = false;
    }
}
```

Three cases: a list is intersected with the analyst's companies; "no company filter" on a multi-company install becomes "the companies you can reach"; and one named company the analyst cannot reach becomes `-1`, which matches nothing. `include_default` only survives when the Default company is really in the list. Do not move this check into the callers; a new front door would forget it.

#### ⚠️ Never search for a person with a hand-built scope

```php
// TRAP: a scope WITHOUT record_clause (built by hand - a test, a script) judges
// no task, change, problem, contract or project at all, members-only projects
// included. Never search for a PERSON with a hand-built scope: always
// searchScopeForAnalyst() / searchScopeForAnalystAllCompanies(), which always
// add the clause (noted in the PR #537 review).
```

A raw array is fine for a test that wants every row; on behalf of a person it would show members-only projects and records in other companies.

### 12.3 Grouping and counts

- `searchCorpusWhere()` is the one WHERE behind both `searchCorpusQuery()` and `searchCorpusModuleCounts()`, and both parse the query the same way (minimum word length and stopwords), so a group's count always equals the length of its own list.
- `searchCorpusQuery(..., ['group_by' => 'record'])` ranks **records** of any type. The record key is built in SQL:

  ```php
  return "(CASE WHEN $alias.source_type IN ($t) AND $alias.ticket_id IS NOT NULL"
       . " THEN CONCAT('ticket:', $alias.ticket_id)"
       . " ELSE CONCAT($alias.source_type, ':', $alias.source_id) END)";
  ```

  A ticket's subject, messages, notes and attachments collapse into `ticket:42`; a document stays `document:3` even when it hangs off a ticket. The default (`'ticket'`) grouping is unchanged for the inbox and Ctrl-K. `skip_count => true` skips the COUNT query for a caller that already counted.
- `searchCorpusModuleCounts()` returns, per results group, `COUNT(DISTINCT record key)` and the best score, strongest group first.

### 12.4 The staged rebuild and the index version

`searchRebuildSlice($conn, $stage, $sinceId)` in `includes/search/backfill.php` is one slice of the System → Search rebuild:

```php
/** The order the System screen's rebuild walks, one slice per call. */
const SEARCH_REBUILD_STAGES = ['tickets', 'task', 'change', 'problem', 'contract', 'project', 'final'];
/** Rows per slice: small enough that one call cannot time out on a slow box. */
const SEARCH_REBUILD_SLICE = 200;
```

- **`tickets`** runs `searchBackfillRun()` with `since_ticket_id`, `limit`, `articles => false` and `records => false`, exactly as the old rebuild did.
- **Each record type** runs `searchBackfillRecords()`, in id order from `since_id`, committing as it goes.
- **`final`** indexes the Knowledge articles, runs `searchBackfillPrune()` (12.5) and writes `search_index_version = 2` (`SEARCH_INDEX_VERSION` in `includes/search/global.php`). `searchIndexCurrent()` reads it: 2 means the corpus holds every type.

Each answer carries `done`, the next `stage` and `since_id`, and per-kind `indexed` counts; the page sends them back until `done`. An unknown stage is treated as `tickets`.

`searchBackfillRun()` gained a `records` option, which follows `articles` unless set, so `scripts/search_backfill.php` still does everything in one run - and only a full run writes the version. A sample (`--limit`) proves nothing, so it never does.

**The old protocol.** A copy of System → Search open in a browser from before the upgrade sends only `since_ticket_id`. `api/system/search_rebuild.php` answers it the old way - ticket slices, and on the last one everything else - so it can never loop:

```php
if (isset($in['stage'])) {
    echo json_encode(['success' => true] + searchRebuildSlice($conn, (string)$in['stage'], max(0, (int)($in['since_id'] ?? 0))));
    exit;
}

// The old protocol: tickets by since_ticket_id, the rest on the last slice.
$res = searchRebuildSlice($conn, 'tickets', max(0, (int)($in['since_ticket_id'] ?? 0)));
if ($res['stage'] !== 'tickets') {
    $rest = searchBackfillRun($conn, ['since_ticket_id' => PHP_INT_MAX, 'articles' => false, 'records' => true]);
    $res['indexed']['records'] = array_sum($rest['records']);
    $final = searchRebuildSlice($conn, 'final', 0);
    $res['indexed']['articles'] = $final['indexed']['articles'];
    $res['done'] = true;
}
```

`api/system/search_status.php` now also returns `records_indexed` and `records_total`, which System → Search shows as "tasks, changes, problems, contracts and projects indexed", with a line saying how many are missing.

### 12.5 The prune

`searchBackfillPrune()` removes rows whose source has gone: soft-deleted tickets (a hard delete is handled by the foreign key), rows of each registry type whose record no longer exists, and - since review follow-up `67c9b9add` - Knowledge articles that no longer exist:

```php
$st = $conn->prepare("DELETE sd FROM search_documents sd
                       WHERE sd.source_type = ?
                         AND NOT EXISTS (SELECT 1 FROM knowledge_articles x WHERE x.id = sd.source_id)");
$st->execute([SEARCH_SOURCE_KB_ARTICLE]);
```

Such rows were never shown (visibility is judged on the live table), but on a test install 198 of them made System → Search read "202 indexed of 2". Each type's sweep after the tickets is in its own `try`, logged on failure, so one missing table does not stop the others.

### 12.6 `GlobalSearchService` and the keywords

`GlobalSearchService::search($conn, $scope, $rawQuery, $opts)` in `includes/services/search.php` is the one service the results page, REST and MCP will call (D13).

- **It never reads the session.** Its caller builds the scope - `searchScopeForAnalystAllCompanies()` for a signed-in analyst (every company they may reach, NULL rows only when the Default company is among them). A scope that quietly came from somewhere else is how one caller ends up with another's permissions.
- **Keywords first.** `searchExtractKeywords()` (`includes/search/keywords.php`, pure, no database) takes out `in:`, `after:`, `before:` and `company:` before `searchParseQuery()` sees the text. A keyword inside quotes stays text; a bad value is a notice (`unknown_module:...`, `bad_date:...`), never an error.
- **`company:` only narrows.** It chooses from the companies the scope already covers:

  ```php
  private static function companyPool(PDO $conn, array $scope): array
  {
      if (isset($scope['tenant_ids']) && is_array($scope['tenant_ids'])) return array_map('intval', $scope['tenant_ids']);
      if (!empty($scope['tenant_id'])) return (int)$scope['tenant_id'] > 0 ? [(int)$scope['tenant_id']] : [];
      return [getDefaultTenantId($conn)];
  }
  ```

  A company that does not exist and one the reader cannot reach both give `company_not_found`, so a search never confirms that a company exists. When `company:` or a date changes the scope, the service rebuilds `record_clause`, and `document_clause` too, so documents are narrowed by their parents' companies.
- **The result.** With exactly one `in:` group: that group's ranked page (`group_by => 'record'`, default 20) with `next_offset`, taken from what the index ranked so pages never overlap. Otherwise: `searchCorpusModuleCounts()`, then the top three of each group. Display fields (title, reference, company, date, link) are read from each record's own table, never from the index.

### 12.7 Tests

`tests/global-search-{indexing,permissions,query,keywords,rebuild,service}.php`, with ZZ fixtures in `tests/support/global-search-fixtures.php` (two ZZgs companies, analysts with different reach, one record of each type per company, committed rather than rolled back because InnoDB hides uncommitted rows from `MATCH`, §7). Every denial has a positive control. Details: [Developer Tests - Knowledge, search & documents](Developer-Tests-Knowledge#global-search-tests).
