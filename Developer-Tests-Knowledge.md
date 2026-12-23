# 🧪 Developer Tests — Knowledge, search & documents

Part of [Developer Tests](Developer-Tests). These are the suites where a wrong
answer *looks* like a right one, so nearly every assertion here is paired with a
**positive control**.

That is the theme of the whole page and worth stating once: a permission filter
that quietly does nothing returns a page full of plausible results, and a query
that matches nothing looks identical to an honest *"not in your tickets"*. So
every *"they could not see it"* is followed by *"…and this person, who should,
still can"*. Without the second half the first proves nothing.

| Test | Needs |
|---|---|
| [`knowledge-visibility/run.php`](#testsknowledge-visibilityrunphp) | Database, some parts local HTTP |
| [`knowledge-picture-descriptions.php`](#testsknowledge-picture-descriptionsphp) | Database (ZZ605D articles, removed) + HTTP + the mock AI server |
| [`knowledge-gaps/run.php`](#testsknowledge-gapsrunphp) | Database (rolled back) |
| [`search/run.php`](#testssearchrunphp) | Database |
| [`search-extract/run.php`](#testssearch-extractrunphp) | Nothing |
| [`document-permissions.php`](#testsdocument-permissionsphp) | Database (rolled back) |
| [`document-search-permissions.php`](#testsdocument-search-permissionsphp) | Database |
| [`global-search-indexing.php`](#global-search-tests) | Database (ZZgs rows, removed) |
| [`global-search-permissions.php`](#global-search-tests) | Database (ZZgs rows, removed) |
| [`global-search-query.php`](#global-search-tests) | Database (ZZgs rows, removed) |
| [`global-search-keywords.php`](#global-search-tests) | Nothing |
| [`global-search-rebuild.php`](#global-search-tests) | Database (ZZgs rows, removed) |
| [`global-search-service.php`](#global-search-tests) | Database (ZZgs rows, removed) |
| [`knowledge-help-centre-documents.php`](#testsknowledge-help-centre-documentsphp) | Database |
| [`knowledge-folder-navigation.php`](#testsknowledge-folder-navigationphp) | Chrome or Edge, no database |
| [`knowledge-article-links.php`](#testsknowledge-article-linksphp) | Chrome or Edge, no database |
| [`knowledge-back-to-list.php`](#testsknowledge-back-to-listphp) | Chrome or Edge, no database |
| [`knowledge-article-preview.php`](#testsknowledge-article-previewphp) | Nothing |
| [`knowledge-link-picker-editor.php`](#testsknowledge-link-picker-editorphp) | Chrome or Edge, no database |
| [`knowledge-recycle-tags.php`](#testsknowledge-recycle-tagsphp) | A TEST database and that install over HTTP (ZZ rows, removed) |
| [`knowledge-recycle-tags-browser.php`](#testsknowledge-recycle-tags-browserphp) | Chrome or Edge, no database |
| [`ai-embeddings.php`](#testsai-embeddingsphp) | Nothing |
| [`help-search.php`](#testshelp-searchphp) | Nothing; a throwaway database for the build, the access check and the question set |
| [`help-assistant.php`](#testshelp-assistantphp) | Nothing; a throwaway install over HTTP for the rest (ZZ analysts, removed) |
| [`help-vectors.php`](#testshelp-vectorsphp) | Nothing; a throwaway database; it starts the stand-in server `tests/ai-compatible/mock.php` itself |
| [`help-ask.php`](#testshelp-askphp) | Nothing; a throwaway database; it starts the stand-in server itself |

---

## `tests/knowledge-visibility/run.php`

### What it tests

Whether one company's knowledge can reach another company's people. It is a
**runner**: it executes the seven numbered harnesses beside it in order and
reports which failed.

| Part | The question it asks |
|---|---|
| `01_webchat_scope.php` | Can one company's anonymous **website visitor** be answered out of another company's knowledge base? |
| `02_write_path.php` | Does `KnowledgeService` validate company and audience when **writing**? |
| `03_readers.php` | Does every analyst-facing surface respect the company the analyst has **switched to**? |
| `04_rest_api.php` | Does an API key scoped to one company see only that company's articles — **but still the shared ones**? |
| `05_lms.php` | Can the LMS build a lesson from an article it should not have? |
| `06_gap_analysis.php` | Does the assistant judge one company's tickets "already covered" by another's articles? |
| `07_acl.php` | Folders, the access list, and the two permission models. |

### How the interesting ones work

**`03_readers.php` drives the real endpoints over HTTP with a forged session, as
a restricted analyst.** That is the point — a scoped query proves nothing if the
endpoint in front of it never applies the scope.

**`04_rest_api.php` has a trap worth knowing about.** The second half is the hard
part: the generic `apiKeyTenantFilter` treats `NULL` as *"the Default company's"*,
which would hide every **shared** article from a non-Default key. So the test
asserts both directions — not another company's, but yes to the shared ones.

**`05_lms.php`** makes the same argument the Forms audience test does: the picker
hiding a title is not enough, because it posts an id, and `ai_author.php` is gated
on `LMS_MANAGE` rather than on Knowledge. The real test is whether a **guessed id**
still yields a body.

**`06_gap_analysis.php`** documents a mismatch precisely: `gapWindowSql()` always
company-scoped the *ticket* side, while the *article* side had no tenant filter
at all — the two halves of one comparison disagreeing about whose data was in
scope.

**`07_acl.php`** runs inside one transaction that is **always rolled back**, so it
is safe against a live database.

`_bootstrap.php` beside them is a shared helper, not a harness — it is included by
each part and has no assertions of its own.

### Run it

```
php tests/knowledge-visibility/run.php
```

Or one part on its own, e.g. `php tests/knowledge-visibility/07_acl.php`.

Since 6 December 2026 every part makes its own two companies with `kvCompanies()`
in `_bootstrap.php` (`ZZ KV ... Company One` and `Two`, removed when the run ends), so
the harnesses run on any install. They used to look two companies up by name from
one development install, and elsewhere died before their first check
([PR #537 review](Global-Search-PR-1-Review#3-test-fixtures-for-mysql-strict-mode-and-for-any-install-8aebd62cc)).
Never look a company up by name in a test - make your own.

### Reading the result

`All Knowledge visibility harnesses passed.` and exit 0. Otherwise it prints
`FAILED:` and the harness names, and exits 1.

### If it fails

**Any leak here is a live cross-company data leak.** Fix it at the query, not at
the surface that happened to be tested — the reason there are seven harnesses is
that there are seven ways in.

---

## `tests/knowledge-gaps/run.php`

### What it tests

The knowledge gap assistant's **clustering**. The interesting behaviour is
emergent: does a pile of real tickets actually collapse into the right questions,
and do the one-offs stay out? You cannot answer that by reading the code — only
by feeding it a pile whose right answer you already know.

### How it works

Everything runs inside **one transaction which is always rolled back**, so it is
safe against a live database.

It runs in **"wording" mode by default**, which needs no OpenAI key and spends
nothing. The clustering logic under test is identical; only the similarity
function differs.

⚠️ Every negative assertion is paired with a positive control. *"The one-offs did
not cluster"* proves nothing on its own — it is equally true of a harness that
silently clustered nothing at all.

### Run it

```
php tests/knowledge-gaps/run.php
```

If it reports the write-up schema is not ready, run **System → Database
Verification**.

### If it fails

Clustering has changed shape. Check the control assertions first: if *those*
failed, nothing clustered and the tuning is broken rather than merely different.

---

## `tests/search/run.php`

### What it tests

Three things, all of which can be wrong while looking right:

1. **Query translation.** What a person types is not what MySQL is asked. Terms
   too short to be indexed must be **dropped**, because requiring one in boolean
   mode makes the whole query match nothing — the difference between "search
   works" and "search mysteriously returns nothing for that phrase".
2. **Scope goes into the query.** Every *"it was excluded"* assertion has a twin
   showing the same row **is** returned once the predicate is relaxed. Without
   that twin, a filter matching nothing at all would pass.
3. **The result shape.** Hits collapse to their ticket and report which parts
   matched, because a user thinks in tickets — one ticket with the term in four
   replies must not flood the page.

### How it works

Writes a handful of rows with a reserved `source_type` and deletes them in a
`finally` block. ⚠️ It **cannot** use a rolled-back transaction: InnoDB does not
expose uncommitted rows to `MATCH ... AGAINST`.

### Run it

```
php tests/search/run.php
```

### If it fails

- **Translation** — a search phrase now returns nothing. Look at the minimum
  indexed word length and what the translator does with short terms.
- **A scope twin** — if the exclusion passes but its twin fails, the filter is
  excluding everything, not just what it should.

---

## `tests/search-extract/run.php`

### What it tests

Attachment text extraction: reading words out of an uploaded file so they can be
searched.

### How it works

Builds **real files** in a temporary directory and reads them back — including a
minimal but genuinely valid `.docx`, which is a zip with `word/document.xml`
inside. No database, no HTTP: it exercises `includes/search/extract.php` alone,
because the risky part of attachment indexing is the **file handling**, not the
SQL.

🔑 **The hostile cases matter most.** An attachment arrives from anyone who can
email the service desk, so *"a zip bomb is refused"* is a more useful assertion
than *"a Word document is read"*.

### Run it

```
php tests/search-extract/run.php
```

25 assertions, no fixtures needed — this is a good first test to run on a fresh
checkout.

### If it fails

A refused-hostile-file assertion going red means the extractor will now try to
process something it should reject. That is a denial-of-service risk on a queue
anyone can post to.

---

## `tests/document-permissions.php`

### What it tests

A document is visible **if and only if** you can see something it is attached to.

🔑 The same question is asked **twice by the product**, and the two must always
agree:

- `documentVisibilityClause()` — the **set**, used by search
- `documentCanView()` — the **row**, used by download

*A document you cannot find but **can** download is the whole bug this design
exists to prevent.*

### How it works

Writes to scratch records inside a transaction and rolls back. Every *"cannot
see"* is followed by the same analyst being granted the parent and then seeing
the document.

### Run it

```
php tests/document-permissions.php
```

### If it fails

If the set and the row disagree, say so explicitly in your fix — decide which is
right and change the other. Do not fix only the one the test named.

---

## `tests/document-search-permissions.php`

### What it tests

That search does not return a document you cannot see.

⚠️ **This is the one that matters.** A corpus row carries a tenant and an internal
flag, which is enough to judge a *ticket*. It is **not** enough to judge a
*document*, whose visibility lives in other tables entirely — so a document row
has to satisfy the same at-least-one-visible-parent rule the download endpoint
applies.

### How it works

Searches the real corpus as a real analyst. Every denial is paired with a
positive control: the same analyst, the same document, the module granted. A test
that only proves absence passes just as happily when the index is empty, the word
is below the full-text minimum, or the query is broken.

### Run it

```
php tests/document-search-permissions.php
```

### If it fails

A denial going red is a leak through search — someone can see the existence and
title of a document they have no route to. Treat as blocking. A *control* going
red means documents have stopped being indexed at all.

---

## Global search tests

`tests/global-search-indexing.php`, `-permissions`, `-query`, `-keywords`, `-rebuild` and `-service`, with shared fixtures in `tests/support/global-search-fixtures.php`. Added by [PR #537](Global-Search-PR-1-Review) (@cloudcogsio), the first Global Search PR; how the code works is in [Search corpus - Developer Guide §12](Search-Corpus-Developer-Guide#12-global-search-records-scope-keys-and-the-service-pr-537).

### What they test

| Test | Checks | What it pins |
|---|---|---|
| `global-search-indexing.php` | 41 | One corpus row per task, change, problem, contract and project; every text field in the body as plain text; NULL company read as the Default company; re-indexing in place; a vanished record taking its row with it. Then every write path keeps the row current, including the writes that bypass the services, a cloned task and its subtasks, and a forced index failure (`SEARCH_INDEX_FORCE_FAIL`) that still saves the record |
| `global-search-permissions.php` | 42 | Modules, companies, the Default company, shared and company-B articles, members-only projects, archived and draft articles, deleted documents, a record moved to another company without a re-index, empty company sets, older scopes unchanged; an article on a Knowledge access list, in the Global Search scope and in Ctrl-K's exact scope (D9); a document found through its parent in another company, hidden from an analyst without that company, **not widened by a caller naming a company the analyst cannot reach**, and kept to its own company when its parent moves |
| `global-search-query.php` | 21 | `group_by => 'record'`; every group's count equal to its own list's total while hidden records sit in the index; the created date taken from the parent record |
| `global-search-keywords.php` | 20 | `searchExtractKeywords()`: `in:`, `after:`, `before:`, `company:` anywhere in the text, quoted keywords kept as text, bad values as notices. No database |
| `global-search-rebuild.php` | 16 | A record slice indexes what exists and reports `last_id` and what is left; the prune removes orphaned rows and keeps live ones; the stages walk to `final` and mark the index current; a sample run, or one without the record types, does not; the old `since_ticket_id` protocol still works |
| `global-search-service.php` | 54 | `GlobalSearchService`: fails closed, explains non-answers, `company:` (documents narrowed by their parent's company; a one-company scope it cannot widen), groups, paging, a stopword dropped alike by the counts and the list; *(PR 2)* the switch, the REST key scope, the MCP ticket text levels, documents through every module, the Default company, `doc_kind`, the query cut, and **confidential tickets left out of an AI's search** under *block* (positive controls: the ordinary ticket, the page, REST, *allow*) |
| `global-search-ui.php` *(PR 2)* | 40 | The page, its endpoint and Ctrl-K's row off and on; the home box (off, ticked while off, unset, on); the settings rule (kept while off, administrators only, never saved by GET, a partial save); an analyst with no covered module; an array `q`; no session; the badges |
| `global-search-previews.php` *(PR 2)* | 26 | Project and document previews, each refusal with a positive control (members-only project, another company, deleted / orphan / other-company documents, a parent the reader cannot see left unnamed, no module); a link document has no Open link |
| `api-global-search.php` *(PR 2)* | 22 | `GET /api/v1/search`: scope by key permission and company, 404 while off, the `GET /` listing, the OpenAPI check |

### How they work

`gsFixtures()` makes two ZZgs companies (A and B), analysts with different reach (`full`, `onlyA`, `member`) and one record of every searchable type in each company, all containing the same made-up word; `gsFixturesDrop()` removes every row by id in `finally`. Rows are **committed**, never rolled back, because InnoDB does not show uncommitted rows to `MATCH ... AGAINST`.

Every denial has a positive control: the same record, found by someone who may see it.

⚠️ **`isMultiTenant()` is cached for the whole run.** `global-search-permissions.php` asks it only after the fixtures have added their companies; asked first, a single-company install stayed "single company" for the run and the cross-company checks failed falsely. Run the files once on a single-company install and once with a second company.

### Run them

```
php tests/global-search-indexing.php
php tests/global-search-permissions.php
php tests/global-search-query.php
php tests/global-search-keywords.php
php tests/global-search-rebuild.php
php tests/global-search-service.php
```

### If one fails

A denial going red in `-permissions` or `-service` is a leak through search: someone can see a record, or its title and snippet, that they cannot open. Treat it as blocking. A positive control going red usually means the index is empty (run the rebuild) or the word is below the server's minimum word length.

---

## `tests/knowledge-help-centre-documents.php`

### What it tests

Which documents a self-service requester can download from the Help Centre ([#177](https://github.com/edmozley/freeitsm/issues/177), 3.7.0). The rule: a document on a knowledge article is downloadable by anyone who may read that article in the Help Centre, unless that attachment is **Hidden**.

- **Positive controls first:** a shown document on a customer article downloads, byte for byte; so does one on a public article, and (multi-company) one on the requester's own company's article.
- **Every refusal:** the same document set to Hidden; an internal, unpublished or archived article; another company's article; a document only on a contract **even with the flag set by hand**; an id that does not exist.
- **Two pins:** one file hidden on a readable article and shown on an unreadable one is refused; show it on the readable one and it downloads; the other pin is untouched.
- **The article page** lists exactly its shown documents; setting the article back to analysts only takes its documents out with it.
- **A requester marked as left** fails the endpoint's first check.

### How it works

Uses the functions the portal endpoints call - `helpCentreDocumentForPortalUser()` decides `get_article_document.php`, `helpCentreArticleDocuments()` fills `get_knowledge_article.php` - against throwaway rows named `zz-test-hc` (a portal requester, articles, documents, links and real files in document storage), deleted by id in a `finally` and checked gone.

**Before Database Verification** has added `document_links.show_in_help_centre`, it runs a smaller set instead: a document still attaches to an article, and the Help Centre lists and serves nothing. Every upgraded install is in that state until verification runs, so it is tested rather than assumed.

### Run it

```
php tests/knowledge-help-centre-documents.php
```

### If it fails

A **refused** check going red is a leak: customers can download something they should not. Treat it as blocking a release. A **positive control** going red means the feature has stopped working, usually because "may this requester read this article" no longer comes from `portalCanReadArticle()`.
---

## `tests/knowledge-folder-navigation.php`

### What it tests

That clicking a folder takes you from an open article to that folder's list, that **Home** does the same and clears the address bar, and that a folder click while editing leaves the editor and its draft on screen ([#250](Issue-250-Folder-Click-Left-Article-Open), PR #251).

It cuts the real `selectFolder()`, `syncArticleUrl()` and `showView()` out of `assets/js/knowledge.js`, runs them on a bare page in headless Chrome through `tests/support/ticket-workspace-browser.php`, and fails if it cannot find any of the three - so renaming one does not quietly pass.

Run: `php tests/knowledge-folder-navigation.php` - 6 checks; the PR reports the first two fail on the old code. ⚠️ If it hangs on Windows, close any headless `chrome.exe` left running with a profile in `%TEMP%\freeitsm_embed_*` and run it again - it passes 6 of 6 from a clean start (see [PR #252](Issue-252-Article-Links-Did-Not-Open)).

---

## `tests/knowledge-article-links.php`

### What it tests

That a link to an article (`?article=N`) opens it with its folder selected and that folder's list behind it, in all four layouts (List, Cards, Tree, Details), on a knowledge base whose top level holds only folders - and that a link inside that article does the same for an article in another folder ([PR #252](Issue-252-Article-Links-Did-Not-Open)).

Two cases added in the review:

- a link to an article whose folder is **not in the analyst's tree** opens it and leaves the selection on **All articles**
- opening an article from the list (`viewArticle()` directly, as a row click or search result does) **does not move the folder**

It cuts the real `loadFolders()`, `renderFolderTree()`, `loadArticles()`, `viewArticle()`, `syncArticleUrl()`, `showView()` and the link handler out of `assets/js/knowledge.js`, stubs `fetch` with a fake server, and runs six pages in headless Chrome through `tests/support/ticket-workspace-browser.php`. The fake list's empty state says `Keine Artikel`, so a wait on English text cannot pass.

Run: `php tests/knowledge-article-links.php` - 10 checks. Controls: the PR's original `knowledge.js` passes 8 and fails the 2 review cases; the code before the PR fails all 8 layout checks.

---

## `tests/knowledge-back-to-list.php`

### What it tests

That **Back to list** shows the list already in the page instead of reloading the module: a plain click stays on the page, shows the list, fetches nothing and leaves `?folder=` in the address bar; Ctrl-click is left to the browser; after an article reached from the recycle bin it fetches the real list exactly once, with the search and tags; and a list that never loaded is fetched.

It cuts the real `kbBackToList()`, `syncArticleUrl()` and `showView()` out of `assets/js/knowledge.js` and the real link out of `knowledge/index.php` (pointing its `href` at `./?zz=reloaded`, so a reload shows), and runs them in headless Chrome through `tests/support/ticket-workspace-browser.php`.

Run: `php tests/knowledge-back-to-list.php` - 8 checks. On the old plain link the first fails. ⚠️ On 2026-11-08 the browser helper hung on the maintainer's machine, with Chrome's network service crashing in its log, so the 8 were confirmed by loading the generated page straight into headless Chrome, and the same behaviour live on the real page.
---

## `tests/knowledge-article-preview.php`

### What it tests

`knowledgeArticlePreview()`, the one plain-text preview of an article body ([PR #255](Issue-255-Article-Previews-Showed-HTML-Codes)): named, numeric and hex entities decoded; escaped markup (`&lt;b&gt;`) becoming the text `<b>`; words kept apart across tags; `<script>` and `<style>` contents dropped; a body cut inside an entity losing the stub; whole-word cuts with an ellipsis; `null` giving `''`. Then that all four callers - the analyst list, the record preview panel, the REST API and the portal's `portalArticlePreview()` - use it, and that the analyst list passes `preview_cut`.

Run: `php tests/knowledge-article-preview.php` - 13 checks, no database. Control: the old `strip_tags()`-only behaviour fails 7.

---

## `tests/knowledge-link-picker-editor.php`

### What it tests

The article picker in the editor's Link dialog (PR #253, by Dr4inder). It loads the bundled TinyMCE and the real `initTinyMCE()` and picker functions from `assets/js/knowledge.js` in headless Chrome, with a fake article list, and checks: the Link dialog has a browse button; it opens a nested, searchable dialog with focus in the search box; the search asks for `limit=40`; article titles render as text (a title containing `<img>` stays text); searching filters; choosing an article fills the URL with `?article=N`; Cancel leaves the URL alone; Save writes a relative `?article=N` link; and choosing another article keeps display text the author edited.

Run: `php tests/knowledge-link-picker-editor.php` - 12 checks.

---

## `tests/knowledge-recycle-tags.php`

### What it tests

That the Knowledge Recycle Bin sends each archived article's tags (PR #517, by @Dr4inder), and only for articles the caller may see. First `KnowledgeService::tagsForArticles()` on its own: exact ids and names in name order, an untagged article absent from the result, an id it was not given never read, and an empty list giving `[]` without a query. Then the real `api/knowledge/knowledge_archive.php?action=list` over HTTP, with a forged session for a ZZ analyst who is not an administrator: an archived article with two tags and one with none are listed with the right `tags`; a restricted archived article, and its tag, are not in the answer at all (the positive control is the tagged article beside it); a live article is not in the bin.

It writes committed ZZ rows, because the endpoint reads them over HTTP, and removes them in a `finally` by the ids it got back. Run it on a TEST install only. TRAP (in the file): never `eval()` a function out of an endpoint to test it - the first version of this test did, broke on any reformatting, and skipped the endpoint's own bootstrap.

Run: `FREEITSM_TEST_DATABASE=<test db> FREEITSM_TEST_URL=http://localhost/<test install> php tests/knowledge-recycle-tags.php` - 10 checks. Control: without the tags lines in `knowledge_archive.php` the endpoint checks fail.

---

## `tests/knowledge-recycle-tags-browser.php`

### What it tests

The Recycle Bin card itself. It cuts the shipped `loadRecycleBin()` and `escapeHtml()` out of `assets/js/knowledge.js`, loads them with the real `theme.css` and `knowledge.css` in headless Chrome through `tests/support/ticket-workspace-browser.php`, and answers `knowledge_archive.php` with a fixed list. Checks: all four tags appear beside their article, including punctuation and Unicode; a tag named `<img src=x onerror=...>` stays text; an untagged article has no pills; the tags come after the title and before the *archived by* line; View, Restore and Delete are still there; on a 320px card long tags fit without sideways overflow and wrap onto a second line.

Run: `php tests/knowledge-recycle-tags-browser.php` - 7 checks, no database.
---

## `tests/ai-embeddings.php`

### What it tests

The shared embedding code, `includes/ai_embeddings.php` ([developer guide](Embeddings-Developer-Guide)): the vector comparison (same, opposite, unrelated, all zeros, unequal lengths); the text an article is embedded as; the request body for a long multi-byte text - cut on a character boundary and still encodable, with the **control** that the old `substr()` cut made `json_encode()` return false (#2770); and a **guard** that no other file calls the embeddings API or defines a vector comparison (control: four files did before #2769).

Run: `php tests/ai-embeddings.php` - 13 checks, no database, no network.
---

## `tests/help-search.php`

### What it tests

The help assistant's index and word search ([developer guide](Help-Assistant-Developer-Guide)). Without a database: reading sections from rendered help HTML, the search words and stemmer, passages, and BM25 - including one card in a very long section winning. With `FREEITSM_TEST_DATABASE`: building the index in English, German and Spanish through the real renderer; every help page gives sections; German rows only where the text is German; an unchanged rebuild changes nothing; a ZZ analyst with only Tickets gets only Tickets help (control: an administrator gets every module); and **a 65-question set** scored as *a right section in the top 5* - plain and exact-name questions must reach 80%, vague and other-language questions are reported as the baseline for vectors and the AI.

```
php tests/help-search.php
FREEITSM_TEST_DATABASE=<the throwaway db> php tests/help-search.php
```

The database part takes about 80 seconds (it renders 74 pages in three languages). The ZZ analyst is removed in `finally`; the index is a cache, so building it on the throwaway database is harmless.
---

## `tests/help-assistant.php`

### What it tests

The help assistant's window and System page ([developer guide](Help-Assistant-Developer-Guide#7-step-3-the-window-and-system--help-assistant)). Without a database: which kind of reply a set of results gets (none / weak / clear / module / several, at the thresholds set from the question set), that every kind has wording in English, German and Spanish, that the lines vary, and that none claims an AI read anything. Over HTTP, with a ZZ administrator and a ZZ analyst made for the run: the settings are admin-only; off by default the window refuses and the header draws no button; saving switches it on for exactly who is ticked; asking, nothing found, an empty question, no System help for a non-admin; history and Reset; a background rebuild that finishes on its own.

```
php tests/help-assistant.php
FREEITSM_TEST_URL=http://localhost/<install> FREEITSM_TEST_DATABASE=<its db> php tests/help-assistant.php
```

49 checks (17 for the unanswered questions of step 6); about 40 seconds with the rebuild. Sessions are forged in `FREEITSM_SESS_DIR` (default `C:/wamp64/tmp`). The ZZ analysts, their conversation, the switch and every analyst's flag are put back in `finally`.
---

## `tests/help-vectors.php`

### What it tests

The help assistant's matching by meaning ([developer guide](Help-Assistant-Developer-Guide#8-step-4-matching-by-meaning)). With no network: storing a vector, model identities, the request for each provider, the merge, the reply kinds with vectors. With `FREEITSM_TEST_DATABASE`, against the stand-in OpenAI-compatible server `tests/ai-compatible/mock.php`, started with PHP's built-in server, so nothing is paid for and nothing leaves the machine: building in batches, the model in use, a merged reply, the old model answering while a new one is chosen, the switch, a failed build changing nothing, the server going away.

```
php tests/help-vectors.php
FREEITSM_TEST_DATABASE=<the throwaway db> php tests/help-vectors.php
```

34 checks. Needs the help index built. The vectors and every setting it touches are copied aside and put back in `finally`.
---

## `tests/help-ask.php`

### What it tests

The help assistant's written answers ([developer guide](Help-Assistant-Developer-Guide#10-step-5-written-answers)). With no AI: reading the AI's reply (the SOURCES line, inline markers, NOT_COVERED alone or explained, numbers it was never given, a tool call written out as text, a forbidden opening), the rules it is given, a long section's text, the permission label. With `FREEITSM_TEST_DATABASE`, against the stand-in server `tests/ai-compatible/mock.php`: off gives the search reply; on gives an answer built from the sections it was given and citing them; not covered gives an honest line and joins the unanswered list; the AI searching again itself; the AI failing falls back to search; permission marks.

```
php tests/help-ask.php
FREEITSM_TEST_DATABASE=<the throwaway db> php tests/help-ask.php
```

36 checks. Nothing paid; the settings it touches, the unanswered rows and notifications it makes are put back in `finally`.

## `tests/knowledge-search-ranked.php`

Knowledge search ranked by the full-text corpus ([#477](https://github.com/edmozley/freeitsm/issues/477)). Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. Through the real `api/knowledge/knowledge_articles.php` as a signed-in analyst, over three ZZ477 articles indexed with `searchIndexArticle()` and removed at the end. 9 checks: ranked; two words in either order; the title hit first; a word only in the HTML does not match; an excerpt from the text; the words to highlight; a tag filter alone; and the LIKE fallback for input the corpus cannot use. **Control:** against the endpoint from before, 6 of the 9 fail.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/knowledge-search-ranked.php
```

## `tests/knowledge-start-page.php`

The Knowledge start page and pins ([#480](https://github.com/edmozley/freeitsm/issues/480)). Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`, and two active administrators. Through the real `knowledge_start.php` and `knowledge_pin.php` as two signed-in analysts, over ZZ480 articles made and removed here. 10 checks: My articles (only mine, the overdue review first), My drafts, Most read (counted from 30 days of views, an older one not counted), an archived article nowhere, a pin is the analyst's own, pinning a missing article refused, unpin.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/knowledge-start-page.php
```

## `tests/knowledge-feedback.php`

Was this helpful? and Report as outdated ([#468](https://github.com/edmozley/freeitsm/issues/468)). Needs `FREEITSM_TEST_DATABASE`, `FREEITSM_TEST_URL`, two active administrators and a portal user. 13 checks through the real endpoints: one vote per reader (a second replaces the first); a No's comment reaching the analysts and the owner's bell; the portal returning only the reader's own vote, and refusing when signed out; a report needing a comment and making the article due today; the Review page's Feedback tab; resolving.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/knowledge-feedback.php
```



## `tests/ticket-knowledge-articles.php`

Knowledge articles in ticket replies and notes ([#467](https://github.com/edmozley/freeitsm/issues/467)). Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. Over two ZZ467 articles (one for customers, one internal) and a ZZ467 ticket, all removed at the end, as a signed-in administrator. 12 checks: the article links found in a body (portal and analyst addresses, `&amp;` in an href, repeats once, ticket and task links ignored); the reply picker offering only the customer article with the full portal address; the analyst picker offering both; a note saved through `save_note.php` recording its article as `note`; a reply's portal link recorded as `reply` (through the two calls `send_email.php` makes - the endpoint itself needs a mailbox); a manual link of an article already there adding nothing; the ticket listing both; the article's *used in 1 ticket* and its list; unlink and the count back to none.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/ticket-knowledge-articles.php
```

See [Knowledge in tickets - Developer Guide](Knowledge-In-Tickets-Developer-Guide).

## `tests/knowledge-chat-learn.php`

Learning from web chats, stages 1-3 (Ed's idea). Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. 38 checks. Stage 3: an embedding-search answer records its three closest articles; nothing without embeddings or with the setting off; of five later chats (closest + quiet, handed to a person, only second closest, still going, before the article was improved) exactly one counts, as the total and on the written-up chat. Stage 2: the AI's answer is read as NO_CHANGE / an improvement (also in a code fence, also without a CHANGE line) / unreadable; the closest articles include a ZZ article about the chat; the transcript never carries the visitor's name; a proposal for a missing article is refused before any AI call; Save refuses an article changed meanwhile and personal details, strips a `<script>`, saves version 2 with version 1 kept, and marks the chat written pointing at the article; switched off, nothing is offered. Stage 1: the privacy check finds the visitor's email and name, an email address, an IP and a phone number, and leaves a clean how-to and a version number alone; over a ZZ chat (removed at the end) through `api/knowledge/chat_learn.php` and `writeup_save.php` - no list while the setting is off; a chat with its ticket still open joins only when set to "as soon as a person answered"; closed, it is listed; Not needed and Restore; a draft with personal details is not saved and says what it found; a clean one is saved unpublished and the chat marked written.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/knowledge-chat-learn.php
```

## `tests/knowledge-picture-descriptions.php`

The optional picture-description model ([#605](https://github.com/edmozley/freeitsm/issues/605), [Web Chat developer guide](Web-Chat-Developer-Guide#picture-descriptions---optional-after-750-ed-23-dec-2026)), with the stand-in model server (`tests/ai-compatible/mock.php`: `vision-describe` reads the picture back - its size and format - and adds a forged picture marker; `vision-fail` refuses as a model that cannot see does). Without a model: off, nothing described, and the chat still offers every picture by its caption. The picture's shape for Anthropic and for the OpenAI format (and a plain string without one); a real PNG, JPEG and a stored picture reach the model intact; an internal article's picture is never sent; the description is cleaned (no brackets) and recorded with its model; the same picture in two articles described once; the chat's label is `<caption> - <description>` or just the description; the context has exactly the real markers. Not redone; a changed picture waits. A failure keeps the provider's reason, three tries then left alone, counted on the status; the settings endpoint's GET and Describe (with retry); the background job describes what waits and records an `ok` run. 27 checks; the ZZ605D articles, the stored picture, the new description rows and the AI settings put back.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> FREEITSM_SESS_DIR=<session dir> php tests/knowledge-picture-descriptions.php
```

