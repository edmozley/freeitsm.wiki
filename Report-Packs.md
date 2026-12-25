# Report Packs

**Reporting → Packs** · Requested by **Enrique Cabrera** · 🛠️ How it works underneath: **[Report Packs — Developer Guide](Report-Packs-Developer-Guide)**

A report pack is a multi-page document you design once — a cover, headings, charts, tables and your own commentary — and export as a PDF - or as PowerPoint slides - for whatever period you choose. The monthly service report stops being an afternoon of screenshots: pick the period, read the figures, write the summary, export.

The designer works like a word processor. There is a ribbon along the top, real pages with rulers in the middle, a list of blocks to drag in on the left and the properties of whatever you have selected on the right. What you see on the pages is exactly what goes into the PDF — the same line breaks, the same page breaks.

---

## Making one

1. Open **Reporting → Packs** and press **New**.
2. Give it a name. It starts with a header showing your logo, the report's name and its dates, and a **Summary** heading with a paragraph to fill in.
3. Drag blocks in from the left.
4. Press **Save** (Ctrl+S) and **Export PDF** (Ctrl+P).

**Copy** makes your own copy of any pack you can open — including one somebody has shared with you to view only.

---

## Adding blocks

The **Blocks** list on the left holds everything you can put in a pack. Type in the search box to narrow it (*uptime*, *licences*, *priority*…), and point at a block to see a **preview with your real figures** before you use it.

- **Drag** a block onto the page. A line shows where it will land.
- Drop it on the **left or right edge** of another block to put them **side by side**. If the row is full, room is made.
- **Double-click** a block in the list to add it after the selected block.

**SLA compliance** *(after 7.3.0)* is one of the ticket blocks: the share of response and resolution targets met by the tickets closed in the period, by priority, team or month - see [SLA Management](SLA-Management#reporting-sla-compliance).

Pages are a grid of 12 columns. Blocks sit side by side until a row's 12 columns are used — two half-width charts, three thirds, a two-thirds table beside a third-width chart.

| To… | Do this |
|---|---|
| Change a block's width | Drag the handle on its side, or use **Layout → Arrange**, or the **Width** buttons in Properties |
| Change a chart's height | Drag the handle under it, or set **Height** in Properties |
| Move a block | Drag it, or **Alt+↑ / Alt+↓** |
| Keep a block below, not beside, the one before | Tick **Start a new row** |
| Start a section on a new page | Select its heading and tick **Start on a new page** |
| Change what a chart shows | Select it — **Group by**, **Chart type**, **Most shown** and so on are in Properties |

Right-click any block for cut, copy, paste, duplicate, move, width and delete.

### What's in the list

| Area | Blocks |
|---|---|
| **Tickets** | Ticket summary · tickets over time · by status, priority, category, analyst, team, department, origin - or the **requester's department** *(after 5.19.0, [discussion #382](https://github.com/edmozley/freeitsm/discussions/382))*: the department People holds for whoever raised each ticket, typed in or brought in from Entra / AD / LDAP, as against *Department* (the service desk department a ticket is filed in) · a list of the period's tickets |
| **Service Status** | Service uptime with a bar for every day and the incidents under each service · uptime table · incident log (every update, with its comment) · incident summary · headline figures |
| **Software** | By publisher · most installed applications · licences and renewals · headline figures |
| **Assets and Intune** | By type, operating system or status · warranties and leases ending · **assets retired in the period** (type, serial, date and reason - the list for a transfer of equipment) · **assets by age** and **assets older than N years** *(from the purchase date, [discussion #314](https://github.com/edmozley/freeitsm/discussions/314))* *(4.5.0)* · **assets and their tickets** *(5.2.0)*: a summary (tickets that name an asset and their share of all tickets, assets with tickets, the busiest asset), **Assets with the most tickets** (choose how many), **Every asset with tickets**, and charts of those tickets by **model**, **asset type**, **manufacturer**, **location** or the **ticket's category** - each for tickets created, closed or open in the period, counting only tickets you could open, and needing Tickets as well as Assets ([how they work](Report-Packs-Asset-Tickets-Developer-Guide)) · Intune compliance, operating systems and encryption · headline figures |
| **Change Management** *(4.5.0)* | Changes by status, type or risk (also priority and impact, under **Group by**) · a list of the period's changes - reference, title, type, status, risk, who has it and when it is scheduled. **Changes** in Properties picks *raised in the period* or *scheduled in the period*. A change records no completion date, so a status chart shows the period's changes as they stand now |
| **Projects** | Project summary · project health (a doughnut in green, amber and red) · project status table · milestones in the period · top project risks |
| **Starters & leavers** *(5.2.0)* | Starters & leavers summary · a chart of the period's cases by starter / mover / leaver, status or template · a list of the period's cases with their progress · overdue steps now - see [below](#the-starters--leavers-blocks-520) |
| **Morning Checks** *(5.11.0)* | Morning Checks summary (per check, days at each status and days not checked) · the days that need a look, with their notes · a chart by status - see [below](#the-morning-checks-blocks-5110) |
| **LMS** *(6.5.0)* | **Policy acceptance** - each [policy](LMS#policies): the version in force and how many have accepted it, must accept again, have not yet and are overdue · **Who has not accepted** - everyone outstanding on each policy, with their deadline. Today, not the period; the same figures as the policy's own page |
| **Purchase orders** *(7.0.0)* | Purchase order summary · spend by supplier, cost centre or month (one currency per chart) · how long approvals take · the period's purchase orders - see [below](#the-purchase-orders-blocks-71-cost-centres) |
| **Logistics** *(22 Dec 2026)* | Logistics summary · courier performance · shipments by purpose or direction · shipments over time · delivery times · a list of shipments - see [below](#the-logistics-blocks) |
| **Layout** | Heading · text box · line · space · page break |

A block can be turned into its neighbour without starting again: *Tickets by status* becomes *by priority* by changing **Group by**, and a doughnut becomes a bar chart by changing **Chart type**.

Software, asset and Intune figures show the inventory **as it is now**, not as it was during the period — the block says so under its title. [Retired assets](Assets#retired-assets-450) are left out of every asset figure; the *Retired assets* block is the one that lists them.

### The Projects blocks

For the monthly board pack. Health is worked out exactly as the [Projects](Projects) portfolio works it out, so a pack never shows a project green that its own page shows red.

| Block | What it shows | The period |
|---|---|---|
| **Project summary** | Live projects; how many are on track, at risk and off track; stages ending in the period | health tiles are **now**; stages ending are **in the period** |
| **Project health** | Live projects by health, in green, amber and red | now |
| **Project status** | One row per project: health pill, progress (`60% (12/20)`), current stage, target date, project manager, and a *Why:* line - the health note, or *Beyond a tolerance* | now |
| **Project milestones** | Every stage end and target finish **inside the period**, marked **Done**, **Missed** (passed and not closed) or **Due** | in the period |
| **Project costs by account** *(5.1.0)* | Planned, actual and forecast costs and income per [chart-of-accounts](Chart-of-Accounts) account, added up across the chosen projects - the same figures as each project's [Budget tab](Projects#costs-and-income-by-account-510), one set of rows per currency; options: which projects, live or all, an Hours column | now |
| **Project timeline (Gantt)** *(5.14.0)* | Each project as a bar from its start to its finish in its health colour, its **milestones** as small squares (green done, red missed, purple due) and a red line at **today**. **Show**: projects only, projects and their stages (coloured planned, active, finished), or projects, stages and tasks (green done, red overdue). **Dates shown**: fit to the projects (whole months, quarters beyond two years, at most five years), or the pack's own period. Long timelines run onto the next page with the months repeated. A project with no dates says so | now |
| **Top project risks** | The highest-scoring open risks, with a coloured score (15+ red, 8+ amber), the probability and impact words, the owner and the response plan | now |

Each has a **Projects** option: tick the ones to include, or leave them all unticked for every project in the pack's company. Project status can also show **all** projects, including on hold and closed, rather than only live ones, and its project manager column and *Why:* line can be switched off.

A pack shared with somebody who cannot open Projects shows them a placeholder in place of these blocks, never the figures.

### The Starters & leavers blocks *(5.2.0)*

For HR and the IT manager's monthly pack: who joined, moved and left, whether they were ready on the day, and what is late. Asked for in [#324](https://github.com/edmozley/freeitsm/issues/324).

A case is **in the period when its date is** - the first day, move date or last day - not when it was opened, so *Starters this month* means the people starting this month. Progress is counted from the case's steps in [Tasks](Starters-and-Leavers), exactly as the Starters & leavers register counts it.

| Block | What it shows | The period |
|---|---|---|
| **Starters & leavers summary** | Starters, movers and leavers dated in the period · **Ready on the day** - of the period's cases whose date has come, the share with every step done by the end of that day (`67%`, *2 of 3 with every step done by their date*) · open cases · steps overdue | starters, movers, leavers and ready are **in the period**; open and overdue are **now** |
| **Starters & leavers chart** | The period's cases by **starter, mover or leaver**, by **status** or by **template** (*Group by*) | in the period |
| **Starters & leavers list** | One row per case: person (with job title and template underneath), starter / mover / leaver, date, progress (`50% (1/2)`), status and owner; options: which cases, *Open only*, the owner column | in the period |
| **Overdue starter and leaver steps** | Every step of an **open** case that is past its due date: whose case, the step, who it is with, when it was due and how many days late (amber, red after a week) | now |

Cancelled cases are left out of everything except the chart grouped by status. A case with no steps is not counted for *Ready on the day* either way. A pack shared with somebody who cannot open Starters & leavers shows them a placeholder in place of these blocks. How they work: [Starters & leavers blocks - Developer Guide](Report-Packs-Starters-Blocks-Developer-Guide).

### The Morning Checks blocks *(5.11.0)*

The week's or the month's [Morning Checks](Morning-Checks) in a pack - the page's own **Save to PDF** prints one day. Pick the pack's period (*Last week*, *Last month*...) and these three blocks cover it. Asked for by a supporter of the project.

| Block | What it shows |
|---|---|
| **Morning Checks summary** | One row per check (with its group, which *Show the group* can hide): how many days it was given each status - a column per status, in your statuses' own names - and **Not checked**, the days it was due that nobody recorded |
| **Morning Checks exceptions** | The days that need a look: every result whose status **asks for notes** (Amber and Red, as shipped), oldest first, with the notes and who set it, and - unless *Include days nobody checked* is unticked - the days missed |
| **Morning Checks by status** | The period as a chart by status, each slice in that status's own colour, with *Not checked* in grey |

**Which days count.** Only the days each check was **due** - its [schedule](Morning-Checks#schedules-580): every day, weekdays, a weekly day or a monthly date - from the day the check was made, **up to today**. A result recorded on a day the check was not due still counts (a weekly check done a day late is better counted than not). A check switched off keeps its results in the period, but its empty days are not held against it; one switched off with nothing in the period is left out.

**What is an exception** is your own answer, not a colour guessed by the pack: a status that asks for notes when it is picked (**Settings -> Statuses**) is one that needs explaining, so it is listed.

Morning Checks are not split by company, so the pack's company does not narrow them.

### The Knowledge blocks *(after 5.19.0, [#470](https://github.com/edmozley/freeitsm/issues/470))*

How the knowledge base is used and looked after, without opening articles one by one. Asked for by @Dr4inder.

| Block | What it shows |
|---|---|
| **Knowledge summary** | Published articles now; **reads** in the period and how many were by **portal readers**; articles **written** in the period; **overdue reviews**; articles with **no owner** |
| **Most read articles** | The articles read most in the period, with **analysts** and **portal** readers in their own columns |
| **Articles nobody read** | Published articles not read in the period - candidates for archiving or merging - with when each was last read, last changed, and who owns it |
| **Overdue reviews and no owner** | Articles whose review date has passed, or that have no owner (*Show* picks one or both) |
| **Articles written and changed** | Every article written or changed in the period, with who did it and when |
| **Use in tickets and feedback** | Each article's tickets in the period (sent in replies or linked on tickets - [#467](Knowledge#used-in-tickets-after-5190-467)), its **helpful** percentage and its **open outdated reports** ([#468](Knowledge#feedback-after-5190-468)) |

- **A reader counts once a day per article** - the Knowledge log records each analyst or signed-in portal reader once a day.
- **Only what the reader may open.** Every block works only over articles the person reading the pack may open - folder permissions, access lists and company - so a shared pack never shows, or counts, an article its reader could not open.
- **Company:** Knowledge's own rule - the pack's company means its articles plus the shared ones.
- Each block has an **Audience** option (any, internal, customers, public).
- *Not built:* portal deflection (how often a suggested article ended a new-ticket form without a ticket) - the suggestions are not logged yet, so it needs a small log first.

### The Problem Management blocks *(after 5.19.0, [#514](https://github.com/edmozley/freeitsm/issues/514))*

The monthly problem review in a pack. Asked for by @Dr4inder.

| Block | What it shows |
|---|---|
| **Problem summary** | Open problems **now**; problems **opened** and **closed** in the period; open **known errors**; the **oldest** open problem and the **median** age of the open ones, in days |
| **Open problems by status** / **by priority** | The problems open now as a chart, in your statuses' (or priorities') own colours |
| **Known errors** | The open known errors, oldest first, each with its workaround and how many days it has been open |
| **Problem list** | The problems opened in the period - or, with the option, closed in it - with status, priority, who has it, and both dates |
| **Problems with most tickets** | The problems that had the most tickets linked to them **in the period**, with each one's total beside it |
| **Problems without a root cause** | Open problems older than a number of days you choose (30 to start with) that still have no root cause |

**Now or in the period.** Open, known error and root cause are as they are **when the pack is run**: a problem records when it closed, but not when it became a known error or got its root cause, so "as at the end of last month" cannot be rebuilt for those. Opened, closed and *tickets in the period* use the period. The pack's company applies to every block.

---

### The Purchase orders blocks *(7.1: cost centres)*

The Purchase orders blocks - the period's figures, spend by supplier, cost centre, category or month, how long approvals took, and the list of the period's POs - each have a **Cost centres** setting in **Properties**:

| Cost centres | Shows |
|---|---|
| **Every purchase order** | All of them (the default, as before) |
| **Only the ticked cost centres** | The orders on the cost centres ticked under **Cost centres to include**, and on the cost centres beneath them |
| **Only orders with no cost centre** | The orders still waiting to be given one |

So a team can be sent a pack of **only its own** orders - Research its cost centres, Controlling the orders with no cost centre. *Only the ticked cost centres* with nothing ticked shows **nothing**, never everything, so a team's pack can never widen by accident. See [Cost centres - Observers](Cost-Centres#observers-71).

![A pack limited to two cost centres](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/report-pack-po-cost-centres.png)

### The Logistics blocks

For anyone with the [Logistics](Logistics) module. Every block counts the same way, so two blocks in one pack never disagree:

- **Created** and **Closed** in the period go by when it happened; **Dispatched** and **Arrived** by their dates.
- **Arrived** = the date the courier delivered it, or the date it was received when it was handed over in person (never delivered).
- **Late** = arrived after its **Expected** date. Only shipments that had an Expected date are judged, shown as *2 / 3* (2 late of 3 judged) - so fill in Expected if courier performance matters to you.
- **Days to arrive** = calendar days from dispatched to arrived (couriers work weekends).

| Block | Shows | Counted |
|---|---|---|
| **Logistics summary** | Created · dispatched · arrived · closed · late · average days to arrive · **in exception now** | in the period, except *in exception now* |
| **Courier performance** | One row per courier service: shipments dispatched, how many have arrived, late, in exception now, average days | shipments dispatched in the period |
| **Shipments by purpose** | Each purpose with its direction (*New joiner (Out)*), or **Group by** Direction | created in the period |
| **Shipments over time** | Per day, week or month, one series each for Out, In and Transfer | created in the period |
| **Delivery times** | Each shipment that arrived: courier, dispatched, arrived, days, Expected, on time or late | arrived in the period |
| **Shipments** | A list - **Which shipments**: created in the period, or what stands **now** (open, in delivery exception, past the expected date) | as chosen |

How they work: [Logistics - Developer Guide](Logistics-Developer-Guide#10-report-pack-blocks).

## Writing and formatting

**Double-click** a text box to type on the page. The **Home** tab then works on what you are writing:

- **Font** — size, **bold**, *italic*, underline, strikethrough, text colour, highlight, clear formatting
- **Paragraph** — bullets, numbering, indent, alignment (left, centre, right, justified)
- **Styles** — Normal, Heading 1, Heading 2, Heading 3

Click anywhere off the text, or press **Esc**, when you have finished. Pasted text arrives without its old formatting, so a report keeps its own look.

### Header, footer and cover

**Double-click** the top or bottom of any page to edit the header or footer, or the cover page to edit the cover. They work like a text box, plus **Insert → Fields**:

| Field | Shows |
|---|---|
| Page number / Number of pages | *Page 3 of 12* |
| Start of period / End of period | The period's dates, in your date format |
| Today's date | The day the PDF was made |
| Report title | The pack's name |
| Company | The company the pack is reporting on |

**Insert → Logo** puts your company logo (System → Branding) wherever the cursor is.

Switch the **Cover page** and a **Contents** page on from the **Insert** tab. The contents list every heading marked **Show in the contents**, with the page each one starts on. In Properties, with nothing selected, you can choose whether the header appears on the first page and whether a line runs under the header or above the footer.

---

## The period and the company

The **Data** tab sets what the whole pack is about:

- **Period** — today, yesterday, this or last week, month, quarter or year, the last 7, 30 or 90 days, the last 12 months, or your own dates.
- **Company** — if you work with several companies: the one you are working in, all of them, or one in particular.

Every block uses it, and the header's dates follow it. "Last month" means *your* last month — the period runs from midnight to midnight in your own timezone.

**Refresh** fetches the figures again.

---

## Page setup and design

- **Layout** — paper size (A4, Letter, Legal, A3), portrait or landscape, and margins (Normal, Narrow, Wide, or your own in Properties).
- **Design** — the font (Helvetica, Times or Courier), the text size, the colours of headings, accents and table headers, the chart colours, and striped table rows.

---

## Sharing

A pack is **private** until you share it. On the Report Packs list, press **Share** and add:

| Who | Means |
|---|---|
| **Analyst** | One person |
| **Team** | Everyone in the team, now and later |
| **Department** | Everyone whose profile has that department, however it is spelt |

Each can **view** or **edit**.

- **View** — open it, change the period to look at a different month, and export it. They cannot change the design (they can **Copy** it to make their own).
- **Edit** — change it too. If two people edit at once, the second to save is told who saved first and can reload or save theirs over it — nobody's work disappears silently.

Only the owner can share or delete a pack.

> 🔒 **Everybody sees a pack with their own access.** A block from a module somebody has not been given shows them a note instead of figures, and they only see the companies they work with. Sharing a pack never shows anybody data they could not already see.

---

## Exporting

**Export PDF** makes the document exactly as the pages look on screen. The text is real text — you can search it and copy from it. Long tables, incident logs and uptime lists continue onto the next page with their column headings repeated, and a heading never sits alone at the bottom of a page.

The file is named after the pack and the period, for example *Monthly service report - 01.09.2026 to 30.09.2026.pdf*.

> ⚠️ The PDF prints every language FreeITSM ships - Polish, Russian, Greek, Hindi, Tamil and the rest. Chinese, Japanese and Korean show on screen but not in the PDF, and the status bar warns you when a pack contains any. The PowerPoint file has no such limit (below).

**PowerPoint**, beside Export PDF, saves the same pages as slides - see the next section.

---

## Slide decks and PowerPoint

*(6.5.0 - [design](Report-Pack-Slides-Design))*

A report pack can also be a **slide deck**: the same blocks, period and sharing as any pack, laid out on 16:9 slides and exported to PowerPoint - for the monthly service review, or the deck for management.

### Making a deck

**New**, then **Make → A slide deck**, and how many slides (the title slide included). You can add or remove slides later.

![The New report pack dialog with Make set to A slide deck and 6 slides](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/slides-new-deck.png)

The deck starts with a **title slide** - your logo, the deck's name and the period - and a titled slide for each of the rest (*Slide 2*, *Slide 3*...), with your logo in the corner and the slide number at the foot. They are the ordinary cover, header and footer, so you change them as on any pack.

Each title at the top level starts a new slide. Drag blocks onto a slide as onto any page - two charts side by side, a table, a row of figures. **A block that does not fit moves to the next slide**, as it would onto the next page, so keep a slide to one or two things.

**Layout → Size → Slide (16:9)** turns any existing pack into slides, and back again.

![A slide in the designer: its title, a sentence of commentary and two charts side by side](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/slides-designer.png)

### Colour schemes

**Design → Schemes** sets the heading, accent and table colours and the chart colours together: **Navy** (the usual), **Ocean**, **Forest**, **Sunset**, **Graphite** or **Vivid**. You can still change any colour on its own afterwards - a scheme is a starting point.

![The Schemes group on the Design tab, with Ocean chosen](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/slides-schemes.png)

Charts that use FreeITSM's own colours - statuses and priorities - keep them whatever the scheme.

### Export PowerPoint

**PowerPoint**, at the top right beside Export PDF, saves every page as a slide - a document's pages too.

- The slides **match what you see in the designer**, line for line.
- The **text is real PowerPoint text** - change a word, restyle a heading, translate it. Tables and figure tiles are shapes; **charts are pictures**.
- **Every language shows**, Chinese, Japanese and Korean included, because PowerPoint uses the fonts on the computer it is opened on.
- The file is named like the PDF: *Monthly service review - 01.11.2026 to 30.11.2026.pptx*.

| The title slide in PowerPoint | A slide of charts in PowerPoint |
|---|---|
| ![The title slide as PowerPoint draws it: logo, name and period](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/slides-pptx-title.png) | ![Two charts on a slide as PowerPoint draws it](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/slides-pptx-charts.png) |

### Ask AI to fill the slides

When Reporting AI is set up (an administrator does it on **Reporting → Settings**), **Home → Ask AI** opens a box for each slide. Say what it should show - *"ticket volumes by priority and status, with a sentence on what stands out"*, *"service uptime for the month"* - and press **Build**.

![The Ask AI dialog with a request typed for each of three slides](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/slides-ask-ai.png)

For each slide the AI picks **blocks from the ones you have access to**, decides how wide each should be, gives the slide a title and writes a short commentary from the blocks' figures.

- **It never makes up a number.** The charts and tables it places are ordinary blocks, worked out by FreeITSM every time the deck is opened - so next month the same deck shows next month's figures. The commentary is written only from figures FreeITSM gave it.
- **It never sees what is inside a table** - ticket subjects, names, what requesters wrote. It is told a table's columns and how many rows it has, and that is all.
- What it puts on a slide **replaces what was there**. **Undo** takes it back, a slide at a time.
- The commentary is written **for the period at the time**. Change the period later and the charts change; the sentence does not - read it again, or ask again.

---

## Shortcuts

| Keys | Does |
|---|---|
| Ctrl+S | Save |
| Ctrl+P | Export the PDF |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Ctrl+C, Ctrl+X, Ctrl+V | Copy, cut and paste the selected block — also between packs |
| Ctrl+D | Duplicate the selected block |
| Delete | Delete the selected block |
| ↑ / ↓ | Select the previous or next block |
| Alt+↑ / Alt+↓ | Move the selected block |
| Enter | Edit the selected text |
| Ctrl + mouse wheel | Zoom |

---

## Asking AI which packs there are

Through [Talk](Talk) or an AI assistant connected through MCP *(after 6.1.0)*: **"What report packs do we have?"**, **"Is there a pack about SLAs?"** - `report_packs` lists the packs you can open (yours and those shared with you), with the description, owner and when each last changed. It does not run a pack or read its figures - open it in Reporting for that. See [MCP server](MCP-Server).

## Related pages

- [Slide decks, PowerPoint and Ask AI - Developer Guide](Report-Pack-Slides-Developer-Guide)

- [Report Packs — Developer Guide](Report-Packs-Developer-Guide)
- [Reporting](Reporting)
- [Reporting on your own data](Reporting-On-Your-Data) - Excel, Power BI or SQL over read-only reporting views, for what Report Packs don't cover
- [Service Status](Service-Status)
