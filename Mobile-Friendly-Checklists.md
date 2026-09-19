# Mobile‑Friendly: Checklists & SOPs

> **Scope:** all four pages — the list, the editor, settings, and the guide.
> **Layers:** `mobile.css` LAYER 40. No JavaScript of its own.
> **Parent:** [Mobile‑Friendly](Mobile-Friendly) · **Techniques:** [§9](Mobile-Friendly-Techniques#9-load-order), [§14](Mobile-Friendly-Techniques#14--min-width-auto--the-flex-item-that-will-not-shrink), [§30](Mobile-Friendly-Techniques#30--a-clipping-body-cannot-report-an-overflow), [§32](Mobile-Friendly-Techniques#32--a-pane-with-no-width--and-the-fix-that-moves-nothing)

---

## The module that arrived half‑converted

Checklists is the first module contributed from outside the project, and it was built with `mobile.css` **already linked on every page**. Three of its four pages therefore measured clean before anything was done to them, which is a genuinely good starting position and also the reason two faults went unnoticed for a release.

What was missing was not rules but **scoping**: not one of the four pages carried a `data-mobile-page` marker, so nothing in `mobile.css` could be aimed at the module even if it had needed to be.

⚠️ And on the list page the link sat **above** the page's own `<style>` block:

```html
<link rel="stylesheet" href="../assets/css/mobile.css?v=148">   <!-- line 71 -->
<style> .chk-layout { display: flex; height: calc(100vh - 48px); } </style>
```

That is [§9](Mobile-Friendly-Techniques#9-load-order) exactly — every same‑specificity rule in `mobile.css` loses on document order — and it is easy to miss precisely because the link *is there*. A page with no link at all announces itself; a page with the link in the wrong place looks done.

> 🔑 **"`mobile.css` is linked" is not the check. "`mobile.css` is linked after the page's own stylesheet" is.**

---

## The list page: three faults, each hiding the next

This is the useful part of the round, and it is written up in full as [Techniques §32](Mobile-Friendly-Techniques#32--a-pane-with-no-width--and-the-fix-that-moves-nothing).

```
.chk-card   left=296  w=340      <- first card starts 296px in, on a 360px screen
main.chk-main         w=100      <- the pane holding it
```

1. **The grid has a floor.** `repeat(auto-fill, minmax(340px, 1fr))` reads as *at least 340px*, so `auto-fill` lays out a 340px track on a 360px screen and the cards overflow. A real fault — fixed first, and it changed **nothing measurable**.
2. **Because the pane was already 100px.** `.chk-layout` is a flex row whose 260px sidebar carries `flex-shrink: 0`, leaving `.chk-main` one hundred pixels wide. A `1fr` track inside 100px is 100px. This is the fixed‑sidebar shape for the fifth time in the rollout, and the treatment is the usual one: stack, cap the sidebar, hand the scroller role to the main pane explicitly.
3. **And the card still would not shrink.** With the track at `1fr` inside a full‑width pane, `.chk-card` measured **489px in a 336px track** — because a grid item has `min-width: auto` just as a flex item does ([§14](Mobile-Friendly-Techniques#14--min-width-auto--the-flex-item-that-will-not-shrink)). The track was right and the item ignored it.

> ⭐ **The lesson is the order, not any of the three rules.** When a fix that should have moved something moves nothing, look **outward** before you look again at the rule you just wrote. §9 teaches this for load order; a correct rule inside a container that is already the wrong size behaves identically.

---

## What was done

| | |
| --- | --- |
| **All four pages** | `data-mobile-page` markers added (`checklists`, `checklists-help`, `checklists-edit`, `checklists-settings`) |
| **Three pages** | `mobile.css` moved below the page's own `<style>` |
| **List page** | layout stacks, sidebar capped at 32vh with the house 12px padding, `.chk-main` given the scroller role, grid to one column, card allowed to shrink |
| **Editor, settings, guide** | nothing — they measured clean and still do |

**Desktop control at 1400px**, run after moving the stylesheet because moving a stylesheet changes the cascade: flex row, 260px sidebar with its right border and 20px padding, main at 28px/36px, grid three 342px columns, card `min-width: auto` — all untouched.

---

## ⚠️ For whoever reviews the next contributed module

Both faults here came from the same place: the module was written by somebody following the pattern from the outside, and the pattern's two invisible parts are the marker and the link's position. Neither shows up in a screenshot, and one of them makes the whole stylesheet silently lose ties.

- Grep for `data-mobile-page` on every new page, not for `mobile.css`.
- Check the link is **after** the page's `<style>`.
- Then measure — three of these four pages needed nothing, and knowing that quickly is worth more than guessing at rules.

---

## Reference

- `assets/css/mobile.css` (LAYER 40). No module JavaScript.
- Pages: `checklists/index.php`, `checklists/edit/`, `checklists/settings/`, `checklists/help.php`.
- Changelog: #1770.
- Parent: [Mobile‑Friendly](Mobile-Friendly) · Siblings: [Mobile: Tickets](Mobile-Friendly-Tickets), [Mobile: Knowledge](Mobile-Friendly-Knowledge).
