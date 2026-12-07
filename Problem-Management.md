# Problem Management

Problem Management tracks the **root cause** behind one or more incidents. Where the [Tickets](Tickets) module handles individual incidents, a **Problem** groups the recurring ones, records the root cause and a workaround, flags a **known error**, and links to the [Change](Change-Management) that permanently fixes it.

> Incidents ask *"what's broken for this person?"* — a Problem asks *"why does this keep happening, and how do we stop it?"*

## The lifecycle

A problem moves through a settings-managed status flow (defaults):

**New → Investigating → Root Cause Identified → Known Error → Resolved → Closed**

A new problem is started from **New** at the right of the action row under the module header *(3.13.0, [#185](https://github.com/edmozley/freeitsm/discussions/185))*.

Mark a problem a **known error** once a workaround exists, so the service desk can apply that workaround to new incidents while the permanent fix is in progress. Statuses and priorities are managed under **Problem Management → Settings** (add/edit/colour/default/active), like the other lookups.

## Linking incidents

The incident↔problem link works from **either side**:

- **From a ticket** — the reading pane's **Links** section has a **Link to…** button (choose *Problem*), *and* there's a **Link to problem…** action on the ticket right-click menu (works on whichever ticket you right-clicked, even if a different one is open). Both open a searchable picker listing the company's open problems — click one to link, or **Create a new problem from this incident** in a single step. See [Linking tickets](Linking-Tickets) for the full picture.
- **From the problem** — **Link incident** opens a large picker that lists the open incidents in the problem's company (excluding any already linked), with a search box and **checkboxes** so you can tick several and link them all at once.

Linked incidents are shown in a table (Reference / Subject / Status) with **open-in-new-tab** and **unlink** icons; unlinking asks for confirmation (the incident itself isn't deleted). On a multi-company install, an incident and a problem must belong to the **same company** to be linked.

## The workaround on the ticket *(PR [#515](https://github.com/edmozley/freeitsm/pull/515))*

When a ticket is linked to a problem that is ticked as a **known error** and has a **workaround** written, the ticket shows that workaround in a warning-coloured banner above the conversation, so whoever works the ticket can apply it without opening the problem first:

> ⚠ **Known error PRB-00003:** VPN drops at night
>
> **Workaround:** Reconnect the VPN client. If that fails, restart it.
>
> [Open problem]

- It shows in the classic reading pane and in the [ticket workspace](Ticket-Workspace), one banner for each linked known error.
- The workaround is shown as plain text, with its line breaks kept.
- **Open problem** opens the problem in a new tab.
- There is no banner for a problem that is not a known error, or for a known error whose workaround is still empty - write the workaround and the banner appears the next time the ticket is opened.
- Only analysts who see the problem pills in the ticket's Links strip see the banner: nobody while Problem Management is switched off, and not an analyst who has not been given the module.

Nothing is copied onto the ticket. The banner reads the problem each time the ticket is opened, so an edited workaround shows straight away, and unticking **known error** (or unlinking the problem) takes the banner away.

> **The problem's status does not matter.** A problem that is resolved or closed but still ticked as a known error keeps showing its workaround on the linked tickets. Once the permanent fix has shipped and the workaround should no longer be applied, untick **Known error** as well as resolving the problem.

## When the problem is resolved *(after 5.19.0, [#513](https://github.com/edmozley/freeitsm/issues/513))*

The tickets waiting for a permanent fix are the ones nobody looks at again, so resolving a problem now reaches them:

- **The people working them are told.** The moment a problem moves into a closed status (*Resolved* or *Closed* by default), whoever is assigned each of its **open** linked tickets gets one bell notification for the problem - not one per ticket - and each open ticket's history says *Problem PRB-00003 resolved*. You are never told about your own action. Each person can switch it off in **Preferences** (*A problem is resolved while open tickets I am working are linked to it*). Reopen the problem and resolve it again, and they are told again.
- **Closing the tickets is offered, never done for you.** A resolved problem with open linked tickets shows *N linked tickets are still open* above the list, with **Close**. The dialog lists those tickets, all ticked; you choose the closed status, and each ticket gets an internal note naming the problem and its root cause (you can edit it). **Emailing the requesters is off** unless you tick it - then they get the usual closing email and satisfaction survey. Each ticket closes by its own rules, so one with a field that must be filled in first stays open and is listed with the reason, while the rest close. The problem's history records how many were closed.

![A resolved problem: 3 linked tickets are still open, with Close](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/513-band.png)

![The Close dialog: the tickets, the closed status, the internal note, and Email the requesters unticked](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/513-dialog.png)

Why it works this way, and how: [Problem Management - Developer Guide](Problem-Management-Developer-Guide#2--a-resolved-problem-and-its-linked-tickets-513).

## Reviewing problems: the table and Report Packs *(after 5.19.0, [#514](https://github.com/edmozley/freeitsm/issues/514))*

For the monthly problem review - which problems are open, how old they are, which have a workaround and which keep collecting tickets - without opening each one.

**Table** (at the top of the module) shows every problem as a row:

| Shown at first | Under *Columns* |
|---|---|
| Ref, Title, Status, Priority, Assigned to, Known error, Tickets, Changes (the changes linked to it), Created, Days open | Workaround and Root cause (whether one is recorded), Closed, Updated |

- Filter and sort any column; **Save view** keeps the columns, sort and filters under a name, for yourself, a team or everyone, and **CSV** exports what you see - the same [saved table views](Saved-Table-Views) as Change Management.
- **Priority** and **Assigned to** can be changed in the table, with the same history line as the form. **Status cannot**: open the problem to move it on, so that resolving it can [offer to close its tickets](#when-the-problem-is-resolved-after-5190-513).
- *Days open* counts to the day the problem closed, or to today while it is open.
- Click a row to open the problem.

![The Problems table: priority and assignee editable in place, known error, tickets and days open](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/514-problem-table.png)

**Report Packs** has a **Problem Management** section - see [Report Packs](Report-Packs#the-problem-management-blocks-after-5190-514): a summary, open problems by status or priority, the known errors with their workarounds, the problems opened or closed in the period, the problems with the most tickets, and the open problems with no root cause after a number of days you choose.

How it works: [Problem Management - Developer Guide §3](Problem-Management-Developer-Guide#3--the-table-view-and-report-packs-514).

## Linking the fix (a Change)

Use **Link change** on a problem to connect the [Change Management](Change-Management) record that implements the permanent fix. Like the incident picker, this opens a searchable, multi-select list of changes. The fix is shown in a table with open/unlink icons (unlink confirms first). This makes the full chain visible — **incidents → problem → change** — and is stored in the shared `change_relations` table.

> Deep links to a change are standardised on `?change_id=N` (matching tickets' `?ticket_id=`); the older `?open=` / `?change=` / `?id=` forms still work as aliases.

## Projects *(3.3.0)*

When a problem is big enough to need a project to fix it - replace the flaky switches, move off the old mail server - the **Projects** section on the problem lists the projects it is part of, each with its health and progress, and **Add to a project...** links it to one (live projects you may change, in the problem's company). It is the same link as the project's **Connections → Problems**; see [Projects](Projects#connections). Only shown to analysts who can open Projects.

## Notes

Each problem has a **Notes** journal — a free-text running commentary separate from the structured History. Type a note and click **Add**; every note records **who** wrote it and **when**, listed newest-first. Notes are immutable (no edit/delete) so the journal stays a trustworthy record.

## History

A **History** table logs structured changes to the problem (When / Who / What) — status changes, links added, etc. — distinct from the free-text Notes above.

## AI helpers

Both use the **Problem AI** key (bring your own provider/key, set in **Settings**):

- **Draft root cause** — reads the linked incidents and proposes a root cause + workaround for you to review and save. Nothing is saved automatically.
- **Detect problems** — on the list, scans recent **open** incidents in the active company and proposes candidate problems (groups that likely share a cause). You confirm a suggestion to create the problem and link those incidents in one go.

## Companies (multi-tenancy)

Each problem belongs to a company (taken from your active company when you create it) and is only visible to analysts who can access that company — exactly like tickets. On a single-company install none of this is visible (`problems.tenant_id`, `analystCanAccessProblem()`).

## Asking AI about problems

Through [Talk](Talk) or an AI assistant connected through MCP *(after 6.1.0)*:

- **"Is there a workaround for the printer problem?"**, **"Tell me about PRB-00012"** - `problem_summary`: by number or by words from the title (several matches are listed so you can say which). It gives the **workaround first**, then the root cause and description, whether it is a known error, the linked tickets (open ones first; a confidential one by number only; ones in a department or company you cannot see are counted, not named), the linked changes and the latest notes.
- **"Any known errors about VPN?"** - `known_errors` searches every problem record (not offered to a key limited to some companies).

The tools only read, and answer as the person asking: only what they could open on screen, in their companies. See [Talk](Talk) and [MCP server](MCP-Server); which tools Talk and Warbot may use is chosen on [System → AI tools](AI-Tools-Settings).

## Files

- Developer guide: [Problem Management - Developer Guide](Problem-Management-Developer-Guide)
- `problem-management/` — `index.php` (list/detail/editor SPA), `table.php` (the table view, #514), `settings/`, `help.php`, `new/`, `includes/header.php`; `assets/js/problem-management.js`, `assets/js/problem-table.js`.
- `api/problem-management/` — `list` / `get` / `save` / `delete`; `get/save/delete_problem_status` + `_priority`; `link_ticket` / `unlink_ticket` / `list_linkable_tickets`; `link_change` / `unlink_change` / `list_linkable_changes`; `add_note`; `ai_root_cause` / `ai_suggest_problem`; `update_field` (one table cell, #514).
- Tables: `problems`, `problem_statuses`, `problem_priorities`, `problem_tickets`, `problem_notes`, `problem_audit` (problem↔change link reuses `change_relations`).
- Module key `problems` (waffle menu + landing + `analyst_modules`).

## Not yet built (phase 2 ideas)

- **Edit / delete own notes**, and `@mention` or note types (e.g. internal vs customer-facing).
- **Enforced status state machine** (e.g. can't reach *Resolved* without a recorded root cause) and a *resolution* field.
- **SLA / ageing** on problems (time-in-status, target review dates). *(Age and a problem report are built - see [Reviewing problems](#reviewing-problems-the-table-and-report-packs-after-5190-514).)*
- **Auto-suggest links** — surface likely-related open problems on a ticket, and likely-duplicate problems when creating one.
- **Notify on link** — tell an incident's owner when it is linked to a problem. *(Notify on resolve, with an offer to close the incidents, is built - see [When the problem is resolved](#when-the-problem-is-resolved-after-5190-513).)*
- **Known Error database view** - the Tickets half is built: a ticket linked to a known error shows its workaround above the conversation (see [The workaround on the ticket](#the-workaround-on-the-ticket-pr-515)). Still to build: a list of every known error and its workaround for the service desk to browse, and showing known errors in Self-Service.
