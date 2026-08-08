# Full-text search across tickets and attachments

**Status: blue sky.** Nothing here is built, and nothing is committed to being built. This page records where a design conversation landed so the reasoning isn't re-derived later — including the ideas that were considered and **ruled out**, which are usually the part that gets lost.

Prompted by [discussion #53](https://github.com/edmozley/freeitsm/discussions/53), where an evaluator asked for full-text search over ticket descriptions, replies, internal notes and history, plus indexing of PDF, Word, Excel and text attachments.

> ⚠️ **This is a pre-build design document.** If it ever gets built, the wiki page describing the *built* thing is the authority and this page becomes history. Do not read it as a description of how FreeITSM works today.

---

## 1. What search does today

Worth stating plainly, because two of the three things the discussion asked for genuinely don't exist, and the third exists but is easy to miss.

| Surface | What it searches | What it does **not** |
|---|---|---|
| Ticket search modal (`api/tickets/search_tickets.php`) | `LIKE` on ticket number, from/to address, subject | any message body, any note |
| Command palette (`api/system/global_search.php`) | 7 modules — titles, names, references | any body content |
| Knowledge AI search (`includes/knowledge/kb_ai.php`) | article text, semantically, via embeddings | needs an API key; articles only |

There is **no `FULLTEXT` index anywhere in the product**, and `email_attachments` stores filename, path, size and mime — **no extracted text**.

So: global search exists, but it's *jump-to-a-record*, not *find-content-inside-records*. That distinction is the whole feature.

---

## 2. The idea that shapes everything else

**Extraction is the hard half. Indexing is not.**

Turning a PDF or a Word document into plain text is genuinely difficult — encodings, scanned pages, legacy formats, hostile files. Searching text you already have is a solved problem, and MySQL 8.0 (the current floor) does it natively with no new dependency.

Almost every wrong turn below comes from reaching for a tool that solves the *easy* half.

---

## 3. Phase 1 — what would actually be built

### 3.1 Ticket content — the bulk of the value

Bodies and notes are already in the database: `emails.body_content` and `ticket_notes.note_text`, both `LONGTEXT`, both InnoDB/utf8mb4. A `FULLTEXT` index over them plus a query path is most of what was asked for, with no new services and no new dependencies.

Two traps decide whether it feels good or broken:

- **`body_content` is HTML.** Indexed raw, every ticket "contains" `div`, `span`, `style` — searching *table* returns everything. It needs a **derived plaintext column**, stripped once at ingest, indexed instead. That column also gives you sane result snippets.
- **`innodb_ft_min_token_size` defaults to 3**, so two-character terms find nothing — and service desks search short codes constantly. It's a server variable requiring a restart *and* a full index rebuild, and on shared hosting it often can't be changed. Likewise InnoDB's stopword list, which eats *"no"*, *"not"* and *"can"* — and *"cannot print"* is a real query. **Document both up front**; discovering them later feels like a bug.

### 3.2 Attachments — extraction, in optional tiers

| Format | How | Needs |
|---|---|---|
| `.txt` `.csv` `.log` `.md` | read the file | nothing |
| `.docx` | `includes/rfp_docx_parser.php` already does this, dependency-free | nothing |
| `.xlsx` | same zip-of-XML shape; that parser is the template | nothing |
| `.pdf`, legacy `.doc`/`.xls`, scanned documents | an external extractor (see §6.2) | optional service |

⚠️ **The existing `.docx` parser cannot be reused as-is.** It was written for RFP source documents — chosen and uploaded by a signed-in member of staff. Ticket attachments arrive from **anyone who can email the service desk**, and `api/tickets/check_mailbox_email.php` has no authentication at all. Same code, completely different threat model. See §5.4.

### 3.3 The extracted-text store — and why it is not the index

Extraction writes plain text into **its own table in the FreeITSM database**. That table is the durable record. The index — whether that's a MySQL `FULLTEXT` index on it, or documents in some future engine — is a **derived artefact that can always be rebuilt from it**.

This is the single most important structural decision on this page, and §7.2 explains what it protects against.

### 3.4 Caps, status, and honest failure

Every extracted attachment carries a status: `pending` · `extracted` · `truncated` · `too_large` · `unsupported` · `failed`. That status is **shown in the UI**. A search that silently returns nothing because a file was never readable is worse than one that admits it.

Extraction runs **off the request thread** (there is already cron infrastructure). Otherwise one large attachment stalls the mailbox poller and delays every ticket queued behind it.

### 3.5 An open decision: history

Does phase 1 index **existing** tickets and attachments, or only new ones from switch-on? Backfilling is a long-running job over potentially years of data and every archived file; not backfilling means search quietly has a horizon that users will trip over. This needs answering before build, not during.

---

## 4. Security — the query carries the controls

**The rule: filter inside the query, never filter the results afterwards.**

### 4.1 Why post-filtering fails

The tempting design is "search, then remove what the user can't see". It breaks in four ways:

1. **Result starvation.** The index returns its top 20 by relevance; you discard what the user can't see and hand back three, or none — while hundreds of documents they *are* entitled to see matched but never made the top 20. **A portal user, who can see only their own tickets, would get empty searches almost every time.**
2. **Pagination stops being coherent** — offset 20 in the index isn't offset 20 after filtering, so paging produces gaps and repeats.
3. **Counts either lie or leak.** A pre-filter total quietly tells the user how much exists that they cannot see.
4. **Over-fetching doesn't rescue it** — there's no knowable multiplier, it differs per user, and for a tightly-scoped user the correct multiplier is *the entire corpus*.

### 4.2 What to do instead

The permission predicate goes **into** the query. The index stores the scope keys as filterable attributes — company/tenant, ticket id, internal-note flag, visibility — and the search is one operation: *match these words **and** tenant in (…) **and** visibility in (…)*. Top-N is then correct, pagination works, counts are honest.

Crucially: **FreeITSM computes the predicate; the index only applies it.** Replicating *policy* into a second system is dangerous. Passing a *computed filter* to a store is ordinary. That distinction is what makes an external index safe later (§7).

`includes/knowledge/kb_ai.php` already works this way and is worth copying — it applies scope in the SQL before scoring, and even its *"are there any embeddings?"* check is scoped, because counting install-wide would take the vector path on the strength of rows the caller can't see.

### 4.3 An index is a second copy of the content

Today an attachment's text is protected by the ticket it hangs off: the only route to it is a download endpoint that checks ticket access. Extracting that text creates **a searchable copy that lives outside that check**. Get the gating wrong and someone finds the contents of a payslip via a search snippet without ever having access to the ticket.

Two consequences that are easy to miss:

- **Snippets are content.** A highlighted fragment must come from the same scoped row that passed the filter — never from a cache or a shared store.
- **Deletion must cascade.** When a ticket is deleted, or a GDPR erasure runs, the extracted text and index rows have to go too. A "deleted" ticket that is still searchable by its contents is a data-protection incident, not a bug. (Erasure tooling is itself still outstanding — see the F11 finding.)

### 4.4 Extraction is parsing hostile input

Inbound email is unauthenticated, so the extractor parses attacker-controlled files by definition.

- `UPLOAD_MAX_BYTES` is **10 MB of *compressed* file**. XML compresses ten to one routinely and far more with repetitive markup, so a small `.docx` can hold a gigabyte of XML. The existing parser calls `getFromName()`, which decompresses an entry into a string **with no size check at all**.
- A legitimate 200-page document is a problem too: that parser then builds a full DOM from the whole string, several times the XML's size, against a typical `memory_limit` of 128 M. A PHP fatal is served as **HTTP 200 with a broken body**, so it fails quietly.

Mitigations: stream with `XMLReader` rather than `DOMDocument` (constant memory whatever the size); enforce a hard byte ceiling while reading the zip entry, treating the size declared in the zip header as **attacker-controlled and not to be trusted**; cap the extracted text; and run extraction in a process whose death doesn't matter.

An external extractor helps here for a reason that isn't obvious: it moves hostile parsing **out of the PHP process entirely**, so a zip bomb kills a container that restarts rather than the mailbox poller.

### 4.5 A new copy with different protection

Worth stating explicitly: extracted text is **plaintext in the database**, derived from a file that may have been sensitive, access-controlled, or even password-protected. It inherits the database's protections, not the file's. That's an acceptable trade for a search feature — but it should be a decision, not a side effect.

---

## 5. Ruled out, and why

### 5.1 Vectors / embeddings as the foundation — **no**

The idea: embed attachment content and search by similarity. Rejected on four grounds, in order of weight.

1. **It doesn't remove the extraction problem — it adds a step.** Embeddings take *text* as input. Something still has to open the zip, survive the 200-page document and solve PDF. Every hazard in §4.4 is unchanged.
2. **It doesn't scale in this stack.** `kb_ai.php` selects every in-scope row *including the full embedding JSON*, decodes each in PHP and computes cosine in a loop. Correct for a few hundred Knowledge articles. But a 200-page document can't be one vector — token limits force chunking, so it becomes hundreds of vectors of 1,536 floats each. **MySQL 8.0 has no vector type and no approximate-nearest-neighbour index** (that's 9.0+), so there is no fix short of an external vector store.
3. **Semantic search is weakest at exactly these queries.** People search documents for serial numbers, error codes, PO numbers, a person's name, an exact contract phrase. Embeddings capture *aboutness* and are lossy by design — ask for a serial number and you get documents vaguely about hardware. The request was *find the document*, not *find documents on a similar theme*.
4. **Privacy.** Embedding every attachment means sending every customer document to a third-party API, on a product sold as self-hosted. Every AI feature in FreeITSM today is opt-in, per-feature, bring-your-own-key — but **search is core**. If search only works once you've shipped everything to OpenAI, search has silently become an AI feature.

✅ Where vectors *are* right: *"have we seen this before?"* across ticket bodies, where wording differs but the problem matches. That's the Knowledge gap-analysis pattern already in the product — a good future feature, and a different one.

### 5.2 An external search engine as the **starting point** — **no** (but see §7)

Elasticsearch/OpenSearch, Solr, Manticore, Meilisearch and Typesense are all real options. As a *first* move they're wrong, because:

- **They don't extract anything either.** You'd still need the extractor, so it's two extra services rather than one.
- **They introduce a sync problem that MySQL doesn't have.** Dual-write, reindex tooling, stale detection and a bootstrap path for existing installs — none of which exists when the index *is* the database.
- **The benefits (typo tolerance, faceting, ranking at scale) only pay off at volume** most installs will never reach.

### 5.3 Post-filtering results — **no**

Covered in §4.1. It is the intuitive design and it is wrong; it fails worst for the least privileged users, which is also the group least likely to be testing it.

### 5.4 Bundling a PDF parser as a hard dependency — **no**

FreeITSM has no Composer and vendors by hand, so a bundled parser becomes ours to patch for its lifetime — and a bundled library version was itself a finding in the August 2026 security review. More importantly, `ext/imap` vanishing in PHP 8.4 already demonstrated what a hard dependency costs when it disappears. Anything of this shape must be **optional and degrade honestly**.

---

## 6. The path for very large installs

### 6.1 What is configurable — and what deliberately isn't

> 📌 **A correction to the brief.** The natural way to describe this is *"a settings screen where you configure where things go"* — but the extracted text **must not** be one of those things. It always lives in the FreeITSM database. What's configurable is *which extractor* runs and *which backend answers queries*. §7.2 explains why moving the text is the one change that would create a genuine trap.

| Setting | Options | Default |
|---|---|---|
| Extractor | none · built-in PHP only · external service (URL) | built-in PHP |
| Search backend | MySQL full-text · external engine | MySQL full-text |
| Extraction caps | max file size, max extracted text, per-file time budget | conservative |
| Backfill | off · run once · scheduled | off |

### 6.2 Three optional tiers

1. **Nothing extra** — PHP extraction for docx/xlsx/text, MySQL full-text. Runs on any PHP-capable host, which is most installs.
2. **\+ an extraction service** — PDFs, legacy Office formats, OCR for scanned documents. Apache Tika is the obvious candidate: Apache-2.0, a simple HTTP API (send bytes, get text), around a thousand formats. Needs Docker or a JVM. `docker-compose.yml` currently runs two services, so this is a small, optional third.
3. **\+ an external search engine** — scale, typo tolerance, faceting. Manticore is the most natural fit for this stack because it speaks the **MySQL wire protocol**, so the existing PDO connection works with no new client library.

Each tier is additive and opt-in. **An install that stops at tier one has no unused tables** — the text store is identical either way, so the data model never forks.

### 6.3 Phase 2 is a setting, not a version

The failure to avoid is Phase 2 arriving as an upgrade that carries everyone into it. Both backends ship in the same codebase behind one interface — not a fork, not a download — so an install can switch, try it, and switch back, and **nobody is stranded on an old version to avoid it**.

This is existing house style: bring-your-own-key AI, the CA-bundle fallback to a shipped `cacert.pem`, and the rejected-attachment keep-or-drop setting all work this way.

---

## 7. Not painting yourself into a corner

Three rules make the backend swappable. They cost almost nothing up front and are expensive to retrofit.

### 7.1 One search function, and nothing else writes a search query

Every caller goes through a single function taking a query plus a scope, returning ranked `{type, id, score, snippet}`. If `MATCH … AGAINST` appears in six endpoints, changing engines is a rewrite. In one file, it's writing a second implementation of one file.

### 7.2 The extracted text is stored separately from the index, and *it* is the source of truth

**This is the anti-brick-wall rule.** If the only copy of extracted text lives inside the search engine, changing engines means **re-extracting every attachment** — re-running an extractor over tens of thousands of PDFs, possibly with OCR, possibly on files since archived. That's a project. With the text in a plain table, rebuilding an index is a `SELECT` loop, against any engine, forever.

### 7.3 The permission predicate is a data structure, not SQL

A SQL fragment welds the interface to MySQL. A plain structure — tenant ids, visibility flags, ticket ids — is translated by each backend into its own filter syntax. Same predicate, two translations, one source of truth.

### 7.4 What is *not* free, even done perfectly

- **Ranking order changes between engines.** Results reshuffle and users notice.
- **Query syntax differs.** So keep the user-facing language deliberately small — words, `"quoted phrases"`, `-exclusion` — and translate it inside the adapter. Expose raw engine operators in the UI and the engine has leaked into the product.
- **Sync machinery is genuinely new work** in phase 2. Good design saves rewriting the callers, not building the reindex job.
- **MySQL's quirks vanish** — the three-character minimum, the stopword list — which is an improvement, but it *is* a behaviour change.

### 7.5 Don't build phase 2 until someone needs it

Build the seam; ship only the MySQL backend. A second backend is a **permanent maintenance tax** — every search feature afterwards is implemented twice or built to the lowest common denominator.

⚠️ And watch for the product bifurcating: if phase 2 brings typo tolerance and the UI starts *assuming* it, MySQL installs get a quietly degraded experience and the majority path becomes the neglected one. **Rule: don't ship search UI that only one backend can serve.**

### 7.6 Measure, don't guess

Instrument the search function from day one — query, result count, elapsed time. The trigger to migrate should be a graph, not a hunch. What bites first is rarely raw row count; it's concurrency, wanting accurate totals, and complex boolean queries combined with narrow filters.

---

## 8. Open questions

1. **History** — backfill existing tickets and attachments, or index from switch-on only? (§3.5)
2. **Should searches be audited?** Staff searching customer content is arguably an auditable event; nothing logs it today.
3. **Do portal users get content search at all**, or only over their own tickets — and is that a setting?
4. **Encrypted or password-protected attachments** — skip and mark, presumably, but it should be explicit.
5. **What ranks a ticket?** A match in the subject, the first message, and a five-year-old note are not equally interesting, and a naive index treats them alike.

---

## 9. Why it's blue sky

Phase 1 is genuinely buildable and would answer most of what was asked in #53. It's parked rather than scheduled because the shape of the work is decided but the scope isn't: **the history question (§3.5) and the portal question (§8.3) both change what gets built**, and the security surface in §4 deserves the same standard as the August 2026 review rather than being bolted on.

Phase 2 is parked more firmly, and should stay that way **until a real install hits a real wall**. The seam is worth building early precisely so that day is a one-file change rather than a rewrite.
