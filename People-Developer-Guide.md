# People — Developer Guide

User guide: **[People](People)** · Issue: [#153](https://github.com/edmozley/freeitsm/issues/153) step 2 · Plan: [roadmap](People-Customers-and-Suppliers-Roadmap)

A read-only module that assembles one person (a `users` row) or one company (a `tenants` row) from every module that already holds data about them. **No tables of its own** — nothing is stored, copied or synchronised.

---

## Files

| File | Role |
|---|---|
| `includes/people.php` | The data layer: lists, `personDetail()`, `companyDetail()`, and one function per section |
| `people/index.php` | People list (search + filters, fetches `api/people/list.php`) |
| `people/companies.php` | Companies list (server-rendered) |
| `people/person.php`, `people/company.php` | The record pages (server-rendered from one `personDetail()` / `companyDetail()` call) |
| `people/includes/header.php`, `render.php` | Module header; shared section cards, `<head>`, helpers (`ppl*`) |
| `api/people/list.php` | `GET ?q=&company=&status=active\|leavers\|all` — up to 300 rows |
| `assets/css/people.css` | All styling, including the header-nav rule and the accent (`--ppl-accent`, local to the file so `theme.css` did not need re-versioning) |
| `lang/en/people.php` | The `people` namespace |

Registered in: `getModuleRegistry()` (module access), `includes/waffle-menu.php` (waffle + ⌘K module list), `includes/module-colors.php`, the landing page, `common.modules.people`, `entityLink('person'|'company')`, `RECENT_TRAIL_MODULES`, `api/system/global_search.php` and `assets/js/command-palette.js` (types `person`, `company`).

## The two gates

Every section passes **both**, and both belong to the module that owns the data:

1. **Module** — `analystCanAccessModule($conn, $aid, '<module>')`. A section the reader may not see is **absent from `$sections`**, not empty: "no tickets" and "you may not see tickets" are different answers, and the renderer never has to know about permissions.
2. **Company** — the page needs `analystCanAccessUser()` / `analystCanAccessTenant()`; each section then applies its module's own rule:

| Section | Module | Query | Company rule |
|---|---|---|---|
| tickets | `tickets` | `tickets.user_id` / company match, `deleted_datetime IS NULL` | `allAccessibleTenantsFilter(t.tenant_id)` |
| assets | `assets` | `users_assets.user_id` / `assets.tenant_id` | `allAccessibleTenantsFilter(a.tenant_id)` |
| contracts | `contracts` | `party_type='customer'` and `customer_user_id` / `contractCustomerTenantExpr()` | `contractVisibilitySql()` |
| domains | `domains` | `domains.customer_user_id` / `domains.tenant_id` | `allAccessibleTenantsFilter(d.tenant_id)` |
| courses | `lms` | person: `lmsMyCourses(LmsLearner::user())`; company: `lms_progress` grouped by course | LMS has no company scope |
| forms | `forms` | `form_submissions.submitted_by_user_id` | forms have no company; the **ticket link** is shown only if `analystCanAccessTicket()` |

The manager and each report are people too: shown only if the reader could open *their* page.

> 🔑 **Accessible companies, not the active one.** A person page is reached by id from anywhere — a contract, a domain, ⌘K. Filtering to the header's active company would show a real person with "no tickets" whenever the picker pointed elsewhere. Every row shown is one the analyst may already open in its own module.

A person with no company belongs to the **Default** company (`peopleCompanyMatch()` adds `OR col IS NULL` for Default), as everywhere else.

## Adding a section

1. A function in `includes/people.php` taking `$who = ['user' => id]` or `['company' => id]`, returning `['total' => …, 'rows' => […]]`, with that module's company rule.
2. Call it from `personDetail()` / `companyDetail()` behind `$can('<module>')`.
3. A renderer in `people/includes/render.php`, added to `pplSections()` and `pplStats()`.
4. A hidden + positive-control pair in `tests/people-scope.php`.

## Variable names on the pages

⚠️ `includes/waffle-menu.php` runs in the page's global scope and uses `$c`, `$key`, `$row`, `$stmt` and `$conn`. A page variable called `$c` was silently overwritten by the waffle's colour loop — the company page lost its name and showed PHP warnings. Use descriptive names (`$company`) on module pages.

## Tests

`php tests/people-scope.php` — 18 checks inside an always-rolled-back transaction: a restricted analyst cannot list, open or follow a person or company outside their companies (with positive controls), sees only the reports and manager they may see, and an analyst with only People + Tickets gets exactly one section. It also covers the Assets → Users fix (#2095) found while building this.

---

**See also:** [People](People) · [Customer contracts — Developer Guide](Customer-Contracts-Developer-Guide) · [Multi-tenancy — Developer Guide](Multi-Tenancy-Developer-Guide)
