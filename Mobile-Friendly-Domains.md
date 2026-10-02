# Mobile‑Friendly: Domains

> **Scope:** all seven pages — the register, the table view, the dashboard, registrar accounts, a domain's page (and its Edit dialog), settings, and the guide.
> **Layers:** `mobile.css` LAYERS 41a–41h, and `mobile.js` LAYER 41 (the register's filter sheet) plus two `FEEDS` entries.
> **Parent:** [Mobile‑Friendly](Mobile-Friendly) · **Techniques:** [§3](Mobile-Friendly-Techniques#3-the-ios-reflow-to-desktop-trap), [§4](Mobile-Friendly-Techniques#4-section-sheets), [§10](Mobile-Friendly-Techniques#10-aligning-numbers-grid-not-flex-wrap), [§11](Mobile-Friendly-Techniques#11-card-feed-or-horizontal-scroller), [§21](Mobile-Friendly-Techniques#21--give-a-card-feed-its-column-headings-back--harvested-not-hardcoded), [§23](Mobile-Friendly-Techniques#23--the-flexbasis-that-has-to-be-a-middle-value), [§28](Mobile-Friendly-Techniques#28--a-page-that-fits-the-width-can-still-be-unreachable), [§31](Mobile-Friendly-Techniques#31--a-chooser-must-not-be-made-of-the-things-it-filters)

---

## Where it started

[Domains](Domains) arrived after the rollout had finished, so it was built with `mobile.css` linked on every page, the link correctly **after** each page's own CSS ([§9](Mobile-Friendly-Techniques#9-load-order)), markers on five of seven pages, and a `@media (max-width: 900px)` block of its own that stacks the register's sidebar above the list. Nothing spilled sideways on any page. That is a good starting position, and also why the measurement run alone would have called it done.

Measured at 360×740 through an explicit‑width iframe ([§8](Mobile-Friendly-Techniques#8-verifying-without-a-device), [§30](Mobile-Friendly-Techniques#30--a-clipping-body-cannot-report-an-overflow)), then **looked at**:

| Page | Found | Answer |
|---|---|---|
| Register | Search, ten views and six filters stacked above the list — a screen and a half before the first domain. Six stats one per row. A ten‑column table cut off after Status. | Sidebar → a [§4](Mobile-Friendly-Techniques#4-section-sheets) sheet behind a **Filters** bar; stats two‑up; the table → a card feed |
| Dashboard | Seven stats one per row | Two‑up |
| A domain | Six tabs wrapping into three ragged rows; "All checks" 14px past its card | One swipeable tab row; card headings wrap |
| Accounts | Seven columns clipped after two | A card feed |
| Table view | — | Already answered by the shared `.dt-*` layer (LAYER 15) |
| Settings | — | Already answered by the shared settings layer (tabs swipe, config tables scroll sideways) |
| Guide | — | Already answered by the shared guide layer |
| **Every page** | Every field **13px** | **16px** module‑wide ([§3](Mobile-Friendly-Techniques#3-the-ios-reflow-to-desktop-trap)) |

---

## The scrolling shell: an inline style becomes a class

Three pages (dashboard, accounts, a domain) scroll inside a wrapper that was written inline:

```html
<div style="height:calc(100vh - 62px);overflow-y:auto;background:var(--app-bg,#f5f5f5)">
    <div style="padding:20px 26px 40px">
```

Two problems on a phone: the header is not 62px, and `100vh` runs under Safari's address bar, hiding the bottom of the page. And an inline style can only be beaten with `!important`.

[§9's](Mobile-Friendly-Techniques#9-load-order) third option — *give the markup a class and change nothing else* — taken one step further: the inline styles moved into `domains.css` as `.dom-shell` / `.dom-shell-pad` **with the same values**, so the phone layer has a normal selector:

```css
body[data-mobile-module="domains"] .dom-shell {
    flex: 1 1 auto; height: auto; min-height: 0;   /* §28: min-height or nothing scrolls */
    overflow-y: auto; overflow-x: hidden;
}
```

Moving a style out of the markup *is* a desktop change, so it is proven rather than argued: at 1100px the shell computes `height 738` (= `innerHeight − 62`), `overflow-y: auto`, `padding: 20px 26px 40px`, and the desktop control below returns identical.

## The register

### The sidebar as a sheet

`mobile.js` moves the **real** `.dom-sidebar` into a full‑screen sheet opened from a bottom **Filters** bar, and moves it home when the viewport leaves mobile — so every listener `domains-register.js` attached keeps working, and the desktop never builds the sheet or the bar. The bar shows the current view beside the word ("Filter · Needs attention"), **harvested from the view's own button**, so the list's state is visible without opening anything and no string was invented.

The sheet **closes on a view** (an arrival — what you chose is behind it) and **stays open on the search box and the drop‑downs**, because you often set several. That distinction is the [System Wiki](Mobile-Friendly-System-Wiki) round's lesson.

### 🔴 The listener that never saw its own tap

The first run: tap a view, the list changed — and the sheet stayed open on top of it.

```js
sheetBody.addEventListener('click', function (e) {
    var btn = e.target.closest('#domViews button');   // null!
    if (btn) setOpen(false);
});
```

The page's own click handler **re‑renders `#domViews`** to move the highlight. Bubbling runs after it, so by then the tapped button has been replaced and is no longer inside `#domViews` — `closest()` walks up a detached node and finds nothing. The fix is one argument: listen in the **capture** phase, which runs before the page's handler.

```js
sheetBody.addEventListener('click', handler, true);
```

> 🔑 **A delegated listener that asks "where was this tapped?" must ask before the page redraws the answer.** This is [§31](Mobile-Friendly-Techniques#31--a-chooser-must-not-be-made-of-the-things-it-filters)'s test again — *change the choice and assert the screen changed* — and only driving it found it: every measurement of the open sheet passed.

### The table as a card feed

Ten known columns, read one domain at a time: a feed ([§11](Mobile-Friendly-Techniques#11-card-feed-or-horizontal-scroller)). Status, name and grade speak for themselves; the expiry, renewal, registrar, certificate and owner get their headings back ([§21](Mobile-Friendly-Techniques#21--give-a-card-feed-its-column-headings-back--harvested-not-hardcoded)), harvested from the hidden `<thead>`:

```js
{ table: 'body[data-mobile-page="domains-register"] #domTable', columns: [3, 4, 5, 7, 8, 9] }
```

The protection icons (lock, registry lock, DNSSEC) are SVG with no text, so the harvester rightly declines to label them; they lead the facts line as a set of badges instead.

### ⭐ Three passes to one card shape

The feed took four screenshots to get right, and every one of them passed every measurement.

1. **Every fact on its own line** → seven‑line cards that read like a spreadsheet. The facts now flow as one wrapping line, and the checkbox is absolutely positioned in the corner with the card indented past it, so no cell needs its own offset.
2. **[§23](Mobile-Friendly-Techniques#23--the-flexbasis-that-has-to-be-a-middle-value) met in the data** — with `flex: 1 1 60%` on the name, a *short* name let the status climb onto the first line and a long one did not. Name and grade now fill the line exactly, so the status always starts the second:
   ```css
   #domTable tbody td:nth-child(2) { flex: 1 1 calc(100% - 44px); }   /* + 28px grade + 12px gap */
   ```
3. **A long status** ("Letting lapse") wrapped the expiry, and the icons rode up beside it on the right. A **forced line break** fixed it — a zero‑height, full‑width flex item placed by `order`:
   ```css
   #domTable tbody tr::after { content: ""; order: 5; flex: 0 0 100%; height: 0; }
   #domTable tbody td:nth-child(8) { order: 6; }          /* the icons start the facts line */
   ```

> ⭐ **A flex row has no "new line here" — but a full‑width item of zero height is one.** Put it at the `order` where the line must break and everything after it starts at the left, whatever the content before it did. It is the deterministic answer when [§23](Mobile-Friendly-Techniques#23--the-flexbasis-that-has-to-be-a-middle-value)'s middle basis is not enough because *two* lines depend on the data.

## A domain's page

The six tabs (`#domTabs`, the shared `.tabs`/`.tab` classes) become one swipeable row — the same idiom as the settings tabs and `.detail-tabs`. Card headings that carry a link ("All checks", "See all") now wrap instead of poking past the card. The **Edit** dialog is a `.modal-content`, so LAYER 3 already makes it a full‑screen sheet; measured anyway: 28 fields all inside, the three date fields already reset by LAYER 3 and still fitting when forced to the 210px an iPhone needs ([§20](Mobile-Friendly-Techniques#20--a-native-date-input-ignores-the-width-you-give-it)), the customer picker's results inside the sheet, Save on screen.

## Verification

At 360×740, on every page: nothing off either edge (`left < 0` included); the page's scroller found, scrolled to the end, and **what is under the finger changed** ([§13](Mobile-Friendly-Techniques#13--a-sticky-header-taller-than-its-scrollport), [§28](Mobile-Friendly-Techniques#28--a-page-that-fits-the-width-can-still-be-unreachable)); every field 16px (the one exception is a colour picker, excluded by design); no script errors. On the register: the sheet opens, holds the real sidebar, closes on a view, **the list changes**, the bar's label follows, and a drop‑down keeps it open; 45 labelled cells.

⚠️ One red from the first run was the probe's own ([§30's addendum](Mobile-Friendly-Techniques#30--a-clipping-body-cannot-report-an-overflow)): it took a hidden dialog's body for the page's scroller on two pages. Excluding `.modal` found the real one, `.dom-shell`, scrolling to the end.

**Desktop control** at 1100px on all seven pages — fingerprint every element's box, disable `mobile.css` in place, fingerprint again: **identical**, 5,695 boxes. Plus the [§30 blind spot](Mobile-Friendly-Techniques#30--a-clipping-body-cannot-report-an-overflow): the Filters bar and sheet are never built at desktop width, the sidebar is in its home, and no `data-mobile-label` is stamped.

## Still owed

- **The dashboard's grade chart** clips its last legend entry ("Not checked yet") at 360px. The legend is drawn by Chart.js on a canvas, so CSS cannot reach it; it needs the chart's own legend position to change at phone width, which is a `domains.js` change, not a layer.
- **A device pass.** Everything here is headless; iOS gesture handling and the real address bar are not.

---

**See also:** [Domains](Domains) · [Mobile‑Friendly](Mobile-Friendly) · [Techniques](Mobile-Friendly-Techniques) · [Mobile: Checklists](Mobile-Friendly-Checklists) (the same filter‑sheet pattern)
