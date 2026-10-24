# Security: admin rights outlived a demotion

**Fixed in 3.15.1 · Reported privately by a security researcher, who asked not to be named · Present in every release up to and including 3.15.0 · Modules: System, Messaging, Forms, Tickets**

---

## The short version

Taking administrator rights away from somebody, or deactivating their account, did not fully take effect while they were still signed in.

- **A demoted administrator** kept a few administrator-only abilities for as long as their session stayed open: the Slack settings under **System → Integrations**, testing a Slack channel, approving any catalogue request, and adding or removing management lines.
- **A deactivated analyst** could no longer open any module — those checks were already right — but anything that only asked "is somebody signed in?" kept answering them: their own account settings, their preferences, their notifications.

**Who could do it:** only somebody who had been an administrator or an analyst and still had a browser window open. Nobody gained anything they had not been given before. The risk is the one you would expect: you remove someone's access because they are leaving, or because their account was misused, and it is not quite removed.

**Upgrading is the fix.** Nothing else needs doing — open sessions are re-checked from the next click.

## What was wrong

### The cached flag

FreeITSM has two ways to ask "is this an administrator?":

```php
requireAdminJson($conn);   // asks the database, every request
sessionIsAdmin();          // read $_SESSION['is_admin'], cached at sign-in
```

The second was written for pages — "should this person see the System card?" — and its comment said so: *cosmetic; for hard enforcement on APIs use `requireAdminJson()`*. But a convenient function gets used, and over time four places came to rely on it as a real gate:

| Where | What it let a demoted admin do |
|---|---|
| `api/messaging/get_channels.php`, `save_channel.php` | read and edit Slack channel settings |
| `includes/messaging/messaging.php` (`messagingAdminMayAdministerChannel`) | test a Slack channel |
| `includes/catalogue_approvals.php` | approve or reject anybody's catalogue request |
| `includes/managers.php` (`managerLinesEditable`) | add and remove management lines |

None of those were wrong to want an administrator. They were wrong to believe the session's copy of the answer.

### The open session

Deactivating an analyst clears `analysts.is_active`. Every module gate — `requireModuleAccessJson()` and friends — re-reads it, so the modules closed at once. But a few hundred endpoints begin with nothing more than:

```php
if (!isset($_SESSION['analyst_id'])) { /* not signed in */ }
```

and for those, a deactivated analyst with a live session was still signed in.

## The fix

**`sessionIsAdmin()` asks the database.** It now calls `analystIsAdmin()`, which already caches its answer for the length of one request, so a page that asks twenty times still asks the database once. The demoted administrator is stopped on their next click, everywhere the function is used — including the four places above, and every page that uses it to decide what to show.

**A deactivated or deleted analyst is signed out on their next request.** New `includes/analyst_active_gate.php`, loaded by `functions.php` beside the password-change gate, so no endpoint has to remember it:

```php
$stmt = connectToDatabase()->prepare("SELECT COALESCE(is_active, 1) FROM analysts WHERE id = ?");
// not 1, or no row: destroy the session; 401 for an API call, the sign-in page otherwise
```

One primary-key lookup per signed-in request. It **destroys** the session rather than refusing one request — most endpoints open the session read-only, so it reopens it first — and it leaves the sign-in and sign-out pages alone, so a stale session can always get out.

🔑 **It never signs anybody out on a database error.** Setup and Database Verification run before the analysts table is complete, and "I could not ask" is not evidence that someone was deactivated. The module and administrator gates still fail closed, so nothing opens up when the lookup fails.

## 📁 Files changed

| | File | Change |
|---|---|---|
| 🟦 | `includes/functions.php` | `sessionIsAdmin()` asks the database; loads the new gate |
| 🟩 | `includes/analyst_active_gate.php` | new — signs out a deactivated or deleted analyst |

## Tested

`tests/security-report-2026-10.php`, sections 2 and 3, against the real database and web server:

- A non-administrator whose session still says `is_admin = 1` is **not** an administrator; an administrator whose session says `0` **is** one (the positive control).
- A session for an analyst who does not exist is refused with 401, and **its session file is gone afterwards** — destroyed, not just turned away once. An active analyst on the same endpoint is answered (the positive control).
- The rest of the suite passes unchanged.

## Do I need to do anything?

**Upgrade.** If you deactivated or demoted anybody recently and are worried, the fix applies to sessions that are already open — they are re-checked from the next request.

## For developers

- **Never decide anything from `$_SESSION['is_admin']`.** It is still written, for old code that reads it, but `sessionIsAdmin()` and `requireAdminJson()` both ask the database now. Use either.
- An endpoint that is open to any signed-in analyst does not need its own `is_active` check; the gate has done it before your code runs.

**Related:** [A link could change data](A-Link-Could-Change-Data) · [Analysts leaving](Analysts-Leaving) · [Bugs resolved](Bugs-Resolved)
