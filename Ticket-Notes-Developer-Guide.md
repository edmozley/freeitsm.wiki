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

## Related pages

- [Ticket notes: internal or shared](Ticket-Notes)
- [Attached documents — developer guide](Attached-Documents-Developer-Guide)
- [Self-Service — developer guide](Self-Service-Developer-Guide)
- [Email template sender rules — developer guide](Email-Template-Sender-Rules-Developer-Guide)
