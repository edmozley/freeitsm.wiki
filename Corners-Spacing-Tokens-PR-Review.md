# Corners and spacing onto the theme tokens - PR review (#555)

**Pull request:** [#555](https://github.com/edmozley/freeitsm/pull/555) by @cloudcogsio · **Issue:** [#544](https://github.com/edmozley/freeitsm/issues/544) (point 2) · **Rules:** [UI Style Guide 4a](UI-Style-Guide#4a-design-tokens-beyond-colour)

---

## What it set out to do

Point 2 of #544, as agreed: one pass that swaps every corner and spacing value already on the scale for its token, app-wide, keeping the old value as the fallback so nothing moves; then a guard so the hard-coded ones can only go down.

- `scripts/tokenise_corners_spacing.php` - a dry run by default, `--apply` writes. `border-radius` of 4, 6, 8, 10 and 999px become `--radius-sm` .. `--radius-pill`; `padding`, `margin` and `gap` of 4, 8, 12, 16, 20, 24 and 32px become `--space-1` .. `--space-8`. `padding: 8px 12px` becomes `padding: var(--space-2, 8px) var(--space-3, 12px)`. Values between the steps, negative margins, 0 and anything inside `calc()` or `var()` are left for module-by-module passes with screenshots.
- 11,482 values in 355 files swapped.
- `tests/corner-spacing-guard.php` (CI, beside the font-size guard): literal corners and spacing per file may only go down, a new file starts at zero; it also checks `theme.css` still holds each token at the value the swap relies on.
- `includes/handover_styles.php` and `includes/catalogue_approvals.php` joined the files that keep literal values because their HTML is emailed - mail clients drop a declaration that uses `var()`, fallback or not.

## The verdict: Merge + fix

Exactly what #544 agreed, done in a way that can be checked rather than trusted. One gap fixed on top (below).

## How it was checked

- **The 355-file commit is the script's output.** Too big to read line by line, so I ran the script on a clean copy of `main` and compared: the only differences were the guard's baselines (made by `--update`, not the script) and 11 lines inside CSS comments, which the PR had left as written - better than my blind re-run, which swapped values inside comments too.
- **The tokens hold the old values.** `--space-1` .. `--space-8` and `--radius-sm` .. `--radius-pill` are defined once in `theme.css`'s `:root`, with exactly the values swapped, and no palette overrides them.
- **Pixel-identical pages.** Ten pages (Tickets, Contracts, Assets, Knowledge, Changes, System, CMDB, LMS, Reporting, Tasks), before and after, compared pixel by pixel: eight identical; two differed only by a blinking text cursor caught in one shot and not the other.

![The only difference: a text cursor](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/pr555-only-the-caret.png)

- **Nothing else that renders this CSS.** No server-side PDF engine; print windows that don't load `theme.css` get the fallback; the Word and Excel files the app knows are MIME lists, not CSS.
- Security sweep: the workflow change only adds the guard step; the script refuses to run over HTTP (`PHP_SAPI !== 'cli'`) and `scripts/` is blocked by its own `.htaccess`.
- Guards after the merge: colour, font sizes, escape helpers, inline handlers, web exposure, `.htaccess`, template div balance, duplicate ids, header ids - all pass. GitHub Actions green.

## What was good - copy these

- **The old value stays as the fallback.** A page without `theme.css` is unchanged, and a mistake in a token can't break layout silently.
- **The email files are named, with the reason.** Mail clients don't do `var()`. Two more files that end up in emails were found and added - the kind of thing nobody notices until an email arrives broken.
- **A dry run by default**, `--skip=` for files another change is converting, line endings kept.
- **One scope shared by the script and the guard** (`tests/support/corner_spacing_scope.php`), so what's converted and what's guarded can't drift apart.
- **A honest list of what's left**: 704 corners and 9,719 spacing values off the scale, by value, for the module-by-module passes.

## What had to be fixed, and why

**Uploaded courses.** The script and the guards walk the folders on disk, not the files git tracks. `lms/content/` holds the e-learning courses people upload (gitignored), and it wasn't skipped - so on a real install with a course the new guard failed (3 files here), and `--apply` would have rewritten the course's own files. CI never sees it: CI has no courses. The skip went into the shared scope, which the converter, this guard and the font-size guard all use:

```php
             . '|^assets/js/tinymce/|^assets/css/vendor/|^includes/services/'
             // TRAP: lms/content/ holds the e-learning courses people upload (gitignored). It
             // is walked from the disk, not from git, so without this a real install with a
             // course in it fails the guards - and scripts/tokenise_corners_spacing.php --apply
             // would rewrite the course's own files (PR #555 review, 2026-12-17)
             . '|^lms/content/#';
```

The lesson: **a guard that walks the disk has to skip everything people put there** - uploads, courses, logs - not just what's in the repo.

## Files

| File | What |
|---|---|
| `scripts/tokenise_corners_spacing.php` | 🟢 the converter (CLI only) |
| `tests/support/corner_spacing_scope.php` | 🟢 parsing and swapping, shared |
| `tests/corner-spacing-guard.php` + `tests/baselines/corners.json`, `spacing.json` | 🟢 the guard and its ceilings |
| `tests/support/font_size_scope.php` | 🟡 two emailed files exempt; `lms/content/` skipped (my fix) |
| `.github/workflows/web-exposure.yml` | 🟡 the guard runs in CI |
| 355 stylesheets and pages | 🟡 values on the scale → tokens, old value as fallback |

## What this means for you

Nothing you can see - which is the point. One change in `theme.css` can now move every corner or every gap at a step across the whole app, and the guard keeps new code on the tokens.

Related: [UI Style Guide](UI-Style-Guide) · [Projects on theme tokens - review (#550)](Projects-Theme-Tokens-PR-Review) · [Pull requests](Pull-Requests)
