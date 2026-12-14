# Reply drafts - Developer Guide

What an analyst writes in **Reply** or **Forward** is kept as a draft while they type and when they close the window; Reply or Forward on the same ticket brings it back ([#563](https://github.com/edmozley/freeitsm/issues/563)). User guide: [Tickets - Drafts](Tickets#drafts-563).

## In plain words

- One draft per **analyst, ticket and mode** (`reply` / `forward`).
- **Only its author** reads it. Nothing - not an administrator, not the API - shows another analyst's draft.
- Kept **two seconds after typing stops**, and **when the window closes**. Never kept for a reply nobody typed in.
- **Sending deletes it** (server side, after the email has gone), and so does **Discard**.
- **Attachments are not kept.**
- **Tickets → Settings → General → Drafts** (`ticket_reply_drafts`), **on** when never saved.

## Files

| File | What it does |
|---|---|
| `includes/ticket_reply_drafts.php` | `ticketReplyDraftsOn()`, `ticketReplyDraftsAvailable()`, `ticketReplyDraftGet/Save/Delete()`, the 4 MB cap |
| `api/tickets/reply_draft.php` | GET a draft; POST keep it; POST `discard: true` |
| `api/tickets/send_email.php` | Deletes the draft once the email has been sent and saved |
| `assets/js/inbox.js` | *Reply drafts (GH #563)* section: autosave, restore, Discard, close |
| `tickets/index.php` | `#replyDraftBar` in the reply window; `window.TICKET_REPLY_DRAFTS` |
| `tickets/settings/index.php`, `manifest.php` | The switch on the General tab; `ticket_reply_drafts` owned by that tab |
| `assets/css/inbox.css` | `.reply-draft-bar` (info tokens) |
| `includes/analyst_lifecycle.php` | `ticket_reply_drafts.analyst_id` is **personal** - removed with the analyst |
| `tests/ticket-reply-drafts.php` | 18 checks - see [Tickets tests](Developer-Tests-Tickets#teststicket-reply-draftsphp) |

## The table

```sql
CREATE TABLE IF NOT EXISTS `ticket_reply_drafts` (
    `id`                INT NOT NULL AUTO_INCREMENT,
    `analyst_id`        INT NOT NULL,
    `ticket_id`         INT NOT NULL,
    `mode`              VARCHAR(10) NOT NULL,
    `to_addresses`      VARCHAR(2000) NULL,
    `cc_addresses`      VARCHAR(2000) NULL,
    `subject`           VARCHAR(255) NULL,
    `body`              LONGTEXT NULL,
    `updated_datetime`  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`id`),
    UNIQUE KEY `uq_ticket_reply_drafts` (`analyst_id`, `ticket_id`, `mode`),
    ...
```

The unique key makes "keep it" a single `INSERT ... ON DUPLICATE KEY UPDATE`: typing for ten minutes is still one row.

## Keyed on the session, never on the request

```php
$analystId = (int)$_SESSION['analyst_id'];
...
if (!analystCanAccessTicket($conn, $analystId, $ticketId)) {
    http_response_code(404);
```

Every read, write and delete in `includes/ticket_reply_drafts.php` takes the analyst id as its first argument, and the endpoint only ever passes the session's. There is no parameter that names whose draft to read - a draft is somebody's unsent words. The ticket check comes first, so a ticket the analyst cannot open is one they cannot keep a draft on either.

## Deleted only after the email has gone

```php
// GH #563: the reply has gone, so its draft goes too. After the send, never before:
// a send that fails keeps the draft. A failure here must not report the sent
// email as failed, so it is logged and the answer stays success.
if ($ticketId && ($type === 'reply' || $type === 'forward')) {
    try {
        require_once __DIR__ . '/../../includes/ticket_reply_drafts.php';
        ticketReplyDraftDelete($conn, (int)$_SESSION['analyst_id'], (int)$ticketId, $type);
```

It sits after `saveSentEmail()` in `send_email.php`. Moved above the send, a failed send would lose the reply and its draft together. The test checks the order.

## The browser side

**Dirty means the analyst did something.** The editor marks the reply dirty on user events only:

```js
editor.on('input paste ExecCommand', markReplyDraftDirty);
```

`setContent()` fires none of these, so opening the window, the signature going in and a restored draft never count as typing. A toolbar command does count, and inserting a template is one (`mceInsertContent`).

**Words of their own, or nothing.** Before keeping a draft, the signature and the reply marker are taken out of a copy of the body:

```js
function replyDraftHasWords() {
    if (!emailEditor) return false;
    const body = emailEditor.getBody().cloneNode(true);
    body.querySelectorAll('[data-signature], [data-reply-marker]').forEach(n => n.remove());
    return body.textContent.replace(/\s| /g, '') !== '' || !!body.querySelector('img, table');
}
```

If nothing is left, nothing is kept - and a draft kept earlier is discarded, because the analyst deleted everything.

**Restore loses every race on purpose.** `restoreReplyDraft()` fetches the draft after the window opens; when it answers, it fills the window only if nothing has moved on:

```js
// The window may have closed, moved on, or been typed in while this was loading.
if (seq !== replyDraft.seq || replyDraft.dirty || !d || !d.success || !d.draft) return;
```

`replyDraft.seq` goes up whenever the window opens or closes, so an answer for an earlier window is dropped. If the analyst has already started typing, their typing wins. A restored draft also stops `applyDefaultSignature()`: if the analyst took the signature out of their draft, it stays out.

**Closing keeps it, synchronously.** `closeEmailModal()` calls `replyDraftEnd()` *before* it clears the editor. `saveReplyDraft(true)` reads every field at once and sends with `keepalive` (under 60 KB - browsers cap keepalive bodies at 64 KB; a larger draft goes as a normal request), then the toast says *Draft kept - press Reply on this ticket to carry on.*

**Sending stops the autosave.** `sendEmailNow()` sets `replyDraft.sending` and clears the timer, so an autosave cannot land after the server has deleted the draft and bring it back. A failed send clears the flag again, and saving carries on.

## Traps

- **Only user actions mark the reply dirty** - never add `SetContent` or `change` to the editor's listener, or opening Reply on a ticket leaves a "draft" of the signature behind.
- **`replyDraftEnd()` must run before `closeEmailModal()` clears the editor.** After that there is nothing left to keep.
- **Delete the draft after the send in `send_email.php`, never before.**

## Design decisions

| Date | Decision | Options | Chosen, and why | Who |
|---|---|---|---|---|
| 2026-12-14 | Kept automatically or by a button | Save draft button · autosave | **Autosave** (plus on close) - the case in the request is being interrupted, when nobody remembers a button | Requester's case; me |
| 2026-12-14 | Can it be switched off | Always on · a setting | **Tickets → Settings → General → Drafts, on by default** - an install that does not want unsent text stored on the server can turn it off. On is what was asked for | Me, house rule (configurable where opinions differ) |
| 2026-12-14 | Who sees a draft | Author only · the team | **Author only** - unsent words; the collision warning already shows who is writing. Closest to ITIL: none - ITIL does not cover drafting | Me |
| 2026-12-14 | Reply and forward | One draft per ticket · one per mode | **One per mode** - they are different messages to different people | Me |
| 2026-12-14 | Attachments | Kept · not kept | **Not kept** - they are files on the analyst's computer and can be large; the draft line says so | Me |
| 2026-12-14 | A body over 4 MB (pasted pictures) | Cut it off · refuse | **Refuse** and say so - a cut-off reply looks finished | Me |
