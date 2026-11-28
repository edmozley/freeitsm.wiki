# Self-Service Developer Guide

How to extend the portal without breaking it. Every trap below is one that **actually bit** — several of them shipped.

---

## 1. 📁 The files you will touch

Adding a page to the portal touches the **same handful of places every time**.

Colour key: 🖥️ page · 🧩 chrome · 🔌 API · ⚙️ shared logic · 🗄️ schema · 🌍 i18n · 📄 docs

| 🎨 | File | What you do there | Skippable? |
|---|---|---|---|
| 🖥️ | `self-service/<page>.php` | the page: `$pageTitleKey`, `$activeNav`, `$pageData`, `$pageStyles`, `$pageScripts`, then include header + footer | Never |
| 🧩 | `self-service/includes/header.php` | **one entry** in the nav array | Never — it's the only place nav exists |
| 🔌 | `api/self-service/<verb>_<thing>.php` | the endpoint(s), gated on `$_SESSION['ss_user_id']` | Never |
| ⚙️ | `includes/<shared>.php` | any rule shared with the analyst side — put it here, not in both | Only if the rule is genuinely portal-only |
| ⚙️ | `includes/knowledge/portal_reader.php` | **use it** if your page touches knowledge articles — never re-derive the scope | Never, if you list or open articles |
| ⚙️ | `includes/ticket_recordings.php` | **use it** to attach a pending screen recording — never re-implement the ownership guard | Never, if you claim recordings |
| 🎨 | `assets/js/screen-recorder.js` + `self-service/includes/record-modal.php` | offer screen recording: set `$needsRecorder = true`, include the partial, call `ScreenRecorder.init({onClaimed})` | Only if the page has nothing to record for |
| 🗄️ | `database/freeitsm.sql` **+** `includes/db_verify_schema.php` | new columns, in **both** | Never — a drift guard fails loudly if they disagree |
| 🗄️ | `includes/db_verify_indexes.php` | regenerate with `scripts/gen_db_verify_indexes.php` — don't hand-edit | Only if you added an index |
| 🌍 | `lang/en/self-service.php` **+** `lang/pt-BR/self-service.php` | every string, **in the same commit** | Never — EN-only keys drift silently |
| 🎨 | `assets/css/self-service.css` | anything shared between pages | Only if it's genuinely page-specific |
| 📄 | `CHANGELOG.local.md`, `README.md`, this wiki | log it | Never |

### What you *don't* touch

**The nav.** It's one array in `header.php`. If you find yourself editing four pages to add a link, stop — that's the pre-#885 layout, and the whole point of the shared chrome was to end it.

---

## 2. 🔑 The rules

### 2a. The requester is not an analyst

They are **different id spaces**. `users.id` and `analysts.id` overlap numerically and mean entirely different people.

| | Analyst | Requester |
|---|---|---|
| Table | `analysts` | `users` |
| Session | `$_SESSION['analyst_id']` | `$_SESSION['ss_user_id']` |
| Context | `ActorContext::fromSession()` | **not usable** — it reads the analyst session |

> 🔴 **The one that nearly shipped.** `form_submissions.submitted_by` has **no foreign key** and every reader `LEFT JOIN`s it to `analysts`. Writing a requester's id there would have silently attributed a customer's request to whichever analyst shared that number. The fix was a **separate column** (`submitted_by_user_id`), not a shared one.
>
> Before you store "who did this", ask **which id space** the column means. If a reader joins it to `analysts`, a requester's id does not belong in it.

### 2b. Scope is derived on the server, never accepted from the request

Two things decide what a requester may see, and **neither is a parameter**:

| Scope | Where it comes from |
|---|---|
| **Audience** (knowledge) | hard-coded to `Audience::CUSTOMER` inside `portalKnowledgeScope()` |
| **Company** | looked up from `users.tenant_id` (the session holds only `ss_user_id`) |

Whoever is asking does not get to declare how trusted they are. The web chat reader (`includes/webchat/ai.php`) set this rule; the portal follows it.

### 2c. A visibility rule gets written **once**

Reading an article in the portal means satisfying three conditions at the same time:

```
published AND not archived      — the article is live
AND audience >= customer        — it is meant for customers
AND (their company OR shared)   — it belongs to them
```

That was copy-pasted across two endpoints. Adding a third copy for the dashboard's popular list is what forced it out into **`includes/knowledge/portal_reader.php`**:

```php
require_once '../../includes/knowledge/portal_reader.php';

$userTenantId     = portalUserTenantId($conn, $userId);
[$where, $params] = portalKnowledgeScope($conn, $userTenantId, 'a');
// then append your own conditions, in the same param order
```

> 🔑 **Duplicated scope is the dangerous kind of duplication.** Nothing *breaks* when the copies drift — one of them just quietly starts showing more than it should. There is no failing test for that; there's a support ticket six months later.

`portalKnowledgeScope()` exists to make the next two traps unreachable rather than merely documented.

#### Trap 1 — knowledge scoping is *inverted*, and this has bitten twice

| Module | `tenant_id IS NULL` means |
|---|---|
| tickets, assets, changes | unassigned → treat as the **Default company's** |
| **knowledge_articles** | **shared with EVERY company** |

```php
// ✅ correct for knowledge
[$sql, $params] = knowledgeTenantFilterForCompany($conn, $userTenantId, 'a');

// ❌ makes every shared article vanish for a non-Default company
[$sql, $params] = activeTenantFilter(...);
```

#### Trap 2 — published ≠ visible

Archiving an article does **not** unpublish it. Check **both**:

```sql
is_published = 1 AND (is_archived = 0 OR is_archived IS NULL)
```

Omitting the archive half is exactly how deleted articles once reached anonymous web chat visitors.

#### The audience is not a parameter

`Audience::CUSTOMER` is **hard-coded inside** `portalKnowledgeScope()`, not passed in. Whoever is asking does not get to declare how trusted they are — the same rule the web chat reader (`includes/webchat/ai.php`) follows.

### 2d. `ORDER BY` cannot take a bound parameter

Which means anything user-supplied that reaches it is injection. Sort options are a fixed **allow-list**, matched to a literal:

```php
$order = ($sort === 'popular') ? 'a.view_count DESC, a.title ASC' : 'a.title ASC';
```

Not a whitelist of *characters*, not an escape — a `switch` over strings **you** wrote.

### 2e. The same rule twice, applied to something other than reads

2c is about *visibility*. The identical argument holds for any rule where a drifted copy fails **silently in the permissive direction** — and the second one in the portal is claiming a screen recording:

```php
// includes/ticket_recordings.php — the ONLY place this is written
WHERE id IN (…) AND ticket_id IS NULL AND recorded_by_user_id = ?
```

Both halves matter: `ticket_id IS NULL` stops a recording being lifted off an existing ticket, `recorded_by_user_id` stops one user claiming another's pending upload. Recording ids are sequential and guessable, so that clause **is** the access control.

A second copy of it in the reply endpoint would not have failed a test when it drifted. It would just have started letting a little more through.

> Ask of any new shared rule: **if the two copies disagree, does anything break?** If the answer is "no, one of them just permits more", it must be written once.

### 2f. Return "not found", never "forbidden"

Apply the scope **in the query**, so an item the requester may not see is indistinguishable from one that doesn't exist. Every portal endpoint returns the same flat *not found* — no existence oracle.

### 2g. Hiding a link is not enforcement

If a thing has a URL, the **URL** must enforce the rule — not just the listing that links to it.

Attachment ids are sequential and trivially guessable. `get_attachment.php` therefore applies the privacy policy **independently** of `get_ticket_detail.php`. Omitting a link while the URL still serves the file is decoration.

### 2h. Fail closed on identity, fail *open* on visibility ambiguity

These pull in opposite directions and both are deliberate:

- **Identity / permission** — unknown means **no**. A new form isn't in the catalogue; a new article is `internal`.
- **Message visibility** — genuinely undecidable means **show it**. A message with no recipients recorded stays visible, because hiding an analyst's real reply leaves the customer believing nobody answered, which is worse than showing them a forward.

The strict direction is something an admin **chooses**, never something the code guesses.

---

### Who may sign up

*5.12.0. The user's view: [Self-Service Portal § Who may sign up](Self-Service-Portal#who-may-sign-up-5120).*

One rule, in `includes/portal_registration.php`, asked from three places:

```php
[$verdict, $why] = portalRegistrationDecision($conn, $email, $existingRow);   // ['ok'|'pending'|'refuse', reason]
```

1. An account an administrator already decided keeps it (`users.portal_approval`: `approved` / `declined` / `pending`).
2. An existing account with a company (`tenant_id` not NULL) -> `ok`, reason `company_known`.
3. The domain is on `self_service_registration_domains`, or (`self_service_registration_company_domains` on) in `tenant_domains` and not freemail -> `ok`.
4. Otherwise `self_service_registration_unapproved`: `pending` (default; anything unrecognised reads as this) or `refuse`.

| Where | What it does with the answer |
|---|---|
| `api/self-service/register.php` | `refuse` -> refused **before** a token is parked, so no email goes out; logged. The limits are counted first (`portalRegistrationThrottle()`, 429) |
| `self-service/verify-email.php` | `pending` -> the account is made (the mailbox is now proven), `portal_approval = 'pending'`, logged, administrators belled, **no session**. `ok` -> logged as `approved`, signed in as before |
| `api/self-service/reset_password.php` | Only for a **first** password (`password_hash` empty): `pending` -> password set, held; `refuse` -> token spent, nothing set. Every other reset is untouched |
| `api/self-service/request_password_reset.php` | The limits only - over them is the same silent success as everything else there |

**The gate is `requesterIsActive()`** (`includes/functions.php`), which every portal sign-in path already asked for "marked as left" (password, TOTP, OIDC, `self-service/includes/auth.php`, help-centre documents). It now also answers no for `pending` / `declined`; `requesterPortalHold()` says which, for the message. So a new sign-in route that calls `requesterIsActive()` - as it must - gets the hold for free.

- **TRAP: `requesterPortalHold()` swallows a query error as "not held".** Before Database Verification adds the column, every portal user would otherwise be locked out by the upgrade itself.
- **TRAP: the record never blocks.** `portalRegistrationLog()` catches everything - a missing table must not stop a sign-up that is otherwise fine.
- **One refusal message.** "We can't create a portal account for this address" whatever the reason; it says nothing about the domain list.
- **The bell** is `portal.registration_pending`, `admin_only`, entity `portal_registration` id 1 - so a busy morning coalesces into one row with a count, as `help.unanswered` does. It links to `system/security/#portal-registrations`.
- **Deciding**: `api/system/portal_registrations.php` (administrators only, CSRF on POST) -> `portalRegistrationDecide()`. Approve may set the company, checked with `analystCanAssignTenant()`. The decision is written on the latest undecided `pending` attempt, so the record reads "held, then approved by X".
- `portal_registration_attempts.decided_by` is on the `analystReferenceRegistry()` as history.
- Test: `tests/portal-registration.php` (52 checks, through the real endpoints on a test install).

## 3. 🪤 The traps

### The nowdoc trap

`$pageScripts` is built with a **nowdoc** (`<<<'JS'`) so JS template literals (`${...}`) survive PHP. The cost: **PHP tags inside it are not executed** and reach the browser verbatim.

```php
$pageScripts = <<<'JS'
const TICKET_ID = <?php echo $ticketId; ?>;   // ❌ emitted literally
JS;
```

That stray `<` is a syntax error **at the top of the block**, so the *entire* page's JavaScript fails to parse — no functions defined, nothing runs. It shipped like that for two releases on `ticket.php`, showing only "Loading ticket…" and a lone `SyntaxError`.

```php
$pageData = ['ticketId' => $ticketId];        // ✅ PHP side
// …then in the nowdoc:
const TICKET_ID = window.PAGE.ticketId;
```

`footer.php` now emits a `console.error` if a raw PHP tag ever appears in `$pageScripts` again.

### Verifying a page actually works

> **Rendered markup is not proof the JavaScript ran.** Grepping the HTML for your new function names finds them happily inside a script block the browser never parsed.

Parse-check what the browser actually receives:

1. `curl` the rendered page with a portal session
2. Extract the real inline `<script>` (don't retype it — extract it)
3. Wrap it in a harness with stubs (`window.PAGE`, `window.t`, `API_BASE`) and `window.onerror`
4. Run headless Chrome `--dump-dom`, assert no error **and** that each function is `typeof === 'function'`
5. **Add a negative control** — re-break it and confirm the harness fails. A test never proven to fail proves nothing

### Theming: the shared stylesheet is only half the job

`self-service.css` being tokenised does **not** mean the portal is themed. Each page carries its own `$pageStyles`, and those are separate — which is how the portal shipped with a dark background and white cards sitting on it.

Use the tokens (`--surface`, `--surface-hover`, `--text`, `--text-muted`, `--border`, `--ss-accent`, `--danger-*`, `--success-*`) and check every `var(--x)` exists in `theme.css`. **A phantom token fails silently to its fallback and looks like it worked.**

Pre-auth pages (`login`, `register`, `verify-email`) are **light-only by necessity** — the palette lives on the user record.

### Layout: three ways the portal has broken

**Someone else's stylesheet may own your prefix.** `user-menu.php` emits its `<style>` block *after* the page's, and it owns `ss-`. A page that reused that prefix got its rules overridden — an `.ss-msg { display: none }` from the menu rendered a whole ticket thread blank. `tickets.php` uses `tk-`.

> Found by measuring `getComputedStyle()` **in the browser**, not by reading CSS. Reading tells you what a rule says; only the browser tells you which rule won.

**Full height is a flex chain, not arithmetic.** `calc(100vh - 330px)` is a guess that's wrong at every window size but one. Use `display: flex` end to end and put **`min-height: 0`** on every ancestor — without it a flex child will not shrink below its content and the chain silently breaks at that link.

**Specificity beats intent.** The base rule is `body.portal-app .portal-layout`. A page overriding with bare `.portal-layout` loses, and the symptom is subtle — padding quietly returning — rather than obvious.

### Letting an app-shell page scroll: the New ticket "Main form"

`new-ticket.php` is an app shell - it fills the viewport and the editor takes the slack - but with **Tickets -> Settings -> Custom fields -> Where the portal asks these questions** set to *In the main form* (`ticket_portal_field_ask = main`, 4.9.0, #218 part C) it has to scroll instead. Three things from that work apply to any portal page that wants the same:

- **A body class has to be decided before `header.php` is included**, because the header prints `<body class="...">` from `$bodyClass`. `new-ticket.php` reads the setting at the top, starting the session and loading `config.php` itself in the same order the header does.
- **There are two height locks, not one.** `self-service.css` has `body.portal-app { height: 100vh; overflow: hidden; }`, and the page has its own `body.portal-app .portal-layout { height: calc(...); overflow: hidden; }`. Releasing only the layout let it grow while the body clipped it, so nothing below the fold could be reached.
- **Check it in a window shorter than the page.** Every screenshot of that bug was taken in a window tall enough to hold the whole form, so none of them showed it.

The full write-up - the setting, the shared question markup, the `auto auto 1fr` grid, the editor's `min-height` and `align-self: stretch`, two questions to a row, and the 900px reset - is [Portal questions in the main form - Developer Guide](Portal-Questions-In-Main-Form-Developer-Guide).

### Untrusted HTML

Anything a customer can see that someone else wrote goes through **`safeHtmlFragment()`** (`assets/js/safe-html.js`) — email bodies and knowledge articles alike.

> Stripping `<script>` is **not** enough. Scripts genuinely don't execute via `innerHTML`, but `<img src=x onerror=…>` fires the moment it's inserted, and Shadow DOM isolates CSS, not script execution.

**Never write a second copy.** One cleaner serves the inbox and the portal, because a security control kept in two places drifts — and it already had, leaving the inbox exposed after the portal was fixed.

How it cleans: the HTML is parsed in an **inert `DOMParser` document** (nothing executes during parsing), then dangerous tags, **every inline event handler** and `javascript:` / `data:text/html` URLs are stripped before the result is inserted. Callers fail closed to inert escaped text if the cleaner isn't loaded.

The *other* direction — what a requester writes — is handled on the way **in**: the compose editor's HTML goes through the server-side allow-list (`sanitiseUserHtml()`), while a portal *reply* is stored escaped (`nl2br(htmlspecialchars())` in `reply_ticket.php`), because it is echoed into the analyst's reading pane and quoted into outbound email.

### Honour `body_type`

Chat channels store the sender's message verbatim as `'text'`. Escaping it beats cleaning it: there's no cleaner to outsmart when nothing is parsed as markup. Any new endpoint returning a message body must select `body_type`, or the protection is inert.

### A feature nobody can reach isn't shipped

Twice now, something was built correctly and was unusable:

- **Dark mode** read a preferences table keyed by `analyst_id`. Portal users have none, so they could only ever get the default — a dark mode nobody could turn on.
- **Portal knowledge** launched against an audience rung where every article defaults to `internal`, so it was an empty page until a **bulk publish** tool existed.

Before calling it done: *can a real user actually get to this, with the data they actually have?*

### Claims in comments go stale

The `customer` audience rung was documented — in `audience.php` **and** in the editor UI — as *"nothing reads this yet"*. Both became false the moment the portal started reading it.

If you write "nothing does X yet", you've made a promise to update it when something does.

---

## 4. 🔍 Checking your work

```bash
# stray PHP tags in a nowdoc (must be 0)
curl -s -b "PHPSESSID=$SID" "http://localhost/freeitsm-app/self-service/<page>.php" | grep -c '<?php'

# every var(--x) used in the portal exists in theme.css
grep -ohE 'var\(\s*--[a-z0-9-]+' self-service/*.php assets/css/self-service.css | sort -u

# i18n parity
php -r '$en=require "lang/en/self-service.php"; $pt=require "lang/pt-BR/self-service.php";
        var_dump(array_diff_key($en, $pt));'
```

And always pair a *"cannot do X"* assertion with a **positive control** — proving the guard refuses is worthless if the same call would have failed anyway.

## See also

- [Self-Service Portal](Self-Service-Portal) · [Portal Help Centre](Portal-Help-Centre) · [Portal Request Catalogue](Portal-Request-Catalogue) · [Portal privacy](Portal-Privacy)
- [Portal questions in the main form - Developer Guide](Portal-Questions-In-Main-Form-Developer-Guide) - the New ticket page's scrolling *Main form* layout
- [Multi-Tenancy Developer Guide](Multi-Tenancy-Developer-Guide) — the company-scoping recipe
- [Database Verification Developer Guide](Database-Verification-Developer-Guide) — schema changes
