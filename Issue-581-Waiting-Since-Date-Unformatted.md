# 🕐 #581 A reminder email showed the date as "2026-12-17 07:55:42.000000"

**Reported:** December 2026 by @bigtrodat · **Module:** Workflows (the *A ticket has waited a number of days* trigger) · **Fixed in:** the next release after 7.0.0 · [Issue #581](https://github.com/edmozley/freeitsm/issues/581)

## What you saw

A reminder workflow on the trigger **A ticket has waited a number of days in its status**, with an email like this:

> On {{waiting.since}} we wrote to you about your request (see below). We need your reply so we can carry on.

sent the date as the database stores it:

> On **2026-12-17 07:55:42.000000** we wrote to you about your request...

rather than in the install's own format (System -> Settings -> date and time format) - `17.12.2026 08:55` on an install set to German dates and Berlin time. Upgrading to 7.0.0 did not change it.

## What was wrong

`{{waiting.since}}` - when the wait began - was the one merge code put into the email exactly as the database query returned it. Two things were wrong with that value:

1. **Not formatted.** The wait start is worked out in SQL as the later of two moments, with a text default for "no message yet":

   ```sql
   GREATEST(<when the status changed>, COALESCE(<the last message a person wrote>, '1970-01-01'))
   ```

   Mixing a `DATETIME` with a text value makes MySQL return the result with microseconds: `2026-12-17 07:55:42.000000`.
2. **The wrong clock.** Every time is stored in UTC. A date shown to a person goes through `fmt_datetime()`, which turns it into the install's time zone. This one never did, so it was an hour behind in a German winter and two hours behind in summer.

The trigger put that raw value straight into the payload:

```php
'since'  => $fp,
```

`$fp` is also the trigger's **fingerprint**: the value that makes each step fire once per wait. That is why it was raw in the first place - and why the fix must not touch it.

### Not the code it looked like

The issue was first reported as `{{last_message.sent}}`, and I traced that code through every path - it was always formatted. The reporter's workflow showed the real cause: the template used `{{waiting.since}}`. Both codes are dates, and the wording around them ("when we wrote to you") fits either, so they were easy to mix up.

## It was one place, not several

I checked every time-based trigger that fires through `workflowEmitOnce()`:

| Trigger | Dates in its payload | Verdict |
|---|---|---|
| A ticket has waited a number of days | `waiting.since` | 🔴 raw - fixed |
| SLA warning / breached | none (minutes only) | 🟢 |
| Contract expiring | `contract.end_date` (a plain date, `2027-03-31`) | 🟢 left as it is: no time and no time zone to get wrong, and conditions compare it as a date |
| Asset warranty expiring | `asset.warranty_end` (a plain date) | 🟢 as above |
| Every ticket trigger | `ticket.*` has no dates | 🟢 |

## The fix

The payload is formatted; the fingerprint is not (`includes/ticket_waiting.php`):

```php
// GH #581: {{waiting.since}} goes into emails, so it is the install's date and time
// format in its time zone ("17 Dec 2026 08:55"), as {{last_message.sent}} is.
// TRAP: format the PAYLOAD only, never $fp. $fp is the raw UTC value (GREATEST() of a
// DATETIME and a text default gives "2026-12-17 07:55:42.000000") and it is also the
// once-per-wait fingerprint above - change it and every step already sent fires again.
'since'  => fmt_datetime($fp),
```

`fmt_datetime()` uses the install's date and time format and its time zone, so a scheduled run with no one signed in formats it the same way the screens do.

## Files

| File | Change |
|---|---|
| 🔴 `includes/ticket_waiting.php` | `waiting.since` formatted with `fmt_datetime()`; the fingerprint left raw; a `TRAP:` comment |
| 🟢 `tests/workflow-ticket-waiting.php` | the 14-day test workflow's message now includes `{{waiting.since}}`, and a check that it is formatted |

## How it was proved

`tests/workflow-ticket-waiting.php` fires the trigger for real against ZZ tickets and reads what the workflow logged. The new check compares `{{waiting.since}}` in the logged message with `fmt_datetime()` of the raw wait start, and fails if `.000000` or the raw value appears.

- **The control:** the new test against the old `ticket_waiting.php` failed with exactly the reported symptom - `2026-12-05 11:23:24.000000`. 17 passed, 1 failed.
- **With the fix:** 18 passed, 0 failed - including *"the next run fires nothing again - once per step"*, which proves the fingerprint was not disturbed and no reminder is sent twice.

## What this means for you

Nothing to change. After the upgrade `{{waiting.since}}` comes out like every other date in FreeITSM - in your date and time format and your time zone.

**Which code do you want?** `{{waiting.since}}` is when the wait began: the later of when the ticket entered its status and the last message a person wrote (the requester or an analyst). If your email says "on ... we wrote to you", `{{last_message.sent}}` - when an analyst last wrote on the ticket - may be the closer fit. Both are formatted the same way.

## Related

- [Workflows](Workflows) - the trigger and its merge codes
- [Ticket waiting trigger - developer guide](Ticket-Waiting-Trigger-Developer-Guide)
- [Bugs resolved](Bugs-Resolved)
