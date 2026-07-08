# Tickets

**Folder**: `tickets/`
**Colour**: Blue `#0078d4`

The primary module — an Outlook-style three-panel ticket inbox with email integration, departments, teams, audit trails, AI reply cleanup, drag-and-drop triage, time recording, right-click quick actions, business-hours-aware SLAs, a customisable dashboard, and a staff rota.

<img width="600" height="350" alt="tickets_1" src="https://github.com/user-attachments/assets/33b173cf-333b-483c-9a37-c47e27dea035" />

> 📑 **[SLA Management](SLA-Management)** — business calendars, per-priority response and resolution targets, pause-the-clock statuses, breach notifications, and cron worker setup. Meaty enough to deserve its own wiki page.

## Interface

- **Left panel** — folder tree with a **By Department / By Analyst** toggle. Choose between grouping tickets by department + status (default) or by assigned analyst + status. The choice is persisted per-analyst via `user_preferences` so each analyst keeps their own view across sessions. The *Unassigned* folder is contextual: in Department view it lists tickets with no department; in Analyst view it lists tickets with no assignee — making it easy to see what needs picking up.
- **Middle panel** — ticket list, searchable
- **Right panel** — reading pane with the full email thread, internal notes, attachments, audit trail

## Core Features

- Create tickets (from email or manually), reply / forward emails, attachments, internal notes
- Audit trail of every change (assignee, status, priority, department, owner, etc.)
- Team-based filtering of departments
- Scheduling via `work_start_datetime` and a ticket calendar with month / week / day views (see [Calendar](#calendar) below)

## Drag-and-Drop Triage

Drag any ticket from the list onto a folder to update it:
- **Department view**: drop on a department folder to reassign; drop on a department + status subfolder to update both; drop on Unassigned to clear the department.
- **Analyst view**: drop on an analyst folder to assign that analyst as owner (sets both `assigned_analyst_id` and `owner_id` so the right-pane Owner field stays in sync); drop on analyst + status to update both; drop on Unassigned to clear the analyst.

Hovering a collapsed folder during a drag auto-expands it (Outlook-style spring-loaded folders) so any nested status is reachable.

You can also **drag a ticket onto the Trash folder** to soft-delete it (see [Trash](#trash) below).

## Trash

Deleting a ticket is no longer permanent. The reading-pane **Delete** button is now **"Move to trash"** — a soft-delete that sets `deleted_datetime` / `deleted_by` and removes nothing.

- **Trash folder** — pinned to the bottom of the inbox folder list with a count. It lists trashed tickets, each with per-row **↩ Restore** and **✕ Delete forever** buttons.
- **Hidden everywhere else** — trashed tickets are filtered out of the inbox list, all folder / department / analyst counts, search, the calendar, per-user ticket counts, dashboard widgets, and the System Topology / Orphaned-tickets screens (a `deleted_datetime IS NULL` filter was added to all of them). They appear **only** in the Trash folder.
- **In-pane banner** — opening a trashed ticket shows a **"This ticket is in the trash"** banner with Restore / Delete-forever and greys out the normal workflow actions until it's restored.
- **SLA cron** — the breach cron skips trashed tickets, so no notifications fire on a deleted ticket.

**Four ways to trash a ticket**:
- the reading-pane **Delete** (Move to trash) button
- **drag** a ticket onto the Trash folder
- **right-click** a ticket → *Move to trash*
- **right-click the Trash folder → Empty trash** — permanently purges all trashed tickets in the active company (confirm prompt + count toast)

Every trash and restore writes a `ticket_audit` entry. **Permanent deletion** (the old irreversible removal + attachment-file cleanup, behind *Delete forever* / *Empty trash*) only ever acts on a ticket that's already in the trash.

Endpoints: `delete_ticket.php` (now soft-deletes), `restore_ticket.php`, `permanently_delete_ticket.php`, `empty_trash.php`; `get_ticket_counts.php` returns `trash_count`. Schema adds `tickets.deleted_datetime` + `deleted_by`.

## Time Recording

Granular per-ticket time logging in the reading pane. Inline form (minutes + optional description) appends entries to a list showing who logged what and when, with a running total at the top. Each entry is soft-deletable but only by the analyst who logged it, so deleted rows stay in the audit history.

- **Backdating** — the right-click context menu's *Record time* modal includes a datetime picker, so you can log time you forgot earlier in the day
- **Storage** — plain integer minutes (no decimal-hour rounding pain); rendered as `45m` or `1h 30m` in the UI
- **Ownership** — your own entries are deletable from the inline list; other analysts' entries are read-only
- **Per-analyst timesheet view** — not in the UI yet, but the data is keyed by `analyst_id` and `entry_datetime` ready for one

Backed by the `ticket_time_entries` table.

## Calendar

`tickets/calendar.php` plots every ticket with a `work_start_datetime` as a coloured block at its scheduled time. Red = High priority, green = Low, blue = anything else. The header layout matches the standalone [Calendar](Calendar) module — `Today` button + chevron Prev / Next + title on the left, `Month / Week / Day` toggle on the right — and the **Prev** / **Next** buttons step by month, week or day depending on which view is active.

- **Month view** — the classic 6-row grid. Weekday header strip (Mon–Sun, light grey to match the standalone Calendar module), each day cell shows up to three ticket pills with their start time, plus a *+N more* link that drops you straight into the Day view for that date. Today is highlighted with a circular accent on the day number.
- **Week view** — Mon–Sun across the top over a 24-hour vertical timeline. The day-strip header is a blue band; today's column gets a slightly darker shade plus an inverted (white circle on blue) day number. Tickets render as 1-hour blocks positioned at their start hour (with minute offset). The weekday header stays fixed while the hour grid scrolls.
- **Day view** — single column for the chosen day with the same 24-hour timeline. Tickets render as larger blocks showing `ticket_number — subject` and start time.

The API endpoint (`api/tickets/get_scheduled_tickets.php`) accepts either the legacy `?year=...&month=...` form or, for week / day views, an explicit `?start=YYYY-MM-DD&end=YYYY-MM-DD` range. JS computes the right range per view and renders client-side.

Click any ticket block in any view to open a read-only detail modal with ticket number, subject, scheduled datetime, status, priority, requester, department, owner, plus an *Open in inbox* link to jump back to the full inbox view.

## Right-Click Context Menu

Right-click any ticket in the email list to open a fixed-position popover with quick actions. The popover operates on the right-clicked ticket *without* changing the current reading-pane selection — handy when you're reading ticket A but need to log time or link CMDB objects against ticket B without losing your place.

**Two actions for v1**:
- **Link CMDB object** — opens a search-as-you-type modal hitting `api/cmdb/search_objects.php`. Click to link, and a "Recently linked (this session)" footer log shows the running list of confirmations. Multi-link in one sitting without re-opening the modal.
- **Record time** — opens a modal with minutes + description + a datetime picker (defaults to "now"). Useful for backdating.

The popover also offers **Move to trash** (soft-delete the right-clicked ticket — see [Trash](#trash)). Right-clicking the **Trash folder** itself offers **Empty trash**.

The popover closes on outside-click, Escape, window blur, or scroll. If the affected ticket happens to be the one currently open in the reading pane, the relevant section there (CMDB objects or time entries) auto-refreshes when the modal closes.

## Pop-Out (Full-Screen) View

Icon button on the ticket subject row toggles a popout mode where the folder list and email list disappear and the reading pane fills the full width, with the ticket properties container floating as a 340px right-hand panel. Same `renderTicket()` markup — just a body class (`.ticket-popout`) toggled by JS, with the CSS doing the layout work via `display: none` on the side panes and `position: absolute` on the properties panel.

**Double-click** an email row to open it straight into popout mode without changing the persisted preference. The dedicated popout icon persists across reloads via localStorage tied to actual reading-pane state.

## AI Reply Cleanup

When typing a reply, click the **✨ Cleanup** button to have Claude rewrite the rough draft as a properly formatted email — adds a *Dear [Name],* greeting from the requester, fixes grammar, applies the configured tone, and signs off *Kind regards,*. The prompt is locked down so it won't invent technical details, fabricate apologies, or pad the content beyond what was written. Streams live into the editor; an Undo link appears for 30 seconds in case Claude butchers the rewrite.

Configured under **Tickets → Settings → Reply Cleanup** with its own Anthropic API key (separate from RFP AI / Knowledge AI) for granular billing visibility. Choose the model (Haiku 4.5 default, Sonnet 4.6, Opus 4.7) and tone (Friendly / Formal / Brief).

## Ask AI

Button in ticket detail view opens a slide-in chat panel that searches the [Knowledge](Knowledge) base for relevant articles using ticket context. Useful for *"have we seen this before?"* on a fresh incident.

## Tickets ↔ CMDB Linking

The reading pane has an **Affected CMDB Objects** section between the email thread and the notes — type to search across every CMDB object, click to link, X to unlink. Each linked object renders as a clickable info card showing class + parent context. See [CMDB](CMDB) for the reverse view (Activity panel on the CMDB object detail page).

## Ticket-to-Ticket Linking

Link tickets to each other as **Related**, **Duplicate of**, or **Parent/Child** — the same way tickets link to problems and changes. Right-click a ticket (or use the reading-pane **Link to ticket** button), pick a relationship, and search the target. The open ticket shows a **Linked tickets** strip grouped by relationship (Parent / Children / Duplicates / Related); each badge jumps to that ticket, with an ✕ to unlink.

- Directional links read correctly from both ends — a *Parent of TKT-x* on one ticket appears as *Child of TKT-y* on the other.
- **Cardinality:** a ticket has at most **one parent** (a parent can have many children) and can be a **duplicate of at most one** master; self-links and parent/child loops are rejected.
- **Informational (v1):** links display and are audited on both tickets, but change nothing automatically — behaviours (e.g. auto-closing a duplicate, cascading a parent close) are a future workflow-driven phase.
- **Multi-tenancy:** links are **same-company only** — the picker is scoped to the source ticket's company, and a cross-company link is rejected. Stored in a self-referential `ticket_links` table (`source_ticket_id`, `target_ticket_id`, `relation_type` ∈ related/duplicate/parent).

## Email Integration

- **Microsoft 365** (via Microsoft Graph API) and **Google Workspace** (via Gmail API)
- **OAuth 2.0** authentication — no plaintext mailbox passwords. Microsoft mailboxes support **two modes** — *delegated* (sign in as the mailbox) and *app-only* (client credentials, no sign-in) — plus safeguards that ensure you're reading the **right** inbox. See **[Mailbox Authentication](Mailbox-Authentication)** for when to use which, Azure setup, an OAuth scopes/permissions 101, and troubleshooting.
- **Mailbox whitelist** — per-mailbox domain and email-address whitelisting; non-whitelisted senders are rejected and logged
- **Email actions** — configurable per-mailbox: reject actions (delete / move to Deleted Items / mark as read) and import actions (delete / move to folder) with folder verification
- **Email templates** — automated responses triggered by ticket events (new ticket from email, assigned, closed) with merge codes: `[ticket_reference]`, `[requester_name]`, `[analyst_name]`, etc.

### Send-from mailbox on manual tickets

A ticket's send-from mailbox is resolved from its emails' `mailbox_id`. Emailed tickets get this for free, but a manually-raised ("on behalf of someone") ticket used to leave it NULL — so replying failed with *"Could not determine mailbox for this ticket."*

The **New Ticket** modal now has a **"Send replies from"** dropdown so a manual ticket is paired with a mailbox up front. `create_ticket.php` stamps the chosen `mailbox_id` on the initial email, so replies just work.

- The list (via `api/tickets/get_sendable_mailboxes.php`) is scoped to the company the ticket is being raised in — its **pinned** mailbox(es) **plus shared-intake** ones — and only those that are **active and signed-in** (so the choice can actually send).
- **Multi-tenant safe** — a read-only company label sits next to the field at N>1 so it's clear which company's mailboxes these are, and the server **rejects** a mailbox that doesn't belong to that company.
- **N=1 unaffected** — it simply lists all active, signed-in mailboxes.
- If there are no sendable mailboxes the ticket can still be created; it just can't email a reply yet.

### Reply modal

The reply / forward modal's **To** and **Cc** fields have browser autocomplete turned off (no saved-value dropdowns over them) and sit **side by side** on a single two-column row, matching the New Ticket modal's requester name / email row.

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

Each module has an interactive help guide at `tickets/help.php` — scroll-spy sidebar, sectioned content. 11 sections: Overview, The inbox, Working with tickets (including drag-and-drop triage, full-screen view, right-click menu with Status / Priority / Assign-to / Link-CMDB / Record-time submenus, time recording), Comments &amp; attachments, **AI tools** (Reply Cleanup ✨ + Ask AI 🤖), **CSAT surveys** (both trigger modes, the analytics page, attribution semantics), **User management** (Add / Edit / Delete on `tickets/users.php`), Dashboard, Calendar &amp; rota, Settings (with a prominent callout to the dedicated [SLA Management](SLA-Management) help page), Quick tips.

## Settings

**Tickets → Settings**:
- Departments
- Ticket types
- Ticket origins
- Statuses (with Pause-SLA flag per status — see [SLA Management](SLA-Management))
- Priorities (with response and resolution targets per priority — see [SLA Management](SLA-Management))
- Rota locations
- Mailboxes (M365 + Google) — OAuth tokens, whitelists, import/reject actions, folder verification
- Email templates
- Rota shifts
- General (department-default mapping)
- Reply Cleanup AI (key, model, tone)
- **CSAT** — survey mode (off / auto on close / manual only), delay, one-survey-per-ticket toggle, scale (stars or emojis) &mdash; see *Customer Satisfaction Surveys* below
- **SLA** — business calendars, per-priority targets, behaviour settings, breach notification rules, cron activity log (see [SLA Management](SLA-Management))

> **Analysts and teams are no longer here.** They're app-wide — analysts work across every module, and teams are used by tickets, tasks, contracts and the workflow engine — so they moved to **System → Analysts** and **System → Teams** (see [System](System)). Ticket **departments** stay under Tickets → Settings; the department↔team link is editable from both the Departments tab here and System → Teams.

## User Management

The `tickets/users.php` page lists every **end user** known to the system (people who raise tickets, not analysts) alongside their ticket history. Users land in the `users` table four reactive ways: portal self-registration, inbound email from a new sender, the mailbox poller, and the workflow engine creating one from a triggered ticket. That covers most cases, but analysts also need to be able to **pre-create** a user (a new starter who's about to need access, or a contractor) and **edit** or **delete** existing rows — which is what this surface adds.

**Add user** — *Add* button in the users-list header opens a modal with:
- Email (required, validated, must not collide with another user *or* an analyst account)
- Display name
- Preferred name
- Password (optional)

Leaving the password blank creates a **passwordless** account — exactly the same state inbound-ticket users start in. The user can then later claim the account by visiting `self-service/register.php` with that email and choosing their own password (the register endpoint detects the existing passwordless row and updates it rather than creating a duplicate). Setting the password from the analyst side is the shortcut path — useful when you want to hand a fresh login over to someone in person.

**Edit user** — *Edit* button on the user detail panel re-opens the same modal pre-filled. Saving without a password leaves the existing hash untouched; supplying one resets it.

**Delete user** — *Delete* button next to Edit. The API (`api/tickets/delete_user.php`) is **FK-safe**: it refuses to delete if the user is the requester on any tickets *or* has any rows in `users_assets`, returning a clear *"Cannot delete: this user is the requester on N ticket(s). Reassign or close those tickets first"* message. Audit history can't silently break, but it also means you can't tidy up a user account if they have ticket history — soft-delete is on the roadmap if that becomes painful.

The modal disables browser autocomplete on every field (including `autocomplete="new-password"` on the password input, which Chrome respects for create-account flows) so the analyst's own email / saved password isn't suggested into a form whose entire purpose is creating *someone else's* record.

## Customer Satisfaction Surveys (CSAT)

Email a 1&ndash;5 satisfaction survey to the requester when a ticket is resolved, capture the response on a no-login landing page, and track per-analyst trends. Off by default; the master switch lives under **Tickets &rarr; Settings &rarr; CSAT**.

### Settings

- **Send mode** — `off` (disabled), `auto on close` (survey is queued automatically when the ticket transitions into any closed status), or `manual only` (analyst clicks the ⭐ *Request feedback* button in the ticket toolbar when they want to ask).
- **Delay (minutes)** — `0`&ndash;`10080`. Wait this many minutes after close before sending. *v1 stores the value but always sends immediately; honouring the delay needs a worker, deferred to a follow-up.*
- **One survey per ticket** — default on; stops survey-spamming a flaky ticket that reopens and re-closes several times. The manual button always bypasses this guard.
- **Survey scale** — `stars` (5 outline stars with classic fill-on-hover trailing behaviour, click to lock) or `emojis` (5 greyscale faces 😡 🙁 😐 🙂 😀; hovered/selected one returns to full colour at 1.25&times; scale). Both modes store the same 1&ndash;5 number so dashboards and averages work identically.

### Email template

The survey email content comes from the existing **Email templates** machinery &mdash; create a template with event **CSAT survey** (a new option alongside *New ticket from email*, *Ticket assigned*, *Ticket closed*) and embed the new `[csat_link]` merge code wherever you want the rating URL. Standard merge codes (`[requester_name]`, `[ticket_reference]`, `[analyst_name]`, etc.) are available as usual.

The button in the ticket toolbar (and the auto-trigger in `assign_ticket.php`) refuse with a clear error if no active template exists &mdash; you can't silently produce dead survey links.

### Token & security

Each survey request creates a row in `ticket_csat_responses` with a per-response token (24 random bytes hex-encoded, 48 chars). The public landing page (`/csat.php?token=…`) looks the token up &mdash; an invalid or already-responded token shows a friendly generic error so token existence isn't leaked. Tokens are one-shot: once `responded_datetime` is set, the same URL refuses subsequent submissions. A per-install HMAC secret (`csat_token_secret` in `system_settings`, auto-generated on db_verify) is reserved for verification flows where the DB isn't queried.

### Triggers

- **Auto** — fires from `api/tickets/assign_ticket.php` in the same block that sends the `ticket_closed` template email, but only when the status transitions FROM not-closed TO closed and `csat_mode === 'auto'`. Pre-flight checks (template exists, mailbox reachable) run BEFORE the row is inserted, so failed sends don't leave orphan tokens.
- **Manual** — `api/tickets/request_csat.php` powers the ⭐ *Request feedback* button in the toolbar. Bypasses both the close-transition trigger and the one-per-ticket guard (an analyst clicking the button is a deliberate ask), but still respects `csat_mode = off` as the master switch.

### Public survey page

`/csat.php?token=…` — deliberately gorgeous, full-bleed gradient background, no analyst chrome. The rating *is* the UI: borderless, no surrounding box, no per-item labels.

- **Stars mode** — 5 outline SVG stars in a row. Hovering star #3 fills #1+#2+#3 in gold (classic fill-trail). Click locks the score in; the hover effect clears on the next move.
- **Emojis mode** — 5 faces 😡 🙁 😐 🙂 😀 in greyscale at 40% opacity. The hovered or active one returns to full colour at 1.25× scale (the fill-trail model doesn't make conceptual sense for distinct icons).
- **Live caption** under the rating updates on hover (*"3 / 5 — Neutral"*) and locks on click.
- **Submit** enables on first click; optional comment box underneath.
- **Thanks screen** on submit is branded and matches the survey page's gradient.
- **Error states** — invalid token, already-responded token, or expired template all render the same friendly *"link not valid"* page so token existence is never leaked.

### Analytics page

`tickets/csat/` &mdash; reachable from the ⭐ CSAT button in the Tickets nav. Shows:

- **KPI tiles**: average rating (out of 5), response count, response rate (responded ÷ sent)
- **Score distribution**: bar chart of 1&ndash;5 with percentages
- **Per-analyst leaderboard**: avg rating + response count, ordered by avg desc. Attribution survives ticket reassignment because `analyst_id` is denormalised onto the response row at survey-send time.
- **Recent responses**: 25 most-recent ratings with their free-text comments, linked back to the source ticket

Window selectable: 7 / 30 / 90 / 365 days.

v1 ships as a standalone page rather than a dashboard widget because the existing widget library models *"group X by Y"* which doesn't fit CSAT's average-of-ratings semantics cleanly. Widget-library integration is a follow-up.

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
| `ticket_email_templates` | Auto-response templates with merge codes — now includes the `csat_request` event for survey emails |
| `ticket_csat_responses` | One row per CSAT survey sent (token, sent / responded timestamps, 1–5 rating, free-text comment, denormalised `analyst_id`) |
| `ticket_audit` | Field-level change history |
| `ticket_notes` | Internal notes |
| `ticket_time_entries` | Granular time logs (analyst + minutes + datetime + notes) |
| `users` | End users (ticket requesters) — `tickets.user_id` FK; created reactively (portal, inbound email, workflow) or manually via `tickets/users.php` |
| `user_preferences` | Per-analyst settings (e.g. inbox grouping, popout mode) |

SLA-related tables (`sla_calendars`, `sla_calendar_hours`, `sla_calendar_holidays`, `sla_notification_rules`, `sla_notifications_sent`, `sla_cron_runs`) are documented separately on the [SLA Management](SLA-Management) page.
