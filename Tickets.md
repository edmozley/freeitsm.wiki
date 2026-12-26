# Tickets

**Folder**: `tickets/`
**Colour**: Blue `#0078d4`

The primary module — an Outlook-style three-panel ticket inbox with email integration, departments, teams, audit trails, AI reply cleanup, drag-and-drop triage, time recording, right-click quick actions, business-hours-aware SLAs, a customisable dashboard, and a staff rota.

<img width="600" height="350" alt="tickets_1" src="https://github.com/user-attachments/assets/33b173cf-333b-483c-9a37-c47e27dea035" />

> 📑 **[SLA Management](SLA-Management)** — business calendars, per-priority response and resolution targets, pause-the-clock statuses, breach notifications, and cron worker setup. Meaty enough to deserve its own wiki page. The full engine design is also written up in `docs/sla.md` in the repo.

## Interface

- **Left panel** — folder tree with a **By Department / By Analyst** toggle (and **By Team** once the install has teams). Choose between grouping tickets by department + status (default) or by assigned analyst + status. The choice is persisted per-analyst via `user_preferences` so each analyst keeps their own view across sessions. The *Unassigned* folder is contextual: in Department view it lists tickets with no department; in Analyst view it lists tickets with no assignee — making it easy to see what needs picking up.
  - **Opening on your own tickets** *(after 5.19.0, [discussion #487](https://github.com/edmozley/freeitsm/discussions/487))* - **Preferences → Ticket list → Open Tickets on**: *All tickets* (the default), *My tickets* (assigned to you, however the folders are grouped) or *Unassigned*. A link to a ticket or a status still goes straight there. To see only your own tickets in every folder, the **Mine** view filter does that and is remembered too.
  - **Folding it away** *(5.4.0, [discussion #292](https://github.com/edmozley/freeitsm/discussions/292))* — press **[** (when not typing) or the **«** at the top of the panel to fold it into a thin strip, and **[** or the strip to bring it back. To have it folded every time, pick **Click to open** or **Show on hover** for *Tickets - folders* in **Preferences → Display → Left panels** (stored as `tickets_sidebar_mode`). Folded, the folders open over the list - nothing reflows - and close when you pick one, press Esc or click elsewhere. Desktop only; phones keep their sliding panes. Code: `assets/js/ticket-folders-pane.js`, `ticketFoldersMode()` in `includes/ticket_list.php`.
  - **On a narrow window** *(5.8.0, [#413](Issue-413-Reading-Pane-Too-Narrow-On-Tablets))* — from 769 to 1100px wide (a tablet, a small laptop), *Always visible* folders start as the strip and the ticket list narrows from 400px to 300px, so the reading pane has room; a wider window brings them back. `[` still switches them for the visit.
- **Middle panel** — ticket list, searchable — or, if you choose, the **[ticket table](Ticket-Table)**
- **Right panel** — reading pane with the full email thread, internal notes, attachments, audit trail — or, where it is switched on, the **[workspace](Ticket-Workspace)**

> **The people in the header are links** *(5.7.0, [#397](https://github.com/edmozley/freeitsm/issues/397), asked by @pappas81)*. **From**, **Requester**, and every address in **To** and **CC** open that person on **Tickets → Users** in a new tab, so the inbox keeps its place - by id for the requester, otherwise by address (`users.php?email=` searches for it and opens the match; if nobody has that address, the search stays filled in to show it). Quiet dotted underline until you hover.

> **Reading pane on a desktop.** The header above the thread never scrolls, so it is kept dense: the subject, then **From / To / Date on one line**, then **Links and the AI summary side by side**, then one row of actions - **Checklist, Add note, Reply, Forward, Schedule, Ask AI, Read it** - with **Audit, Write up, Feedback and Delete under ⋯ More**. **Scroll down the thread and the header shrinks to the subject alone**; scroll back to the top and it all returns. The change is animated - From / To / Date and the Links and AI summary bar fold away and fade over about a fifth of a second (`interpolate-size` in `reading-pane.css`; a plain fade in browsers without it; none at all with reduced motion) - and a thread too short to stay scrollable once folded never folds, so it cannot flicker. **The Links bar stays one line:** long names shorten with "…" (hover for the full name), **Link to…** always stays on the right, and when there are more links than fit, the last ones fold into a **+3**-style chip - click it to see them all, **Less** to fold them back. It re-fits as you resize the window or drag the columns. The checklist box appears only when a checklist is attached or suggested - the Checklist button attaches one. The styling is `assets/css/reading-pane.css`, desktop-only; the phone keeps its own layout.

## The ticket workspace

A ticket laid out for working rather than reading: its properties in a column, and its conversation, work, links, time and SLA, and history on tabs - with **linked tasks opening their own editor inside the ticket**. Off until an administrator chooses **Tickets → Settings → General → Ticket workspace** (*Only tickets turned into a workspace* or *Every ticket*); in the first, **More → Make workspace** turns one ticket into a workspace for everyone working it. Each analyst can still turn it off for themselves. Contributed by @Dr4inder.

**See the dedicated [Ticket workspace](Ticket-Workspace) page** - plus the [Developer Guide](Ticket-Workspace-Developer-Guide).

## The ticket table

The ticket list as a table: choose **Table** instead of **Messages** in the bar at the top of Tickets. Pick columns, filter and sort over the whole queue, move through it 25, 50 or 100 at a time, and save the layout as a view. Every action - click, multi-select, right-click, drag to a folder - works as in the message list. Optional **Requester** and **Requester email** columns show who each ticket is for ([#292](https://github.com/edmozley/freeitsm/issues/292)). Its **CSV export** of the whole matching list is limited by **Tickets → Settings → General → Who can export the ticket list** (administrators only by default). Contributed by @Dr4inder.

**See the dedicated [Ticket table](Ticket-Table) page** - plus the [Developer Guide](Ticket-Table-Developer-Guide).

## Core Features

- Create tickets (from email or manually), reply / forward emails, attachments, internal notes
- **Attach a file from Files to an email** *(5.8.0, GH #397)* - in the Reply or Forward window, **From Files** beside "Drag files here or browse" opens a window like a file dialog onto [Files](Files); pick a file and **Attach** sends a copy with the email. Any file in a folder you can download from - see [Attach from Files](Attach-From-Files-Developer-Guide#️-in-the-reply-box-from-files-gh-397-580).
- **Pictures and PDFs open in a window over the ticket** - attached to a note, or to an email (from the **Attachments** list, a thumbnail or a row). Drag the window, resize it from any edge - the picture or PDF refits as you do - maximise it, zoom, download, and close it with × or Escape. Several can be open side by side. It is the same window as the [Files](Files) viewer; on a phone it opens full screen with a Back button. A PDF shows page by page with page numbers and zoom. Other files still download or open in a new tab as before, and Ctrl-click on a note's file opens a new tab.
- Audit trail of every change (assignee, status, priority, department, owner, etc.)
- **Correct or remove a note or reply** *(after 7.9.0, [#626](https://github.com/edmozley/freeitsm/issues/626))* - Edit and Delete under a note and on a message sent from the ticket, for the people a role allows (their own, or anyone's). An edited entry says who edited it; a deleted one leaves only who removed it and when. See [Ticket notes](Ticket-Notes#correcting-or-removing-a-note-or-reply-after-790-626).
- Team-based filtering of departments
- **Who appears in the folders and assign lists (3.7.0 and 3.13.0, [#176](https://github.com/edmozley/freeitsm/issues/176)).** On an install with several companies, the Analyst folders list only people who can work in the company being viewed, and the Owner dropdown, the right-click *Assign* submenu and the bulk *Assign* menu offer only people who can work in the ticket's company (for several tickets at once, in all of them) - the current owner always stays in the list. **Tickets → Settings → General → Team folders** chooses whether analysts see *Every team* (the default) or *Only the teams they belong to*; a team holding tickets they can already see still shows, so the folders add up, and administrators always see every team. Both only change what is listed - nobody loses sight of a ticket.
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

> 📅 **[Scheduled work in your own calendar](Ticket-Calendar-Sync)** — getting these into the calendar an analyst actually uses. A subscription link that works with any calendar app, or real appointments written into an Exchange mailbox over Graph, with changes coming back the other way. Setup, the choices involved, and the [Developer Guide](Ticket-Calendar-Sync-Developer-Guide).

- **Month view** — the classic 6-row grid. Weekday header strip (Mon–Sun, light grey to match the standalone Calendar module), each day cell shows up to three ticket pills with their start time, plus a *+N more* link that drops you straight into the Day view for that date. Today is highlighted with a circular accent on the day number.
- **Week view** — Mon–Sun across the top over a 24-hour vertical timeline. The day-strip header is a blue band; today's column gets a slightly darker shade plus an inverted (white circle on blue) day number. Tickets render as 1-hour blocks positioned at their start hour (with minute offset). The weekday header stays fixed while the hour grid scrolls.
- **Day view** — single column for the chosen day with the same 24-hour timeline. Tickets render as larger blocks showing `ticket_number — subject` and start time.

The API endpoint (`api/tickets/get_scheduled_tickets.php`) accepts either the legacy `?year=...&month=...` form or, for week / day views, an explicit `?start=YYYY-MM-DD&end=YYYY-MM-DD` range. JS computes the right range per view and renders client-side.

Click any ticket block in any view to open a read-only detail modal with ticket number, subject, scheduled datetime, status, priority, requester, department, owner, plus an *Open in inbox* link to jump back to the full inbox view.

## Right-Click Context Menu

Right-click any ticket in the list to open a popover at the cursor. It has grown into the main way to work a queue without opening tickets one at a time — most of what you can do to a ticket, you can do from here.

**On a phone** *(2.10.0)* there is no right button, so **press and hold a ticket for half a second**. The same menu opens as a full-screen panel with big, thumb-sized rows. A row with more options behind it — *Set status*, *Set priority*, *Assign to*, *Snooze* and the rest — slides the menu off to the left and its options in from the right, with **Back** to return and **✕** to close. A finger that moves while held is scrolling the list, so the menu does not open; and the press never also opens the ticket underneath. How it is built: [Mobile: Tickets § The right-click menu on a phone](Mobile-Friendly-Tickets#the-right-click-menu-on-a-phone-2100).

The popover acts on the right-clicked ticket *without* changing what's open in the reading pane — handy when you're reading ticket A but need to log time against ticket B without losing your place. Its header shows which ticket (or how many) it is about to act on.

### What's on it

**Triage — set a field without opening the ticket.** Each opens a flyout, rebuilt every time the menu opens so newly-added entries appear without a refresh, with a ✓ against the current value when you right-clicked the ticket that's open in the reading pane:

- **Set status** · **Set priority** · **Set department** · **Set type**
- **Assign to** — picking an analyst sets the assignee *and* the owner, so the Owner field can't drift out of step (the ticket service applies that pairing, so it holds however the assignee was changed — including a drag onto an analyst folder)
- **Move to company** — multi-company installs only; hidden entirely at N=1

Every flyout except **Set status** opens with a *(no priority)* / *(no department)* / *(no type)* / *(unassigned)* row that clears the field — status is the exception, because a ticket always has one.

**Linking** — **Link CMDB object**, **Link to problem**, **Link to change**, **Link to ticket**, **Link to task**. Each opens a search-as-you-type picker. The CMDB one keeps a *"Recently linked (this session)"* footer log so you can link several objects in one sitting without reopening it. See [Linking tickets](Linking-Tickets).

**Time** — **Record time** opens minutes + description + a datetime picker defaulting to *now*, so backdating is easy.

**Getting it out of the way** — **[Snooze](#snoozing-tickets)** (a flyout of preset wake times plus *Pick a date…*), **Wake now**, and **Move to trash** (a soft delete — see [Trash](#trash)).

**Housekeeping** — **Change subject** renames the ticket everywhere it appears (the list, the reading-pane header, triage), recording old → new in the audit trail and deliberately *not* bumping the ticket's last-updated time. **Merge** folds the selected tickets together — see [Merging tickets](Merging-Tickets).

### Items that appear only when they make sense

Rather than showing greyed-out rows, the menu hides what wouldn't work:

| Item | Shown when |
|---|---|
| **Merge** | two or more tickets are selected — merging one ticket isn't a thing |
| **Change subject** | exactly one ticket is targeted — the inverse of Merge; renaming a whole selection to one subject isn't a thing either |
| **Wake now** | the target is actually asleep (on a selection: any of them is) |
| **Move to company** | the install has more than one company |

### One ticket, or the whole selection

The menu follows Outlook's rule, which most people expect without being able to name it:

- right-click a row **inside** the current selection → the action applies to **the whole selection**
- right-click a row **outside** it → the selection is dropped and the action applies to **that row only**

Getting this backwards is how a bulk action hits the wrong set, so it's worth knowing which way round it is. With several selected, the header reads *"N tickets selected"* and the triage items, snooze and trash all fan out across them — each ticket audited individually. See [Selecting several tickets](Bulk-Actions).

### Two more right-click surfaces

- **The Trash folder** → **Empty trash** (permanently purges the trashed tickets in the active company, with a counted confirmation)
- **A message header in the conversation** → opens the **Split** dialog for that message, the same as its ⑂ button — see [Splitting tickets](#splitting-tickets)

The popover closes on outside-click, Escape, window blur, or scroll. If the ticket it acted on happens to be the one open in the reading pane, the relevant section there refreshes itself.

## Live updates

*([#267](https://github.com/edmozley/freeitsm/issues/267), 5.0.0)* The ticket list and the open ticket catch up with everybody else's changes within about 15 seconds - status, priority, owner, team, replies, notes - without wiping a reply, note or field you are in the middle of. **Preferences → Live updates** sets how often. Full guide: **[Live updates](Live-Updates)**.

## Watching a ticket

*([#277](https://github.com/edmozley/freeitsm/issues/277), 5.0.0)* Follow a ticket you don't own - a team lead keeping an eye on a major incident, or the analyst who handed it on.

- **Watch** on the ticket's toolbar (it shows **Watching · 3** when others are too), or right-click a ticket - or a whole selection - and choose **Watch**. The same places offer **Stop watching**.
- The button's panel lists who is watching. With write access to Tickets you can **add a colleague** or take someone off; anyone can take themselves off.
- Watchers are told about the ticket **as if it were theirs**, through their own notification settings, for the events chosen under **Tickets → Settings → General → Watching tickets**: replies, notes, status, priority, reassignment, SLA warning and breach - all of them unless an administrator unticks some.
- A reassignment reaches a watcher as **"reassigned"**, never "assigned to you" - and it has its own switch in each person's preferences.
- Only people who can see a ticket can watch it; if they stop being able to see it, they stop hearing about it. Nobody is told about their own change.
- Merging moves watchers to the surviving ticket (once each); splitting leaves them on the original; the trash keeps them; deleting for good removes them.
- **When a watcher is deactivated** they are never told anything about the tickets they watch. What happens to their watches is a setting, **Tickets → Settings → General → When a watcher is deactivated**:
  - **Stop telling them** (the default) - their watches are kept but hidden from the ticket's list of watchers. If the analyst is made active again - back from a long leave, say - they are watching the same tickets as before.
  - **Remove them** - they are taken off every ticket they watch at the moment they are deactivated, whether that is on the leaving screen, in System → Analysts or through the REST API. This applies from when you save it: analysts who were deactivated earlier are not swept up.
- Anonymising an analyst always removes their watches, whichever is chosen. See [Analysts leaving](Analysts-Leaving).

## Forms on a ticket

*([#272](https://github.com/edmozley/freeitsm/issues/272), 5.0.0)* Attach a form from the Forms module to a ticket, fill it in there, and optionally require it before the ticket closes - blocking the close, or warning and recording it. Switched on under **Tickets → Settings → Checklists → Forms on tickets** (off by default). Full guide: **[Forms on tickets](Forms-on-Tickets)**.

## Pop-Out (Full-Screen) View

Icon button on the ticket subject row toggles a popout mode where the folder list and email list disappear and the reading pane fills the full width, with the ticket properties container floating as a 340px right-hand panel. Same `renderTicket()` markup — just a body class (`.ticket-popout`) toggled by JS, with the CSS doing the layout work via `display: none` on the side panes and `position: absolute` on the properties panel.

**Double-click** a row to open it straight into popout mode, in the Messages and the Table list alike. **Enter opens the ticket in the layout you last chose** - full screen, if that is how you work - and Enter on the ticket already showing makes it full screen. In the table, focus follows the arrow keys, so Enter acts on the row the arrows moved to, not the one first clicked (`enterRow()` in `inbox.js`). The dedicated popout icon persists across reloads via localStorage tied to actual reading-pane state.

**The bar above it follows the ticket** *([#225](https://github.com/edmozley/freeitsm/issues/225))*. In full screen the action row shows the ticket's reference instead of *Inbox*, hides the **Messages / Table** choice (it switches the list, which is hidden), and adds **Back**. **New** stays. **Back** - or **Escape**, once any window, menu or dialog over the ticket has closed - returns to the list exactly as it was: same folder, filters, sort, list mode and selection, because full screen only ever hid the list - and with the keyboard on the list (`focusTicketList()`), so the arrows and Enter work without a click. A half-written reply or note survives, since nothing reloads.

**Back leaves full screen switched on** *([PR #289](Ticket-Back-Full-Screen-PR-Review))*. Back and Escape go straight to the list in one step, in the Table list too, and the next ticket you open still opens full screen. The **shrink icon** on the subject line is the switch that turns full screen off. Open the ticket you just left again and it comes back as you left it, with any reply you had started. A colleague changing that ticket while you are on the list does not bring it back over the list.

**Whatever has focus owns the keys.** The list's keys (arrows, Space, Ctrl+A) used to listen across the whole page, so in full screen they moved between tickets you could not see, and in a picture or PDF window they changed the ticket underneath instead of scrolling. Now they stand aside in full screen, inside a floating window, and whenever you have clicked into the ticket - in the three-pane view too, so a click in the conversation lets the arrows scroll it, and a click on the list hands them back to the list. Going full screen puts focus on the ticket's scrolling area - the conversation, or the open tab in the [workspace](Ticket-Workspace) - so the arrows, Page Up / Page Down and Space scroll it straight away, and a scroll key pressed with nothing focused (just after a window closes) hands focus back to it. How: `applyPopoutChrome()` and `focusTicketScroller()` in `inbox.js`, beside `toggleTicketPopout()`.

## Participants *(5.12.0, [#432](https://github.com/edmozley/freeitsm/issues/432))*

Other people who should be kept in the loop on a ticket - the requester's manager, a colleague, a supplier - without someone retyping them into Cc on every reply. Built by @cloudcogsio ([PR review](Ticket-Participants-PR-Review)).

- **Add** on the **Participants** row of the ticket header, beside the requester. Search People, or type an address: it matches a person's main or linked address, or creates the person. Before you add, the dialog says whose the address is and whether they are in another company.
- **× ** beside a name takes them off. Every change is in the ticket's history.
- **Reply** puts the participants in Cc, once each, and never someone already in To. When you reply to someone other than the requester, the requester goes in Cc too. **Forward** never adds them.
- **Automatic emails** copy them only if you choose: **Tickets → Settings → General → Participants are copied on** - assigned, closed, note shared. **Nothing is ticked** after the upgrade. Satisfaction surveys, the new-ticket acknowledgement and analyst emails never copy them; a muted requester still means no email to anyone.

**Someone Cc'd on an email** *(5.12.0, Ed 28 Nov 2026 - one rule)*: **a Cc is shown, never acted on.** Each message in the thread says who it went to - *To* and *Cc*, one line, click to open it out - and beside every Cc'd address is **+ Participant**. Nobody is ever added because they were Cc'd: anyone can be, from a supplier to a mailing list or a system that answers automatically, and a participant gets every reply from then on. When you press **Reply** on an email that had Cc'd people who are not participants, a note in the reply box says *Cc'd on this email - will not get your reply*, each with **+ Participant**; adding one puts them in this reply's Cc as well. Forward never shows the note. So nobody is dropped without the analyst seeing it, and there is still only one way onto a ticket.

**Participant, or Cc in the reply box?**

| Make them a **participant** when... | Type them into **Cc** in the reply box when... |
|---|---|
| they should follow the whole ticket - a manager who wants every update, a colleague with the same problem, a supplier working on the fix | this one email is all they need - one question for them, one thing to let them know, or someone copied in only as a courtesy |
| *they get every reply from then on, and the automatic emails ticked in Settings* | *they get that email and nothing after it* |

If you are unsure, ask: would they want the next reply too? And never make someone a participant if they should not read everything on the ticket - every reply goes to them. (The same guidance is in Tickets → Help → Participants.)

**The ticket header** says who the **ticket** is for: **Requester** (with *Change requester*), **Participants** and **Opened**. Before 5.12.0 it showed one message's From / To / Cc / Date - usually the latest, often our own acknowledgement - so *From* was the service desk, *Change requester* sat beside someone who was not the requester, and the first email's Cc could not be seen anywhere.

**Who cannot be a participant:** the requester (they get everything already), someone who has left, one of your own mailbox addresses, an analyst (analysts use **Watch**), and anyone at all on a **trashed** or **confidential** ticket. Making a ticket confidential - by hand, by its department or mailbox, from the portal, by a split or merge - removes its participants, each with a history row.

**What does not change:** what a requester sees on the self-service portal; who a new email from a Cc'd person is filed under (being in Cc on an incoming email never adds anyone); merging moves participants once each, and **Undo merge** puts back any it dropped.

**REST API:** `GET` / `POST /tickets/{id}/participants`, `DELETE /tickets/{id}/participants/{user_id}`, with `ticket_participants.read/create/delete`. A key limited to some companies can only add people in those companies.

## AI Reply Cleanup

When typing a reply, click the **✨ Cleanup** button to have the AI rewrite the rough draft as a properly formatted email — adds a *Dear [Name],* greeting from the requester, fixes grammar, applies the configured tone, and signs off *Kind regards,*. The built-in prompt is written so it won't invent technical details, fabricate apologies, or pad the content beyond what was written. Streams live into the editor; an Undo link appears for 30 seconds in case the rewrite goes wrong.

Configured under **Tickets → Settings → Reply Cleanup**, with its own AI provider, key and model (Anthropic, OpenAI, OpenRouter or your own endpoint - see [AI providers](AI-Providers)), separate from every other AI feature so its cost shows on its own line. Choose the tone (Friendly / Formal / Brief) and add custom instructions.

### Your own prompt, with a history (5.7.0)

*([#396](https://github.com/edmozley/freeitsm/issues/396))* The **System prompt** panel on the same tab is an editor. Change the prompt and click **Save**; keep `{greeting_name}` and `{tone}` in it, which become the requester's first name and the chosen tone (saving without one asks first). Your custom instructions are still added after it.

Every saved version is kept under **History**, newest first, with when and who. **View** shows any version; **Restore** puts an earlier one back; **Reset** returns to the built-in prompt. Restore and Reset are saved as versions too, so even a revert can be undone - nothing in the history is ever changed or deleted. How it works: [Reply Cleanup prompt - Developer Guide](Reply-Cleanup-Prompt-History-Developer-Guide).

## Ask AI

Button in ticket detail view opens a slide-in chat panel that searches the [Knowledge](Knowledge) base for relevant articles using ticket context. Useful for *"have we seen this before?"* on a fresh incident.

## Translate a message

*(after 7.2.0 - [Enterprise readiness roadmap](Enterprise-Readiness-Roadmap), item 3)*

When a message arrives in a language you do not read, press **Translate** on it - beside Reply, Forward and Split. The AI puts it into **your own FreeITSM language** and shows it under the message, labelled *Translated from French by AI* (or whichever language it came from). **Hide translation** folds it away.

![A French message translated into English under the original](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/ticket-translate.png)

- **The original never changes.** The translation is a reading aid underneath it, never the record.
- **Names, references, error codes, addresses and commands are kept exactly as written** - `PRN-2F-01` and `49.4C02` above.
- **Translated once.** Each translation is kept, so the next person reading in the same language sees it at once and nothing is paid twice. A message that is already in your language is remembered as such and never sent again.
- **Confidential tickets** are not sent to AI unless Tickets -> Settings -> General allows it.
- Every translation appears in [System -> AI activity](AI-Activity) against the ticket.

| Setting | Where | Default |
|---|---|---|
| Offer "Translate" on each message | Tickets -> Settings -> General -> AI reading aids | **Off** |

It uses the same AI as the reply clean-up and the ticket summary (the Tickets AI provider), so there is nothing else to set up.

## Linking

A ticket can be linked to a **problem**, a **change**, another **ticket** (Related / Duplicate of / Parent-Child), or a **CMDB object**. Problems, changes and ticket links live together in the reading pane's **Links** section — one **Link to…** menu picks the type, then a searchable picker — with the same actions on the ticket right-click menu; CMDB objects have their own **Affected CMDB Objects** search area. Ticket-to-ticket links are directional (they read correctly from both ends), same-company only on multi-company installs, and informational in v1 (display + audit, no automatic state changes).

A ticket raised by a **Starters & leavers** case *(5.2.0)* shows a 🧳 *Starter: Jane Smith* pill in Links that opens the case (for anyone who can use Starters & leavers). Unless the case's template ticks *Email the requester about these tickets*, it sends its requester no automatic emails and no satisfaction survey - see [Starters & leavers → Steps as tickets](Starters-and-Leavers#steps-as-tickets-520).

**See the dedicated [Linking tickets](Linking-Tickets) page** for the full walkthrough — relationship types, cardinality rules, reverse views on the problem/change/CMDB side, multi-tenancy scoping, and where each link is stored.

### Knowledge articles in replies and notes *(after 5.19.0, [#467](https://github.com/edmozley/freeitsm/issues/467))*

- **In a reply**, the folder icon beside the address in the editor's **Link** dialog browses Knowledge. It lists only the articles **the requester can read in the portal** - customer and public ones, in their company - and puts in the **full portal address** (`.../self-service/help-centre.php?id=N`, built from the install's public address), so the link works when they open it from their email. Internal articles are never offered there.
- **In a note**, **Article** under the text box finds an article and puts its title and address where the cursor was. On an **internal** note it offers any article you may read, with the Knowledge address; on a note **shared with the requester**, only what they can read, with the portal address.
- **Recorded on the ticket.** When the reply is sent or the note saved, each article it links to appears in the **Links** bar as a 📘 pill - read from what was actually sent, so an article you took out again does not count, and an address pasted by hand counts the same. **Link to… → Knowledge article** adds one by hand (the article that solved it); the ✕ takes it off the ticket, never changes the article.
- The article then shows **Used in N tickets** ([Knowledge](Knowledge#used-in-tickets-after-5190-467)).
- All of it needs Knowledge access; without it there is no picker, no Article button and no pills. An article you cannot open shows on the ticket as *An article you cannot open*, without its title.

![The reply's Link dialog browsing Knowledge: only the article the requester can read](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/467-reply-picker.png)

![Two articles in the Links bar, and Link to... -> Knowledge article searching](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/467-links-picker.png)

## Affected equipment

Separately from CMDB objects, a ticket can record which **asset** it is about — the actual laptop, monitor or screen. The picker opens showing the requester's own equipment and searches the whole estate, including **by location**, which is how shared kit gets found. Requesters can attach their own equipment from the self-service portal.

**See [Linking equipment to tickets](Linking-Equipment-to-Tickets)**, which also covers the **Tickets** tab this creates on the asset.

## Follow-up tasks

A ticket often leads to work that is not the ticket itself — order the part, book the engineer, write it up. That work lives as **tasks** attached to the ticket, shown as pills in the same **Links** bar, `☐` while outstanding and `☑` once done, with a fraction such as `2/5` when the task has subtasks.

**Link to… → Task** opens one box that does both jobs: it searches your existing tasks *and* offers to create one with exactly what you typed. Seeing the near matches as you type is what stops a second copy of a task that already exists. A task created here is **assigned to you** and takes the ticket's company. The right-click menu has **Link to task…** as well, so a task can be attached without opening the ticket.

A ticket can have any number of tasks; a task belongs to at most one ticket. The **✕ unlinks rather than deletes** — the task stays in the Tasks module. Closing a ticket that still has unfinished tasks **warns but does not block**.

**See [Tasks](Tasks#linking)** for the task's own side of this, and the [developer guide](Tasks-on-Tickets-Developer-Guide) for how it is built.

## Canned responses

The reply window has a **Templates** button that inserts a saved reply at the cursor — rich text, with the same `[merge_code]` placeholders as the automated email templates, resolved against the real ticket as you insert them. Two kinds: **shared team templates**, curated in Tickets → Settings → Reply templates behind a permission, and each analyst's **own private ones**, saved straight from the reply window with no permission needed (so having a personal template doesn't depend on someone granting settings access). Private templates are visible only to their owner — not to colleagues, and not to administrators.

**See the dedicated [Canned responses](Canned-Responses) page** for the merge-code table, saving and editing your own, and multi-company scoping — plus the [Developer Guide](Canned-Responses-Developer-Guide) for how the two permission scopes share one table.

## Selecting several tickets

The ticket list works the way Outlook and File Explorer do — **click** for one, **Ctrl+click** to toggle tickets in and out, **Shift+click** for a block, **Ctrl+Shift+click** to extend one. No checkboxes. It works from the keyboard too (arrows, Shift+arrows, Ctrl+arrows, Space, Ctrl+A, Escape). With several selected, the **right-click menu acts on the whole selection** — status, priority, department, type and assignee — and you can **drag the set onto a folder** or onto Trash, with a stack-of-pages drag image showing the count. What the screen does while several are selected is a **per-analyst preference** (summary panel, keep the ticket open, or a bar above the list).

## Merging tickets

When two people report the same thing, select the tickets and **right-click → Merge**. The conversations come together, and if an AI provider is configured FreeITSM writes a short briefing of **what has been asked** and **what has been done** so whoever picks the ticket up doesn't have to read every thread. A **Tickets → Settings → Merge behaviour** tab decides whether the reference stays with an existing ticket or a brand-new one is minted, and whether the original conversations move across, are attached as HTML files, or both. **Nothing is deleted** — a merged-away ticket keeps its reference forever, stays searchable, shows where it went, and **a customer replying to an old email about it still reaches you**.

**See the dedicated [Merging tickets](Merging-Tickets) page** for the settings and their trade-offs — plus the [Developer Guide](Merging-Tickets-Developer-Guide) for why merged tickets are never deleted.

## Splitting tickets

The opposite job: when a customer raises a second, unrelated thing mid-conversation, click **⑂ Split** on that message (or right-click its header). It moves to a brand-new ticket, optionally taking every **newer** message with it, and the original keeps a marker showing where they went. Both tickets stay open, linked as **Related**. Splits can be **undone** while nobody has worked on the new ticket yet — and merges can be undone too.

**See the dedicated [Splitting tickets](Splitting-Tickets) page** — plus the [Developer Guide](Splitting-Tickets-Developer-Guide) for why undoing a split refuses on activity while undoing a merge does not.

**See the dedicated [Selecting several tickets](Bulk-Actions) page** for the full key map and the three display modes — plus the [Developer Guide](Bulk-Actions-Developer-Guide) for why bulk writes loop the ticket service rather than issuing a single `UPDATE`.

## Snoozing tickets

A large part of any queue is waiting on somebody else — the user who hasn't sent the screenshot, the supplier who ships on Tuesday, the change that goes in at the weekend. Those tickets aren't work, but they sit in the inbox looking exactly like work, so every morning starts by re-reading them to re-decide they still can't be touched.

**Right-click a ticket → Snooze**, then pick **In 3 hours**, **This evening**, **Tomorrow**, **Next week**, or *Pick a date…* for an exact time. Each option shows the moment it actually means (*"Tomorrow · Wed 09:00"*), and an option disappears once its name would stop being true — *This evening* isn't offered after 18:00. You can add a short note of what you're waiting for.

What then happens:

- **It leaves the queue.** The ticket drops out of every folder *and every folder count*, and appears in the **Snoozed** folder (above Trash), listed in the order the tickets come back.
- **It comes back on its own**, with nothing scheduled to run — so it returns on time even on an install with the crons switched off.
- **A customer reply wakes it immediately**, whichever channel they use — email, the self-service portal, web chat or WhatsApp — because their reply is usually the very thing you were waiting for.
- **A sleeping ticket says so.** Opening it shows a banner with the wake time, your note, who snoozed it, and a **Wake now** button. Right-click offers **Wake now** too, and snoozing works on a whole multi-select at once.

*Tomorrow* and *Next week* land on the **start of the working day** set under **Tickets → Settings → General** (default 09:00), read in **each analyst's own timezone** — so a desk spread across zones each gets their own morning.

Two things snoozing deliberately does **not** do:

- **SLA clocks keep running.** The customer's target isn't suspended because the desk decided to look away; snoozing your way out of a breach would make the numbers meaningless. Use a status flagged *Pause SLA* if the clock genuinely should stop (see [SLA Management](SLA-Management)).
- **It doesn't hide the ticket from search**, or from the [command palette](Command-Palette). Snoozing takes a ticket out of your folders, not out of the product.

Snooze is a fact about the **ticket**, not a private reminder — unlike the snooze in a mail client, it applies for the whole desk, which is why the banner names who set it and why.

**Developers: see the [Snoozing tickets — Developer Guide](Snoozing-Tickets-Developer-Guide)** for why waking is the clock rather than a cron job, the four inbound doors that wake a ticket, and the schema gate that keeps the inbox working before Database Verification has run.

## Confidential tickets

A ticket can be **Normal** or **Confidential** (the **Sensitivity** field in its properties). Confidential tickets are kept from the requester's managers; the service desk sees them as usual. A red **Confidential** marker sits in the properties bar even when it is collapsed, and a padlock marks them in the list. Tickets also become confidential on their own: through a confidential mailbox (an HR mailbox), in a confidential department, when the requester turns it on in the portal, or when split from or merged with a confidential ticket. Nothing automatic ever makes one Normal again. See [Confidential tickets](Confidential-Tickets).

## Who has seen a ticket

Opening a ticket is recorded. The ticket's **Audit** window lists who viewed it and how many times each day, service desk and self-service portal alike. The person who raised it sees portal viewers only, such as a manager, on the ticket itself. See [Who has seen a ticket](Who-Has-Seen-A-Ticket).

## When someone else has the ticket open

Two analysts answering the same customer is the oldest service-desk annoyance there is — and until now nothing warned you. Open a ticket a colleague already has open and a line appears under the header: **"James Smith is also viewing this ticket."** If they are actually **writing** — a reply, a forward or a note — it turns amber and says so, and clicking **Reply** repeats the warning inside the composer.

It **warns and never blocks**: two people may legitimately both need to write (a holding reply while someone else escalates), so nothing is greyed out and the decision stays yours. It updates live in both directions, and anyone whose browser goes quiet simply stops being shown a few seconds later — so a closed tab or a dropped connection never leaves a ghost sitting on a ticket.

**See the dedicated [Collision detection](Collision-Detection) page** for what the two states mean and what it deliberately doesn't do (it is not a record of who read what) — plus the [Developer Guide](Collision-Detection-Developer-Guide) for the heartbeat design and why it needs nothing scheduled.

## Email Integration

- **Microsoft 365** (via Microsoft Graph API) and **Google Workspace** (via Gmail API)
- **OAuth 2.0** authentication — no plaintext mailbox passwords. Microsoft mailboxes support **two modes** — *delegated* (sign in as the mailbox) and *app-only* (client credentials, no sign-in) — plus safeguards that ensure you're reading the **right** inbox. See **[Mailbox Authentication](Mailbox-Authentication)** for when to use which, Azure setup, an OAuth scopes/permissions 101, and troubleshooting.
- **Basic IMAP / SMTP** — a third provider option for plain username/password mailboxes (hosting/cPanel inboxes, Fastmail, etc.) with no OAuth app registration. See **[Basic IMAP mailboxes](Basic-IMAP-Mailboxes)**. From 5.0.0 such a mailbox can also [save a copy of sent mail](Basic-IMAP-Mailboxes#save-a-copy-of-sent-mail) in its Sent folder (off by default).
- **A department per mailbox** (5.1.0, [#315](https://github.com/edmozley/freeitsm/issues/315)) — in **Tickets → Settings → Mailboxes**, choose the **Department** new tickets from a mailbox start in (hr@ → HR, facilities@ → Facilities), so they reach the teams linked to that department straight away. Blank = the company's default department, as before; replies to existing tickets never move them
- **Mailbox whitelist** — per-mailbox domain and email-address whitelisting; non-whitelisted senders are rejected and logged
- **Email actions** — configurable per-mailbox: reject actions (delete / move to Deleted Items / mark as read) and import actions (delete / move to folder / **mark as read and leave it in the folder** - for a mailbox people also read in Outlook or Thunderbird, [#269](https://github.com/edmozley/freeitsm/issues/269)) with folder verification
- **Email templates** — automated responses triggered by ticket events (new ticket from email, assigned, closed) with merge codes: `[ticket_reference]`, `[requester_name]`, `[analyst_name]`, etc. The editor has an **Edit / Preview** tab so you can see the rendered email with sample merge values — HTML bodies are supported, so templates can include styled buttons. `[ticket_url]` links straight to the requester's own view of the ticket, which needs the [public web address](Public-Web-Address) set. Each template can be [limited to particular senders](Email-Template-Sender-Rules) — an address or a whole domain — with the most specific template winning, never the order they are listed in.

### Automatic replies are recognised *(5.12.0, [PR #440](Ticket-Participants-PR-Review))*

An out-of-office or other automatic reply is kept on its ticket, shown folded in the thread, and flagged - but it **never acts like the requester coming back**: it does not reopen a closed ticket, wake a snoozed one, move it up the list or fire *reply received* (no bell, no watchers, no workflows).

- **An automatic reply** carries `Auto-Submitted: auto-replied`, `X-Autoreply`, `X-Autorespond` or `Precedence: auto_reply`. Basic IMAP, Gmail and Microsoft 365 all read these headers.
- **Any automated mail** (those, or `Auto-Submitted` with any value but `no`) never gets the new-ticket acknowledgement or the too-large auto-reply, so two systems cannot answer each other for ever.
- **Not counted:** `Auto-Submitted: auto-generated` alone still reopens - another service desk or Jira stamps it on mail carrying what a person wrote. Nor are `Precedence: bulk` / `list`, or the subject line.
- An automatic reply that matches no ticket still becomes a ticket, so nothing is lost.

### Email import flow

1. `check_email.php` runs (scheduled, or via a manual trigger)
2. For each active mailbox: refreshes the OAuth token, calls the provider's API, and imports new emails
3. Creates a new ticket or matches an existing one based on subject / requester
4. Downloads attachments and logs the results

### The open inbox keeps itself up to date (3.1.0)

Every 60 seconds an open inbox checks the mailboxes and then asks `api/tickets/get_inbox_activity.php` for one number: the id of the newest message on any ticket the analyst can see (their companies only). When it goes up, the inbox runs the same refresh as the ↻ button: the list and folder counts, never the reading pane or a reply being typed. Before 3.1.0 only mail found by the inbox's *own* check triggered a refresh, so chat messages (they arrive by webhook) and mail collected by another analyst's open inbox sat unseen until someone pressed refresh. The first look after the page loads only sets the baseline. The endpoint returns nothing but the number. How collection itself is timed - and why five open inboxes now share one check a minute - is in the [Mail collection - Developer Guide](Mail-Collection-Developer-Guide).

**Clicking the mail icon says why a mailbox failed** (6.0.0, [#507](Issue-507-Restored-Tab-Refused-Every-Save)): a message names the mailbox and gives the error - a server that cannot be reached, a password that was refused. The check every 60 seconds stays quiet, so a mailbox that is down doesn't pop up a message every minute; its failures are in the mailbox's activity as before.

### The New ticket view, and pasting pictures *(after 7.1.0, [#595](https://github.com/edmozley/freeitsm/issues/595))*

**New** opens a full-screen view laid out like a ticket opened full screen: what you write on the left - the **requester**, the **subject** and a **rich text editor** for the description - and the ticket's **Details** down the right: the company (in the all-companies view), the mailbox replies are sent from, department, type, priority, sensitivity and any custom fields. On a narrow screen the details move under the description.

- **Paste a screenshot** (Ctrl+V) or **drag a picture** into the description, or use the picture button. It becomes part of the ticket: shown in the conversation like a picture in an email, and sent as a real picture when you reply. Large pictures are scaled down (longest side 1,600 pixels).
- The editor has headings, bold, italic, underline, strikethrough, lists, links and tables - the formatting that is kept when the ticket is saved.
- A picture that cannot be kept - too large, more than 20, or refused by your attachment rules - is left out and you are told, so you can add it as a note; the ticket is still created.

| Before | After |
|---|---|
| ![The old New ticket dialog](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/new-ticket-before-595.png) | ![The full-screen New ticket view with a pasted picture](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/new-ticket-full-screen.png) |

![A pasted picture in the ticket](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/new-ticket-pasted-picture.png)

*Developers:* [New ticket view - Developer Guide](New-Ticket-View-Developer-Guide) (how pictures are stored, and why it works this way).

### Raising a ticket for someone else

The **New Ticket** modal's requester is a single searchable field: type a name or an email address and pick the person, with their company shown beside them. Anyone not on the system yet is added inline, keeping whatever you already typed. See **[Raising a ticket for someone else](Raising-Tickets-for-Others)** — and the [Developer Guide](Raising-Tickets-for-Others-Developer-Guide) for the request flow, the two authorisation points, and the company-scoping fix that came with it.

### Send-from mailbox on manual tickets

A ticket's send-from mailbox is resolved from its emails' `mailbox_id`. Emailed tickets get this for free, but a manually-raised ("on behalf of someone") ticket used to leave it NULL — so replying failed with *"Could not determine mailbox for this ticket."*

The **New Ticket** view has a **"Send replies from"** dropdown (in its Details panel) so a manual ticket is paired with a mailbox up front. `create_ticket.php` stamps the chosen `mailbox_id` on the initial email, so replies just work.

- The list (via `api/tickets/get_sendable_mailboxes.php`) is scoped to the company the ticket is being raised in — its **pinned** mailbox(es) **plus shared-intake** ones — and only those that are **active and signed-in** (so the choice can actually send).
- **Multi-tenant safe** — a read-only company label sits next to the field at N>1 so it's clear which company's mailboxes these are, and the server **rejects** a mailbox that doesn't belong to that company.
- **N=1 unaffected** — it simply lists all active, signed-in mailboxes.
- If there are no sendable mailboxes the ticket can still be created; it just can't email a reply yet.

### Reply modal

Laid out to give the message the room *(2.10.0)*:

- **To** and **Cc** each have their label beside the box rather than above it, and browser autocomplete is off (no saved-value dropdowns over them).
- There is no *Message* label over the editor and no *Attachments* label over the drop zone — both said what was already obvious — and the editor is taller (440px).
- **Templates** and **Signature** sit at the **bottom left** of the footer, the same height as **Send**. Their menus open upwards, and opening one closes the other.

For developers: the markup is in `tickets/index.php` (the reply modal), the menus and their mutual exclusion in `assets/js/inbox.js`, the look in `assets/css/inbox.css`.

### Drafts (#563)

*(After 6.6.2, [#563](https://github.com/edmozley/freeitsm/issues/563).)* What you write in **Reply** or **Forward** is kept as a draft while you type - a line at the top says *Saved as a draft at 14:32* - and when you close the window (*Draft kept - press Reply on this ticket to carry on*). So you can close it, read the requester's last message again or deal with whoever just walked up, and carry on: **Reply** (or **Forward**) on the same ticket brings your draft back, with **Discard** beside it if you would rather start again.

![A reply draft brought back](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/reply-draft-restored.png)

- A reply and a forward on the same ticket are separate drafts.
- **Only you see your drafts.** Sending or discarding deletes them.
- **Attachments are not kept** - add them again before you send.
- A reply you opened and never typed in leaves no draft behind.
- **Tickets → Settings → General → Drafts** - *Keep unsent replies and forwards as drafts*. On unless changed; switched off, nothing is kept or offered.

How it works: [Reply drafts - Developer Guide](Reply-Drafts-Developer-Guide).

### Who sent each reply *([#452](https://github.com/edmozley/freeitsm/issues/452))*

A reply from a ticket - email or any chat channel - records the analyst who sent it. The thread shows *by Jane* beside it, and the ticket's **Audit** says *Reply sent*. What FreeITSM sends by itself (acknowledgements, CSAT, workflows) has no name.

In a chat, the reply comes from the channel, as before, unless the channel's **Replies say who sent them** (Settings → Messaging) starts each reply with the analyst's name, or their name and the ticket's team: *Jane (Service Desk): Thanks, we are on it.* A pre-approved WhatsApp template is always sent as approved. How it works: [Who sent a reply - Developer Guide](Who-Sent-A-Reply-Developer-Guide).

### Changing the requester *(5.2.0)*

**Change requester**, beside the sender at the top of a ticket, makes it someone else's - a colleague who logged it on their behalf, a mistake at intake ([#308](https://github.com/edmozley/freeitsm/issues/308)). Search by name or address (linked addresses count) and pick. The change is always in the ticket's history. The new requester must be in the ticket's company - move the ticket first if not.

When the old requester looks like **the same person writing from another address**, the dialog offers to **merge** them in, ticked: their other tickets move too, and their address becomes one of the new person's, so their next email lands there - see [People → Email addresses](People#email-addresses-and-history-520). It says when that cannot be done (they sign in, a directory keeps them, another company).

A **Requester** line under the sender shows whenever the ticket is for someone other than the person who wrote the message. Over the REST API: `PATCH /tickets/{id}` with `user_id`.

### Addresses as you type in To and Cc *(5.2.0)*

Asked for in [#307](https://github.com/edmozley/freeitsm/issues/307): forwarding a ticket to an outside provider meant typing their address from scratch every time.

Start typing in **To** or **Cc** (two characters or more) and a list opens under the box:

| Shown as | From | Who sees it |
|---|---|---|
| **Acme service desk** | the supplier's **Service desk address** (Contracts → Suppliers) | analysts who can use Contracts - suppliers belong to no single company |
| a supplier contact, with the supplier's name | Contracts → Contacts | the same |
| a person | People of **the ticket's company** | everyone who can open the ticket |
| *Recently emailed* | addresses emailed from **that company's** tickets in the last 180 days | only from tickets in departments you can see, and **never from a confidential ticket** |

Arrow keys and **Enter** (or **Tab**) pick, or click; **Escape** closes. The address goes in with `; ` after it, ready for the next one, and an address already in the box is not offered again. The boxes are still ordinary text boxes - anything can be typed, separated by `;` or `,`.

An address from one company's tickets is never suggested on another company's ticket. Developers: [Ticket address suggestions - Developer Guide](Ticket-Address-Suggestions-Developer-Guide).

### Email attachments: preview and Save to Files *(5.2.0)*

In the ticket's attachment list, clicking an attachment opens it in the Files viewer, in a window over the ticket, wherever the file type allows - pictures and PDFs as before, and now **Word** (.docx), **spreadsheets** (.xlsx, .xls, .ods) and **CSV**, **text and code** (shown as text, never run), **audio** and **video** - with a download button. Anything else (and zip files) downloads as before. The file still comes from `get_attachment.php`, so who may open it is unchanged. **Save to Files** beside each attachment - and beside each file on a note - copies it into a folder in Files - see [Files § Saving into Files from a ticket](Files#saving-into-files-from-a-ticket-520). Asked for in [#303](https://github.com/edmozley/freeitsm/issues/303).

The other way round, **From Files** in the **Add note** window (beside **From Computer**) opens a draggable window like a file dialog - folders on the left, their files on the right, a search across Files, and **Link** / **Copy** (double-click picks the first) - and puts the file on the ticket, attached to the note when it is saved: as a **link** (opened through Files, under its folder's permissions; someone who cannot open the folder sees that a file is there but not its name; never shown in the portal, even on a shared note) or a **copy** (an ordinary attachment - on a shared note, the requester gets it too), as Files -> Settings -> Sharing allows. See [Attach from Files - Developer Guide](Attach-From-Files-Developer-Guide#-on-a-ticket-the-note-window).

### The subject, and replying to one message *(5.2.0)*

Asked for in [#306](https://github.com/edmozley/freeitsm/issues/306), from a user who escalates tickets to an outside provider by forwarding them to the provider's own service desk.

- **Reply and Forward show the subject**, under To and Cc, and you can change it. It starts as `RE:` / `FW:` and the subject, with the ticket's `[SDREF:...]` - and no longer as `RE: RE: ...` when the subject already began with `RE:`.
- **Each message in the conversation shows its own subject** under the sender line. A provider's number added to the subject (`#TCK89633 - FW: Printer [SDREF:...]`) is visible there.
- **Reply** and **Forward** buttons on each message (beside **Split**) start from *that message's* subject, so a follow-up to the provider keeps `#TCK89633` and lands on their ticket rather than opening a new one. Reply on a message from someone answers them; Reply on one you sent answers the ticket's requester, as the toolbar's Reply does.
- **The reference is always kept.** However the subject is edited, the server puts this ticket's `[SDREF:...]` back if it was removed, takes out a reference to another ticket (a reply would otherwise thread into that one), removes line breaks, and keeps it within 255 characters without cutting the reference. That includes a long subject that already carried the reference: the words are shortened and the reference is put back at the end, whole *(PR [#518](https://github.com/edmozley/freeitsm/pull/518) - before it, the cut could take the reference off, and a reply could then arrive as a new ticket)*.

How it works: [Reply subject - Developer Guide](Reply-Subject-Developer-Guide).

*(This used to say "matching the New Ticket modal's requester name / email row". That row no longer exists — those two boxes were replaced by a single searchable requester field. See [Raising a ticket for someone else](Raising-Tickets-for-Others).)*

## Email threading & the reply flow

The ticketing system handles email correspondence as a **flat thread** — each email in a ticket is stored and displayed as its own standalone entry, newest first, with no nesting or indentation.

### The problem with email threads

When a user replies to an email, their email client (Gmail, Outlook, etc.) automatically appends the entire previous conversation as a quoted block below their new content. If you simply store the full email body, each reply contains every previous message nested inside it, creating an ever-growing blob of duplicated content. Displaying these naively produces deeply indented, confusing threads with coloured borders and boxes-within-boxes.

### The solution: server-side assembly + clean storage

The reply flow separates what the **recipient sees** from what gets **saved to the database**:

1. **Reply editor is empty** — when an analyst clicks Reply, TinyMCE opens with a blank editor. No quoted thread, no markers, just a clean box for typing.
2. **Server assembles the full email** — when the analyst clicks Send, only their typed content is sent to the server. The server (`api/tickets/send_email.php`) then:
   - Fetches all previous emails for the ticket from the database
   - Builds a quoted thread (each email as *"On [date], [name] wrote:"* + blockquote)
   - Inserts a visible reply marker: **— Please reply above this line —**
   - Constructs the full email: analyst's reply + marker + quoted thread
   - Sends this assembled email to the recipient via the ticket's send-from mailbox
3. **Only the analyst's content is saved** — the database stores just what the analyst typed, not the full assembled email. This prevents thread duplication in the DB.

### A reply without a ticket number

Every email FreeITSM sends carries the ticket number in its subject (`[SDREF:...]`), so a reply to one of our emails always finds its ticket. One kind of reply has no number: somebody replying to **their own** first email - to add the attachment they forgot, or a detail they missed - before anyone has answered. Nothing of ours is in that thread.

**By default that reply starts a new ticket**, as it always has. To have it join the first one instead, set Tickets → Settings → General → **A reply without a ticket number** to **Joins the ticket its conversation belongs to** ([#120](https://github.com/edmozley/freeitsm/issues/120)).

With it on:

- The reply is added to the ticket its email conversation already belongs to, just like a reply carrying the number: a closed ticket is **reopened** (if *Reopen a closed ticket when the requester replies* is on) and a snoozed one is **woken**.
- Only email that came in through the **same mailbox** is matched - two mailboxes are two inboxes.
- If that ticket has since been **merged**, the reply goes to the ticket it was merged into.
- It works with Microsoft 365, Google and Basic IMAP mailboxes - each provider already knows which conversation an email belongs to.
- **It starts from the upgrade.** Microsoft 365 and Google conversations are recognised from email collected after **Database Verification** has added the new column; a conversation that began earlier still starts a new ticket. Basic IMAP can also match older originals.

> **Why it is not the default:** somebody who used to reply to an old email on purpose to raise a *new* request would now land on the old ticket. Turn it on when follow-up emails creating duplicates is the bigger problem for your team.

### Reply marker

The visible text `— Please reply above this line —` serves as the primary anchor for stripping. It is:

- Plain Unicode text (em dashes + words) that survives every email client's HTML processing
- Wrapped in a `<div>` with `data-reply-marker="true"` as a secondary signal
- Displayed to the recipient as a subtle grey line between the analyst's reply and the quoted thread

### Inbound email stripping

When a user replies back, their email contains the full thread (their reply + our marker + quoted history). The stripping functions extract **only the user's new content** by looking for these anchors in order:

1. **Our visible marker text** — `— Please reply above this line —` (primary, works with all email clients)
2. **Our `data-reply-marker` div** — backup if the HTML attribute survives
3. **Legacy SDREF marker** — `[*** SDREF:XXX-000-00000 REPLY ABOVE THIS LINE ***]` for older emails
4. **Generic blockquote fallback** — takes content before the first `<blockquote>` tag
5. **Attribution line cleanup** — removes trailing *"On [date], [name] wrote:"* lines that email clients add before quoted blocks

Stripping happens at two points:

- **Import time** (`check_mailbox_email.php` → `stripInboundThread()`) — cleans the body before saving to the DB
- **Display time** (`get_ticket_thread.php` → `stripQuotedThread()`) — safety net for legacy emails already in the DB

### Thread display

The correspondence thread in the reading pane renders emails as a flat list:

- Newest email at the top, oldest at the bottom
- Each email separated by a thin horizontal line
- Direction badge (Received/Sent) with sender name, email address, and timestamp
- CSS overrides (`!important`) to kill any inline styles, blockquote indentation, or coloured borders from email HTML that leak through stripping

### Files involved

| File | Role |
|------|------|
| `assets/js/inbox.js` | Reply/forward modals (empty editor), `sendEmail()` passes `type` param, `loadCorrespondenceThread()` renders the flat thread |
| `api/tickets/send_email.php` | `buildFullEmailBody()` assembles the full email for the recipient, saves only the analyst's content to the DB |
| `api/tickets/get_ticket_thread.php` | `stripQuotedThread()` strips quoted content at display time |
| `api/tickets/check_mailbox_email.php` | `stripInboundThread()` strips quoted content at import time |
| `assets/css/inbox.css` | Flat thread styles, inline-HTML overrides |

## Other Inbound Channels

Email isn't the only way into the inbox. Customers can also reach the desk over **WhatsApp**, **Telegram** and through an embeddable **web chat** widget — each conversation becomes a normal ticket, tagged with its origin and answered from the same reading pane. Both are managed under **Tickets → Settings** (Messaging and Web chat respectively) and each has its own wiki page:

- **[WhatsApp channel](WhatsApp)** — Twilio or the Meta WhatsApp Cloud API behind one provider-agnostic interface (`includes/messaging/`), webhook ingress in direct or relay mode, the 24-hour service window with pre-approved templates, AI summarise / suggest helpers, inbound images and files attached to the ticket, and a 15-second live refresh on open channel tickets
- **[Telegram channel](Telegram)** *(2.10.0, contributed by Andrew Turbay in PR #159)* — a bot as a channel: paste its token, press **Connect**, and messages to the bot become tickets. No 24-hour reply window, replies in each person's Telegram language, a once-only *Share phone number* step that links the chat to a known person, and pictures and documents both ways. The developer side: [Telegram channel - Developer Guide](Telegram-Channel-Developer-Guide)
- **[Web chat channel](Web-Chat)** — public widget key + copy-paste embed snippet, Shadow-DOM widget, per-conversation tokens, origin allowlist, office hours, and AI answers grounded strictly in published **public** Knowledge articles, with assist / deflect modes and escalation

## Closing a ticket with a one-off message

Sometimes the closing email needs one sentence that belongs to that ticket alone — *"the spare charger is on your desk"*, *"closing as agreed on the phone"* — and nothing about it is worth storing or configuring.

Put `[ticket_closed_message]` anywhere in an active **Ticket closed** template:

```
Hi [requester_first_name],

Your ticket [ticket_reference] has been closed.

[ticket_closed_message]

If this isn't resolved, just reply to reopen it.
```

From then on, setting a ticket to a closed status asks the analyst for a note, and whatever they type lands exactly where you put the placeholder — so you keep control of the wording around it. Type nothing and the line simply is not there: no gap, no stray punctuation.

🔑 **The prompt appears only when the placeholder is actually in an active template.** Two reasons. Without it, anything an analyst typed would be silently thrown away and they would have no way of knowing. And every desk that does not want this would otherwise gain an extra click on every single close, forever. So it switches itself on when you configure it, and stays out of the way when you have not.

⚠️ The note is escaped before it goes into an HTML email and newlines become line breaks, so an analyst typing `<` or pressing Enter cannot mangle the message. Closes that cannot prompt anybody — a bulk close, a REST API close — send the code as empty rather than leaving the literal text in the email. A workflow's *Set ticket status* action sends no closing email at all.

Asked for by [mbsouth](https://github.com/edmozley/freeitsm/issues/142).

## Mandatory SOP steps and closing

If the [Checklists & SOPs](Checklists-and-SOPs) module is in use, a ticket can carry procedure steps marked **mandatory**. **Tickets → Settings → Checklists** decides what happens when somebody closes a ticket with one still outstanding:

| Setting | What happens |
|---|---|
| **Warn** *(default)* | The ticket closes, and an internal note records which mandatory steps were outstanding, who closed it, and whether they did it from the web interface or the API. |
| **Block** | The close is refused until those steps are done, and the message names them. |

🔑 **Whichever you choose is enforced at the point every close goes through**, not in the browser — so bulk actions, the REST API and workflow automation obey it too. A gate that can be walked around reports control that is not there.

## Mandatory fields and closing

**Tickets → Settings → Mandatory fields** lists the ticket's fields (priority, category, resolution code, owner and the rest), each with a tick for *must be filled in before closing*. Choose what happens when a ticket is closed with a ticked field empty: **warn**, **warn and email** named people such as a service delivery manager, or **refuse the close**. A separate switch records it on the ticket as an internal note. The same rule applies on the ticket screen, in bulk actions, through the REST API and in workflows. A field switched off for a company is never required, and merging never triggers it. Full detail: [Mandatory fields](Mandatory-Fields).

### The Close button *(after 7.1.0, [#596](https://github.com/edmozley/freeitsm/issues/596))*

**Tickets → Settings → General → Close button on a ticket** puts a **Close** button on every ticket that sets a status in one click. **Off** in a new install. Choose a closed status - or **Resolved**, if your team resolves first and closes later (the button is then named after that status).

If the ticket still has [mandatory fields](Mandatory-Fields) empty, the button asks for them first in one small window - each one the same list or box as in the ticket's properties, saved exactly as if you had filled it in there - and then sets the status. Fields that are not a single box (the requester, scheduled work) are listed with *Fill this in on the ticket*. Everything else that is checked when you choose the status from the list - the mandatory field rule itself, checklists, unfinished tasks - is checked in the same way. The button disappears once the ticket has that status.

| The button | The window |
|---|---|
| ![The Close button in the ticket toolbar](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/close-button-toolbar.png) | ![The Close window asking for a mandatory field](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/close-button-window.png) |

*Developers:* [Mandatory fields - Developer Guide, section 5a](Mandatory-Fields-Developer-Guide#5a-the-close-button-596).

## Reopen on Customer Reply

When a requester comes back on a ticket whose status is flagged `is_closed`, the ticket returns to your first open status (`includes/ticket_reply.php`; toggle under **Tickets → Settings → General**). It's one rule shared by **every** channel a customer can arrive on — the self-service portal, a reply to a notification email, WhatsApp, and web chat — because "reply to a finished ticket" means the same thing whichever door they used, and two copies of the rule would drift into a ticket that reopens by email but not from the portal.

- **Defaults to on** when the setting has never been saved, matching what customers were already being told — the requester-facing email template promises *"just reply to this email and it will be reopened"*.
- **Status names are never hardcoded** — it reads `ticket_statuses.is_closed` and reopens to the first active non-closed status (preferring one called "Open", then the install default), so a renamed workflow still lands somewhere sane.
- **Resolved vs Closed** — the shipped defaults flag only **Closed** as closed, so out of the box a reply to a *Resolved* ticket appends without reopening; mark Resolved as closed under **Statuses** if you want it included.
- **Non-fatal by design** — a failed reopen can never cost you the customer's message. Reopening is non-destructive and visible, whereas a reply silently landing on a closed ticket nobody looks at again is not.
- **It also wakes a snoozed ticket.** The same four doors carry a second rule — if the ticket was [snoozed](#snoozing-tickets), the customer's reply brings it straight back to the queue, because their reply is usually what the snooze was waiting for. The two rules are independent: a reply can wake a ticket without reopening it, and vice versa.

## Dashboard

Per-analyst customisable dashboard with Chart.js widgets.

- Widget library with 15 pre-built charts (bar, pie, doughnut, line) covering status, priority, department, type, analyst, origin, first-time-fix, time-series
- **Time-series widgets** with configurable grouping: day, month, or year
- **Multi-series**: stacked bar charts broken down by status or priority; created-vs-closed comparison line charts
- **Date range filter**: last 7/30 days, this month, last 3/6/12 months, this year, all time
- **Department filter**: scope any widget to specific departments
- Each analyst picks widgets for their own dashboard
- Status filtering on supported widgets
- Inline editing: cog icon on each widget opens a modal to edit properties without leaving the dashboard. The widget library is shared, so an edit changes that widget for everyone who has it - **Duplicate** it in the library to change a copy just for you
- Drag-and-drop reordering

Under the hood: [Ticket dashboard - Developer Guide](Ticket-Dashboard-Developer-Guide).

## Staff Rota

Weekly grid showing analyst shift patterns, WFH/office location, and on-call status. Per-day entry management, configurable shift definitions, and a Sunday/Monday week-start toggle.

### Copying shifts around

**One cell:** right-click it and choose **Copy**, then right-click another and choose **Paste**. If the target already has a shift you are asked first, and the question names both — *"James Smith already has Early (AM-PM) on Monday 7 Sep. Replace it with Late?"* The same menu has **Clear** for removing a shift without opening the editor.

**Several cells:** once something is on the clipboard there are three ways to aim it at more than one cell, because three different jobs want different ones.

- **Drag across a block** of cells to select a rectangle, or hold **Ctrl** (**Cmd** on a Mac) and click cells one at a time to pick out scattered ones. Then right-click anywhere inside the selection.
- **Hover a day heading** and that whole column lights up &mdash; everybody, on one day. Right-click the heading to paste into all of it.
- **Hover an analyst's name** and their whole row lights up &mdash; one person, all week. Right-click the name to paste into all of it.

A plain click still opens the shift editor, which is what it has always done and is the commoner action. Selecting is a gesture the grid can tell apart: a drag *across* cells, or a Ctrl-click. A press and release inside a single cell is never a selection, and the click that finishes a drag does not open anything.

If every cell you are pasting into is empty it simply happens. If some of them already have a shift, the menu offers both ways by name and you choose before you commit:

> **Paste into all 7**
> **Paste into 6 empty cells**

The second only appears when there is genuinely a mix &mdash; with nothing in the way, or with nothing empty, it would be the same action under two names. Pasting into all of them asks you to confirm and says how many shifts it replaces; filling the gaps just happens, because nothing is lost.

**Empty** is worked out on the server at the moment of writing, not from the grid your browser last drew. If a colleague filled one of those cells while you were deciding, it is left alone &mdash; which is the whole reason the option exists.

The same two exclusions as a week paste apply, and for the same reason: a cell belonging to a deactivated analyst, or one falling on a weekend while weekends are switched off, is not written. You are told how many were refused rather than left to notice.


**Copying a whole day, or one person's whole week:** right-click a **day heading** and choose *Copy* to lift every shift on that day; right-click an **analyst's name** to lift their whole week. Paste it onto another day, or another analyst, and that line is made to match the one you copied &mdash; cells the copy did not have are cleared, so you get the day you copied rather than a mixture of the two. The confirmation says how many shifts arrive and how many go.

A day can only be pasted onto another day, and an analyst only onto another analyst. A day is one shift **per person** and a week is one shift **per day**, so there is no honest way to lay one over the other &mdash; and quietly doing something plausible instead would be worse than saying no. The menu says so where you clicked, and says where it *can* go:

> *A day cannot go onto an analyst* &mdash; you copied a whole day, which is one shift per analyst. It can only be pasted onto another day heading.

The same applies to dropping a whole line into a single cell, and to pasting a line back onto the one it came from.

**Clearing:** the same three menus &mdash; a day heading, an analyst's name, a selection &mdash; will also empty what is there. It always asks, and always names the number: *"This removes the 5 shifts on Monday 7 Jun. It cannot be undone."* Clearing respects the same two exclusions as everything else here: a deactivated analyst's entries and hidden weekend entries are never touched.

**A whole week:** **Copy week** puts the week on the clipboard and a **Paste week** button appears, telling you which week it is holding. Navigate to the week you want and press it. Entries are remembered as a day of the week rather than a date, so Monday lands on Monday.

Pasting a week **replaces** it rather than merging into it — a merge would leave you with a week matching neither the one you copied nor the one you had. If the target week already has anything, you are told how much before it happens: *"This week has 5 entries already. Pasting replaces the whole week with the 5 you copied, so the 5 currently here are removed."*

Two things it will not touch, because you cannot see them on the grid you are pasting over:

- **Entries belonging to deactivated analysts.** The rota only lists active analysts, so those rows are already invisible and are left alone.
- **Weekend entries, when weekends are switched off.** With a Monday-to-Friday grid, a paste covers Monday to Friday; anything on the Saturday or Sunday survives.

The clipboard lives in the browser tab and is not saved, so it is gone when you close the rota. If a shift is deleted between copying and pasting, those entries cannot be pasted and you are told how many rather than losing them silently.

## Help

Each module has an interactive help guide at `tickets/help.php` — scroll-spy sidebar, sectioned content. 11 sections: Overview, The inbox, Working with tickets (including drag-and-drop triage, full-screen view, right-click menu with Status / Priority / Assign-to / Link-CMDB / Record-time submenus, time recording), Comments &amp; attachments, **AI tools** (Reply Cleanup ✨ + Ask AI 🤖), **CSAT surveys** (both trigger modes, the analytics page, attribution semantics), **User management** (Add / Edit / Delete on `tickets/users.php`), Dashboard, Calendar &amp; rota, Settings (with a prominent callout to the dedicated [SLA Management](SLA-Management) help page), Quick tips.

## Settings

**Tickets → Settings**:
- Departments
- Ticket types
- Ticket origins - and, on **General**, **Origin for tickets raised in the self-service portal** (after 6.7.0, [discussion #568](https://github.com/edmozley/freeitsm/discussions/568)): tickets raised in the portal - *Report a problem*, and catalogue requests that become tickets - get this origin, so reports and workflows (*A ticket is created* with a condition on **Origin**) can tell them apart. Database Verification sets it once to the **Portal** origin that the default origins have always included; choose **None** to leave portal tickets without one. A workflow can also change a ticket's origin with the action **Set ticket origin**.
- Statuses (with Pause-SLA flag per status — see [SLA Management](SLA-Management))
- Priorities (with response and resolution targets per priority — see [SLA Management](SLA-Management))
- Rota locations
- Mailboxes (M365 + Google) — OAuth tokens, whitelists, import/reject actions, folder verification. Plain **Basic IMAP / SMTP** mailboxes are supported too — see [Basic IMAP mailboxes](Basic-IMAP-Mailboxes)
- **Messaging** — WhatsApp channels, message templates and the Public base URL — see [WhatsApp channel](WhatsApp)
- **Web chat** — embeddable chat widgets (its own `tickets.webchat` capability, separate from the WhatsApp credentials tab) — see [Web chat channel](Web-Chat)
- Email templates
- **Reply templates** — the team's shared canned responses (its own `tickets.reply_templates` capability; an analyst's *private* templates are saved from the reply window and never appear here) — see [Canned responses](Canned-Responses)
- Rota shifts
- General (department-default mapping; **reopen a closed ticket when the requester replies** — one rule shared by the portal, email, WhatsApp and web chat; the **start of the working day** that *Tomorrow* / *Next week* snoozes wake to, read in each analyst's own timezone — see [Snoozing tickets](#snoozing-tickets); the **[ticket workspace](Ticket-Workspace)** - Off, Only tickets turned into a workspace, or Every ticket; **who can export the [ticket table](Ticket-Table)** as CSV; and **Reply goes to** - the person on the message you are reading (the default, and what Reply has always done) or always the ticket's requester, so that when somebody else joins the requester's email thread Reply still answers the requester ([#120](https://github.com/edmozley/freeitsm/issues/120)). Either way the address can be changed, or people added in Cc, before sending; and **A reply without a ticket number** - starts a new ticket (the default, and what FreeITSM has always done) or joins the ticket its email conversation belongs to, so a requester replying to their own first email does not open a duplicate - see [A reply without a ticket number](#a-reply-without-a-ticket-number))
- 🔒 **[Privacy](Portal-Privacy)** — what a requester sees of their own ticket in the self-service portal. Forwards to suppliers, copied-in colleagues and their replies all land on the same ticket; this decides whether the requester sees them. **Defaults to hiding them**
- Reply Cleanup AI (key, model, tone)
- **CSAT** — survey mode (off / auto on close / manual only), delay, one-survey-per-ticket toggle, scale (stars or emojis) &mdash; see *Customer Satisfaction Surveys* below
- **SLA** — business calendars, per-priority targets, behaviour settings, breach notification rules, cron activity log (see [SLA Management](SLA-Management))

> **Analysts and teams are no longer here.** They're app-wide — analysts work across every module, and teams are used by tickets, tasks, contracts and the workflow engine — so they moved to **System → Analysts** and **System → Teams** (see [System](System)). Ticket **departments** stay under Tickets → Settings; the department↔team link is editable from both the Departments tab here and System → Teams.

## User Management

The `tickets/users.php` page lists every **end user** known to the system (people who raise tickets, not analysts) alongside their ticket history. Users land in the `users` table four reactive ways: portal self-registration, inbound email from a new sender, the mailbox poller, and the workflow engine creating one from a triggered ticket. That covers most cases, but analysts also need to be able to **pre-create** a user (a new starter who's about to need access, or a contractor) and **edit** or **delete** existing rows — which is what this surface adds.

**Add user** — *Add* button in the users-list header opens **the person editor** (`includes/person_editor.php`). It is the *same* editor Assets → Users opens, so a person is added and changed the same way whichever screen you are on. It has:
- Email (optional - people who sign in through a directory may have no mailbox; give an email or a display name. If given: validated, unique, and not an analyst's)
- Display name
- Preferred name
- Job title, Department, Office, Phone, Mobile, Employee ID, Manager (all optional)
- Password (optional)
- Company (multi-company installs only — hidden at N=1)

### The person, as opposed to the login

Those seven middle fields describe the *human* rather than the account, and they are the
same columns [Directory sync](Directory-Sync) writes — `job_title`, `department`,
`office`, `phone`, `mobile`, `employee_id`, `manager_id` on `users`, added by slice 1 in
August 2026.

⚠️ **There used to be two editors** - one here, one on `asset-management/users.php` - at two
different depths, and they drifted: Assets had no preferred name, password or company,
cleared a manager it could not see, and posted to a Tickets-only endpoint. Since
[discussion #62](https://github.com/edmozley/freeitsm/discussions/62) both screens open
**one** shared editor, reading the person from `api/tickets/get_person.php`, and
`save_user.php` accepts either module. Delete stays here; Mark as left / Reactivate stay on
Assets.

Three of them earn their place beyond tidiness:
- **Office** says which site somebody is at, and a directory fills it in for you from
  `physicalDeliveryOfficeName`. ⚠️ It does **not** feed the ticket asset picker —
  `api/tickets/search_linkable_assets.php` searches `asset_locations.name` through the
  asset's own `location_id` and never reads `users.office`. The schema comment beside
  the column is easy to read as saying otherwise.
- **Manager** records the reporting line, and - once [portal managers](Portal-Managers)
  are switched on - **decides who can see this person's tickets** in the self-service
  portal. It is a type-ahead: type part of a name. ⚠️ It does **not** route approvals:
  [catalogue request approvals](Catalogue-Request-Approvals) go to a *designated
  analyst*, and `includes/catalogue_approvals.php` says in as many words that
  manager-based routing is "a later slice". A loop is refused server-side by `userManagerIsSafe()` —
  A managing B managing A is not hypothetical, it happens whenever two people cover for
  each other, and anything walking the chain for an approver would walk it forever.
- **Employee ID** is the join key when reconciling against a payroll system that has
  never heard of an email address.

**Where a directory owns the record** (`users.is_managed = 1`), all seven are shown
disabled with one note saying why. This is not decoration: `api/tickets/save_user.php`
refuses the *entire* save if a managed record's request mentions any of them — an edit
accepted now and reverted by the next sync is how somebody concludes FreeITSM lost their
change — so a form that posted them anyway would turn "I changed their company" into an
error about a job title. The detail pane names the source - **"Details from: Contoso AD -
directory"**, or **"Baikal - address book"** - so the reason is visible before the modal
is opened; someone who only signs in through a provider shows **"Signs in with"** instead.
Everything else on the record, company and password included, stays editable. (An
address book with write-back on locks nothing: edits are sent to the card.)

**The Source filter**, under the search box, lists everyone, only the people added in
FreeITSM, or only those from one directory or address book, with a count beside each. It
appears once anybody is linked to a source.

**Add to address book.** Somebody who emailed in exists here but in no address book. If an
administrator has switched on *Let analysts add people to this address book* on that
address book, the person gets an **Add to address book** button beside Edit: it asks
first, creates their card, and links this record rather than making a copy. It refuses if
the book already has their email address, and checks the next import will pick the card
up. See [CardDAV contact sync](CardDAV-Contact-Sync).

**The manager type-ahead is scoped, twice over.** It searches `api/tickets/get_users.php`
(`?search=&limit=20`), which is scoped to the companies you can reach - so you can only pick
somebody you are allowed to see, and `save_user.php` checks again. And `manager_id` itself is
*not* tenant-scoped, so the current manager's name comes from `get_person.php` **only when
`analystCanAccessUser()` allows it** - never a `LEFT JOIN users mgr`, which would hand an
analyst scoped to one company a name from another. A manager outside reach shows as
*"Someone you cannot see - left as it is unless you choose another"*; the id is parked and
the key is **omitted** from the payload, because posting nothing would clear a reporting line
the analyst was never shown - and take away that manager's view of the person's tickets.

**Manager access.** Beside Edit, **Manager access** opens a full-screen page for what this
person can see as a [portal manager](Portal-Managers): what gives them access, who they can
see (click anyone for *why*), and - for those allowed - adding people, groups or departments
to their team, or excluding them.

🔑 The list of field names is emitted into the editor's JS from `USER_PERSON_FIELDS` in
`includes/users.php` rather than retyped. That file says plainly that a list duplicated
across writers "is a list that will disagree with itself within a month"; with one shared
editor it is now written in exactly one place (the Assets copy that hardcoded it twice is
gone).

📌 **Full treatment, including what a portal user may change about themselves and why
three of the seven are withheld from them: [Contact details](Contact-Details)**, with
[its developer guide](Contact-Details-Developer-Guide).

Leaving the password blank creates a **passwordless** account — exactly the same state inbound-ticket users start in. The user can then later claim the account by visiting `self-service/register.php` with that email and choosing their own password, or with *Forgot your password?* - the existing passwordless row is updated, never duplicated, when they open the emailed link (`self-service/verify-email.php`). From 5.12.0, giving the account a **company** here also means it is never held for approval when they do ([Who may sign up](Self-Service-Portal#who-may-sign-up-5120)). Setting the password from the analyst side is the shortcut path — useful when you want to hand a fresh login over to someone in person. Note that the portal's register flow now **confirms ownership by email** before the password is set — see [Self-Service Portal](Self-Service-Portal).

On a multi-company install the **Company** picker decides where that person's self-service tickets are filed. Its blank option means different things in the two modes, and the label says so: on a **new** person it reads *"Work it out from their email address"* (the payload omits the field and the server infers the company), while on an **existing** one it reads *"No company"* — a deliberate choice that is sent and stored.

**Edit user** — *Edit* button on the user detail panel re-opens the same modal pre-filled. Saving without a password leaves the existing hash untouched; supplying one resets it.

**Delete user** — *Delete* button next to Edit. The API (`api/tickets/delete_user.php`) is **FK-safe**: it refuses to delete if the user is the requester on any tickets *or* has any rows in `users_assets`, returning a clear *"Cannot delete: this user is the requester on N ticket(s). Reassign or close those tickets first"* message. Audit history can't silently break, but it also means you can't tidy up a user account if they have ticket history — soft-delete is on the roadmap if that becomes painful.

The modal disables browser autocomplete on every field (including `autocomplete="new-password"` on the password input, which Chrome respects for create-account flows) so the analyst's own email / saved password isn't suggested into a form whose entire purpose is creating *someone else's* record.

## Customer Satisfaction Surveys (CSAT)

Email a 1&ndash;5 satisfaction survey to the requester when a ticket is resolved, capture the response on a no-login landing page, and track per-analyst trends. Off by default; the master switch lives under **Tickets &rarr; Settings &rarr; CSAT**.

### Settings

- **Send mode** — `off` (disabled), `auto on close` (survey is queued automatically when the ticket transitions into any closed status), or `manual only` (analyst clicks the ⭐ *Request feedback* button in the ticket toolbar when they want to ask).
- **Delay (minutes)** — `0`&ndash;`10080`. Wait this many minutes after close before sending. *(5.0.0, [#301](Issue-301-CSAT-Delay-Was-Never-Applied))* The survey is sent by the **Delayed satisfaction surveys and reminders** background job, and only if the ticket is still closed by then.
- **Send one reminder if the survey is not answered**, with **Remind after (hours)** - 1 to 336, 48 by default. Off by default. At most one reminder per survey, by email, with the same link, and none if the ticket has been reopened. It uses the **CSAT reminder** email template if you have one, otherwise the survey template again. **Switching it on does not remind people about old surveys** - only those whose reminder falls due from the moment you switch it on. Surveys asked in a customer's chat are never reminded.
- **One survey per ticket** — default on; stops survey-spamming a flaky ticket that reopens and re-closes several times. The manual button always bypasses this guard.
- **Survey scale** — `stars` (5 outline stars with classic fill-on-hover trailing behaviour, click to lock) or `emojis` (5 greyscale faces 😡 🙁 😐 🙂 😀; hovered/selected one returns to full colour at 1.25&times; scale). Both modes store the same 1&ndash;5 number so dashboards and averages work identically.
- **Ask chat customers in their chat** *(3.1.0)* — a customer who wrote in on WhatsApp, Telegram, Slack, Microsoft Teams or Mattermost is asked in that chat instead of by email: five buttons on Telegram, Teams and Mattermost, *"reply with a single digit"* elsewhere. WhatsApp is only asked while its 24-hour window is open; outside it, or if the chat message fails, the email survey is used. A digit counts as a rating only straight after the question — within a week, and before the customer has written anything else — so an answer to an analyst's question is never mistaken for one. **Off after upgrading** (on for a new install). The ratings land in the same place as emailed ones. How it works: [Teams and Mattermost — Developer Guide](Teams-and-Mattermost-Developer-Guide#5-ratings-asked-in-the-chat).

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
- **Responses**: the ratings newest first, 25 a page, with their free-text comments and the customer who left them, linked back to the source ticket

Window selectable: 7 / 30 / 90 / 365 days, or a custom **From / To** range. The three tiles count surveys **sent** in the period, so the response rate compares like with like; the bars, the leaderboard and the list count responses **received** in it. A survey sent on the 30th and answered on the 2nd can therefore be in one month's tiles and the next month's list.

**Who a rating belongs to:** the *analyst* is fixed when the survey is sent (the one who closed the ticket, or who pressed *Request feedback*), so reassigning the ticket afterwards does not move it. The *customer* is the ticket's requester as it stands now.

**Filters** *(added for [#157](https://github.com/edmozley/freeitsm/issues/157))*: **Rating** (Positive 4&ndash;5, Neutral 3, Negative 1&ndash;2), **Analyst** and **Customer**, alongside the date range. Analyst and customer narrow every figure on the page; the rating band narrows only the responses list, because averaging only the 5s would always give 5. The Analyst and Customer lists offer everyone who has been sent a survey in the selected company, whatever the dates - so a choice does not vanish when you change the period. Every filter is a URL parameter, so a filtered view can be bookmarked or shared. On a phone the filters live behind a sticky **Filters** button at the bottom of the screen, with a badge counting the filters in force, and open full-screen.

**On a multi-company install** every figure follows the company switcher in the header, like the ticket list: the company picked there, or every company you may see under **All companies**. An analyst restricted to some companies never sees another company's ratings or comments. This is company scope only: an analyst whose view of the inbox is narrowed by team still sees every rating in their company here. How it is built: [CSAT company scope and filters - Developer Guide](CSAT-Company-Scope-and-Filters-Developer-Guide). *(Added for [#157](https://github.com/edmozley/freeitsm/issues/157); single-company installs are unchanged.)*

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
| `ticket_time_entries` | Granular time logs (analyst + minutes + datetime + notes, plus an `is_active` flag for soft delete) |
| `users` | End users (ticket requesters) — `tickets.user_id` FK; created reactively (portal, inbound email, workflow) or manually via `tickets/users.php` |
| `user_preferences` | Per-analyst settings (e.g. inbox grouping, popout mode) |

SLA-related tables (`sla_calendars`, `sla_calendar_hours`, `sla_calendar_holidays`, `sla_notification_rules`, `sla_notifications_sent`, `sla_cron_runs`) are documented separately on the [SLA Management](SLA-Management) page.

## See also

- [🛠️ CSAT delay and reminder - Developer Guide](CSAT-Delay-and-Reminder-Developer-Guide)
- [🛠️ Watching a ticket - Developer Guide](Ticket-Watchers-Developer-Guide)
- [Record previews](Record-Previews) — the **ⓘ** beside every linked record, and what each card shows

## Analysts without Tickets access (5.16.0)

*Developers: [Analysts without Tickets access - Developer Guide](Tickets-Module-Access-Analysts-Developer-Guide).*

An analyst who cannot open the Tickets module - for example a manager given **Forms** only, so they can approve requests - is **not** listed as an analyst folder in the inbox and is **not** offered in any assign list: a ticket given to them could never be worked.

One exception, so nothing disappears: if such an analyst still holds tickets (assigned before their access changed), their folder stays, marked **no Tickets access**. Move those tickets to someone who can work them, or give the analyst Tickets access under **System → Analysts**.

Who can open Tickets is decided exactly as everywhere else - the module switches, the analyst's own modules and their teams'. Raised in [#497](https://github.com/edmozley/freeitsm/issues/497).
