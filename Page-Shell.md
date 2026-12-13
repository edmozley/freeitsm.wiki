# 🧱 The page shell

`assets/css/page-shell.css` *(after 6.6.0)* - one layout for a page whose content scrolls below the header, at every width. **Every new page uses it** ([UI style guide §3a](UI-Style-Guide#3a-scrolling-every-new-page-uses-the-page-shell)); existing pages move onto it when someone reports them cut off.

## Why it exists

`assets/css/inbox.css`, loaded by nearly every analyst page, sets:

```css
body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    height: 100vh;
    overflow: hidden;
```

Right for the ticket inbox, whose panes scroll on their own. For every other page it is a duty to remember: build a scrolling box, or anything below the window cannot be reached. Two ways it goes wrong, both seen many times:

| | What happens | Example |
|---|---|---|
| **No scrolling box** | Fine with a little data; cut off with real data. A phone-only fix makes it worse - it hides the desktop bug | [#552](https://github.com/edmozley/freeitsm/issues/552): a lease with 15 assets |
| **`calc(100vh - 48px)`** | Guesses the header's height; the header is taller, so the bottom of the page sits under the window | [#323](https://github.com/edmozley/freeitsm/issues/323) |

## How to use it

```html
<link rel="stylesheet" href="../../assets/css/page-shell.css?v=1">
</head>
<body class="page-shell">
    <?php include '../includes/header.php'; ?>   <!-- .header, a direct child of body -->
    <div class="ls-wrap page-shell-main">          <!-- the one box that scrolls -->
        ...
    </div>
```

The CSS, all of it:

```css
body.page-shell {
    display: flex;
    flex-direction: column;
    height: 100vh;
    height: 100dvh;
    overflow: hidden;
}
body.page-shell > .header {
    flex: 0 0 auto;
}
body.page-shell > .page-shell-main {
    flex: 1 1 auto;
    min-height: 0;
    overflow-y: auto;
    -webkit-overflow-scrolling: touch;
}
```

The body is a column: the header takes the height it needs, the main box takes the rest and scrolls. Nothing needs to know how tall the header is, so a header that wraps onto two lines changes nothing.

> ⚠️ **TRAP:** keep `min-height: 0` on the main box. Without it a flex item will not shrink below its content, the page grows past the window again and `overflow-y` never fires.

> ⚠️ **TRAP:** `.header` and `.page-shell-main` must be **direct** children of `<body>` - the shell is a flex column of the body's children.

**Phones:** `mobile.css` (LAYER 2) already makes `<body>` a 100dvh flex column at 768px and below. The shell is the same shape, so the two agree.

**Not for pane screens** - the inbox, calendars, editors, canvases: they scroll pane by pane.

## Pages on the shell

| Page | Since | Reported in |
|---|---|---|
| Assets → Leases → a lease (`asset-management/leases/view.php`) | after 6.6.0 | [#552](https://github.com/edmozley/freeitsm/issues/552) |

## The test

`tests/page-shell.php` (headless Chrome, needs `FREEITSM_BASE_URL`) finds every page with `<body class="page-shell">` - moving a page onto the shell adds it with nothing else to do. At 1600×900, 900×600 (the header wraps taller) and 390×740 it adds 3000px of content and a marker to the end of `.page-shell-main`, scrolls only what a person could scroll, and passes when the marker is on screen and the box ends inside the window. **Control** above phone width: the same page with the class taken off must not reach the marker - it is the shell that makes it scroll.

*See also: [UI style guide](UI-Style-Guide) · [System page layout](System-Page-Layout) · [Mobile-Friendly Techniques](Mobile-Friendly-Techniques) · [Code Traps](Code-Traps)*
