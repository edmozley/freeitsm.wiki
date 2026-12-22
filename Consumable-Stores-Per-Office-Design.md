# 📦 Consumables: a store per office - Design

**Status: BUILT** (2026-12-22, in the next release after 7.2.0 - [user guide](Consumables#a-store-per-office-594), [developer guide](Consumables-Developer-Guide#11--stores-and-transfers-594)). Agreed by @bigtrodat on 2026-12-20. Issue [#594](https://github.com/edmozley/freeitsm/issues/594).

## The request

> "We have different office locations in different cities. It would be helpful to maintain stock locations - associated to an Office Location." - @bigtrodat

## What exists today

[Consumables](Consumables) keeps **one store per company**. That was a deliberate first step: every stock figure and every movement in the ledger already belongs to a **store** (`consumable_stores`), and a store already has a place for a **location** (`location_id`, unused so far). So a store per office is new screens and one new kind of movement - **not** a change to anything already recorded. See [Consumables - design](Consumables-Design), "Not boxed in: one store now, more later".

Offices already exist as **System → Locations** (sites, buildings, floors, rooms, as a tree), used by assets, people, tickets and forms.

## The proposed shape

**Stores** - Assets → Settings → Consumables gets a **Stores** list: a name (*Berlin*, *Cottbus - IT room*) and the **Location** it is at, chosen from System → Locations. Today's store stays, with all its history, as the company's first store. An office can have more than one store (an IT room and a basement). A store with history is switched off, never deleted - the books stay whole.

**Stock** - the Consumables list shows each item's **total**, and its stock **per store** when you open it; a **Store** filter shows one office's shelves.

**Everyday actions** each say which store:

| Action | Store |
|---|---|
| **Receive** a delivery | The store it arrives at |
| **Issue** (on a ticket, or to a person) | The store it is taken from - pre-chosen, see Settings below |
| **Return** | The store it goes back to |
| **Adjust**, **stock take** | One store at a time - a stock take counts one office's shelves |
| **Transfer** *(new)* | From one store to another: one movement out, one in, linked, at the item's value - so the total never changes and the ledger says where it went |

**Running low** - a minimum level and reorder point **per item per store** (the stock table already holds them per store), so Cottbus can run low on toner while Berlin is full.

**Reports and history** - every movement already records its store, so the ledger, the Differences screen and the value of stock can be shown per office or for the company.

## Settings (not questions)

Judgement calls that differ between teams become settings, with today's behaviour as the default:

| Setting | Where | Default | Choices |
|---|---|---|---|
| Store a ticket's items are taken from | Assets → Settings → Consumables | The store at the **ticket's location** (or the nearest one above it in the tree), else the company's first store | That, or always the first store, or always ask - the analyst can change it on the ticket either way |
| Who hears about low stock | Per store | The people set for the whole company (today's setting) | Named people for that store, e.g. the local office manager |
| Stores shown on the screens while there is only one | - | Not mentioned at all (as today) | - |

## What changes for existing installs

Nothing until a second store is added: one store per company, the screens as they are now.

## Build stages

1. Stores (list, location), stock per store, store filter, the store on receive / issue / return / adjust / stock take, low stock per store.
2. Transfers between stores.
3. Per-office reporting (stock value and movements per store).

## Not in this

- Stock at a person (a technician's van or bag) - a store could later stand for a person too, but not now.
- Automatic re-balancing between offices.

## Questions

1. **Do you move stock between offices?** For example Berlin sends ten toners to Cottbus.
   - **a. Yes - include Transfers in the first build** *(closest to ITIL: IT asset management keeps every movement between locations on record, so stock can be accounted for wherever it is).* My recommendation.
   - b. Rarely - each office buys its own; transfers can come later (until then, an issue from one store and a receipt into another).
2. **Who may work with which store?**
   - **a. Everyone with Assets access works with every store** - simplest; the store is always recorded, so it is always clear who did what where. My recommendation.
   - b. Staff are limited to their own office's stores (a store gets its people, like a department), and only administrators see all.

## Decisions

| Date | Decision | Who |
|---|---|---|
| 2026-11-21 | One store per company to start, with a store on every row so more stores need no migration | Ed ([Consumables - design](Consumables-Design)) |
| 2026-12-20 | A store sits at a System → Locations location; per-store low stock; the ticket's location chooses the store by default (a setting) | proposed, then agreed |
| 2026-12-20 | **One store per location** (the proposal allowed several) | @bigtrodat: "One store per office location is sufficient" - enforced by `saveStore()` and a unique key |
| 2026-12-20 | Q1: **transfers in the first build** | @bigtrodat: "items arrive in HQ office and then get spread to other offices" |
| 2026-12-20 | Q2: **everyone with Assets access works with every store** | @bigtrodat: keep it simple; per-store access may come later - it would be a setting |
| 2026-12-22 | Stages 1-3 built together (stores, transfers, the report per store) | me - transfers were the reason for stores, and the report filter was small |
| 2026-12-22 | A transfer is two `transfer` movements linked by `transfer_id`, at the item's value; undoing one undoes both | me - append-only ledger; the total never changes; stock is never in two stores or none |
| 2026-12-22 | "No store named" = the first store, everywhere | me - every existing caller and an install with one store behave exactly as before |
| 2026-12-22 | A ticket's store: its location, then up the tree, else the first; the flyout says which | me, as designed; "always ask" was not built - the analyst picks another store on the Consumables page |
| 2026-12-22 | A store is switched off only when empty, with no open stock take, and never the last | me - stock must not be stranded in a store nobody sees |
| 2026-12-22 | Who hears about low stock stays one list for the company; the alert names the store | me - Daniel asked to keep it simple; per-store recipients would be a setting if asked |

## Related

- [Consumables](Consumables) · [Consumables - design](Consumables-Design) · [Consumables - Developer Guide](Consumables-Developer-Guide)
- [Locations](Locations) (System → Locations)
