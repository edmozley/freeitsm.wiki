# German: the 587 missing strings - PR review (#579)

**Pull request:** [#579](https://github.com/edmozley/freeitsm/pull/579) by @Dr4inder

---

## What it set out to do

German in 6.7.0 still showed English in places - an open ticket's header read *Participants*, *Nobody*, *Opened*. `i18n_audit.php de` counted 587 missing keys in 14 modules. The PR translates all of them through the repository's own pipeline (`i18n_chunk.php` → translate → `i18n_verify_chunk.php` → `i18n_merge.php`), with the German glossary's terms (*Sie*, *KI*, *Agent*, *Bearbeiter* for a ticket's owner only), and German now has every key English has.

## The verdict: Merge + fix

The translation is careful and complete; one thing the merge tool did had to be undone.

## What was good - copy these

- **The repository's own pipeline**, start to finish, and the glossary and register rules followed - consistent with every other German string.
- **Button and menu names in help text checked against their existing German labels**, three aligned.
- **Deliberate English kept and explained:** vCenter's own role names, and the workflow trigger names (as the existing German workflow help does).
- **It checked that no existing value changed** - the right check. It just ran on a machine where the problem below can't show.

## What had to be fixed, and why

`i18n_merge.php` re-emits each file, and it wrote six multi-line strings (in assets, knowledge, tasks and tickets) as single-quoted literals spread across lines, where they used to be one line with `\n` escapes:

```php
// before (main)
'checklist_block' => "Diese Aufgabe kann noch nicht abgeschlossen werden. Erledigen Sie zuerst diese Arbeit:\n{list}",
// after the merge tool
'checklist_block' => 'Diese Aufgabe kann noch nicht abgeschlossen werden. Erledigen Sie zuerst diese Arbeit:
{list}',
```

On a Linux checkout the line break is `\n` and the value is identical, which is what the PR's check saw. On a Windows checkout with `core.autocrlf`, git writes it as `\r\n`, and the value changes - **13 values changed** on mine. Comparing every German key before and after the merge, value by value, found them; `i18n_merge_check.php` put them back as escapes, and the same check now reads 587 added, 0 changed, 0 removed. The same fault was already on `main` in 23 other languages' workflow domains placeholder, from an earlier round - fixed in its own commit.

The lesson (now in [Code traps](Code-Traps)): **a translation value must never hold a literal line break** - write `"\n"`.

## How it was tested

`i18n_audit.php de`: 100% (29,341 of 29,341), no missing keys, no placeholder mismatches; `i18n_gate.php --keys` OK; `php -l` on every file; the value-by-value comparison above; GitHub Actions green (including *i18n drift*).

## Files

| File | What |
|---|---|
| `lang/de/*.php` (14 files) | 🟢 587 strings added |
| `lang/de/asset-management.php`, `knowledge.php`, `tasks.php`, `tickets.php`, `workflow.php` | 🟡 line breaks back as `\n` escapes (my fix) |
| `lang/*/workflow.php` (23 languages) | 🟡 the same, for the domains placeholder (existing fault) |

Related: [Translations](Translations) · [Pull requests](Pull-Requests)
