# Watchtower

**Folder**: `watchtower/`
**Colour**: Slate `#1e293b`

Unified attention dashboard — a single pane of glass showing actionable items across all modules. Designed for the *start-your-day* view: open Watchtower, scan the cards, click into whatever needs you.

<img width="600" height="350" alt="watchtower_1" src="https://github.com/user-attachments/assets/8931ecad-5ea0-4f8d-adf8-6c09e4c12313" />

## Background jobs card *(#182)*

While any background job needs attention - overdue, failing, partial, stuck or never seen - a **Background jobs** card appears above the others, naming each job and what stops without it, with a link to the [Background jobs](Background-Jobs) tab. It is not one of the cards you arrange or hide: it appears because something stopped, and goes when it is fixed. Only people with *View background job health* see it.

## Attention Cards

Thirteen module-themed cards, in an order your administrator can set. Each opens with a figure per status — under **your own names, in your own colours** — followed by the things that actually need attention.

| Card | What it surfaces |
|------|------------------|
| **Morning Checks** | Whether today's round has been done, and a figure per status |
| **Tickets** | Open tickets by status with a true total, high priority, unassigned, paused too long |
| **Changes** | Open changes by status, awaiting approval, in progress now, scheduled in 7 days, and **past their scheduled window** |
| **Calendar** | Today's events, weekly event count |
| **Service Status** | Degraded services with their impact level, active incidents |
| **Contracts** | Expiring contracts (30/90 day), upcoming notice periods |
| **Access** *(after 6.5.1)* | Access reviews overdue, removals a review decided that have not happened, access changes that failed, **leavers still holding access**, services nobody owns, and people given **privileged access** in the last 7 days - counts only, never names. Needs the Access module and *Manage access services*; follows the company switcher ([Access services](Access-Services#access-elsewhere-in-freeitsm)) |
| **Knowledge** | Recently published articles, overdue reviews |
| **Assets** | Total count, assets not seen in 7+ days — and, when enabled in Asset Settings → Warranty alerts, a red card for assets whose warranty has expired or is expiring soon |
| **Tasks** | Open tasks by status with a total, overdue and due today |
| **Projects** | Live projects off track (named, and linked to the project) and at risk, projects beyond a tolerance, and stages ending in the next 7 days. Health is the portfolio's own. Hidden from anybody who cannot open Projects |
| **Workflows** | Failed or aborted runs, runs that skipped part of their job and left a note (amber, *"N run(s) skipped part of their job and left a note - latest: …"*, linking to the runs that **need a look**, 5.0.0), and webhooks that have stopped delivering. Hidden entirely when Workflows is not in use. With several companies, only the runs for companies you can see (4.1.0) |

Which cards appear, and what each figure counts, is set under **[Watchtower → Settings](Watchtower-Settings)**. Nothing needs configuring — the defaults count everything you have.

## Whose work: Mine, My team, Everyone

A toggle at the top of the dashboard narrows the board to your own responsibilities. It is **remembered per person**, so Watchtower opens the way you left it.

| | What you get |
|---|---|
| **Mine** | work assigned to you |
| **My team** | work assigned to anyone on a team you belong to |
| **Everyone** | the whole installation — **the default**, and what Watchtower has always shown |

Requested by dschipfel in [discussion #58](https://github.com/edmozley/freeitsm/discussions/58): *"users often see entries that are not relevant to their own responsibilities."*

> 🔑 **Everyone stays the default.** Nothing changes for anybody who never touches the toggle. A dashboard that quietly started hiding things would be a worse failure than one that shows too much.

### What narrows, and what cannot

| Card | On Mine / My team |
|---|---|
| **Tickets** | your open tickets, by status, plus high priority and paused too long |
| **Tasks** | your open tasks, by status, plus overdue and due today |
| **Projects** | the projects you manage (or your teams' analysts manage) |
| **Changes** | changes assigned to you |
| **Morning Checks** | the checks routed to you — see below |
| *Service Status, Workflows, Assets, Calendar, Contracts, Knowledge* | **unchanged**, and labelled *everyone* |

Six cards have no owner to narrow to, and each for its own reason:

- **Service status** and **workflows** — a degraded service and a failed rule belong to nobody.
- **Assets** — equipment is assigned to **end users**, not to analysts. They are different records, and an analyst frequently has no end-user account at all, so "my assets" would be empty for most people. An empty card reads as *nothing to worry about*, which is not the same as *this question does not apply to you*.
- **Calendar** — this card shows the **shared team calendar**, which is the same for everybody by design. (Your own scheduled work goes to your real calendar instead — see [Scheduled work in your own calendar](Ticket-Calendar-Sync).)
- **Contracts** and **knowledge** — these do record an owner, but the questions the cards ask are not personal ones. A contract about to expire needs chasing whoever owns it, and an article overdue review is a gap in the library rather than in one person's workload. Narrowing them would hide a renewal from everybody except one person.

> ⚠️ **Unassigned tickets are never narrowed**, on any setting. An unassigned ticket is by definition not yours, so "mine" would report **0 for ever** — and zero there reads as *the queue is clear*, which is the opposite of what an unclaimed pile means. It stays a team-wide figure and the card says so.

### Morning checks are matched through their group

A morning check is routed by putting it in a **group** and pointing that group at a team or a person — not by naming an analyst on the check itself. So **Mine** means: checks assigned to you directly, checks in a group pointed at you, or checks in a group pointed at a team you are in.

> 🔴 This matters more than it sounds. On a normal installation *nothing* sets an analyst directly on a check, so matching on that would tell **every single person** they had no checks to do — on the one card whose entire job is to say otherwise.

### Cards that cannot narrow: keep or hide

Under **Preferences → General** you choose what happens to those six while you are on Mine or My team:

- **Keep showing them** — they stay, marked *everyone*, so a team-wide number is never mistaken for a personal one. **This is the default.**
- **Hide them** — a strictly personal board with nothing on it that is not yours.

Both are reasonable, which is why it is a choice. Keeping them is the default because a degraded service is the last thing that should disappear because somebody switched to their own work.

## Features

- **Colour-coded status dots** (green / amber / red) so the eye is drawn to the right cards
- **Counts every status you have** — rename one, add one, translate one, and the dashboard follows without being told. See [why that took some doing](Configurable-Lookups-Developer-Guide)
- **Says only what it knows** — Morning Checks reports that checks are *completed*, never that they *passed*, because nothing in FreeITSM records which of your statuses is a pass. Name them under [Settings](Watchtower-Settings) and it will say more
- **Auto-refresh** without losing scroll position - every 5 minutes, or 1, 2, 10 or 15 as each person chooses under **Preferences → General → Watchtower refreshes every** *(5.8.0, [discussion #388](https://github.com/edmozley/freeitsm/discussions/388))*. Made for a **screen on the wall**: sign in a user just for it and choose 1 minute - it stays signed in, because every refresh is a request and [the session keep-alive](Issue-107-Signed-Out-While-Still-Working) keeps its clock fresh
- **Click-through** from any card straight into the relevant module pre-filtered to the items it surfaced. *(5.8.0, #388)* **Every number is a link**, and so is each card's icon: a ticket status count opens the ticket list on that status (`tickets/?status_id=3` - All Tickets on that status, its folder opened and lit), the total opens the ticket list, and every other count opens its card's module
- **Single API call** — `api/watchtower/` returns the cross-module aggregation in one round trip so the dashboard loads fast

## Every number opens what it counts *(5.8.0)*

Click a number on a card and the list opens **already filtered to exactly the items that number counted** - the same rules, the same window, the same exclusions - with a removable chip (or the module's own lit folder or banner) saying why the list is short. Remove it and you are back on the normal list. Opening a module without the link changes nothing.

| Card | Number | Opens |
|---|---|---|
| Tickets | a status · open | `tickets/?status_id=<id>` - All Tickets on that status, its folder lit · the ticket list |
| Changes | a status · open | `change-management/?status_id=<id>` (its sidebar row lit) · `?statuses=open` |
| Tasks | a status · open | `tasks/?status_id=<id>` · `?statuses=open` (opens on All tasks for that visit; your saved choice comes back) |
| Assets | not seen in 7 days · warranty ending · lease ending | `asset-management/table.php?stale=7` · `?due=warranty` · `?due=lease` |
| Contracts | ending in 30 / 90 days · notice in 30 days | `contracts/?expiring=30` / `90` · `?notice=30` |
| Software | renewing in 30 / 90 days · notice in 30 days | `software/licences/?expiring=30` / `90` · `?notice=30` |
| Domains | expiring in 30 / 90 days · certificates | `domains/?expiring=30` / `90` · `?ssl=due` |
| Access | reviews overdue · leavers · privileged | `access/reviews.php` · `access/leavers.php` · `access/` |
| Projects | off track · at risk · with dates this week | `projects/?health=red` · `amber` · `?stages=week` |
| Morning Checks, Calendar, totals | | their module |

- **Links use the status's database id, never its name** (Ed, 20 November 2026): a name can be renamed or translated, an id cannot. The page looks the id up; an unknown or retired id opens the list as normal.
- **Mine / My team** travel with the Projects links (`&scope=mine|team`), so the list shows the projects the card counted. The other lists have no matching personal view, so their numbers are the whole team's - as the card says when you are on Everyone.
- **Decided with Ed (20 November 2026):** the Contracts card now counts what the contracts list shows, following the company switcher, as the Domains and Projects cards already did. And the Projects card's *this week* number now counts **projects** with a stage ending or a milestone due in the next 7 days (*Projects with dates this week*) - it used to add up stages and milestones, so one project with two dates counted twice and its link could never match.
- Assets: the warranty and lease rules live once, in `includes/asset_expiry_due.php`, used by both the card and the asset list. *Not seen in 7 days* no longer lists retired assets even when *Show retired* is on - the card never counted them.
- Under **All companies** the asset table shows the selected company only (by design), so there it can list fewer than the card.

Internals - the parameters each list accepts, and how the counts and lists are kept in step: [Every Watchtower number is a link - Developer Guide](Watchtower-Links-Developer-Guide).
## Settings

**[Watchtower → Settings](Watchtower-Settings)** — which cards appear and in what order, which statuses and priorities each count includes, and the *paused too long* threshold.

> ⚠️ **Those settings are installation-wide.** Whoever holds the Watchtower settings permissions (see [Permissions](Watchtower-Settings#permissions)) changes which cards appear, and their order, **for everybody**. Per-analyst card choice is not built yet; the *Mine / My team / Everyone* toggle above and its keep-or-hide preference are the only parts that are personal to you.

**Preferences → General** — your own scope preference, and whether cards that cannot narrow stay visible on Mine.

## Asking AI what needs attention

Through [Talk](Talk) or an AI assistant connected through MCP *(after 6.1.0)*: **"Is anything on fire?"**, **"What needs my attention this morning?"** - `alerts_now` reads out what is red or amber on your Watchtower right now, red first: the same lines as the page and the browser extension (urgent and unassigned tickets, unapproved changes, failed morning checks, services down, overdue tasks, expiring contracts, domains and warranties...). Add "just mine" or "my team" for Watchtower's own switch.

Watchtower counts by your own companies and departments, so this answer is not given to an AI app whose key is limited to some companies, nor in Talk to someone who sees only some companies. See [MCP server](MCP-Server).

## Browser Extension

A Chrome/Edge browser extension shows the same summary in a popup with a badge count for items needing attention. See [Browser Extension](Browser-Extension) for setup, or the [Developer Guide](Browser-Extension-Developer-Guide) for the endpoint it uses.
