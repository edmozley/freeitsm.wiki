# New module checklist

*(22 Dec 2026)* A module is not finished when its own screens work. It is finished when it is in **every place the rest of FreeITSM looks**. Logistics shipped in 7.3.0 with its screens and service only, and was missing from most of the list below. This page exists so the next module is not.

**How to use it:** before a module goes into a release, go down this list. Each row names the file(s) to touch and the newest module that does it properly - copy that one (Purchase orders, 7.0.0, is the most complete). A row that genuinely does not apply gets a one-line reason on the module's design page, not silence.

## 1. The module itself

| | What | Where | Copy from |
|---|---|---|---|
| 1 | Schema in all three places, seeds reused not duplicated | `database/freeitsm.sql`, `includes/db_verify_schema.php`, `scripts/gen_db_verify_indexes.php`, seeds in `api/system/db_verify.php` | any |
| 2 | Service layer, thin endpoints, `TRAP:` comments | `includes/services/<module>.php`, `api/<module>/` | `purchase_orders.php` |
| 3 | Capabilities + settings manifest (tabs, actions, sensitive) | `includes/capabilities.php`, `<module>/settings/manifest.php` | Purchase orders |
| 4 | App launcher, module colour, accent tokens light + dark | `includes/waffle-menu.php`, `includes/module-colors.php`, `assets/css/theme.css` | Domains (`--dom-accent`) |
| 5 | **Dashboard** with tiles that open the list filtered; the list full width | `<module>/dashboard.php` | `purchase-orders/dashboard.php` |
| 6 | **Settings** in the house layout: `window.switchTab`, a table per tab, Add/Edit in the shared dialog, full width | `<module>/settings/index.php` | `purchase-orders/settings/` ([UI Style Guide](UI-Style-Guide)) |
| 7 | **Record page** in the house layout: card with a header band, tight grid, full width when there is no side panel | `<module>/view.php` | `purchase-orders/edit.php` |
| 8 | **Help** in the help.css house style, every section checked against the code | `<module>/help.php` | `purchase-orders/help.php` ([Help page house style](Help-Page-House-Style)) |
| 9 | Phone view (no sideways scroll at 390 px), dark mode | `data-mobile-module`, `mobile.css` | [Mobile-friendly techniques](Mobile-Friendly-Techniques) |
| 10 | Click **every** tab, button and dialog in Chrome before calling it done | - | - |

## 2. Everywhere else

| | What | Where | Copy from |
|---|---|---|---|
| 11 | **MCP / Talk** tools (read only, company scope from the key) | `includes/mcp/tools.php`, `lang/*/talk.php` labels | Purchase orders, Logistics |
| 12 | **Report Pack** blocks - and the area in the designer's `AREAS` | `includes/report_packs/blocks_<module>.php`, `blocks.php`, `assets/js/report-packs/designer.js`, Reporting help | Purchase orders, Logistics |
| 13 | **Global Search** | `api/system/global_search.php` | Purchase orders |
| 14 | **REST API v1** (+ spec, `openapi_check.php` must pass) | `api/v1/resources/`, `api/v1/lib/routes.php`, `modules.php`, `permissions.php`, `spec.json` | Purchase orders |
| 15 | **Command palette** | `assets/js/command-palette.js` | Purchase orders |
| 16 | **Recently viewed** and **hover preview** | `includes/recent_trail.php`, `includes/record_preview.php` | Purchase orders |
| 17 | **Linked records** (tickets, changes, projects can link to it) | `includes/entity_links.php` | Purchase orders |
| 18 | **Workflow** triggers (`wf_emit`) and actions, company scope | `workflow/includes/engine.php`, `includes/workflow_tenancy.php` | Purchase orders |
| 19 | **Notifications** (bell + email), labels guard | `includes/services/notifications.php` | Purchase orders |
| 20 | **Watchtower** queries and browser-extension cards | `includes/watchtower_queries.php`, `watchtower_extension_cards.php`, `watchtower_settings.php` | Purchase orders |
| 21 | The records it touches show it: the **person page**, the **asset page**, the **supplier page** | `people/includes/render.php`, `asset-management/`, `contracts/suppliers/` | Purchase orders |
| 22 | **Demo data** | `database/demo-data/<module>.json`, `includes/demo_data.php` | Purchase orders |
| 23 | **Feature Bingo** cards | `includes/feature_bingo/cards/<module>.php` | any |
| 24 | **Translations** - every locale that has the module's neighbours | `lang/*/<module>.php`; `php -d memory_limit=1G scripts/i18n_gate.php --keys` | - |
| 25 | **Wiki**: user page, developer guide (with real snippets), design decisions, test catalogue rows, README, changelog | wiki | Logistics |

## Logistics against this list (22 Dec 2026)

| Row | State |
|---|---|
| 1-4, 23, 25 | done in 7.3.0 / 7.4.0 |
| 5-10 | fixed 22 Dec 2026 (Dashboard, settings, record page, help, phone, dark) |
| 11 MCP / Talk, 12 Report Packs | added 22 Dec 2026 |
| 13 search, 15 palette, 16 recent + preview, 21 person / asset / supplier pages | added 22 Dec 2026 |
| 17 linked records | added 22 Dec 2026 - a ticket, a purchase order, a Starters & leavers case (the design's "Linked to") |
| 18 workflow, 19 notifications, 20 Watchtower | added 22 Dec 2026 |
| 14 REST API | added 22 Dec 2026 - [REST API: Logistics](REST-API-Logistics) |
| 22 demo data | added 22 Dec 2026 |
| 24 translations | **owed**: the Logistics screens (403 strings) and the strings added for the rows above, in 22 locales |

## Related

- [UI Style Guide](UI-Style-Guide) · [Help page house style](Help-Page-House-Style) · [Code traps](Code-Traps)
- [Logistics - Developer Guide](Logistics-Developer-Guide) · [Purchase Orders - Developer Guide](Purchase-Orders-Developer-Guide)
