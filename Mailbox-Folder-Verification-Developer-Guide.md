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
| `includes/gmail.php` | `gmailVerifyFolder()`, `gmailGetValidAccessToken()` | Google |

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

```php
$provider = $mailbox['provider'] ?? 'microsoft';
$authMode = $mailbox['auth_mode'] ?? 'delegated';

if ($provider === 'imap') {
    try {
        $folder = imapVerifyFolder($mailbox, $folderName);
    } catch (Exception $e) {
        echo json_encode(['success' => false, 'error' => $e->getMessage()]);
        exit;
    }
    echo json_encode(['success' => true, 'folder' => $folder]);
    exit;
}

if ($provider === 'google') {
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

## 5. Basic IMAP: the connection string *is* the API

IMAP has no REST surface here. PHP's `imap_*` extension takes a reference string that encodes host, port, encryption **and folder** in one:

```php
function imapMailboxRef(array $mailbox, ?string $folder = null): string {
    $host = $mailbox['imap_server'] ?? '';
    $port = (int) ($mailbox['imap_port'] ?? 993);
    $enc  = strtolower($mailbox['imap_encryption'] ?? 'ssl');
    $folder = $folder ?? ($mailbox['email_folder'] ?: 'INBOX');

    $flags = '/imap';
    if ($enc === 'ssl')      { $flags .= '/ssl'; }    // implicit TLS
    elseif ($enc === 'tls')  { $flags .= '/tls'; }    // STARTTLS
    else                     { $flags .= '/notls'; }

    return '{' . $host . ':' . $port . $flags . '}' . $folder;
}
```

which produces `{mail.example.com:993/imap/ssl}INBOX`.

Because the folder is part of the connection string, "open the folder" and "connect to the server" are the *same call* — so a naive verifier cannot tell a wrong password from a wrong folder name. Both surface as `imap_open()` returning `false`. That is why verification connects to `INBOX` first, which always exists:

```php
// Connect against INBOX, which always exists, so a failure here is
// unambiguously credentials/TLS/extension rather than a bad folder name.
$stream = imapStreamFor($mailbox, 'INBOX');

$folders = imapListFolders($stream, $mailbox);
```

Anything that goes wrong at that point is a real connection problem, and is reported as one. Only then is the folder name matched against the server's own list.

### Listing folders is fiddlier than it looks

```php
$boxes = @imap_getmailboxes($stream, imapMailboxRef($mailbox, ''), '*');
imap_errors();  // drain the error stack so it can't leak into later output

foreach ($boxes as $box) {
    $name = (string) ($box->name ?? '');
    $brace = strpos($name, '}');
    if ($brace !== false) {
        $name = substr($name, $brace + 1);        // strip the {host:port/flags} prefix
    }
    if (function_exists('mb_convert_encoding')) {
        $decoded = @mb_convert_encoding($name, 'UTF-8', 'UTF7-IMAP');
        if (is_string($decoded) && $decoded !== '') {
            $name = $decoded;                     // IMAP's own modified UTF-7
        }
    }
    $out[] = ['name' => $name, 'delimiter' => (string) ($box->delimiter ?? '')];
}
```

Three things to know:

- **Every entry repeats the full `{host:port/flags}` prefix.** It has to come off.
- **Names are in modified UTF-7**, IMAP's own encoding. Skip the decode and a folder called `Anfragen` or `Übergabe` comes back mangled — in the one message whose entire job is to be readable.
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

Counts come from the folder that was actually selected, not a separate `STATUS`:

```php
$folderStream = imapStreamFor($mailbox, $match['name']);
$total  = @imap_num_msg($folderStream);
$unseen = @imap_search($folderStream, 'UNSEEN', SE_UID);
```

> ⚠️ **`ext/imap` is not bundled with PHP 8.4.** `imapStreamFor()` raises a specific message when `imap_open()` is missing, rather than letting it read as a connection failure. Self-hosters must enable it.

---

## 6. Gmail: labels, and the Inbox that is always ANDed in

Gmail has no folders. It has labels, a message carries several at once, and "in the Inbox" is itself just a label. So verification resolves against `users/me/labels`:

```php
$res = $get('https://gmail.googleapis.com/gmail/v1/users/me/labels');
foreach ($res['body']['labels'] ?? [] as $label) {
    if (strcasecmp((string) ($label['name'] ?? ''), $folderName) === 0) {
        $match = $label;
        break;
    }
}
```

### The part that is easy to get wrong

The obvious next move is to report `messagesTotal` from `labels/<id>`. **That would be a lie**, because of how the reader is built:

```php
// gmailGetEmails(), includes/gmail.php
$q = 'is:unread';
$labelId = 'INBOX';                                   // ← always, regardless of config
$folder = strtoupper($mailbox['email_folder'] ?? 'INBOX');
if ($folder !== 'INBOX') {
    $q .= ' label:' . strtolower($mailbox['email_folder']);   // ← an EXTRA filter
}
```

The configured folder is applied **on top of** `labelIds=INBOX`, never instead of it. FreeITSM therefore only ever collects mail that is in the Inbox **and** carries the label. A label whose mail has been archived out of the Inbox — an extremely ordinary Gmail setup — yields nothing at all.

Report the label's own total and you have rebuilt issue #77 exactly: a green "found, 42 messages" for a configuration that will collect zero. So Verify runs the reader's own query instead:

```php
$isInbox = strcasecmp($folderName, 'INBOX') === 0;
$filter  = $isInbox ? '' : ' label:' . strtolower($folderName);

$countFor = function (string $query) use ($get) {
    $url = 'https://gmail.googleapis.com/gmail/v1/users/me/messages?'
         . http_build_query(['q' => $query, 'maxResults' => 1, 'labelIds' => 'INBOX']);
    $res = $get($url);
    if ($res['code'] !== 200) {
        throw new Exception('Could not list Gmail messages (HTTP ' . $res['code'] . ').');
    }
    return (int) ($res['body']['resultSizeEstimate'] ?? 0);
};

$total  = $countFor(trim($filter));
$unread = $countFor(trim('is:unread' . $filter));
```

and when the label exists but the reader's view of it is empty, it says so rather than showing a reassuring zero:

```php
if (!$isInbox && $total === 0) {
    $labelTotal = /* messagesTotal from labels/<id> */;
    if ($labelTotal > 0) {
        $note = 'The label holds ' . $labelTotal . ' message(s), but none are in the Inbox. '
              . 'FreeITSM only reads mail that is in the Inbox AND labelled "' . $match['name'] . '", '
              . 'so archived mail carrying this label will not be collected.';
    }
}
```

> 🐛 **Known limitation, deliberately not fixed here.** The `labelIds=INBOX` hard-coding in `gmailGetEmails()` is arguably the real bug. Changing it changes *what mail gets collected*, which is a much larger blast radius than a diagnostic button, so Verify currently reports the behaviour honestly rather than altering it. If you pick this up, that is the line to change.

Note also that `label:` search treats spaces specially — a label named `Customer Support` is not matched by `label:customer support`. Verify inherits that limitation **on purpose**, because the reader has it too. A verifier that is cleverer than the reader is the #77 failure wearing a different hat.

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
- **[Mailbox authentication](Mailbox-Authentication)** · **[Basic IMAP mailboxes](Basic-IMAP-Mailboxes)**
