# 🧾 Purchase orders

One place for every purchase order your team **receives** or **issues** - its details, its paperwork, where it stands and who has done what. Months or years later, search for it and everything is there, instead of in somebody's email or a shared folder.

New in **7.0.0**. Asked for in [discussion #559](https://github.com/edmozley/freeitsm/discussions/559), with the issued side from [discussion #533](https://github.com/edmozley/freeitsm/discussions/533). How it is built: [Purchase orders - Developer Guide](Purchase-Orders-Developer-Guide). For other systems: [REST API: Purchase orders](REST-API-Purchase-Orders). Why it works this way: [Purchase orders - design](Purchase-Orders-Design). A walk-through with pictures: [Purchase orders - how to use it (PDF)](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/guides/Purchase-Orders-Guide.pdf).

---

## What it does, in one screen

| | |
|---|---|
| 📋 **Register** | A PO you received or issued: who it is from or to, their PO number, the date, the total (or line items), a cost centre and the contract it is bought under. |
| 🔢 **Your own numbers** | FreeITSM gives every PO its own number in a format you build - `PO-2026-0042` to start with. Issued once, never renumbered. |
| 📎 **Documents** | The original PO and every supporting paper, kept in **Files** with versions and fingerprints. The original is locked. |
| 🚦 **Dashboard** | Tiles for received, waiting for documents, each approval status, returned, **overdue** and fully approved - click one for those POs. |
| 🔗 **Joined up** | Link a PO to the ticket, change, project, asset or licence it was for. It shows on each of them, and on its contract and supplier. |
| 🔎 **Found anywhere** | Ctrl+K search by number, their number, supplier or any word, with a hover preview. |
| 🤖 **Ask about it** | "Have we got any open purchase orders?" - Talk and AI assistants can answer, seeing only what you could. |

![The dashboard and the list](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-list.png)

---

## Getting started

1. **System -> Modules**: Purchase orders is a module like any other. Give it to the people who need it - it can be the **only** module someone has.
2. **System -> Roles**: seeing POs needs only the module. Registering and editing needs **Register and edit purchase orders**; deleting needs **Delete purchase orders for good**. Each settings tab has its own permission too.
3. **Purchase orders -> Settings**: check the number format, the statuses and when a PO counts as overdue. The defaults work as they are.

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

The number is given when you save. Everything you change afterwards is kept on the PO's **history**.

---

## A PO's page

![One purchase order](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-view.png)

### Documents

Add the **original** PO first and tick **This is the original**.

- The original is **locked**: a later file - even one with the same name - is kept beside it and never replaces it.
- Every document is kept in **Files** with its SHA-256 fingerprint and its versions, and every download is recorded. Your backups include them.
- **Only people who can see the PO can open its documents.** Its folder in Files follows the PO's own permissions and cannot be shared by hand, so nothing leaks around them.

### Linked records

Link the PO to the **ticket** that asked for the purchase, the **asset** it bought, or a **change**, **project** or **software licence**. People only see links to records they could open anyway.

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

Press **Ctrl+K** and type a PO number, their number, a supplier, or a word from the title, notes or lines. Recently opened POs are in **Recently viewed**, and the ⓘ beside one shows a preview.

![Purchase orders in the Ctrl+K search](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-search.png)

### Asking the AI

Talk, and AI assistants connected over [MCP](MCP-Server), can answer questions such as:

- *"Have we got any open purchase orders?"* - and which are overdue, and on whom they are waiting
- *"Show me PO-2026-0042"* - its party, status, lines, links and document names
- *"What did we spend with this supplier this year?"* - totals by supplier, cost centre, contract or month

They read through the same rules as the screens, so they only ever see the POs you could. They can read, not change: registering a PO through the AI waits until approvals exist, and will then ask you to confirm.

---

## The dashboard

The tiles count POs **received**, **awaiting registration or documents**, in **each approval status** (so *Awaiting supervisor approval* and *Awaiting manager approval* each have their own), **returned for corrections**, **overdue** and **fully approved**. Click a tile to see those POs.

**Overdue** means waiting longer than the working days set in Settings -> General (5 to start with) in a status that waits: new, awaiting documents, in approval or returned. The list shows how long each PO has waited, in red once it is overdue.

---

## Settings

| Setting | Where | Default |
|---|---|---|
| Use line items | Settings -> General | Off - a total only; the PDF holds the detail |
| Default currency | Settings -> General | The install's currency |
| Codes for the direction | Settings -> General | RCV and ISS |
| Overdue after | Settings -> General | 5 working days |
| The number format | Settings -> Numbering | `PO-2026-0042`: fixed text, the year and a four-digit counter that starts again each year |
| Statuses | Settings -> Statuses | Received, Registered, Awaiting documentation, Awaiting supervisor approval, Awaiting manager approval, Returned for corrections, Rejected, Fully approved, Archived |

### Numbering

Build the number from parts: **fixed text**, the **direction** (your RCV/ISS codes), your own **lists with codes** (a division, a site - each PO picks one), the **year** and a **counter**. There is one counter for each combination and year, so `PO-ISS-IT-2026-0001` and `PO-ISS-HR-2026-0001` can both exist. A number is given once and kept for ever: changing the format later never renumbers a PO. It is the same builder as [Projects' numbering](Projects#project-numbers-in-your-own-format-640).

![Settings - Numbering](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-settings-numbering.png)

### Statuses

Rename them, add your own and put them in your order. Each has a **meaning** the module acts on - new, waiting for documents, in approval, returned, rejected, approved or archived - so the dashboard, *overdue* and the totals keep working whatever you call them. Two statuses can share a meaning: *Awaiting supervisor approval* and *Awaiting manager approval* are both *In approval*.

![Settings - Statuses](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/purchase-orders-settings-statuses.png)

---

## Coming next

From the [design](Purchase-Orders-Design):

- **Stage 2 - approvals**: approval chains like catalogue requests (supervisor, then manager; *only when the total is over...*), recorded sign-offs and a signed approval page, *Waiting for me*, notifications, Watchtower, workflow triggers and a category on every PO.
- **Stage 3 - issued POs and budgets**: approving before issuing, cost-centre budgets with a warning (or a block) when a PO goes over, the issued PO as a PDF emailed to the supplier, VAT, and turning line items into assets and stock.

## Related

- [Purchase orders - Developer Guide](Purchase-Orders-Developer-Guide)
- [REST API: Purchase orders](REST-API-Purchase-Orders)
- [Purchase orders - design](Purchase-Orders-Design)
- [Files](Files) - where the documents live
- [Contracts](Contracts) - the suppliers POs share
