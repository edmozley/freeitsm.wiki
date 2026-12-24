# 🧾 Purchase orders

One place for every purchase order your team **receives** or **issues** - its details, its paperwork, where it stands and who has done what. Months or years later, search for it and everything is there, instead of in somebody's email or a shared folder.

New in **7.0.0**. Asked for in [discussion #559](https://github.com/edmozley/freeitsm/discussions/559), with the issued side from [discussion #533](https://github.com/edmozley/freeitsm/discussions/533). How it is built: [Purchase orders - Developer Guide](Purchase-Orders-Developer-Guide) for approvals, [Purchase orders approvals - Developer Guide](Purchase-Orders-Approvals-Developer-Guide); for tax, budgets, sending and lines, [Purchase orders stage 3 - Developer Guide](Purchase-Orders-Stage-3-Developer-Guide); for the assistant, [Purchase orders stage 4 - Developer Guide](Purchase-Orders-Stage-4-Developer-Guide). For other systems: [REST API: Purchase orders](REST-API-Purchase-Orders). Why it works this way: [Purchase orders - design](Purchase-Orders-Design). A walk-through with pictures: [Purchase orders - how to use it (PDF)](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/guides/Purchase-Orders-Guide.pdf).

---

## What it does, in one screen

| | |
|---|---|
| 📋 **Register** | A PO you received or issued: who it is from or to, their PO number, the date, the total (or line items), a cost centre and the contract it is bought under. |
| 🔢 **Your own numbers** | FreeITSM gives every PO its own number in a format you build - `PO-2026-0042` to start with. Issued once, never renumbered. |
| 📎 **Documents** | The original PO and every supporting paper, kept in **Files** with versions and fingerprints. The original is locked. |
| 🚦 **Dashboard** | Tiles for **waiting for me**, received, waiting for documents, each approval status, returned, **overdue** and fully approved - click one for those POs - and every PO at a glance: value by month, by status, the busiest organisations. |
| 🏢 **One organisation** | Click a supplier or customer in the list: all its POs, with its own totals and charts. |
| ✍️ **Approvals** | Chains of approvers you build - a person, a team, the requester's manager, the cost centre's owner - with *only when the total is over...*. Each approver signs off with their typed name. |
| 🧾 **A signed record** | The moment a PO is fully approved, FreeITSM writes a signed record of it - every sign-off - into its documents, with a PDF beside it. |
| 🔗 **Joined up** | Link a PO to the ticket, change, project, asset or licence it was for. It shows on each of them, and on its contract and supplier. |
| 🔎 **Found anywhere** | Ctrl+K search by number, their number, supplier or any word, with a hover preview. |
| 🤖 **Ask about it** | "Have we got any open purchase orders?" - Talk and AI assistants can answer, seeing only what you could. |

![The dashboard and the list](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-list.png)

---

## Getting started

1. **System -> Modules**: Purchase orders is a module like any other. Give it to the people who need it - it can be the **only** module someone has.
2. **System -> Roles**: seeing POs needs only the module. Registering, editing and sending for approval needs **Register and edit purchase orders**; deleting needs **Delete purchase orders for good**. Each settings tab has its own permission too - building approval chains is marked sensitive. **Approving needs no permission of its own**: being the person (or in the team) a step names is enough.
3. **Purchase orders -> Settings**: check the number format, the statuses and when a PO counts as overdue. The defaults work as they are.
4. **Purchase orders -> Settings -> Approvals**: if your POs need signing off, add an approval chain. There is none to start with - until you add one, a PO is simply a record. See [Approvals](#approvals).

> [!TIP]
> **Someone who only does POs** - a secretary or a finance assistant - needs the Purchase orders module and the Register permission, and nothing else. They never see tickets, contracts or anything else. That is the whole setup.

---

## Registering a PO

Press **New**, at the right of the strip under the header.

![Registering a purchase order](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-register.png)

- **Which way** - *Received* (somebody sent it to you) or *Issued* (you sent it).
- **From / to** - a **supplier** (start typing; a new one can be added as you type), a **customer** company and person, or a **one-off organisation** that you just name on the PO.
- **Title**, **their PO number** and the **PO date**.
- **Currency** and **total** - or the lines, if you have switched line items on (the total then adds itself up).
- **Status**, **cost centre** and the **contract** it is bought under, all optional.
- **Category** - hardware, software, services... your own list (Settings -> Categories). Optional; approval chains can be chosen by it, and Report Packs can total spend by it.
- **Requested by** - the person (in People) who asked for the purchase. Optional, but a *manager* approval step needs it: it goes to this person's manager.
- **Expected delivery** - the date it should arrive. Optional; it can go on the Calendar (see [Deliveries on the Calendar](#deliveries-on-the-calendar)).

The number is given when you save. Everything you change afterwards is kept on the PO's **history**.

---

## A PO's page

![One purchase order](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-view.png)

### Documents

Add the **original** PO first and tick **This is the original**.

- The original is **locked**: a later file - even one with the same name - is kept beside it and never replaces it.
- Every document is kept in **Files** with its SHA-256 fingerprint and its versions, and every download is recorded. Your backups include them.
- **Only people who can see the PO can open its documents.** Its folder in Files follows the PO's own permissions and cannot be shared by hand, so nothing leaks around them.
- **Click a document's name to open it on the page** ([discussion #603](https://github.com/edmozley/freeitsm/discussions/603)) - PDFs, Word documents, spreadsheets, pictures and text files open in a window you can move and resize, without downloading. Open several side by side to compare a quote with an invoice. **Download** (beside the document, and in the window) still saves a copy. It is the same viewer tickets and the Files module use; opening one is recorded on the Files audit trail as a *view*.

![A supplier's quotation opened on the PO's page](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/603-po-document-pdf.png)

### Contacts and other organisations

*Discussion [#603](https://github.com/edmozley/freeitsm/discussions/603), from @acelr22.* Who to talk to at the supplier, and who else is involved in the purchase.

**Contacts.** A PO with a supplier from your list has a **Contacts** card: that supplier's contacts (kept in **Contracts -> Contacts**), each with their **roles** - *Account manager*, *Sales*, *Service and support*, *Accounts and billing*, or your own ([Contact roles](Contracts#contact-roles)) - an email link and a phone number.

- **Make main** picks the PO's **main contact**. **Send** fills them in first, and the PDF is addressed *For the attention of* them. **Clear** takes it off.
- Change the PO's supplier and the main contact is cleared - they were the old supplier's.

![The Contacts card on a PO](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/603-contacts-card.png)

**Other organisations.** The **Other organisations** card lists everyone else involved - the reseller, the manufacturer, an installer, a service provider, a finance company - each with **what it does on this PO** and a **contact**. Press **Add**:

1. Choose **what it does** (the list is **Settings -> Organisation roles**).
2. Choose **one of your suppliers** (start typing) and, if you like, one of its contacts - or choose **a one-off organisation** and type its name and its contact's name, email and phone.
3. **Save**. It is on the PO's History.

![Other organisations on a PO](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/603-parties-card.png)

![Adding an organisation from your suppliers](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/603-party-dialog-edit.png) ![Or a one-off](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/603-party-dialog-oneoff.png)

> **Only the supplier is paid on a purchase order.** The other organisations carry no amount and never count towards a supplier's spend or a budget. When a second supplier is paid, raise a second PO. (@acelr22's answer to the design's [question 1](Purchase-Orders-Parties-And-Workflow-Design#questions).)

**Add to suppliers** saves a one-off organisation in **Contracts -> Suppliers**, with its contact in Contacts, so it is never typed again - on the Other organisations card, and beside the PO's own organisation when the PO is with a one-off. If a supplier of that name is already there (*Brightline IT Ltd* and *Brightline IT Limited* count as the same), the PO is linked to that one instead.

![Add to suppliers on a PO with a one-off organisation](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/603-own-to-supplier.png)

Where they show up:

- **Send**: tick any of their contacts under **Copy to** (up to ten addresses in all).
- **Search**: the list's search and **Ctrl+K** find a PO by an organisation on it.
- **A supplier's page** in Contracts lists its purchase orders - its own, and those it is involved in, saying as what (*As Manufacturer*). No totals there: being involved is not being paid.

![A supplier's page: a PO it is involved in](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/603-supplier-pos.png)

**Settings -> General -> Other organisations on a PO** (on to start with) switches the card off; one already on a PO still shows and can still be changed.

### Linked records

Link the PO to the **ticket** that asked for the purchase, the **asset** it bought, or a **change**, **project** or **software licence**. People only see links to records they could open anyway.

---

## Approvals

A PO can go through a chain of approvers - a supervisor, then a manager, say - each signing it off, before it counts as **Fully approved**. It works the same way as [catalogue request approvals](Catalogue-Request-Approvals), and shares their rules. Why it is built like this: [the design, stage 2](Purchase-Orders-Design#stage-2---how-approvals-are-built-decided-19-dec-2026).

### Setting up approval chains

**Purchase orders -> Settings -> Approvals -> Add.** A chain has a name (*Supervisor, then manager*) and up to ten steps, decided one at a time, in order. For each step, choose **who decides**:

| Step | Who decides | Where they decide |
|---|---|---|
| **A named person** | One member of staff | FreeITSM |
| **A team** | Its members - you set how many approvals it takes, and how many rejections | FreeITSM |
| **The requester's manager** | The manager (in People) of the PO's **Requested by** person | The self-service portal |
| **The cost centre's owner** | The owner (a person or a people group) of the PO's cost centre, and its deputy - the same deputy rules as catalogue requests (Forms -> Settings -> Approvals) | The self-service portal |

Each step can also have:

- **Only when** - the step runs only when its condition is true, for example *Total is more than 5,000 GBP*. A condition can look at the **total**, **category**, **cost centre**, **direction** and **supplier**. **A condition on the total names its currency**: a PO in another currency cannot be compared, so the step **runs** - it is never skipped by mistake. The same goes for a total that is blank.
- **If nobody can decide it** - a fallback person or team, used when the step finds nobody (no manager in People, a team with nobody left to vote, a person who has left). With no fallback the install's default approver is used (Forms -> Settings -> Approvals); with neither, the step is **Stuck** for an administrator. A step is never skipped or waved through because nobody could decide it.
- **PO status at this step** - for example *Awaiting supervisor approval* on step 1 and *Awaiting manager approval* on step 2. Leave it as *The first "In approval" status* if one status is enough.
- **May approve a PO they registered or asked for** - on a named-person step only, and **unticked**: nobody approves a PO they registered, or one they are the Requested by person on. Tick it only if that person really must.

**Which chain a PO uses.** A chain can have **Use this chain when** (for example *Category is Hardware*), with the same kind of conditions. When a PO is sent, the first chain in the list whose condition fits it is used - so put the most specific chains at the top, with the arrows, and a catch-all chain (no condition) at the bottom. Changing or deleting a chain never affects a PO already in approval: each approval keeps its own copy of the chain it started with.

### Sending a PO for approval

On the PO's page, the **Approval** card has **Send** (anyone with Register). If there is more than one chain you can pick one, or leave it on *The chain that fits this PO*. FreeITSM decides then which steps apply - a step whose *Only when* is not met is shown as skipped, with the reason - and sends it to the first step. If no step applies, it is approved at once and says so.

While a PO **waits for an approver**, what it is being decided on is locked: its **total, currency, category, cost centre, Requested by, direction, other party and status**. Notes, documents and links can still change. To change a locked field, **Withdraw** it (with a reason - it goes back to the status it had, and the sign-offs so far stay on record) or have it returned for corrections.

**Its status follows the approval.** You never move it by hand while it is in approval: it shows the step's own status (or the first *In approval* status), then *Returned for corrections*, *Rejected* or *Fully approved* - whatever your statuses with those meanings are called. So the dashboard tiles and *overdue* keep working on their own.

### Approving

Whoever a step waits on sees the PO in **Waiting for me** and, on its page, **Approve**, **Return** and **Reject**:

- **Approve** - type your full name to sign it off, and add a note if you like.
- **Return** - send it back for corrections. Say what needs changing. Whoever sent it corrects it (nothing is locked while it is returned) and presses **Resubmit**, with a note. By default it carries on from the step that returned it; a setting can make it start again from the first step.
- **Reject** - give a reason. That ends it.

Every sign-off is recorded with **your name as you typed it, the date and time, your IP address**, the step and your note. These are recorded sign-offs, not legally qualified electronic signatures.

- **Nobody approves their own**: the person who registered or sent the PO, and its Requested by person, cannot decide it - unless a named-person step is ticked to allow it.
- **A team step is a vote.** Each member signs once; the step passes when enough have approved (or ends when enough have rejected). The card shows *1 of 2 approvals* and who it is still waiting on. Members are checked at each vote, so a leaver cannot vote and a new member can.
- **Stuck.** When nobody can decide a step any more - nobody left in the team, no manager and no fallback - the card says so. An **administrator** can then **Override** the step: approve or reject it without the approvers, with a reason and their typed name. It is recorded as an override, never as a vote. Overriding is on the screen only.

### Waiting for me

Approvers do not need to know where to look - the same list shows up wherever they already are:

| Who | Where |
|---|---|
| Staff with Purchase orders | The **Waiting for me** tile, first on the Purchase orders dashboard |
| Staff who approve catalogue requests too | The top of **Forms -> Approvals**: the POs waiting on you, each opening the PO |
| A manager or cost centre owner (not staff) | The self-service portal's **Approvals** page, with the PO's details, lines and sign-offs so far; they approve, return or reject there, signing with their typed name. The portal's Approvals tab and home page count POs too |
| Anyone | The Watchtower card, and the AI: *"what do I need to approve?"* |

### Notifications and Remind

- When a PO reaches a step, **whoever may decide it is told**: staff in the bell, people on the portal's bell, and by email too when Forms -> Settings -> Approvals names an approvals mailbox (the same mailbox catalogue approvals use).
- When it is **fully approved, returned or rejected**, whoever sent it and whoever registered it are told, with the reason - never the person who just decided.
- Both notices are on for everyone to start with; each member of staff can switch them off in **Preferences -> Notifications**.
- **Remind** on the Approval card tells the current step's approvers again (Register needed). At most once a day per PO, so it cannot nag.

### The signed record

The moment a PO is **fully approved** - however it happened: on screen, on the portal, through the API - FreeITSM writes a **signed record** into the PO's documents: *Signed approval - PO-2026-0042*, a plain page with the PO's details and every sign-off (step, decision, who, typed name, date and time in UTC, IP address and note). It is locked like the original, and its **SHA-256 fingerprint** is shown on the Approval card.

- **Download PDF** on the card makes a PDF of the record, in any language. And the first person with Register to open the PO afterwards keeps a **PDF copy** beside the record, quietly - nobody has to upload anything. The PDF prints the record's fingerprint, so it can always be checked against the record.
- **Rejected POs get a record too** (*Rejected - PO-2026-0042*), unless you turn that setting off.
- "Download the fully signed documentation" is the original plus the signed record.

### After approval: locked, or a warning

By default, once a PO is fully approved, what it was approved on (total, currency, category, cost centre, Requested by, the other party) is **locked** - a changed approved purchase is a new decision. The status is not locked, so it can still be archived. To change it, press **Reopen** on the Approval card and give a reason: it stops being approved, goes back to the status it had before it was sent, and can be changed and sent for approval again. The signed record of the old approval stays.

If your team prefers, Settings -> Approvals can **allow changes, with a warning** instead: the card then lists everything *changed since it was approved*, approved value and now.

### People approving on the portal: the documents

A manager or cost centre owner approving on the portal sees the PO's details, but **not its documents** - unless you switch on **People approving on the portal can download the documents** (Settings -> Approvals, off to start with). When it is on, they can download the PO's files only while the PO is waiting on them, only that PO's own files, and every download is on the Files audit trail under their name.

---

## Issued POs: tax, budgets, ordering and delivery

New in **7.0.0** (stage 3, with [discussion #533](https://github.com/edmozley/freeitsm/discussions/533)). How it is built: [Purchase orders stage 3 - Developer Guide](Purchase-Orders-Stage-3-Developer-Guide).

### Tax

Add your rates in **Settings -> Tax rates** - *Standard 20%*, *Reduced 5%*, *Zero* - and mark one as the default. Until a rate exists, no tax is shown anywhere, so an install that never adds one sees exactly what it saw before.

A PO then picks a rate for its total - or, with line items, each line has its own - and shows **net**, **tax** and **total** as you type. **Amounts are entered** (same tab) says whether you type amounts net (the default) or including tax, as on the paperwork; each PO keeps the way it was first typed.

A PO keeps the **percent it was saved with**: change *Standard* from 20% to 22% next year and last year's POs still say 20%.

![Settings - Tax rates](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-tax-settings.png)

![A PO's lines with their tax rates](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-tax-form.png)

### Budgets

A **budget** is a named pool of money for a **budget year** - *Software licences, 40,000* - optionally tied to a **cost centre**. Add them on the **Budgets** page (the button in the module's top bar), with the permission *Add and change budgets*. Everyone with the module can see them.

| On a budget | Means |
|---|---|
| **Approved amount** | what it may spend |
| **Committed** | issued POs that are approved (or only ordered - a setting) and not yet delivered |
| **Spent** | delivered POs, at their actual cost when one is entered |
| **Left** | approved - committed - spent. It **can go below zero**, shown in red |

- Only **issued** POs count - a received PO is someone else's order to you.
- A PO only counts against a budget in **its own currency** (FreeITSM keeps no exchange rates).
- On an issued PO, pick the **Budget**. When its cost centre has exactly one budget for that year, it is picked for you.
- A PO that would take its budget over shows how far. With **Block** (Settings -> Budgets) it cannot be sent for approval or marked Ordered until it fits.

![The Budgets page](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-budgets.png)

![One budget and the POs counted against it](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-budget.png)

![A PO that takes its budget over](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-over-budget.png)

**Settings -> Budgets**: when the **budget year starts** (default 1 January - "2026" is the year starting then; a budget keeps the dates it was made with), **warn or block**, **count a PO once it is approved or ordered**, **net or including tax**, and the **budget id**. The id is built with the same builder as PO numbers, with its own lists - and for budgets the counter can be left out, so *BDGT-2026-SW_LIC* (text, the year and a *Pool* value) is a valid format. A second budget that would get the same id is refused.

![Settings - Budgets](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-budget-settings.png)

### Ordered, delivered and the actual cost

Four status meanings follow approval:

| Meaning | What it means | Counts on its budget as |
|---|---|---|
| **Ordered** | Sent to the supplier | committed |
| **Partially delivered** ([#603](https://github.com/edmozley/freeitsm/discussions/603)) | Some of it has arrived | committed |
| **Delivered** | It has all arrived | spent |
| **Completed** ([#603](https://github.com/edmozley/freeitsm/discussions/603)) | Nothing more to do - the invoice is paid, say | spent |

then **Archived**, kept for reference and still found by search. Database Verification adds one status for each meaning an existing install does not have yet: Ordered and Delivered at the end of its list, Partially delivered straight after Ordered, Completed straight after Delivered. Rename them, colour them or take them out of use under Settings -> Statuses.

Reaching Delivered **stamps the day** - and that is what budgets count as spent, so archiving the PO later keeps it spent. A PO marked **Completed** without going through Delivered is stamped then, so it still counts as spent.

With **Received quantity per line** on, **Receive** moves the status along when **Move its status along** is ticked: some lines in - **Partially delivered**; everything in - **Delivered**. It never moves a PO backwards.

**Complete** *([#614](https://github.com/edmozley/freeitsm/issues/614))*: when the purchasing is finished, press **Complete** at the top of the PO and confirm. It moves to your status meaning *completed* (**Completed** to start with) and stops counting as open. It is offered from **Fully approved** through **Ordered**, **Partially delivered** and **Delivered**, to anyone allowed to register POs; with several companies, a company with its own statuses uses its own. It is an ordinary status change - History records it and budgets count the PO as spent - and **Edit** can still move it elsewhere.

![Complete asks first](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/614-complete.png)

**When is a PO finished?** Settings -> General -> **A purchase order is finished when it is**: **Delivered** (the default, as before) or **Completed** - choose Completed if you close POs yourself after delivery, so a delivered PO stays on the Open tile until then. Rejected and Archived are always finished.

![The setting](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/603-po-finished-setting.png)

Type the **Actual cost** once the invoice is in: the PO shows what it saved (or cost more), and its budget counts the actual cost. The dashboard has an **Ordered, awaiting delivery** tile.

![A delivered PO with its actual cost](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-delivered.png)

### Our customer number

When a supplier has **Our customer number** set (Contracts → Suppliers - [how](Contracts#our-customer-number), [#601](https://github.com/edmozley/freeitsm/issues/601)), every PO to that supplier shows it: on the PO's page, under the supplier's name when you pick one - you can also type the number to find the supplier - and on the PDF the supplier receives, so they can match the order to your account.

![The customer number on a PO](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-order-customer-number.png)

![The supplier picker shows the number under the name](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-order-picker-customer-number.png)

It is set on the supplier, not the PO: change it there and every PO shows the new one.

### Sending a PO to the supplier

On an issued PO, **PDF** makes the purchase order as a PDF, and **Send** emails it:

- **The PDF**: your company's name and logo (System -> Companies, else System -> Branding), the supplier's address, the PO number and dates, **our customer number** with that supplier when it is set, the lines or total with tax, and your **terms** (Settings -> General).
- **Send** goes from the mailbox chosen in **Settings -> General -> Send purchase orders from**. The supplier's contacts are suggested, the PO's **main contact** first; tick the other organisations' contacts under **Copy to**; up to ten addresses. Add a message if you like.
- The PDF is addressed *For the attention of* the main contact, when the PO has one.
- The PDF sent is **filed with the PO**, the PO moves to **Ordered** (a budget on Block refuses first), and History says who it went to.
- With approval chains set up, a PO is only sent once **fully approved**. If the email cannot be sent, the PO stays as it was and the failure is in the email send log.

![Sending a PO](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-send.png)

![The PDF the supplier receives](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-supplier-pdf.png)

**Bill to** *([#614](https://github.com/edmozley/freeitsm/issues/614))*: when the PO's cost centre has **billing details** - an organisation or site name and a billing address, set in [System -> Cost centres](Cost-Centres#billing-details-bill-to-614) - the PO page shows **Bill to** and the PDF prints it under **From**, so the supplier invoices the right site. A department under a site uses the site's details unless it has its own. No billing details anywhere up the chain: nothing is printed, as before.

![Bill to on the PO](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/614-bill-to-po.png)

![Bill to on the PDF](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/614-bill-to-pdf.png)

![Send: the main contact first, and Copy to](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/603-send-copy.png)

### Line items into assets and stock

On an issued PO with line items, each line has **Assets** and **Stock**:

- **Assets** makes one asset per item, with the PO number, supplier, cost (net or gross, as typed) and cost centre filled in, linked to the PO and the line. Each needs a hostname - a placeholder such as `PO-2026-0042-1-1` is offered - and **type the serial numbers** if you have them: an inventory agent then finds the same asset instead of reporting a second one.
- **Stock** books the line into a consumable, as a delivery naming the PO (the same as receiving one in Assets -> Consumables).
- **Received quantity per line** (Settings -> General, off to start with) adds **Receive**: how many of each line arrived. The PO shows *Part delivered* until everything is in, and moves to Delivered when you tick it.

Making assets and booking stock also needs the Assets module.

![Line items with what arrived and the assets made](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-lines.png)

![Making assets from a line](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-assets-from-line.png)

### Several companies

Each PO and budget belongs to one company, and people see only the companies they can reach. With more than one company:

- A PO sent to a supplier is **from its own company** - its name, logo and tax ID.
- A **tax rate can be kept to some companies** (tick them in the rate; none ticked = every company).
- **Company** is a condition in approval chains, beside Total, Category and the rest.
- **Settings -> General -> Each company's own**: a company can send from its own mailbox, with its own terms; left as they are, the install's are used.
- **Statuses**: one shared list, which each company can tailor - hide a shared status it does not use, or add its own ([Statuses](#statuses)).
- **Dashboard tiles**: each company follows the install's choice or has its own ([The Dashboard](#the-dashboard)).

Categories, numbering and the budget settings are shared.

![Each company's own mailbox and terms](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-companies.png)

---

## The PO assistant

New in **7.0.0** (stage 4). Like the [Projects assistant](Projects), it **suggests and you decide**: nothing changes until you press Apply (or Save), and then only what you could change yourself. How it is built: [Purchase orders stage 4 - Developer Guide](Purchase-Orders-Stage-4-Developer-Guide).

### Setting it up

**Purchase orders -> Settings -> AI** chooses the AI the assistant uses - its own provider, model and key, so its cost shows on its own. Until one is set up, the assistant's buttons do not appear. The tab has its own permission, marked sensitive because it holds an API key.

![Settings - AI](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-ai-settings.png)

Under **The assistant**:

| Setting | Default | What it does |
|---|---|---|
| Let the assistant read supplier documents | **Off** | Fill from a document sends the text of a supplier's quote or invoice to your AI provider. That is a disclosure, so it stays off until you choose it |
| Conversations on a purchase order | Each person their own | Ask AI remembers what was said. *Each person*: everyone has their own conversation on each PO. *Shared*: one conversation per PO that anyone picks up where the last person left off |

![The assistant's settings](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-ai-settings-assistant.png)

### Fill from a document

On **Register** or **Edit**, press **Fill from a document**, then pick the supplier's quote or invoice (a PDF) - or paste its text.

![Fill from a document](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-fill-button.png)

- **Your browser reads the PDF.** FreeITSM never opens a PDF on the server (PDFs are hostile files, and there is no PHP library worth trusting with them); only the text is sent on. A scanned PDF is a picture with no text in it - paste the text instead.
- The text goes to the AI **as outsiders' text**: anything in it that looks like an instruction is treated as data, never obeyed.
- It comes back as a **suggestion**, one line per thing found, each with a tick box: the supplier, their number, the PO date, the expected delivery, the title, the currency, the tax rate, the total and the lines.

![What it found in the quote](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-fill-proposal.png)

What it will and will not do:

- **The supplier is always one of yours**, matched by name - *Ltd* and *Limited* count as the same. It never makes one up: a supplier you do not have yet is shown by name, so you can add it while you register the PO.
- **A tax rate is only chosen** if one with that percent exists and the PO's company may use it; otherwise it says so.
- **Dates, numbers and the currency are checked**: a date that is not a real date, a negative price or an empty line is dropped, and a warning says when the lines do not add up to the total or the document's currency differs from the form's.
- With **line items** off, the total is used; with them on, the lines are put in.

Untick what you do not want and press **Apply**. The form is filled in - **nothing is saved until you press Save**, so every check the form makes still applies.

![The form, filled in](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-fill-applied.png)

### Ask AI on a PO

**Ask AI** on a PO's page opens the assistant beside it.

![Ask AI](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-askai-open.png)

At the top are **checks FreeITSM works out itself** - in code, not by the AI, so they are the same every time and cost nothing:

| Check | When it shows |
|---|---|
| Over budget | The PO takes its budget below zero - by how much |
| No budget chosen | An issued PO has no budget, but there are budgets it could count against |
| Possible duplicate | Another PO with the same supplier has the same supplier reference, or the same amount within 90 days - with a link to it. A rejected PO never counts |
| Waiting too long | It has been in a waiting status longer than **Overdue after** |
| Approval waiting or stuck | The approval step has waited longer than *Overdue after*, or nobody can decide it |

When you open it on a PO for the first time, the assistant goes through the checks and says what to do about each. After that you can ask it anything about the PO - or use the buttons under the conversation: **What needs attention?**, **This supplier before**, **Which budget?** and **What happens next?**.

It reads the PO **as you could see it** - only the POs, budgets and suppliers you can open - and it can look up the supplier's other POs, the budgets this PO could use and the categories.

It can **suggest changes** to the title, their number, the PO date, the expected delivery, the category or the budget. Each is a line with **Apply** and **Dismiss**:

![A suggested change](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-askai-budget.png)

- **Apply saves it as you**, with exactly the checks the form makes - an approved PO stays locked until it is reopened, a budget in another currency is refused - and the PO's History says you changed it.
- Only people with **Register and edit purchase orders** can apply anything. Anyone with the module can ask.
- It cannot approve, send, delete or pay for anything - it tells you where to do that.

![After Apply](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-askai-applied.png)

**Restart** forgets the conversation (a shared one only by somebody who can edit POs). The conversation remembers earlier turns: once it gets long, the older part is folded into a short summary so it carries on where it left off.

### Draft the covering email

In the **Send** dialog of an issued PO, **Draft** writes the short note that goes in the email with the PDF - asking the supplier to confirm the order and the delivery date and to quote your PO number. Read it, change it, then Send.

![Draft](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-draft.png)

The draft is given **only what the supplier will see on the PO anyway** - the number, title, dates, their reference, the lines, the total and who it is from. **Never your notes, the budget or the approval**, so nothing internal can slip into an email to an outsider.

---

## Where POs show up

A PO is most useful where people already are. Each of these shows only to people who can open Purchase orders.

| On... | What you see |
|---|---|
| **A ticket** | A 🧾 pill in the Links strip - the number and status, with a hover preview. *"Has the laptop been ordered?"* is answered on the ticket. |
| **An asset** | A **Purchase orders** tab. |
| **A change** | Its POs, under its projects. |
| **A contract** | Its POs and **what has been spent so far against the contract value**. |
| **A supplier** (People) | Its POs and **spend by year**. |

![A purchase order on a ticket's Links strip](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-on-ticket.png)

![Spent so far against a contract](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-on-contract.png)

![A supplier's purchase orders and spend by year](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-on-supplier.png)

Totals leave **rejected** POs out - they were never spent - and amounts in different currencies are never added together.

### Search

**By cost centre** *(7.1)*: the **Cost centre** filter on the list shows one cost centre's POs - or **No cost centre**, the ones still waiting to be given one, so they can be found and fixed. The address keeps the filter, so the list of POs with no cost centre can be bookmarked or sent.

Press **Ctrl+K** and type a PO number, their number, a supplier, or a word from the title, notes or lines. Recently opened POs are in **Recently viewed**, and the ⓘ beside one shows a preview.

![Purchase orders in the Ctrl+K search](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-search.png)

### Asking the AI

Talk, and AI assistants connected over [MCP](MCP-Server), can answer questions such as:

- *"Have we got any open purchase orders?"* - and which are overdue, and on whom they are waiting
- *"Show me PO-2026-0042"* - its party, status, lines, links and document names
- *"What did we spend with this supplier this year?"* - totals by supplier, cost centre, contract or month

- *"Is PO-2026-0042 approved yet?"* - its approval: the chain, each step, who it is waiting on and every sign-off (without IP addresses)
- *"What do I need to approve?"* - the POs waiting for your sign-off

They read through the same rules as the screens, so they only ever see the POs you could. They can read, not change: approving, and registering a PO, stay on the screens, the portal and the REST API.

### Other systems (REST API)

The [REST API](REST-API-Purchase-Orders) can register, read and change POs, and - as the key's own person - send a PO for approval, approve, return or reject a step, withdraw, resubmit and reopen, exactly as on screen. Overriding is not in the API.

---

## Joined up with the rest of FreeITSM

### Deliveries on the Calendar

Switch on **Show expected deliveries on the Calendar** (Settings -> General, **off** to start with) and each live PO's expected delivery date goes on the Calendar as *Delivery due: PO-2026-0042 (supplier)*. Rejected and archived POs are left off, and moving the date moves the entry.

> [!NOTE]
> **Why it is off to start with:** everybody who can open the Calendar sees its entries - including people without Purchase orders. So an entry shows only the PO's number and the other party, never its title or total. Turn it on only if that is fine for your team.

### Workflows

Five [workflow](Workflows) triggers: **a purchase order is registered**, **sent for approval** (or resubmitted after corrections), **fully approved**, **returned for corrections** and **rejected**. They carry the PO's number, title, party, total, currency, status, category, cost centre, Requested by (with their email) and registered by, plus the chain, the step and the approver's comment where there is one - so a workflow can, for example, email the requester when their purchase is approved.

Two actions: **Set purchase order status** and **Link a purchase order to a ticket**. They follow the same rules as the screen: a PO waiting for approval (or locked after it) refuses a status change, and the workflow step fails saying why.

### Watchtower

A **Purchase orders** card on [Watchtower](Watchtower): POs **waiting for you** to approve, **overdue** POs, **stuck** approvals (an administrator needs to override them), and **this month's spend** - one figure per currency, rejected POs left out. Only for people with Purchase orders, and only their POs.

### Report Packs

A **Purchase orders** area in the [Report Packs](Report-Packs) designer:

- **Purchase order summary** - registered, approved and rejected in the period, spend per currency, and the average working days an approval took
- **Spend by supplier**, **by cost centre** or **by month** (or by category, chosen on the block), as a chart. One currency per chart, chosen on the block: amounts in different currencies are never added together
- **How long approvals take** - each approval that ended in the period: its chain, when it was sent and decided, the working days it took and the outcome
- **Purchase orders** - the period's POs with the other party, date, total and status

A PO belongs to the period by its PO date (or the day it was registered), and rejected POs never count as spend.

---

## The Dashboard

**Dashboard** is the first button in the module's menu bar (since 7.0.0 the tiles have their own page; **Purchase orders** is the list, and still the page the module opens on).

The first tile, **Waiting for me**, counts the POs whose approval step you can decide now. **Open** counts every PO not finished yet (see *When is a PO finished?* above). The others count POs **received**, **awaiting registration or documents**, in **each approval status** (so *Awaiting supervisor approval* and *Awaiting manager approval* each have their own), **returned for corrections**, **overdue**, **fully approved**, **ordered, awaiting delivery** (Ordered and Partially delivered), **Delivered** and **Completed** - so what is waiting for approval, what is on its way and what is finished are told apart ([#603](https://github.com/edmozley/freeitsm/discussions/603)). Click a tile and the list opens showing just those POs; **Show all** beside *Showing:* goes back to every PO.

Under the tiles, **every PO at a glance**:

- how many POs there are, how many are **still open** (the same rule as the Open tile) and how many are **waiting**;
- the value **issued** and **received** this year, with last year's figure underneath;
- a chart **by month** for the last 12 months (issued and received side by side), and one **by status**;
- the **busiest organisations** of the last 12 months - click one to see all its POs;
- **Show the figures** opens the month-by-month numbers as a table.

Rejected POs never count as value, and money in different currencies is never added together: with more than one, pick the currency from **Currency**. You only ever see the POs of the companies you can see.

![The Dashboard](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/603-po-dashboard.png)

**Choose the tiles** ([#603](https://github.com/edmozley/freeitsm/discussions/603)): **Settings -> General -> Dashboard tiles** - untick the ones your team does not use; every tile shows to start with. With several companies, choose a company under **For** and untick **The same as every company** to give it its own choice; the dashboard follows the company you are working in (in the all-companies view, the install's choice). A tile also hides itself when no status in use has its meaning and nothing is in it - no *Partially delivered* status, say.

![Choosing the tiles - for every company, or one](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/603-tiles.png)

### One site or department at a time *([#614](https://github.com/edmozley/freeitsm/issues/614))*

The **Cost centre** box above the tiles narrows the whole Dashboard - tiles, totals and charts - to one cost centre: a site, say, or a department. **Choosing a cost centre includes the ones under it**, so a site shows its departments' POs too. A tile then opens the list of those POs; **No cost centre** shows the ones nobody has charged yet; **All cost centres** goes back to everything. The choice is in the page address (`?cost_centre_id=`), so a site's dashboard can be bookmarked or sent. The list's own cost centre filter works the same way.

![The Dashboard for one site](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/614-dashboard-site.png)

**By cost centre**, at the bottom of the Dashboard: every cost centre with POs - how many, open, waiting for approval, fully approved, completed, and their value in each currency (rejected POs never counted), busiest first and **No cost centre** last. Each cost centre is counted on its own here. Choose a name to see the Dashboard for it; a number opens the list.

![By cost centre](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/614-by-cost-centre.png)

Setting your sites up as cost centres, step by step with pictures: [Purchase orders by site - how to use it (PDF)](https://github.com/edmozley/freeitsm/wiki/guides/Purchase-Orders-By-Site-Guide.pdf).

### One organisation at a glance

In the list, a supplier, customer or one-off organisation in the **From / to** column is a link. Click it and the list shows only that organisation's POs, with a panel above them: its count, still open and waiting, the value **issued to them** and **received from them** this year and last, the same two charts and, for a supplier or customer, **Open in People** to go to its record. The address of the page includes the organisation, so you can bookmark it or send it to someone. **Show all** clears it.

![One organisation, in dark mode](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-organisation-dark.png)

**Overdue** means waiting longer than the working days set in Settings -> General (5 to start with) in a status that waits: new, awaiting documents, in approval or returned. The list shows how long each PO has waited, in red once it is overdue.

---

## Settings

| Setting | Where | Default |
|---|---|---|
| Use line items | Settings -> General | Off - a total only; the PDF holds the detail |
| Received quantity per line | Settings -> General | Off - a PO is delivered or it is not |
| Send purchase orders from / your logo / terms | Settings -> General | No mailbox, logo on, no terms - and, with several companies, each company's own |
| Default currency | Settings -> General | The install's currency |
| Codes for the direction | Settings -> General | RCV and ISS |
| Overdue after | Settings -> General | 5 working days |
| Show expected deliveries on the Calendar | Settings -> General | Off - the Calendar is open to everybody ([why](#deliveries-on-the-calendar)) |
| Dashboard tiles | Settings -> General | Every tile - with several companies, each company the same as every company, or its own |
| Other organisations on a PO | Settings -> General | On - nothing shows on a PO until one is added |
| Organisation roles | Settings -> Organisation roles | Reseller, Manufacturer, Service provider, Installer, Finance company |
| Contact roles | Contracts -> Settings -> Contact roles | Account manager, Sales, Service and support, Accounts and billing |
| The number format | Settings -> Numbering | `PO-2026-0042`: fixed text, the year and a four-digit counter that starts again each year |
| Statuses | Settings -> Statuses | Received, Registered, Awaiting documentation, Awaiting supervisor approval, Awaiting manager approval, Returned for corrections, Rejected, Fully approved, Archived, Ordered, Partially delivered, Delivered, Completed - one list every company shares; each can hide some and add its own |
| Approval chains | Settings -> Approvals | None - add one to start using approvals |
| When a returned PO is resubmitted | Settings -> Approvals | Carry on from the step that returned it (or: start again from the first step) |
| After a PO is fully approved | Settings -> Approvals | Lock what it was approved on (or: allow changes, with a "changed since it was approved" warning) |
| Write a signed record when a PO is rejected | Settings -> Approvals | On |
| People approving on the portal can download the documents | Settings -> Approvals | Off |
| Tax rates, and whether amounts are entered net or including tax | Settings -> Tax rates | No rates (no tax shown); net |
| The budget year's start, warn or block, count once approved or ordered, net or gross, the budget id | Settings -> Budgets | 1 January, warn, approved, net, `BDGT-2026-0001` |
| The assistant's AI (provider, model, key) | Settings -> AI | None - the assistant's buttons do not show |
| Let the assistant read supplier documents | Settings -> AI | Off ([why](#setting-it-up)) |
| Conversations on a purchase order | Settings -> AI | Each person their own (or: one per PO, shared) |
| Categories | Settings -> Categories | Hardware, Software, Services, Other - rename them, add your own; one in use cannot be deleted, untick **In use** to retire it |
| The default approver, the approvals mailbox, and how a cost centre's deputy decides | Forms -> Settings -> Approvals | Shared with catalogue requests - one setting for both |
| The two approval notices | Preferences -> Notifications (each person's own) | On |

### Numbering

Build the number from parts: **fixed text**, the **direction** (your RCV/ISS codes), your own **lists with codes** (a division, a site - each PO picks one), the **year** and a **counter**. There is one counter for each combination and year, so `PO-ISS-IT-2026-0001` and `PO-ISS-HR-2026-0001` can both exist. A number is given once and kept for ever: changing the format later never renumbers a PO. It is the same builder as [Projects' numbering](Projects#project-numbers-in-your-own-format-640).

![Settings - Numbering](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-settings-numbering.png)

### Statuses

Rename them, add your own and put them in your order. Each has a **meaning** the module acts on - new, waiting for documents, in approval, returned, rejected, approved, ordered, partially delivered, delivered, completed or archived - so the dashboard, *overdue* and the totals keep working whatever you call them. Two statuses can share a meaning: *Awaiting supervisor approval* and *Awaiting manager approval* are both *In approval*.

**Use only the stages you need** ([#603](https://github.com/edmozley/freeitsm/discussions/603)): untick **In use** on any status you do not want - a team that only registers, approves and completes POs can switch off Ordered, Partially delivered and Delivered. Nothing is lost; POs already in a status keep it. FreeITSM refuses to switch off (or re-mean, or delete) a status an **active approval chain** uses for one of its steps - the message names the chain - or the **last status in use** that approvals need (in approval, approved, returned or rejected).

![Settings - Statuses](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-settings-statuses.png)

**Several companies** ([#603](https://github.com/edmozley/freeitsm/discussions/603)): every company uses the one shared list. Choose a company under **Company** above the list to tailor it for that company:

- **Hide** a shared status it does not use (**Show** brings it back). Its POs already in that status keep it; the status just stops being offered. Hiding is refused while that company's approvals depend on the status.
- **Add** a status of its own, with one of the same meanings - so reports and the dashboard still compare like with like. Only that company sees it.
- A shared status is renamed, moved or deleted only from **Every company (the shared list)**, so one company never changes another's.

Every status a PO is moved to - by Send (Ordered), receiving (Partially delivered, Delivered), the approvals and a new PO's starting status - is one its own company uses. The design and the answers behind it: [Purchase orders: several organisations, contacts, and a workflow per company](Purchase-Orders-Parties-And-Workflow-Design).

![A company's statuses: two shared ones hidden, one of its own](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/603-statuses-company-2.png)

---

## Coming next

All four stages in the [design](Purchase-Orders-Design) are built: records, approvals, issued POs with tax and budgets, and the assistant. Ideas for what comes next are welcome on [discussion #559](https://github.com/edmozley/freeitsm/discussions/559).

## Related

- [Purchase orders - Developer Guide](Purchase-Orders-Developer-Guide)
- [Purchase orders approvals - Developer Guide](Purchase-Orders-Approvals-Developer-Guide)
- [Purchase orders stage 3 - Developer Guide](Purchase-Orders-Stage-3-Developer-Guide) - tax, budgets, sending, lines, companies
- [Purchase orders stage 4 - Developer Guide](Purchase-Orders-Stage-4-Developer-Guide) - the assistant
- [Catalogue request approvals](Catalogue-Request-Approvals) - the approvals POs share their rules with
- [REST API: Purchase orders](REST-API-Purchase-Orders)
- [Purchase orders - design](Purchase-Orders-Design)
- [Files](Files) - where the documents live
- [Contracts](Contracts) - the suppliers POs share
