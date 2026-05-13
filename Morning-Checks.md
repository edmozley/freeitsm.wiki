# Morning Checks

**Folder**: `morning-checks/`
**Colour**: Cyan `#00acc1`

Daily infrastructure health check recording with **R**ed / **A**mber / **G**reen status, 30-day trend charts, PDF export, and integrated ticket creation for amber and red rows.

## Workflow

1. **Define checks** in settings — one row per thing to check daily (e.g. *"Backup job — last night's full backup"*, *"VPN concentrator response time"*)
2. **Open today's checks** — each defined check appears with a RAG selector and a notes field
3. **Pick a status** — green / amber / red (or *not checked* if a check was skipped)
4. **Save** — records today's results, the trend chart updates immediately

## RAG Status

- 🟢 **Green** — healthy
- 🟡 **Amber** — degraded / warning
- 🔴 **Red** — failed / outage

## 30-Day Trend Charts

Each check has a horizontal bar chart of its last 30 days. Each bar is colour-coded by status. **Click any bar to jump to that day's checks** for a quick *"when did this start going amber?"* lookup.

## Raise Ticket from a Check

Amber and red rows show a **+ Raise ticket** button that opens a modal pre-filled with the check name, status, date, and notes. The analyst picks priority, assignee, department, and ticket type — a [ticket](Tickets) is created with the current analyst as the requester. Closes the gap between *"noticed something was off"* and *"started work on it"*.

## PDF Export

Export the day's checks (or a date range) to a PDF with:
- Selectable text (not a screenshot)
- Company logo
- Coloured status values
- Notes

Used for compliance evidence — audit trails of routine checks performed.

## Settings

Tabbed layout with:
- **Check definitions** — name, description, display order, active flag
- **Modal popups** for add/edit
- **Drag-and-drop reordering**

## Help

Interactive guide at `morning-checks/help.php` covering daily checks, status types, trend chart, PDF export, settings configuration.

## Watchtower Integration

The Watchtower attention card shows today's completion status, and counts of failed (red) and warning (amber) checks. Click through to today's checks page.

## Key Tables

| Table | Purpose |
|-------|---------|
| `morning_check_definitions` | Defined checks (name, description, display order, active flag) |
| `morning_check_results` | Daily results (check_definition_id, check_date, status, notes, recorded_by_analyst_id) |
