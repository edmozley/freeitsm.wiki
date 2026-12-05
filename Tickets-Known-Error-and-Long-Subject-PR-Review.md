# A known error's workaround, and a long reply subject - PR review (#515, #518)

Two Tickets pull requests, merged 5 December 2026, in 6.0.0.

| PR | By | What it does | Verdict |
|---|---|---|---|
| [#515](https://github.com/edmozley/freeitsm/pull/515) | @Dr4inder | A ticket linked to a known error shows the workaround above the conversation | Merge + one fix |
| [#518](https://github.com/edmozley/freeitsm/pull/518) | @mokshupadhyay | A long reply subject no longer loses the ticket reference | Merge |

## #515 - the known error's workaround on the ticket

**What it set out to do.** A problem records a workaround and can be flagged a known error, but a ticket linked to it showed only the problem's number and status in the Links strip, so whoever worked the ticket had to open the problem to find the fix. The Problem Management page listed it under *Not yet built*. This PR does the Tickets half: a banner above the conversation with **Known error PRB-00901:** and the title, **Workaround:** and the text, and **Open problem**.

| Before | After |
|---|---|
| ![Before: only the PRB pill in the Links strip](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/pr-reviews/515-before.png) | ![After: the known error banner with the workaround](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/pr-reviews/515-after.png) |

**What was good - copy this**

- **It reuses the component that is already there.** The banner is one more variant of the merge and snooze banners (`.merge-banner-known-error`), in the theme's warning colour tokens, with no new hard-coded colours.
- **It shows only what is safe to call *the* fix:** a problem flagged `is_known_error` *with* a workaround. A workaround typed into a problem that is still being investigated is not presented as the answer.
- **The same people see it as see the problem pills.** No banner without Problems access, or while Problems is switched off (`ticketModuleOn('problems')`, GH #217).
- **The workaround is text.** Markup in it is escaped and its line breaks kept with `white-space: pre-wrap`, never rendered as HTML.
- **Both columns are as old as the module**, so the server change is two names in a SELECT and needs no Database Verification.
- **The test drives the real `displayEmail()` with the real CSS** (`tests/ticket-known-error-workaround.php`, 10 checks), with three linked problems of which only one may show, and a control: with `main`'s files 8 of the 10 fail.
- **It says what it did not do:** no list of known errors for the service desk, no workaround in Self-Service.

**What had to be fixed.** The new function was inserted between an existing doc comment and the function that comment describes:

```js
/**
 * The merge banner, in both directions.
 * ...
 */
/**
 * One banner per linked problem that is a known error with a workaround, ...
 */
function buildKnownErrorBanners(email) { ... }

function buildMergeBanner(email) {
```

The merge banner's comment then sat on top of the wrong function, and `buildMergeBanner()` had none. The function now comes before the merge banner's comment, which is back on its own function. **Lesson:** when you add a function, put it *above* the next function's doc comment, not between the comment and its function.

## #518 - a long subject kept its reference

**What it set out to do.** `ticketOutboundSubject()` promises a subject that fits `emails.subject` (255 characters) "shortening the words, never the reference". When the analyst's subject already carried this ticket's `[SDREF:...]` it returned `mb_substr($subject, 0, 255)`, which can cut the reference off - and a reply without its reference no longer threads, so the customer's answer arrives as a new ticket.

**The fix:**

```php
if ($hasOurs) {
    if (mb_strlen($subject) <= 255) return $subject;
    // Too long: cutting at 255 could slice our reference off, so take it out
    // (it is the only kind left) and let it be added back at the end below.
    $subject = trim(preg_replace('/\s{2,}/u', ' ', preg_replace(TicketNumbering::REF_PATTERN, '', $subject)) ?? $subject);
}
```

**What was good - copy this**

- **It found the bug by reading the function's own promise** and checking the code kept it.
- **The smallest change that is right:** a subject that fits is returned exactly as before, and a long one goes through the code that already shortens words and adds the reference.
- **A failing test first, and an honest guard.** Two cases in `tests/ticket-outbound-subject.php`: the reference at the end (fails on the old code) and at the start (passes both before and after - the PR says so, calling it a guard rather than a proof).
- **It says what was not run** (the database tests) and that a temporary stub needed to run the test locally was not committed.

Nothing needed fixing. This was @mokshupadhyay's first pull request.

## Files

| File | PR | Change |
|---|---|---|
| 🔴 `assets/js/inbox.js` | #515 | `buildKnownErrorBanners()` |
| 🟡 `api/tickets/get_email_detail.php` | #515 | `is_known_error`, `workaround` on linked problems |
| 🟡 `assets/css/inbox.css` | #515 | `.merge-banner-known-error` |
| 🔴 `includes/email_threading.php` | #518 | `ticketOutboundSubject()` |
| 🟢 `tests/ticket-known-error-workaround.php`, `tests/ticket-outbound-subject.php` | both | New / two new cases |

## What this means for you

Nothing to set up. Flag a problem as a known error and give it a workaround, and every ticket linked to it shows the workaround. See [Problem Management](Problem-Management).

## Related

- [Pull requests](Pull-Requests) · [Bugs resolved](Bugs-Resolved)
