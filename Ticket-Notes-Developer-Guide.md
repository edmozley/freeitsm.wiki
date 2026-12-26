# Ticket notes — developer guide

How a note's visibility works, how a shared note's files reach the portal, and how the `note_shared` email trigger fires — with the rules that keep an internal note internal.

See [Ticket notes: internal or shared](Ticket-Notes) for what the feature does.

---

## 1. One flag decides everything

`ticket_notes.is_internal` — `1` by default, and every consumer keys off it.

```php
// includes/services/tickets.php — createNote()
$isInternal = array_key_exists('is_internal', $in) ? (bool)$in['is_internal'] : true;
```

**Default to internal, always.** A note whose visibility is unstated must be private: the failure of guessing wrong in that direction is a private remark reaching a customer.

### Never key off the status name, or the word "Done"

The same rule that bit [issue #88](Issue-88-Subtasks-Could-Not-Be-Completed) applies here. Ask the flag, never a label:

```js
// ✅
const isShared = note.is_internal === false;

// ❌ there is no such field, and if there were it would be a display string
const isShared = note.visibility === 'Shared';
```

---

## 2. Rendering the label

`get_notes.php` already returns `is_internal`, cast to a real bool:

```php
$note['is_internal'] = (bool)$note['is_internal'];
```

```js
// assets/js/inbox.js — renderNotes()
const isShared = note.is_internal === false;

// A tracker-imported note is NEITHER — it is not ours to describe as internal
// or shared — so it gets no visibility label at all.
const visClass = note.source ? '' : (isShared ? ' note-item-shared' : ' note-item-internal');
```

**Label both states.** If only shared notes were marked, "no label" would have to mean internal by implication — and any note kind added later would silently inherit that meaning.

### The styling reuses an existing signal

`.note-item` already says what *kind* of note something is through its left border colour — that is how a tracker-imported note is distinguished. Visibility extends the same idiom rather than introducing a second visual language:

```css
.note-item          { border-left: 3px solid var(--accent); }   /* internal — unchanged */
.note-item-external { border-left-color: var(--text-muted); }   /* from a tracker */
.note-item-shared   { border-left-color: var(--success-accent); }
```

Use the real semantic token sets (`--success-bg` / `--success-text` / `--success-border`), which are defined for both themes. Check any token you reach for actually exists in `theme.css` before using it.

---

## 3. Serving a shared note's files to the portal

`api/self-service/get_document.php` is the portal twin of `api/documents/download.php`, exactly as `get_attachment.php` is the twin of the analyst-side attachment route.

**The whole security model is one join:**

```php
"SELECT d.id, d.kind, d.title, d.storage_key, d.original_name, d.external_url
   FROM documents d
   JOIN document_links dl ON dl.document_id = d.id
                         AND dl.parent_type = 'ticket_note'
   JOIN ticket_notes n    ON n.id = dl.parent_id
                         AND n.is_internal = 0
   JOIN tickets t         ON t.id = n.ticket_id
  WHERE d.id = ?
    AND d.deleted_datetime IS NULL
    AND t.user_id = ?
    AND t.deleted_datetime IS NULL
  LIMIT 1"
```

Four rules, none of them a separate step:

| Condition | Stops |
|---|---|
| `dl.parent_type = 'ticket_note'` | a document on an **asset or contract** becoming portal-reachable |
| `n.is_internal = 0` | an **internal note's** files being served |
| `t.user_id = ?` | **another customer's** files |
| `d.deleted_datetime IS NULL` | a **deleted** document |

**Put the visibility condition in the ownership query, not beside it.** A second `if` is something a later change can reorder, short-circuit or forget. A join condition is not.

Every miss is a **404**, whatever the reason, so a wrong id and someone else's id are indistinguishable from outside and ids cannot be enumerated.

### Listing is not authorisation

`get_ticket_detail.php` lists a shared note's documents, but the download endpoint re-checks everything anyway:

> Hiding a link while the URL still works is decoration, and the file is the sensitive part.

### The portal renders analyst-typed URLs

A DMS entry's `external_url` is typed by an analyst and now reaches a **customer's** browser. It must never become an `href` on trust:

```js
// self-service/tickets.php
function safeExternalUrl(url) {
    return /^https?:\/\//i.test(String(url || '')) ? String(url) : '';
}
```

Without that, `javascript:` in that box runs for every requester who opens the ticket. The analyst side has the same guard in two places; the portal had none until note files arrived there.

---

## 4. The `note_shared` email trigger

Sent from the choke point every note already passes through:

```php
// includes/services/tickets.php — createNote(), after the insert
if (!$isInternal) {
    require_once __DIR__ . '/../template_email.php';
    sendTemplateEmail($conn, $ticketId, 'note_shared', [
        'note_text' => $text,
    ]);
}
```

Four things worth copying if you add a trigger of your own:

**Guard first.** `if (!$isInternal)` is the outermost condition, not a check somewhere inside.

**Name the trigger for what fires it.** `note_shared`, not `note_added`. An administrator reading the dropdown should not need to know a hidden rule to predict its behaviour — and the misnaming is precisely what caused the original report.

**Off until configured.** `getActiveTemplate()` returns null when no *active* template carries the trigger, and `sendTemplateEmail()` then returns silently. Adding a trigger therefore changes nothing on an existing install. Make that your first test.

**Non-fatal.** Wrap it. The note is saved whether or not the mail goes, and it is already visible in the portal:

```php
} catch (Exception $mailEx) {
    error_log('note_shared template email failed for ticket ' . $ticketId . ': ' . $mailEx->getMessage());
}
```

### Adding a trigger — the full checklist

| Where | What |
|---|---|
| `api/tickets/save_email_template.php` | add to `$validEvents` — it fails closed, so a missing entry rejects the save |
| `tickets/settings/index.php` | **three** places: the template modal, the simulator dropdown, and `EVENT_LABELS` |
| `lang/*/tickets.php` | `event_<name>` label |
| the sending code | one guarded `sendTemplateEmail()` call |

### Merge codes

`$extraMergeData` is how a trigger contributes placeholders the ticket cannot supply — CSAT passes `csat_link` the same way:

```php
sendTemplateEmail($conn, $ticketId, 'note_shared', ['note_text' => $text]);
```

Letting the template decide how much it says is what keeps this from duplicating Reply: include `[note_text]` and the email carries the note; leave it out and it points at `[ticket_url]`.

---

## 5. ⚠️ Escaping: the template decides, not the data

This one caught all four pre-existing triggers, and is the trap to understand before touching `template_email.php`.

Merge codes are substituted **before** the body is assembled. So sniffing the assembled body to decide whether it is HTML means **a data value decides it**:

```
template : "Hi,\n[note_text]"                      ← plain text
note     : "use the <table> in room 2"
merged   : "Hi,\nuse the <table> in room 2"        ← now contains a tag
verdict  : "this is HTML"  →  nothing is escaped
```

A note mentioning a tag turned an otherwise plain-text template into an HTML one, and everything else in it silently stopped being escaped.

**Whether a template is HTML is a property of what the administrator wrote, not of today's data.** So decide it first, from the template:

```php
$bodyIsHtml = strip_tags($template['body_template']) !== $template['body_template'];
```

Then escape accordingly, and pass the verdict along rather than letting it be re-sniffed:

```php
if ($bodyIsHtml) {
    foreach ($extraMergeData as $k => $v) {
        $mergeData[$k] = nl2br(htmlspecialchars((string)$v, ENT_QUOTES, 'UTF-8'));
    }
}
…
$fullBody = buildTemplateEmailBody($body, $ticketNumber, $bodyIsHtml);
```

**Escape only for HTML templates.** For a plain-text template `buildTemplateEmailBody()` escapes the whole body afterwards — escaping first as well shows the customer literal `&lt;br&gt;` and `&amp;lt;`.

`buildTemplateEmailBody()` keeps the old sniff as a `null` default, for the one caller that has no template to inspect.

---

## 6. Pictures inside a note (GH #224)

**A note is still plain text.** A pasted picture is stored as an ordinary note document, and `note_text` carries a marker where it sits: `[image:<document id>]`.

| | |
|---|---|
| 🟢 `assets/js/note-images.js` | `NoteImages.attachEditor(el)` — the note box (a `contenteditable` div); `NoteImages.render(text, docs, opts)` — a saved note as HTML |
| 🟢 `includes/note_images.php` | stores the pictures, rewrites the browser's `[image:new-1]` to the document id, discards them if the note fails; `noteImagesPlainText()` for the shared-note email |
| 🔵 `api/tickets/save_note.php` | a multipart POST carries `images[]` + `image_keys[]`; JSON callers (checklists) unchanged |
| 🔵 `renderNotes()` in `inbox.js`, the note branch in `self-service/tickets.php` | both draw through `NoteImages.render()` |

**Why not HTML notes.** About 25 places read `note_text` as text — AI prompts, search indexing, the REST API, Case report, merges, integrations. Every one would have needed an HTML-aware path and a sanitiser. The reply editor (TinyMCE) was not reused either: it puts a pasted picture into the body as base64, which is right for an email and wrong for a row that search and AI also read.

> 🔴 **TRAP: a marker is drawn as a picture only when that document is one of THIS note's own files.** Anyone can type `[image:123]`. `render()` checks the id against the note's documents and leaves an unknown one as text, so a marker can never pull in another ticket's file. Both download routes re-check access on every request anyway.

**Order of the save.** The pictures are validated and written first, through the same `uploadStoreFile()` and `attachmentAllowedTypes()` as any upload, and must be PNG, JPEG, GIF, WebP or BMP — never SVG. Only then is the note created (which fires `ticket.note_added` and the `note_shared` email), and the documents are linked to it. A refused picture therefore refuses the whole save: no note, no email, and the text is still in the box. If creating the note fails, `noteImagesDiscard()` removes the document rows and files.

**The paste rule.** The `paste` event, never `navigator.clipboard` — that needs a secure context and FreeITSM runs on plain HTTP too. When the clipboard has text, the text wins: Excel puts a PNG of the copied cells on the clipboard as well.

**Everything else sees the marker.** The REST API, AI, search and Case report read `[image:204]` as text. The shared-note email is the one outsider-facing path, so it goes through `noteImagesPlainText()` and says `[image]`.

---

## 7. How to test this area

**Prove it is off before proving it is on.** The first assertion should be that no template configured sends nothing — otherwise a passing "it sends!" test tells you nothing about the default.

**Pair every refusal with a positive control.** An endpoint that always 404s passes every security test ever written. The portal document tests are:

| | |
|---|---|
| a shared note on my own ticket | **200, bytes returned** ← the control |
| an internal note on my own ticket | 404 |
| a shared note on another customer's ticket | 404 |
| a document hanging off an asset | 404 |
| a deleted document on a shared note | 404 |
| no portal session at all | 401 |

**Test the escaping with a value that fights back.** `"Use the <table> in room 2\nLine two & \"quoted\""` exercises a tag, an ampersand, a quote and a newline in one string — and check it is escaped *exactly once*, not twice.

**Drive the real page for anything in `inbox.js`.** It is a large file where a stray backtick inside a template literal stops the whole thing parsing while the page still renders perfectly, because the HTML is server-side. Ask `window` whether the functions exist.

---

## 8. Editing and deleting a note or a sent reply (GH #626)

[#626](https://github.com/edmozley/freeitsm/issues/626) asked for Edit and Delete on individual notes and replies, behind permissions, with a confirmation, an audit record and an "edited" mark. Everything lives in one class, `TicketEntries` in `includes/ticket_entries.php`; the Tickets screen (`api/tickets/ticket_entry.php`) and the REST API (`PATCH` / `DELETE /tickets/{id}/notes/{note_id}`) are thin adapters over it.

"Entry" means two kinds: `note` (a `ticket_notes` row) and `reply` (an **outbound** `emails` row - a reply, forward or channel message sent from the ticket).

### 8.1 Who may - two everyday-work permissions

```php
    public static function rights(PDO $conn, int $analystId): array
    {
        if ($analystId <= 0 || !self::ready($conn) || !analystCanWriteModule($conn, $analystId, 'tickets')) {
            return ['own' => false, 'any' => false];
        }
        $any = analystHasCapability($conn, $analystId, Cap::TICKETS_ENTRIES_ANY);
        $own = $any || analystHasCapability($conn, $analystId, Cap::TICKETS_ENTRIES_OWN);
        return ['own' => $own, 'any' => $any];
    }

```

`Cap::TICKETS_ENTRIES_OWN` and `Cap::TICKETS_ENTRIES_ANY` are manifest **actions** (`tickets/settings/manifest.php`) with `'restrict' => null` - module access alone is never enough, so an install upgrading sees nothing new until a role grants one. `analystHasCapability()` is true for administrators, so they hold both. `analystCanWriteModule()` keeps the door shut to anyone without full Tickets access (Tickets has no Read only level today, but the rule is there for the day it does).

Whose entry it is decides between the two:

```php
    public static function mayChange(array $rights, int $analystId, ?int $authorId): bool
    {
        if ($rights['any']) return true;
        return $rights['own'] && $authorId !== null && $authorId === $analystId;
    }

```

The author is `ticket_notes.analyst_id` or `emails.sent_by_analyst_id`. NULL - the System, a workflow, an imported tracker comment - belongs to nobody, so only "any" reaches it.

### 8.2 Only what was sent from the ticket

```php
        if ($kind === 'note') {
            $st = $conn->prepare("SELECT analyst_id AS author_id, deleted_datetime, NULL AS body_type
                                    FROM ticket_notes WHERE id = ? AND ticket_id = ?");
        } else {
            // TRAP: Outbound only - a message the requester or anyone else sent in is theirs, not ours to rewrite.
            $st = $conn->prepare("SELECT sent_by_analyst_id AS author_id, deleted_datetime, body_type
                                    FROM emails WHERE id = ? AND ticket_id = ? AND direction = 'Outbound'");
        }
```

**TRAP:** the `direction = 'Outbound'` is what stops anyone rewriting what the requester (or a supplier, or an auto-reply) actually sent. A message nobody here wrote answers 404, not 403 - it is simply not an entry.

### 8.3 Delete blanks the text and keeps the row

```php
        require_once __DIR__ . '/search/corpus.php';
        if ($kind === 'note') {
            $conn->prepare("UPDATE ticket_notes SET note_text = '', deleted_datetime = UTC_TIMESTAMP(), deleted_by_analyst_id = ? WHERE id = ?")
                 ->execute([$ctx->actorId, $entryId]);
            self::removeNoteFiles($conn, $entryId);
            if (searchCorpusReady($conn)) searchCorpusDelete($conn, SEARCH_SOURCE_NOTE, $entryId);
        } else {
            $conn->prepare("UPDATE emails SET body_content = '', body_preview = '', has_attachments = 0,
                                   deleted_datetime = UTC_TIMESTAMP(), deleted_by_analyst_id = ? WHERE id = ?")
                 ->execute([$ctx->actorId, $entryId]);
            self::removeReplyFiles($conn, $entryId);
            if (searchCorpusReady($conn)) searchCorpusDelete($conn, SEARCH_SOURCE_EMAIL, $entryId);
        }

```

**Why blank, not DELETE.** Some forty places read `ticket_notes` and `emails`: search, the AI summaries, the case report, merges, report packs, the REST API. Blanking the text means none of them can show the removed words - the whole reason somebody deletes - without each learning a new rule. The row stays so the ticket can say who removed it and when.

**TRAP: the search rows are removed by name.** `searchIndexTicket()` skips a note whose text is blank (`if ($body === '') { $counts['skipped']++; continue; }`), so re-indexing the ticket would leave the OLD corpus row - and the deleted words findable in Global Search. `searchCorpusDelete()` takes it out explicitly. The test's control proved it: with that line removed, "out of search" fails.

**The files go too.** A pasted screenshot is often the very thing that had to go. `removeNoteFiles()` detaches the note's documents and deletes each one no other record still links to - the same steps as `documentsCollectOrphans()`, for these ids only (the install-wide sweep could catch a picture uploaded a moment before its note is saved). `removeReplyFiles()` deletes the reply's `email_attachments` rows, their extracted text and index rows, then the files - contained by `realpath` inside `tickets/attachments`.

### 8.4 The edit box gets the stored text, not the screen's

```php
    public static function text(PDO $conn, ActorContext $ctx, int $ticketId, string $kind, int $entryId): array
    {
        $row = self::load($conn, $ctx, $ticketId, $kind, $entryId);
        if ($row['deleted_datetime'] !== null) {
            throw new ServiceError('conflict', 'entry_deleted', 'This entry has been deleted.');
        }
        $st = $conn->prepare($kind === 'note' ? "SELECT note_text FROM ticket_notes WHERE id = ?" : "SELECT body_content FROM emails WHERE id = ?");
        $st->execute([$entryId]);
        return ['text' => (string)$st->fetchColumn(), 'html' => $kind === 'reply' && strtolower((string)$row['body_type']) === 'html'];
    }

```

**TRAP:** the conversation shows each reply after `stripQuotedThread()`. Editing that copy and saving it would cut the quoted history out of the stored reply. So the dialog asks `ticket_entry.php` for `action: 'get'` first. A note is plain text (its `[image:N]` markers keep their pictures); an HTML reply is edited in TinyMCE and saved through `sanitiseUserHtml()`.

### 8.5 How the readers show it

`get_notes.php`, `get_ticket_thread.php` and REST `GET /tickets/{id}/notes` add the marks with one helper, which gives NULLs before Database Verification so a reader never names a column that is not there yet:

```php
    public static function marksSql(PDO $conn, string $alias): string
    {
        if (!self::ready($conn)) {
            return ", NULL AS edited_datetime, NULL AS edited_by_name, NULL AS deleted_datetime, NULL AS deleted_by_name";
        }
        return ", $alias.edited_datetime, (SELECT ea.full_name FROM analysts ea WHERE ea.id = $alias.edited_by_analyst_id) AS edited_by_name"
             . ", $alias.deleted_datetime, (SELECT da.full_name FROM analysts da WHERE da.id = $alias.deleted_by_analyst_id) AS deleted_by_name";
    }

```

`TicketEntries::shape()` turns them into `edited_at`, `edited_by`, `deleted_at`, `deleted_by` and `can_change` (the Edit / Delete buttons show only where it is true; the server checks again on every call). In `inbox.js` a deleted note keeps its place:

```js
        // GH #626: a deleted note keeps its place - who removed it and when, nothing more.
        if (note.deleted_at) {
            html += `
            <div class="note-item note-item-deleted">
                <div class="note-header">
                    <span class="note-author">${escapeHtml(author)}</span>
                    <span>${formatDateTime(note.created_datetime)}</span>
                </div>
                ${entryDeletedHtml(note)}
            </div>`;
            return;
        }
```

The portal does not show a deleted entry at all:

```php
    // GH #626: a note or reply deleted on the ticket is not shown here at all - the
    // requester never saw "deleted" placeholders, and the words are gone anyway.
    require_once __DIR__ . '/../../includes/ticket_entries.php';
    $entriesReady = TicketEntries::ready($conn);$entriesReady = TicketEntries::ready($conn);
```

### 8.6 The history

Each edit and delete writes one `ticket_audit` line through `TicketsService::auditWriteBy()` - `Note edited`, `Note deleted`, `Reply edited`, `Reply deleted` - with the entry's id in `detail_json` and **NULL old and new values**. `get_ticket_audit.php` files them under Notes and Replies; `ticketAuditText()` in `inbox.js` words them.

### 8.7 Files

| File | What |
|---|---|
| 🟢 `includes/ticket_entries.php` | `TicketEntries` - rights, edit, delete, text, marks |
| 🟢 `api/tickets/ticket_entry.php` | the Tickets screen's endpoint: `get`, `edit`, `delete` |
| 🟡 `api/tickets/get_notes.php`, `api/tickets/get_ticket_thread.php` | the marks and `can_change` |
| 🟡 `api/self-service/get_ticket_detail.php` | a deleted shared note or reply left out |
| 🟡 `api/v1/resources/tickets.php`, `routes.php`, `permissions.php`, `spec.json`, `openapi_schemas.php` | REST PATCH / DELETE and the marks on GET |
| 🟡 `assets/js/inbox.js`, `tickets/index.php`, `assets/css/inbox.css` | the buttons, the marks, the edit dialog |
| 🟡 `includes/capabilities.php`, `tickets/settings/manifest.php` | the two permissions |
| 🟡 `api/tickets/get_ticket_audit.php` | the history lines' categories |
| 🟡 `database/freeitsm.sql`, `includes/db_verify_schema.php` | `edited_datetime`, `edited_by_analyst_id`, `deleted_datetime`, `deleted_by_analyst_id` on `ticket_notes` and `emails` |
| 🟢 `tests/ticket-entries.php` | 45 checks |

### Design decisions (#626)

| Date | Decision | Options | Why | Who |
|---|---|---|---|---|
| 26 Dec 2026 | Two permissions: own, and anyone's | one permission; a setting for "own only" | Teams differ on whether people may correct only their own words - two grants in Roles answer it per role without a setting | me, house rule (configurable where opinions differ) |
| 26 Dec 2026 | Off until granted (`restrict => null`), administrators always | on for everyone with Tickets access | Rewriting the record is not something an upgrade should hand everybody | me |
| 26 Dec 2026 | The history keeps who and when, never the earlier wording | keep the old text; a setting | Closest to ITIL: the record is accurate and accountable. Keeping the old text would leave an accidental disclosure in the ticket after it was "deleted" - the request named that case. If a team needs the wording kept, it can become a setting later | me |
| 26 Dec 2026 | Delete blanks the row and keeps it | hard DELETE | Every reader stays safe without learning a rule; the ticket can still say who removed it and when | me |
| 26 Dec 2026 | Delete removes the entry's files from disk | keep them | A screenshot is often what had to go | me |
| 26 Dec 2026 | Only outbound messages | any message | What the requester sent is theirs; the request was for the desk's own notes and replies | the request |
| 26 Dec 2026 | The portal hides a deleted entry; an edited one shows its new text without a mark | a "deleted" line for the requester | The requester never needs to know an internal correction happened; the words are gone either way | me |
| 26 Dec 2026 | The subject of a deleted reply is kept | blank it too | It is the thread's key and rarely what was mistyped | me |
| 26 Dec 2026 | REST covers notes; replies only on the screen | both | A reply's edit needs the HTML editor and the sanitiser in the loop; notes are what integrations write | me |

**Not in this:** editing or removing messages that came in (a requester who emails a password - a later, separate decision); a time limit on editing; a copy of the earlier wording; removing an imported note from the tracker it came from.

### 8.8 Tests

`tests/ticket-entries.php` (45 checks): who may (none, own, any, administrator, no Tickets access); edit (text, mark, a history line with no wording, someone else's and the System's refused for "own", empty refused, the wrong ticket 404); delete (the row kept blank with who and when, the picture's file gone, out of search, a second delete 404, editing it 409); replies (an inbound message 404, HTML sanitised, preview follows, the stored text for the box, attachments and file gone); over HTTP the screens' `can_change` and marks, the portal leaving both out, a 403 without the grant; REST PATCH / DELETE and the marks on GET. Control: without `searchCorpusDelete()` the "out of search" check fails.

---

## Related pages

- [Ticket notes: internal or shared](Ticket-Notes)
- [Attached documents — developer guide](Attached-Documents-Developer-Guide)
- [Self-Service — developer guide](Self-Service-Developer-Guide)
- [Email template sender rules — developer guide](Email-Template-Sender-Rules-Developer-Guide)
