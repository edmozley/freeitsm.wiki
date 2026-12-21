# Asset logistics - dispatch, tracking and returns - Design

**Status: PROPOSAL** (21 Dec 2026) - for [#554](https://github.com/edmozley/freeitsm/issues/554), raised by @srinivasansanthosh. Nothing is built yet. This is a large addition; whether and when it is built is my decision after the questions below are answered.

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
| Direction and purpose | Out / In; a purpose from a list you manage (New joiner, Transfer, Repair, Lease return, Employee exit, Purchase, Other) |
| What is in it | Assets (one or many); later consumables (#594) |
| From / to | A location, a person, or an address typed in |
| How | Mode: courier pickup, courier drop-off, office/reception, internal handover - each asking only for what it needs |
| Courier | A Supplier + one of its **services**, each service with a tracking URL pattern (`https://.../track?awb={ref}`) |
| Tracking reference | Typed or **scanned** (phone or laptop camera); **Track** opens the courier's public tracking page |
| Dates | Dispatched, expected, delivered, received |
| Linked to | A Starters & leavers case, a ticket, a purchase order (all optional) |
| Evidence | Documents with a stage (before packing, handover, on receipt, damage) |
| History | Every change, with who and when |

### States, and what they do to the assets

A list of states you manage (Draft, Ready, Dispatched, In transit, Delivered, Receipt confirmed, Exception, Closed...), each mapped to what it means: *in transit*, *delivered*, *closed*. The request is clear that **courier-delivered, employee-acknowledged and physically-received are three different things** - the states keep them apart.

While a shipment is **in transit**, its assets show **In transit** and cannot be checked out, reassigned or put in another shipment; an administrator's override is recorded. On **closing**, each asset moves to its new location or person, and its status follows the mapping you set.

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
| Receipt rule: acknowledgement needed before closing? | Per purpose | No (staff close) |
| Who may create, receive, close, override | Roles (RBAC) | Assets editors |

## Where it lives (question 1)

Either a **Logistics section in Assets** (first version: assets only), or a **module of its own**, which the request points out is better for the later non-asset uses (HR documents, mailroom, Facilities). A module of its own can still start with assets only.

## Stages (if built)

1. Shipments with assets, couriers and services with tracking URLs, purposes, states, history; in-transit lock on assets.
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
