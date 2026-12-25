# Branding the self-service portal — developer guide

User-facing page: [Branding the self-service portal](Branding-the-Self-Service-Portal).

Settings live in `system_settings` under `self_service_*`, read through `selfServicePortalSettings()` in `includes/self_service_settings.php` — the one place that knows the defaults and validates the stored values.

---

## The logo

Upload goes through `includes/uploads.php`, the **single home for file writes**, the same helper `save_branding.php` uses. It inherits those rules rather than getting a second set: `UPLOAD_TYPES_IMAGE` (which excludes SVG), a name the app chooses rather than the uploader's, and `uploadPrepareWebServableDir()` — no-exec plus a sandbox CSP, since a logo has to be fetchable.

### 🔴 Its own directory

`system/uploads/branding/portal/`, **not** `system/uploads/branding/`.

The tear-down deletes the previous file before writing the next. Pointed at the shared directory, uploading a portal logo would have quietly deleted the **main** branding logo. Worth asserting explicitly in any test of this.

### 🔴 The stored value is a path, not a URL

`self_service_logo_path` holds a path **relative to the app root**. Writing it straight into `src=""` works only from a page at the root; from `/self-service/index.php` the browser resolves it one directory too deep and 404s.

`selfServicePortalLogoUrl()` is `brandingLogoUrl()`'s twin and gives the same two guarantees: `BASE_URL` in front, and a check the file is still on disk — a pointer left by a deleted upload renders a broken image, which reads as a broken install.

> ⚠️ **This cannot be checked from the CLI.** `BASE_URL` is derived from the request, so with no web context it reads as `/` and the helper *looks* broken when it is not. Fetch the rendered page over HTTP instead.

The settings screen looked correct throughout this bug, because **it** prefixes `../../` itself. The file was uploaded, the setting was right, and the single place it had to work was the only place that was wrong — a screenshot of the settings page cannot show that class of fault.

### The filter

`.portal-brand img` carries `filter: brightness(0) invert(1)`. Correct for the **bundled** mark — a single-colour logo drawn to sit on any header colour — and wrong for an uploaded one, which arrives as a white silhouette. `.portal-brand.has-custom-logo img { filter: none; }`.

> The class is on the **wrapper** and the `<img>` is inside it, so the URL must be resolved **above** the div. Resolving it where the img is leaves the class reading an undefined variable: no error, and the class silently never applies.

## Position

`self_service_logo_position` is `header` (default) or `page`, validated against `SELF_SERVICE_LOGO_POSITIONS`. An unrecognised stored value falls back to `header`, because a logo that renders **nowhere** reads as a broken upload rather than as a setting.

Three states are worth testing, and the third is the one that bites an install that never uploads anything: in the bar; on the page; and **no custom logo with position `page`**, where the bundled mark must stay in the bar and no empty band appear.

## Colours

Hex validated **both ways** — on save and on read — because the value is written into a `style` attribute.

## Patterns

`SELF_SERVICE_PATTERNS` is the allow-list, and the settings screen builds its options from it, so an option appears and disappears with the constant and there is no second list to keep in step. A stored pattern no longer in the list resolves to none.

`dots`, `grid` and `diagonal` are CSS gradients drawn in `currentColor` at ~2–3%.

**`flow` and `mesh` are generated SVG files** (`scripts/gen_portal_flow.php`), and are the exception to everything above:

- An SVG referenced from `background-image` is a **separate document**: it cannot inherit `currentColor`, and CSS gives no opacity control over a background image. So each has a **light and a dark file**, with its strength baked in.
- The maths is documented in the generator. In short: `mesh` is three ribbons, each **rotated about its own centre** (which is what makes them cross and read as depth), each a sum of **two waves at 2π and 4π travelling in opposite directions** (periods that do not divide evenly, so the shape never visibly repeats), with **alpha by distance from the ribbon's spine** (varying stroke *width* does not achieve this).
- Size is the real constraint: the animated canvas version this came from draws 390 lines at 180 steps, which is free per frame and would be ~630KB as SVG. Integer coordinates and reduced sampling hold the density at 22KB and 75KB.

> 🔴 **Bump `self-service-patterns.css?v=` whenever the patterns change.** Softening them from 7% to 3% once reached *nobody*, because the version was set in an earlier commit and never moved. The change looked done and was not.

## Home page layout

*PR #619 by @azmix2000 - review: [PR-619-Portal-Cards-Home-Page-Review](PR-619-Portal-Cards-Home-Page-Review). The next step is the [portal designer](Portal-Designer-Design).*

### The settings

Four `system_settings` rows, read through `selfServicePortalSettings()` like the rest of Appearance:

| Key | Values | Default | Read by |
|---|---|---|---|
| `self_service_home_layout` | `SELF_SERVICE_HOME_LAYOUTS` = `classic`, `cards` | `classic` | `self-service/includes/header.php` (the body class), `self-service/index.php` |
| `self_service_cards_service_label` | up to 60 characters, no control characters; empty = the translated default | empty | `self-service/index.php` |
| `self_service_cards_help_label` | the same | empty | `self-service/index.php` |
| `self_service_cards_primary_action` | `SELF_SERVICE_PRIMARY_ACTIONS` = `service`, `help` | `service` | `self-service/index.php` |

Like the colours, they are checked **both ways**: `api/system/self_service_portal.php` refuses an unknown layout, label or button, and `selfServicePortalSettings()` turns an unknown stored layout or button back into the default:

```php
'home_layout'         => in_array($get('self_service_home_layout'), SELF_SERVICE_HOME_LAYOUTS, true)
                         ? $get('self_service_home_layout') : 'classic',
```

### One body class, scoped to the dashboard

```php
if (($activeNav ?? '') === 'dashboard' && ($ssAppearance['home_layout'] ?? 'classic') === 'cards') {
    $ssBodyClass = trim($ssBodyClass . ' ss-dashboard-cards');
}
```

Every Cards rule in `self-service.css` starts `body.ss-dashboard-cards`, and the page's script asks the same class (`document.body.classList.contains('ss-dashboard-cards')`), so no other portal page - and no Classic page - can be changed by it.

### Each block written once

The page's blocks are PHP closures - `$ssBlockRecentTickets(bool $cards)`, `$ssBlockRequests(bool $cards)`, `$ssBlockStatus(string $class)`, `$ssBlockArticles(string $class)`, `$ssBlockOverview()` - and each layout calls them in its own order:

```php
<?php if ($ssCardsLayout): ?>
<div class="ss-dashboard-content">
    <div class="dashboard-main-column">
        <?php $ssBlockRecentTickets(true); $ssBlockRequests(true); ?>
    </div>
    <div class="dashboard-sidebar">
        <?php $ssBlockOverview(); $ssBlockStatus('dashboard-system-status'); $ssBlockArticles('dashboard-popular'); ?>
    </div>
</div>
<?php else: ?>
<?php $ssBlockRequests(false); ?>
<div class="portal-grid">
    <?php $ssBlockRecentTickets(false); $ssBlockStatus(''); ?>
</div>
<?php $ssBlockArticles(''); ?>
<?php endif; ?>
```

> 🔴 **TRAP: never copy a block's markup into a second layout.** The page's script finds its containers by id, and `getElementById` finds only the first. The first version of #619 wrote four blocks twice; `tests/duplicate-element-ids.php` (CI) failed seven ids, and the copies had already lost their comments. A block that should look different in a layout takes a parameter.

`$ssBlockStatus` and `$ssBlockArticles` return early when Service Status or Knowledge is switched off for the portal (`portalModuleOn()`, GH #217); the **Request a service** button is drawn only with Forms on, and the highlighted button falls back to **Get IT help** without it.

### Classic must not change

> 🔴 **TRAP: Cards shows six recent tickets; the API returns ten.** `api/self-service/get_dashboard.php` keeps `LIMIT 10` (Classic shows them all) and `renderRecentTickets()` takes the first six on Cards. Shortening the API for Cards changed Classic in the PR as first sent; `tests/portal-home-layout.php` fails if it comes back.

```js
const cardsLayout = document.body.classList.contains('ss-dashboard-cards');
if (cardsLayout) tickets = tickets.slice(0, 6);
```

The proof is a Classic screenshot compared pixel by pixel with 7.8.0's: 0 pixels differ.

### The ticket overview

`get_dashboard.php` adds `ticket_summary.resolved` - the person's tickets in a status with `is_closed = 1` - beside `total` and the per-status counts. `renderTicketOverview()` draws the ring as a CSS `conic-gradient` from `--resolved-pct`, in the portal's accent:

```css
background: conic-gradient(var(--ss-dashboard-accent) 0 var(--resolved-pct, 0%), var(--surface-3, #e9eff3) var(--resolved-pct, 0%) 100%);
```

`--ss-dashboard-accent` is the header colour when one is set, else the portal accent, so the page follows the branding.

### Dark mode

> 🔴 The filled button uses **`--on-accent`**, never `--ss-on-accent`. Inside `.portal-layout`, `--on-accent` turns dark in dark mode because the dark-mode portal accent is a light green; `--ss-on-accent` stays white for the header bar. White on that green was unreadable on the first version of #619.

### Tests

[`tests/portal-home-layout.php`](Developer-Tests-System#testsportal-home-layoutphp) - 17 checks.

---

## See also

- [Attached documents — developer guide](Attached-Documents-Developer-Guide) (the same upload helper) · [Landing page and branding](Landing-Page) · [Theming and dark mode](Theming-and-Dark-Mode)
