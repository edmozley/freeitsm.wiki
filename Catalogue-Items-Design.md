# Catalogue items that share a form - Design

**Status: stage 1 BUILT** (21 Dec 2026, in the next release after 7.2.0 - [user guide](Forms#catalogue-items-many-items-one-form), [developer guide](Catalogue-Items-Developer-Guide)); **stage 2 (the basket) PROPOSAL**. Stage 1 was AGREED on 21 Dec 2026 when @bigtrodat answered every question. Was PROPOSAL (21 Dec 2026). For [#598](https://github.com/edmozley/freeitsm/issues/598), raised by @bigtrodat.

## The request

> For better request management, it would be helpful to separate catalogue items from forms. The idea is, to have several catalogue order items (monitor, notebook, desktop, docking station, ...) all using the same "hardware" request form.

## What exists today

A catalogue item **is** a form. Everything that makes it an item sits on the form itself ([Portal Request Catalogue](Portal-Request-Catalogue)):

- **Offered or not** - the globe on the form's row (`is_portal_visible`) and who may see it (`form_audiences`).
- **The card** - picture, short description and price (`catalogue_image_path`, `catalogue_summary`, `catalogue_price` / `_currency` / `_price_period`, [#348](https://github.com/edmozley/freeitsm/issues/348)).
- **The approval chain** - `requires_approval`, `approval_steps` / `approval_chain_id` ([Catalogue request approvals](Catalogue-Request-Approvals)).
- **Where the ticket goes** - `catalogue_ticket_team_id` / `_analyst_id` / `_type_id`.
- **The request remembers its price** - `form_submissions.catalogue_price` etc.

So "monitor", "notebook" and "docking station" today means three copies of the same hardware form, each edited separately when a question changes.

## The proposed shape

### A catalogue item is its own record, and points at a form

**Forms → Catalogue items** (a new tab beside the forms list) lists the items. Each item has:

| Field | Notes |
|---|---|
| Name | "27-inch monitor" |
| Picture, short description, price | The card, exactly as a form's Catalogue tab has it today |
| **Form** | The form it opens - "Hardware request". Always its current version |
| Who may request it | The form's audience by default; an item can narrow it to chosen groups (only Finance sees the high-end laptop), as a form's own visibility works |
| Fills a field | Optional: a field of the form it fills with the item's name, shown read-only - so the answers make sense on their own |
| Active | Off = not offered, kept for the requests already made |
| Order | Its place in the catalogue |

Many items can point at the same form. Change a question once on the form and every item uses it.

### What the person sees

The portal catalogue shows **items** as cards, as it shows forms today. Picking "27-inch monitor" opens the Hardware request form under the item's name, picture and price. The request records **which item** was asked for and the price at that moment, as requests already do for a form.

### Where it shows on your side

- **Forms → Submissions** and the request's ticket show the item ("27-inch monitor") as well as the form.
- **Approvals, Your requests** and the ticket's *Price* line use the item's price.
- **Reporting:** requests by item, not only by form.

### Existing forms keep working

A form published in the catalogue today stays a card of its own - **nothing changes until you add items**. A form's Catalogue tab keeps working for forms that are their own item. A setting per form decides whether the form also shows as its own card once items use it (off by default: when items use a form, the items are the cards).

## Settings

| Setting | Level | Default |
|---|---|---|
| Items use this form - show the form itself too | Per form | Off |
| Who may request the item | Per item | The form's audience |
| Fill a field on the form from the item, read-only (question 1) | Per item | None |

**Approvals and ticket routing stay with the form** (question 2): one item can then be handled differently depending on who orders it, because the form's approval chain can already branch on the requester.

## What changes for existing installs

Nothing: there are no items until somebody adds one, and every form in the catalogue today shows exactly as it does now.

## Stages

1. **The items** (BUILT 21 Dec 2026): the table, **Forms -> Catalogue items**, who may request each item, the read-only field fill, the portal showing items as cards, the request recording its item and price, help and wiki.
2. **The basket** (proposal - below): several items in one order.
3. Reporting by item, REST, a guide with screenshots.

## Stage 2 - the basket (proposal)

@bigtrodat asked whether a starter's kit - 1 notebook, 2 monitors, 1 docking station, 1 headset - is one request or five. The answer, closest to ITIL (the service catalogue is what people choose from; **service request management** fulfils each predefined request through its own process):

- **The basket is an order, not a ticket.** The person makes one submission - an *order* record (ORD-0042) holding its lines.
- **Each line becomes its own request**, with a quantity - "2 x 27-inch monitor" is one request for two. Each line then has its own fulfilment team, status, dates and audit trail, and reporting by item stays simple.
- **Approval once per form, not once per line.** Lines that share a form go through that form's approval chain together, as one decision covering those lines, and the approver sees the whole basket. A manager is never asked four times about one starter's kit.
- **One thing for the requester.** The portal shows the order with each line's progress; when every line is done, the order completes by itself. Each request's ticket says "Part of order ORD-0042 (2 of 4 done)".
- **Shared questions asked once.** Questions the lines of one form have in common - delivery address, needed by - are answered once per form in the basket; item-specific ones per line.
- **Later:** a Starters & leavers template could raise a pre-filled basket, so a new starter's kit is one order.

Built on stage 1 - nothing in stage 1 is wasted.

## Not in this

- Stock: tying an item to a consumable so a request takes it from a store - that belongs with [stores per office](Consumable-Stores-Per-Office-Design) (#594) and can follow.

## Questions

1. **Should picking an item fill in a field on the form?** For example the form's "What do you need?" field set to "27-inch monitor" and shown read-only, so the answers make sense on their own. *My recommendation: yes, optional per item - the item is always recorded on the request anyway; the field fill is for teams whose form or workflow reads that field.*
2. **Approvals per item, or per form?** A notebook might need the manager's approval while a mouse needs none. *Closest to ITIL (request fulfilment: pre-approved standard requests, approval only where the cost or risk needs it): per item. My recommendation: the form's approval chain by default, and an item can have its own - the same chain editor.*
3. **Who sees an item** - is narrowing by item (only some groups see the high-end laptop) needed now, or is the form's audience enough? *My recommendation: build it now - it is small, and price-tiered hardware is the usual reason for it.*

## Decisions

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 21 Dec 2026 | Items are an addition, not a migration | turn every form into an item / add items beside forms | add beside forms | nothing changes for existing installs; forms that are their own item keep working | me, house rule |
| 21 Dec 2026 | Q1: the item fills a form field | no / **yes, read-only, optional per item** | yes, read-only | the answers make sense on their own | @bigtrodat |
| 21 Dec 2026 | Q2: approvals | per item / **per form** | per form (changed from my recommendation) | one item can be handled differently depending on who orders it - the form's chain already branches on the requester | @bigtrodat |
| 21 Dec 2026 | Q3: who may request an item | the form's audience / **narrowed per item, like a form's visibility** | per item | price-tiered hardware for some groups | @bigtrodat |
| 21 Dec 2026 | Several items at once | one request / one per item / **an order with one request per line** | order + a request per line, approval once per form | ITIL: catalogue vs request fulfilment; separate lifecycles, teams, dates and reporting per line, one decision for the approver | me, after @bigtrodat's question (stage 2 proposal) |
| 21 Dec 2026 | How the filled field is remembered | its field id / **its label** | label, case-insensitive, text questions only | field ids change with every form version; a label survives them, and a renamed question shows on the list instead of breaking silently | me, house rule (forms are versioned) |
| 21 Dec 2026 | The form's own card once it has items | always shown / **hidden unless ticked** | hidden; per-form *Show the form itself too*; back by itself when the last item is switched off | the design's default; a team wanting a *Something else* card ticks it | me, as designed |
| 21 Dec 2026 | Does the form need its own globe for its items to show? | yes / **no** | no - the item offers it; every other gate of the form (active, current version, collection, audience) still applies | otherwise "hide the form, show the items" needed two switches that fight; an item can narrow who sees a form, never widen it | me |
| 21 Dec 2026 | Naming a request in lists | the form / **the item** | the item, in approvals, Your requests, People and the ticket subject; workflow payloads keep the form's name | people asked for a monitor, not a "Hardware request"; a workflow that checks the form's name must keep matching | me |
| 21 Dec 2026 | Drafts for an item | allowed / **not offered** | not offered | a draft is stored against a form and would lose which item it was; revisit with the basket | me |
