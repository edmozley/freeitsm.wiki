# Attached documents — permissions and search

How FreeITSM decides who may see a document, and how that survives being asked about ten thousand of them at once.

The other two pages: **[Attached documents](Attached-Documents)** (what it does) and **[Attached documents — Developer Guide](Attached-Documents-Developer-Guide)** (schema and API).

---

## 1. The rule

> A document has **no permissions of its own**. It is visible if — and only if — you can see at least one of the things it is attached to.

Everything below is a consequence of that sentence.

The obvious alternative — a generic per-object permission table, with users, groups, roles and inheritance — was considered and rejected. **FreeITSM does not have one, and building it would have been a bigger project than the document feature.** What it does have is:

- **module membership** — the read gate (`allowed_modules`). Reads are not capability-gated in FreeITSM; see the note at the top of `api/system/global_search.php`
- **each module's own tenancy filter** — `ticketTenantFilter()`, `activeTenantFilter()`, `knowledgeTenantFilter()`
- **per-record checks that already existed** — `analystCanAccessTicket()`, `analystCanAccessAsset()`, `analystCanAccessChange()`, `analystCanAccessProblem()`, `analystCanAccessCmdbObject()`, `analystCanAccessArticle()`, all in `includes/tenancy.php`

Documents borrow those rather than inventing a rival to them.

### Why storing visibility would be a bug, not merely duplication

Permissions change **after** a document is uploaded. Somebody joins a team, a record moves company, a module is granted. A visibility answer written into the row at upload time is stale from that moment, and stale in the dangerous direction: it goes on saying yes.

So the question is asked **when it is asked**, never before.

---

## 2. The same question, two shapes

Downloading asks about **one** document, so it can afford an exact check. Searching asks about a **set**, and checking N documents one at a time is a loop that gets slower as the product succeeds.

```php
documentCanView($conn, $analystId, $allowedModules, $documentId): bool
documentVisibilityClause($conn, $analystId, $allowedModules, $alias, ?array $companyIds = null): [sql, params]
```

`$companyIds` arrived with Global Search ([PR #537](Global-Search-PR-1-Review)): left out, parents are judged in the analyst's active company, as always. See §4a.

Both read the **same registry**, so they cannot drift apart — and there is a test asserting they never disagree, because *a document you cannot find but can still download* is exactly the bug this design exists to prevent.

The clause is an `EXISTS` per accessible entity type, OR'd together — which is the rule stated literally:

```sql
AND (
  EXISTS (SELECT 1 FROM document_links dl0 JOIN tickets   pa0 ON pa0.id = dl0.parent_id
           WHERE dl0.document_id = d.id AND dl0.parent_type = 'ticket'
             AND pa0.deleted_datetime IS NULL AND (pa0.tenant_id = ? OR pa0.tenant_id IS NULL))
  OR EXISTS (… assets …)
  OR EXISTS (… contracts …)
  …
)
```

The database evaluates it as a join and stops at the first match. Nothing is fetched and then discarded in PHP.

> ⚠️ **It returns `AND 0=1` — never an empty string — when the analyst can reach no entity type at all.** An empty filter means *no constraint*, which is every document in the system. Fail closed.

---

## 3. Where the check actually happens

| Place | What it uses | Why |
|---|---|---|
| `download.php` | `documentCanView()` | **The boundary.** Never assumes the id came from a filtered list |
| `list.php` | `documentCanViewParent()` | You must see the record to see its documents |
| `find.php` / `attach.php` | both | See below — this one is subtle |
| `links.php` (the ⓘ) | both | Lists only parents you may see |
| Corpus search | `documentSearchVisibilityClause()` | Inside the query; across a company list for Global Search (§4a) |
| ⌘K | `documentVisibilityClause()` | Inside the query |

### The download endpoint is the real boundary

Search deciding what to **list** is a convenience. Download decides what somebody may **have**. `download.php?id=12345` with a guessed integer is the attack, and integers are easy to guess — so that endpoint does the full walk of every link, and never trusts that the caller found the id legitimately.

It also returns the **same 404 for "no such document" and "not yours"**. The difference between them would map out what exists.

### Attaching is a permission operation

`attach.php` checks **both ends**, and the one that is easy to miss is the document.

You must already be able to see the document, not merely the record you are attaching it to. Without that check, anyone could attach a document they have no access to onto a record they do — and then read it, because visibility is inherited from the parent. **Two clicks, and the permission model is inverted.**

Tested directly: an analyst with `assets` but not `contracts`, attaching a contract-only document onto an asset they can see, gets `Not found` — and `find.php` does not offer it in the first place.

---

## 4. Search

A corpus row carries a tenant and an internal flag. That is enough to judge a ticket. It is **not** enough to judge a document, whose visibility lives in other tables entirely.

So the clause is built in `searchScopeForAnalyst()`, where the analyst is known, and rendered by `searchScopeToSql()` with everything else:

```
AND (sd.source_type <> 'document' OR EXISTS (
      SELECT 1 FROM documents __d
       WHERE __d.id = sd.source_id AND __d.deleted_datetime IS NULL AND ( … the clause … )))
```

"Not a document, **or** a document you can see" — so it ANDs onto the existing WHERE without disturbing any other source type. Built once per search. If it cannot be built, documents are excluded entirely.

### ⌘K asks twice, deliberately

Two separate sources, and the separation is a security decision rather than tidiness:

- **by name** — `LIKE` on title, description and filename
- **by content** — the corpus, restricted to `source_type='document'`

The existing "found inside tickets" block is gated on `$can('tickets')` **because the corpus does not know about module access**. Folding documents into that block would have meant loosening the gate so a contracts-only analyst could reach document content — which would have handed them ticket content at the same time.

### What is deliberately not filtered

Result **subtitles** name where a document is attached — and only ever a record the caller can see. Naming a hidden one would disclose a contract's existence *and its title* to somebody with no access to Contracts.

The ⓘ goes one step further: hidden parents are reported as a **count and nothing else** — *"And 2 other records you do not have access to"*. That is a deliberate line. It tells you the document is more widely attached than you can see, which matters before you attach it somewhere new, and it identifies nothing.

---

## 4a. Across several companies (PR #537)

Global Search looks across every company the analyst can reach, not just the active one, and decision D12 of the [design](Global-Search-Design) says documents follow the same rule: a document is found when the analyst can see one of its parent records **in any of those companies**. [PR #537](Global-Search-PR-1-Review) by @cloudcogsio built the rule; analysts will meet it with PR 2's results page. The inbox and Ctrl-K pass no company list, so for them nothing changed.

### The optional `companies` rule

Each entry in `documentEntityRegistry()` (`includes/documents.php`) may now carry a third shape of the same question, `companies`:

```php
fn(PDO $c, int $analystId, string $alias, int[] $companyIds): [sql, params]
```

It is the set form (like `filter`) judged over an explicit list of companies rather than the active one. It is optional: an entry without it keeps `filter`, which is never wider.

- **Ticket and ticket note:** `ticketScopeFilterForCompanies()` - the list's companies plus the department rule, the same as `ticketScopeFilter()` over one company.
- **Knowledge article:** `knowledgeVisibilitySql()` with a `KnowledgeViewer` for the list.
- **Contract:** `contractVisibilitySqlForScope()`.
- **Entries scoped by company alone:** one shared closure, `tenantIdsFilter()` on the parent's `tenant_id`:

  ```php
  // Rows of these companies, NULL read as the Default company's: the same
  // rule as activeTenantFilter(), over a list instead of the active company.
  $byCompanies = function (PDO $c, int $a, string $alias, array $ids) { return tenantIdsFilter($c, $ids, "$alias.tenant_id"); };
  ```

An entry with no `companies` rule falls back to its `filter`, which judges the active company only - narrower, never wider.

### The list is cut to the analyst's companies

`documentVisibilityClause()` intersects whatever list it is given with the analyst's own companies before any entry sees it, so a caller can narrow the list but never widen it:

```php
if ($companyIds !== null) {
    $companyIds = isMultiTenant($conn)
        ? array_values(array_intersect(array_map('intval', $companyIds), getAccessibleTenantIds($conn, $analystId)))
        : null;
}
```

On a one-company install there is nothing to widen, so the list is dropped. Then, per entry:

```php
list($fSql, $fParams) = ($companyIds !== null && is_callable($def['companies'] ?? null))
    ? $def['companies']($conn, $analystId, $pa, $companyIds)
    : $def['filter']($conn, $analystId, $pa);
```

`ticketScopeFilterForCompanies()` makes the same cut itself (review follow-up), so it is safe from any caller, not only through this function. `tenantIdsFilter()` fails closed: an empty list is `AND 1 = 0`, never "no filter".

### How search passes the list

`documentSearchVisibilityClause($conn, $analystId, $allowedModules, $alias, ?array $companyIds = null)` passes the list straight to `documentVisibilityClause()`. `searchScopeForAnalyst()` calls it through `searchDocumentClause()`, with the scope's `tenant_ids` when it has one; `GlobalSearchService` rebuilds the clause when `company:` narrows the scope. See [Search corpus - Developer Guide §12](Search-Corpus-Developer-Guide#12-global-search-records-scope-keys-and-the-service-pr-537).

The document's **own** corpus row keeps its company filter as well. Across every company the analyst can reach that changes nothing; under `company:` both must agree, so a document whose only parent is in another company stays out.

### `tenantIdsFilter()`

`tenantIdsFilter($conn, array $ids, $qualified)` in `includes/tenancy.php` is the "these companies, NULL = the Default company's" predicate over an explicit list. `allAccessibleTenantsFilter()` is now `tenantIdsFilter()` over `getAccessibleTenantIds()`, and `contractVisibilitySqlForScope()` calls it too, rather than each building its own copy.

---

## 5. Scale

Sized for **5,000–10,000 documents**, which is a small table.

| | |
|---|---|
| `document_links` | `(parent_type, parent_id)` — "what is on this record"; `(document_id)` — every permission walk |
| `documents` | FULLTEXT on `(title, description)`, plus `content_hash` and `tenant_id` |
| `search_documents` | the existing corpus indexes |

The design that would **not** scale, and was rejected: fetching candidate rows and filtering them through a per-module callback in PHP. Fine at six results, an O(N) loop with pagination, and it gets slower exactly as the product succeeds. Everything the filter needs is expressible in SQL, and the expensive per-record form is reserved for the download endpoint where N is 1.

Paging is in the panel from the start — *"show everything"* is fine until somebody attaches three thousand photographs to one asset.

---

## 6. The file on disk

The permission layer is worth nothing if the file can be fetched around it.

- Stored under a **random name FreeITSM chooses**, from its own extension allow-list — but **a random name is not a permission**. It leaks through logs, proxies, referrers and browser history.
- `uploads/documents/` is **denied entirely** by `.htaccess` (Apache), `web.config` (IIS) and `deploy/nginx/freeitsm.conf` (nginx, which reads no `.htaccess` at all).
- **Run D009 "Guarded paths"** to find out which of those your server is actually honouring. It writes a probe, fetches it as a stranger would, and deletes it — and it found this folder exposed on **Apache** within minutes of the folder being created.
- Serving goes through `attachmentSendHeaders()`, which decides what may be shown inline. An HTML or SVG rendered inline on our own origin runs as us, so the answer for those is never "inline" — and it is the file type's call, not the caller's.

---

## 7. What the tests cover

`tests/document-permissions.php` — 22 assertions · `tests/document-search-permissions.php` — 9

**Every denial is paired with a positive control**: the same analyst, the same document, the module granted. A test that only proves absence passes just as happily when the index is empty, the word is below the full-text minimum, or the query is broken.

That is not theoretical. The search test **failed on its first run** — not from a permission bug, but because `searchCorpusQuery()` returns grouped results with the rows under `hits`, and the test read `source_type` off the group. Reading it wrong finds nothing, which looks exactly like a permission check working. Without a control that must **succeed**, that file would have passed while proving nothing.

The assertion worth keeping above all others:

```php
check('search and download agree in every case', $agree, true);
```

---

## Related pages

- **[Attached documents](Attached-Documents)** — the user-facing guide
- **[Attached documents — Developer Guide](Attached-Documents-Developer-Guide)** — schema, API, adding a module
- **[Security](Security)** · **[Multi-tenancy](Multi-Tenancy)** — the tenancy filters this borrows
- **[Roles & Permissions](Roles-and-Permissions)** — why reads are gated by module, not capability
