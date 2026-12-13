# 🐞 #552 A lease could not be read past the bottom of the window on a desktop

Reported by @BWS-Support on [#552](https://github.com/edmozley/freeitsm/issues/552) (6.6.0, and the same on 6.4.1), with the cause already measured and a working fix. Fixed after 6.6.0.

## What you saw

On **Assets → Leases → a lease**, in a desktop window, everything below the bottom of the window could not be reached - nothing scrolled. A lease with 15 assets showed the first few; the rest, and the documents box, were out of reach.

## What was wrong

`inbox.css`, loaded by nearly every analyst page, sets `body { height: 100vh; overflow: hidden }` - so a page must build its own scrolling box. The lease page's box, `.ls-wrap`, was only made to scroll **inside a phone media query**:

```css
@media (max-width: 768px) {
    .ls-wrap { flex: 1 1 auto; min-height: 0; width: 100%; overflow-y: auto; -webkit-overflow-scrolling: touch; }
}
```

The same bug had been found and fixed on phones; above 768px nothing scrolled. With a short lease (three assets) the page fits and looks fine, which is why it was not seen.

## It is a class of bug, not one page

The same duty - "build your own scrolling box" - is on every page that loads `inbox.css`, and forgetting it only shows with real data. Its cousin is a box sized `calc(100vh - 48px)`, which guesses the header's height ([#323](https://github.com/edmozley/freeitsm/issues/323)). A sweep of 228 pages in a headless browser flagged many more, but with too many false alarms to act on blindly - pane screens scroll inside a pane, and a box can overrun by its own empty padding. **Decided (Ed, 13 December 2026):** fix the cause once, as a shared [page shell](Page-Shell); move pages onto it **when they are reported**; and every **new** page uses it ([UI style guide §3a](UI-Style-Guide#3a-scrolling-every-new-page-uses-the-page-shell)).

## The fix

`assets/css/page-shell.css` - the body is a column, the header takes its natural height, the main box takes the rest and scrolls; nothing needs the header's height. The lease page uses it:

```html
<link rel="stylesheet" href="../../assets/css/page-shell.css?v=1">
</head>
<body class="page-shell">
    <?php include '../includes/header.php'; ?>
    <div class="ls-wrap page-shell-main">
```

@BWS-Support's own fix was the same idea scoped to this page (`body.lease-detail-page` as a flex column, `.ls-wrap` the scroller); the shell makes it reusable.

## Files

| File | Change |
|---|---|
| 🟢 `assets/css/page-shell.css` | new - the shell |
| 🟡 `asset-management/leases/view.php` | on the shell |
| 🟢 `tests/page-shell.php` | new - every page on the shell, in headless Chrome |

## How it was proved

`tests/page-shell.php` adds 3000px of content and a marker to the end of the page's scrolling box, scrolls only what a person could scroll, and checks the marker is on screen - at 1600×900, 900×600 (the header wraps taller) and 390×740. **Control:** above phone width, the same page with the shell's class taken off does not reach the marker. 9 checks, all pass.

## What this means for you

Long leases can be scrolled to the end at every window size. If another page is cut off at the bottom for you, report it - it moves onto the shell.

*See also: [Page shell](Page-Shell) · [UI style guide](UI-Style-Guide) · [Bugs resolved](Bugs-Resolved)*
