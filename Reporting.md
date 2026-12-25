# Reporting

**Folder**: `reporting/`
**Colour**: Brown `#ca5010`

Report packs, system logs, audit trails, and curated dashboards for cross-module analytics.

## Report Packs (`reporting/packs/`)

Multi-page reports designed once — cover, headings, charts, tables and your own commentary from Tickets, Service Status, Software and Assets/Intune — and exported as a PDF for any period. A Word-like designer with a ribbon, drag and drop, and text edited on the page; private until shared with analysts, teams or departments.

👉 **[Report Packs](Report-Packs)** · 🛠️ **[Developer Guide](Report-Packs-Developer-Guide)**

## Reporting on your own data (Excel, Power BI, SQL)

*(7.9.0)* When Report Packs don't do what you need, report straight from the database through read-only **reporting views** - tickets, changes, problems and assets so far, more added over time. They settle the traps in the raw tables for you, keep message text and confidential subjects out, and keep their columns from one release to the next. A reporting account can be given the views and nothing else.

👉 **[Reporting on your data](Reporting-On-Your-Data)** (setting up, connecting Excel and Power BI) · 📖 **[Data dictionary](Reporting-Data-Dictionary)** · 🧮 **[Worked queries](Reporting-Queries)** · 📊 **[Power BI template](Power-BI-Template)** (Reporting -> Help -> Download) · 🛠️ **[Developer Guide](Reporting-Views-Developer-Guide)**

## System Logs

*(6.3.0)* **Reporting → Logs** opens with a **card for each log**; each opens full screen at its own address:

| Card | Address | Who sees it |
|---|---|---|
| **User logins** | `reporting/logs/logins/` | everyone with Reporting |
| **Email imports** | `reporting/logs/email/` | everyone with Reporting |
| **Background jobs** - with a *All healthy* / *N need attention* note | `reporting/logs/jobs/` (Health), `?tab=history` (Job history) | *View background job health* |
| **API activity** - opens System → API → Activity, where the keys are | `system/api/?tab=activity` | administrators |

![Reporting - Logs, a card per log](images/reporting-logs-landing.png)

Long titles - German *Benutzeranmeldungen*, say - wrap inside their card, hyphenated where the browser can (after 6.8.0, PR [#583](Checklist-Badge-And-Report-Card-Titles-PR-Review)). The link above each log's title goes back to the cards. Old links to `reporting/logs/?tab=jobs` still work - they are sent to `reporting/logs/jobs/`.

**Reporting → Settings** *(6.3.0)* - for people with *Change what background jobs are expected to do* - holds how background jobs are started: the built-in scheduler and its scheduled-task line, the Docker timezone note, and the switch for installs with no scheduled task. See [Background jobs §6](Background-Jobs#6-when-each-job-runs).

- **Login attempt tracking** — successes and failures with IP and user agent
- **Email import logs** — every mailbox check with imported / rejected counts
- **Background jobs** *(#182)* — the health of every scheduled job and every run it has made, for people with *View background job health*. See [Background jobs](Background-Jobs).

*(This page used to list "system event logs"; there was no such tab.)*

All tables searchable and sortable.

## Intune Dashboard (`reporting/intune/`)

Curated dashboard of Microsoft Intune device aggregations.

### KPI strip

Five at-a-glance metrics with threshold-based tone (green/red flags):
- **Total devices**
- **Compliant %** — green/red threshold flagging
- **Encrypted %** — green/red threshold flagging
- **Stale 30+ days** — count of devices not seen by Intune in 30+ days
- **Recently enrolled** — last 7 days

### Eight Chart.js widgets

- Compliance breakdown (Compliant / Non-compliant / Unknown)
- OS distribution (Windows / macOS / iOS / Android)
- Owner type (Corporate vs Personal)
- Top manufacturers
- Top OS versions
- Last-sync window distribution (today / this week / month / older / stale)
- 90-day enrolment trend (line)
- Encryption by OS (stacked bar — Encrypted / Not encrypted per OS)

A **single API call** returns all aggregates so the dashboard renders fast. The toolbar shows the timestamp of the most recent Intune sync job for transparency.

### Drill-down

Click any chart slice/bar/point or any KPI card to open a modal listing the matching devices with name, user, OS, compliance pill, encryption state, and last sync. Paginated (25 rows per page). The modal footer has an **Export CSV** button that downloads every matching row with a UTF-8 BOM so Excel reads it correctly.

## Help

Interactive guide at `reporting/help.php` covering ticket reports, system logs, data interpretation, filters, and reporting best practices.

## Key Tables

| Table | Purpose |
|-------|---------|
| `login_attempts` | Login successes and failures with IP, user agent |
| `mailbox_activity_log` | Email import / rejection audit |
| `system_event_logs` | Administrative actions |
| `intune_devices` | Intune-synced device records (data source for the Intune dashboard) |
| `report_packs` | Report pack designs (one JSON document each) |
| `report_pack_shares` | Who each report pack is shared with, to view or edit |

## On a phone

All five pages work on a phone — see [Mobile: Reporting](Mobile-Friendly-Reporting). The four-item nav moves into the drawer behind the ☰ button; the two log tables and the Intune drill-down device list become a card per row, each value printed against its column heading; and the Intune drill-down fills the screen instead of floating in the middle of it. The desktop is unchanged.
