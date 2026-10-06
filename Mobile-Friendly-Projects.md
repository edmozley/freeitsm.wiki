# Mobile-Friendly: Projects

> **Scope:** all four pages - the portfolio, a project's page (Overview, Plan, People, Scope, RACI, RAID, Gates, Connections, History, and its six dialogs), Projects -> Settings, and the guide.
> **Layers:** `mobile.css` LAYERS 44a-44p, and `mobile.js` LAYERS 44a (the portfolio's filter sheet), 44b (a project's sticky footer), 44c (the phase picker), 44d (the scope priority picker) and 44e (the RACI cards' member names).
> **Parent:** [Mobile-Friendly](Mobile-Friendly) · **Techniques:** [§1](Mobile-Friendly-Techniques#1-wrap-dont-edit), [§3](Mobile-Friendly-Techniques#3-the-ios-reflow-to-desktop-trap), [§4](Mobile-Friendly-Techniques#4-section-sheets), [§14](Mobile-Friendly-Techniques#14--min-width-auto--the-flex-item-that-will-not-shrink), [§20](Mobile-Friendly-Techniques#20--a-native-date-input-ignores-the-width-you-give-it), [§22](Mobile-Friendly-Techniques#22--which-drags-actually-work-on-a-phone), [§26](Mobile-Friendly-Techniques#26--a-hover-revealed-control-is-not-a-control-on-a-phone), [§28](Mobile-Friendly-Techniques#28--a-page-that-fits-the-width-can-still-be-unreachable), [§30](Mobile-Friendly-Techniques#30--a-clipping-body-cannot-report-an-overflow), [§31](Mobile-Friendly-Techniques#31--a-chooser-must-not-be-made-of-the-things-it-filters), [§32](Mobile-Friendly-Techniques#32--a-pane-with-no-width--and-the-fix-that-moves-nothing), [§10](Mobile-Friendly-Techniques#10-aligning-numbers-grid-not-flex-wrap), [§11](Mobile-Friendly-Techniques#11-card-feed-or-horizontal-scroller), [§21](Mobile-Friendly-Techniques#21--give-a-card-feed-its-column-headings-back--harvested-not-hardcoded)

---

## Where it started

[Projects](Projects) (3.2.0) was built after the rollout, so it arrived with the pattern's invisible parts right: `mobile.css` linked **after** `projects.css` ([§9](Mobile-Friendly-Techniques#9-load-order)), `mobile.js` last, and `data-mobile-module` / `data-mobile-page` on all three pages. Nothing spilled off the document on any page - `docScrollW` was 360 everywhere.

Two of the three pages were still unusable. Measured at 360x740 through an explicit-width iframe ([§8](Mobile-Friendly-Techniques#8-verifying-without-a-device), [§30](Mobile-Friendly-Techniques#30--a-clipping-body-cannot-report-an-overflow)), then **looked at**:

| Page | Found | Answer |
|---|---|---|
| Portfolio | A 240px `flex-shrink: 0` sidebar left `.prj-main` **120px** wide, holding a 300px card grid and four figures in 23px columns | Sidebar -> a [§4](Mobile-Friendly-Techniques#4-section-sheets) sheet behind a **Filter** bar that shows the current view; one card per row |
| A project | The banner's icon, text and 92px health ring in one flex row left the text **10px** wide: the name one word per line, the goal one word per line, a banner **755px** tall | Icon and ring share the first line, the text takes the full width below |
| | Lane heads the same shape: the phase name **41px** wide | Kind chip and name on line one, dates / status / Start-Finish / edit on a line of their own |
| | Task rows: seven things in one row, the title cut to "Install switches a..." | The title wraps on line one with the picker and the remove cross; who and when on line two |
| | Moving a task between phases is a drag | A phase picker on each row (44c, below) |
| | "All projects" a 17px text link; Edit and Delete at the foot of the banner | A sticky footer, Domains 41i's shape |
| | Four tabs wider than the screen | One row that swipes (41g's idiom) |
| | The remove and unlink crosses only appear on `:hover` | Revealed, 36px ([§26](Mobile-Friendly-Techniques#26--a-hover-revealed-control-is-not-a-control-on-a-phone)) |
| | 🔴 Connections: every panel cut off at the right | `minmax(0, 1fr)` - see below |
| Dialogs | Method cards three 100px columns, field grid two-up | Both one column; LAYER 3 already made them sheets |
| Guide | - | Already answered by the shared guide layer |
| **Every page** | Every field **13px** | **16px** module-wide ([§3](Mobile-Friendly-Techniques#3-the-ios-reflow-to-desktop-trap)) |

---

## The scrolling shells (44a)

Both pages are `height: calc(100vh - 62px)` shells - `.prj-layout` on the portfolio, `.prj-page` on a project. On a phone the header is not 62px and `100vh` runs under Safari's address bar. LAYER 2 already makes `<body>` a 100dvh flex column, so each shell takes the remainder - `flex: 1 1 auto; height: auto; min-height: 0` - and the `min-height: 0` is the part that matters ([§28](Mobile-Friendly-Techniques#28--a-page-that-fits-the-width-can-still-be-unreachable)). Both reserve their footer's **measured** height at the bottom, so the last card is never behind it.

## The portfolio: the sidebar as a sheet (44c CSS, 44a JS)

The Domains register's answer, under this module's names. `mobile.js` moves the **real** `.prj-sidebar` into a full-screen sheet opened from a bottom **Filter** bar, and moves it home when the viewport leaves mobile - so every listener `projects-portfolio.js` attached keeps working, and desktop never builds the sheet or the bar.

The bar carries the current view ("Filter · Live projects"), harvested from the active view's own label, so no string was invented. The sheet **closes on a view** (an arrival) and **stays open while you type** in the search box.

The view listener is in the **capture** phase, as Domains learned the hard way. This page only toggles classes on its views today, so a bubbling listener would work - but capture costs nothing and survives the day the renderer starts redrawing the list.

The figures were already two-up (projects.css's own 1100px block) and got the house density; the card grid became one `minmax(0, 1fr)` column, because `minmax(300px, 1fr)` fits one 300px track in 336px and a grid item's `min-width: auto` would still have held it ([§14](Mobile-Friendly-Techniques#14--min-width-auto--the-flex-item-that-will-not-shrink)). The cards' lift-on-hover is switched off, since it sticks after a tap.

## A project's page

### The banner (44d)

Icon (52px) and ring share the first line - the ring at the right with its caption beside it (`flex-direction: row-reverse`), so "On track / Worked out from the plan" reads into the number - and `.prj-banner-text` takes `flex: 1 1 100%` below. The ring keeps its 92px: it is set inline, and the only way to shrink it would have been `!important` against the renderer's own style, for no gain. The banner went from 755px to 273px.

### The actions in a sticky footer (44h CSS, 44b JS)

Exactly the [Domains view's 41i](Mobile-Friendly-Domains): the **real** back link, `#pvEdit` and `#pvDelete` move into a footer (each is bound by id in `projects-view.js`, so a copy would do nothing), Back becomes a chevron square, each one's own label becomes its `aria-label`, the height is measured into `--prj-vbar-h`, and above 768px every node goes back to its exact place with its exact markup.

Two differences, both deliberate:

- **Edit and Delete keep their words.** Domains has four actions and went icons-only; two actions leave room, so each is icon + its own single word.
- **The banner's buttons are drawn for a dark gradient** (white text on translucent white), so in a white bar they would be invisible. In the footer Edit takes the module's gradient and Delete a red outline, set apart on the right.

Until the project has loaded - or when it is not found - the banner is still `[hidden]`, so the footer hides Edit and Delete with `:has(#prjBanner[hidden])`: there is nothing to edit.

### ⭐ Moving a task to another phase without a drag (44c)

On desktop a task is dragged between lanes. [§22](Mobile-Friendly-Techniques#22--which-drags-actually-work-on-a-phone) is clear that this kind of drag - HTML5 `draggable="true"` - **can** fire on iOS from a long press, so "drag does not work on a phone" is not the reason. The reasons are this page's:

- the grip only appears on `:hover` ([§26](Mobile-Friendly-Techniques#26--a-hover-revealed-control-is-not-a-control-on-a-phone));
- most of the row is the task's link, and a long press on a link opens the link menu;
- a 360px screen shows about one lane at a time, so the lane you want is usually off-screen - a drag would have to scroll the page mid-gesture.

So each row gets a small **picker** button, and it opens a bottom sheet listing the plan's own lanes, with the task's current lane ticked and not choosable.

🔑 **Not one line of `projects-view.js` changed.** Choosing a lane dispatches the events the page already listens for - a `dragstart` on the row and a `drop` on the lane - so the page's own `moveTask()` makes the API call and redraws the plan. That is the [Network Mapper](Mobile-Friendly-Network-Mapper) move ([§1](Mobile-Friendly-Techniques#1-wrap-dont-edit) applied to a gesture). The events carry a **stub `dataTransfer`** defined on a plain `Event`, so no browser needs the `DataTransfer` constructor (iOS before 14.1 has none). When the plan redraws with the task in its new lane, the page's toast says "Moved" - an existing string.

**Zero new strings.** The sheet's title is the task's own title, the options are harvested from each lane's kind chip and heading, and the button's accessible name is the plan's own word for a lane ("Phase", "Stage" or "Sprint", from the first kind chip). Rows are rebuilt on every change, so the plan is watched with a `MutationObserver`; nothing is injected above 768px, and the buttons are removed when the viewport leaves mobile. A plan with no phases gets no picker - there is nowhere to move to.

The lane hint "Drag a task onto a phase to file it there" is hidden on a phone, because it describes the desktop gesture.

The first version was a full-screen sheet, and a screenshot showed four short choices at the top of an empty screen. It is now a bottom sheet over the dimmed plan, and a tap on the dimmed part closes it.

### Task rows

The title is the row's first line, wrapping instead of being cut, with the picker and the remove cross beside it; who and when (plus the subtask count and the priority, when there are any) start the second line. That needs two of the Domains feed's tricks ([41e](Mobile-Friendly-Domains)): a **zero-height full-width flex item placed by `order`** as the line break, and the **status dot absolutely positioned** in the corner with the row indented past it, so whichever chip comes first lines up under the title. Only `order` moves; the markup is the page's own.

The first version put the title alone on line one and everything else below - a screenshot showed a whole line spent on a 22px avatar, 85px per task.

### 🔴 Connections: the grid that kept its floor

```
.prj-conn-grid   w=328   cols=452.156px     <- one track, wider than the pane
SECTION.prj-conn L12 R464                   <- every panel cut off at the right
docScrollW = 360                            <- green
```

projects.css stacks the Connections and Overview grids at 1100px with a **bare `1fr`**, and a bare `1fr` track has an automatic minimum of **min-content**. One linked record's `nowrap` label set it. And because the shell clips sideways (`overflow-x: hidden`, 44a), the document measured a perfectly contained 360 - [§30](Mobile-Friendly-Techniques#30--a-clipping-body-cannot-report-an-overflow) again. It is the Branding lesson in the Techniques list, almost word for word: *"when a page stacks its own grid at a breakpoint, check it kept the `minmax(0, …)`"*. Both grids now take `minmax(0, 1fr)` on a phone.

⬜ **The same bare `1fr` is in projects.css at every width from 769 to 1100px**, so a long enough label could do this on a narrow desktop window too. At 1000px with today's data it measures fine (940px track), and the round's rule is that desktop stays byte-identical, so it is reported rather than changed: a one-word fix in projects.css (`minmax(0, 1fr)`) for whoever next touches that file.

### Overview, History, the add-a-task form

The Overview and Connections grids were already one column; panels take the house 14px padding, "See all" and the link chips get tap height, and Next up's titles wrap. History needed nothing. The add-a-task form wraps: what needs doing on its own line, then who, then the due date beside **Add**. The date field carries the [§20](Mobile-Friendly-Techniques#20--a-native-date-input-ignores-the-width-you-give-it) reset, because it is not in a dialog and LAYER 3's copy does not reach it.

### The dialogs (44i)

Both are `.modal-content`, so LAYER 3 already makes them full-screen sheets - `.prj-form-modal`'s own `max-width: 640px !important` loses the tie to LAYER 3's on load order, as it should. Inside, the three method cards (100px columns, a description wrapping a word a line) and the field grid stack to one column, set with `grid-template-columns` because both are grids ([§27](Mobile-Friendly-Techniques#27--a-stacking-property-is-inert-on-the-wrong-display-type)). Measured: all fields inside, all 16px, the three date fields still inside when forced to the 210px an iPhone needs, the body scrolls to its end, and the dialogs (z-index 2000) sit over the footer (1200).

## Verification

At 360x740, on the portfolio and on every tab of five projects (staged, agile, one with no phases): nothing off either edge (`left < 0` included); the page's scroller found, scrolled to the end, and **what is under the finger changed** ([§13](Mobile-Friendly-Techniques#13--a-sticky-header-taller-than-its-scrollport), [§28](Mobile-Friendly-Techniques#28--a-page-that-fits-the-width-can-still-be-unreachable)); every field 16px; no script errors.

Driven, not just measured ([§31](Mobile-Friendly-Techniques#31--a-chooser-must-not-be-made-of-the-things-it-filters)):

- **Filter sheet:** one sidebar, inside the sheet; opens full-screen; typing in search filtered the list to 0 and the sheet stayed open; **Everything** closed it and took the list from 4 cards to 5, **Finished** to 1, and the bar's label followed each time.
- **Phase picker:** 8 buttons on 8 rows; a task moved from "Build the network" to "Survey and design" through the page's own API and redraw, the toast said "Moved", and it was moved back the same way. A tap on the dimmed area closes the sheet.
- **Connections search:** results inside the panel, 46px rows.

**Desktop control** at 1100px - fingerprint every element's box, disable `mobile.css` in place, fingerprint again - on the portfolio, three tabs of a project and the guide: **identical, 4,427 boxes**. Plus the [§30 blind spot](Mobile-Friendly-Techniques#30--a-clipping-body-cannot-report-an-overflow): no bar, sheet, footer or picker visible at desktop width, the sidebar in its home, Back and Edit in their own places with no `aria-label` added.

### ⚠️ The harness could not leave mobile - so it got a stub

The "viewport leaves mobile" path is where every node goes home, and it could not be exercised: **a `matchMedia` `change` event never fires in a headless iframe**, old or new headless, with or without virtual time. The Domains register in the same harness, a shipped and device-tested layer, failed identically (`matches` false, a fresh listener never called), which settled that it was the harness - the same family as `requestAnimationFrame` not running there (Domains' confirm overlay).

So a second harness fetches the real page, injects a controllable `matchMedia` stub **ahead of every page script**, renders it through `srcdoc` with a `<base>`, then widens the frame and fires the stub's change. Phone -> desktop -> phone, on both pages: the footer emptied and hid, Back / Edit / Delete went back to their exact places with their exact text and no `aria-label`, the pickers were removed, the sidebar went home at 240px, the custom properties were cleared - and all of it came back on the way down.

> 🔑 **When the harness cannot deliver an event, deliver it yourself - but only after proving on a known-good page that the harness is the reason.** The stub is only trustworthy because the control failed first.

## Still owed

- **A device pass.** Everything here is headless; iOS gesture handling, the real address bar and the picker's feel on a thumb are not.
- **projects.css's bare `1fr`** at 769-1100px (above) - latent on desktop, not changed this round.
- **A proper name for the picker.** Its accessible name is the plan's word for a lane ("Stage"), which names what you are choosing but not the action. A `plan.move_to` string ("Move to a {timebox}") would be better, and needs the i18n pipeline rather than a mobile round.

---

**See also:** [Projects](Projects) · [Mobile-Friendly](Mobile-Friendly) · [Techniques](Mobile-Friendly-Techniques) · [Mobile: Domains](Mobile-Friendly-Domains) (the filter sheet and footer this copies) · [Mobile: Network Mapper](Mobile-Friendly-Network-Mapper) (the dispatched-event move)
