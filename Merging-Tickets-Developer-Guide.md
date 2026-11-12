# Merging Tickets — Developer Guide

How merging works, and the four decisions that shaped it. Shipped as **#912**.

The user-facing page is [Merging tickets](Merging-Tickets).

---

## 1. 📁 The files involved

Colour key: 🗄️ schema · ⚙️ engine · 🔌 API · 🤖 AI · 📬 mail · 🖥️ UI · 🎨 CSS · 🔐 permissions · 🌍 i18n · 📄 docs

| 🎨 | File | What it does |
|---|---|---|
| 🗄️ | `database/freeitsm.sql` | `tickets.merged_into_id` (self-FK, **ON DELETE SET NULL**) + the `ticket_merges` table |
| 🗄️ | `includes/db_verify_schema.php` | both, in `$schema`, so a grown install gains them on verification |
| 🗄️ | `api/system/db_verify.php` | the three `ticket_merges` FKs + the tickets self-FK — `$schema` never creates foreign keys |
| 🗄️ | `includes/db_verify_indexes.php` | **generated** — `php scripts/gen_db_verify_indexes.php` |
| ⚙️ | `includes/ticket_merge.php` | **the engine.** Settings, redirect resolution, the merge itself, the HTML snapshot |
| ⚙️ | `includes/services/tickets.php` | `loadTicket()` went **private → public** so the engine reuses its scope rule |
| ⚙️ | `includes/html_sanitise.php` | *reused* — `sanitiseUserHtml()` cleans every body that goes into a snapshot |
| 🔌 | `api/tickets/merge_tickets.php` | thin adapter; holds the 20-source cap |
| 🔌 | `api/tickets/get_merge_settings.php` | policy read for the dialog (module access, no capability) |
| 🤖 | `api/tickets/ai_merge_summary.php` | SSE stream of the briefing; reuses the `tickets_reply_cleanup` AI block |
| 🤖 | `api/tickets/save_merge_summary.php` | commits the briefing as an **internal** note |
| 📬 | `api/tickets/check_mailbox_email.php` | `findTicketByNumber()` now follows merges — **the reason the whole design holds** |
| 🔌 | `api/tickets/get_email_detail.php` | returns `merged_away` + `merged_in` for the banners |
| 🔐 | `includes/capabilities.php` | `Cap::TICKETS_MERGE` |
| 🔐 | `tickets/settings/manifest.php` | the `merge-behaviour` tab + its three `setting_keys` |
| 🖥️ | `tickets/settings/index.php` | the Merge behaviour tab and its load/save JS |
| 🖥️ | `tickets/index.php` | the merge dialog + the context-menu item |
| 🎨 | `assets/js/inbox.js` | dialog, streaming consumer, banners |
| 🎨 | `assets/css/inbox.css` | `.merge-banner-*`, `.merge-candidate*`, `.merge-ai-badge` |
| 🌍 | `lang/en/tickets.php` **+** `lang/pt-BR/tickets.php` | the `merge` block, **same commit** |
| 📄 | `CHANGELOG.local.md`, `README.md`, this wiki | logged as #912 |

---

## 2. 🔑 The reference is the hard part

Start here, because every other decision follows from it.

Every notification FreeITSM has ever sent carries `[SDREF:ABC-452-98881]` in its subject, and `check_mailbox_email.php` routes inbound replies by matching it. Those emails live in customers' inboxes for **years**.

So a merged-away ticket **can never cease to exist**. It keeps its row, keeps its number, and gains a pointer:

```sql
tickets.merged_into_id INT NULL     -- NULL = live. Set = this ticket was folded away.
```

and the mail importer follows it:

```php
// findTicketByNumber() — the single point every inbound reply passes through
$liveId = resolveMergedTicket($conn, (int)$result['id']);
```

`resolveMergedTicket()` walks the chain (A→B→C all resolve to C) and is bounded to 10 hops, because a cycle should be impossible but a database is not a proof — and an unbounded loop here would hang a mailbox poller.

> 🔑 **`merged_into_id`, never a "Merged" status.** Statuses are user-configurable: an install can rename them or add its own. A rule keyed on a status *name* stops working silently the day somebody edits a list in settings. This is the same reasoning that makes reopen-on-reply read `ticket_statuses.is_closed` rather than looking for the word "Closed".

The source is closed using **the install's own first `is_closed` status** (`mergeFirstClosedStatusId()`), for the same reason.

---

## 3. 🔑 What moves and what stays

Fourteen tables hang off a ticket. The split is not arbitrary — the test is:

> *Does this row describe the **conversation**, or does it describe **what happened to this ticket**?*

The first kind moves. The second kind would be **falsified** by moving.

| Moves | Stays |
|---|---|
| `emails` (attachments follow via `email_id`) | `ticket_audit` — the source's own history |
| `ticket_notes` | `sla_notifications_sent` — what the SLA engine did to *that* ticket |
| `ticket_time_entries` | `ticket_csat_responses` — a survey answered *about* that ticket |
| `ticket_recordings` | `mailbox_activity_log` — an append-only log |
| `tasks`, `form_submissions`, `webchat_conversations` | |
| `ticket_cmdb_objects`, `problem_tickets`, `change_tickets` *(deduped on move)* | |

`ticket_links` is a special case: rows are re-pointed at the target, then self-links and the duplicate pairs the re-point just created are deleted. The merge also writes a `duplicate_of` link so the [Links](Linking-Tickets) section and the merge banner tell the same story.

The lists live in `MERGE_MOVE_TABLES` and `MERGE_MOVE_DEDUPE` at the top of the engine. **Add to them when you add a table that hangs off a ticket** — an orphaned table is invisible until somebody merges and their data appears to vanish.

---

## 4. 🔐 Access, atomicity, and the same-company rule

```php
foreach ($all as $id) {
    $tickets[$id] = TicketsService::loadTicket($conn, $ctx, $id);   // 404s out of scope
    ...
}
```

Three things worth copying:

1. **Every ticket is checked BEFORE a single row moves.** A merge is a multi-ticket write; a half-done one is far worse than a refused one.
2. **`loadTicket()` was made public rather than reimplemented.** A second copy of "may this actor see this ticket" is exactly the duplication that fails silently — nothing breaks when copies drift, one of them just quietly shows more.
3. **The whole merge runs in one transaction**, rolled back on any exception.

The same-company check is explicit and applies to **every** actor:

```php
if ((string)$srcTenant !== (string)$targetTenant) {
    throw new Exception('Tickets belong to different companies and cannot be merged');
}
```

> 🔑 A same-company invariant must bind **all-access actors too**. An administrator with every company in scope passes `loadTicket()` for both tickets — so without this line they could fold one client's conversation into another client's ticket. See [Multi-Tenancy Isolation](Multi-Tenancy-Isolation).

### ⚠️ `tickets.tenant_id` NULL means the DEFAULT company, not "no company"

The first version of that check compared the raw values:

```php
if ((string)$srcTenant !== (string)$targetTenant) { /* refuse */ }   // WRONG
```

which rejected an ordinary merge between a `tenant_id = NULL` ticket and a `tenant_id = 1` one as *"different companies"* — even though on a Default-company install those are the same company. On any instance that predates multi-tenancy, older tickets are `NULL` and newer ones carry the Default id, so this refused a large share of real merges. Found by Ed the first time he tried it on live data.

Both sides must be normalised through `getDefaultTenantId()` before comparison:

```php
$normaliseTenant = fn($raw) => ($raw === null || $raw === '') ? getDefaultTenantId($conn) : (int)$raw;
```

This is the **scoped-data** meaning of `NULL`. Config lists (`ticket_types` and friends) use the opposite convention, where `NULL` means "a global default shared by every company". Always establish which shape a table is before writing a comparison against `tenant_id` — see [Multi-Tenancy Concepts](Multi-Tenancy-Concepts).

### Error messages in a multi-ticket action

`TicketsService::loadTicket()` throws a bare `"Ticket not found."`, which in a merge tells the analyst nothing about *which* of five tickets failed — and it means two different things (no such id, or out of your scope). The engine catches and re-throws with the id attached, and every other refusal names the ticket reference. A toast from a failed merge should be diagnosable on its own.

---

## 5. 🖥️ Policy is a setting, not a decision in code

`mergeSettings()` reads three `system_settings` keys, registered to `Cap::TICKETS_MERGE` through `tickets/settings/manifest.php` (an unregistered key's write is refused):

| Key | Values | Default |
|---|---|---|
| `merge_reference_mode` | `survivor` \| `new` | `survivor` |
| `merge_originals_mode` | `thread` \| `thread_html` \| `html` | `thread` |
| `merge_ai_summary` | `1` \| `0` | `1` |

**Install-wide, not per-analyst** — unlike the multi-select pane preference. Whether a requester's reference survives is a promise to the *customer*; two analysts on one mailbox must not be able to disagree about it.

> ⚠️ The dialog's defaults **must match `mergeSettings()`**. A screen that defaulted differently from the engine would show the wrong answer on a fresh install where the rows don't exist yet.

`get_merge_settings.php` exists so the dialog can explain what will happen without depending on the settings-level `get_system_settings.php` read, which an ordinary analyst may not be entitled to.

In `new` mode, `mergeCreateTargetTicket()` inserts the ticket directly rather than calling `TicketsService::createTicket()` — the service would also raise an initial email row and fire workflow triggers, neither of which belongs to a merge. The nominated ticket donates its properties and is then folded in like any other source.

---

## 6. 🔒 The HTML snapshot — three layers, not one

A snapshot is a self-contained HTML file of a source ticket's conversation, written when `originals_mode` is `thread_html` or `html`, and built **before** anything moves (once the messages are on the target there is no source conversation left to render).

It is safe because of three independent things, and the first matters most:

| Layer | Mechanism |
|---|---|
| **It never renders on the app's origin** | `get_attachment.php` serves `Content-Disposition: attachment` for everything except image/audio/video/PDF. The browser **downloads** it; it opens later as a `file://` origin with no cookies and no access to FreeITSM |
| **No MIME confusion** | `X-Content-Type-Options: nosniff` |
| **The content is clean anyway** | Every body goes through `sanitiseUserHtml()` — the customer allow-list. `<script>`, `<style>`, `<iframe>`, `<img>`, every `on*` handler and `javascript:` URLs are removed; paragraphs, lists, tables and links survive |

> 🔑 **Verify a sanitiser by PARSING, not grepping.** A grep for `onerror` on the snapshot reports a hit — from the *escaped* ticket subject rendered as visible text. Load it into `DOMDocument` and look for live `on*` attributes and dangerous tags instead. That check found zero, and the grep was simply wrong.

Two more things to know:

- **`<img>` is stripped, deliberately.** Permitting remote images would let a two-year-old snapshot beacon the reader's IP and open-time to a third-party server.
- **A ticket has no standalone attachment table.** Attachments are always `email_attachments` reached via `emails.ticket_id`, so `mergeAttachSnapshot()` inserts a system-generated message carrying the file. That puts the snapshot in the conversation *and* in the Attachments list from one insert, downloadable through the existing endpoint.

---

## 7. 🤖 The AI briefing

`ai_merge_summary.php` streams SSE, reusing `rfpAiCallAnthropicStreaming()` and the `tickets_reply_cleanup` AI settings — one AI key for the Tickets module rather than a fourth provider block to configure.

Design points that are not incidental:

- **⚠️ Only Anthropic streams token-by-token.** OpenAI and OpenRouter go through the shared one-shot client (`aiProviderChat()`), whose whole answer is emitted as a *single* SSE chunk at the end. On those providers the textarea sits empty for the entire call — about 30 seconds on a long thread, which reads as "it has crashed" and gets closed. **So the liveness signal must never depend on tokens arriving:** a spinner and an elapsed-second counter start with the request and run regardless of provider, and the copy says the call can take up to a minute. Streamed tokens are a bonus on top. (Shipped without this and Ed hit it immediately on OpenRouter.)
- **Two endpoints, not one.** The stream produces text; `save_merge_summary.php` commits it. Close the tab halfway and nothing is written — a half-finished briefing saved into a ticket is worse than none, because the next reader takes it as complete.
- **`is_internal` is hardcoded** in the save endpoint, not taken from the request, so no future caller can make it customer-visible by accident.
- **Labelled in the note TEXT**, not only in the UI: `[AI summary of merged tickets]` is prefixed to the body, so an export, the audit trail or a future portal reader all inherit the disclosure.
- **Bodies are `strip_tags()`-ed before they reach the model** — markup is noise that costs tokens, and it means no stranger's HTML is echoed anywhere.
- **`temperature: 0.2`** and an explicit "say it is unclear rather than guessing" instruction. An analyst will act on this.
- **No provider configured emits `unconfigured`, not `error`** — merging is unaffected, so the UI treats it as "no summary", not "the merge failed".

---

## 7a. ↩️ Undoing a merge

`unmergeTicket()` in the same engine. What made it possible was recording, at merge
time, everything a reversal needs:

| Column | Why it cannot be reconstructed later |
|---|---|
| `moved_email_ids` | Once moved, those rows are indistinguishable from the target's own |
| `moved_related` | `{table: [ids]}` for notes, time, tasks, CMDB/problem/change links. **Messages alone are not a merge** — without this an undo strands a ticket's notes and logged time on somebody else's ticket. Since 5.1.0 also `_dropped: {table: [whole rows]}` — the duplicates the merge deleted (below) |
| `snapshot_email_id` | The snapshot carrier was **created**, not moved, so it is not in `moved_email_ids` |
| `source_prev_status_id` + `source_prev_closed_datetime` | See below |

> 🔑 **Record the source's previous status, do not infer it.** A merge closes the source
> using the install's first `is_closed` status. Reopening it to "Open" would be a guess,
> and the wrong one for a ticket that had already been resolved when somebody merged it.
> Verified: a ticket merged while Closed comes back Closed, with its original closed date.

`moved_related` is captured **after** the de-dupe DELETE in each dedupe table, so it
lists exactly the rows that actually moved rather than promising an undo rows that were
discarded on the way in.

> 🔴 **TRAP: the de-dupe DELETE is destructive, so record what it deletes.** Before 5.1.0 nothing did, and
> a watcher (or CMDB object, asset, problem, change, form) on **both** tickets was simply gone from the
> source after Undo merge. `mergeOneTicket()` now SELECTs the whole rows it is about to delete into
> `moved_related['_dropped'][table]`, and `unmergeTicket()` takes `_dropped` out before the move-back loop
> (it is rows, not ids) and re-inserts them on the source with `INSERT IGNORE`. Only tables in
> `MERGE_MOVE_DEDUPE` are restored; column names are checked against `^[a-z_]+$`. A new dedupe table needs
> nothing extra. Test: `tests/ticket-merge-undo.php`. [Write-up](Small-Fixes-5-1-0#7-undo-merge-lost-a-watcher-that-was-on-both-tickets).

### 🔑 Unmerge is NOT the mirror of undo-split

Getting this backwards would have made the feature useless, so it is worth stating
plainly:

| | Undo a **split** | Undo a **merge** |
|---|---|---|
| The other ticket is… | brand new, created by the split | the **live** ticket everyone is working |
| Activity on it means… | somebody has started working the thing you are about to delete | business as usual |
| So the undo… | **refuses** if there are newer messages, notes or time | **proceeds**, taking back only what was recorded |

A merge survivor collects replies within the hour. Refusing on that basis would mean
unmerge essentially never works. So it takes back the recorded rows and leaves
everything else — including every reply written since — where it is, and the
confirmation says so before the analyst commits.

It still refuses when the recorded messages have been **moved on again**, because then
this is no longer a reversal.

Two details easily missed:

- **Delete the snapshot FILES, not just the rows.** Orphaned attachments quietly fill
  the disk and nothing ever complains.
- **In `new` reference mode, trash the created ticket only after the LAST source is
  taken back out** — not the first. It may still be holding other merges.

> ⬜ **Known limitation.** Ticket links the merge re-pointed at the survivor stay there.
> The merge dedupes and drops self-links, so "which of these came from the source" is
> genuinely ambiguous afterwards. Guessing is worse than a link somebody re-adds in two
> clicks. Fixing it would mean recording link ids the same way `moved_related` does.

**Merges predating the recording cannot be undone.** `mergedAwayInfo()` returns a
`can_undo` flag so the banner hides the button rather than offering one that always
fails.

## 8. ✅ How this was verified

1. **The upgrade path** — ran `db_verify` on an install without them and confirmed *"Added columns: merged_into_id"*, the table created, both indexes and all four FKs.
2. **Both reference modes end-to-end**, checking row counts, the merge log, and that `new` mode folds in the nominated ticket too.
3. **The redirect** — a subject quoting a merged-away ref resolved to the survivor; a live ref unchanged; an unknown ref still `NULL`. Run from a probe placed **inside `api/tickets/`** so `__DIR__` matched production.
4. **Guards** — already-merged, self-merge, and nonexistent target all refused.
5. **Audit on both sides**, reading `Merged into X` / `Merged in Y`.
6. **Snapshot safety** — hostile body, then a DOM parse of the file *as delivered by `get_attachment.php`*, plus the response headers, plus an unauthenticated fetch (401).
7. **Parse-checks in headless Chrome** with a negative control for every new JS function.
8. **D005** — all five endpoints classified `Module access: 'tickets'`.

> ⚠️ **Headless-Chrome trap, hit twice.** `--virtual-time-budget` does not advance CSS transitions or `requestAnimationFrame`, so `getComputedStyle(el).visibility` on a just-opened modal reads `hidden` and looks like a bug. Inject `.modal, .modal * { transition: none !important; }` before measuring.

---

## 9. Extending it

- **A new table hanging off tickets** → add it to `MERGE_MOVE_TABLES` (or `MERGE_MOVE_DEDUPE`) and decide, using the §3 test, whether it describes the conversation or the ticket.
- **Unmerge** is built — see §7a. Anything new the merge *deletes* rather than moves must be recorded in `moved_related` the same way, or undo cannot bring it back.
- **Split** shares almost none of this: it mints a genuinely new reference (correctly — that ticket never existed), moves a *chosen subset* of messages out, and needs no redirect because nothing is folded away.
- **A merge action in the REST API** would call `mergeTickets()` directly; the engine takes an `ActorContext`, so an API key's scope is enforced the same way.

## See also

- [Merging tickets](Merging-Tickets) — the analyst-facing page
- [Bulk Actions — Developer Guide](Bulk-Actions-Developer-Guide) — the multi-select this is reached from
- [Service Layer Architecture](Service-Layer-Architecture) — why the service is the only write path
- [Multi-Tenancy Isolation](Multi-Tenancy-Isolation) — the same-company invariant
- [Database Verification — Developer Guide](Database-Verification-Developer-Guide) — `$schema`, FKs, generated indexes
