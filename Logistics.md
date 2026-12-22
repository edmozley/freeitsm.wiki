# 🚚 Logistics

> **Where:** the waffle menu → **Logistics** · ([#554](https://github.com/edmozley/freeitsm/issues/554), after 7.3.0 - stage 1)
> **Who:** anyone with the module sees shipments; **Create and edit shipments** (System → Roles) changes them

Logistics keeps track of assets while they travel - kit sent to a new starter, returned by a leaver, moved between offices, sent for repair. A **shipment** is one consignment with **one tracking reference**.

## Setting it up

**Logistics → Settings** has three tabs:

| Tab | What | Starts with |
|---|---|---|
| **Couriers' services** | Each courier is a supplier from **Contracts → Suppliers** with a courier Supplier type: **Which suppliers are couriers** (ticks under the table) says which types count - Database Verification adds a **Courier** type and ticks it. Until a supplier has one of those types, every supplier is offered. Give each of its services (Express, Surface...) the address of its **public tracking page**, with `{ref}` where the tracking reference goes, e.g. `https://www.courier.example/track?awb={ref}`. No courier account or API. One service can be the default for new shipments | none |
| **Purposes** | Why something is shipped, per direction - New joiner, Repair, Employee exit, Purchase, Between offices... Tick **Acknowledgement** when the person must confirm receipt before the shipment can close | eleven, acknowledgement off |
| **States** | Draft, Ready for dispatch, Dispatched, In transit, Out for delivery, Delivered, Received, Delivery exception, Closed, Cancelled. Rename them and add your own: each has a **meaning** the module acts on, a colour, and can set the **status** of the assets in the shipment | ten |

Each tab is a table: **Add** (top right) opens a dialog for a new one, the pencil opens the same dialog to change one, and the arrows change the order things are offered in. Nothing is deleted - untick **In use** to stop offering one, so older shipments keep theirs.

![States in Logistics -> Settings](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/logistics-settings-states.png)

## A shipment

Press **New**:

- **Direction** - **In** (coming into the organisation), **Out** (leaving it - to a person, a supplier, a repairer) or **Transfer** (between two of your Locations).
- **From** and **To** - each a **Location** (System → Locations), a **person**, or an **address** typed in. A Transfer is Location to Location.
- **Purpose**, **how it is handed over** (collected from the door, dropped at a courier office, handed in at an office, handed over in person), **courier and service**, **tracking reference**, the dates and notes.
- Save, then add the **assets** by hostname, asset tag or serial. An asset already in another open shipment is shown, not offered.

**Track** opens the courier's tracking page with the reference filled in.

![A dispatched shipment](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/logistics-dispatched.png)

## Moving it along

Choose the next state and press **Move**. What the meanings do:

| Meaning | What happens |
|---|---|
| Draft, Ready | Assets can be added and taken out. It can be cancelled |
| In transit | The dispatch date is filled in. **The assets are locked** (below). It can no longer be cancelled - a problem now is an exception |
| Delivered | The courier says so. The delivered date is filled in. **Nothing changes on the assets** - delivered is not received |
| Received | Your staff have it. **To a Location:** the assets' Location becomes it. **To a person:** the assets are assigned to them. Once, and never on dispatch |
| Exception | Something went wrong. The shipment cannot close until it moves on |
| Closed | Allowed once it is delivered or received, **received** when To is a Location, **acknowledged** when the purpose needs it, and not in exception. The lock is lifted |

Each state can also set the assets' **status** (e.g. *In transit* while moving) - **Sets the assets' status to** in Settings.

![Received and closed](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/logistics-received-closed.png)

## The lock

From dispatch until the shipment closes, its assets' **status, Location, holder and company cannot be changed** anywhere in FreeITSM, and they cannot go in another shipment - an asset with a courier is not available. Someone with **Change an asset while it is in transit** (System → Roles, sensitive) can still change one, and the shipment's history records it.

## The Dashboard

**Dashboard** in the header counts the shipments of the company you are working in, one tile each, and every tile opens the Shipments list showing just those (it says **Showing:** and the tile's name; **Show all** goes back):

| Tile | Counts |
|---|---|
| Open shipments | everything not closed or cancelled |
| Being prepared | Draft or Ready |
| In transit | left, not delivered yet |
| Delivered, not yet received | the courier says it arrived - confirm it was received so the assets move |
| Delivery exceptions | red when there are any |
| Waiting for acknowledgement | delivered or received, and the purpose needs the person to confirm |
| Past their expected date | not delivered and the Expected date has gone by (red when there are any) |
| Closed in the last 30 days | finished recently |

![The Logistics Dashboard](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/logistics-dashboard.png)

The Shipments list itself uses the whole screen: search, state, direction and **Open only** above the table.

## Quick Track

On the **Dashboard**, type or paste a tracking reference into **Quick Track**: it lists the shipments with that reference, and offers each courier service's tracking page for it - for a parcel that arrives before anyone has recorded it.

## Not yet (later stages)

From Starters & leavers (**Send kit** / **Collect kit**), scanning the tracking barcode, the person acknowledging on the portal and reporting a problem with photos, consumables in a shipment, reporting and REST - see the [design](Asset-Logistics-Design#stages).

## Why it works this way

[Asset logistics - Design → Decisions](Asset-Logistics-Design#decisions). How it works: [Logistics - Developer Guide](Logistics-Developer-Guide).
