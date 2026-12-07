# Calendar - Developer Guide

How the shared team Calendar is built underneath. User side: [Calendar](Calendar). This page starts with the AI read added in MCP expansion Wave 2 and will grow as the module does.

---

## 📁 The files

| File | Role |
|---|---|
| `calendar/index.php`, `assets/js/itsm_calendar.js` | The page: month, week and day views, the event dialog |
| `calendar/table/`, `assets/js/calendar-table.js` | The table view |
| `includes/services/calendar.php` | `CalendarService` - save/delete events and categories, and (Wave 2) `eventsFor()` |
| `api/calendar/*.php` | The page's endpoints (`get_events.php`, `save_event.php`, ...) |
| `api/v1/resources/calendar.php` | The REST API - [REST API: Calendar](REST-API-Calendar) |
| `api/calendar/feed.php` | The subscription feed |
| Tables | `calendar_events`, `calendar_categories` (no company column: the calendar is install-wide; `contract_id` links an event to a contract) |

## 🕒 How times are stored

The calendar stores **naive** datetimes - exactly what the browser entered, not UTC (see the header of `includes/services/calendar.php`). An **all-day** event is saved as `start 00:00:00` to `end 23:59:59` of its last day (`saveEvent()` in `itsm_calendar.js`); an all-day event with **no** end is one day. The page puts an event on every date from its start date to its end date, inclusive:

```js
const eventStart = event.start_datetime.slice(0, 10);
const eventEnd = event.end_datetime ? event.end_datetime.slice(0, 10) : eventStart;
return dateStr >= eventStart && dateStr <= eventEnd;
```

Anything that asks "what is on today" must use the same rule - Watchtower's Calendar card counted a one-off all-day event from March as today every day after it until it did (fixed in 6.1.0; `TRAP:` comment in `includes/watchtower_queries.php`).

## 🤖 AI reads - `whats_on` *(after 6.1.0, MCP expansion Wave 2)*

The AI tool `whats_on` (MCP keys and Talk) reads `CalendarService::eventsFor($conn, $reader, $from, $days)`: events on the days `[$from, $from + $days)` (1-31), soonest first, by the page's rule:

```sql
WHERE e.start_datetime < ?                                         -- before the period ends
  AND ((e.all_day = 1 AND DATE(COALESCE(e.end_datetime, e.start_datetime)) >= ?)
    OR (e.all_day = 0 AND COALESCE(e.end_datetime, e.start_datetime) >= ?))
  AND (e.contract_id IS NULL OR EXISTS (SELECT 1 FROM contracts k WHERE k.id = e.contract_id$kSql))
```

The calendar is install-wide, with **one exception**: an event linked to a contract the reader may not see is left out. Its title usually names the contract (a renewal reminder), and [contract visibility](Customer-Contracts-Developer-Guide) says every contract read applies the owning-company rule; `$kSql` is `ContractsService::readerScopeSql()` for the reader `['analyst_id', 'company_scope']` - the analyst's companies, narrowed by the key's.

The tool takes `when` = `today` (default), `tomorrow` or `week` (today and the next six days), and lists the events day by day - a multi-day event on each of its days, with "all day", the times, or "continues". The design page also said "leave": FreeITSM has no leave records, so there is none to read; who is on call is the separate `on_call` tool (the rota).

Tests: [`tests/mcp-calendar-tools.php`](Developer-Tests-Integrations#testsmcp-calendar-toolsphp).

## Related pages

- [Calendar](Calendar) · [REST API: Calendar](REST-API-Calendar) · [Mobile: Calendar](Mobile-Friendly-Calendar)
- [Scheduled work in your own calendar - Developer Guide](Ticket-Calendar-Sync-Developer-Guide) (a different thing: tickets pushed to each analyst's own calendar)
- [MCP server](MCP-Server) · [MCP expansion - design](MCP-Expansion-Design)
