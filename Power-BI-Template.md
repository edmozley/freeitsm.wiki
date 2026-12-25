# 📊 Power BI template

A ready-made **Power BI report** for FreeITSM: four pages of dashboards on your tickets, changes, problems and assets, which you can use as they are, change, or build on. It reads the **[reporting views](Reporting-On-Your-Data)**, so the numbers follow FreeITSM's own rules - the real owner, closed by the closed flag rather than a status's name, merged tickets counted once, the Default company for records with no company.

The file holds **no data**. When you open it, Power BI asks where your database is, you sign in, and the report fills with your own data. Developer guide: [Power BI template - Developer Guide](Power-BI-Template-Developer-Guide).

## Where to get it

**Reporting -> Help -> Understanding the data -> Power BI template -> Download.** Your FreeITSM hands out the template that matches its own reporting views, so the two are always in step (anyone with the Reporting module can download it; the file is never served on its own).

![Reporting help, with the download](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/powerbi-template-help.png)

## Before you start

1. **Power BI Desktop** (free, from the Microsoft Store or microsoft.com) on Windows.
2. The free **MySQL ODBC driver** (Connector/ODBC, 64-bit) on the same computer.
3. A **read-only database account** that can see the reporting views and nothing else - see [Reporting on your data](Reporting-On-Your-Data#2-create-a-read-only-account-that-sees-only-the-views). Run **System -> Database Verification** once after upgrading so the views exist.

## Opening it

1. Open **FreeITSM.pbit**. Power BI asks for five things:

   ![The template's questions](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/powerbi-template-parameters.png)

   | Asks for | What to give |
   |---|---|
   | **Server** | Your database server's name or address |
   | **Port** | Usually `3306` |
   | **Database** | FreeITSM's database name (in `config.php` on the server) |
   | **OdbcDriver** | The driver's name exactly as Windows' **ODBC Data Sources (64-bit)** app lists it, e.g. `MySQL ODBC 26.7 Unicode Driver` |
   | **IncludeDemoData** | `false` - or `true` to try the template on a demo install, whose records are all demo data |

2. **Load**. Power BI asks how to sign in: choose **Database** and give the read-only account. Power BI keeps the sign-in on that computer; it is never saved in the report.

   ![Signing in on the Database tab](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/powerbi-template-signin.png)

3. The report fills in. **Save** it as your own `.pbix`.

## The pages

Every page has a **Company** filter; the first three also filter by **Period** (when records were opened). "Open" counts are always as of now, whatever the period.

**Overview** - open, opened and closed tickets, average hours to close, first-time fix, open problems, change success and assets in use; tickets per month; the open backlog by status, priority, age and team; open changes.

![Overview](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/powerbi-template-overview.png)

**Tickets** - median as well as average time to close, tickets open over 30 days, volume by category, by how they came in and by company, open tickets by owner, and the open tickets themselves, oldest first.

![Tickets](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/powerbi-template-tickets.png)

**Changes and problems** - changes raised per month, by type and risk level, change success, the next 14 days, changes needing CAB; open problems, known errors and the tickets linked to them.

![Changes and problems](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/powerbi-template-changes.png)

**Assets** - assets in use by type and location, warranty state, warranties ending in 90 days (with the days left), assets not seen by inventory for 30 days, unassigned assets and spend by purchase year.

![Assets](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/powerbi-template-assets.png)

<sub>Pictures from a test install with made-up demo data.</sub>

## What the numbers count

| Number | Counts |
|---|---|
| Tickets | Tickets opened in the period; a merged ticket counts once |
| Open tickets | Open now: the status does not count as closed (a status called *Resolved* may still be open) |
| Closed tickets, Avg / Median hours to close | Tickets *closed* in the period; clock hours, nights and weekends included, SLA pauses not taken off |
| First-time fix % | Of the tickets closed in the period where the question was answered |
| Change success % | Of the changes with a post-implementation review |
| Out of warranty, Not seen for 30 days | Assets in use that have a warranty date / have been seen by inventory |

Every measure has its rule in its description inside Power BI (hover over it in the **Data** pane, under **Metrics**).

**Not included yet: SLA results.** Whether a ticket met its targets depends on business calendars and pauses, which FreeITSM works out rather than stores - use the SLA compliance block in [Report Packs](Report-Packs). An SLA page will follow once FreeITSM stores those results.

## Keeping it up to date

- **Refresh** in Power BI Desktop whenever you like.
- To refresh on a schedule, **Publish** to the Power BI service and set up scheduled refresh; the service reaches your database through the **on-premises data gateway**, installed on a machine that can reach the database.
- Times are **UTC** throughout.

## If something goes wrong

| You see | Check |
|---|---|
| *Data source name not found and no default driver specified* | **OdbcDriver** must match the name in the ODBC Data Sources (64-bit) app exactly - and the driver must be 64-bit |
| *Access denied for user* | The account and password, and that the account may connect from this computer's address |
| *Table ... doesn't exist* | Run **System -> Database Verification** on FreeITSM; it creates the reporting views |
| Everything is zero on a demo install | Set **IncludeDemoData** to `true` (Home -> Transform data -> Edit parameters) |
| Power BI asks to approve a "native database query" | Approve it: each table is one plain `SELECT` of a reporting view |

## Related

[Reporting on your data](Reporting-On-Your-Data) · [Data dictionary](Reporting-Data-Dictionary) · [Reporting queries](Reporting-Queries) · [Developer guide](Power-BI-Template-Developer-Guide) · [Design](Power-BI-Template-Design)
