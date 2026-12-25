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
| 24 translations | done 23 Dec 2026 - all 22 locales, through the gated pipeline (i18n gate 100%) |

## Major incidents against this list (24-25 Dec 2026)

Stage 1 shipped in 7.7.0 as a **preview**, with rows 1-4, 18, 22 and 24 done (Ed's choice: the release also carried security fixes). The rest followed on 25 Dec:

| Rows | State |
|---|---|
| 1-4, 18, 22, 24 | done in stage 1 (24 Dec) - schema, service, capability + manifest, launcher and `--mi-*` tokens, three workflow triggers, demo data, 22 locales |
| 5-10 | checked 25 Dec: every screen in light, dark and at 390 px, every tab, button and dialog clicked; one fault found and fixed - the module was missing from `MODULE_ACCENT_PREFIX`, so dark mode used the header red as the accent (Logistics had the same gap; `tests/module-accent.php` now catches it) |
| 11 MCP / Talk | `search_major_incidents`, `get_major_incident` - as visible as the ticket, confidential ones kept home |
| 12 Report Packs | `mi.kpis`, `mi.trend`, `mi.list`, area `major_incidents` in `AREAS` |
| 13 search, 15 palette, 16 recent + preview | `listFor()` (MI-0007 too), type `major_incident`, `canSee()` gates |
| 14 REST API | [REST API: Major incidents](REST-API-Major-Incidents) - openapi_check PASS |
| 17 linked records | `major_incident` in `entityLinkTypes()` |
| 19 notifications | `major_incident.role`, `major_incident.ended` |
| 20 Watchtower | live now, roles to fill, ended in 30 days - page and extension |
| 21 person / asset pages | the person's page card; the asset Tickets tab pill |
| 23 Bingo | four cards |
| 25 wiki | [Major incidents](Major-Incidents), [Developer Guide](Major-Incidents-Developer-Guide), REST page, [test catalogue](Developer-Tests-Tickets) |

## Related

- [UI Style Guide](UI-Style-Guide) · [Help page house style](Help-Page-House-Style) · [Code traps](Code-Traps)
- [Logistics - Developer Guide](Logistics-Developer-Guide) · [Purchase Orders - Developer Guide](Purchase-Orders-Developer-Guide)
