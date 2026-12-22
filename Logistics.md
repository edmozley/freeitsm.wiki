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

## Linking a shipment to a ticket, a purchase order or a starter

Under **Linked records** on a shipment, choose **Ticket**, **Purchase order** or **Starter or leaver**, click in the box to see the latest ones (or type a number or a few words) and pick one. The ticket then shows the shipment as a 📦 pill in its **Links** strip, and the purchase order and the Starters & leavers case show a **Shipments** card. The **x** takes a link off both sides; both are in the shipment's history. Only records you can see are offered or shown, and linking needs the permission to create and edit shipments.

## Notifications

Whoever **created** a shipment is told - in the bell, and by email if their Preferences say so - when someone else moves it to **Delivered** (so they can confirm it was received, which is what moves the assets) or to an **Exception**. Both are on by default and can be switched off in **Preferences**. Nobody is told about their own move.

## Workflows

In **Workflows**, these triggers start a workflow: a shipment is **created**, **moves to another state**, is **dispatched**, **delivered**, **received**, has a **delivery exception**, or is **closed**. *Dispatched* fires once even when a shipment passes through several states that mean In transit (Dispatched, In transit, Out for delivery).

A workflow can use the shipment's reference, what is in it, from and to, **the person it goes to (name and email)**, the courier, the tracking reference and its link, the expected date and the number of assets - for example, to email a new starter their tracking link when the laptop is dispatched, or to raise a ticket on an exception.

The action **Move a shipment to a state** moves it as on screen, so the rules still hold - a workflow can close a shipment once it is received, but cannot close one that has not arrived (the step fails saying why).

## Everywhere else in FreeITSM

| Where | What you see |
|---|---|
| **An asset** (Assets) | A **Shipments** tab with every journey it has made |
| **A person's page** (People) | The shipments sent to them or collected from them |
| **A courier's supplier page** (People → the supplier) | The shipments it carried |
| **Search** (Ctrl+K) | Shipments by reference, tracking reference, what is in it, a person or an asset - and they appear under **Recently viewed** |
| **Hovering** over a shipment's reference | Its state, route, courier, tracking reference, expected date and number of assets |
| **Watchtower** | A Logistics card: exceptions and shipments past their expected date (red), delivered but not yet received (amber), each opening the filtered Shipments list - also in the browser extension |
| **Report Packs** | Logistics summary, courier performance, shipments by purpose and over time, delivery times and a list of shipments - see [Report Packs](Report-Packs#the-logistics-blocks) |
| **Talk** and AI assistants (MCP) | *"Anything I need to chase in Logistics?"*, *"what's in SHP-00012?"*, *"where is LAPTOP-042?"* - read only, see [MCP Server](MCP-Server) |
| **The REST API** | Everything on the screens, with the same rules - see [REST API: Logistics](REST-API-Logistics) |
| **Demo data** | **System → Demo Data → Logistics**: six shipments in the common states, a courier with an example tracking page (from the Contracts demo) and laptops (from the Assets demo) |

## Not yet (later stages)

From Starters & leavers (**Send kit** / **Collect kit** buttons on the case - a case can already be *linked* to a shipment), scanning the tracking barcode, the person acknowledging on the portal and reporting a problem with photos, and consumables in a shipment - see the [design](Asset-Logistics-Design#stages).

## Why it works this way

[Asset logistics - Design → Decisions](Asset-Logistics-Design#decisions). How it works: [Logistics - Developer Guide](Logistics-Developer-Guide).
