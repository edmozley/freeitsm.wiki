# 🧮 Reporting queries

Worked SQL for the questions people ask most, over the **[reporting views](Reporting-Data-Dictionary)**. Paste one into Excel's or Power BI's query box, or any SQL tool connected as described in **[Reporting on your data](Reporting-On-Your-Data)**.

> [!NOTE]
> Written from the code (`includes/reporting_queries.php`) by `scripts/gen_reporting_docs.php`, and every query is run against the views by `tests/reporting-views.php`, so none of them can quietly stop working. The sample results come from a **test install with made-up demo data** (the `is_demo = 0` filters were taken out to produce them), so the numbers are illustrations only.

**Tickets:** [Tickets opened per month](#tickets-opened-per-month) · [Open tickets by status](#open-tickets-by-status) · [Average time to close, by priority](#average-time-to-close-by-priority) · [Age of the open backlog](#age-of-the-open-backlog) · [Busiest categories](#busiest-categories) · [Tickets per company per month](#tickets-per-company-per-month) · [First-time fix rate by team](#first-time-fix-rate-by-team) · [Workload by owner](#workload-by-owner)

**Changes:** [Changes by type and status](#changes-by-type-and-status) · [Change success rate](#change-success-rate) · [Changes coming up](#changes-coming-up)

**Problems:** [Open problems with the most tickets](#open-problems-with-the-most-tickets) · [Known errors](#known-errors)

**Assets:** [Assets by type and status](#assets-by-type-and-status) · [Warranties ending soon](#warranties-ending-soon) · [Not seen by inventory for 30 days](#not-seen-by-inventory-for-30-days) · [Spend by year and cost centre](#spend-by-year-and-cost-centre)

---

# Tickets

## Tickets opened per month

*How many tickets did we get each month over the last year?*

```sql
SELECT DATE_FORMAT(created_utc, '%Y-%m') AS month, COUNT(*) AS tickets
FROM reporting_tickets
WHERE created_utc >= DATE_SUB(CURDATE(), INTERVAL 12 MONTH)
  AND is_demo = 0
  AND merged_into_ticket_id IS NULL
GROUP BY month
ORDER BY month
```

💡 Merged tickets are left out so each request counts once. Months are UTC months: a ticket at 00:30 on the 1st in Paris counts in the month before.

<sub>Sample result (demo data):</sub>

| month | tickets |
|---|---|
| 2026-11 | 11 |
| 2026-12 | 28 |

## Open tickets by status

*What is open right now, and where is it?*

```sql
SELECT status, COUNT(*) AS tickets
FROM reporting_tickets
WHERE status_is_closed = 0 AND is_demo = 0
GROUP BY status
ORDER BY tickets DESC
```

💡 Open means status_is_closed = 0, not a status name: a "Resolved" status is often not a closed one, so it belongs here.

<sub>Sample result (demo data):</sub>

| status | tickets |
|---|---|
| Open | 15 |
| In Progress | 7 |
| Awaiting Response | 4 |
| On Hold | 3 |

## Average time to close, by priority

*How long do tickets take to close, by priority, over the last 90 days?*

```sql
SELECT priority, COUNT(*) AS closed_tickets,
       ROUND(AVG(minutes_to_close) / 60, 1) AS avg_hours_to_close
FROM reporting_tickets
WHERE closed_utc >= DATE_SUB(CURDATE(), INTERVAL 90 DAY)
  AND is_demo = 0 AND merged_into_ticket_id IS NULL
GROUP BY priority
ORDER BY avg_hours_to_close
```

💡 Clock hours, nights and weekends included, and SLA pauses not taken off. For SLA targets met, use the SLA compliance block in Report Packs, which uses your business calendars.

<sub>Sample result (demo data):</sub>

| priority | closed_tickets | avg_hours_to_close |
|---|---|---|
| Normal | 4 | 54.0 |
| Critical | 1 | 72.0 |
| Low | 2 | 84.0 |
| High | 3 | 144.0 |

## Age of the open backlog

*How old are the tickets still open?*

```sql
SELECT CASE
         WHEN created_utc >= DATE_SUB(NOW(), INTERVAL 1 DAY)  THEN '1. under a day'
         WHEN created_utc >= DATE_SUB(NOW(), INTERVAL 7 DAY)  THEN '2. 1 to 7 days'
         WHEN created_utc >= DATE_SUB(NOW(), INTERVAL 30 DAY) THEN '3. 8 to 30 days'
         ELSE '4. over 30 days' END AS age,
       COUNT(*) AS tickets
FROM reporting_tickets
WHERE status_is_closed = 0 AND is_demo = 0
GROUP BY age
ORDER BY age
```

💡 The numbers in front keep the bands in order when a tool sorts them as text.

<sub>Sample result (demo data):</sub>

| age | tickets |
|---|---|
| 2. 1 to 7 days | 16 |
| 3. 8 to 30 days | 5 |
| 4. over 30 days | 8 |

## Busiest categories

*What are people asking about most, over the last 90 days?*

```sql
SELECT COALESCE(category, '(no category)') AS category, COUNT(*) AS tickets
FROM reporting_tickets
WHERE created_utc >= DATE_SUB(CURDATE(), INTERVAL 90 DAY)
  AND is_demo = 0 AND merged_into_ticket_id IS NULL
GROUP BY category
ORDER BY tickets DESC
LIMIT 10
```

💡 Tickets with no category are shown as such rather than dropped, so the gap is visible.

<sub>Sample result (demo data):</sub>

| category | tickets |
|---|---|
| (no category) | 39 |

## Tickets per company per month

*For a service provider: how many tickets did each customer raise each month?*

```sql
SELECT company_name, DATE_FORMAT(created_utc, '%Y-%m') AS month, COUNT(*) AS tickets
FROM reporting_tickets
WHERE created_utc >= DATE_SUB(CURDATE(), INTERVAL 6 MONTH)
  AND is_demo = 0 AND merged_into_ticket_id IS NULL
GROUP BY company_name, month
ORDER BY company_name, month
```

💡 company_id and company_name are never empty: tickets with no company belong to the Default company.

<sub>Sample result (demo data):</sub>

| company_name | month | tickets |
|---|---|---|
| Default | 2026-11 | 11 |
| Default | 2026-12 | 28 |

## First-time fix rate by team

*Of the tickets closed this quarter, how many were fixed first time?*

```sql
SELECT COALESCE(team, '(no team)') AS team,
       SUM(first_time_fix = 1) AS fixed_first_time,
       SUM(first_time_fix IS NOT NULL) AS answered,
       ROUND(100 * SUM(first_time_fix = 1) / NULLIF(SUM(first_time_fix IS NOT NULL), 0)) AS percent
FROM reporting_tickets
WHERE closed_utc >= DATE_SUB(CURDATE(), INTERVAL 3 MONTH) AND is_demo = 0
GROUP BY team
ORDER BY percent DESC
```

💡 Only tickets where someone answered the first-time-fix question count towards the percentage; blank answers are not counted as failures.

<sub>Sample result (demo data):</sub>

| team | fixed_first_time | answered | percent |
|---|---|---|---|
| (no team) | *null* | 0 | *null* |

## Workload by owner

*Who owns how many open tickets?*

```sql
SELECT COALESCE(owner_name, '(nobody)') AS owner, COUNT(*) AS open_tickets
FROM reporting_tickets
WHERE status_is_closed = 0 AND is_demo = 0
GROUP BY owner
ORDER BY open_tickets DESC
```

💡 owner_id is the person shown as Owner on the ticket. The tickets table also has an older assigned-analyst column that can be out of date - the view does not use it.

<sub>Sample result (demo data):</sub>

| owner | open_tickets |
|---|---|
| Administrator | 17 |
| (nobody) | 3 |
| Callum Reid | 2 |
| Sarah Williams | 2 |
| Michael Jones | 2 |
| Laura Bennett | 1 |
| ... | ... |

---

# Changes

## Changes by type and status

*What changes were raised in the last 90 days, by type, and where are they now?*

```sql
SELECT change_type, status, COUNT(*) AS changes
FROM reporting_changes
WHERE created_utc >= DATE_SUB(CURDATE(), INTERVAL 90 DAY) AND is_demo = 0
GROUP BY change_type, status
ORDER BY change_type, changes DESC
```

<sub>Sample result (demo data):</sub>

| change_type | status | changes |
|---|---|---|
| Emergency | Cancelled | 1 |
| Normal | Draft | 1 |
| Normal | Approved | 1 |
| Normal | In Progress | 1 |
| Standard | Completed | 1 |

## Change success rate

*Of the changes reviewed after they were done, how many were successful?*

```sql
SELECT change_type,
       SUM(pir_was_successful = 1) AS successful,
       SUM(pir_was_successful = 0) AS unsuccessful,
       ROUND(100 * SUM(pir_was_successful = 1) / NULLIF(COUNT(pir_was_successful), 0)) AS percent_successful
FROM reporting_changes
WHERE is_demo = 0
GROUP BY change_type
```

💡 Only changes with a post-implementation review count; one not yet reviewed is neither a success nor a failure.

<sub>Sample result (demo data):</sub>

| change_type | successful | unsuccessful | percent_successful |
|---|---|---|---|
| Normal | *null* | *null* | *null* |
| Standard | 1 | 0 | 100 |
| Emergency | *null* | *null* | *null* |

## Changes coming up

*What work is planned in the next 14 days?*

```sql
SELECT change_ref, title, change_type, status, risk_level, assigned_to_name, work_start_utc, work_end_utc
FROM reporting_changes
WHERE work_start_utc BETWEEN NOW() AND DATE_ADD(NOW(), INTERVAL 14 DAY)
  AND status_is_closed = 0 AND is_demo = 0
ORDER BY work_start_utc
```

💡 Times are UTC: convert them before printing a schedule for people in another time zone.

<sub>Sample result: no rows on the demo install.</sub>

---

# Problems

## Open problems with the most tickets

*Which open problems are causing the most tickets?*

```sql
SELECT problem_number, title, priority, status, is_known_error, linked_ticket_count
FROM reporting_problems
WHERE status_is_closed = 0 AND is_demo = 0
ORDER BY linked_ticket_count DESC, priority
LIMIT 20
```

<sub>Sample result (demo data):</sub>

| problem_number | title | priority | status | is_known_error | linked_ticket_count |
|---|---|---|---|---|---|
| PRB-00901 | Teams calls drop on the guest Wi-Fi | *null* | Known Error | 1 | 1 |
| PRB-00224 | Teams calls drop after a few minutes on the office network | High | Investigating | 0 | 0 |
| PRB-00225 | Intermittent network timeouts on VLAN 10 | High | Root Cause Identified | 0 | 0 |
| PRB-00226 | Outlook crashes when opening PDF attachments | Medium | Known Error | 1 | 0 |
| PRB-00228 | Blue screens on PCs in the accounts department | Medium | New | 0 | 0 |

## Known errors

*How many problems are known errors (cause or workaround known), and how many are still being investigated?*

```sql
SELECT CASE WHEN is_known_error = 1 THEN 'Known error' ELSE 'Under investigation' END AS state,
       COUNT(*) AS open_problems
FROM reporting_problems
WHERE status_is_closed = 0 AND is_demo = 0
GROUP BY state
```

<sub>Sample result (demo data):</sub>

| state | open_problems |
|---|---|
| Known error | 2 |
| Under investigation | 3 |

---

# Assets

## Assets by type and status

*What do we have, and in what state?*

```sql
SELECT COALESCE(asset_type, '(no type)') AS asset_type, COALESCE(status, '(no status)') AS status, COUNT(*) AS assets
FROM reporting_assets
WHERE is_demo = 0
GROUP BY asset_type, status
ORDER BY asset_type, assets DESC
```

<sub>Sample result (demo data):</sub>

| asset_type | status | assets |
|---|---|---|
| (no type) | (no status) | 6 |
| (no type) | Active | 2 |
| Desktop | Active | 2 |
| Hyper-V host (demo) | Active | 2 |
| Laptop | Active | 6 |
| Laptop | In Storage | 1 |
| ... | ... | ... |

## Warranties ending soon

*Which assets in use come out of warranty in the next 90 days?*

```sql
SELECT asset_tag, hostname, asset_type, model, location, warranty_expiry
FROM reporting_assets
WHERE warranty_expiry BETWEEN CURDATE() AND DATE_ADD(CURDATE(), INTERVAL 90 DAY)
  AND status_is_retired = 0 AND is_demo = 0
ORDER BY warranty_expiry
```

<sub>Sample result (demo data):</sub>

| asset_tag | hostname | asset_type | model | location | warranty_expiry |
|---|---|---|---|---|---|
| ZZPS-TAG-01 | ZZPS-LT-01R | Laptop | EliteBook 840 G10 | *null* | 2027-01-10 |
| ZZPY-TAG-01 | ZZPY-LT-01R | Laptop | EliteBook 840 G10 | *null* | 2027-01-10 |
| *null* | FE-LT-207 | Laptop - field engineers | Latitude 7330 Rugged | Leeds depot | 2027-01-31 |

## Not seen by inventory for 30 days

*Which assets in use have stopped reporting in?*

```sql
SELECT asset_tag, hostname, asset_type, location, last_seen_utc
FROM reporting_assets
WHERE last_seen_utc < DATE_SUB(NOW(), INTERVAL 30 DAY)
  AND status_is_retired = 0 AND is_demo = 0
ORDER BY last_seen_utc
```

💡 Only assets that inventory has seen at least once: one never scanned has no last_seen_utc and is not in this list.

<sub>Sample result (demo data):</sub>

| asset_tag | hostname | asset_type | location | last_seen_utc |
|---|---|---|---|---|
| *null* | LT-006 | Laptop | *null* | 2026-08-02 00:33:55 |
| *null* | LT-005 | Laptop | *null* | 2026-10-01 00:33:55 |
| *null* | DT-002 | Desktop | *null* | 2026-10-28 00:33:55 |
| *null* | LT-003 | Laptop | *null* | 2026-10-29 00:33:55 |
| *null* | MON-002 | Monitor | *null* | 2026-10-29 00:33:55 |
| *null* | LT-001 | Laptop | *null* | 2026-10-30 00:33:55 |
| ... | ... | ... | ... | ... |

## Spend by year and cost centre

*What did we spend on assets each year, by cost centre?*

```sql
SELECT YEAR(purchase_date) AS year,
       COALESCE(CONCAT(cost_centre_code, ' ', cost_centre_name), '(no cost centre)') AS cost_centre,
       COUNT(*) AS assets, SUM(purchase_cost) AS spend
FROM reporting_assets
WHERE purchase_date IS NOT NULL AND is_demo = 0
GROUP BY year, cost_centre
ORDER BY year DESC, spend DESC
```

💡 purchase_cost is as recorded on each asset, in your own currency; assets with no cost add nothing to the total but are counted.

<sub>Sample result (demo data):</sub>

| year | cost_centre | assets | spend |
|---|---|---|---|
| 2026 | (no cost centre) | 1 | 2310.00 |
| 2025 | FS100 Field Service | 2 | 3698.00 |
| 2025 | (no cost centre) | 2 | *null* |
| 2024 | (no cost centre) | 2 | *null* |
| 2023 | (no cost centre) | 2 | *null* |

---

Related: [Reporting on your data](Reporting-On-Your-Data) · [Data dictionary](Reporting-Data-Dictionary) · [Developer guide](Reporting-Views-Developer-Guide)
