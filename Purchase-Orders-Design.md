# 🧾 Purchase orders - design

**Status: AGREED** (18 Dec 2026) - stage 1 is being built. For [discussion #559](https://github.com/edmozley/freeitsm/discussions/559), raised by @acelr22, with @Shadowtech87's related [discussion #533](https://github.com/edmozley/freeitsm/discussions/533) (an IT budget). The questions at the end were answered by @Shadowtech87 on 18 Dec; @acelr22 can still adjust anything before stage 1 ships.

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

**A PO record:** an automatic internal number (`PO-2026-0042`, the format a setting), **direction** (*received* or *issued* - see below), the other party (a **supplier or a customer**, with a quick *add new* from the PO form), their own PO number, the date, a title, a total and currency, **optional line items** (description, quantity, unit price - the total is then added up from them), an optional cost centre and contract, notes, its status, its documents, its approval chain and its history.

**Numbering** uses the same pattern engine as asset tags: placeholders for the year and a sequence (and the other variables asset tags offer), a sequence that can **reset each year**, and the same engine later names budgets (#533). Default `PO-{YYYY}-{####}`, resetting yearly.

**Line items** are in the record from day one but optional (a setting): a team that only needs a total never sees them. Later stages can turn a line into an asset or consumable stock (a laptop into Assets, ten mice into Consumables) - not in stage 1.

**Statuses:** seeded with @acelr22's nine. Each status has a fixed **meaning** the module acts on (new, waiting for documents, in approval, returned, rejected, approved, archived), like ticket statuses - so you can rename them and add your own without breaking reports.

**Returned for corrections:** an approver can send a PO back with a reason. It goes to whoever registered it, who fixes it and sends it on. By default the chain carries on from the step that returned it; a setting makes it start again from the first step instead.

**Screens:**

- **The list** - every PO with its status, who it is waiting on and for how long, with filters (status, supplier, waiting on me, date range) and full search: number, supplier, their PO number, title, notes.
- **A PO's page** - details, documents, the approval chain with its sign-offs, and the history.
- **Waiting for me** - for approvers. Staff decide in FreeITSM; people without an analyst account decide on the portal's **Approvals** page, as catalogue requests do today. Both work from the start - no choice to make.
- **Settings** - number format, statuses, approval chains, who is told, retention.

**Received and issued:** stage 1 keeps records of **both** - a PO someone sent you, and a PO you issued - because the record carries `direction` from day one. Approving POs before they are issued, and budgets, come in stage 3 (#533).

## Settings

| Setting | Level | Default |
|---|---|---|
| PO number format | Purchase orders -> Settings | `PO-{YYYY}-{####}`, sequence reset yearly - the asset-tag pattern engine |
| Use line items | Purchase orders -> Settings | off (a total only); on shows a lines table on every PO |
| Statuses (names, order, meaning) | Purchase orders -> Settings | the nine above |
| Approval chains, and which POs use which (by category, or an *Only when* on the total) | Purchase orders -> Settings | one chain: supervisor, then manager |
| Who is told when a PO is registered or approved | Purchase orders -> Settings | the approvers and the person who registered it |
| When a returned PO comes back | Purchase orders -> Settings | carry on from the step that returned it (or: start again from the first step) |
| Keep records for | Purchase orders -> Settings | forever (or: delete after N years, with a warning first) |
| Separate companies | per company, like Contracts | a single-company install just has the one - nothing to set |
| Register POs; approve; see all POs; manage settings | System -> Roles, under Purchase orders | not granted |

## Stages

1. **Records** - the module, permissions, numbering, statuses, received and issued, supplier or customer, optional line items, the module-managed Files folder, register / edit / search / list, history. Usable on its own as a records system.
2. **Approvals** - the approval-steps rules extracted and used for POs, notifications, Waiting for me (staff and portal), sign-offs, Returned for corrections, the signed approval page, Watchtower and workflow triggers.
3. **Issued POs and budgets** - with @Shadowtech87's #533: approving POs before they are issued, cost-centre budgets, what is committed against them, and turning line items into assets and consumable stock.

## Not in this

- A purchasing request portal (people asking to buy things) - the catalogue already does requests.
- Invoices, goods received, three-way matching, payments.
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
| 18 Dec 2026 | PO numbering | a fixed format / **the asset-tag pattern engine** | the same engine as asset tags: variables, sequence, yearly reset; reused for budgets later | @Shadowtech87 asked for it; one engine instead of two | @Shadowtech87, me |
| 18 Dec 2026 | Who the other party is | suppliers only / **a supplier or a customer** | a supplier or customer record with a quick add | in-house IT issues POs to suppliers; an MSP receives them from customers - both are real | @Shadowtech87, me |
| 18 Dec 2026 | Received or issued in stage 1 | received only / **both as records** | both as records in stage 1; approving before issuing in stage 3 | the direction field makes it free; @Shadowtech87 issues, @acelr22 receives | me |
| 18 Dec 2026 | Sign-offs | **recorded sign-off** / legal e-signature | recorded sign-off (stage 2), as proposed | @Shadowtech87: fine for them, paper copies kept too | @Shadowtech87 |
| 18 Dec 2026 | Start building | wait for @acelr22 / **start stage 1** | start stage 1 | nothing @acelr22 could answer changes stage 1's shape - line items are optional either way | Ed |
