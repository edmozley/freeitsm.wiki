# #611 - A contract's description lost its line breaks

**Reported:** December 2026 by @bigtrodat ([#611](https://github.com/edmozley/freeitsm/issues/611)) · **Module:** Contracts · **Fixed:** after 7.5.0, in the next release

## What you saw

A contract description typed on several lines - a list of details brought over from an old system, say - looked right in the edit form, but on the contract page it ran together into one long paragraph, every line break turned into a space.

| Before | After |
|---|---|
| ![The description as one run-on paragraph](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/611-before.png) | ![The description with its lines](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/611-after.png) |

## What was wrong

Nothing was lost. The description was stored exactly as typed, and the edit form (a text box) showed it so. The contract page drew it like this:

```javascript
// contracts/view.php - before
<div class="value">${escapeHtml(c.description)}</div>
```

`escapeHtml()` is right here - it stops a description from being read as HTML - and it leaves the line breaks in the text. But HTML folds line breaks and runs of spaces into a single space unless the element says otherwise, and `.detail-group .value` did not.

## It was one place, not several

I looked for the same mistake across the Contracts module. Only the description is a multi-line box on the contract form. A supplier's **Comments** are shown with a `multiline` class that already keeps the lines (`.view-value.multiline { white-space: pre-wrap; }` in `contracts/suppliers/view/index.php`) - the contract page simply had not been given the same rule. A product's description in Contracts -> Settings is shown in a one-line list, on purpose.

## The fix

```javascript
// contracts/view.php - after
<div class="value multiline">${escapeHtml(c.description)}</div>
```

```css
/* GH #611: a description typed on several lines keeps them - the same rule as a
   supplier's comments (.view-value.multiline). TRAP: escapeHtml() keeps the line
   breaks in the text, but HTML folds them into spaces unless this is set. */
.detail-group .value.multiline { white-space: pre-wrap; overflow-wrap: anywhere; }
```

`pre-wrap` keeps the line breaks and still wraps long lines; `overflow-wrap: anywhere` stops one very long word or address from pushing past the edge. The text is still escaped exactly as before.

## Files

| File | Change |
|---|---|
| 🔴 `contracts/view.php` | The description gets `multiline`, and the rule for it |
| 🟢 `tests/contract-description-lines.php` | New test |

## How it was proved

`tests/contract-description-lines.php` opens the real contract page in headless Chrome for a ZZ611 contract whose description has seven lines (one blank), and reads what was drawn: the number of lines and the white-space.

- **On the old code** (the control): 1 line, `white-space: normal` - 3 checks failed.
- **On the new code**: 7 lines, `pre-wrap` - 5 of 5 passed.

The other Contracts tests still pass (`contract-assets` 24, `contracts-data-protection` 20).

## What this means for you

Nothing to do. Descriptions already saved show their lines as soon as you upgrade - they were stored correctly all along.

## Related

- [Contracts](Contracts) · [Bugs resolved](Bugs-Resolved) · [Developer tests - Assets & CMDB](Developer-Tests-Assets#testscontract-description-linesphp)
