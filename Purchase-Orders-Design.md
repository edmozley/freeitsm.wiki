# 🧾 Purchase orders - design

**Status: PROPOSAL** (18 Dec 2026) - for [discussion #559](https://github.com/edmozley/freeitsm/discussions/559), raised by @acelr22, with @Shadowtech87's related [discussion #533](https://github.com/edmozley/freeitsm/discussions/533) (an IT budget). Nothing is built yet. Building starts once the questions at the end are answered.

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

**A PO record:** an automatic internal number (`PO-2026-0042`, the format a setting), **direction** (*received* or *issued* - see below), the supplier, their own PO number, the date received, a title, a total and currency, an optional cost centre and contract, notes, its status, its documents, its approval chain and its history.

**Statuses:** seeded with @acelr22's nine. Each status has a fixed **meaning** the module acts on (new, waiting for documents, in approval, returned, rejected, approved, archived), like ticket statuses (question 1).

**Returned for corrections:** an approver can send a PO back with a reason. It goes to whoever registered it, who fixes it and sends it on, and the chain picks up again (question 4).

**Screens:**

- **The list** - every PO with its status, who it is waiting on and for how long, with filters (status, supplier, waiting on me, date range) and full search: number, supplier, their PO number, title, notes.
- **A PO's page** - details, documents, the approval chain with its sign-offs, and the history.
- **Waiting for me** - for approvers. Staff decide in FreeITSM; people without an analyst account decide on the portal's **Approvals** page, as catalogue requests do today (question 2).
- **Settings** - number format, statuses, approval chains, who is told, retention.

**Received and issued:** v1 builds **received** (this request), but the record carries `direction` from day one so **issued** POs (#533) can be added without reshaping anything.

## Settings

| Setting | Level | Default |
|---|---|---|
| PO number format | Purchase orders -> Settings | `PO-{year}-{seq}` |
| Statuses (names, order, meaning) | Purchase orders -> Settings | the nine above |
| Approval chains, and which POs use which (by category, or an *Only when* on the total) | Purchase orders -> Settings | one chain: supervisor, then manager |
| Who is told when a PO is registered or approved | Purchase orders -> Settings | the approvers and the person who registered it |
| Keep records for | Purchase orders -> Settings | forever (question 5) |
| Register POs; approve; see all POs; manage settings | System -> Roles, under Purchase orders | not granted |

## Stages

1. **Records** - the module, permissions, numbering, statuses, the module-managed Files folder, register / edit / search / list, history. Usable on its own as a records system.
2. **Approvals** - the approval-steps rules extracted and used for POs, notifications, Waiting for me (staff and portal), sign-offs, Returned for corrections, the signed approval page, Watchtower and workflow triggers.
3. **Issued POs and budgets** - with @Shadowtech87's #533: POs FreeITSM raises, cost-centre budgets, what is committed against them.

## Not in this

- A purchasing request portal (people asking to buy things) - the catalogue already does requests.
- Invoices, goods received, three-way matching, payments.
- Legally qualified e-signatures.
- Moving other file stores into Files.

## Questions

1. **Statuses** - a fixed list, or a list you can rename and add to, each with a fixed meaning (like ticket statuses)? *Closest to ITIL: configurable, with fixed meanings, so reports stay right. My recommendation: configurable, seeded with your nine.*
2. **Approvers** - are your supervisors and managers FreeITSM analysts, or people who would approve on the self-service portal (as catalogue approvals can today)? *My recommendation: both work; tell me which you have so v1 is tested that way first.*
3. **Who registers** - only the secretary (a permission), or anyone with access to the module? *My recommendation: a permission, **Register POs**.*
4. **Returned for corrections** - when the PO comes back, does the approval start again from the first step, or carry on from the step that returned it? *Closest to ITIL (change enablement re-assesses after a change): from the first step. My recommendation: the step that returned it, with a setting to restart from the first.*
5. **Keeping records** - keep every PO forever, or delete after a number of years (with a warning first)? *My recommendation: forever by default, with an optional retention period in Settings.*
6. **One company or several** - do you run FreeITSM for one organisation, or several companies whose POs must stay apart? *My recommendation: per company from the start, like Contracts.*

## Decisions

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 18 Dec 2026 | Its own module | inside Contracts / inside Tickets / **a new module** | a new module, sharing Contracts' suppliers | its own record, lifecycle, user and permissions | Ed |
| 18 Dec 2026 | Where the documents live | a new document store / the per-record Documents panel / **Files** | Files, through a module-managed folder | Files already has versions, fingerprints, the view audit, view only, watermarks and storage choices - the records management asked for | Ed, me |
| 18 Dec 2026 | Moving other stores into Files | now / **later, one at a time** | not in this | they work; moving them is its own careful job ([File storage design](File-Storage-Locations-Design)) | me |
| 18 Dec 2026 | "Electronic signatures" | a legal e-signature / **a recorded sign-off plus a signed approval page** | recorded sign-off | covers "documented sign-off with date and time"; a legally qualified signature would need an outside service | me |
| 18 Dec 2026 | Received and issued POs | received only / **both, received built first** | both in the record, received in v1 | #533 is the issued side; one field now saves reshaping later | me |
