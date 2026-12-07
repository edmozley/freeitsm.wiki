# Browser Extension — Developer Guide

How the toolbar extension talks to FreeITSM, what the endpoint does that the in-app one does not, and the trap that comes with having a second consumer of the same data.

Setup and day-to-day use are in [Browser Extension](Browser-Extension).

---

## 1. Shape

A **Manifest V3** extension, checked into the main repo under `browser-extension/`, so it ships with the server it talks to and cannot drift out of step with it.

| File | Role |
|---|---|
| `browser-extension/manifest.json` | MV3 manifest. Permissions are `storage` and `alarms` only; `connected.html` is web-accessible (Connect) |
| `browser-extension/background.js` | Service worker — polls on an alarm, computes the badge |
| `browser-extension/popup.js` (with its `.html` and `.css`) | The dropdown summary |
| `browser-extension/options.js` (with its `.html`) | Server URL, **Connect**, Show (`scope`), paste-a-key fallback, poll interval |
| `browser-extension/connected.js` (with its `.html`) | The end of Connect: checks the state, stores the key (1.2.0) |
| `browser-extension/icons/` | 16 / 32 / 48 / 128px |

Server side: **`api/watchtower/get_dashboard_ext.php`** (the summary), and since 6.1 the personal keys -

| File | Role |
|---|---|
| `includes/extension_keys.php` | **The rules**: `extAuthenticate()` (every request), `extMayConnect()`, `extCreateKey()`, `extRevokeKey()`, `extStampAgentUse()`, the policy and the grace date |
| `watchtower/connect.php` | The **Allow** page Connect opens |
| `api/watchtower/extension_keys.php` | The signed-in analyst's own connections: connect, list, revoke |
| `api/system/browser_extension.php`, `system/browser-extension/index.php` | System → Browser extension (admin): who may connect, every connection, the old-keys banner |
| `system/preferences/index.php` (Browser extension section) | Your connections, Remove, make a key to paste |
| `api/external/*/submit/index.php` | The three inventory endpoints - each calls `extStampAgentUse()` |

---

## 2. The endpoint, and why it is not the in-app one

Both return the same payload from the same function. They differ entirely in how they decide who is asking.

| | `api/watchtower/get_dashboard.php` | `api/watchtower/get_dashboard_ext.php` |
|---|---|---|
| Authentication | PHP session | `Authorization:` header - a personal key (`extension_keys`, by hash) or, for a grace period, an old `apikeys` key - `extAuthenticate()` |
| Rate limited | no | **yes** — 60/min per key, configurable (personal keys count on their own row) |
| CORS | n/a | handles `OPTIONS` preflight |
| Company scoping | the signed-in analyst | **the key's analyst**, and `?scope=mine|team|all` for a personal key (an old key is always `all`) |

That last row is the one to preserve. The Knowledge card is scoped to what its analyst may see:

```php
$scope = WT_SCOPE_ALL;
if ($auth['kind'] === 'personal' && wtScopeIsValid((string)($_GET['scope'] ?? ''))) $scope = (string)$_GET['scope'];
$data = getWatchtowerData($conn, (int)$auth['analyst_id'], $scope);
```

An external dashboard is not a reason to widen what a key can see.

### Rate limiting fails open, deliberately

If the `api_rate_limits` write throws, the request is allowed through rather than rejected:

```php
} catch (PDOException $e) {
    // If rate limiting fails, allow the request through
    $requestCount = 0;
}
```

A broken counter should not take a working dashboard down with it. Note this is a *throughput* control, not an authorisation one — the key check above it fails **closed**.

`X-RateLimit-Limit`, `-Remaining` and `-Reset` are sent on every response, including rejections, and old windows are swept on each request rather than by a cron job.

---

## 3. 🔴 The trap: a second consumer of a shared payload

This is the reason the page exists.

Both endpoints call `getWatchtowerData()`. **Change its output shape and you change the extension**, which lives in a different folder, is written in a different language, and is not exercised by anything you are likely to be looking at.

It has already happened. A pass that fixed [hardcoded status names](Configurable-Lookups-Developer-Guide) in Watchtower changed `morning_checks.statuses` from a map keyed by status name to a list, and removed `tickets.open` and `tasks.todo` in favour of `total_open` and `by_status`. The dashboard was updated. The extension was not — so its ticket figure and its badge silently went to zero.

**The check that missed it** was a grep for other callers of `api/watchtower/get_dashboard.php`. The extension uses the `_ext` endpoint, so the grep came back clean and the conclusion — *"Watchtower is the only consumer"* — was wrong.

> **Before changing the payload, grep for `getWatchtowerData` — not for the endpoint filename.** There are two callers and there always have been.

### The rule that came out of it

The extension had also inherited the original faults: its badge counted a morning-check status called `'Fail'`, a name FreeITSM has never shipped, so a morning where every check failed added **nothing** to the badge and never turned it red. The popup summed tickets called *Open*, *In Progress* and *On Hold*, and tasks called *To Do* and *In Progress*.

Three consumers, each deriving the same rule, each getting it wrong the same way.

So the rule is computed **once, server-side**, and everything reads the answer:

```php
'attention_count' => $mcAttentionCount,   // checks in a status that needs attention
```

> **If a rule has more than one consumer, compute it where the data is.** Three copies of a rule is how all three came to be counting a status that did not exist.

---

## 4. 📁 The payload keys the extension reads

Break one of these and the badge or popup goes quiet rather than erroring.

| Key | Used by | Notes |
|---|---|---|
| `tickets.urgent_high` | badge, popup | |
| `tickets.unassigned` | badge, popup | |
| `tickets.total_open` | popup | Replaced `open + in_progress + on_hold` |
| `tickets.by_status` | popup | Names the busiest open status |
| `changes.unapproved` | badge, popup | |
| `changes.in_progress_today` | popup | |
| `changes.upcoming_7d` | popup | |
| `service_status.active_incidents` | badge, popup | |
| `contracts.expiring_30d` | badge | |
| `knowledge.overdue_reviews` | badge | |
| `morning_checks.not_started` | badge, popup | |
| `morning_checks.total_checks` | badge, popup | |
| `morning_checks.completed_today` | popup | |
| `morning_checks.attention_count` | badge, popup | Replaced `statuses['Fail']` |
| `tasks.overdue` | badge, popup | |
| `tasks.due_today` | badge, popup | |
| `tasks.total_open` | popup | Replaced `todo + in_progress` |

A quick assertion of the whole list is worth running after any payload change — fetch the endpoint and confirm every path above is present, rather than trusting that the one you edited was the only one.

---

## 5. What the popup may and may not claim

The popup shows text as well as numbers, and the same discipline applies as on the dashboard.

- It says **"all completed"**, never *"all passed"* — nothing in FreeITSM records which morning-check status is a pass.
- It **names your busiest open ticket status** rather than assuming one is called *In Progress*, which may not exist and may not be the interesting one.
- Status names now reach the popup and are written into `innerHTML`, so it has an `escapeHtml()`. They are free text typed by an administrator on a server the extension is pointed at, and are escaped rather than trusted.

---

## 6. Testing it without loading an extension

`browser-extension/popup.js` and `browser-extension/background.js` are plain scripts, so they can be parse-checked in a browser with a stubbed `chrome` object:

```js
window.chrome = { runtime:{…}, storage:{ local:{get(){},set(){}} },
                  action:{ setBadgeText(){} }, alarms:{ create(){}, onAlarm:{addListener(){}} } };
```

Load both with a `<script src>` and assert `onload` fires and no `SyntaxError` reaches `window.onerror`. That catches the failure that matters most — a script that does not parse defines nothing at all, and the badge simply never updates.

For behaviour, call the endpoint directly with a real key and check the payload keys in §4. The extension itself adds only polling and rendering on top of that.

---

## 7. Personal keys and Connect *(6.1, extension 1.2.0)*

Design and decisions: [Browser extension - design](Browser-Extension-Design).

### Two kinds of key, told apart by their prefix

```php
// includes/extension_keys.php - extAuthenticate()
if (str_starts_with($key, EXT_KEY_PREFIX)) {          // 'fext_' - a personal key
    $st = $conn->prepare('SELECT id, analyst_id FROM extension_keys WHERE key_hash = ? AND active = 1');
    $st->execute([hash('sha256', $key)]);
    ...
    if (!extMayConnect($conn, (int)$k['analyst_id'])) return $refuse('Your FreeITSM administrator has not allowed you ...');
```

- **Personal keys** (`extension_keys`): `fext_` + 48 hex, made by `extCreateKey()` for the signed-in analyst only. **Only the SHA-256 is stored**, with the last four characters (`key_hint`) to tell them apart. `extMayConnect()` runs on **every** request - active, Watchtower access, and the policy - so deactivating someone, removing Watchtower, unticking them or choosing *Nobody* stops their extension at its next poll. Rate limit: counted on the key's own row (`rate_window`, `rate_count`), because `api_rate_limits.apikey_id` has a foreign key to `apikeys`.
- **Old Software keys** (`apikeys`) open the summary only until `extension_legacy_keys_until` (set to today + 30 days the first time it is asked - so each install gets the full grace from its own upgrade), and **never** once `agent_used_datetime` is set. The three inventory endpoints set it:

```php
// api/external/software-inventory/submit/index.php (and device-manager, system-info)
require_once '../../../../includes/extension_keys.php';
extStampAgentUse($conn, $authKey);   // never throws, never stops the report
```

TRAP: any new endpoint that accepts an `apikeys` key for an agent must call `extStampAgentUse()` - an agent's key that is never stamped keeps opening the summary. TRAP: before Database Verification the columns are missing and an old key works as it did (`extKeysReady()`); the upgrade notes ask for Verification.

### Who may connect - `extension_connect_policy`

| Value | Meaning |
|---|---|
| `allowed` *(default)* | only analysts with `analysts.extension_access = 1` (ticked on System → Browser extension) - an administrator used to hand the keys out |
| `anyone` | anyone with Watchtower access |
| `nobody` | off; every key refused |

Every change is logged to `system_logs`: `extension_policy` (before and after), `extension_connected`, `extension_revoked`.

### The Connect round trip

1. `options.js`: asks for the server origin (first `await` in the click - TRAP, the permission prompt needs the gesture), stores `pendingConnect = {state, serverUrl, scope, at}` in `chrome.storage.local`, opens `<server>/watchtower/connect.php?return=<chrome.runtime.getURL('connected.html')>&state=...&browser=Chrome|Edge`.
2. `watchtower/connect.php`: behind sign-in (the login keeps the address). 🔴 `return` must match `^(chrome-extension|extension|moz-extension)://[A-Za-z0-9-]{8,64}/connected\.html$` - never a web page - and `state` `^[A-Za-z0-9_-]{16,128}$`. An extension id not in `EXT_PUBLISHED_IDS` gets a warning naming it (another extension in the same browser could open the link). **Allow** POSTs `{action: connect}` to `api/watchtower/extension_keys.php` (CSRF through `csrf.js`) and goes to `return#key=...&state=...`.
3. `connected.js`: clears the fragment from history, accepts only if `state` matches `pendingConnect` and it is under 30 minutes old, checks the key's shape, stores `serverUrl`, `apiKey`, `scope` in `chrome.storage.sync` and asks the service worker to refresh.

The key travels in the URL **fragment**, which the browser never sends to a server. `connected.html` is in `web_accessible_resources` - without that a web page cannot navigate to it.

### What the extension shows

- 403 bodies carry the reason (`error`) - an agent's key, a shared key past its date, not allowed, removed - and 1.2.0 shows it; 1.1.0 shows "Invalid or revoked API key."
- `legacy_key_until` in the payload (old keys only) → the popup's yellow line.
- `key_kind` (`personal` / `legacy`) and `scope` are echoed for checking.

### Tests

`tests/browser-extension-keys.php` (41 checks) - see [Developer tests - Integrations](Developer-Tests-Integrations#testsbrowser-extension-keysphp).

---

## 8. Cards described by FreeITSM *(6.1, extension 1.2.0)*

`get_dashboard_ext.php` adds `ext_cards` (and `about`) to the payload; an older extension ignores them, and on an older FreeITSM the extension finds no `ext_cards` and draws its own nine cards - so both directions keep working.

```php
// api/watchtower/get_dashboard_ext.php - in the reader's language (their Preferences choice, else the browser's)
$data['ext_cards'] = wtExtCards($conn, $data, $scope, (int)$auth['analyst_id']);
$data['about'] = ['freeitsm_version' => FREEITSM_VERSION, 'analyst' => ..., 'scope' => $scope];
```

`includes/watchtower_extension_cards.php` builds each card from **the same payload** as the Watchtower page - never a second query - in `wtCardOrder()`, leaving out cards hidden in Watchtower -> Settings, switched off, or for a module the reader cannot open. One `wtExt*()` per card mirrors that card's `render*()` in `watchtower/index.php`, with the same links ([Watchtower links](Watchtower-Links-Developer-Guide)). **TRAP:** change a count or link on one and change it on the other.

```
card   = {id, title, link, dot: red|amber|green, metrics: [...], lines: [...]}
metric = {value, label, tone: red|amber|green|muted|plain, colour: ?#hex, link: ?path}
line   = {text, tone: red|amber|green|blue|neutral, link: ?path, time: ?UTC, all_day}
```

- Text is plain (`wtExtText()` strips the `<strong>` some Watchtower strings carry); the popup writes it escaped.
- Links are **paths** from the install's root (`tickets/?status_id=3`). The popup's `openInFreeITSM()` refuses anything with a scheme, `//` or a backslash, so a link can only open the user's own server.
- Calendar times are sent in UTC and shown in the browser's clock.
- The badge still counts from the old payload keys (`computeAttentionCount()` in `background.js`), so it is the same on every FreeITSM version.
- Settings -> **Cards**: a tick list built from the last `ext_cards` received; unticked ids are kept in `chrome.storage.sync.hiddenCards`.
- **The bell** (`bell` in the payload, `renderBell()` / `toggleBell()`): `NotificationsService::unreadCount()` and `listFor(..., 20)` - the header bell's own read - title, body (plain, 240 characters), ref, link, when, unread, count. **Personal keys only**: an old shared key belongs to its maker, and their bell must never reach everyone sharing it (TRAP). Read-only - nothing is marked read.
- **Talk** (`openTalk()`): shown when `about.talk` (`talkAllowed()` for the key's analyst) - `chrome.windows.create({url: <server>/talk/, type: 'popup', width: 440, height: 720})`. It opens FreeITSM's own Talk page with the person's normal sign-in; the extension key never asks Talk anything, so the key stays read-only. A Talk built into the extension (the side panel) would need its own design: what the key may do, a tick, the Allow page's wording.
- The icon bar: `openDashboard`, `openSettings`, `openHelp` (the user wiki page), `openAbout` (`toggleAbout()` - versions, server, `about.analyst`, `key_kind`, `scope`).

Tests: `tests/browser-extension-keys.php` also checks the cards (a link on every card, Tickets' links, no HTML, links are paths only, About, German titles).

---

## 9. The cards' third reader: the AI tool `alerts_now` *(after 6.1.0, MCP expansion Wave 3)*

"Is anything on fire?" through Talk or an MCP key reads `wtAlertsNow($conn, $analystId, $scope)` (`includes/watchtower_extension_cards.php`): `getWatchtowerData()` -> `wtExtCards()` -> only the lines whose `tone` is `red` or `amber`, red first. So the AI answers with **exactly** the lines the extension and the Watchtower page show - a new card or a changed threshold reaches all three at once.

```php
$cards = wtExtCards($conn, getWatchtowerData($conn, $analystId, $scope), $scope, $analystId);
foreach ($cards as $c) {
    foreach ($c['lines'] ?? [] as $l) {
        if (in_array($l['tone'], ['red', 'amber'], true)) $out[] = ['card' => $c['title'], 'text' => $l['text'], 'tone' => $l['tone']];
    }
}
```

> ⚠️ **TRAP:** Watchtower counts by the **analyst** - their active company, as the header's switcher last left it (`wtCompanyClause()` -> `ticketTenantFilter()`), and their departments - not an API key's narrower company list. So `alerts_now` is **not** `company_safe`: it is never offered to a key limited to some companies, nor in Talk to an analyst who sees only some companies. The card lines carry counts and names of priorities, projects and services, never a ticket's subject.

`whose` is Watchtower's own switch (`all`, `mine`, `team`). Tests: [`tests/mcp-watchtower-tools.php`](Developer-Tests-Integrations#testsmcp-watchtower-toolsphp) - the tool's lines equal the cards' red and amber lines, before and after a ZZ urgent ticket.

## Related pages

- **[Browser extension](Browser-Extension)** — installing and configuring it
- **[Watchtower](Watchtower)** — the dashboard it mirrors
- **[Watchtower settings — Developer Guide](Watchtower-Settings-Developer-Guide)** — the settings that shape the payload
- **[Never identify a lookup row by its name](Configurable-Lookups-Developer-Guide)** — the fault the extension inherited
- **[REST API](REST-API)** — the keys, and the rate limiter it shares
