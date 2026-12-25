# 📖 Reporting data dictionary

Every **reporting view** and every column in it. These are the tables to report from in Excel, Power BI or any SQL tool - start at **[Reporting on your data](Reporting-On-Your-Data)** for how to connect, and see **[Reporting queries](Reporting-Queries)** for worked examples.

> [!NOTE]
> This page is written from the code (`includes/reporting_views.php`) by `scripts/gen_reporting_docs.php` - edit the code, not this page. A column here is a promise: it is only ever added to, never renamed or removed, so reports built on it keep working after an upgrade.

**Rules that hold in every view**

- 🕒 **Every time is UTC** - the column names end in `_utc`. Convert to your own time zone before grouping by day or month.
- 🏢 **`company_id` is never empty** - records with no company belong to the Default company.
- ✅ **Closed means `status_is_closed = 1`**, never a status name: a status called *Resolved* may not be a closed one.
- 🧪 **`is_demo = 1`** marks demo data from System -> Demo data - leave it out of real reports.
- 🔒 **No message bodies, notes or descriptions**, and a confidential ticket's subject is empty.

**Views:** [`reporting_tickets`](#reporting_tickets) · [`reporting_changes`](#reporting_changes) · [`reporting_problems`](#reporting_problems) · [`reporting_assets`](#reporting_assets)

---

## reporting_tickets

Every ticket that is not in the trash: what it is, who raised it, who owns it, where it is now and when it opened and closed. **One row = one ticket.**

| Column | Meaning |
|---|---|
| `ticket_id` | The ticket's id (the number in its web address). |
| `ticket_number` | The ticket number people see, e.g. SD-2026-0042. |
| `subject` | The subject line. NULL for a confidential ticket - see is_confidential. |
| `company_id` | The company it belongs to. Never NULL: tickets with no company belong to the Default company. |
| `company_name` | That company's name. |
| `status` | The status name now, e.g. Open, In Progress, Resolved, Closed. |
| `status_is_closed` | 1 when the status counts as closed. Count closed tickets with this (or closed_utc), never by the status name: a status called "Resolved" may not be a closed one. |
| `status_pauses_sla` | 1 when the status pauses the SLA clock (waiting on the requester or a supplier). |
| `priority` | The priority name. |
| `department` | The department name. |
| `ticket_type` | The ticket type (Incident, Service request ...). |
| `category` | The category name. |
| `parent_category` | The category's parent, when categories are nested. |
| `closure_category` | The category chosen when it was closed, if your install asks for one. |
| `resolution_code` | The resolution code chosen when it was closed, if your install asks for one. |
| `origin` | How it came in: Email, Portal, Phone, Web chat ... |
| `team` | The team it is assigned to. |
| `owner_id` | The analyst who owns it (the "Owner" on the ticket). Use this one: the older assigned-analyst column in the tickets table can be out of date. |
| `owner_name` | That analyst's name. |
| `requester_id` | The person who raised it (a portal user / requester). |
| `requester_name` | Their name, or their email address when no name is recorded. |
| `requester_email` | Their email address. |
| `location` | The location set on the ticket, if any. |
| `created_utc` | When it was opened, in UTC. Convert to your own time zone before grouping by day. |
| `closed_utc` | When it was last closed, in UTC. NULL while it is open. |
| `minutes_to_close` | Clock minutes from opened to closed. Not business hours and not SLA time (pauses are not taken off) - for SLA results use the Report Packs SLA compliance block. |
| `first_time_fix` | 1 when it was marked as fixed first time, 0 when not, NULL when not answered. |
| `is_confidential` | 1 for a confidential ticket (kept from the requester's managers). Its subject is NULL here. |
| `merged_into_ticket_id` | The ticket it was merged into, or NULL. Leave these out to count each request once. |
| `is_demo` | 1 for demo data loaded by System -> Demo data. Leave these out of real reports. |

---

## reporting_changes

Every change: its type, status and risk, who asked for it and who is doing it, and when it is planned. **One row = one change.**

| Column | Meaning |
|---|---|
| `change_id` | The change's id. |
| `change_ref` | The reference people see, e.g. CHG-0042. |
| `title` | The title. |
| `company_id` | The company it belongs to (never NULL - see reporting_tickets). |
| `company_name` | That company's name. |
| `change_type` | Standard, Normal, Emergency ... (your own types). |
| `status` | The status name now. |
| `status_stage` | The stage that status belongs to (your statuses each sit in a stage). |
| `status_is_closed` | 1 when the status counts as closed (finished, cancelled, rejected ...). |
| `priority` | The priority name. |
| `impact` | The impact name. |
| `category` | The category name (or the older free-text category, for changes made before categories were a list). |
| `risk_level` | The risk level worked out from its risk policy, e.g. Low, Medium, High. |
| `risk_score` | The risk score (likelihood x impact). |
| `cab_required` | 1 when it needs the change advisory board. |
| `requester_id` | The analyst who requested it. |
| `requester_name` | Their name. |
| `assigned_to_id` | The analyst doing it. |
| `assigned_to_name` | Their name. |
| `approved_utc` | When it was approved, in UTC, or NULL. |
| `work_start_utc` | Planned start of the work, in UTC. |
| `work_end_utc` | Planned end of the work, in UTC. |
| `outage_start_utc` | Planned start of any outage, in UTC. |
| `outage_end_utc` | Planned end of any outage, in UTC. |
| `pir_was_successful` | From the post-implementation review: 1 successful, 0 not, NULL not reviewed. |
| `created_utc` | When it was raised, in UTC. |
| `modified_utc` | When it was last changed, in UTC. |
| `is_demo` | 1 for demo data. |

---

## reporting_problems

Every problem: its status and priority, whether it is a known error, who owns it, and how many tickets are linked to it. **One row = one problem.**

| Column | Meaning |
|---|---|
| `problem_id` | The problem's id. |
| `problem_number` | The number people see, e.g. PRB-0007. |
| `title` | The title. |
| `company_id` | The company it belongs to (never NULL - see reporting_tickets). |
| `company_name` | That company's name. |
| `status` | The status name now. |
| `status_is_closed` | 1 when the status counts as closed. |
| `priority` | The priority name. |
| `is_known_error` | 1 when it is recorded as a known error (a root cause or workaround is known). |
| `owner_id` | The analyst who owns it. |
| `owner_name` | Their name. |
| `linked_ticket_count` | How many tickets are linked to it. |
| `created_utc` | When it was raised, in UTC. |
| `closed_utc` | When it was closed, in UTC, or NULL. |
| `is_demo` | 1 for demo data. |

---

## reporting_assets

Every asset: what it is, where it is, its status, what it cost and when its warranty ends. **One row = one asset.**

| Column | Meaning |
|---|---|
| `asset_id` | The asset's id. |
| `asset_tag` | Its asset tag, if it has one. |
| `hostname` | Its name on the network. |
| `manufacturer` | The manufacturer. |
| `model` | The model. |
| `serial_number` | The serial number (service tag). |
| `operating_system` | The operating system reported by inventory. |
| `company_id` | The company it belongs to (never NULL - see reporting_tickets). |
| `company_name` | That company's name. |
| `asset_type` | Its type (Laptop, Server, Phone ...). |
| `status` | Its status now. |
| `status_is_retired` | 1 when the status counts as retired. |
| `location` | Its location. |
| `supplier` | The supplier it was bought from. |
| `cost_centre_code` | The cost centre it is charged to: its code ... |
| `cost_centre_name` | ... and its name. |
| `purchase_date` | When it was bought. |
| `purchase_cost` | What it cost. |
| `warranty_expiry` | When its warranty ends. |
| `lease_expiry` | When its lease ends, if leased. |
| `assigned_people` | How many people it is assigned to now. |
| `first_seen_utc` | When inventory first saw it, in UTC. |
| `last_seen_utc` | When inventory last saw it, in UTC. |
| `retired_utc` | When it was retired, in UTC, or NULL. |
| `is_demo` | 1 for demo data. |

---

Related: [Reporting on your data](Reporting-On-Your-Data) · [Reporting queries](Reporting-Queries) · [Developer guide](Reporting-Views-Developer-Guide)
