# 🔒 Five security fixes in 6.6.0

Found on 12 December 2026 while building the [Security overview](Security-Overview) - a page that lists every way into FreeITSM and what protects it. Writing a true "Protected by" line for each one meant reading the code behind it, and five lines would not have been true. All five were fixed and released the same night.

## Timeline

| Date | What happened |
|---|---|
| 12 Dec 2026 | Found while building System → Security overview |
| 12 Dec 2026 | Fixed, tested and released in **6.6.0** |
| 12 Dec 2026 | Published here, after the tag |

**Affected: every version up to and including 6.5.1.** Nothing to do beyond upgrading and running Database Verification - but check that **Account lockout** and **IP ban** are on in System → Security.

---

## 1. Portal sign-in could be guessed without limit

**What was wrong.** `api/self-service/login.php` checked the password and said "Invalid details or password" - and counted nothing. No lockout, no IP ban, no login history. The analyst sign-in had all three; the portal had none, so anyone who knew a requester's email address could keep trying passwords.

**The fix.** `includes/portal_login_guard.php` gives the portal the analyst sign-in's rules, on the same System → Security settings, through the shared [rate guard](Rate-Guard-Developer-Guide):

- **Lockout per typed identifier** (scope `portal_login_account`) - so an identifier nobody has locks exactly like a real one, and the lock tells a guesser nothing about which accounts exist.
- **IP ban** (scope `portal_login`) for an address trying unknown or locked accounts - 24 hours, sooner each time; separate from the analyst sign-in's ban.
- **Login history** - every attempt in `system_logs` as `login` with `"portal": true`; Reporting → Logs → User logins shows a **Portal** tag.

```php
    if (($refusal = portalLoginRefusal($conn, $identifier)) !== null) {
        portalLoginRefusedAttempt($conn);
        portalLoginLog($conn, $identifier, false);
        http_response_code(429);
        echo json_encode(['success' => false, 'error' => $refusal]);
        exit;
    }
```

## 2. "Allow local login" off only hid the form

**What was wrong.** System → Single Sign-On → *Allow local login* off hid the password form on `auth/login.php`. The POST handler never read the setting, so any analyst's FreeITSM password still signed them in if posted directly.

**The fix.** After a correct FreeITSM password, with the setting off, only an **administrator** gets in - the `?local=1` break-glass the help always described. Directory (LDAP) binds are not local and are unaffected. Checked after the password, so it tells a guesser nothing.

> ⚠️ **TRAP:** hiding a form is not enforcement - the POST is reachable without it.

## 3. Analyst forgotten-password requests were unlimited

**What was wrong.** `api/auth/request_password_reset.php` had no throttle - it could be used to fill someone's inbox. The portal's version already had one.

**The fix.** The same limits as the portal: 3 an hour per account (`analyst_reset_account`), 10 per network address (`analyst_reset_ip`). Over a limit, the usual "if an account exists" answer, and nothing sent.

## 4. Inventory agent keys were stored as they are

**What was wrong.** `apikeys.apikey` held the full key; agents were matched with `WHERE apikey = ?`. A copy of the database was a working set of agent keys.

**The fix.** `apikeys.apikey_hash` (SHA-256) with only the first 8 characters kept in `apikey`; the full key is shown once, when it is made. Database Verification hashes existing keys (`agentKeysHashExisting()`) - agents keep working. Every lookup goes through `includes/agent_keys.php`, which also matches a row not yet hashed.

## 5. Survey links were stored as they are and never expired

**What was wrong.** `ticket_csat_responses.token` held the link token, valid until used - for ever.

**The fix.** The token's SHA-256 is stored (`token_is_hash = 1`); links stop working `csat_link_days` after they are sent (default 30, 0 = never; Tickets → Settings → CSAT). Because a hash cannot be turned back into a link, a reminder now sends a **fresh** link and the first one stops. Database Verification hashes existing links (`csatHashExistingTokens()`), so links already sent keep working until they expire.

---

## How it was proved

`tests/sign-in-hardening.php` (17 checks over HTTP, each with a control): the portal lock and ban, an unknown identifier locking alike, the login history; local login off refusing an analyst and letting an administrator in; the reset throttle; an old agent key still found after hashing and its 8-character stub refused; an old survey link still working after hashing, expiring after 30 days, and lasting with 0. `tests/security-overview-coverage.php` (in CI) keeps the Security overview listing every way in.

## Files

| File | Change |
|---|---|
| 🔴 `includes/portal_login_guard.php` | new - the portal's lockout, IP ban and login history |
| 🔴 `api/self-service/login.php` | uses it |
| 🔴 `auth/login.php` | local login off enforced |
| 🟡 `api/auth/request_password_reset.php` | throttled |
| 🟡 `includes/agent_keys.php`, `api/external/*/submit/`, `includes/extension_keys.php`, `api/software/*apikey*` | hashed agent keys |
| 🟡 `includes/csat.php`, `tickets/csat/survey.php`, CSAT settings | hashed, expiring survey links |
| 🟢 `reporting/logs/includes/log_page.php` | Portal tag |

*See also: [Security overview](Security-Overview) · [Security](Security) · [Code Traps](Code-Traps)*
