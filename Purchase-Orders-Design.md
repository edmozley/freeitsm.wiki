# 🧾 Purchase orders - design

**Status: AGREED** (18 Dec 2026) - **all four stages are BUILT** - 1 (records), 2 (approvals), 3 (issued POs, budgets, tax) and 4 (the PO assistant) - and ship in 7.0.0 (19 Dec 2026): see [Purchase orders](Purchase-Orders), the [developer guide](Purchase-Orders-Developer-Guide), the [approvals developer guide](Purchase-Orders-Approvals-Developer-Guide), the [stage 3 developer guide](Purchase-Orders-Stage-3-Developer-Guide) and the [stage 4 developer guide](Purchase-Orders-Stage-4-Developer-Guide). For [discussion #559](https://github.com/edmozley/freeitsm/discussions/559), raised by @acelr22, with @Shadowtech87's related [discussion #533](https://github.com/edmozley/freeitsm/discussions/533) (an IT budget).

## The request, in short

Purchase orders arrive from suppliers and other organisations. Today they live in email and shared folders. @acelr22 wants one internal place where:

1. the secretary **registers** each PO (its details, the original PDF and the supporting paperwork);
2. it goes through an **approval chain** (supervisor, then manager), with email notices and a **sign-off** at each step;
3. everyone can see **where every PO stands** (Received, Registered, Awaiting documentation, Awaiting supervisor approval, Awaiting manager approval, Returned for corrections, Rejected, Fully approved, Archived);
4. **months or years later**, the original, every supporting paper, the signed copy and the full history can be found and downloaded, without digging through email.

Keep the first version simple: records, approvals, sign-offs and tracking, not a procurement platform. @Shadowtech87 points out the other side of the same thing: POs an IT department **issues**, against a yearly budget (#533).

## Where it lives: its own module

**A new module, *Purchase orders*,** with its own permissions, number sequence, list and dashboard. A PO has its own lifecycle and its own day-to-day user (the person who registers them), which fits neither Tickets nor Contracts. It is built mostly from parts FreeITSM already has:

| Need | What it reuses |
|---|---|
| Who the PO is from or to | **Suppliers** from Contracts - the same supplier record its contract uses; a PO can name the contract it is under |
| The approval chain | The **approval-steps rules** of catalogue requests: ordered steps, a named person or a team, the manager, a cost centre's owner, "Only when" conditions (e.g. *total over 5,000*), deputies, the fallback, *Stuck*, nobody approves their own. Today that code is written around form requests (`form_submissions`); it is extracted so a PO can use the same rules, not copied |
| Who is waiting on whom | The **bell and email** notices, **Watchtower** (*POs waiting on you*), **Report Packs** |
| Something happening | **Workflow triggers** (*a PO was registered / approved / rejected*) |
| Who did what, when | The **audit-trail** pattern used by Access and Contracts |
| Which budget | **Cost centres** (System -> Cost Centres) - the link #533 will build on |

**Closest to ITIL:** ITIL 4 puts this under *supplier management* and *service financial management*. That is why it sits beside Contracts and shares its suppliers.

## The documents: kept in Files

The heart of the request is **records management**, and that is what the Files module already does:

| Need | Files |
|---|---|
| Every version kept, with its SHA-256 fingerprint | ✅ |
| Who opened, viewed or downloaded each file, and every refusal, on the audit trail | ✅ |
| View only and watermarks | ✅ |
| Any size; S3-compatible storage; offline copies; the recycle bin | ✅ |

So a PO's paperwork goes in **Files**, not a separate document store. Each PO gets a folder (`Purchase orders / 2026 / PO-2026-0042`), shown on the PO record as its documents, with the original PDF marked as **the original** so it cannot be replaced, only added to.

### The new piece: a module-managed folder

Files' rule is *private until shared*: people share folders with people, and administrators are not let in automatically. PO documents must follow the **PO module's** permissions instead - whoever may see the PO sees its papers, and nobody else. So Files gains one concept:

- **A module-managed folder** is created and owned by a module (here Purchase orders).
- **Who may open it comes from that module's permissions**, worked out at each access, never stored as shares - and it **cannot be shared by hand**, so nothing leaks around the module's rules.
- Everything else in Files still applies inside it: versions, the audit trail, view only, watermarks, storage.

This is the security-sensitive part of the design, and it is reusable: Contracts could keep its documents the same way later.

**Not in this:** moving the other stores (ticket attachments, change attachments, the Documents panel) into Files. They work, and moving them is the step-by-step work of [Choosing where FreeITSM keeps its files](File-Storage-Locations-Design). New modules use Files; old stores move only when there is a reason.

## Sign-offs, not legal e-signatures

Each approval is a **recorded sign-off**: who, when, from which IP address, their **typed name** and an optional note. When the last step is approved, FreeITSM generates a **signed approval page** (PDF) - the PO's details and every sign-off - and adds it to the PO's folder beside the original. "Download the fully signed documentation" is then the original plus that page.

This is **not** a legally qualified electronic signature (DocuSign or eIDAS-grade). The design says so plainly, so nobody assumes it is. A connector to a signing service could come later if anyone needs one.

## The shape

**A PO record:** an automatic internal number (`PO-2026-0042`, the format a setting), **direction** (*received* or *issued* - see below), the other party (a **supplier**, a **customer**, or a **one-off organisation** named on the PO itself - @acelr22 - with a quick *add new* supplier from the PO form), their own PO number, the date, a title, a total and currency, **optional line items** (description, quantity, unit price - the total is then added up from them), an optional cost centre and contract, notes, its status, its documents, its approval chain and its history.

**Numbering** uses the **project numbering builder** (6.4.0, Projects -> Settings -> Numbering), made into one shared engine for Projects and Purchase orders rather than copied: parts you build the number from - fixed text, your own **lists with codes** (Division IT/HR/OPS - each PO picks a value), the year, a counter of N digits - joined by a separator; **one counter per combination and year** (resets each January without a midnight job); **issued once, never renumbered**; claimed atomically so two POs saved together never share a number. POs add one built-in part: the **direction**, with your own codes (e.g. RCV/ISS), so `PO-ISS-IT-2026-0042` tells you which way it went. Default `PO-2026-0042` (fixed text, year, four-digit counter, yearly). The same engine later names budgets (#533). It also covers @Shadowtech87's asset-tag comparison: everything asset tags offer (a code, the year, a counter, yearly reset) is a subset of it.

**Line items** are in the record from day one but optional (a setting): a team that only needs a total never sees them. Later stages can turn a line into an asset or consumable stock (a laptop into Assets, ten mice into Consumables) - not in stage 1.

**Statuses:** seeded with @acelr22's nine. Each status has a fixed **meaning** the module acts on (new, waiting for documents, in approval, returned, rejected, approved, archived), like ticket statuses - so you can rename them and add your own without breaking reports.

**Returned for corrections:** an approver can send a PO back with a reason. It goes to whoever registered it, who fixes it and sends it on. By default the chain carries on from the step that returned it; a setting makes it start again from the first step instead.

**Screens:**

- **The dashboard** (stage 1, @acelr22): tiles for total POs received, awaiting registration or documentation, awaiting supervisor approval, awaiting manager approval, returned for corrections, **overdue** (waiting longer than a set number of days in a waiting status - a setting, default 5 working days) and fully approved. Each tile opens the list filtered to it. Counts follow the statuses' stages, so renamed or added statuses still land in the right tile.

- **The list** - every PO with its status, who it is waiting on and for how long, with filters (status, supplier, waiting on me, date range) and full search: number, supplier, their PO number, title, notes.
- **A PO's page** - details, documents, the approval chain with its sign-offs, and the history.
- **Waiting for me** - for approvers. Staff decide in FreeITSM; people without an analyst account decide on the portal's **Approvals** page, as catalogue requests do today. Both work from the start - no choice to make.
- **Settings** - number format, statuses, approval chains, who is told, retention.

**Received and issued:** stage 1 keeps records of **both** - a PO someone sent you, and a PO you issued - because the record carries `direction` from day one. Approving POs before they are issued, and budgets, come in stage 3 (#533).

## Joined up with the rest of FreeITSM

*Added 18 Dec 2026 at Ed's request: a PO is most useful for what it connects to.* Every link respects both modules' permissions and company scope - a link never shows a record the viewer could not open.

| Where | What it does | Stage |
|---|---|---|
| **Contracts** | A PO can name the contract it is bought under; the contract's page lists its POs and **spend so far against the contract value** | 1 |
| **Suppliers and customers** | The supplier's (or customer's) page lists its POs and total spend by year | 1 |
| **Cost centres** | A PO names its cost centre; the cost centre shows its POs - the base #533's budgets build on | 1 (list), 3 (budgets) |
| **Tickets** | Link a PO to the ticket that asked for the purchase (a new starter's laptop); the ticket shows "PO-2026-0042 - Fully approved", and the PO shows the ticket | 1 |
| **Changes and Projects** | A change or project lists the POs bought for it; a project's costs include them | 1 (links), later (project costs) |
| **Assets** | An asset records the PO it was bought on; the PO lists the assets it bought. Stage 3 creates assets from line items | 1 (links), 3 (create from lines) |
| **Consumables** | A delivery into stock names the PO it came on; the PO lists its deliveries (what arrived, into which store, when) - "did we receive what we ordered?". Stage 3 books line items into stock in one click | 1 (links), 3 (from lines) |
| **Software** | A licence records the PO it was bought on, beside the contract it already names | 1 |
| **Calendar** | An expected delivery date, and POs waiting too long, on the calendar | 2 |
| **Watchtower** | *POs waiting on me*, *POs stuck*, *spend this month* cards | 2 |
| **Reporting** | Report Pack sections: spend by supplier, by cost centre and by month; how long approvals take | 2 |
| **Workflows** | Triggers (a PO was registered / approved / rejected / returned) and actions (set PO status, link to ticket) | 2 |
| **Search** | Global search and Ctrl+K find POs by number, their number, supplier, title and line text; recent items and hover previews | 1 |
| **Files** | Each PO's documents, in its module-managed folder | 1 |
| **REST API v1** | `/purchase-orders`: list with filters, get, create, update, lines, links and documents list, in the OpenAPI spec | 1 |
| **AI (MCP, Talk, the help assistant)** | Read tools so you can ask: *"what did we spend with Dell this year?"*, *"which POs are waiting for approval and on whom?"*, *"show the PO for the new starter's laptop"*, *"how much is left on the Microsoft contract?"* - each answer limited to the POs the person may see. Writing a PO through the AI waits until approvals exist, and then only with a confirmation | 1 (read), later (write) |

**The AI tools** follow FreeITSM's AI rule - tools first, screens and voice are just doors ([How AI fits together](How-AI-Fits-Together)): `search_purchase_orders` (filters: supplier, status, direction, cost centre, dates, text), `get_purchase_order` (with lines, links and sign-offs), and `purchase_order_spend` (totals grouped by supplier, cost centre, contract or month). They use the same service as the screens and the REST API, so they can never see more than the person asking.

## Added after a checklist review (18 Dec 2026)

*I checked the design against a 30-point list of what a good purchase order system should do. Most points were already built or planned; these were missing, and are added here with their stage.*

| Addition | What it does | Stage | Why |
|---|---|---|---|
| **A category on every PO** | A category (hardware, software, services... - your own list, like ticket categories) on the record, in the list's filters and in spend reports | 2 | The approval chains already choose a chain "by category", but the PO had nowhere to hold one. Small, and it closes a gap in the design itself |
| **Budget check and over-budget warning** | When a PO names a cost centre with a budget, the form shows what is committed, spent and left; going over **warns** by default, or **blocks** if a setting says so | 3 | The heart of #533's budgets - the design said "committed against budgets" but never what happens when a PO goes over |
| **A PDF of an issued PO, emailed to the supplier** | For POs you issue: a PDF with your logo, the lines, the total and your terms, added to the PO's folder and sent to the supplier's contact from FreeITSM (sent through the email module, on the PO's history) | 3 | Without it an issued PO has to be retyped in a word processor. Belongs with approving POs before they are issued |
| **VAT and tax** | Net, tax rate and gross - per line when line items are on, on the total otherwise; tax rates are a list in Settings | 3 | Anyone reconciling with finance needs net and gross apart, and the issued PDF needs them |
| **Received quantity per line** *(optional)* | Each line records how many have arrived, so "ordered 10, received 6" shows on the PO and partial deliveries are visible | 3, optional | Useful for partial deliveries without bringing in invoices; only matters to teams that use line items, so built only if asked for |

**Later, if asked:** standing and recurring POs (one PO with an end date and several deliveries, with an "expiring soon" notice). Most IT teams cover this with a contract, and Contracts already has renewal reminders - so it is written down, not planned.

## Stage 2 - how approvals are built (decided 19 Dec 2026)

*Decided by Ed on 19 Dec 2026, before any stage 2 code was written. Stage 2 ships in 7.0.0 with stage 1 - the release waits for it. This section is the reference for "why are PO approvals built this way?" - read it before changing them, or before giving another module approvals.*

### The choice: share the rules, keep a record of their own

The design above said the catalogue's approval-steps rules would be "extracted so a PO can use the same rules, not copied". Reading the catalogue engine showed two ways to do that:

| Option | What it means | Picked |
|---|---|---|
| **A. Share the rules, own record** | POs use the same step rules and the same way of finding who decides, through shared functions; where a PO's approval *stands* (its steps, votes, sign-offs) is kept in new tables of its own | ✅ |
| B. One fully generic engine | Rework the catalogue engine (about 2,300 lines in `includes/catalogue_approvals.php`, `catalogue_approval_steps.php`, `catalogue_approval_people.php`) so it runs on any record | |

**Why A:** the catalogue engine is built on the request row itself - each `form_submissions` row carries its current step's policy, its round, its step snapshot, and votes go in `form_submission_votes` and history in `form_submission_approval_events`. Making that generic means touching every catalogue approval path (decide, Stuck, Move, Override, Remind, the portal, deputies, cancel), on installs that use it every day. Option A gives POs the same behaviour at a fraction of the risk and time.

**The danger with A, and how it is designed out:** the risk was being boxed in - a second approval engine that drifts from the first, or a PO-only design the next module has to copy. Ed asked about it before anything was built; these eight rules are the answer, and they are part of the decision:

| # | Risk | Rule |
|---|---|---|
| 1 | Approvals built only for POs, so the next module (issued POs and budgets in stage 3, maybe contracts or changes later) has to copy them | **The new record is generic from day one.** Its tables are keyed by *what is being approved* - a subject type and id (`purchase_order`, 42) - not by `purchase_order_id`. Only POs use it in stage 2. A later module plugs in instead of copying, and catalogue requests *could* move onto it one day (not planned - that is option B) |
| 2 | Two engines drifting apart - a rule added to the catalogue that POs never get | **The rules live in one shared place** that both call: who may decide (a person, a team with N approvals and M rejections, the manager, a cost centre's owner and deputy), nobody decides their own, a fallback when nobody can, the install's default fallback, *Stuck* for an administrator, and "Only when". A change made there reaches both |
| 3 | "Only when" tied to form questions (the catalogue reads answers by question label) | **The condition checker takes a plain list of field and value** from whatever is approved. A form gives its answers; a PO gives its total, currency, category, cost centre, direction and supplier. Same checker, same safe rule: a condition that cannot be read means the step **runs** |
| 4 | Two "Waiting for me" lists | **One list that each module feeds** - catalogue requests and POs together, for staff (the Forms approvals page and Watchtower) and for people on the portal's Approvals page |
| 5 | Sign-offs cannot be added after the fact | **Every sign-off records everything from day one:** who (analyst or person), when (UTC), IP address, the typed name, the note, the decision, the round, and the step by name and number. Nothing is worked out later from other tables |
| 6 | Editing a chain rewrites history | **The chain is snapshotted onto the approval when it starts**, as catalogue requests do. Editing or deleting a chain changes new approvals only |
| 7 | "Total over 5,000" means different things in different currencies | **A condition on the total names its currency** (a PO in another currency makes that condition unreadable, so the step runs - never skipped) |
| 8 | Returned for corrections and its setting | **Votes are counted per round.** Sending a PO back starts a new round, so both choices of the setting work: carry on from the step that returned it (default) or start again from the first step |

### What a PO approval step can be

| Kind | Who decides | Where |
|---|---|---|
| A named person | one analyst; a setting per step says whether they may approve a PO they registered (default: no) | FreeITSM |
| A team | its members; N approvals and M rejections, never the person who registered the PO | FreeITSM |
| The manager | the manager (in People) of the PO's **Requested by** person | the portal |
| The cost centre's owner | the owner (a person or a people group) of the PO's cost centre, and its deputy - the same deputy rules as catalogue requests | the portal |

**Requested by** is a new, optional field on the PO: the person (in People) who asked for the purchase. It exists because a manager step needs *somebody's* manager, and the person who registers a PO is an analyst, who has no manager in People. With no Requested by, or no manager, a manager step goes to its fallback; with no fallback, it is Stuck. It is never skipped or waved through.

Not offered for POs: the access-service owner and approvers - they belong to access requests.

### Smaller decisions made at the same time

| Decision | Picked | Why |
|---|---|---|
| Where PO approval chains are set up | Purchase orders -> Settings -> Approvals, with the same step editor as Forms | POs are their own module with their own settings permission; sharing the catalogue's chains would let a form designer change who approves POs |
| What starts an approval | **Send for approval** on the PO, by someone who can register POs; the chain is chosen then by its rules | a PO is often registered before its paperwork is complete; approval starts when it is ready |
| Status while approving | the PO's status follows the approval: the step's status (*Awaiting supervisor approval*...) if a status is mapped to it, else the first status meaning *In approval*; *Returned*, *Rejected* and *Fully approved* the same way | the dashboard tiles and Overdue keep working without anyone moving the status by hand |
| Moving a PO's status by hand while it is in approval | not allowed - Withdraw first | otherwise the status and the approval could disagree |
| The signed approval page | a PDF made when the last step approves: the PO's details and every sign-off; added to the PO's Files folder beside the original, locked like the original | "download the fully signed documentation" = the original plus that page |
| Legal e-signatures | still not in this (see above) | |

## Stage 3 - issued POs, budgets and tax (decided 19 Dec 2026)

Stage 3 is built on `main` after stages 1 and 2, in five slices, in this order: **tax**, **budgets**, **issued POs** (ordered, delivered, actual cost), **the issued PO's PDF emailed to the supplier**, **line items into assets and stock**. Tax comes first because a budget has to know whether it counts net or gross.

### Tax

- **Tax rates are a list** in Purchase orders -> Settings -> Tax rates: a name and a percentage (*Standard 20%*, *Reduced 5%*, *Zero 0%*, *Exempt*), one marked as the default. Nothing changes on a PO until the first rate is added - an install that never adds one sees exactly what it sees today.
- A PO shows **net, tax and gross**. With line items on, each line has its own rate; with them off, the total has one.
- **Entered net or gross** is a setting (default **net**): with *gross*, the person types what is on the paperwork including tax and FreeITSM works the net back out.
- Amounts are kept as net, tax and gross on the record (not worked out again later), so a rate changed next year never changes an old PO.

### Budgets (#533)

**The shape (Ed, 19 Dec 2026): named budget pools within a budget year, each one optionally tied to a cost centre.** Closest to ITIL (service financial management allocates budgets to cost centres or cost units). It covers both @Shadowtech87's named pools (*BDGT-2026-SW_LIC*, software licences) and the plain "the IT cost centre has 50,000 this year".

| Piece | How it works |
|---|---|
| **The budget year** | Starts on a day you choose: Purchase orders -> Settings -> Budgets, "Budget year starts on" (default **1 January**; @Shadowtech87 would pick 1 June). A year is named by the calendar year it starts in (*2026* = 1 June 2026 to 31 May 2027) |
| **A budget** | id (built by the shared numbering builder, so *BDGT-2026-SW_LIC* is a format you set up, not typed by hand - Ed, 19 Dec: the builder, not a typed code. For budgets only, the counter may be left out of the format - *BDGT-2026-SW_LIC* is text, the budget year and a list value - and an id that already exists is then refused, not renumbered; Projects and PO numbers still need their counter), name, budget year, approved amount, currency, optional cost centre, optional owner, notes. Its own page shows the POs counted against it |
| **Which POs count** | **issued** POs only - a received PO is someone else's order to you, money coming in, not spending |
| **Picking a budget on a PO** | an issued PO picks one budget. When its cost centre has exactly one budget in that year, it is picked for you; you can change it |
| **Currency** | a PO can only count against a budget in **its own currency** - FreeITSM keeps no exchange rates, so a sum across currencies would be wrong (same rule as the Report Pack spend block) |
| **Committed** | issued POs from the moment set by "Count a PO against its budget once it is" - **approved** (default) or **ordered** - until they are delivered |
| **Spent** | delivered POs, at their **actual cost** when one is entered, else their total |
| **Remaining** | approved amount - committed - spent. **It can go below zero** (#533) and shows in red |
| **Going over** | Settings -> Budgets, "When a PO would take a budget over": **warn** (default - the form shows the shortfall and the PO still saves) or **block** (it cannot be sent for approval or marked ordered) |
| **Net or gross** | "Budgets count" **net** (default - most organisations reclaim the tax) or gross (for those that cannot, such as many charities and public bodies) |
| **Department** | no separate field: the cost centre is the finance unit that stands for a department. Companies are kept apart as everywhere else (a budget belongs to one company) |

### Issued POs: ordered, delivered, actual cost

- Two new status meanings, **Ordered** (sent to the supplier) and **Delivered** (the goods or service arrived). Existing installs get one status for each, added at the end of their list; renameable like the rest.
- The stage 2 approval chain is what approves a PO **before it is issued** - nothing new to set up; an *Only when* on Direction already lets a chain apply to issued POs only.
- **Actual cost** beside the original total (#533): entered when it is delivered (or later, when the invoice arrives). The PO and the budget show the difference as a saving (or an overspend).

### The issued PO's PDF, emailed to the supplier

- Made from the PO with your logo (the install's branding logo by default), the supplier's address, the lines or total with tax, and your **terms text** (Settings, empty by default).
- **Send to supplier** emails it from the mailbox you choose in Settings (default: none chosen - the button explains what to set up), to the supplier's contact email (changeable before sending). The PDF sent is filed in the PO's Files folder, locked, and the PO moves to *Ordered*.
- The PDF is drawn in the browser by the same PDF writer as the signed approval record, then sent to the server, which stores and emails exactly what was shown.

### Line items into assets and stock

- A line can be turned into **assets** (one per unit, linked back to the PO) or **booked into consumable stock** (a delivery into the store you choose, naming the PO) in one click.
- **Received quantity per line** is a setting (default **off**): on, each line records how many arrived, and the PO shows *part delivered* until they all have.

### What is still not in this

Invoices and three-way matching, quote comparison, exchange rates between currencies, standing and recurring POs (later, if asked).

## Stage 4 - the PO assistant (agreed 19 Dec 2026, after stage 3)

An **Ask AI** panel on a purchase order, built on the same shared chat code as the [Projects assistant](Projects-Internals-7-Alerts-Reports-and-AI#the-ai-project-assistant---ask-ai-330) and the [CMDB assistant](CMDB-Assistant-Developer-Guide) - not a copy. It follows their one rule: it **proposes, never changes**. Each suggestion is a line with Apply and Dismiss, and Apply runs through `PurchaseOrdersService` as the person, so every permission, approval lock and history entry applies exactly as on screen.

**Why a different shape from Projects:** a project is long and needs coaching; a PO is short and structured. A chat panel on its own would add little - the value is in the jobs below.

| What it does (most useful first) | Notes |
|---|---|
| **Fill in the PO from the quote or invoice** - drop in the supplier's PDF and it proposes the supplier, their reference, the lines, the tax rate and the total | the big time saver: the typing a PO registrar does by hand today |
| **Sense checks** - "this takes BDGT-2026-SW_LIC to minus 1,200", "this looks like PO-2026-0031 from last month - a duplicate?", "it has waited 6 working days on the manager step" | reads budgets (stage 3), past POs from the same supplier and the approval |
| **Draft the covering email** when the PO is sent to the supplier (stage 3) | a draft the person edits and sends |

**Questions across POs** ("what have we spent with Cobalt this year?") are already answered by Talk and the AI tools from stage 2 - no new panel needed for those.

| Rule | Decided |
|---|---|
| Whether supplier documents may be sent to the AI provider | **a setting, off by default** (Purchase orders -> Settings -> AI) - sending a document to a provider is a disclosure, like Projects -> Settings -> AI |
| A supplier's PDF is outsiders' text | read through `aiUntrustedWrap()` (includes/ai_untrusted.php) so text inside it cannot give the assistant instructions |
| What it can see | only what the person asking could see, read fresh each turn |
| When | after stage 3 - most of its value (budgets, tax, lines) only exists once stage 3 is built |
| How a supplier's PDF is read | **in the browser, with pdf.js** (already in the app) - the text only goes to the server. FreeITSM never parses PDFs on the server ([why](https://github.com/edmozley/freeitsm/blob/main/includes/search/extract.php)); the person can also paste the text. A scanned PDF (a picture, no text layer) cannot be read this way - paste its text |
| Which AI it uses | its own AI settings (Purchase orders -> Settings -> AI: provider, model, key), like every other module, so its cost shows on its own |
| Its memory | one conversation per person per PO by default, or one per PO the team shares - a setting, as in Projects |
| Build order (19 Dec 2026) | 4a the AI tab and settings; 4b **Fill from a document** on the form (the big time saver; nothing saved until Save); 4c **Ask AI** on a PO's page (sense checks on opening, proposals applied as the person); 4d **draft the covering email** in Send |

## Settings

| Setting | Level | Default |
|---|---|---|
| PO number format | Purchase orders -> Settings -> Numbering | `PO-2026-0042` (fixed text, year, 4-digit counter, yearly) - the shared numbering builder: fixed text, your lists with codes, direction code, year, counter, separator |
| Use line items | Purchase orders -> Settings | off (a total only); on shows a lines table on every PO |
| Overdue after | Purchase orders -> Settings | 5 working days in a waiting status (awaiting documentation or approval) |
| Statuses (names, order, meaning) | Purchase orders -> Settings | the nine above |
| Approval chains, and which POs use which (by category, or an *Only when* on the total) | Purchase orders -> Settings | one chain: supervisor, then manager |
| Who is told when a PO is registered or approved | Purchase orders -> Settings | the approvers and the person who registered it |
| When a returned PO comes back | Purchase orders -> Settings | carry on from the step that returned it (or: start again from the first step) |
| Categories | Purchase orders -> Settings | a short starter list (Hardware, Software, Services, Other), renameable (stage 2) |
| Budget year starts on | Purchase orders -> Settings -> Budgets | 1 January (stage 3) |
| When a PO would take a budget over | Purchase orders -> Settings -> Budgets | warn (or: block) (stage 3) |
| Count a PO against its budget once it is | Purchase orders -> Settings -> Budgets | approved (or: ordered) (stage 3) |
| Budgets count | Purchase orders -> Settings -> Budgets | net (or: gross) (stage 3) |
| Budget id format | Purchase orders -> Settings -> Budgets | the shared numbering builder, e.g. `BDGT-2026-0001` (stage 3) |
| Tax rates | Purchase orders -> Settings -> Tax rates | none - no tax shown until a rate is added (stage 3) |
| Amounts are entered | Purchase orders -> Settings -> Tax rates | net (or: gross) (stage 3) |
| Received quantity per line | Purchase orders -> Settings | off (stage 3) |
| The issued PO's PDF: logo, terms text, the mailbox it is sent from | Purchase orders -> Settings | the install's branding logo, no terms text, no mailbox (stage 3) |
| Keep records for | Purchase orders -> Settings | forever (or: delete after N years, with a warning first) |
| Separate companies | per company, like Contracts | a single-company install just has the one - nothing to set |
| Register POs; approve; see all POs; manage settings | System -> Roles, under Purchase orders | not granted |

## Stages

1. **Records** - the module, permissions, numbering, statuses, received and issued, supplier, customer or one-off organisation, optional line items, the module-managed Files folder with the original locked, register / edit / search / list, **the dashboard**, history. Usable on its own as a records system.
2. **Approvals** - the approval-steps rules extracted and used for POs, notifications, Waiting for me (staff and portal), sign-offs, Returned for corrections, the signed approval page, Watchtower and workflow triggers, **a category on every PO**.
3. **Issued POs and budgets** - with @Shadowtech87's #533: approving POs before they are issued, **budget pools per budget year, optionally tied to a cost centre** (decided 19 Dec), what is committed against them **with the over-budget warning (or block)**, **the issued PO's PDF emailed to the supplier**, **VAT and tax**, turning line items into assets and consumable stock, and **(optional) a received quantity per line**.
4. **The PO assistant** - Ask AI on a PO: fill it in from the supplier's quote or invoice, budget and duplicate sense checks, a draft covering email; proposes, never changes; sending documents to the AI is a setting, off by default. See [Stage 4](#stage-4---the-po-assistant-agreed-19-dec-2026-after-stage-3).

## Not in this

- A purchasing request portal (people asking to buy things) - the catalogue already does requests. A "Request a purchase" catalogue item that opens a draft PO once approved is the FreeITSM way, if it is wanted later.
- Invoices, goods received notes, three-way matching, payments - accounts payable, which the finance system already does; doing it here too would make two sources of truth for money.
- Comparing supplier quotations side by side - a procurement platform's job. Each quote can be attached to the PO, with a note on which one won.
- Built-in connectors to particular accounting or ERP products - the REST API (stage 1) and workflow triggers (stage 2) let them connect, without a connector to maintain for each product.
- Legally qualified e-signatures.
- Moving other file stores into Files.

## Questions (answered 18 Dec 2026)

*Answered by @Shadowtech87 on the discussion; the decisions are in the table below.*


Anything that could reasonably differ between teams is a **setting** above, with today's practice as its default - your statuses, who registers, how a returned PO restarts, how long records are kept, analysts or portal approvers. What is left is only what the module has to **hold**, which no setting can decide:

1. **What a PO carries** - is a **total and currency** enough for v1, or do you need **line items** (description, quantity, price) on the record? *My recommendation: the total in v1 - the PDF holds the detail - and line items later if you need to report on them.*
2. **Who sends them** - are POs always from organisations you would keep as **suppliers** in Contracts, or also from **customers** (Contracts' customer records) or one-off senders? *My recommendation: a supplier or a customer record, with a quick "add new" from the PO form, so every sender is searchable later.*
3. **Sign-offs** - is a **recorded sign-off** (name typed, date and time, IP) plus the generated **signed approval page** enough for your auditors, or do any POs need a legally qualified e-signature from an outside service? *My recommendation: the recorded sign-off in v1.*

## Decisions

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 18 Dec 2026 | Its own module | inside Contracts / inside Tickets / **a new module** | a new module, sharing Contracts' suppliers | its own record, lifecycle, user and permissions | Ed |
| 18 Dec 2026 | Where the documents live | a new document store / the per-record Documents panel / **Files** | Files, through a module-managed folder | Files already has versions, fingerprints, the view audit, view only, watermarks and storage choices - the records management asked for | Ed, me |
| 18 Dec 2026 | Moving other stores into Files | now / **later, one at a time** | not in this | they work; moving them is its own careful job ([File storage design](File-Storage-Locations-Design)) | me |
| 18 Dec 2026 | "Electronic signatures" | a legal e-signature / **a recorded sign-off plus a signed approval page** | recorded sign-off | covers "documented sign-off with date and time"; a legally qualified signature would need an outside service | me |
| 18 Dec 2026 | Questions for the requester | ask about each choice / **settings for anything teams could want differently** | statuses, registering, how a returned PO restarts, retention and approver kind are settings or permissions with defaults; only what the record must hold is asked | Ed's rule: a decision that can be a setting is not a question | Ed |
| 18 Dec 2026 | Received and issued POs | received only / **both, received built first** | both in the record, received in v1 | #533 is the issued side; one field now saves reshaping later | me |
| 18 Dec 2026 | What a PO carries | total only / **line items** | line items in the record from day one, optional by a setting (off by default); the total adds up from them when used | @Shadowtech87 needs them long term to feed Assets and Consumables; building them in now avoids reshaping the record; the setting keeps a total-only team's screen simple | @Shadowtech87, me |
| 18 Dec 2026 | PO numbering | a fixed format / the asset-tag engine / **the project numbering builder, shared** | the project numbering builder (a supporter's request, 6.4.0) extracted into one engine for Projects and POs, plus a direction part; reused for budgets later | richer than asset tags (lists with codes, counter per combination, issued once) and already proven; one engine, not a copy; @Shadowtech87's asset-tag ask is a subset | Ed, @Shadowtech87, me |
| 18 Dec 2026 | Who the other party is | suppliers only / **a supplier or a customer** | a supplier or customer record with a quick add | in-house IT issues POs to suppliers; an MSP receives them from customers - both are real | @Shadowtech87, me |
| 18 Dec 2026 | Received or issued in stage 1 | received only / **both as records** | both as records in stage 1; approving before issuing in stage 3 | the direction field makes it free; @Shadowtech87 issues, @acelr22 receives | me |
| 18 Dec 2026 | Sign-offs | **recorded sign-off** / legal e-signature | recorded sign-off (stage 2), as proposed | @Shadowtech87: fine for them, paper copies kept too | @Shadowtech87 |
| 18 Dec 2026 | Start building | wait for @acelr22 / **start stage 1** | start stage 1 | nothing @acelr22 could answer changes stage 1's shape - line items are optional either way | Ed |
| 18 Dec 2026 | Joining POs up with other modules | standalone / **linked throughout** | links to contracts, suppliers, cost centres, tickets, changes, projects, assets and software in stage 1; calendar, Watchtower, reporting and workflows in stage 2; assets and consumables from line items in stage 3; REST API and read-only AI tools in stage 1 | a PO's value is what it connects to; the links are cheap once the record exists, and the AI can only answer questions about data it can reach | Ed |
| 18 Dec 2026 | @acelr22's answers | - | total and currency enough (line items stay optional, off); suppliers, customers **and one-off organisations**; recorded sign-off enough; dashboard in stage 1; original never overwritten, versions and decisions kept, everything in backups | the requester's own needs; the dashboard and one-off senders are added to stage 1, the rest was already in the design | @acelr22 |
| 18 Dec 2026 | A person who only does POs | - | module access to Purchase orders plus the Register permission, nothing else - already how FreeITSM permissions work | @acelr22's secretary must not see Tickets or Contracts | @acelr22 |
| 18 Dec 2026 | A 30-point checklist of a good PO system | - | **added:** category (stage 2); budget check with warn-or-block, issued PO PDF emailed to the supplier, VAT and tax (stage 3); received quantity per line (stage 3, optional). **Later, if asked:** standing and recurring POs. **Not in this:** requisitions outside the catalogue, quote comparison, invoices and three-way matching, product-specific ERP connectors | the additions close real gaps (the category was already assumed by the approval chains); the rest belongs to the catalogue, a procurement platform or the finance system | Ed, me |
| 19 Dec 2026 | The full-text search page | in 7.0.0 / **after 7.0.0** | Ctrl+K in 7.0.0 (finds POs by number, their number, title, notes, party and line text); the full-text *See all results* page later | the full-text index needs ten registration points (index, permissions, status pills, rebuild stages, `in:` keywords, API keys...) - too many to rush on release day, and Ctrl+K already covers line text | me |
| 19 Dec 2026 | "Spent so far" on panels | every panel / **contracts only** | contracts (against the contract value) and suppliers (by year) | on an asset or a change a PO's total covers more than that one record, so a total there would overstate | me |
| 19 Dec 2026 | REST writes | the key's permission / **the key's permission and the analyst's** | both: create and update need Register, delete needs Delete | a key can never do more than the person it acts for - the same rule as Domains' internal monitoring | me |
| 18 Dec 2026 | Backups | a separate PO backup / **the existing backup** | PO records are in the database and PO documents in the Files store, both already in the backup manifest (scripts/backup_manifest.php) | nothing new to configure, nothing to forget | me |
| 19 Dec 2026 | Stage 2 in 7.0.0 | release stage 1 first / **build stage 2 on main, release together** | stage 2 goes into 7.0.0; the release waits for it | one release with the module complete enough to run @acelr22's process end to end | Ed |
| 19 Dec 2026 | How PO approvals reuse the catalogue's | **share the rules, own record** / one fully generic engine | share the rules through shared functions; PO approvals keep their own steps, votes and sign-offs | the catalogue engine is built on the request row; making it generic would touch every catalogue approval path on live installs - see [Stage 2 - how approvals are built](#stage-2---how-approvals-are-built-decided-19-dec-2026) | Ed |
| 19 Dec 2026 | Not getting boxed in | - | eight rules: a generic subject-keyed record, one shared rules file, a field-and-value condition checker, one Waiting for me list, full sign-off data from day one, a chain snapshot, currency on total conditions, votes per round | Ed asked before building whether option A could box us in later; these are the answer and part of the decision | Ed, me |
| 19 Dec 2026 | Whose manager a manager step means | the registrar's / **a Requested by person on the PO** | a new optional Requested by (a person in People); no requester or no manager = the step's fallback, else Stuck | the registrar is an analyst, who has no manager in People; never skipped | me |
| 19 Dec 2026 | Where PO chains live | the catalogue's chains / **Purchase orders -> Settings -> Approvals** | PO settings, same step editor | its own settings permission; a form designer must not change who approves POs | me |
| 19 Dec 2026 | When approval starts, and the status during it | automatic on registering / **Send for approval** | Send for approval; the status follows the approval (a status can be mapped to each step) and cannot be moved by hand until withdrawn | paperwork often comes after registering; the dashboard and Overdue keep working without hand-moving | me |
| 19 Dec 2026 | What can change while a PO waits on an approver | anything / **nothing it was decided on** | while it waits, its total, currency, category, cost centre, Requested by, direction, other party and status are locked; notes, documents and links are not. Return it for corrections or withdraw it to change them | otherwise the total could be lowered after an "over 5,000" step was skipped, getting round the chain. Found while building; enforced in PurchaseOrdersService::save() (a TRAP comment there) | me |
| 19 Dec 2026 | May a named approver approve a PO they registered or asked for? | yes unless ticked (the catalogue's default) / **no unless the chain says so** | no by default: a named-person step excludes whoever registered the PO and its Requested by person; a tick on the step allows it | "nobody approves their own" is the rule this design promised; the catalogue's opposite default was caught by the test's control run | me |
| 19 Dec 2026 | Where "Waiting for me" shows | one new page / **each place people already look, fed by one list** | one feed (approvalWaitingFor): a Waiting for me tile on the Purchase orders dashboard; POs waiting on you at the top of Forms -> Approvals; and the portal's Approvals page for people (a manager, a cost centre owner), whose tab and home banner now count POs and show for Forms or Purchase orders approvers | decision 4 of the architecture - nobody should have to know where to look; the catalogue's own grid is built round form answers, so POs sit above it rather than inside it | me |
| 19 Dec 2026 | Can a person approving on the portal open the PO's documents? | always / never / **a setting** | a setting, Settings -> Approvals -> "People approving on the portal can download the documents", **off by default**. When on: only while the PO's current step waits on that person, only files in that PO's folder, every download on the Files audit trail as the portal person (PurchaseOrdersService::portalDocumentVersion() is the one door) | some teams will want approvers to see the original before signing, others keep documents staff-only; opening Files to portal accounts is sensitive, so off unless a team chooses it | Ed ("can the decision for me be a setting") |
| 19 Dec 2026 | How the signed approval page is made | a server-side PDF library / the next browser makes the PDF / **the server writes a locked record, the PDF is made from it** | the SERVER writes the record the moment an approval finishes - whoever finished it (screen, portal, REST, AI) - as a page in the PO's Files folder, every value escaped and no script, with its SHA-256; the data is kept unchanged on the approval (record_data). "Download PDF" makes the PDF from that same data with the one PDF writer (pdf-writer.js), so every language prints | FreeITSM's only PDF writer runs in the browser on purpose (#254, [PDF exports moved to PDFKit](PDF-Exports-Move-To-PDFKit) - a server-side library was considered and declined there); the record must exist even when no browser is open. Ed checked the PDFKit history before agreeing | Ed |
| 19 Dec 2026 | A real PDF in the folder | none / uploaded by hand / **made and kept automatically** | the first person with Register to open the PO after it finished makes the PDF in their browser, quietly, and it is kept beside the record (once). Nobody uploads anything | handy when browsing Files, in backups and for forwarding; Ed asked whether it meant manual work - it does not | Ed |
| 19 Dec 2026 | Who may keep that PDF copy | anyone who can see the PO / **Register only** | Register only | the server cannot read a PDF's text to check it matches the record, so this is no more trust than adding any document to the PO; the server-written record, with its fingerprint (printed on the PDF too), stays the authoritative copy | me (told Ed) |
| 19 Dec 2026 | After a PO is fully approved | lock / allow with a warning / **a setting** | a setting, Settings -> Approvals -> "After a PO is fully approved": **lock what it was approved on** (default, closest to ITIL - a changed approved purchase is a new decision; Reopen with a reason, then send again; the old record stays) or allow changes with a "changed since it was approved" warning | teams differ; locking is the safer default | Ed |
| 19 Dec 2026 | A signed record for rejected POs | never / always / **a setting** | a setting, "Write a signed record when a PO is rejected", **on** by default ("Rejected - PO-...") | auditors like refusals on file too; some teams will not want them | Ed |
| 19 Dec 2026 | The shape of budgets | **pools within a budget year, each optionally tied to a cost centre** (closest to ITIL) / an amount per cost centre per year / pools with no cost-centre link | pools + optional cost centre | covers @Shadowtech87's named pools (#533) and plain cost-centre budgets; the over-budget check can still follow a PO's cost centre | Ed |
| 19 Dec 2026 | When the budget year starts | always 1 January / **a setting** | a setting, default 1 January | #533 asks for 1 June; financial years differ by country and organisation | me (Ed's rule: a setting where teams differ) |
| 19 Dec 2026 | Going over a budget | warn / block / **a setting** | a setting, default warn; remaining may go below zero | #533 wants negative remaining allowed; some finance teams want a hard stop | design 18 Dec, confirmed |
| 19 Dec 2026 | When a PO counts as committed | approved / ordered / **a setting** | a setting, default approved | approval is the commitment in most teams; others count only what has been ordered | me (a setting) |
| 19 Dec 2026 | Net or gross against a budget | **a setting** | a setting, default net | organisations that reclaim tax budget net; charities and many public bodies cannot, so budget gross | me (a setting) |
| 19 Dec 2026 | Which POs count against a budget | all / **issued only** | issued only | a received PO is someone else's order to you - money in, not spending | me |
| 19 Dec 2026 | A PO in another currency than its budget | convert / **not allowed** | a PO only counts against a budget in its own currency | FreeITSM keeps no exchange rates; a sum across currencies would be wrong | me (same rule as the Report Pack spend block) |
| 19 Dec 2026 | Department on a budget | a department field / **the cost centre** | the cost centre stands for the department | FreeITSM's departments are ticket access groups, not finance units; companies are kept apart as everywhere else | me |
| 19 Dec 2026 | Tax amounts | worked out when shown / **stored on the record** | net, tax and gross stored | a rate changed next year must never change an old PO | me |
| 19 Dec 2026 | New status meanings | **Ordered** and **Delivered**, one status each added for existing installs | - | #533's requested / approved / ordered / received; *Delivered* because *Received* already names a PO someone sent you | me |
| 19 Dec 2026 | A PO assistant like the Projects one | a copy of the Projects coach / **jobs that fit a PO (fill from the quote, sense checks, draft email), on the shared chat code** / none | stage 4, after stage 3; propose-never-change; documents to the AI a setting, off | a PO is short and structured, so coaching adds little; filling it in from the paperwork saves real time; sending documents to a provider is a disclosure | Ed, me |
| 19 Dec 2026 | How a budget gets its id | a typed code, like cost centres / **the shared numbering builder** | the numbering builder (Settings -> Budgets), with the counter optional for budgets only; a clash is refused | keeps the 18 Dec decision that one engine numbers Projects, POs and budgets; #533 example BDGT-2026-SW_LIC has no counter, so the engine gained a no-counter mode, off for every other module | Ed |
| 19 Dec 2026 | Who a PO sent to a supplier is from | the install's name and logo / **the PO's own company** | the PO's company (System -> Companies: its name, its logo - else the organisation logo - and its tax ID) | a multi-company install (an MSP) sends POs for each company; the PDF said "Service Desk" (found by Ed) | Ed |
| 19 Dec 2026 | Tax rates with several companies | one list for all / **one list, a rate can be kept to some companies** | one list; a rate can be limited to chosen companies (blank = every company) | companies in different countries have different rates (UK 20%, Ireland 23%); one list keeps a single-company install exactly as it is | Ed |
| 19 Dec 2026 | Approval chains with several companies | shared / **Company as an Only when / Use this chain when condition** | Company added beside Total, Category, Cost centre, Direction, Supplier | each company can have its own chain without a second engine | Ed |
| 19 Dec 2026 | Sending mailbox and terms with several companies | install-wide / **a per-company override** | Settings -> General keeps the install's mailbox and terms; each company can have its own, blank = the install's | an MSP emails each client's POs from that client's mailbox with its own terms | Ed |
| 19 Dec 2026 | Reading a supplier's PDF for the assistant | a PHP PDF library on the server / an extractor container (Tika) only / **pdf.js in the browser, or pasted text** | pdf.js in the browser | FreeITSM deliberately never parses PDFs in the web request (hostile input, no library to patch); the browser already has pdf.js; works on every install with no extractor. Scans need their text pasted | me (following the extract.php security decision) |
| 19 Dec 2026 | The assistant's sense checks | ask the model to spot problems / **work them out in code and give them to the model** | in code: over budget, no budget, duplicate (same reference, or same total within 90 days), waiting, approval stuck | the same every time, free, testable, never invented; the model explains them | me (building stage 4) |
| 19 Dec 2026 | What the covering-email draft sees | the whole PO (facts()) / **only what the supplier sees on the PDF** | the supplier's view only | internal notes, the budget and the approval trail must never reach an outsider's inbox | me (building stage 4) |
| 19 Dec 2026 | What Ask AI may propose | any field / **title, their number, PO date, expected delivery, category, budget** | those six | the party and the money stay typed by a person (Fill from a document covers them, and Save checks them) | me (building stage 4) |