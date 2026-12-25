# #618 - The SLA Compliance note ran off a 16:9 slide

[Issue #618](https://github.com/edmozley/freeitsm/issues/618), reported by @loganuk on 24 Dec 2026 (7.6.0). Fixed 25 Dec 2026.

## What you saw

A Report Pack in the 16:9 slide layout with the **SLA Compliance** block on it: the italic note under the table ("Tickets closed in the period. A target is met when...") carried on in one line past the right-hand edge of the slide.

![The reporter's screenshot](https://github.com/user-attachments/assets/827bad1e-22d8-4421-bd31-8882b47b2ff9)

## What was wrong

Report Packs draw every page themselves (`assets/js/report-packs/engine.js` measures each block and places each line, so the preview, the PDF and the PowerPoint come out the same). Table cells were wrapped to their column with `wrapPlain()`, but a table's **footnote** was drawn as a single line, whatever its length:

```js
// Before
footDraw = [txt(0, baselineFor(1, fs), footNote, st)];
footH = lh + 2;
```

On an A4 portrait page the SLA note just about fits. A 16:9 slide is shorter and its blocks narrower, so the line ran off.

## It was 4 places, not 1

The same single `txt()` line drew three other messages that FreeITSM writes (and translations make longer):

| Where | What |
|---|---|
| A table block's footnote | the #618 SLA Compliance note, the PO "capped" notes |
| Under a block's title | the "snapshot" note on a saved pack |
| The Uptime block | its "nothing to show" message |
| The Timeline (gantt) block | its "nothing to show" message |

Headings and block titles that people type themselves were left as they are.

## The fix

Each now wraps to the block's width, and the block's height counts every line:

```js
// After (the footnote)
const st = themeStyle(theme, { size: fs, i: true, color: '#666666' });
const ls = wrapPlain(footNote, width, st);
footDraw = ls.map((l, j) => txt(0, baselineFor(1 + j * lh, fs), l.text, st, l.width));
footH = ls.length * lh + 2;
```

| File | Change |
|---|---|
| 🔴 `assets/js/report-packs/engine.js` | the four messages wrap; `measureBlock` exported for the test |
| 🟢 `reporting/packs/designer.php` | `engine.js?v=5` |
| 🟢 `tests/report-pack-note-wrap.php` | new |

## How it was proved

`tests/report-pack-note-wrap.php` loads the real engine in headless Chrome, measures each of the four cases at 120 mm (half a slide) and checks every line of text ends inside the block, and that the long footnote broke onto several lines. **The control:** the same test against the old engine (with only `measureBlock` exported) fails all 5 checks, each naming the text that ran off; the fixed engine passes 5/5. `report-pack-slides`, `report-pack-project-gantt` and `report-pack-sla` still pass.

Not proven by a picture: I checked the layout numbers, not a screenshot of a rebuilt slide.

## What this means for you

Notes under tables, and the "nothing to show" messages, now wrap inside their block on every page size. Nothing to set or rebuild - open the pack again (a hard refresh, Ctrl-F5, picks up the new engine).

## Related

- [Report Packs](Report-Packs) · [Bugs resolved](Bugs-Resolved)
