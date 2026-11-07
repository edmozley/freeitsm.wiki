# Verifying a mail folder — Developer Guide

The **Verify** button beside a mailbox's folder field answers one question: *if FreeITSM collected mail from this mailbox right now, would it find this folder?*

Three providers answer it three completely different ways. Microsoft Graph wants an opaque identifier, IMAP wants a connection string, and Gmail does not have folders at all. This page is the tour of all three, with the code.

The user-facing pages are [Mailbox authentication](Mailbox-Authentication) and [Basic IMAP mailboxes](Basic-IMAP-Mailboxes).

Related: [Multi-tenancy: email routing](Multi-Tenancy-Email-Routing) · [Architecture](Architecture)

---

## 1. 📁 The files involved

### 🟢 The endpoint

| File | Role |
|---|---|
| `api/tickets/verify_mailbox_folder.php` | Loads and decrypts the mailbox, branches on `provider`, returns one shape whichever branch ran |

### 🔵 The three provider implementations

| File | Function | Provider |
|---|---|---|
| `includes/mailbox_graph.php` | `mailboxResolveFolderId()`, `mailboxGraphGet()` | Microsoft 365 |
| `includes/mailbox_imap.php` | `imapVerifyFolder()`, `imapListFolders()`, `imapStreamFor()` | Basic IMAP |
| `includes/gmail.php` | `gmailVerifyFolder()`, `gmailResolveListLabelId()`, `gmailListLabels()`, `gmailFindLabel()` | Google |

### ⚪ The caller

| File | Role |
|---|---|
| `tickets/settings/index.php` | `runFolderVerify()` — one routine driving **both** Verify buttons (intake folder, and the move-imported-mail-to folder) |

---

## 2. The contract, and the one rule

Every provider branch returns the same shape:

```php
[
    'displayName'     => string,      // the name the SERVER uses, not the name typed
    'totalItemCount'  => int|null,    // null when the provider cannot cheaply say
    'unreadItemCount' => int,
    'note'            => string|null, // optional caveat, rendered in amber
]
```

and throws an `Exception` whose message is shown to the user verbatim. That is deliberate: this is a diagnostic button, so the message *is* the feature. "Not found" on its own is a puzzle; "not found, and here are the folders that do exist" is an answer.

> **The rule that matters more than any of the above:** verify through the **same code the mail collection uses**. Not equivalent code. The same function.

This is not a style preference, it is [issue #77](Issue-77-Reading-Mail-From-Another-Folder). Verify once had its own folder lookup, which cheerfully confirmed

```
Folder "freeitsm" found (1 items, 1 unread)
```

for a folder the reader then rejected with `400 ErrorInvalidIdMalformed`. Two implementations of "does this folder exist?", and the one wired to the reassuring green message was the one that was wrong. A verifier that can pass where the reader fails is worse than no verifier, because it converts a fixable problem into a confident denial that there is one.

---

## 3. Why the branch happens *before* the token check

The endpoint used to open with this, unconditionally:

```php
if (empty($mailbox['token_data'])) {
    echo json_encode(['success' => false, 'error' => 'Mailbox is not authenticated']);
    exit;
}
```

`token_data` holds the OAuth token. That gate is correct for Microsoft, meaningless for IMAP, and actively misleading for Google:

| Provider | Holds `token_data`? | What the gate did |
|---|---|---|
| Microsoft | yes | correct |
| **Basic IMAP** | **never** — signs in with a stored password | refused every mailbox, on every install, without a network call |
| **Google** | yes, but a *Google* token | **let it through** into the Microsoft flow, which then sent Google credentials to `graph.microsoft.com` and `login.microsoftonline.com` |

Google is the instructive one. A gate that merely *fails* for an unsupported provider is annoying. A gate that *passes* it into code written for somebody else is how you end up asking Microsoft to refresh a Google token. So the branch is now the first thing after decryption:

How providers work: [Mailbox providers - Developer Guide](Mailbox-Providers-Developer-Guide).

```php
$provider = MailboxProvider::fromMailbox($mailbox);
$authMode = $mailbox['auth_mode'] ?? 'delegated';

if ($provider === MailboxProvider::Imap) {
    try {
        $folder = imapVerifyFolder($mailbox, $folderName);
    } catch (Exception $e) {
        echo json_encode(['success' => false, 'error' => $e->getMessage()]);
        exit;
    }
    echo json_encode(['success' => true, 'folder' => $folder]);
    exit;
}

if ($provider === MailboxProvider::Google) {
    // ... token sanity, then Google's OWN refresh, not Microsoft's ...
    $accessToken = gmailGetValidAccessToken($conn, $mailbox, $tokenData);
    $folder = gmailVerifyFolder($accessToken, $mailbox, $folderName);
    echo json_encode(['success' => true, 'folder' => $folder]);
    exit;
}

mailboxResolveGraphBase($mailbox);   // Microsoft from here down
```

The full story is in [The Verify button only ever worked for Microsoft](Issue-45-Verify-Button-Only-Worked-For-Microsoft).

---

## 4. Microsoft Graph: a name is not an identifier

`/mailFolders/<x>/messages` does **not** accept folder names. It accepts opaque identifiers like `AAMkADNkNDYyYTQxLTY3ODEt…`, plus a short list of well-known aliases:

```php
$wellKnown = [
    'inbox' => 'inbox', 'drafts' => 'drafts',
    'sent items' => 'sentitems', 'sentitems' => 'sentitems',
    'deleted items' => 'deleteditems', 'deleteditems' => 'deleteditems',
    'junk email' => 'junkemail', 'junkemail' => 'junkemail',
    'archive' => 'archive', 'outbox' => 'outbox', 'clutter' => 'clutter',
    'conversationhistory' => 'conversationhistory',
];
```

`INBOX` worked for years for exactly one reason: it is on that list. Every folder anyone created themselves failed, and always had.

`mailboxResolveFolderId()` walks the path segment by segment. Two details are load-bearing:

```php
$base = 'https://graph.microsoft.com/v1.0' . mailboxGraphBase();
$url  = $current === null
    ? $base . '/mailFolders'                                       // top level
    : $base . '/mailFolders/' . rawurlencode($current) . '/childFolders';

// Ask for the name we want, but page through rather than trusting a
// filter: displayName filtering is case-sensitive in Graph, and a folder
// typed "Freeitsm" would otherwise read as missing.
$url .= '?' . http_build_query(['$top' => 200, '$select' => 'id,displayName']);
```

- **`/mailFolders` returns top-level folders only.** A folder inside Inbox is invisible to it, so nested paths are written with a slash (`Inbox/freeitsm`) and each later segment resolves through `childFolders`.
- **No `$filter`.** Graph's `displayName` filter is case-sensitive, so matching is done in PHP with `strcasecmp()` instead.

The HTTP call is injected rather than hard-coded, which is what makes the resolver testable without a mailbox:

```php
function mailboxResolveFolderId($folderName, callable $get) { ... }
```

Verify then reads the folder back **by identifier** — the exact operation that used to fail — rather than settling for "a folder of that name exists":

```php
$res = $get('https://graph.microsoft.com/v1.0' . mailboxGraphBase()
    . '/mailFolders/' . rawurlencode($folderId)
    . '?' . http_build_query(['$select' => 'id,displayName,totalItemCount,unreadItemCount']));
```

---

## 5. Basic IMAP: sign in, then open the folder

> **Changed after 4.10.0.** This section used to describe PHP's `imap_*` extension. Basic IMAP now reads through FreeITSM's own client, `includes/imap_client.php`, which needs no extension ([#257](https://github.com/edmozley/freeitsm/issues/257), [#259](https://github.com/edmozley/freeitsm/issues/259)). The *reasons* below are unchanged; the code is simpler. Full detail: [Basic IMAP client - Developer Guide](Basic-IMAP-Client-Developer-Guide).

`imapStreamFor($mailbox, $folder)` returns a signed-in `ImapClient` with that folder already selected - the same function the inbound poll uses, so Verify cannot pass a folder that reading then rejects. On the wire that is three steps:

```
C: A0001 LOGIN "support@example.com" "********"
S: A0001 OK ...
C: A0002 CAPABILITY
...
C: A0003 SELECT "INBOX.Support"
S: * 12 EXISTS
S: A0003 OK [READ-WRITE] ...
```

The old extension folded the folder into its connection string (`{mail.example.com:993/imap/ssl}INBOX`), so "connect" and "open the folder" were one call and a wrong password looked the same as a wrong folder name. Over the wire they are separate commands, but verification still opens **`INBOX` first** - it always exists - so that anything going wrong at that point is unambiguously credentials or TLS, and is reported as such:

```php
// Connect against INBOX, which always exists, so a failure here is
// unambiguously credentials or TLS rather than a bad folder name.
$client = imapStreamFor($mailbox, 'INBOX');

$folders = imapListFolders($client, $mailbox);
```

Only then is the folder name matched against the server's own list.

### Listing folders

`imapListFolders()` sends `LIST "" "*"`, which answers one line per folder:

```
S: * LIST (\HasNoChildren) "." INBOX.Support
S: * LIST (\Noselect \HasChildren) "." Archive
```

Three things to know:

- **Names are in modified UTF-7**, IMAP's own encoding. `ImapClient::listFolders()` decodes them, so a folder called `Übergabe` is reported as `Übergabe` and not `&ANw-bergabe` - in the one message whose entire job is to be readable. (The reverse, `imapFolderEncode()`, is applied when a name is *sent* - SELECT and the move-to folder - which the extension never did.)
- **`\Noselect` entries are placeholders**, not folders you can open; they are left out of the list.
- **The hierarchy delimiter is per-server**, `.` on many, `/` on others. So `Inbox/Support` is accepted for a server that names it `INBOX.Support`:

```php
$candidates = [$folder['name']];
if ($folder['delimiter'] !== '') {
    $candidates[] = str_replace($folder['delimiter'], '/', $folder['name']);
}
```

Matching is case-insensitive, and a miss names what *is* there — which on a Dovecot server with an `INBOX.` namespace is usually the whole answer:

```
Folder "Support" was not found in this mailbox.
Folders on the server: INBOX, INBOX.Support, Drafts, Sent, Spam, Trash, Archive.
```

Counts come from the folder that was actually selected, not a separate `STATUS`: the total is `SELECT`'s `* n EXISTS`, the unread count is `UID SEARCH UNSEEN`:

```php
$folderClient = imapStreamFor($mailbox, $match['name']);
return [
    'displayName'     => $match['name'],
    'totalItemCount'  => $folderClient->messageCount(),
    'unreadItemCount' => count($folderClient->uidSearch('UNSEEN')),
];
```

`tests/imap-client-live.php` verifies a non-English folder with its counts, a folder in different capitals, a missing folder, and a wrong password - against real Dovecot and GreenMail servers.

---

## 6. Gmail: labels, not folders

Gmail has no folders. It has labels, a message carries several at once, and "in the Inbox" is itself just a label — archiving removes `INBOX` and leaves the rest. So the configured folder resolves to a label, through the same two helpers the reader uses:

```php
$labels = gmailListLabels($accessToken);
$match  = gmailFindLabel($labels, $folderName);
```

A miss lists the labels that exist, exactly as the IMAP branch lists folders.

### Counting: use `labels.get`, never `resultSizeEstimate`

The scope for counting is the label id — the same scope `gmailResolveListLabelId()` hands the reader:

```php
$isInbox = strcasecmp($folderName, 'INBOX') === 0;

$detail = $get('https://gmail.googleapis.com/gmail/v1/users/me/labels/' . rawurlencode((string) $match['id']));
$total  = (int) ($detail['body']['messagesTotal'] ?? 0);
$unread = (int) ($detail['body']['messagesUnread'] ?? 0);
```

> ⚠️ **`messages.list` → `resultSizeEstimate` is not a count.** Google documents it as an estimate; measured against a live account it returned **201 for `INBOX`, `SENT` and `TRASH` alike**, when the true totals were 2, 27 and 1. Empty labels agreed at zero, which is what makes it so easy to adopt and so hard to catch.

### The backlog note

Collection takes unread mail from the label wherever it sits, so a label with a long unread history is a backlog waiting to become tickets. Verify says the number first, in amber:

```php
$note = null;
$perCheck = (int) ($mailbox['max_emails_per_check'] ?? 10);
if (!$isInbox && $perCheck > 0 && $unread > $perCheck) {
    $note = $unread . ' unread message(s) carry this label, including any that have been '
          . 'archived out of the Inbox. All of them are eligible to become tickets, '
          . $perCheck . ' per check. Mark the older ones as read first if you only want new mail.';
}
```

An earlier version of this note warned the opposite — that archived mail would be **missed** — because the reader used to AND the label with `labelIds=INBOX`. That was fixed in **#1173**, and the note had to be inverted in the same change: a caveat describing a bug becomes a confident falsehood the moment the bug is fixed.

**The full model, the old behaviour, and the traps are in [How Gmail mail collection works](Gmail-Mail-Collection-Developer-Guide).** Read that before changing anything in `includes/gmail.php`.

---

## 7. What the browser gets back

One routine drives both Verify buttons:

```js
async function runFolderVerify(inputId, resultId, btnId) { ... }
```

Two behaviours worth preserving:

```js
// No escapeHtml: textContent below escapes already, so this
// double-encoded any folder with an & or a quote in its name.
let msg = 'Folder "' + data.folder.displayName + '" found';

// A Gmail label that exists but sits outside the Inbox verifies
// fine and collects nothing. Green would read as "working".
if (data.folder.note) {
    msg += ' - ' + data.folder.note;
    resultEl.style.color = '#856404';     // amber
} else {
    resultEl.style.color = '#155724';     // green
}
```

`displayName` is echoed from the **server**, not from the input box, so a folder typed `inbox.support` comes back as `INBOX.Support` and the user can see the difference.

---

## 8. Adding a fourth provider

1. Write `xVerifyFolder()` next to that provider's reader, in the same include. It must call the reader's own resolution, not its own copy.
2. Add a branch in `verify_mailbox_folder.php` **above** the OAuth-token gate.
3. Return the shape in §2, and throw with a message a human can act on.
4. Check `toggleProviderFields()` in `tickets/settings/index.php` — the folder row carries none of the `.provider-*` classes, so the button is shown for every provider whether or not you implemented it.
5. Decide what "authenticated" means for it and add it to `mailboxAuthenticatedSql()` in `includes/mailbox_auth.php` — see [IMAP mailboxes reported as not authenticated](Issue-45-IMAP-Mailboxes-Reported-As-Not-Authenticated) for what happens when four screens each answer that question separately.

---

## 9. Testing notes

The useful trick is an install carrying **all three provider types at once**, so every result has two controls beside it. A forged session plus curl exercises the endpoint directly:

```bash
curl -s -b "PHPSESSID=$SID" -H "Content-Type: application/json" \
  -d '{"mailbox_id":4,"folder_name":"INBOX"}' \
  "http://localhost/freeitsm-app/api/tickets/verify_mailbox_folder.php"
```

Test the **negative** case as hard as the positive one. A bogus folder name returning the server's real folder list is far stronger evidence than a successful lookup: it proves the login worked, the `LIST` ran, and the failure path is wired up — three things one green result cannot distinguish between.

For Graph specifically, `tests/mailbox-folder-resolve.php` carries fixture assertions, of which the load-bearing one is the negative control: **a custom folder must never resolve to the name that was typed.** If it ever does, issue #77 is back, and every other assertion still passes.

---

## Related pages

- **[The Verify button only ever worked for Microsoft](Issue-45-Verify-Button-Only-Worked-For-Microsoft)** — why two of three providers were broken
- **[IMAP mailboxes reported as not authenticated](Issue-45-IMAP-Mailboxes-Reported-As-Not-Authenticated)** — the companion bug
- **[Mail could only ever be collected from Inbox](Issue-77-Reading-Mail-From-Another-Folder)** — the folder-resolution bug this whole design is a reaction to
- **[How Gmail mail collection works — Developer Guide](Gmail-Mail-Collection-Developer-Guide)** — labels, not folders, and why that keeps biting
- **[Mailbox authentication](Mailbox-Authentication)** · **[Basic IMAP mailboxes](Basic-IMAP-Mailboxes)**
