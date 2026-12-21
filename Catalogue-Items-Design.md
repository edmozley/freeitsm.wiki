# Catalogue items that share a form - Design

**Status: PROPOSAL** (21 Dec 2026) - for [#598](https://github.com/edmozley/freeitsm/issues/598), raised by @bigtrodat. Nothing is built yet.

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
| Who may request it | The form's audience by default; an item can narrow it (only Finance sees the high-end laptop) |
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
| Fill a field on the form from the item (question 1) | Per item | None |
| Approval and ticket routing (question 2) | Per item | The form's |

## What changes for existing installs

Nothing: there are no items until somebody adds one, and every form in the catalogue today shows exactly as it does now.

## Stages

1. The items: table, the Catalogue items tab, the portal showing items, the request recording its item and price.
2. Approvals, ticket routing and the field fill per item (depending on the answers below).
3. Reporting by item, REST, help, wiki, a guide with screenshots.

## Not in this

- Stock: tying an item to a consumable so a request takes it from a store - that belongs with [stores per office](Consumable-Stores-Per-Office-Design) (#594) and can follow.
- A basket of several items in one request.

## Questions

1. **Should picking an item fill in a field on the form?** For example the form's "What do you need?" field set to "27-inch monitor" and shown read-only, so the answers make sense on their own. *My recommendation: yes, optional per item - the item is always recorded on the request anyway; the field fill is for teams whose form or workflow reads that field.*
2. **Approvals per item, or per form?** A notebook might need the manager's approval while a mouse needs none. *Closest to ITIL (request fulfilment: pre-approved standard requests, approval only where the cost or risk needs it): per item. My recommendation: the form's approval chain by default, and an item can have its own - the same chain editor.*
3. **Who sees an item** - is narrowing by item (only some groups see the high-end laptop) needed now, or is the form's audience enough? *My recommendation: build it now - it is small, and price-tiered hardware is the usual reason for it.*

## Decisions

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 21 Dec 2026 | Items are an addition, not a migration | turn every form into an item / add items beside forms | add beside forms | nothing changes for existing installs; forms that are their own item keep working | me, house rule |
