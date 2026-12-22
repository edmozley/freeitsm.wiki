# Asset logistics - dispatch, tracking and returns - Design

**Status: stage 1 BUILT** (22 Dec 2026, in the next release after 7.3.0 - [user guide](Logistics), [developer guide](Logistics-Developer-Guide)); stages 2-5 to come. AGREED 22 Dec 2026 ( @srinivasansanthosh answered every question on 21 Dec - see [Decisions](#decisions)). Was PROPOSAL (21 Dec 2026). For [#554](https://github.com/edmozley/freeitsm/issues/554), raised by @srinivasansanthosh.

## The request

A way to manage the **physical movement** of IT assets: sending kit to a starter, getting it back from a leaver, transfers between people and offices, repairs, lease returns, deliveries from suppliers. Each **consignment** with its courier, service and tracking reference, its dates, who sent it and who received it; the assets in it **locked while in transit**; the employee **acknowledging receipt** or reporting a problem; **disputes** with evidence; **barcode scanning** of the tracking reference and a **Quick Track** box for the mailroom. Couriers are existing Suppliers, each with services that have their own public tracking-page URL pattern - no courier APIs. The full request is in the issue; this page is the shape and the order.

## What exists today

- **Assets** - each asset has a location ([Shared asset locations](Shared-Asset-Locations)), an assignee, a status, and **check-in / check-out**.
- **Starters & leavers** - a case has its **kit** (the assets issued or to be returned) and its steps.
- **Suppliers** (Contracts) - every courier can already be one.
- **Documents** - files with who uploaded them and when, on most records.
- **Consumables** - Daniel's [stores per office](Consumable-Stores-Per-Office-Design) (#594, agreed) adds **transfers between stores** - stock moving from head office to the other offices, which is the same physical journey for consumables.
- What is missing: the journey itself - the consignment, its tracking, its states, and the asset being *in transit* rather than at a location.

## The proposed shape

### A shipment

One **shipment** = one consignment with one tracking reference (as the request suggests for the first version).

| Part | What |
|---|---|
| Direction and purpose | **In** (coming into the organisation), **Out** (leaving it - to an employee, a supplier, a repairer) or **Transfer** (between two FreeITSM Locations); a purpose from a list you manage, per direction (New joiner, Repair, Lease return, Employee exit, Purchase, Transfer, Other) |
| What is in it | Assets (one or many); later consumables (#594) |
| From / to | A **Location** (System -> Locations), a **person**, or an **address** typed in. A Transfer is Location to Location |
| How | Mode: courier pickup, courier drop-off, office/reception, internal handover - each asking only for what it needs |
| Courier | A Supplier + one of its **services**, each service with a tracking URL pattern (`https://.../track?awb={ref}`) |
| Tracking reference | Typed or **scanned** (phone or laptop camera); **Track** opens the courier's public tracking page |
| Dates | Dispatched, expected, delivered, received |
| Linked to | A Starters & leavers case, a ticket, a purchase order (all optional) |
| Evidence | Documents with a stage (before packing, handover, on receipt, damage) |
| History | Every change, with who and when |

### States, and what they do to the assets

A list of states you manage (Draft, Ready, Dispatched, In transit, Delivered, Receipt confirmed, Exception, Closed...), each mapped to what it means: *in transit*, *delivered*, *closed*. The request is clear that **courier-delivered, employee-acknowledged and physically-received are three different things** - the states keep them apart.

While a shipment is **in transit**, its assets show **In transit** and cannot be checked out, reassigned or put in another shipment; an administrator's override is recorded.

**Where the asset is, on receipt - never on dispatch** (agreed 21 Dec, question 3). The asset record changes when the shipment reaches a state that means **received** (physically received by your staff, or receipt confirmed) - not when the courier says *delivered*:

- **To a Location** -> the asset's **Location** becomes that Location. Only then - a shipment to a person or an address leaves the Location alone (@srinivasansanthosh: "only where the Shipment's To field is populated with the 'Location' field value").
- **To a person** -> the asset is **assigned** to that person (their kit), as a starter's shipment needs.
- **To an address** (a repairer, a supplier) -> neither changes; the asset's status follows the mapping you set (e.g. *At repair*).

Each state's asset status (e.g. *In transit* while moving, *In use* once received) is part of the state's settings.

### From Starters & leavers

- A **starter's** case: **Send kit** creates an outbound shipment with the case's kit and the person's address.
- A **leaver's** case: **Collect kit** creates an inbound one for the kit still with them.
- The case shows its shipments and their state; a step can wait on a shipment being received.

### The person on the other end (portal)

The person sees what was sent to them, its tracking link, and **I've received it** / **Something's wrong** (missing, damaged, wrong item) with photos. A report opens an **exception** on the shipment, which must be resolved before it closes. Receipt of returns stays with your staff.

### Quick Track

A box in Logistics (and on a phone): scan or type a tracking reference - it finds the shipment, or opens the courier's tracking page.

## Settings

| Setting | Level | Default |
|---|---|---|
| Couriers' services and tracking URL patterns | Per supplier | none |
| Default courier service | Module settings | none |
| Purposes, by direction | Module settings | the list above |
| States and what each means for the assets | Module settings | the list above |
| Receipt rule: acknowledgement needed before closing? | Per purpose | No (staff close) - agreed 21 Dec |
| Who may create, receive, close, override | Roles (RBAC) | Assets editors |

## Where it lives (question 1 - agreed)

A **module of its own - Logistics** - starting with assets only. It leaves room for the mailroom, HR documents and Facilities later without moving anything, and has its own permissions and settings.

## Stages

1. **(BUILT 22 Dec 2026)** The Logistics module: shipments (In / Out / Transfer) with assets, couriers and services with tracking URLs, purposes, states and what each means for the assets, history; the in-transit lock; the asset's Location / person changed on receipt.
2. From Starters & leavers (Send kit / Collect kit); the case shows its shipments.
3. Scanning the tracking reference; Quick Track.
4. The portal: acknowledgement and exceptions with photos; disputes.
5. Consumables in a shipment (#594 transfers); reporting; REST and AI tools.

## Not in this

Courier APIs, automatic tracking updates, booking pickups, printing labels (all named as later by the request); non-asset post (a later stage of a module of its own).

## Questions

1. **A section of Assets, or a module of its own?** *My recommendation: a module of its own (Logistics), starting with assets only - it keeps the door open for the mailroom and HR uses without moving anything later.*
2. **One shipment = one tracking reference** for the first version (several boxes = several shipments, linked by the case) - right? *My recommendation: yes, as you suggested.*
3. **Should an asset's location change when the shipment is dispatched, or only when it is received?** *Closest to ITIL (asset management keeps the record matching where the asset physically is): on receipt; while moving it is In transit. My recommendation: as ITIL.*
4. **The employee's acknowledgement** - required before a starter shipment can close, or a choice per purpose? *My recommendation: a choice per purpose, off by default.*

## Decisions

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 21 Dec 2026 | Couriers are Suppliers, with services and tracking URL patterns; no courier APIs | a courier list / Suppliers | Suppliers | the request asks for it; one place for every company you deal with | the requester, agreed |
| 21 Dec 2026 | Q1: where it lives | a section of Assets / **a module of its own** | Logistics, a module of its own, assets only at first | room for mailroom, HR and Facilities later without moving anything | @srinivasansanthosh, agreeing my recommendation |
| 21 Dec 2026 | Q2: a shipment | **one consignment = one tracking reference** / several parcels per record | one = one; several parcels are several shipments, linked by their case | simple to track; a parent movement can come later if real use needs it | @srinivasansanthosh, agreed |
| 21 Dec 2026 | Directions | In / Out / **In, Out and Transfer** | In, Out and Transfer (between two FreeITSM Locations) | lines up with consumables transfers between stores (#594) for a shared journey later | @srinivasansanthosh |
| 21 Dec 2026 | Q3: when the asset's Location changes | on dispatch / **on receipt** | on receipt, and only when the shipment's To is a Location | ITIL: the record matches where the asset physically is; In transit in between | @srinivasansanthosh, agreeing the ITIL option |
| 21 Dec 2026 | Q4: employee acknowledgement | always for starters / **a choice per purpose** | per purpose, off by default | teams differ - a setting, not a rule | @srinivasansanthosh, agreed |
| 22 Dec 2026 | To a person: on receipt the asset is assigned to them | assign / leave alone | assign | a starter's kit is theirs once received; it is the point of Send kit | me (from the design; can become a setting if teams differ) |
| 22 Dec 2026 | The lock covers status, Location, holder and company, from dispatch until closed | lock on dispatch only / **until closed** | until closed | the request: restrictions stay until the transaction is closed | the requester's text |
| 22 Dec 2026 | An administrator passes the lock, recorded | refuse everyone / **override permission, audited** | override (Change an asset while it is in transit), recorded on the shipment | the request: an override restricted to authorised people and recorded | the requester's text |
| 22 Dec 2026 | Closing rules | free / **received (to a Location), acknowledged (purpose), not in exception** | as listed | courier-delivered is not received, nor acknowledged (the request) | me, from the request |
| 22 Dec 2026 | Tracking pages http(s) only | any address / **http(s)** | http(s) | the address is opened from FreeITSM; javascript: would run here | me, security house rule |
