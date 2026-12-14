# 🔒 Five security fixes in 6.6.1

Reported privately by two people - **@BWS-Support** (four issues from a code review, [GHSA-wvg2-6j79-h353](https://github.com/edmozley/freeitsm/security/advisories/GHSA-wvg2-6j79-h353)) and **@arpitjain099** (contract terms, [GHSA-c533-738p-wrgj](https://github.com/edmozley/freeitsm/security/advisories/GHSA-c533-738p-wrgj)). Thank you both: reporting privately meant everyone running FreeITSM had the fix before the details were public. The reports sat for longer than they should have before I acted on them; once picked up, all five were fixed, tested and released the same day.

## Timeline

| Date | What happened |
|---|---|
| 4 Dec 2026 | Contract terms readable across companies - reported privately by @arpitjain099 |
| 8 Dec 2026 | Four issues found in a code review of 6.1.0 - reported privately by @BWS-Support |
| 13-14 Dec 2026 | All five confirmed against the code, fixed and tested |
| 14 Dec 2026 | Released in **[6.6.1](https://github.com/edmozley/freeitsm/releases/tag/v6.6.1)**; both advisories published; this page written |

**Affected: every version up to and including 6.6.0** (contract terms: only installs with more than one company). This is not a "6.x problem" - each of these goes back to when the feature was built.

**What to do:** upgrade. Then check the four things in the [release notes' Upgrading section](https://github.com/edmozley/freeitsm/releases/tag/v6.6.1) - internal webhooks, who uploads SCORM courses, the public web address, and (nginx only) the new course-file block.

---

## 1. A password-reset link could point at someone else's website

**What was wrong.** The reset link was built from `$_SERVER['HTTP_HOST']` - the address the request *claimed* to be for. Asking for a reset needs no sign-in, so the asker chooses that header:

```php
// api/auth/request_password_reset.php, before
$host = $_SERVER['HTTP_HOST'];
$resetUrl = $protocol . '://' . $host . $basePath . '/reset-password.php?token=' . $token;
```

Send the request with `Host: attacker.example` and the victim receives a genuine email from the service desk whose link carries a valid token to the attacker's site. A click - or a mail scanner fetching links - hands the token over.

**It was four places, not one:** the analyst reset, the portal reset, the portal sign-up confirmation and the portal's "add another email address" link (`ssBuildVerifyUrl()` / `ssBuildResetUrl()` in `includes/self_service_email.php`).

**The fix.** A link that carries a secret is only built on an address FreeITSM already trusts - `publicTrustedBaseUrl()` in `includes/public_url.php`:

```php
function publicTrustedBaseUrl(PDO $conn): string
{
    $configured = publicBaseUrlSetting($conn);
    if ($configured !== '') {
        return publicUrlWithAppPath($configured);
    }
    $origin = publicRequestOrigin();
    if ($origin === '') return '';
    $host = parse_url($origin, PHP_URL_HOST) . (parse_url($origin, PHP_URL_PORT) ? ':' . parse_url($origin, PHP_URL_PORT) : '');
    foreach (publicKnownOrigins($conn) as $known) {
        $kHost = parse_url($known, PHP_URL_HOST) . (parse_url($known, PHP_URL_PORT) ? ':' . parse_url($known, PHP_URL_PORT) : '');
        if ($kHost !== '' && strcasecmp($kHost, $host) === 0) {
            // The remembered scheme wins: a forged plain-http request must not
            // downgrade a link the administrator uses over https.
            return rtrim($known, '/') . rtrim(defined('BASE_URL') ? BASE_URL : '/', '/');
        }
    }
    return '';
}
```

1. The **[public web address](Public-Web-Address)** an administrator configured, or
2. an address an **administrator** has actually used while signed in - `publicOriginRemember()` records it from the launcher and the System page (setting `public_known_origins`, the last ten) - and only when the request arrived on that same host.

Neither: **no link is sent**, the requester sees the usual "if an account exists..." message, and the Email log says why. A missing email is a support call; a link to somebody else's site is an account takeover.

⚠️ **Why administrators only.** If any analyst's visit were remembered, an analyst could sign in with a forged Host header, get it remembered, then request a reset for an administrator - a route from analyst to administrator.

## 2. A link could get past the email cleaner

**What was wrong.** Both HTML cleaners blocked bad schemes with a block-list, after removing `\s` whitespace:

```js
// assets/js/safe-html.js, before
var value = (attr.value || '').replace(/\s+/g, '').toLowerCase();
... value.indexOf('javascript:') === 0 || value.indexOf('data:text/html') === 0
```

Browsers ignore **every** control character U+0000-U+0020 at the start of a URL, and `\s` does not match all of them (U+0001, for one). So `<a href="&#1;javascript:...">` passed the filter and ran as script when clicked - reachable by anyone who can email a monitored mailbox. Proved in Chrome: the old check kept the link, and the browser reported its protocol as `javascript:`.

**The fix - an allow-list, after removing all of them**, in both copies (`safeHtmlUrlAllowed()` in the browser, `sanitiseUrlSchemeAllowed()` in `includes/html_sanitise.php`):

```js
function safeHtmlUrlAllowed(url, kind) {
    // Every C0 control character and space removed - browsers ignore them in a scheme.
    var v = String(url || '').replace(/[\u0000- \u007F]+/g, '').toLowerCase();
    var m = /^([a-z][a-z0-9+.\-]*):/.exec(v);
    if (!m) return true;                                   // relative, #anchor, /path, ?query
    var scheme = m[1];
    if (kind === 'src') {
        if (scheme === 'data') return v.indexOf('data:image/') === 0;
        return scheme === 'http' || scheme === 'https' || scheme === 'cid' || scheme === 'blob';
    }
    return scheme === 'http' || scheme === 'https' || scheme === 'mailto' || scheme === 'tel';
}
```

A scheme nobody has thought of yet is now refused by default, which is the point of an allow-list. The server copy turned out not to be exploitable with `&#1;` (PHP's parser empties that value), but it had the same block-list shape and now has the same rule.

## 3. SCORM courses run as FreeITSM

**What was wrong.** A SCORM package is HTML and JavaScript somebody uploaded, framed on the app's own origin with `allow-same-origin`. Its code can do anything the person viewing it can. Anyone with *Manage the LMS* could upload one, so an LMS manager could act as an administrator who opened their course. The files were also served straight from `lms/content/<id>/`, readable by anyone who guessed a course number.

**The wrong turn, kept on purpose.** The first fix ran every course in a full browser sandbox (no `allow-same-origin`, a `Content-Security-Policy: sandbox` header, and a copy of the SCORM runtime injected into each page talking to the player by `postMessage`). It was secure, and it broke the SCORM standard's own sample course in two ways:

- ADL's reference API search **starts at `window.parent`** - reading anything off a cross-origin parent throws, so the course never found the runtime;
- in a sandbox **every frame gets its own anonymous origin**, so a course whose frames call each other (`parent.RecordTest()` in the sample) breaks too.

Full isolation needs a second web address for course files, which a self-hosted install does not have by default. I decided on compatibility now and an optional separate course address later.

**The fix.**

- **Uploading a package is its own permission** - `Cap::LMS_SCORM_UPLOAD`, *Upload SCORM packages* in System → Roles. Administrators hold it; nobody else does unless a role gives it. It is marked `outside_umbrella`, so *Manage the LMS* does not include it (`capExpandUmbrellas()` skips it). The Upload button is hidden without it, and the dialog says a package is code that runs as whoever opens it.
- **Course files are not public any more.** `lms/content/` is denied to the web (Apache `.htaccess`; the nginx sample returns 404). `lms/play.php/<token>/<file>` serves them, where the token is an HMAC for one learner and one course, valid 24 hours (`includes/lms_content.php`). Because the token is a folder in the path, a course's relative links to its own CSS and pictures carry it without the course knowing. Access is re-checked on every HTML page.

Proved with the real golf sample course: launch page, inner frame and API all work through the signed address.

## 4. A webhook could reach inside the network

**What was wrong.** The webhook URL was only checked for `^https?://`. *Send test* returns up to 20 kB of the reply, so an analyst who could build workflows could make the server POST to `127.0.0.1`, the LAN or the cloud metadata service, and read the answer.

**The fix is in the one transport**, so *Send test*, real deliveries, Replay and the Teams integration are all covered:

```php
    [$refused, $pin] = webhookCheckTarget($url, webhookLocalNetworkAllowed());
    if ($refused !== null) {
        return ['body' => false, 'status' => 0, 'error' => $refused, 'ms' => (int)round((microtime(true) - $start) * 1000)];
    }
    $ch = curl_init($url);
    curl_setopt_array($ch, [
        CURLOPT_RESOLVE        => [$pin],
        CURLOPT_FOLLOWLOCATION => false,   // a redirect would go somewhere never checked
        CURLOPT_PROTOCOLS      => CURLPROTO_HTTP | CURLPROTO_HTTPS,
```

- Every address the host resolves to is checked (`webhookAddressRefusal()`), and the connection is **pinned** to the checked address, so DNS cannot answer differently a moment later.
- **Never allowed:** link-local and cloud metadata (169.254.x, `fe80::`, `fd00:ec2::254`), `0.0.0.0`, multicast.
- **Only with the new setting** *System → Webhooks → Addresses on your own network* (default *Refuse them*): this server (127.x, `::1`) and private ranges (10/8, 172.16/12, 192.168/16, 100.64/10, `fc00::/7`). Installs that post to an internal tool switch it on.

The test endpoint stays on Workflow module access, because saving a workflow needs no more than that - a permission on the test button alone would have been walked round by a saved workflow. The address check is what closes it.

## 5. Contract terms could be read across companies

**What was wrong.** `api/contracts/get_contract_terms.php` checked module access only, while `get_contract.php` beside it checked the contract's company. On a multi-company install, any contract's terms could be read by id.

**The fix** - the same check as its sibling, before anything is read; out of scope reads exactly like "not found":

```php
    [$visSql, $visParams] = contractVisibilitySql($conn, (int)$_SESSION['analyst_id'], 'c');
    $vis = $conn->prepare("SELECT 1 FROM contracts c WHERE c.id = ?$visSql");
    $vis->execute(array_merge([(int)$contract_id], $visParams));
    if (!$vis->fetchColumn()) {
        throw new Exception('Contract not found');
    }
```

The rest of Contracts was swept for the same gap; the other endpoints that take a contract id already check its company (or go through `ContractsService`, which does).

---

## How it was proved

`tests/link-and-access-guards.php` - 43 checks through the real endpoints on a test install (see [Developer Tests - Security](Developer-Tests-Security)). With **controls**: the old contract endpoint, put back, returns another company's term; the old browser check keeps the `&#1;javascript:` link. It makes two temporary ZZ companies on a single-company install and removes everything it changes.

## Files

| | File | What |
|---|---|---|
| 🔴 | `includes/public_url.php` | `publicTrustedBaseUrl()`, `publicOriginRemember()`, `publicKnownOrigins()` |
| 🔴 | `api/auth/request_password_reset.php`, `includes/self_service_email.php` (+ 3 portal endpoints) | links built on the trusted address; `ssTokenLink()` |
| 🔴 | `assets/js/safe-html.js`, `includes/html_sanitise.php` | scheme allow-lists |
| 🔴 | `includes/webhook_delivery.php`, `api/workflow/save_delivery_settings.php`, `system/webhooks/index.php` | address check + pin; the setting |
| 🔴 | `api/contracts/get_contract_terms.php` | company check |
| 🟡 | `includes/lms_content.php`, `lms/play.php`, `lms/content/.htaccess`, `deploy/nginx/freeitsm.conf` | signed course-file serving |
| 🟡 | `includes/capabilities.php`, `lms/settings/manifest.php`, `api/lms/courses.php`, `lms/index.php` | the upload permission, `outside_umbrella` |
| 🟢 | `index.php`, `system/index.php` | remember the administrator's address |
| 🟢 | `tests/link-and-access-guards.php`, `tests/msteams-alerts.php` | proof |

## Related

- [Public web address](Public-Web-Address) · [Webhooks](Webhooks) · [LMS](LMS) · [Roles and permissions](Roles-and-Permissions)
- [Five security fixes in 6.6.0](Security-Fixes-6-6-0) · [Code traps](Code-Traps)
