# Projects on theme tokens - PR review (#550)

**Pull request:** [#550](https://github.com/edmozley/freeitsm/pull/550) by @cloudcogsio · **Issue:** [#544](https://github.com/edmozley/freeitsm/issues/544) (points 2 and 3) · **Discussion:** [#363](https://github.com/edmozley/freeitsm/discussions/363) · **Verdict:** Merge + fix · **Ships in:** the next release after 6.5.1

---

## What it set out to do

The first module converted under [Converting a module](UI-Style-Guide#converting-a-module), following the decisions on #544 recorded in [UI Style Guide 4a](UI-Style-Guide#4a-design-tokens-beyond-colour):

1. **Status colours and corners onto tokens.** 143 values in `assets/css/projects.css` became `theme.css` tokens - 64 status colours (`--success-accent`, `--warning-text`, `--danger-bg` ...) and 79 corners (`--radius-sm` ... `--radius-pill`) - each keeping the old value as its `var()` fallback.
2. **One red, one amber, one green.** `theme.css` gained `--warning-accent` (light `#d97706`, dark `#fbbf24`), and Projects' own RAG reds and ambers moved onto the shared status tokens, so off track, at risk and on track can look the same in every module.

## The verdict: Merge + fix

A careful, well-measured change that does exactly what #544 agreed, and nothing else: only CSS, a test baseline and cache-busters. On top of the merge I fixed the two existing faults the PR found and reported without touching, and one unversioned `theme.css` link.

## What was good - copy these

- **"Swap only where the value is exactly the same."** A rule in a light block was matched against the token's light value, a rule in a `[data-theme="dark"]` block against its dark value, and the token had to suit the property (text tokens for `color`, `-bg` tokens for backgrounds). That is why light mode did not move.
- **Measured, not eyeballed.** An element was built for every changed selector and its computed colours compared before and after, at two widths, light and dark; then real pages, element by element, with a contrast check on every changed text colour. That check caught the banner pill (light text on near-white in dark mode, 1.3:1) and the second commit fixed it.
- **Contrast figures for every shade that changes**, with the WCAG rule each one meets (1.4.11 for meaningful graphics, 1.4.3 for text). The light amber goes from 2.15:1 to 3.19:1 against white - it used to fail.
- **The baseline lowered by hand**, not with `--update`, so an unrelated count (`inbox.css`) was not locked in by accident.
- **Honest scope.** What was not converted, and why; a corrected count of affected selectors (28, not the commit message's 36); and existing faults listed under "spotted, not changed" instead of quietly fixed or ignored.

## What had to be fixed, and why

### Dark-mode stance colours on the light page

```css
/* before */
@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) .prj-stance.st-champion, ... { color: #4ade80; } ... }
```

FreeITSM's light palette is `data-theme="default"`, not `"light"`, so `:not([data-theme="light"])` matched it: anyone whose computer was in dark mode saw the pale dark-mode stakeholder-stance colours on the light page. FreeITSM chooses its palette in the app, never from the operating system, and the `[data-theme="dark"]` rule right below already covers dark mode - so the media-query rule was removed, with a TRAP comment. ([Code Traps](Code-Traps))

### Fallbacks that did not match their tokens

Three account-row rules already used tokens but with other fallbacks: `var(--danger-accent, #c62828)` and `var(--success-text, #2e7d32)`. They now fall back to the tokens' light values (`#d13438`, `#166534`), so a page without `theme.css` looks like one with it.

### A `theme.css` link with no version

`auth/sso_confirm_portal.php` loaded `theme.css` with no `?v=` at all, so a browser could keep an old copy after an upgrade. It now loads `?v=31` like every other page. `projects.css?v=64`; colour baseline `projects.css` 188 -> 185.

## How it was tested

- The PR's own checks (above), and its 16 before-and-after screenshots on the [pull request](https://github.com/edmozley/freeitsm/pull/550).
- On the test install, before and after the merge: the portfolio and a project's Overview, light and dark, with the theme switched in the page only. Light mode unchanged; dark mode as described:

| Dark mode, before | Dark mode, after |
|---|---|
| ![before](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/pr550-dark-before.png) | ![after](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/pr550-dark-after.png) |

*The Active pills become dark pills with light text, and red becomes the lighter dark-mode red (`#f87171`), easier to read on a dark page.*

| Light mode, before | Light mode, after |
|---|---|
| ![before](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/pr550-light-before.png) | ![after](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/pr550-light-after.png) |

*Light mode: the same, apart from amber (none on screen here) - see the PR's rag-1/rag-2.*

- Guards: `css-colour-guard` 66/66, `font-size-guard`, `escape-helpers-quotes`, `inline-handler-strings`, `web-exposure-guard`, `htaccess-php-guard`, `template-div-balance`, `duplicate-element-ids`, `header-ids-unique` - all pass.

## Files

| | File | Change |
|---|---|---|
| 🟡 | `assets/css/projects.css` | 143 values on tokens, RAG on the shared status tokens, dark-mode fixes (PR); the stance rule removed and fallbacks corrected (on top) |
| 🟡 | `assets/css/theme.css` | `--warning-accent`, light and dark |
| 🟢 | `tests/baselines/css-colours.json` | `projects.css` 319 -> 185 |
| 🟢 | 259 pages | `theme.css?v=31` (plus `auth/sso_confirm_portal.php`, which had no version); six Projects pages `projects.css?v=64` |

## What this means for you

- **Light mode:** Projects looks the same, except amber, which is a little darker and easier to see (at-risk bars, dots and the heat map).
- **Dark mode:** status pills, RAG colours and the RAID heat map use proper dark-mode colours instead of light-mode ones.
- **If your computer is in dark mode but FreeITSM is light:** stakeholder stances now show their light-mode colours.

## Related pages

- [UI Style Guide - 4a. Design tokens beyond colour](UI-Style-Guide#4a-design-tokens-beyond-colour)
- [Theming and Dark Mode](Theming-and-Dark-Mode)
- [Projects](Projects)
- [Pull requests](Pull-Requests)
