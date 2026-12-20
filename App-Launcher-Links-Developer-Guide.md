# 🔗 App Launcher Links - Developer Guide *([#591](https://github.com/edmozley/freeitsm/issues/591))*

The waffle menu's **Links** tab: the other tools a team uses, set under **System -> Links**. User page: [System - Links](System#links-systemlinks-591).

## Files

| File | What it does |
|---|---|
| `includes/app_links.php` | Everything: `APP_LINK_ICONS` (31 built-in outline icons), `APP_LINK_COLOURS` (12 palette keys), `appLinksReady()`, `appLinkGradient()`, `appLinkUrlOk()`, `appLinksForCompany()`, `appLinksForAnalyst()`, `appLinkSave()`, `appLinkDelete()`, `appLinkOrder()` |
| `api/system/app_links.php` | GET the company's links + icons + colours + roles; POST `save` / `delete` / `order`. Admin only (`admin_api_guard.php`) |
| `system/links/index.php` | The page: list with tile previews, up / down, the Add / Edit dialog with the icon grid, colour swatches and role ticks |
| `includes/waffle-menu.php` | The tab and pane, only when `appLinksForAnalyst()` returns something; `waffleShowTab('links')` |
| `system/includes/areas.php` | The System landing card (group *look*, after Module colours) and its `links` icon |
| `system/help/links.php`, `system/help/_registry.php` | The help page |
| `database/freeitsm.sql`, `includes/db_verify_schema.php`, `api/system/db_verify.php` | `app_links`, `app_link_roles` (FKs cascade to the link and to `rbac_roles`) |
| `tests/app-links.php` | 20 checks |

## The data

```sql
CREATE TABLE IF NOT EXISTS `app_links` (
    `id`        INT NOT NULL AUTO_INCREMENT,
    `tenant_id` INT NULL,              -- NULL = the Default company
    `name`      VARCHAR(100) NOT NULL,
    `url`       VARCHAR(500) NOT NULL, -- http / https only (appLinkUrlOk)
    `icon`      VARCHAR(30) NULL,      -- a key of APP_LINK_ICONS, or NULL = the first letter
    `colour`    VARCHAR(20) NOT NULL DEFAULT 'slate',   -- a key of APP_LINK_COLOURS
    `position`  INT NOT NULL DEFAULT 0,
    ...
);
CREATE TABLE IF NOT EXISTS `app_link_roles` (`link_id` ..., `role_id` ...);   -- none = everyone
```

Only keys are stored - never markup, never a colour value. The SVG comes from `APP_LINK_ICONS[$icon]` at render time, so a hand-edited row cannot inject anything: an unknown key reads as the first letter.

## Safe addresses

```php
function appLinkUrlOk(string $url): bool
{
    if ($url === '' || strlen($url) > 500 || preg_match('/[\s<>"\']/', $url)) return false;
    $p = parse_url($url);
    return is_array($p) && in_array(strtolower((string)($p['scheme'] ?? '')), ['http', 'https'], true) && !empty($p['host']);
}
```

`javascript:`, `data:`, relative paths and anything with a quote or angle bracket are refused at save time; the launcher still escapes the address (`htmlspecialchars`) and opens it with `target="_blank" rel="noopener noreferrer"`.

## Colours

`APP_LINK_COLOURS` maps a palette key to a module whose **default** gradient it borrows (`includes/module-colors.php`): `blue` -> tickets, `navy` -> files, `slate` -> watchtower and so on. Defaults rather than the install's own module colours, so a link keeps its colour when someone recolours a module - and those pairs already carry white icons in both themes.

```php
function appLinkGradient(string $colour): array
{
    // TRAP: global FIRST, then require_once. ...
    global $defaultModuleColors;
    require_once __DIR__ . '/module-colors.php';
    $module = APP_LINK_COLOURS[$colour] ?? APP_LINK_COLOURS['slate'];
    return $defaultModuleColors[$module] ?? ['#1e293b', '#0f172a'];
}
```

**TRAP (it bit during the build):** with `require_once` first, the API endpoint - which had not loaded `module-colors.php` yet - defined the array in the function's own scope, the `global` line then pointed the name at the empty global, and every swatch on System -> Links came out slate. The waffle worked only because its page had loaded the file already. `tests/app-links.php` checks every colour has its own gradient.

## Who sees what

`appLinksForAnalyst()` takes the analyst's **active company** (`getActiveTenantId()`), keeps a link with no roles, keeps a role-limited link only if the analyst holds one of its roles directly (`rbac_analyst_roles`) or through an active team (`rbac_team_roles` + `analyst_teams`), and keeps everything for an administrator. Any error returns `[]` - the launcher is on every page and must never break one.

## Design decisions (2026-12-20, from the issue)

- **Optional by having nothing set** - no on/off setting: no links, no tab.
- **A tab of their own**, never mixed into the module grid, so a tool is not taken for a module.
- **Built-in icons, not uploads or favicons** - uploaded SVGs are a script risk and every logo a different shape; fetching favicons would make FreeITSM call third parties on its own.
- **Roles, not a new permission**, to limit a link; **administrators see all** (they manage them, and would otherwise not see what they configured).
- **Per company**, like other per-company settings; the Default company is stored as NULL (and matched either way).
- **Order by arrows**, not drag and drop: keyboard-friendly and the list is short.

## Tests

`tests/app-links.php` (20): javascript: / data: / relative / quoted addresses refused; unknown icon and colour refused; a name needed; every colour its own gradient; saved in order with icon / no icon and colour; reordered; a role-limited link (unknown role dropped) seen by the holder and an administrator but not someone else; another company's link neither listed nor deletable; a real page shows the tab and the link with noopener and not the role-limited one; no links, no tab; cleaned up.
