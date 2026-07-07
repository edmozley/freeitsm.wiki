# Mobile: Tickets

The tickets **inbox** is the first module made mobile‑friendly and the reference implementation for the patterns described in [Mobile‑Friendly](Mobile-Friendly). This page records what's been done, how it works, the challenges that came up, and how each was solved.

> **Scope:** the inbox (`/tickets/`). The other tickets pages (dashboard, calendar, users, settings, help) are reachable via the views drawer but their *bodies* aren't reflowed yet.

---

## What's been done

Everything below is gated to phone‑width (≤768px); desktop is unchanged.

### App shell / navigation
- **Top bar reflows.** The waffle app‑launcher (top‑left) opens a **full‑height left drawer** to switch **modules**.
- **Views hamburger.** A ☰ button at the **top‑right** opens a **right slide‑in drawer** with the tickets views (Inbox / Dashboard / Users / Calendar / Rota / CSAT / Settings / Help) — with a dim backdrop that closes it.

### The inbox itself
- **Master‑detail stack.** The desktop 3‑pane split (folders / list / conversation) becomes a **one‑pane‑at‑a‑time slide stack**, defaulting to the ticket list.
  - Tap a ticket → the conversation slides in full‑screen.
  - A **‹ Back** control (and the **device back button**) returns to the list.
  - A **☰ Folders** control opens the folder list; picking a folder returns to the list.

### The open ticket (reading pane)
- **Collapsible header** — the From/To/Date/Cc block starts **collapsed** behind the subject + a ▾ chevron (Gmail‑app style); tap to expand.
- **Bottom action bar** — the action buttons are **icon‑only** and pinned to a **two‑row bar at the bottom**, below the scrolling ticket body.
- **Section panels** — crowded sections are relocated out of the ticket into their own **full‑screen sheets**, each opened by an icon button in the bottom bar:
  - 🔗 **Links** — problem / change linking
  - ⚙ **Properties** — status / priority / owner …
  - ⏱ **Time entries**
  - 🖥 **Affected objects** (CMDB)
- **Reply / compose** — opens as a **full‑screen sheet** (via the app‑wide modal‑sheet rule), with the To/Cc row stacked.

---

## How it works

`mobile.js` loads **after** `inbox.js` and **wraps the globals inbox.js already exposes** — it never edits the large `inbox.js`.

### Pane state on `<body>`
The active pane is a single attribute, so CSS ancestor selectors drive the whole layout:

```css
body[data-mobile-pane="reading"] .email-list-container { transform: translateX(-100%); }
body[data-mobile-pane="reading"] .reading-pane         { transform: translateX(0); }
```

```js
function setPane(p) { document.body.setAttribute('data-mobile-pane', p); }
```

### Wrapping the existing handlers
List rows already call `selectEmail(id)`; folders already call `selectFolder(type,id)`. `mobile.js` wraps them:

```js
var _selectEmail = window.selectEmail;
window.selectEmail = function () {
    var r = _selectEmail.apply(this, arguments);
    if (mq.matches && currentPane() !== 'reading') pushPane('reading');   // slide to conversation
    if (r && typeof r.then === 'function') r.then(relocateSections);      // then move sections to sheets
    return r;
};
```

`pushPane` calls `history.pushState`, and a `popstate` listener restores the pane — so the **device back button** pops conversation → list.

### Section sheets are config‑driven
Each crowded section is one entry in a list; a sheet is built for each, and after every ticket render the nodes are moved in and a toolbar button added:

```js
var SECTIONS = [
    { cls:'links', title:'Links',            icon:'🔗', label:'Links',      sel:'.problem-strip',             all:true  },
    { cls:'props', title:'Properties',       icon:'⚙',  label:'Properties', sel:'#ticketPropertiesContainer', all:false },
    { cls:'time',  title:'Time entries',     icon:'⏱',  label:'Time',       sel:'#timeEntriesContainer',      all:false },
    { cls:'cmdb',  title:'Affected objects', icon:'🖥', label:'Objects',    sel:'#cmdbObjectsContainer',      all:false }
];
```

Adding another panel later is **one line** in this array.

### `mobile.css` layers
The stylesheet is one `@media (max-width: 768px)` block, organised into numbered layers so it's easy to navigate:

| Layer | Purpose |
| --- | --- |
| 1 | App shell — top bar, waffle module drawer, views hamburger + right drawer |
| 2 | Inbox master‑detail pane stack + the Back/Folders sub‑bar |
| 3 | Modals → full‑screen sheets (reply composer, forms) |
| 4 | Reading‑pane density (tighter side padding, smaller subject) |
| 5 | Action toolbar → icon‑only two‑row **bottom bar** |
| 6 | Collapsible ticket header |
| 7 | Section sheets (Links / Properties / Time / Objects) |

---

## Challenges & solutions

| Challenge | Solution |
| --- | --- |
| **A 3‑pane split is a non‑starter on a phone.** | Master‑detail stack: absolutely‑positioned panes slid with `transform`, one visible at a time, state in `body[data-mobile-pane]`. |
| The reading pane's **`height: calc(100vh - 48px)`** assumed a 48px header — but the mobile header wraps and is taller, pushing the conversation off‑screen. | On mobile the body becomes a **flex column**; the header takes its natural height and `.main-container` uses `flex: 1; min-height: 0`. `100dvh` instead of `100vh` for browser chrome. |
| The **device back button** would otherwise leave the app instead of closing the conversation. | Each in‑pane navigation `history.pushState`s; a `popstate` listener restores the pane. |
| **Too much crowds the open ticket** — properties, links, time, CMDB objects, a long action row. | Relocate each into its **own full‑screen sheet**; collapse the header; make the action bar icon‑only at the bottom. |
| The reading pane **re‑renders on every open** (its HTML is rebuilt), so anything moved gets recreated inline. | `relocateSections` runs **after each render** (hooked onto the promise `selectEmail` returns) and re‑moves the nodes + (idempotently) adds the toolbar buttons. Moving a node keeps its `id`, so async loaders (time entries, CMDB) still find it by `getElementById`. |
| **Properties** is normally an *absolute collapsible dropdown*; dropped into a sheet it would be invisible/clipped. | In the sheet its panel is forced `position: static; max-height: none; opacity: 1` so it renders inline and fully expanded — no toggle needed. |
| **Injected mobile chrome** (sub‑bar, hamburger, sheets) must not appear on desktop, but `mobile.css` is `@media`‑only and can't set a desktop `display:none`. | Sheets are created with inline `display:none`; the sub‑bar and hamburger are toggled by `syncBar()` on load and on `matchMedia` change. |
| **No way to self‑verify visually** — the inbox needs a login and there's no headless browser in the dev box. | Build to spec, prove desktop safety statically, and iterate in a **tight loop on a real device**. Most of the reading‑pane refinements came directly from that testing. |

---

## Known rough edges / future polish

- The collapsed header shows the subject only — **not** a Gmail‑style one‑line sender+date summary (that would need editing the shared ticket renderer). Can be added if wanted.
- The bottom action bar carries **12 icons** across two rows; a primary‑actions + overflow (⋯) split may read better long‑term.
- Icon‑only buttons rely on the emoji being recognisable; `aria-label`s / long‑press titles could be added.
- The other tickets pages (dashboard, calendar, users, settings, help) have the shell but their **bodies aren't reflowed** yet.
- General density/spacing polish across the reading pane is ongoing.

---

## Reference

- `assets/css/mobile.css` (layers 1–7), `assets/js/mobile.js`.
- Opt‑in wiring lives in `tickets/index.php` (`<head>` link + script tag, versioned).
- Changelog: mobile inbox shipped across a run of entries (master‑detail + shell, modal sheets, reading‑pane polish, views/bottom‑bar/section‑panels).
- Parent: [Mobile‑Friendly](Mobile-Friendly).
