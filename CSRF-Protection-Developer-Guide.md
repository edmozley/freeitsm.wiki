# CSRF protection — Developer Guide

Closes **S4** from the [2026-08 security review](Security-Review-Response-2026-08). Shipped in **3.0.0**.

**Cross-site request forgery:** another website makes a signed-in person's browser send a request to FreeITSM — "add this analyst", "change this setting" — with the login cookie attached. The cookie has been `SameSite=Lax` since F7, which stops the classic cross-site form post in current browsers. It does not stop a page on a **sibling subdomain** (`www.example.com` and `helpdesk.example.com` are the same *site*), and it is not what security reviews look for. 3.0.0 adds the two standard layers.

---

## The design in one paragraph

Both checks are **central**. Nothing opts in — an endpoint is protected by being reached, and a page is protected by being rendered. That is deliberate: S4 stayed open because the obvious fix was "add a token check to 369 endpoints and a header to ~600 fetch calls", and a protection that depends on every future endpoint remembering it is not a protection.

| Layer | Where | What |
|---|---|---|
| **Origin** | `includes/csrf.php` → `csrfEnforce()`, run from `request_guard.php` | A state-changing request carrying the session cookie must say it came from this host |
| **Token** | same | A state-changing request from a **signed-in** session (analyst or portal) must carry the session's token |
| **Delivery** | `csrfStartPageInjection()` + `assets/js/csrf.js` | Every HTML page gets the token and the script in its `<head>`; the script adds the token to every same-origin request |

`request_guard.php` is required by `includes/functions.php`, so it runs on essentially every request, **after** the endpoint's `session_start()` (1044 files open the session first; the guard reads `$_SESSION` even when it was opened `read_and_close`).

## The origin check — `csrfSameOrigin()`

1. `Sec-Fetch-Site`: `same-origin` or `none` (typed, bookmarked) passes; `cross-site` fails.
2. Otherwise `Origin`, else `Referer`, compared by **host and port** to `HTTP_HOST` — and, only if that fails, to the configured public address (`publicBaseUrlSetting()`), for proxies that rewrite Host.
3. `Origin: null` fails (sandboxed frames). `same-site` without a matching Origin fails — that is the sibling-subdomain case.
4. **No header at all** passes: that is not a browser, so there is no victim cookie to abuse.

> 🔑 **The scheme is not compared.** Behind a TLS-terminating proxy without `TRUST_PROXY_HTTPS`, PHP sees `http` while the browser says `https`. An attacker cannot make a victim's browser claim this host, so host+port is the security boundary.

## The token

| | |
|---|---|
| Stored | `$_SESSION['csrf_token']`, 64 hex chars, created on first need (`csrfToken()` reopens a `read_and_close` session to save it) |
| Sent as | `X-CSRF-Token` header (fetch, XHR) · `_csrf_token` form field (plain forms) · `?_csrf=` query (`sendBeacon`, `EventSource` — neither can set headers) |
| Checked | `hash_equals`, only for state-changing methods, only when the session is signed in (`analyst_id` or `ss_user_id`) |
| Renewed | at sign-in, in `sessionPromoteToAuthenticated()` — so a token seen before login (by whoever planted the session) is worthless after it. **Not** on a password change: callers pass `false`, so the page you changed it on keeps working |

Signed-out forms (login, portal register, password reset) get the **origin** check only — there is no session worth protecting yet.

## How pages get it

`csrfStartPageInjection()` starts an output buffer for every non-API, non-cron request with a session, and inserts `csrfHeadTags()` — the `<meta name="csrf-token">` and `csrf.js` — straight after the page's `<head>`. Responses whose Content-Type is not `text/html`, or with no `<head>`, pass through untouched. The token is created **before** the buffer, while headers can still be sent.

`csrf.js` loads before every other script on the page, and wraps:

- `window.fetch` (string URLs and `Request` objects; existing headers kept),
- `XMLHttpRequest` (`open`/`setRequestHeader`/`send`),
- plain forms (a capturing `submit` listener, plus `form.submit()` and `requestSubmit()`, which fire no event),
- `navigator.sendBeacon` and `EventSource` (query string).

**Same-origin only** — the token is never sent to another site. `GET`/`HEAD` are left alone, except `EventSource`.

A page that does **not** load `functions.php` must print `csrfHeadTags()` itself — today only `auth/force_password_change.php`.

## Exempt — `CSRF_EXEMPT_PATHS`

Callers that are cross-origin by design and never use the login cookie: `api/v1/` (API key, `CORS *`), `api/external/` (agents), `api/messaging/webhook.php` (signed), `api/calendar/graph_notify.php`, the five public web-chat endpoints, `cron/`. Any request **without** a session cookie is also not checked — there is nothing to forge.

> ⚠️ Adding an endpoint that a third party calls cross-origin **with** a browser session would be refused. That is almost certainly a design smell; if it is genuinely needed, add it to `CSRF_EXEMPT_PATHS` with a comment saying how it authenticates instead.

## GETs that write

`csrfEnforce()` ignores GET. A GET that changes data must call **`csrfRequireToken()`** itself — today the five RFP Builder AI streams, which are `EventSource` and therefore GET by necessity. The S4 sweep also made the checklist-template and problem deletes POST-only (both accepted an id from the query string). Marking an email read, a knowledge view count and logout remain GET: harmless if forged.

## When a request is refused

HTTP **403**, header `X-CSRF-Refused: origin|token`, and — for the API — `{"success": false, "code": "csrf_origin" | "csrf_token", "error": "…"}`; for a plain form, a one-line page with a Back link. The token message tells the person to **reload the page**: after an upgrade, tabs opened before it have no token until they are reloaded.

## Tests and tools that call the API directly

A test or tool that forges a session and POSTs must now send the token: put `csrf_token|s:64:"<token>";` in the forged session and send `X-CSRF-Token`. A browser harness that is not a FreeITSM page borrows the token from a real page it has loaded (`meta[name="csrf-token"]`) — see `tests/report-packs-designer-live.html`.

`php tests/csrf.php` — 28 checks through the web server: token missing/wrong/right (header and field), origin cross-site/other/sibling/null/self, cookie-less and signed-out behaviour, the REST API exemption, GET, the RFP stream, page injection, and that every exempt path exists. Ten of them fail with the guard removed.

---

**See also:** [Security review response 2026-08](Security-Review-Response-2026-08) · [Round three — Developer Guide](Security-Hardening-2026-08-Round-Three-Developer-Guide) · [Issue #114 — API keys refused by our own guard](Issue-114-API-Keys-Refused-By-Our-Own-Guard)
