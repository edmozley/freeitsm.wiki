# Record previews on hover - PR review (#543)

**Pull request:** [#543](https://github.com/edmozley/freeitsm/pull/543) by @cloudcogsio · **Discussion:** [#459](https://github.com/edmozley/freeitsm/discussions/459) · **Verdict:** Merge + fix · **Ships in:** the next release after 6.4.1

## What it set out to do

The ⓘ badge beside a linked record opens a preview card when you click it ([Record previews](Record-Previews)). In discussion #459, @cloudcogsio asked for it to open on hover as well. Ed's decision on 9 December 2026 was **"Yes, as a setting"**: a personal preference, off by default, so nobody's previews change on upgrade.

The pull request does exactly that:

- **System -> Preferences -> Record previews -> "Open record previews when I hover over the badge"** - key `record_preview_hover`, `'on'` or `''` (off, the default).
- With it on, **and only for a mouse on a device that can hover**: resting on a badge for 300 ms opens its card; leaving the badge and the card closes it after a 300 ms grace; a click pins it open.
- Touch and keyboard are unchanged either way.

| Before | After |
|---|---|
| ![Preferences before: no Record previews section](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/pr543-before-preferences.png) | ![Preferences after: a Record previews section with the switch, off](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/pr543-after-preferences.png) |

*The new **Record previews** section under "Coming back to a module", switched off - the default.*

## The verdict: Merge + fix

The design and the code were sound, with a test that fails on the old code. Two things were missing, and I did both on top:

1. **A guard failed** - `tests/preferences-switch-hit-area.php` (below). Not a fault in the new switch.
2. **Translations** - the three new strings went into the 22 languages that have the Preferences page translated.

## What was good - copy these

- **It did what was agreed, and nothing more.** Off by default, a personal preference, today's behaviour untouched. The PR body links the decision and says what stays the same, which made it quick to review.
- **Mouse only, checked twice.** `hoverOn()` asks the media query `(hover: hover) and (pointer: fine)` **every time**, not once at load, because a tablet can gain or lose a mouse while the page is open. The pointer handlers also check `e.pointerType === 'mouse'`, because a touch-screen laptop *can* hover according to the media query, and a tap there must still be a tap:

  ```js
  function hoverOn() {
      if (window.RECORD_PREVIEW_HOVER !== true || !window.matchMedia) return false;
      return window.matchMedia('(hover: hover) and (pointer: fine)').matches;
  }
  ```

- **A delay that saves requests, not just flicker.** A mouse crossing a list of badges sends nothing: the fetch starts only after 300 ms on one badge.
- **Pinned versus hovered is one flag.** A click on a card that hover opened pins it rather than closing it - "the mouse is already there, and closing what it was about to read would be the opposite of asking". A pinned card is not replaced by passing another badge.
- **Two small fixes found along the way**, each with a comment: the previous badge's `aria-expanded` is reset when a second card opens, and an answer that lands after its card has closed is still cached, so the same record is not fetched again on the next hover.
- **The tooltip gives way to the card** (`title` removed on hover) while `aria-label` still names the badge for screen readers.
- **A real test of the real file.** `tests/record-preview-hover.php` loads the actual `record-preview.js` into headless Chrome with a stubbed `fetch()` and sends pointer events the way a mouse or a finger does: 31 browser checks (off, on, mouse, touch, a device that cannot hover), plus 5 checks of the wiring. **I ran it against the code from before the merge: 15 checks fail there**, so it tests the change and not just the file.
- **Everything a preference needs, in one go:** default in `$prefDefaults`, the switch and its `savePref()`, the key in `PREF_TEMPLATE_SECTIONS` (so `tests/preference-templates.php` stays green), the help page section, the System search entry, and the cache-buster `?v=4` on all seven pages that load the script.

## What had to be fixed, and why

### The Preferences switch test failed - its window was one screen tall

`tests/preferences-switch-hit-area.php` draws every Preferences switch into a bare test page and clicks each one's caption, the empty part of its row, and the switch itself, at 1280 px and 390 px, in light and dark themes. After the merge it stopped at once:

```
Expected all ten Preferences switch templates (5.9.0 added the two war room ones).
```

That part was expected: the test counts the switches, so an eleventh means raising the count (the [Remember company review](Remember-Company-At-Sign-In-PR-Review) hit the same thing). With the counts raised, though, **8 checks still failed - all at 390 px, always the last switch, and a different caption or two each run.**

**What was wrong.** The debug probe showed `scrollY` stuck at 0, the page 948 px tall, and the last switch at **908 px - in a 900 px window**. Nothing was under the click point. The harness re-sends its device-size override before every evaluate, and that puts the page back at the top, so a switch below the first screen can never be scrolled to. Until now every switch happened to fit on one screen at 390 px; PR #543's section pushed the last one 8 px past the edge. The random caption failures were the same thing, on the clicks just before the page snapped back.

**A wrong turn worth keeping.** `inbox.css` gives `body` `height: 100vh; overflow: hidden`, which looked like the cause, so I first let the test page's body scroll. The page *could* scroll after that, and the same checks still failed: the override was resetting it. That change was taken back out.

**The fix** - a taller window, with a `TRAP:` comment for the next person who adds a switch:

```php
// TRAP: every switch must fit in this height at 390 px. The override is
// re-sent before each evaluate and puts the page back at the top, so a
// switch below the fold is clicked where it is not - its clicks land on
// nothing and neighbouring captions fail at random. PR #543's eleventh
// switch pushed the last one to 908 px of a 900 px window. Add a switch,
// check the 390 px runs still pass; raise this if they do not.
$device = [['method' => 'Emulation.setDeviceMetricsOverride', 'params' => ['width' => $width, 'height' => 1400, 'deviceScaleFactor' => 1, 'mobile' => false]]];
```

The counts became 11 templates / 12 rendered switches (the notification template is drawn twice), and `record_preview_hover` was added to the fixture's preferences so the new switch is drawn the way the page draws it. **244 of 244 pass, three runs in a row**; the code from before the merge passes its own 224 too.

**The lesson for contributors:** adding a switch to Preferences means running `tests/preferences-switch-hit-area.php` - it is not in CI because it needs Chrome.

### Translations

`system.preferences.preview_hover_heading`, `_desc` and `_label` translated into the 22 languages that have the Preferences page (af bn da de el es fr gu hi id it ml mr ms nb nl nn pl pt-BR ru ta uk), through the gated merge.

## How it was tested

| Test | Result |
|---|---|
| `tests/record-preview-hover.php` (new) | 31 + 5 pass; **15 fail on the code before the merge** (the control) |
| `tests/record-preview.php`, `tests/record-preview-security.php` | 36 and 29 pass - previews themselves unchanged |
| `tests/preference-templates.php` (on prtest) | 31 pass - the key is in a template section |
| `tests/preferences-switch-hit-area.php` | 244 pass after the fix above (3 runs) |
| Guards: css-colour, font-size, escape-helpers-quotes, inline-handler-strings, web-exposure, htaccess-php, header-ids-unique, template-div-balance, duplicate-element-ids, notification-labels | all pass |
| **The real screen**, on the test install | switching it on made the Tickets page say `window.RECORD_PREVIEW_HOVER = true`; switching it off made it `false`; the page loads `record-preview.js?v=4` |

## Files

| | File | What changed |
|---|---|---|
| 🟢 | `assets/js/record-preview.js` | `hoverOn()`, the delay and grace timers, `pointerover` / `pointerout`, the `pinned` flag, `show(anchor, pin)`, the cache and `aria-expanded` fixes |
| 🟢 | `system/preferences/index.php` | The Record previews section, its default and its `savePref()` |
| 🟢 | `includes/waffle-menu.php` | Reads `record_preview_hover` with the other keys; prints `window.RECORD_PREVIEW_HOVER` |
| 🟢 | `includes/preference_templates.php` | Section `record-previews` |
| 🟢 | `lang/*/system.php` | Three strings, English + 22 languages |
| 🟢 | `system/help/preferences.php`, `system/help/_registry.php`, `system/includes/areas.php` | Help section, help search terms, System search |
| 🟢 | 7 pages | `record-preview.js?v=4` |
| 🧪 | `tests/record-preview-hover.php` | New |
| 🟡 | `tests/preferences-switch-hit-area.php` | Counts 11 / 12, the new key, a 1400 px window with a TRAP comment |
| 🟢 | `includes/feature_bingo/cards/system-core.php` | Card `system.record_preview_hover` - *Peek on hover* |

## What this means for you

Nothing changes unless you switch it on. If you like to check linked records quickly - is this the right ticket, which laptop is that - turn on **System -> Preferences -> Record previews -> Open record previews when I hover over the badge**. Rest the mouse on an ⓘ and its card opens; move away and it closes; click the badge if you want it to stay. On a tablet or a phone, nothing is different.

## Related pages

- [Record previews](Record-Previews) · [Record previews - Developer Guide](Record-Previews-Developer-Guide#hover-opt-in) · [Preferences - Developer Guide](Preferences-Developer-Guide)
- [Pull requests](Pull-Requests)
