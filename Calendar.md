# Calendar

**Folder**: `calendar/`
**Colour**: Orange `#ef6c00`

Event calendar with configurable categories — distinct from the [Change Management](Change-Management) calendar and the [Tickets](Tickets) scheduling calendar (which is filtered to ticket work-start dates).

> 📅 The **Tickets** scheduling calendar can also sync out to an analyst's own mailbox calendar — see [Scheduled work in your own calendar](Ticket-Calendar-Sync). That is a separate mechanism from this module; the two do not share a calendar.

The **Table** view supports [saved views](Saved-Table-Views): save the columns, sort and filters under a name, share it with a team or everyone, and set one as the view the table opens with.

## Views

- **Month** view with full grid
- **Week** view with hourly time slots
- **Day** view for detailed scheduling

## Drag-and-Drop

In month view, drag events between days to reschedule. Updates the database immediately; no save button.

## Categories

Each category has:
- A display name
- A colour (used on the calendar and in filter dots)
- Active/inactive flag

Events are filtered by category via toggleable colour swatches at the top of the calendar.

## Adjacent-Month Context

Events from adjacent months are visible in the leading/trailing day cells of the current month view — so you don't lose context of *what's next* when scanning a month grid.

## Subscribe on Your Phone (ICS Feed)

The sidebar offers a read-only iCalendar (`.ics`) subscription feed (`api/calendar/feed.php`) — scan the QR code or copy the link to add the team calendar to Apple Calendar, Google Calendar or Outlook, where it stays up to date automatically.

- Authenticated by a **per-analyst capability token**, revocable via *"Reset link"*
- The subscribing device must be able to reach the server URL

## Table View (`calendar/table/`)

Full-screen Excel-style grid of every event with **inline cell editing** (title, category, start/end, all-day, location), column show/hide + drag-reorder (persisted per analyst), click-to-sort, search, per-column tickbox filters, and CSV export — the same table experience as the [Assets](Assets) and Tasks modules.

## Contracts Integration

From any contract's [view page](Contracts), a *Calendar* button opens an inline modal pre-filled with sensible defaults (title from contract number + title, start date from end date or notice date) and the new event is linked back to the contract via `contract_id`. The contract view shows **Related Calendar Events** in a section below the contract details.

## Help

Interactive guide at `calendar/help.php` covering calendar views, event creation, categories, settings configuration, and scheduling tips for IT teams.

## Key Tables

| Table | Purpose |
|-------|---------|
| `calendar_events` | Core event record (start/end datetimes, all-day flag, location, description, category_id, optional contract_id) |
| `calendar_categories` | Category definitions (name, colour, is_active) |

## On a phone

The Calendar is one of the three modules built to work properly on a phone. The month grid shows a coloured dot per event and tapping a day slides up that day's agenda; the week view scrolls sideways inside its own box; the filters and the *Add to your phone* panel move into a sheet. Nothing changes on the desktop. See **[Mobile: Calendar](Mobile-Friendly-Calendar)**.
