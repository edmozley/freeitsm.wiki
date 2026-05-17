# Tickets

**Folder**: `tickets/`
**Colour**: Blue `#0078d4`

The primary module — an Outlook-style three-panel ticket inbox with email integration, departments, teams, audit trails, AI reply cleanup, drag-and-drop triage, a customisable dashboard, and a staff rota.

<img width="600" height="350" alt="tickets_1" src="https://github.com/user-attachments/assets/33b173cf-333b-483c-9a37-c47e27dea035" />

## Interface

- **Left panel** — folder tree with a **By Department / By Analyst** toggle. Choose between grouping tickets by department + status (default) or by assigned analyst + status. The choice is persisted per-analyst via `user_preferences` so each analyst keeps their own view across sessions. The *Unassigned* folder is contextual: in Department view it lists tickets with no department; in Analyst view it lists tickets with no assignee — making it easy to see what needs picking up.
- **Middle panel** — ticket list, searchable
- **Right panel** — reading pane with the full email thread, internal notes, attachments, audit trail

## Core Features

- Create tickets (from email or manually), reply / forward emails, attachments, internal notes
- Audit trail of every change (assignee, status, priority, department, owner, etc.)
- Team-based filtering of departments
- Scheduling via `work_start_datetime` and a ticket calendar view

## Drag-and-Drop Triage

Drag any ticket from the list onto a folder to update it:
- **Department view**: drop on a department folder to reassign; drop on a department + status subfolder to update both; drop on Unassigned to clear the department.
- **Analyst view**: drop on an analyst folder to assign that analyst as owner (sets both `assigned_analyst_id` and `owner_id` so the right-pane Owner field stays in sync); drop on analyst + status to update both; drop on Unassigned to clear the analyst.

Hovering a collapsed folder during a drag auto-expands it (Outlook-style spring-loaded folders) so any nested status is reachable.

## AI Reply Cleanup

When typing a reply, click the **✨ Cleanup** button to have Claude rewrite the rough draft as a properly formatted email — adds a *Dear [Name],* greeting from the requester, fixes grammar, applies the configured tone, and signs off *Kind regards,*. The prompt is locked down so it won't invent technical details, fabricate apologies, or pad the content beyond what was written. Streams live into the editor; an Undo link appears for 30 seconds in case Claude butchers the rewrite.

Configured under **Tickets → Settings → Reply Cleanup** with its own Anthropic API key (separate from RFP AI / Knowledge AI) for granular billing visibility. Choose the model (Haiku 4.5 default, Sonnet 4.6, Opus 4.7) and tone (Friendly / Formal / Brief).

## Ask AI

Button in ticket detail view opens a slide-in chat panel that searches the [Knowledge](Knowledge) base for relevant articles using ticket context. Useful for *"have we seen this before?"* on a fresh incident.

## Tickets ↔ CMDB Linking

The reading pane has an **Affected CMDB Objects** section between the email thread and the notes — type to search across every CMDB object, click to link, X to unlink. Each linked object renders as a clickable info card showing class + parent context. See [CMDB](CMDB) for the reverse view (Activity panel on the CMDB object detail page).

## Email Integration

- **Microsoft 365** (via Microsoft Graph API) and **Google Workspace** (via Gmail API)
- **OAuth 2.0** authentication — no plaintext mailbox passwords
- **Mailbox whitelist** — per-mailbox domain and email-address whitelisting; non-whitelisted senders are rejected and logged
- **Email actions** — configurable per-mailbox: reject actions (delete / move to Deleted Items / mark as read) and import actions (delete / move to folder) with folder verification
- **Email templates** — automated responses triggered by ticket events (new ticket from email, assigned, closed) with merge codes: `[ticket_reference]`, `[requester_name]`, `[analyst_name]`, etc.

## Dashboard

Per-analyst customisable dashboard with Chart.js widgets.

- Widget library with 15 pre-built charts (bar, pie, doughnut, line) covering status, priority, department, type, analyst, origin, first-time-fix, time-series
- **Time-series widgets** with configurable grouping: day, month, or year
- **Multi-series**: stacked bar charts broken down by status or priority; created-vs-closed comparison line charts
- **Date range filter**: last 7/30 days, this month, last 3/6/12 months, this year, all time
- **Department filter**: scope any widget to specific departments
- Each analyst picks widgets for their own dashboard
- Inline editing: cog icon on each widget opens a modal to edit properties without leaving the dashboard
- Drag-and-drop reordering

## Staff Rota

Weekly grid showing analyst shift patterns, WFH/office location, and on-call status. Per-day entry management, configurable shift definitions, and a Sunday/Monday week-start toggle.

## Help

Each module has an interactive help guide at `tickets/help.php` — scroll-spy sidebar, sectioned content covering inbox navigation, ticket lifecycle, comments and attachments, dashboard widgets, calendar, rota, and settings.

## Settings

**Tickets → Settings**:
- Departments
- Ticket types
- Ticket origins
- Mailboxes (M365 + Google) — OAuth tokens, whitelists, import/reject actions, folder verification
- Email templates
- Analysts
- Teams
- Rota shift definitions
- Reply Cleanup AI (key, model, tone)

## Activity Log

Searchable, paginated log of imported and rejected emails per mailbox with clickable processing log details. Stored in `mailbox_activity_log`.

## Key Tables

| Table | Purpose |
|-------|---------|
| `tickets` | Core ticket record (`ticket_number` YYYYMMDD-XXXX format) |
| `emails` | Email messages linked to tickets (incoming/outgoing/manual) |
| `target_mailboxes` | Configured mailboxes with OAuth credentials |
| `mailbox_email_whitelist` | Per-mailbox sender whitelist |
| `mailbox_activity_log` | Audit of imports and rejections |
| `ticket_email_templates` | Auto-response templates with merge codes |
| `ticket_audit` | Field-level change history |
| `ticket_notes` | Internal notes |
| `user_preferences` | Per-analyst settings (e.g. inbox grouping) |
