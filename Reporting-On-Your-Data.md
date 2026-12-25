# 📊 Reporting on your data

FreeITSM has its own reports - **[Report Packs](Report-Packs)**, **[emailed reports](Emailed-Reports)** and each module's dashboard. When you want something they don't do - your own Excel workbook, a Power BI dashboard, a feed into a data warehouse - this section is for you.

You report from **reporting views**: ready-made, read-only tables in your FreeITSM database that answer the common questions without you having to learn its inner workings.

| Page | What it gives you |
|---|---|
| 📖 **[Data dictionary](Reporting-Data-Dictionary)** | Every view and every column, in plain English |
| 🧮 **[Reporting queries](Reporting-Queries)** | Worked SQL for the questions people ask most - tickets per month, open backlog, time to close, change success, warranties ending - with sample results |
| 📊 **[Power BI template](Power-BI-Template)** | A ready-made Power BI report on the views - four pages of dashboards, downloaded from Reporting -> Help |
| 🛠️ **[Developer guide](Reporting-Views-Developer-Guide)** | How the views are built and how to add one |

**Available now:** tickets, changes, problems and assets. More modules are added over time; each appears in the data dictionary when it arrives.

## Why views, not the tables

You could read FreeITSM's tables directly - it is your database. But the tables change in most releases, and several of them give believable, wrong numbers if you don't know their history. The views settle those for you:

| The trap in the tables | What the views do |
|---|---|
| A ticket's assignee is stored in two columns, and the older one can be out of date | `owner_id` / `owner_name` - the person shown as **Owner** on the ticket |
| A ticket, change or asset with no company has `NULL` in its company column | `company_id` and `company_name` are never empty: those records are the **Default company's** |
| A status called *Resolved* may not be a closed one | `status_is_closed` - count closed things with this, never by name |
| Deleted tickets stay in the table, in the trash | Tickets in the trash are left out |
| Every time is stored in UTC | Every time column ends in `_utc`, so nobody forgets |
| Demo data from System -> Demo data mixes in with real records | `is_demo = 1` marks it, so it can be filtered out |

**And they keep working.** A view's columns are only ever added to, never renamed or removed, so a workbook or dashboard built on them survives an upgrade. A report built on the tables may not.

**And they keep private things private.** No message bodies, notes or descriptions are in them, and a [confidential](Confidential-Tickets) ticket's subject is empty.

## What it does not cover yet

- **SLA results.** Whether a ticket met its targets depends on your business calendars and pauses, which FreeITSM works out as it goes rather than storing. For SLA compliance use the **SLA compliance** block in [Report Packs](Report-Packs) or the ticket dashboard widget. `minutes_to_close` in the views is plain clock time.
- **Other modules** (contracts, projects, purchase orders, the CMDB...) - coming, a few at a time.
- **Live feeds into a warehouse.** The views are tables you read on a schedule; there is no change stream pushed out. The [REST API](REST-API) has "changed since" filters for incremental pulls.

## Setting it up

### 1. Make sure the views exist

The views are created by **System -> Database Verification**. Run it once after upgrading to 7.9.0 or later; it creates them, and refreshes them whenever a later release changes them. If the result shows a **reporting views** warning, the database user FreeITSM connects as is not allowed to create views (common on shared hosting) - ask whoever runs your database to grant it `CREATE VIEW` and run Database Verification again. Nothing else in FreeITSM depends on the views.

### 2. Create a read-only account that sees only the views

Never connect a reporting tool with the account FreeITSM itself uses - that one can change and delete anything. Make a separate account that can **read the views and nothing else**. Whoever administers your MySQL or MariaDB server runs:

```sql
CREATE USER 'freeitsm_reports'@'%' IDENTIFIED BY 'a long random password';
GRANT SELECT ON freeitsm.reporting_tickets  TO 'freeitsm_reports'@'%';
GRANT SELECT ON freeitsm.reporting_changes  TO 'freeitsm_reports'@'%';
GRANT SELECT ON freeitsm.reporting_problems TO 'freeitsm_reports'@'%';
GRANT SELECT ON freeitsm.reporting_assets   TO 'freeitsm_reports'@'%';
```

Replace `freeitsm` with your database's name, and `'%'` with the address the reports will come from (your BI server, or `localhost`) if you can. The account can read the four views - and is refused on every table, so it can never see a message, a password hash or anything else. (Tested: an account set up exactly like this read all four views and was refused on `tickets` and `analysts`.) When more views are added, grant those too.

> [!TIP]
> Keep the database off the internet. Report from inside your network, or over a VPN or SSH tunnel - not by opening MySQL's port 3306 to the world.

### 3. Connect your tool

**Excel (Windows)**
1. Install the free **MySQL ODBC driver** ("Connector/ODBC") from mysql.com - 64-bit if your Office is 64-bit. (It works with MariaDB too.)
2. In Excel: **Data -> Get Data -> From Other Sources -> From ODBC**.
3. Choose **(None)** for the data source name, open **Advanced options**, and give a connection string such as
   `Driver={MySQL ODBC 26.7 Unicode Driver};Server=your-db-server;Database=freeitsm;` - the exact driver name (it changes with the version) is shown in Windows' *ODBC Data Sources (64-bit)* app.
4. Sign in with the **freeitsm_reports** account, pick a view (or paste one of the [worked queries](Reporting-Queries) into **Advanced options -> SQL statement**), and **Load**.
5. **Data -> Refresh All** brings it up to date whenever you like.

This is what you get - the open tickets from `reporting_tickets`, read through an account that can see only the reporting views (tested with Excel for Microsoft 365 and Connector/ODBC 26.7, on a test install with made-up data):

![Open tickets loaded into Excel from reporting_tickets](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/reporting-excel-open-tickets.png)

And a worked query - [open tickets by status](Reporting-Queries#open-tickets-by-status) - with an ordinary Excel chart on top. Refresh, and the table and the chart both update:

![Open tickets by status, with a chart, in Excel](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/reporting-excel-by-status.png)

**Power BI Desktop** (tested with Power BI Desktop from the Microsoft Store and Connector/ODBC 26.7)
1. Install the same **MySQL ODBC driver** as for Excel.
2. **Get data -> Get data from another source**, search for **ODBC** and choose **Odbc**.
3. Set **Data source name** to **(None)**, open **Advanced options**, and give the connection string - driver, server and database only, never the password. Leave **SQL statement** empty to pick views, or paste a [worked query](Reporting-Queries) there. **OK**.

   ![Power BI's From ODBC dialog with the connection string](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/reporting-powerbi-odbc.png)

4. On the **Database** tab, sign in with the **freeitsm_reports** account, then **Connect**.

   ![Signing in with the reporting account](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/reporting-powerbi-signin.png)

5. The **Navigator** lists what the account can see - with an account set up as in step 2 above, the four reporting views and nothing else. Tick the ones you want and **Load** (or **Transform Data** to shape them first).

   ![The Navigator showing only the reporting views, with a preview of reporting_tickets](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/reporting-powerbi-navigator.png)

6. Build the report. To refresh it on a schedule in the Power BI service, the on-premises data gateway must be able to reach your database.

> [!NOTE]
> Power BI also has its own **MySQL database** connector, but it needs another driver from Oracle (MySQL Connector/NET) - without it you get *"unable to find a database provider with invariant name 'MySql.Data.MySqlClient'"*. The ODBC route above needs only the driver you already installed for Excel.

**Any SQL tool** (DBeaver, HeidiSQL, MySQL Workbench, phpMyAdmin...) - connect with the same account and query the views like tables.

## Tips for good numbers

- **Leave out demo data:** `WHERE is_demo = 0`.
- **Count each request once:** leave out merged tickets, `AND merged_into_ticket_id IS NULL`.
- **Group by your own day, not UTC's:** convert first, e.g. `CONVERT_TZ(created_utc, '+00:00', 'Europe/London')` (needs your server's time zone tables), or convert in Excel or Power BI.
- **Open and closed by flag, not name:** `status_is_closed = 0` is open.

## Related

[Data dictionary](Reporting-Data-Dictionary) · [Reporting queries](Reporting-Queries) · [Report Packs](Report-Packs) · [Emailed reports](Emailed-Reports) · [REST API](REST-API) · [Backup and restore](Backup-And-Restore) · [Developer guide](Reporting-Views-Developer-Guide)
