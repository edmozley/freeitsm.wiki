# Contracts

**Folder**: `contracts/`
**Colour**: Amber `#f59e0b`

Supplier and contract lifecycle management with configurable rich-text terms, supplier register, contact directory, and an AI-powered **RFP Builder** for procurement-led tendering. A contract can be with a **supplier** you buy from or a **customer** you sell to — see **[Contracts with customers](Customer-Contracts)**.

## Dashboard (`index.php`)

Left sidebar with:
- **Overview stats**: contracts, active, expiring (90 day), suppliers, contacts
- **Quick Links**: Suppliers, Contacts, RFP Builder, Settings
- **Universal search** modal across contracts, suppliers, and contacts

**Every contract belongs to a company** (3.5.0) — set in *Company* at the top of the form, and the list follows the company switcher; see [Who can see a contract](Customer-Contracts#who-can-see-a-contract).

Main pane is a full-width contracts table with column sorting. **New** is at the right of the action row under the module header ([UI style guide](UI-Style-Guide)), on a phone too. The **With** column shows the supplier or the customer (customer contracts carry a *Customer* badge), and a drop-down above the table narrows it to suppliers or customers.

## Add / Edit (`edit.php`)

Sectioned form covering:
- Contract details (number, title, status, description, owner, and **Contract with** — a supplier, or a customer: a company, a person from Users, or both)
- Dates (start, end, notice period, notice date)
- Financial (value, currency - any currency in use, see [Currencies](Currencies) - payment schedule, cost centre)
- Documents (DMS link)
- Terms & data protection (terms status, personal data transferred, DPIA required + completed date + DPIA DMS link)

Below the main form, a **Contract Terms Detail** section displays configurable TinyMCE rich-text tabs (e.g. Special terms, KPIs, SLAs) — the tab set is configured in Settings.

Save / Cancel pinned in a sticky footer at the bottom of the scrolling main pane so they're always within reach on long forms.

## View (`view.php`)

Read-only detail view with all fields organised into sections. Contract-terms content displayed in read-only tabs. Header buttons:
- **Task** — opens an inline modal that prefills sensible defaults (title, description, due date = notice date or end date, assignee = contract owner) and links the new [task](Tasks) back via `contract_id`
- **Calendar** — same pattern for a new [calendar event](Calendar)

Below the contract details: an **Equipment** panel, plus **Related Tasks** and **Related Calendar Events** sections listing everything currently linked.

**Software licences** *(after 6.7.0, [#577](https://github.com/edmozley/freeitsm/issues/577))* lists the licences bought under the contract - application, status, how it is counted, seats and renewal - each linking to the licence. Link a licence from **Software -> Licences** (its **Contract** field). Shown to people who can open Software.

![A contract's Software licences section](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/577-contract-licences.png)

**Equipment** lists the assets this contract covers — phones and SIMs on a mobile agreement, a router on an internet agreement, machines on a maintenance contract. Add them with a search picker; each link carries an optional reference such as a phone number, and an asset gains a **Contracts** tab showing the supplier, the end date and the notice date. See [Equipment covered by a contract](Linking-Equipment-to-Contracts).

> ⚠️ Since 3.5.0 a contract belongs to a company and covers only that company's equipment — the picker offers only its assets, and linking another company's is refused. The equipment list is still filtered to what the reader can reach, and reports no count of what was withheld.

## Data protection *(7.2.0, [#569](https://github.com/edmozley/freeitsm/issues/569))*

When a supplier handles personal data for you, Contracts keeps the three records you are expected to have:

- **Data processing agreement (DPA)** - required or not, Outstanding / Received / Signed, the date signed and a link to the signed copy.
- **Technical and organisational measures (TOMs)** - Requested / Received / Reviewed / Not applicable, when you last reviewed them and a link to the evidence.
- **Third-country transfers** - whether personal data goes outside the EU / EEA and, for each country, its safeguard (adequacy decision, SCC, BCR, Art. 49 derogation, other) and a link.

**The DPA and TOMs are recorded once, on the supplier** (Suppliers -> edit -> *Data protection*) and show on each of its contracts, greyed out with "From the supplier". A contract with a separate agreement switches on **This contract has its own DPA** (or TOMs). **Transfers belong to the contract.**

![A contract with its own DPA; its TOMs come from the supplier](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/569-dp-contract-own.png)

The contract page shows a summary with **what is still open**: a DPA required but not signed, TOMs not reviewed or due for review, a transfer with no country or no safeguard. Tick **Data protection: open** above the contract list to see only those.

![The data protection summary on a contract](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/569-dp-view.png)

| Setting | Where | Default |
|---|---|---|
| Remind me to review TOMs after N months | Contracts -> Settings -> Contract terms | 12 (0 = no reminder) |

**The ⓘ explanations** - an ⓘ beside DPA, TOMs, third-country transfers, terms, personal data, DPIA and the document link explains in plain words what to enter. Click or tab to it; Esc closes it.

![The TOMs explanation in the supplier dialog](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/569-dp-supplier-tip.png)

Workflows can test `data_protection_open` / `data_protection_open_items` on a contract, and the REST API returns `governance.data_protection`. Existing contracts start as *Not assessed* and nothing is open until you record something.

📘 **Guide with screenshots:** [Data protection on contracts (PDF)](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/guides/Data-Protection-On-Contracts-Guide.pdf) · Developer guide: [Contracts data protection](Contracts-Data-Protection-Developer-Guide) · Why it works this way: [design and decisions](Contracts-Data-Protection-Fields-Design)

## Suppliers (`suppliers/`)

Supplier register with:
- Legal / trading names
- Registration number / VAT / tax ID
- **Our customer number** *(after 7.2.0)* - the number this supplier knows you by; see [Our customer number](#our-customer-number) ([#601](https://github.com/edmozley/freeitsm/issues/601))
- **Service desk address** *(5.2.0)* - the address their service desk takes tickets on; offered first in To and Cc when you email from a ticket, as *Acme service desk* ([#307](https://github.com/edmozley/freeitsm/issues/307)). Also `ticket_email` in the REST API
- Address (line 1 / 2 / city / county / postcode / country)
- Supplier type, supplier status (both configurable)
- Questionnaire tracking (date issued, date received)
- Comments
- Active flag

**Layout**: left sidebar with *Overview* totals broken down by supplier type and status; full-width section-card table on the right. Eye icon per row links to a dedicated **supplier view page** at `suppliers/view/?id=X` showing every field in the same grouping as the edit modal but rendered inline — with the edit modal embedded so the pencil icon opens it in place.

## Our customer number

> **Where:** Contracts → Suppliers → edit a supplier → **Our customer number** · ([#601](https://github.com/edmozley/freeitsm/issues/601), after 7.2.0)

The number a supplier knows you by - your account number with them - so you can quote it on contracts, support requests and purchase orders. It is typed **once, on the supplier**, and shown wherever that supplier is used:

| Where | What you see |
|---|---|
| The supplier's page, and the supplier in **People** | *Our customer number* with the other details |
| A **contract** with that supplier | *Our customer number* beside the supplier |
| A **purchase order** to that supplier | On the PO's page; under the supplier's name when you pick one (you can also type the number to find the supplier); and on the **PDF sent to the supplier** |
| **Emailing them from a ticket** | Under their service desk address and their contacts in the To / Cc suggestions, ready to copy into the message |

![A supplier with its customer number](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/supplier-customer-number.png)

![A contract showing the supplier's customer number](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/contract-supplier-customer-number.png)

- **Nothing keeps a copy.** A PO or contract reads the number from the supplier each time, so changing it on the supplier changes it everywhere - including POs already made. A PO sent as a PDF keeps the number it was sent with, in the PDF filed with the PO.
- **Optional**, up to 100 characters. Empty shows nothing.
- **REST API:** `customer_number` on a supplier (read and write); `supplier_customer_number` on a purchase order (read-only).
- **Before Database Verification** the field is not saved and nothing shows; everything else works as before.

How it works: [Purchase orders - Developer Guide → Our customer number](Purchase-Orders-Developer-Guide#our-customer-number-601).

## Contacts (`contacts/`)

Supplier contacts with:
- Name (first / surname)
- Job title
- Email (clickable `mailto:` link)
- Mobile, direct dial, switchboard
- Linked supplier (clickable through to the supplier view)
- **Roles** - what they do for you (see [Contact roles](#contact-roles) below)
- Active flag

Same sidebar pattern as Suppliers — *Overview* groups contacts by supplier with Active / Inactive counts per supplier.

### Contact roles

*Discussion [#603](https://github.com/edmozley/freeitsm/discussions/603).* What a supplier's contact does for you: **Account manager**, **Sales**, **Service and support**, **Accounts and billing** - or your own, in **Contracts -> Settings -> Contact roles** (a list you keep: name, description, order, In use). Tick a contact's roles in their dialog; they show as small labels under the name.

- A contact can have several roles, or none.
- A role switched off (not **In use**) stays on the contacts who already have it, but is no longer offered.
- A **purchase order** shows its supplier's contacts by role on its Contacts card, and one can be the PO's main contact - see [Purchase orders: contacts and other organisations](Purchase-Orders#contacts-and-other-organisations).

![A contact's roles](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/603-contact-dialog.png)

![Contracts -> Settings -> Contact roles](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/603-contracts-contact-roles.png)

A supplier's page also lists its **purchase orders** - its own, and those it is involved in as a reseller, manufacturer or the like (*As Manufacturer*) - for anyone who can open Purchase orders.

## Settings (`settings/`)

Tabbed management of:
- **Supplier types** (e.g. *Software vendor*, *Hardware reseller*, *Telecoms*)
- **Supplier statuses** (e.g. *Active*, *Pending review*, *Cease use*)
- **Contract statuses**
- **Payment schedules** (e.g. *Monthly*, *Quarterly*, *Annual upfront*)
- **Contract term tabs** — the tab set that appears in the contract editor's Terms Detail section
- **Contact roles** — what a supplier's contact does for you ([above](#contact-roles))

## RFP Builder (`rfp-builder/`)

AI-powered procurement requirements builder for end-to-end RFP generation.

**Every RFP belongs to a company** (3.5.0) — *Company* on the New / Edit RFP form, the company you are working in by default. Only analysts who can see that company see the RFP, its documents, requirements, sections and scores; the list follows the company switcher, and an RFP's contract must be in its company. Suppliers and RFP departments stay shared by every company.

> 🔧 **Developers:** `includes/rfp_scope.php`. Every endpoint in `api/rfp-builder/` calls `rfpGate(kind, key)` right after its module check — it reads the id from the query, form or JSON body, finds its RFP (`rfpIdOf`: documents, extracted and consolidated requirements, conflicts, sections, framing, invited suppliers) and answers *RFP not found* for one out of reach. The five streaming endpoints use `rfpCanView()` and answer as an event. `get_rfps.php` uses `rfpListSql()`. `tests/rfp-companies.php` fails if an endpoint is added without the gate.

- **Phase 1**: Upload departmental feedback documents (one per department) — Word (.docx) files only, up to 20 MB
- **Phase 2**: AI extracts every requirement / pain point / challenge from each document
- **Phase 3**: A single AI consolidation pass deduplicates across departments, proposes 8–20 RFP categories, assigns priorities, and flags genuine contradictions
- **Phase 4 — Generation**: Introduction + scope + response instructions framing plus per-category sections, all streamed live (claude.ai-style SSE) with live progress trackers, TinyMCE editing per section, version history with restore, Pass 4 *restyle* that re-applies the style guide without changing meaning, and a print-friendly preview page for PDF export
- **Phase 5 — Supplier scoring**: Click-to-light 0–5 score boxes (red→green gradient), per-category running averages, full-screen radar chart, multi-analyst rollup
- **Cross-supplier compare**: Big-number cards, multi-supplier radar overlay, category winners table marking the leader and gap

Manual editing tools — edit / split / merge / add custom / conflict resolve — refine the consolidated set. Lock to gate Phase 4 generation so consolidation is finalised before the AI starts drafting.

Additional surfaces:
- **Coverage heatmap** — category × department visualisation
- **AI activity panel** + full filterable audit trail
- **In-app help guide** with the same scroll-spy pattern as other help pages

## Asking AI about contracts

Through [Talk](Talk) or an AI assistant connected through MCP *(after 6.1.0)*:

- **"Which contracts need notice this month?"**, **"What is up for renewal?"** - `renewals_due`: active contracts whose notice date or end date falls in the next 30 days (or as many as you ask, up to a year), soonest first, with the supplier or customer, owner and value - and it says when a contract's notice date has **already passed**.
- **"Who do we ring at the printer supplier?"** - `supplier_contact`: the supplier's contacts and latest contracts. Through an MCP key it lists only contracts in the key's own companies (fixed after 6.1.0).

The tools only read, and answer as the person asking: only what they could open on screen, in their companies. See [Talk](Talk) and [MCP server](MCP-Server); which tools Talk and Warbot may use is chosen on [System → AI tools](AI-Tools-Settings).

## Help (`help.php`)

Guided help page with left-pane navigation, scroll-spy, and 7 sections covering contract management, rich-text terms, suppliers, contacts, settings configuration, and best practice tips.

## Key Tables

| Table | Purpose |
|-------|---------|
| `contracts` | Core contract record |
| `contract_terms` | Per-term-tab rich-text content per contract |
| `contract_term_tabs` | Configurable tab definitions |
| `contract_statuses` | Status lookup |
| `payment_schedules` | Schedule lookup |
| `suppliers` | Supplier register |
| `supplier_types`, `supplier_statuses` | Lookups |
| `contacts` | Supplier contacts |
| `rfp_*` | RFP Builder tables (uploads, requirements, categories, drafts, versions, scoring) |
