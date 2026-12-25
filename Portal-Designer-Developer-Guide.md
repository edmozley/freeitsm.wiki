# Portal designer - developer guide

The page model behind the portal home page: designs, sections, column layouts and widgets. Design and decisions: [Portal designer - design](Portal-Designer-Design) (GH #604). The first template, Cards, came from [PR #619](PR-619-Portal-Cards-Home-Page-Review).

**Built so far: stages 1 to 3** - the model, storage per company, the page drawn from it, Classic and Cards as templates; the designer screen with its live preview; and the style for the whole portal. More widgets (stage 4) come next.

## Files

| File | What it does |
|---|---|
| 🟢 `includes/portal_designer.php` | the model: layouts, looks, widgets, templates; load, resolve, check, save, delete |
| 🟡 `self-service/includes/header.php` | resolves the person's design once and sets the look's body class |
| 🟡 `self-service/index.php` | one function per widget; the loop that draws the design |
| 🟡 `assets/css/self-service.css` | *Portal designer layouts* (the Classic look) and the Cards look's section rules |
| 🟢 `portal_designs`, `portal_design_sections`, `portal_design_widgets` | storage (`database/freeitsm.sql`, `includes/db_verify_schema.php`) |
| 🟢 `tests/portal-designer.php` | the model, 36 checks |
| 🟡 `tests/portal-home-layout.php` | the page over HTTP, 22 checks |

## The model

A design is plain PHP arrays - the same shape whether it came from the database or from a template:

```php
design = ['tenant_id' => 0, 'look' => 'cards', 'template' => 'cards', 'stored' => false,
          'sections' => [ ['layout' => 'two_one', 'columns' => [ [widget, ...], [widget, ...] ]], ... ]]
widget = ['widget' => 'tickets', 'title' => '', 'options' => ['limit' => 6, ...]]
```

The column layouts are a fixed set; each names the width of its columns, left to right:

```php
const PORTAL_DESIGN_LAYOUTS = [
    'one'     => ['full'],
    'halves'  => ['half', 'half'],
    'two_one' => ['two_thirds', 'one_third'],
    'one_two' => ['one_third', 'two_thirds'],
    'thirds'  => ['one_third', 'one_third', 'one_third'],
];
```

Each widget in `portalDesignWidgets()` declares the widths it fits, the module it belongs to (shown in the designer as *hidden for people who cannot use X*; the widget itself still decides whether to draw), and its options with their defaults:

```php
'tickets'   => ['widths' => ['full', 'two_thirds'], 'module' => null, 'options' => ['limit' => 0, 'show_more' => false]],
'overview'  => ['widths' => ['two_thirds', 'half', 'one_third'], 'module' => null, 'options' => []],
```

`portalDesignWidget($type, $options, $title)` builds one entry, filling options from the defaults and dropping any it does not know.

### Templates

`portalDesignTemplate('classic' | 'cards', $settings)` builds a template in the same shape. The Cards template takes the button labels and the highlighted button from Appearance (`cards_service_label`, `cards_help_label`, `cards_primary_action`), so the settings #619 added keep working until a design is stored.

> 🔴 **TRAP: Classic must draw exactly the 7.8.0 page.** It is `one[welcome, approvals, actions, training, counts, requests] two_one[tickets | status] one[articles]` with every recent ticket the API returns and no Show more. `tests/portal-designer.php` checks the shape, and a full-height Classic screenshot compared pixel by pixel with 7.8.0's differs by 0 pixels. Classic is kept for ever (Ed, 25 Dec 2026).

## Which design a person sees

```php
function portalDesignFor(PDO $conn, int $tenantId, ?array $settings = null): array
{
    try {
        if ($tenantId > 0 && ($d = portalDesignLoad($conn, $tenantId))) return $d;
        if ($d = portalDesignLoad($conn, 0)) return $d;
    } catch (Throwable $e) {
        // fall through to the template - the portal must render
    }
    $settings = $settings ?? selfServicePortalSettings($conn);
    return portalDesignTemplate(($settings['home_layout'] ?? 'classic') === 'cards' ? 'cards' : 'classic', $settings);
}
```

Their company's stored design, else the stored default (`tenant_id` 0), else the template Appearance names. `portalDesignForUser()` reads the company from the person's own `users.tenant_id`.

> 🔴 **TRAP: the company comes from the person's row, on the server** - never from a request parameter - so nobody can see another company's design. `tests/portal-home-layout.php` stores a design for one company and checks a person in another company never gets it.

The header resolves it once, because the body class depends on the look:

```php
$ssHomeDesign = null;
if (($activeNav ?? '') === 'dashboard') {
    try {
        require_once __DIR__ . '/../../includes/portal_designer.php';
        $ssHomeDesign = portalDesignForUser(connectToDatabase(), (int)$ss_user_id, $ssAppearance);
    } catch (Throwable $e) {
        $ssHomeDesign = null;   // index.php falls back to Classic - the portal must render
    }
    if ($ssHomeDesign && $ssHomeDesign['look'] === 'cards') {
        $ssBodyClass = trim($ssBodyClass . ' ss-dashboard-cards');
    }
}
```

## Drawing it

Each widget is one closure in `$ssWidgets`, taking its entry. A heading comes from `$ssHeading($w, $key)`: the design's own `title`, else the translated default - the rule Ed set for renaming (25 Dec 2026). The loop draws the sections:

```php
$ssDrawn = [];
foreach ($ssDesign['sections'] as $ssSection) {
    $ssWidths = PORTAL_DESIGN_LAYOUTS[$ssSection['layout']] ?? ['full'];
    echo '<div class="pd-section pd-' . htmlspecialchars($ssSection['layout']) . '">';
    foreach ($ssWidths as $ssCi => $ssWidth) {
        echo '<div class="pd-col pd-w-' . $ssWidth . '">';
        foreach ($ssSection['columns'][$ssCi] ?? [] as $ssW) {
            $ssType = $ssW['widget'] ?? '';
            if (isset($ssDrawn[$ssType]) || !isset($ssWidgets[$ssType])) continue;   // once each - see the TRAP above
            $ssDrawn[$ssType] = true;
            $ssWidgets[$ssType]($ssW);
        }
        echo '</div>';
    }
    echo '</div>';
}
```

> 🔴 **TRAP: each widget at most once.** The page's script finds a widget's containers by id, and `getElementById` finds only the first, so a second copy would be drawn and never filled. `portalDesignValidate()` refuses a design that repeats one, and the loop skips a repeat that somehow got stored. Never copy a widget's markup into a second place either - `tests/duplicate-element-ids.php` (CI) fails the file.

A widget's options reach the script through its container: `#ticketsContainer` and `#requestsContainer` carry `data-limit` (0 = all), and the script slices there.

> 🔴 **TRAP: the status colours and the ticket overview are worked out before the counts widget's early return** in `renderSummaryCards()`. A design may leave the counts widget out - Cards does - and the ticket badges still need their colours, the ring its numbers.

## The CSS

The **Classic look** draws the layouts as the page always did: `.pd-one` is a plain block (so its widgets' own margins collapse as before), and `.pd-two_one` is exactly the old portal grid:

```css
.pd-two_one, .pd-one_two, .pd-halves, .pd-thirds {
    display: grid;
    gap: var(--space-6, 24px);
    align-items: start;
    margin-bottom: var(--pd-stack, 22px);
}
.pd-two_one { grid-template-columns: 1fr 350px; }
```

> 🔴 **TRAP: never give `.pd-one` or `.pd-col` padding, a border or `display: grid` in the Classic look** - that stops the margins collapsing and moves Classic.

The **Cards look** (`body.ss-dashboard-cards`) makes every section a grid with #619's proportions, and every column an independent stack, so the side column never moves with the number of rows in the main one:

```css
body.ss-dashboard-cards .pd-two_one { grid-template-columns: minmax(0, 1.7fr) minmax(300px, .9fr); }
body.ss-dashboard-cards .pd-col {
    display: grid;
    align-content: start;
    gap: var(--space-5, 20px);
    min-width: 0;
}
```

A section whose widgets are all hidden - no training, nothing to approve - takes no room, and comes back when the script shows a block by clearing its inline `display`:

```css
.pd-section:not(:has(> .pd-col > :not(style, dialog, [hidden], [style*="display:none"], [style*="display: none"]))) { display: none; }
```

On a phone (900 pixels and narrower) every section is one column, its columns stacked in order.

## Storage

| Table | Columns |
|---|---|
| `portal_designs` | `tenant_id` (0 = the default; UNIQUE - one design per company), `look`, `template`, `updated_by`, dates |
| `portal_design_sections` | `design_id` (FK, cascade), `sort_order`, `layout` |
| `portal_design_widgets` | `section_id` (FK, cascade), `col` (0-based), `sort_order`, `widget`, `title` (NULL = the translated default), `options` (JSON) |

`portalDesignSave()` checks the design first (`portalDesignValidate()` - known look, layouts and widgets, the right number of columns, each widget once and in a column it fits, headings and labels at most 60 characters with no control characters, options of the right kind), then replaces the company's design in one transaction. `portalDesignDelete()` removes it, so the company falls back to the default.

> While adding these tables, Database Verification turned out never to restore an index whose line in `freeitsm.sql` ends in a comment - the shared parser ignored it. Fixed the same day (changelog 3752); see [Code traps](Code-Traps).

## Stage 2: the designer screen

**System -> Portal home page** (`system/portal-designer/`) - its own System page rather than a tab on System -> Self-service portal, because that page is one long form and a drag-and-drop canvas needs the whole width. Users: [Portal home page](Portal-Home-Page).

| File | What it does |
|---|---|
| 🟢 `system/portal-designer/index.php` | the page: the bar, Arrange / Preview, the Blocks tray, the preview frame |
| 🟢 `assets/js/portal-designer.js` | edits the design as plain data and redraws after every change |
| 🟢 `assets/css/portal-designer.css` | the designer's own look (tokens only) |
| 🟢 `assets/css/portal-designer-preview.css` | loaded inside the preview frame: outlines, drop targets |
| 🟢 `api/system/portal_design.php` | GET the design to edit; POST save / remove |
| 🟢 `system/help/portal-designer.php` | in-app help |
| 🟢 `tests/api-portal-design.php` | the endpoint and the page over HTTP, 16 checks |

### The endpoint

`GET ?tenant=N` returns the design to edit - the company's own, else what it sees today (`inherits`: `default` or `template`) - with the layouts, looks, widgets (widths and option defaults), both templates, the companies (only when there are two or more) and the portal's header and table colours for the preview. `POST {action: 'save' | 'remove', tenant, design}` stores or removes it.

> 🔴 **TRAP: the company is checked against `tenants` before anything is stored.** A design saved for an id that does not exist would be invisible, and would quietly apply if a company with that id were made later.

Everything a design may hold is still decided by `portalDesignValidate()` - the screen offers only what fits, but the endpoint is not trusting it.

### One set of drag handlers, two documents

The Arrange view and the preview frame share the same five handlers, bound to each document:

```js
function bindDrag(d) {
    d.addEventListener('dragstart', onDragStart);
    d.addEventListener('dragend', onDragEnd);
    d.addEventListener('dragover', onDragOver);
    d.addEventListener('dragleave', onDragLeave);
    d.addEventListener('drop', onDrop);
}
bindDrag(document);
```

and `bindDrag(frame.contentDocument)` once the frame has loaded. The frame is `srcdoc`, so it is the same origin: a block dragged from the Blocks tray in the page drops into a column in the frame, because `dragging` is one variable both sides read. `onDragOver` only calls `preventDefault()` - which is what allows a drop - when `fits(widget, column width)`; otherwise the column is marked red.

> 🔴 **TRAP: a drop MOVES a block, it never copies one.** The tray holds exactly the blocks not yet placed (`placed()`), and `moveWidget()` takes the block out of its old column before putting it in the new one. A copy would be a widget twice - refused on save, and on the portal its ids would clash.

### The preview

A picture of the portal home page in the chosen look: a `srcdoc` frame that loads the portal's own `theme.css`, `inbox.css` and `self-service.css`, the body class of the look (`ss-dashboard-cards` for Cards), the portal's header and table colours as `--ss-header-bg` / `--ss-table-header-bg`, and each block drawn by `mockWidget()` with the portal's own markup and classes. It is redrawn (the body only - the stylesheets stay loaded) after every change.

> 🔴 **TRAP: the preview uses SAMPLE content (`system.portal_designer.sample_*`), never real records.** The person designing is an analyst, not a portal user, and a preview must never show a real person's tickets.

Two blocks keep their styles in `self-service/index.php` itself rather than in `self-service.css` - the approvals banner and the request pills - so `portal-designer-preview.css` carries a copy. Change one, change the other.

**Phone** sets the frame to 390 pixels, so the portal's own phone rules (900 pixels and narrower: every section one column) take over - the same rules the real page uses.

### Found while building it

The Ticket overview widget's styles were all scoped to the Cards look (`body.ss-dashboard-cards .resolution-donut`...), so a design that placed it under Classic drew it as plain text. They now apply in every look; only its accent colours stay with Cards. Every widget must be checked in every look, not only in the template it came from.

## Stage 3: the style

How the **whole portal** looks, chosen per design. Users: [Portal home page - Style](Portal-Home-Page#style).

| File | What it does |
|---|---|
| 🟡 `includes/portal_designer.php` | `PORTAL_DESIGN_STYLE` (every option and its choices), `portalDesignStyle()`, `portalDesignStyleClasses()`, `portalDesignStyleVars()`; validated and stored with the design |
| 🟢 `assets/css/portal-styles.css` | every choice's rules |
| 🟡 `assets/css/theme.css` | the colour schemes' tokens, light and dark |
| 🟡 `self-service/includes/header.php` | resolves the design on EVERY portal page; the style's classes and the style sheet |
| 🟡 `self-service/includes/footer.php` | the footer, when chosen |
| 🟡 `assets/js/portal-designer.js` | the Style tab; the same classes in the preview |
| 🟡 `portal_designs.style` | TEXT, JSON - NULL when every option is at its default |

### Choices, not values

```php
const PORTAL_DESIGN_STYLE = [
    'scheme'      => ['portal', 'ocean', 'forest', 'sunset', 'berry', 'violet', 'slate', 'graphite', 'custom'],
    'header'      => ['standard', 'gradient', 'glass', 'light'],
    ...
    'footer'      => ['none', 'plain', 'sticky'],
];
```

The **first choice of each option is the default** and means "as the look draws it". Every other choice becomes one class on `<body>`, `pds-<option>-<choice>` (underscores as hyphens), on every portal page:

```php
foreach (PORTAL_DESIGN_STYLE as $k => $choices) {
    if ($style[$k] !== $choices[0]) $classes[] = 'pds-' . str_replace('_', '-', $k) . '-' . $style[$k];
}
```

A design with no choices adds no class, and `portal-styles.css` is not even fetched - an install that never touches the style draws exactly what it drew before (Classic: compared with 7.8.0 again after stage 3, 0 pixels differ). The only typed values are the custom accent (a `#rrggbb` from a colour picker) and the footer text (one line, 200 characters, escaped).

> 🔴 **TRAP: the preview builds the same class list in JavaScript** (`styleClasses()` in `portal-designer.js`), and `inkFor()` mirrors the server's ink rule. Change one, change the other - or the preview stops being what the portal draws.

### Tokens, not rules per element

Most options change the theme's own **tokens** for the portal, so every rule that already reads one follows, in light and dark:

```css
body.pds-corners-rounded { --radius-sm: 8px; --radius-md: 12px; --radius-lg: 16px; --radius-xl: 18px; }
body.pds-spacing-roomy .portal-layout { --space-1: 5px; --space-2: 10px; ... }
body.pds-text-larger { --font-size-xs: 12px; ... --font-size-4xl: 28px; }
```

The **colour schemes** are tokens in `theme.css`, one set per theme, so dark mode picks its own set without a dark rule here:

```css
body.pds-scheme-ocean { --ss-accent: var(--pds-ocean-accent); --ss-accent-hover: var(--pds-ocean-hover); --ss-accent-soft: var(--pds-ocean-soft); }
```

Every light accent carries white text at 4.5:1 or better and every dark one dark ink at 4.5:1 or better (checked with a script: 5.0 to 15.1, and 6.9 to 12.7). **Your own colour** gets its ink from the server by relative luminance - white or near-black, whichever contrasts more - and dark mode lifts it with `color-mix()`:

```php
$ink = (1.05 / ($l + 0.05)) >= (($l + 0.05) / 0.0556) ? '#ffffff' : '#111111';
return '--pds-accent:' . $style['accent'] . ';--pds-ink:' . $ink . ';';
```

> 🔴 **TRAP: a scheme must override the Appearance header colour**, which is set on `<body>` and would otherwise win - so a scheme adds `pds-schemed`, and one rule recolours `.portal-header` and the Cards look's `--ss-dashboard-accent`.

**Solid status badges** take their colour from the status (an inline style from the database). The badge is painted in that colour with an inset shadow, and the text with `-webkit-text-fill-color`, which leaves `currentColor` alone:

```css
box-shadow: inset 0 0 0 999px currentColor; -webkit-text-fill-color: var(--surface, white);
```

### The footer

Drawn by `footer.php` only when chosen, never on the full-height app pages (`body.portal-app`). A page with a footer fills the window (`display: flex; min-height: 100vh`, the content taking the slack), so the footer sits at the bottom of a short page; **Always at the bottom of the window** is `position: sticky; bottom: 0`.

### No downloaded fonts

The font choices are families already on people's computers. A font fetched from another site would make every portal visitor's browser contact it - so it is not an option, and must not become one.

## Block heights

A panel block (`PORTAL_DESIGN_TALL`: training, overview, tickets, requests, status, articles) takes a `height` option from `PORTAL_DESIGN_HEIGHTS` - `auto` (the default), `small`, `medium`, `tall`, `xtall` (240, 360, 520, 720 pixels). Ed, 25 Dec 2026: "some things are more useful if they are taller".

```php
$ssHeight = $ssW['options']['height'] ?? 'auto';
if ($ssHeight !== 'auto' && in_array($ssHeight, PORTAL_DESIGN_HEIGHTS, true)) {
    echo '<div class="pd-h pd-h-' . $ssHeight . '">';
    $ssWidgets[$ssType]($ssW);
    echo '</div>';
} else {
    $ssWidgets[$ssType]($ssW);
}
```

`auto` draws no frame at all, so Classic is unchanged. In the frame the panel fills it, its heading stays put and the rest scrolls (`.pd-h > .portal-section > :not(.section-header) { overflow: auto }`). A block that is hidden until it has something to show takes its frame with it (`.pd-h:has(> .portal-section[style*="display:none"])`).

**Fill the column** (`fill`, Ed, 25 Dec 2026: "I love the layouts just not the gaps") stretches the block so its column ends level with the tallest column in the section:

```css
.pd-section:has(.pd-h-fill) { align-items: stretch; }
.pd-col:has(> .pd-h-fill) { display: flex; flex-direction: column; }
body.ss-dashboard-cards .pd-col:has(> .pd-h-fill) { display: flex; flex-direction: column; gap: var(--space-5, 20px); }
.pd-h-fill { flex: 1 1 auto; min-height: 0; }
```

> 🔴 **TRAP: the Cards look makes every column a grid** (`body.ss-dashboard-cards .pd-col`), which outranks `.pd-col:has()`, so the flex stack is restated at the Cards look's weight - without it a filler kept its own height under Cards (found making the six-portals guide). And in that stack the Cards look's centred action buttons shrank to their content, so its children are set back to `align-self: stretch` at the same weight. On a phone there are no neighbours: a filler is Automatic there.

In the preview a handle along a block's bottom edge (`[data-resize]`) is dragged with pointer events; on release the height snaps to the nearest size, and dragging back to about its own height gives Automatic again.

## Ticket counts as tiles

The counts widget has `display` (`bars`, as always, or `tiles`) and `captions` (status id => one line, 40 characters; `portalDesignValidate()` checks every key is a status id and every line). Tiles came from the first #604 mockup.

The page hands both to the script on the container, escaped:

```php
<div class="summary-cards ss-tiles" id="summaryCards" data-display="tiles" data-captions="<?php echo htmlspecialchars(json_encode((object)($o['captions'] ?? [])), ENT_QUOTES); ?>"></div>
```

and `renderSummaryCards()` draws a tile per open status plus *All tickets*. The line under a tile is the design's caption, else worked out from how the status behaves - which is why `get_dashboard.php` now returns each status's `id`, `is_default` and `pauses_sla`:

```js
const line = s => captions[s.id] || window.t('self-service.dashboard.' + (s.is_default ? 'tile_needs_attention' : (s.pauses_sla ? 'tile_waiting' : 'tile_working')));
```

The designer's `tileLine()` is the same rule (the caption boxes' placeholders and the preview) - change one, change the other. Two statuses that both pause the SLA (On hold, Awaiting response) read alike until someone gives one its own caption.

## The menu: your own names

`PORTAL_DESIGN_MENU` lists the portal menu's items - the keys of `$portalNav` in `self-service/includes/header.php` - and a design stores, per item, its own name (40 characters, one line; empty = the translated default) and whether it is hidden, in `portal_designs.menu` (JSON; NULL when nothing changes). The header applies it as it draws the menu, after every rule that decides whether an item appears at all:

```php
$ssMenu = function_exists('portalDesignMenu') ? portalDesignMenu($ssHomeDesign['menu'] ?? []) : [];
foreach ($portalNav as $key => $item):
    if (!empty($ssMenu[$key]['hidden'])) continue;
    $ssLabel = ($ssMenu[$key]['label'] ?? '') !== '' ? $ssMenu[$key]['label'] : $item['label']; ?>
```

> 🔴 **TRAP: hiding is not a permission.** It takes an item off the menu; every page still asks who may open it. And it can only ever REMOVE an item: one the person may not use (a manager's tab, a switched-off module) was already taken out of `$portalNav` above and stays out whatever the design says. The home page cannot be hidden - `portalDesignMenu()` forces it, and `portalDesignValidate()` refuses it.

## Tests

- [`tests/portal-designer.php`](Developer-Tests-System#testsportal-designerphp) - 36 checks: the templates, every refusal, storing and reading back, who sees which design, the foreign keys.
- [`tests/portal-home-layout.php`](Developer-Tests-System#testsportal-home-layoutphp) - 22 checks over HTTP, including a company's own design reaching only that company's people.
- [`tests/api-portal-design.php`](Developer-Tests-System#testsapi-portal-designphp) - 16 checks: administrators only, an unknown company refused, a bad design refused with its reasons, save / read back / inherit / remove, and the page itself.

## Related

- [Portal designer - design](Portal-Designer-Design) · [PR #619 - review](PR-619-Portal-Cards-Home-Page-Review) · [Branding the portal - developer guide](Branding-the-Self-Service-Portal-Developer-Guide)
