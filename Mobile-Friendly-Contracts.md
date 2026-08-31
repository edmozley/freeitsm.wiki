# Mobile‑Friendly: Contracts

The fourteenth module brought along, and the largest single round of the rollout: **22 pages** — the contracts list, a contract's detail and edit views, suppliers, contacts, settings, the in‑app guide, a printable equipment report, and the **thirteen‑page RFP Builder** that hangs off the same navigation. Shipped in **#1362-#1365**, polished in **#1366-#1374**. `mobile.css` **v93** / `mobile.js` **v35**, **LAYER 28** (28a–28l), and **76 pages** now link the shared layer.

> Read [Mobile‑Friendly](Mobile-Friendly) first for the strategy and the one hard rule, and [Techniques & Tricks](Mobile-Friendly-Techniques) for the code‑level catalogue this round draws on and adds to.

---

## Where it started

| | |
| --- | --- |
| `docScrollW` at a 360px viewport | **1262** on twenty of the twenty‑two pages |
| Pages already contained | **one** — `rfp-builder/preview.php`, at 345 |
| `.rfp-main` usable width | **100px** |
| Widest table | `audit.php`, **1004px** of content |
| Tallest crushed cell | `extracted.php`, **129px wide × 358px tall** |

The `1262` is the interesting number, because it was **the same on all twenty pages**. A figure that identical is never the module — it is the shared header row, exactly as it was for [Watchtower](Mobile-Friendly-Watchtower), [Problem Management](Mobile-Friendly-Problem-Management) and [Change Management](Mobile-Friendly-Change-Management). Linking `mobile.css` took all twenty to 360 with no module CSS written at all.

What opting in did **not** fix is the rest of this page.

---

## The shell is one shape written twice

`.contracts-layout` and `.rfp-layout` are the same declaration — `display: flex`, `height: calc(100vh - 48px)`, a 260px sidebar, a `flex: 1` main — and both fill that sidebar with the same `.sidebar-section` / `.sidebar-stat` / `.sidebar-link` / `.sidebar-add-btn` classes. Every rule in 28a is written against both selectors, so the RFP Builder inherited the entire shell for the cost of a comma.

Half of Change Management came free the same way, but by coincidence of naming. This is the first round where it was free **by design**, and it is worth checking for at the start of a module rather than discovering halfway through.

The sidebar becomes the compact header strip Problem Management settled on: the search and New buttons share the top line, the figures become a horizontal chip row, the quick links become another. It uses **wrapping flex rather than PM's two‑column grid**, because the two sidebars do not hold the same things — contracts has a search button *and* an add button, the RFP Builder has only the add button. `flex: 1 1 140px` lets the pair share a row where there are two and lets the single one take the whole width where there is one, with no page‑specific rule and no `:nth-child` to go stale.

The sections are keyed on **what they contain** (`:has(.sidebar-stat)`, `:has(.sidebar-links)`) rather than on position, for the same reason: the two sidebars hold the same sections in a different order and a different count.

### ⚠️ The quick links are *not* hidden, and the first instinct was wrong

On the contracts sidebar the four links genuinely duplicate `.header-nav` — Suppliers, Contacts, RFP Builder, Settings are all in the views drawer already. Hiding the row would have saved ~180px.

But the RFP Builder's two links are **"Back to contracts"** and **its own help page**, and the header's Help button goes to `contracts/help.php` — a different document. Hiding the row would have left the RFP Builder with no link to its guide at all. A shared rule has to be right for every page it reaches.

---

## 🔴 The 16px sidebar that only opens on hover

Contracts has a per‑analyst **left panel** preference. Set to `hover`, `contracts/includes/header.php` puts `.contracts-sidebar-hover` on `<html>` **server‑side** and collapses the sidebar to a 16px rail that expands on `:hover`.

On a phone there is no hover. The search box, the five figures, the quick links and the New contract button were all inside a 16px strip that **could not be opened at all**.

This is [iOS lesson #4](Mobile-Friendly#4-desktop-localstorage-modes-leak-onto-mobile) — a desktop‑only mode leaking onto mobile — with the state on the **server** rather than in `localStorage`. There is no function to wrap and no class to strip in JS: it is on the page before any script runs. CSS is the only lever.

### …and it exposed a gap in the load‑order rule

The rule that collapses the rail is `(0,3,0)` and lives in a `<style>` block that `header.php` emits **inside `<body>`** — that is, *after* `mobile.css` in document order. [§9](Mobile-Friendly-Techniques#9-load-order) says to link `mobile.css` after the page's own `<style>`, and every page here does. It was still not enough.

> 🔑 **A shared include can put a stylesheet after the page's `<head>`.** "Link `mobile.css` last" is a rule about the page, and a page is not the only thing that emits CSS. Where an include does, win on **specificity** instead — `html.` prefixed here to make it `(0,3,1)`, no `!important`.

### ⭐ And it explained why two identical shells measured differently

`.contracts-sidebar-hover` scopes to `.contracts-layout .contracts-sidebar` only — it never matched `.rfp-sidebar`. So the preference was **accidentally shielding the contracts pages** from the 260px squeeze while the RFP Builder took it at full force and left its content 100px wide.

Two pages built from the same shell measuring differently was the thread worth pulling, and it led to both the bug and the reason it had been invisible.

---

## 🔴🔴 Nine modal shells, and LAYER 3 can see one of them

The wiki records this trap twice already: Problem Management had a modal class of its own, and so did Change Management. Contracts has **nine**, which changes the answer.

```
.cv-modal   .modal-card   .modal-edit-shell   .edit-modal   .stream-modal
.modal-shell   .modal-history-shell   .batch-modal
(+ .modal-content — the one LAYER 3 actually covers)
```

This is not cosmetic. **LAYER 3 carries the anti‑zoom rule**, and [iOS lesson #1](Mobile-Friendly#1-the-16px-focus-zoom-cascade-the-big-one) is that a field under 16px makes Safari zoom on focus → the sheet spills → Safari reflows to a desktop‑width layout → `max-width: 768px` **stops matching at all**. One unreached modal does not degrade gracefully; it switches the entire mobile layer off. Nine unreached shells is nine ways to lose the whole thing, on a module whose forms are mostly dates.

### Key on the overlay, not the shell

Enumerating nine class names is what [15e already called](Mobile-Friendly-Techniques) "losing to the codebase". Every one of the nine is **the child of an overlay**, and there are only three overlays:

```css
[data-mobile-module="contracts"] .modal-backdrop  > *,
[data-mobile-module="contracts"] .modal-overlay   > *,
[data-mobile-module="contracts"] .cv-modal-overlay > * { /* full-screen sheet */ }
```

Three names instead of nine, and it covers the tenth shell nobody has written yet.

### ⚠️ …and it must be scoped, which is what the module marker is for

`.modal-overlay` is **also** the class name used by Change Management, Tasks, the ticket inbox, the login page and the reporting logs; `.modal-backdrop` is `system/integrations`'. A bare `.modal-overlay > *` would have silently restyled the modals of five other modules, three of them already shipped and device‑tested.

That is [§15](Mobile-Friendly-Techniques#15--a-generic-class-name-is-usually-two-modules-class-name) precisely, and it is the fault that no measurement of the page you are working on can find. Every page in this module carries `data-mobile-module="contracts"` for this reason, and the generic names — `.section-card`, which Change Management's settings page also uses — are scoped through it or through `.contracts-main` / `.rfp-main` / `.page-wrap`.

---

## Six card feeds, and three that stayed tables

[§11](Mobile-Friendly-Techniques#11-card-feed-or-horizontal-scroller) taken nine times.

**Feeds** — the contracts list, contacts, suppliers, the RFP list, RFP documents, RFP extracted requirements. Each is read one row at a time, the columns are ours rather than user‑chosen, and one of them is outright prose: the requirement text on `extracted` measured **129px wide and 358px tall** before this round, which is a sentence rendered as a column of single words. It is now a 300×105 paragraph.

**Scrollers** — `.heatmap` (coverage), `.winners-table` (compare), `.ai-log-table` (view) and `.audit-table` (audit). The first two put a **supplier per column**; the last two are 8 and 9 columns with four numeric ones (tokens in, tokens out, cached, time) that you read by scanning down. Settings keeps its sideways scroll too, per Ed's #1004 rule that every table on every settings screen behaves the same way.

### 🔴 A `<thead>` in the markup is not the column list

`compare.php` ships **two** static `<th>` — Category and Winner — so a grep of the file said "four columns, two of them names, a comfortable card feed", and one was built. The rendered row is `Category | 5.00 | 5.00 | Tied`: the middle columns are emitted **one per supplier** by the page's own JS, so the real column count is not in the source and is not fixed.

That puts it squarely in §11's right‑hand column — *the columns are user‑chosen or open‑ended* — and the feed rendered two unlabelled `5.00`s stacked under a category, which is the least readable form of a comparison there is.

> ⭐ It was caught by dumping the **first rendered row's cells** instead of reading the `<thead>`. A table whose columns come from data cannot be counted in the editor; §11's questions have to be asked of the page.

### The harvested headings, promoted

[§21](Mobile-Friendly-Techniques#21--give-a-card-feed-its-column-headings-back--harvested-not-hardcoded) was written for Forms against `#formsTable`. It is the second module's turn and the rule was identical, so `td[data-mobile-label]::before` is now **general** rather than copied — `mobile.js` only stamps the attribute on tables named in its `FEEDS` list, so a table it has never been pointed at cannot pick it up by accident.

This round is the argument for §21 existing. Under §11 alone a seven‑column contracts list was a marginal call and an **eight**‑column RFP list was not a feed at all; in both cases the only objection was that some columns cannot speak for themselves. The commonest case here is **two names in a row**, which no column count reveals: the contracts list puts Supplier beside Owner — a company and a person, both plain text — and the suppliers list puts Legal name beside Trading name, two names for the *same* organisation. Unlabelled, the second of each pair is unreadable.

---

## ⚠️ The nav that a CSS‑only opt‑in hides

`.header-nav` is parked at `transform: translateX(100%); visibility: hidden`, and only `body.mobile-views-open` brings it back — a class **only `mobile.js` sets**. A page that links `mobile.css` and not `mobile.js` therefore has its module navigation permanently hidden with no way to open it.

Service Status and Watchtower are described as having "no `mobile.js` branch", which means no new *code* in the file — both still link it, as does every opted‑in page. Measured before the fix on `contracts/index.php`: `visibility: hidden`, shifted 266px off‑screen, and **no hamburger element in the DOM at all**.

> 🔑 "This module needs no JavaScript" is a statement about the *contents* of `mobile.js`, never about whether to load it. All twenty app‑shell pages link both files.

---

## Two pages that deliberately do not link `mobile.css`

`equipment-report.php` and `rfp-builder/preview.php` carry **their own `@media (max-width: 768px)` block** instead — the documented exception under [Where mobile CSS actually lives](Mobile-Friendly#where-mobile-css-actually-lives--two-placements), the same call the landing page makes. Both are plain scrolling documents with no app shell, and LAYER 2's unconditional `body { display:flex; height:100dvh }` would clip them.

The equipment report's block also stays out of `contractReportCss()`, where the rest of its rules live, because **that function is shared with `api/contracts/email_equipment_report.php`** — the same stylesheet is inlined into an email. Email clients treat `@media` wildly differently and none of that is testable from here, so the screen gets its own rules on the screen's own page.

Its six‑column table scrolls rather than becoming a feed: three of the six columns are bare codes (serial, asset tag, reference), which is exactly what §21 exists for, and §21 needs `mobile.js` to harvest the headings — which this page has no other reason to load. A feed would have been six unlabelled values.

---

## Lessons this round added to [Techniques](Mobile-Friendly-Techniques)

- **[§23](Mobile-Friendly-Techniques#23--the-flex-basis-that-has-to-be-a-middle-value)** — a card's identifier needs `flex: 1 1 60%`, and *both* obvious values are wrong. `auto` let a 273px filename claim the whole line and push its own status badge to the next row; `0` let the badge and two counts crowd onto the header line and squeeze a name into 65px wide by 60px tall. The tell was one page in six laying out differently under identical rules — **the difference was the data, not the CSS**.
- **[§24](Mobile-Friendly-Techniques#24--a-shared-include-can-emit-css-after-your-stylesheet)** — the load‑order gap above.
- **A rule that half‑works.** `padding` from a rule applied while `grid-template-columns` from the *same* rule did not. A rule that does not match changes nothing (§9); a rule that is obeyed and then undone by its children looks completely different. Here `.detail-group.full-width { grid-column: span 2 }` made a one‑column grid create an **implicit second column** — 15e's trap, met again — and the fix keys on the grid (`> *`) rather than on the five different names those spanning children have across three files.
- **Third time for `inbox.css`.** `.form-grid .form-group.full-width` at `(0,3,0)` beat the override no matter what order the files loaded in, exactly as `inbox.css:2653` did to LAYER 3's anti‑zoom rule and `inbox.css:2549` did to 16i's modal inset. **Grep a shared stylesheet for the class you are overriding** — a rule that loses on specificity looks identical to one that was never written.
- **The overriding rule can be your own.** A later duplicate in the same layer quietly undid a `minmax(0, 1fr)`.
- **A shape, not a class.** The crushed page header was fixed on `.contract-card-header` from a screenshot; the identical fault sat on `.page-header` across nine RFP pages and turned up on the next screenshot, taken for something else. `justify-content: space-between` on a flex row containing a heading is the signature — **grep for the shape once you have found it**.

---

## What the checks did and did not catch

| Fault | Contained? | Uncontained count | Found by |
| --- | --- | --- | --- |
| Header row 1262px wide | ❌ | 0 | `docScrollW` |
| `.rfp-main` at 100px | ✅ | 0 | pane width vs parent |
| Requirement cell 129×358 | ✅ | 0 | cell geometry (§19) |
| Detail header crushed to ~130px | ✅ | 0 | **screenshot only** |
| `.page-header` on nine pages | ✅ | 0 | **screenshot only** |
| Nav drawer unreachable | ✅ | 0 | driving the hamburger |
| `.winners-table` wrongly a feed | ✅ | 0 | dumping a rendered row |
| Modals invisible to LAYER 3 | ✅ | 0 | grepping class names |

Seven of the eight were invisible to every containment number, and two of those needed a picture. That is [§11's](Mobile-Friendly-Techniques#11-card-feed-or-horizontal-scroller) "overflow gets reported; crushing does not" holding for the fourth module running.

**Desktop is provably untouched**: at 1100px, every page measures identically to the pristine stylesheet — `docScrollW=1258`, `.rfp-sidebar` 260px, `.contracts-sidebar` 16px, `.contract-card-header` still a row, `.contract-details` still `474px 474px`.

---

## Polish pass 1 (#1366-#1374)

Ed's first review of the shipped round. Nine items, of which four were bugs rather than layout:

| # | What | Root cause |
| --- | --- | --- |
| 1 | The quick-links row duplicated the drawer | Judgement call reversed &mdash; see below |
| 2 | No padding around Search / New contract | The hover rail's `padding: 0` at (0,3,0) beat the strip's `padding: 12px` |
| 3 | Totals as dashboard cards, not chips | The one figure people open the module for was behind a swipe |
| 4 | Actions as a bottom icon bar | LAYER 5 / 17k's pattern, third user |
| 5 | Terms bullets outside the panel | `inbox.css`'s global `* { padding: 0 }` strips a `<ul>`'s indent |
| 6 | Save/Cancel not at the bottom | `sticky` cannot escape its parent; plus a `-30px` bleed against a 12px parent |
| 7 | Empty document-removal confirmation | `showConfirm` takes an object; it was passed a string |
| 8 | No full-screen button on the terms editor | Plugin absent |
| 9 | Dark-mode switches invisible when off | Track painted with a **surface** token |

### ⚠️ The quick links: I kept them, and that was wrong

The shipped round deliberately kept the row, reasoning that hiding it would cost the RFP Builder the only link to its own guide. Ed's answer was that the four contracts links are in the hamburger and should simply go. The right fix was there all along and more precise than either position: hide the **contracts** row entirely and, on the RFP Builder, hide only the one link whose destination is already in the drawer (`../`), keeping `help.php`. Keying on the href states the actual test &mdash; *is this already in the drawer* &mdash; instead of guessing from the row.

### 🔴🔴 The one that matters most: I altered the desktop

The bottom icon bar needs icon spans in the markup. I added them **and styled them in view.php's own stylesheet**, which put emoji beside every button label on the desktop contract screen. Ed spotted it immediately:

> *"we now have emoji icons on the desktop version buttons... we need to be really careful that mobile friendly work does not alter desktop otherwise it doubles my work checking."*

That is the rollout's [one hard rule](Mobile-Friendly#the-one-hard-rule-never-break-desktop), and the failure is worth recording precisely because the rule was being followed everywhere else in the same change.

> 🔑 **`mobile.css` is `@media`-only by design, so it can only ever REVEAL &mdash; it cannot set a desktop default.** Anything a mobile layer shows must therefore be hidden **at source**, in the page's own stylesheet. That is the wiki's existing *"injected chrome must be hidden off-mobile"* corollary, and it applies to markup the page ships as much as to nodes `mobile.js` injects. `.cv-act-icon { display: none }` in view.php, `display: inline` inside the media block.

The same audit caught three more leaks in the same change, all reverted to mobile-only:

- **`title` attributes** on the five buttons &mdash; needed only when the label is hidden, so they are now stamped by `mobile.js` behind `mq.matches` and removed again when the viewport leaves mobile. Zero invented strings: the text is harvested from the button's own `.cv-act-label`, the same trick [§21](Mobile-Friendly-Techniques#21--give-a-card-feed-its-column-headings-back--harvested-not-hardcoded) uses for column headings.
- **A border on two secondary buttons**, which Ed had not asked for.
- **The list-indent fix**, moved from view.php into LAYER 28l. The cause is width-independent, but the desktop panel's 30px of padding absorbs the markers, so there is nothing to fix there.

**Two changes remain deliberately global, and both were flagged rather than slipped in:**

- **The switch track** (#9). It was `#f8f8f8` on a white panel in light mode too, so it was near-invisible at every width in both themes &mdash; a reported bug, not mobile work. Gating it would have left the desktop carrying the fault Ed had just asked to have fixed.
- **The full-screen button** (#8), which he asked for. It is appended to the **end** of the desktop toolbar, exactly where `lms-editor.js` puts it, so a desktop user gains one button and nothing moves. On a phone it goes **first**, because at 360px TinyMCE's own overflow collapsed the bar to `undo redo …` and buried the one control that rescues a 300px editor. Branched on `matchMedia`, so above 768px the desktop config is byte-identical.

### 🔴 A backtick in a comment is still a backtick

The icon markup went into `renderContract()`'s template literal along with an HTML comment explaining it &mdash; and that comment contained backticks. It closed the template string and took the whole `<script>` block with it: `renderContract` and `loadContract` both came out `undefined` and the page sat on *"Loading contract..."*. Caught by asserting `typeof renderContract` rather than by looking at the page, which showed only a plausible-looking loading state.

### The empty confirmation box (#7), and why it could not fail loudly

`window.showConfirm` takes an **options object**. `documents.js` passed the message as a bare string, so `opts.message` was `undefined` and the dialogue rendered a title, an OK and a Cancel with **no question in it**. The browser `confirm()` fallback took the same string and read correctly, which is why it only ever showed where the app dialogue was present.

> 🔑 **A helper whose argument is a string in one branch and an object in the other cannot fail loudly.** Both are truthy, both resolve, and the only symptom is a missing sentence. Proven with a negative control: calling it the old way still renders *"Confirm / Cancel / OK"* and an empty body.

This affected **every record type that can hold documents**, not just contracts.

---

## Still owed

- **A real device pass.** Everything here was verified in a headless 360px iframe driving the real authenticated pages, plus a 1100px desktop positive control. That finds overflow and crushing; it cannot judge a tap target or an iOS date picker, and [§20](Mobile-Friendly-Techniques#20--a-native-date-input-ignores-the-width-you-give-it) is emphatic that a desktop browser cannot show you the native control at all. A contracts module is mostly dates.
- **`aria-label` on the icon‑only row actions.** The feeds end in a row of icon buttons with no accessible name — the same sweep the whole rollout still owes.
- **The RFP Builder's editor** (`document.php`) uses TinyMCE. Change Management's round found that a rich‑text editor on a phone wants [cards plus one editor built on demand](Mobile-Friendly-Change-Management); this round contained it and stopped there.
