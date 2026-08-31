# Mobile‑Friendly: LMS

The fifteenth module. Six pages — the courses console, My courses, the course editor, the player (which routes to a SCORM frame or to the authored‑course player), the guide and settings. Shipped in **#1392-#1395**, `mobile.css` **v106** / `mobile.js` **v41**, **LAYER 29**.

> Read [Mobile‑Friendly](Mobile-Friendly) first for the strategy and the one hard rule, and [Techniques & Tricks](Mobile-Friendly-Techniques) for the catalogue this round draws on.

---

## Where it started

`docScrollW=953` at 360px on five of the six pages — the same figure on each, which is the tell for the shared header rather than the module, exactly as it was for the four rounds before it. Opting in took them all to 360.

What opting in did not fix was one page carrying **four tables**, and two panels that a pre‑existing media query simply deletes.

---

## ⚠️ The pre‑flight found two `@media` blocks, and one of them hides navigation

Grepping a module's own stylesheets for `@media` before writing anything is the [Morning Checks lesson](Mobile-Friendly#module-status) (#1269), and it paid again:

```
lms.css:680        @media (max-width: 900px)
                       .lms-editor-side, .lms-native-toc { display: none }
my-courses.php:71  @media (max-width: 640px)
                       .myc-card { flex-direction: column }
```

The second is sensible and was left alone. The first deletes the **editor's lesson list** — which is also where *Add lesson* lives — and the **player's table of contents**. Both are primary navigation.

> ⭐ **That is worse than not supporting a screen.** A module that says "this needs a bigger display" is honest. One that silently removes the way to move around leaves a page that looks complete and quietly cannot be used: a course could only be paged through one lesson at a time, with no sense of where you were in it, and the editor could not add a lesson at all.

Both come back as a slide‑in panel with a button to open it, borrowing LAYER 4's sheet chrome so it reads like the ticket sheets. Styled in place rather than having the node relocated — nothing else needed the DOM moved, and not moving it means the editor's own JavaScript keeps working untouched.

---

## 🔴 Two rules that nearly agree leave a hole

The replacement panel is gated at the rollout's 768px. The rule that removes the originals started at **900px**.

So every width from 769px to 900px — a tablet held upright — had the panels deleted **and** no button to bring them back, because the replacement had not started yet. Measured at 800px: contents hidden, no button, and the page overflowing by 149px.

> 🔑 **A rule that removes something and a rule that replaces it have to share a breakpoint.** Two numbers that are nearly the same leave a band where the first has happened and the second has not.

`lms.css` now hides them at 768, so above that you get the real 250px sidebar and below it the panel. Verified at every width from 1100 down to 360: the contents are reachable at all of them, with the handover exactly at 768.

⚠️ This is a change **above** the mobile gate and was made deliberately rather than left — it is the same fault as [#1390's tablet band](Issue-122-Description-Box-Was-A-Stub-In-The-Corner) on the portal, found for the same reason.

---

## Four tables on one page, and §11 answers them differently

The clearest worked example of [§11](Mobile-Friendly-Techniques#11-card-feed-or-horizontal-scroller) in the rollout so far, because all four wear the same class (`.lms-table`) and none wants the same treatment. They are told apart by the tbody ids the page already gives them — no markup change and no `:has()` gymnastics needed for the JS.

| table | columns | verdict |
| --- | --- | --- |
| `#coursesBody` | Title · Version · Uploaded · Status · Actions | **feed** — you are looking for one course, not comparing five |
| `#groupsBody` | Name · **Description** · Members · Actions | **feed**, without a second consideration: the column holds **prose** |
| `#assignmentsBody` | Course · Group · Deadline · Assigned by · Actions | **feed** — and note Course and Group are two names side by side |
| `#progressBody` | Analyst · Course · Group · Status · Score · Deadline · Last access | **scroller** — a report, read *down* Status and Score across people. Seven columns cannot be carried by reading order |

⚠️ The header row is hidden **per table**, not with a blanket `.lms-table thead`, or the progress scroller would lose the header row that is the entire reason it stays a table.

[§21](Mobile-Friendly-Techniques#21--give-a-card-feed-its-column-headings-back--harvested-not-hardcoded) labels only the values that cannot speak for themselves: an upload date, a member count, and — on assignments — the group, deadline and *assigned by*, because a pair of names is unreadable unlabelled whatever the column count says. The version column is left bare: it is a badge reading *Authored* or *SCORM 2004*, which says what it is.

---

## The `:hover` sweep, run on a new module

[§26](Mobile-Friendly-Techniques#26--a-hover-revealed-control-is-not-a-control-on-a-phone) says a sweep is owed across the shipped modules. Running it on a module *as it is opened* is cheaper, and it found one immediately:

```css
.lms-lesson-item:hover .lms-lesson-del { opacity: 1 }
```

The per‑lesson delete button in the course editor, invisible until a pointer is over its row. On a phone it occupied its share of every lesson row and could never be seen — tappable by accident, never on purpose. Second instance found since the technique was written.

---

## 🔴 Two faults I introduced, and how they were caught

Worth recording because both were found by re‑measuring **after** the change rather than before it.

**The injected button broke the editor.** LAYER 29d puts a "☰ Lessons" control into `.lms-editor-bar`, and that pushed `.lms-editor-bar-actions` from a row that just fitted to one ending at x=451 on a 360px screen. The editor went from contained to +91 the moment the panel was given back.

> 🔑 **Adding chrome to a row is the same act as adding a child to a grid** ([GH #122](Issue-122-Description-Box-Was-A-Stub-In-The-Corner)): it is a layout change, and the row it lands in has to be able to take it.

**The button printed a translation key.** It rendered as the literal string `☰ lms.player.contents`. The player's panel has no heading to harvest, so the fallback was not decoration — it was the label on one of the two screens — and `lms.player.contents` does not exist.

> 🔑 **A missing key returns the key, which is truthy.** `t(key) || 'Contents'` therefore never fires. The guard has to compare against the key itself. Both screens now use `lms.editor.lessons`, which is accurate for both — a course's contents *is* its list of lessons — and needs no new strings.

---

## ⚠️ Two measurement artefacts that looked like bugs

**The sheet appeared not to open.** After tapping the button, `getComputedStyle` reported `visibility: hidden` and the panel still translated off‑screen — while `element.matches()` confirmed the rule *did* match. Headless Chrome does not run CSS transitions, and both properties the open rule sets are transitioned, so the computed value never leaves its start. Setting `transition: none` first showed the panel at `translateX(0)`, `visible`, 310×740, with content inside returning from `elementFromPoint`.

**The desktop control looked alarming.** It reported the courses table as `display: block` with its header hidden "at 1100px" — until the `@1100` in the output turned out to say `@360`. An argument in the wrong position meant the run had never left mobile width. The real 1100px result is a normal `table` with `table-header-group`.

> 🔑 Both are the same lesson in different clothes: **check what you actually measured before believing what it says.** The harness prints the width it used for exactly this reason.

---

## How it was verified

- **All six pages contained at 360px**, from `docScrollW=953`.
- **Desktop control at 1100px**: the courses table is a normal `table` with its header row shown; the player's contents are a `static` 250px sidebar; the panel button is `display: none`; the tab strip is not a scroller; and **no `data-mobile-label` is stamped anywhere** — §21's own stronger check, since the harvester is meant never to touch a desktop render.
- **The §25 audit**: every change to an LMS page file is a `<body>` marker, and every change outside the module is a `?v=` bump.
- The panel sheet driven open on both the player and the editor, with `elementFromPoint` confirming its contents are reachable rather than trapped behind the scrim.

### ⬜ Known and not fixed

Between roughly **769px and 949px** both the player and the editor overflow — `docScrollW=949` whatever the viewport, so something in that shell has a ~949px minimum width. This **predates this work and is unchanged by it** (measured at 800px before and after), and it sits above the mobile gate, so it has been left alone and recorded rather than fixed as a side effect.

---

## Related

- [Mobile‑Friendly](Mobile-Friendly) · [Techniques & Tricks](Mobile-Friendly-Techniques)
- [LMS](LMS) — what the module does
