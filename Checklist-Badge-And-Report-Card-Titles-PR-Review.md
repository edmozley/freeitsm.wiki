# Checklist badge and report card titles - PR review (#582, #583)

Two small pull requests from @Dr4inder on 18 December 2026, both found by reading FreeITSM in German. Both merged as they were.

| PR | What | Verdict |
|---|---|---|
| [#582](https://github.com/edmozley/freeitsm/pull/582) | Checklists: the template badge says **TICKET & TASK** instead of **BOTH** | **Merge** |
| [#583](https://github.com/edmozley/freeitsm/pull/583) | Reporting: long card titles wrap inside the card | **Merge** |

---

## #582 - TICKET & TASK instead of BOTH

### What it set out to do

On **Checklists -> Templates** each card has a badge for where the template is offered: *TICKET*, *TASK*, or *BOTH*. On its own, *BOTH* (German *BEIDE*) does not say both of what.

### What was good - copy this

- **Built from words the language already has.** `badge_both` in each language is that language's own `badge_ticket` + ` & ` + `badge_task` (*TICKET & AUFGABE*, *ZGŁOSZENIE & ZADANIE*, *PHIẾU & TÁC VỤ*), so the new text needed no new translation and stays consistent with the two badges beside it.
- **Edited line by line, not through the merge script,** so 25 language files changed exactly one line each. I checked it the way PR #579 taught: every value of every `lang/*/checklists.php` flattened before and after the merge - **25 values changed, all `list.badge_both`, nothing else** - and `i18n_merge_check.php` found no line-ending changes.
- **He fixed the escaping while he was there.** The badge was printed raw; with an `&` in it, it now goes through `htmlspecialchars()` like the page's other labels:

```php
<span class="chk-pill <?php echo $badgeClass; ?>"><?php echo htmlspecialchars($badgeLabel); ?></span>
```

The text comes from the language files, not from users, so this was never a security hole - but an `&` printed raw is invalid HTML, and every label on a page should go through the same escaping. `badge_both` is used nowhere else (searched).

- **He said what was not covered:** kn, pa and te have no checklist strings yet, so they show the English.

### What had to be fixed

Nothing.

![Before: BEIDE](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/prs/582-before.png)

![After: TICKET & AUFGABE](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/prs/582-after.png)

---

## #583 - long card titles wrap inside the card

### What it set out to do

On **Reporting -> Logs** five cards share a row, and a card title could not break. German *Benutzeranmeldungen* (User logins) and *Hintergrundjobs* (Background jobs) ran past the card's edge.

### What was good - copy this

- **Measured, not eyeballed:** *192 px of text in a 125 px box* before, every title's `scrollWidth` equal to its box after. I measured the same on the test install: before 192/124 and 140/124, after 124/124 for all five.
- **The right two properties, and why both:**

```css
hyphens: auto;
overflow-wrap: break-word;
```

`hyphens: auto` hyphenates by the page's `<html lang>` (both pages already set it to the user's language) in a browser with a hyphenation dictionary; `overflow-wrap: break-word` is the fallback that breaks the word at the edge where there is none.
- **Both pages that share the card look** - the Reporting landing and System logs - not just the one where it showed.
- **Honest about what was not checked:** his browser had no hyphenation dictionary, so he saw the fallback break, not the hyphen. Neither did my headless test.

### What had to be fixed

Nothing. No colour or font size added; the colour, font-size and spacing guards pass.

![Before: Benutzeranmeldungen runs out of its card](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/prs/583-before.png)

![After: every title inside its card](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/prs/583-after.png)

---

## How they were tested

- Security sweep of both diffs first: CSS, language strings and one escaping change - nothing else.
- Before and after on the test install in German (`interface_language = de`), screens measured in the browser.
- The language check above; `i18n_gate.php --keys` passes; `tests/checklists-api.php` 21/21; the colour, font-size, spacing, escaping, inline-handler, web-exposure, htaccess and div-balance guards pass; all five GitHub Actions green.

## Files

| File | PR | Change |
|---|---|---|
| `checklists/index.php` | #582 | the badge escaped |
| `lang/*/checklists.php` (25) | #582 | `list.badge_both` |
| `reporting/index.php` | #583 | `.report-card h3` wraps |
| `reporting/logs/index.php` | #583 | the same |

## What this means for users

A template offered everywhere now says where, in every language, and German report titles no longer spill out of their cards. Nothing to set up.
