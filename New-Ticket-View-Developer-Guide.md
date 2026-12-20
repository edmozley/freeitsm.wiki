# 🛠️ The New ticket view - Developer Guide

*GH [#595](https://github.com/edmozley/freeitsm/issues/595), after 7.1.0.* User page: [Tickets - The New ticket view](Tickets#the-new-ticket-view-and-pasting-pictures-after-710-595).

New ticket used to be a 700px dialog with a plain textarea, so a screenshot could not go into the description - analysts added it as a note afterwards. It is now a full-screen view laid out like a ticket opened full screen (the double-click view, `body.ticket-popout`): requester, subject and a TinyMCE editor on the left, the details down a 340px panel on the right. A picture pasted or dragged into the editor is stored as an **inline picture of the ticket's first email**, exactly as an inbound email's picture is, so everything that already shows, guards and re-sends email pictures works on it unchanged.

## 1. Files

| File | What |
|---|---|
| `tickets/index.php` | `#newTicketModal` - `.nt-full` / `.nt-shell` (still a `.modal-content`), `.nt-head` with Cancel / Create, `.nt-main` (requester, subject, `#newTicketBody`), `aside.nt-side` (company, mailbox, `.nt-props`, custom fields). **Every element id is the old dialog's.** |
| `assets/css/inbox.css` | The `.nt-*` rules at the end; below 900px the side panel drops under the writing |
| `assets/js/inbox.js` | `initNewTicketEditor()`, `newTicketImageDataUrl()`, `createNewTicket()` sends `body_html`; the requester box's `blur` closes its list |
| `api/tickets/create_ticket.php` | Passes `body_html` as `description_html`; answers `pictures: {stored, skipped}` |
| `includes/services/tickets.php` | `createTicket()`: the rich path, and `TicketsService::$lastInlineImages` |
| `includes/ticket_inline_images.php` | `ticketHtmlTakeImages()`, `ticketStoreInlineImages()` |
| `lang/en/tickets.php` | `new_ticket_modal.side_title`, `description_hint`, `pictures_skipped`, `picture_*`; help `working.step1/3/4` |
| `tests/new-ticket-pictures.php` | 19 checks - [Developer Tests - Tickets](Developer-Tests-Tickets#testsnew-ticket-picturesphp) |

No schema change: `email_attachments` already has `content_id` and `is_inline`.

## 2. The layout - same ids, new shape

The old markup was rearranged, not rewritten, so `openNewTicketModal()`, the requester picker, `onNewTicketCompanyChange()`, `loadNewTicketMailboxes()` and `loadNewTicketCustomFields()` did not change. Two things had to be kept in mind:

```html
<div class="modal nt-full" id="newTicketModal" role="dialog" aria-modal="true" aria-labelledby="newTicketTitle">
    <div class="modal-content nt-shell">
```

- It is still a `.modal-content`, so it keeps the open animation and `mobile.css`'s phone sheet; `.modal.nt-full .modal-content.nt-shell` lifts the 900px / 90vh limits.
- `syncNewTicketDepartment()` writes `grid-template-columns` on the parent of the Department box to close the gap a hidden box leaves. In the side panel that row is `.nt-props`, a **flex column**, which simply ignores it:

```css
.nt-side-body .nt-props { display: flex; flex-direction: column; gap: 0; }
```

## 3. The editor

```js
paste_data_images: true,
automatic_uploads: true,
images_file_types: 'png,jpg,jpeg,gif,webp',
images_upload_handler: blobInfo => newTicketImageDataUrl(blobInfo.blob()),
```

Every pasted, dropped or uploaded picture comes through `newTicketImageDataUrl()`, which scales the longest side to 1600px (a PNG stays PNG, a photo becomes JPEG at 0.85, a GIF is kept so an animation survives) and refuses anything over 6 MB after scaling - the Knowledge editor's `kbEmbedImage()` approach. The picture goes into the HTML as a `data:` image.

**The toolbar offers only what the server keeps:** paragraphs and headings, bold, italic, underline, strikethrough, lists, links, pictures, tables. The description is cleaned through the portal's allow-list (`sanitiseUserHtml()`), which drops colours, fonts and alignment - a button for them would format text that vanishes on save.

`createNewTicket()` waits for `uploadImages()`, then sends `body` (the editor's text, for anything that wants plain text) and `body_html`. With no editor (TinyMCE missing) the textarea is sent as before.

## 4. Storing the pictures - two steps

The pictures need the email row's id (they live in `tickets/attachments/{floor(id/1000)}/{id}/`), and the HTML must be cleaned before the row is written. So:

**Step 1, before sanitising** - `ticketHtmlTakeImages()` replaces each `data:` picture with a text token the sanitiser keeps:

```php
$nonce = bin2hex(random_bytes(6));
...
'~<img\b[^>]*?\bsrc\s*=\s*(["\'])data:(image/(?:png|jpe?g|gif|webp));base64,([A-Za-z0-9+/=\s]+)\1[^>]*>~i',
...
return '[[fitsm-img-' . $nonce . ':' . $i . ']]';
```

Then `sanitiseUserHtml()` runs as usual and drops every other `<img>` - which is also what stops a remote picture beaconing the reader's address.

**Step 2, after the commit** - `ticketStoreInlineImages()` stores each picture through `uploadStoreBytes()` (the same extension and content checks as any attachment, under the install's attachment rules), inserts an `email_attachments` row with `is_inline = 1`, and swaps the token for an `<img>` it writes itself:

```php
return isset($urls[$i])
    ? '<img src="' . htmlspecialchars($urls[$i], ENT_QUOTES) . '" alt="" style="max-width:100%;height:auto;">'
    : '';
```

`$urls[$i]` is `../api/tickets/get_attachment.php?id=<int>` - the form `processInlineImages()` in `send_email.php` already recognises, so a reply re-sends the picture as a real inline attachment, and `get_attachment.php` checks the analyst can reach the ticket.

TRAP: the token carries a random nonce per request. A token typed into the text (`[[fitsm-img-deadbeefcafe:0]]`) cannot match, stays text, and so the only `<img>` tags in a stored body are the ones step 2 wrote.

Why after the commit: a file is never written for a ticket that was rolled back. Why before `ticketDispatchCreated()`: a notification reads the finished body.

## 5. Limits and failures

| Rule | Where | Value |
|---|---|---|
| Pictures per description | `TICKET_INLINE_IMAGES_MAX` | 20 |
| Largest picture (decoded) | `TICKET_INLINE_IMAGE_MAX_BYTES` | 10 MB (the browser already scales to 1600px / 6 MB) |
| Types | regex + `uploadStoreBytes()` | PNG, JPEG, GIF, WebP; the bytes must really be a picture |
| Quarantined by the attachment rules | `ticketStoreInlineImages()` | never shown in a body |

A picture that cannot be kept is left out, logged (`error_log`) and counted in `TicketsService::$lastInlineImages['skipped']`; `create_ticket.php` returns it as `pictures`, and the view says so in a toast. The ticket itself always stands.

## 6. Who else calls createTicket

Only the tickets page sends `description_html`. The REST API (`POST /api/v1/tickets`), the portal, email, integrations and workflow keep the plain-text path unchanged: `$bodyHtml = nl2br(htmlspecialchars($description))`.

## 7. Design decisions (2026-12-20)

| Decision | Options | Chosen, and why | Who |
|---|---|---|---|
| The shape of New ticket | Keep the dialog and swap the textarea for an editor / a full-screen view like the double-click ticket view | Full screen - room to write and paste, and the details where an analyst already looks for them on a ticket | Ed |
| A setting for the old dialog? | Setting / one layout | One layout - Ed asked for the change; the old dialog had no advantage worth keeping | Ed |
| Where pictures live | Leave `data:` in the body / a new table / inline email attachments | Inline attachments of the first email - the shape inbound pictures already have, so viewing, access checks and replies needed no change; base64 in `body_content` would bloat every list query and be refused by mail clients | me (house rule: reuse) |
| Cleaning the HTML | Trust analysts' HTML / the portal's allow-list | The allow-list - one rule for every rich description, and no remote pictures | me (security by default) |
| Toolbar | The reply editor's (colours, alignment) / only what is kept | Only what is kept - otherwise formatting disappears on save. Colours and alignment for staff would need the allow-list widened; offered to Ed | me |
| Focus on opening | Requester box / nothing | Nothing - focusing the box opens the people list over the subject and editor (Ed, testing) | Ed |
| Browser autocomplete on Subject and the new requester's name and email | On / off | Off - it covered the editor with old subjects (Ed, testing) | Ed |

## 8. Related

- [Raising tickets for others - Developer Guide](Raising-Tickets-for-Others-Developer-Guide) - the requester picker inside this view
- [All companies ticket view - Developer Guide](All-Companies-Ticket-View-Developer-Guide) - the company row
- [Department field settings - Developer Guide](Department-Field-Settings-Developer-Guide) - `syncNewTicketDepartment()`
- `includes/html_sanitise.php` - the allow-list shared with the portal's editor
