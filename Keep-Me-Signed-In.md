# Keep me signed in

*5.12.0 · [#443](https://github.com/edmozley/freeitsm/issues/443)*

Analysts can stay signed in on their own browser for days, instead of signing in again after a coffee break, a closed browser or a server restart. Off until an administrator turns it on.

## Why you were being signed out

An analyst's sign-in is a PHP session and nothing more, so it ends whenever the session does:

| What happened | Why it signed you out |
|---|---|
| About 24 minutes with nothing happening | PHP deletes a session that has been idle that long (`session.gc_maxlifetime`, 1440 seconds by default) |
| Closing the browser, restarting the computer | The session cookie has no expiry date, so the browser drops it when it closes |
| Restarting the server or the Docker container | Sessions are kept in the server's temporary folder; in the Docker image that is inside the container |

**Trust this device does not help with any of these.** It only means the *next* sign-in skips the one-time code; the password is still asked every time. ([Trust duration](Issue-429-Trust-Duration-Ignored) is a separate setting.)

## Turning it on

**System → Security → Keep me signed in → Keep analysts signed in**: *Off* (the default), 1 day, 7, 14 or 30 days.

Once it is on, the analyst sign-in page shows **Keep me signed in for N days** under the password. Ticked, that browser stays signed in for the period.

| It ends when... | |
|---|---|
| the period is up | counted from when they ticked it - not extended by use |
| they press **Sign out** | that browser only |
| their password changes | by them, or reset by an administrator - every browser |
| they are deactivated or locked | every browser |
| the setting is turned Off, or shortened | shortening applies to browsers already kept signed in |
| they press **Remove** in **avatar menu → Kept signed in** | one browser, or **Remove all** |

- **Two-factor:** the code is asked once, when they tick the box. After that the browser counts as having passed it.
- **A copied cookie** that is used after the owner's is noticed, and every browser of that analyst stops being kept signed in.
- **Not covered:** single sign-on (the identity provider decides how long that lasts) and the self-service portal.

## How it works (developers)

All of it is in `includes/keep_signed_in.php`.

| Piece | Where |
|---|---|
| The token | `analyst_login_tokens`: `selector` (24 hex, looked up), `validator_hash` (SHA-256 of a 32-byte random validator - the validator itself is never stored), `previous_hash` + `rotated_datetime`, `created_datetime`, `expires_datetime`, user agent, IP |
| The cookie | `fitsm_keep` = `selector:validator`, `HttpOnly`, `SameSite=Lax`, `Secure` on HTTPS (`requestIsHttps()`), expires with the token |
| Issued | `keepSignedInIssue()` - from `auth/login.php` on a complete sign-in (no MFA, or a trusted device) and from `api/myaccount/verify_login_otp.php` after the code (the tick rides through the code step as `$_SESSION['mfa_pending_keep']`) |
| Restored | `keepSignedInAutoRestore()`, called at the **end of `includes/functions.php`** - every page and endpoint loads that before it checks `$_SESSION['analyst_id']`. It reopens a read-and-close session to write it |
| Removed | `keepSignedInForget()` from `auth/analyst_logout.php` (before the session is wiped); `keepSignedInRevoke()` from `api/myaccount/keep_signed_in.php` |
| The setting | `keep_signed_in_days` (`KEEP_SIGNED_IN_CHOICES` = 0, 1, 7, 14, 30; anything else reads as Off) |

```php
// keepSignedInRestore(): every check, every time - nothing is "remembered"
WHERE t.selector = ? AND t.expires_datetime > UTC_TIMESTAMP()
  AND t.created_datetime > DATE_SUB(UTC_TIMESTAMP(), INTERVAL ? DAY)   -- today's setting, not the old one
// then: hash_equals(validator), active, not locked, no must_change_password,
//       password_changed_datetime not after the token's created_datetime
```

**Traps**

- **Every check lives in `keepSignedInRestore()`.** A password change ends the token because `password_changed_datetime` is compared with the token's `created_datetime` - so there is no hook to forget at each of the places a password can change.
- **The validator rotates on every use, and the old one is accepted for two minutes.** A page fires several requests at once; after the session has gone two can arrive with the same cookie. Without the grace window the second looked like a stolen cookie and signed the analyst out everywhere.
- **Sign out must forget the token *before* the session is wiped.** Afterwards, the next page would sign straight back in from the cookie.
- A known selector with the wrong validator (outside the grace window) deletes **every** token of that analyst.

Test: `tests/keep-signed-in.php` - 20 checks over real HTTP against a disposable install: the tick only when on; signing in with it; the inbox opening from the cookie alone with the session gone, and the control without it; rotation and the race window; a copied cookie; Off, shortened, password changed, deactivated; sign out; no tick, no cookie.

---

**See also:** [System](System) · [Trust duration ignored (#429)](Issue-429-Trust-Duration-Ignored) · [Analysts leaving](Analysts-Leaving)
