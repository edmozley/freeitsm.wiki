# Power BI template - design

**Status: BUILT** (25 December 2026) - [Power BI template](Power-BI-Template) · [Developer Guide](Power-BI-Template-Developer-Guide). SLA page still to come (needs stored SLA results). The template reads the **[reporting views](Reporting-On-Your-Data)**, not the REST API (see Decisions). The API sections below are kept as the record of the first proposal. [Enterprise readiness roadmap](Enterprise-Readiness-Roadmap), phase 1, item 11. Questions at the end.

---

> [!NOTE]
> **25 December 2026:** the [reporting views](Reporting-On-Your-Data) now exist (tickets, changes, problems, assets), with a [data dictionary](Reporting-Data-Dictionary) and [worked queries](Reporting-Queries). A template built later should read those views rather than the REST API or the raw tables.

## The need

Many organisations report on everything in **Power BI**. They want FreeITSM's tickets, changes, problems and assets in their own dashboards, refreshed on a schedule, beside data from their other systems - without writing a connector themselves. Evaluations ask: "is there a Power BI integration?"

## What exists today

- The [REST API](REST-API) reads every main record: `/tickets`, `/changes`, `/problems`, `/tasks`, `/assets`, `/projects`, `/purchase-orders`, `/contracts`, `/service-status`, and the lookup lists (`/statuses`, `/priorities`, `/ticket-types`, `/departments`, `/analysts`, `/companies`, ...).
- Paging with `?page=` and `?per_page=` (up to 100), totals in `meta`. Tickets filter by `created_since`, `updated_since`, `closed_since`.
- API keys can be read-only and limited to some companies, an expiry, and where they may be used from (#287).
- FreeITSM's own reporting: the Report Pack and dashboards, including [SLA compliance](SLA-Management) (item 6).

**Gaps for reporting:** the ticket list does not return the **category**, the **team** or the **SLA outcome** (met / breached / running, response and resolution) - the three things almost every service desk report is cut by.

## The shape

### 1. Fill the API gaps (a small code change)

Add to the ticket list and single ticket: `category` (id, name, full path), `team` (id, name), and `sla` (policy, response due / met at / met?, resolution due / met at / met?, paused time) - worked out by the same `sla_ticket_outcome()` the SLA reports use, so Power BI and FreeITSM never disagree. Same for changes (risk level, CAB outcome) and problems where useful. Documented in the OpenAPI spec as usual.

### 2. The template

A **Power BI template file** (`FreeITSM.pbit`) published with each release, plus a guide. Opening it asks two things - the FreeITSM address and an API key - and loads:

| Table | From | Notes |
|---|---|---|
| Tickets | `/tickets` | category, team, SLA, created/closed dates |
| Changes | `/changes` | type, risk, outcome, windows |
| Problems | `/problems` | |
| Tasks | `/tasks` | |
| Assets | `/assets` | type, status, location |
| Lookups | `/statuses`, `/priorities`, `/ticket-types`, `/departments`, `/analysts`, `/companies` | joined as dimensions |
| Date | generated | a calendar table for trends |

With ready-made report pages: **ticket volume and trend**, **SLA compliance** (by priority, team, month), **backlog and age**, **first-time fix**, **changes by outcome**, **asset estate**.

The queries page through the API (100 at a time) and, for tickets, refresh **incrementally** - only what changed since the last refresh (`updated_since`) - so a large install refreshes in minutes, not hours.

### 3. Security

- The guide says to create a **dedicated read-only API key**, limited to the companies the report should see, with an expiry and, where possible, limited to the address the Power BI gateway or service calls from.
- The key lives in Power BI's credential store, never in the template file.
- Confidential tickets follow the key's analyst's access, as any API call does.

### 4. The guide

A wiki page and PDF: create the key, open the template, enter the address and key, publish to the Power BI service, set up scheduled refresh (through an on-premises data gateway when FreeITSM is not reachable from the internet), and what to check if a refresh fails.

## How it is made

The template itself has to be built and saved in **Power BI Desktop** (Windows). The design fixes the queries (Power Query M), the model and the pages, so the file can be built from this page; the M for paging is kept in the repo as text beside it so changes are reviewable.

## The build, in stages

1. The API gaps: category, team and SLA on tickets (tests, spec).
2. The Power Query functions (paging, incremental refresh) and the model, as text in the repo.
3. The `.pbit` file and report pages, built in Power BI Desktop; the guide.

## Not in this

- A certified Power BI connector in Microsoft's gallery (a much larger, separate process).
- Writing back to FreeITSM from Power BI.
- Other BI tools - the same API works for Tableau or Looker; only Power BI gets a template.

## Questions

1. **Who builds the .pbit?** It needs Power BI Desktop on Windows, which my working environment does not have. Can you (or a contributor) build it from this page, or should stage 3 wait until that is possible?
2. **SLA in the API** - is adding SLA outcome to the ticket API fine to do on its own as stage 1? It also helps anyone integrating without Power BI.

## Decisions

| Date | Decision | Options | Chosen | Why | Who |
|---|---|---|---|---|---|
| 22 Dec 2026 | SLA in the API | Power BI works it out / **the API returns FreeITSM's own answer** | API, via `sla_ticket_outcome()` | Power BI and FreeITSM must never disagree about a breach | me |
| 22 Dec 2026 | Refresh | full / **incremental by `updated_since`** | incremental | large installs | me |
| 22 Dec 2026 | Credentials | in the file / **Power BI's credential store** | store | a template is shared; a key must not be | me |
| 25 Dec 2026 | Where the template reads from | the REST API / **the reporting views** | reporting views, through the MySQL ODBC driver | fast and simple, columns kept from release to release, and a reporting account can be given the views and nothing else; the REST API stays for installs where nothing can reach the database | me |
| 25 Dec 2026 | Who builds the .pbit (question 1) | wait / **build it here** | built here as a Power BI project (text in the repo), checked in Power BI Desktop, saved as .pbit | Power BI Desktop is now installed on the build machine, and a text project shows every change in git | me |
| 25 Dec 2026 | SLA (question 2) | in the API first / **a stored SLA-results table next, read by a view** | stored table, after the first template | FreeITSM works SLA out from business calendars and does not store it, so no view can show it yet | me |
