# Cost centres

**Since 3.1.0 · Asked for in [#160](https://github.com/edmozley/freeitsm/issues/160) · How it works underneath: [Cost centres — Developer Guide](Cost-Centres-Developer-Guide) · From other systems: [REST API: Cost centres](REST-API-Cost-Centres)**

The codes your finance department charges costs to — some organisations call them nominal or budget codes. **System → Cost Centres** keeps the list, per company, and keeps it in step with your finance system by spreadsheet or by API.

> **On request forms (5.10.0):** a form's **Lookup** question can ask *which cost centre?* - see [Forms: lookup fields](Forms#lookup-fields). It is the first part of [financial approvals](Financial-Approvals-Design), where a cost centre's owner will approve requests charged to it.

---

## What a cost centre is

A **code**, a **name**, an optional **description**, an optional **parent** (so you can build a hierarchy), and **active** or **inactive**.

**Every cost centre belongs to one company.** On a multi-company install the list follows the company switcher in the top bar, and two companies can both have a 0010. Choose **All companies** to see every company's list at once, with a Company column.

## Codes are kept exactly as written

- Letters and numbers both work — `0010`, `N1414`, `4000-100`, `CC.01` — up to 50 characters.
- **Leading zeros are kept.** A code is text, never a number.
- **Capitals are ignored when matching**, so `N1414` and `n1414` are the same code.
- Spaces at either end are removed; nothing else is changed.

## Inactive or delete?

**Make it inactive.** An inactive cost centre stays on everything already charged to it but isn't offered for anything new. **Delete** is for a mistake, and is refused while it has cost centres below it or anything charged to it.

## Charging assets, contracts, people and domains (3.5.0; domains 3.9.0)

Each **asset**, **contract** and **person** can be charged to one cost centre - the *Cost centre* box beside Supplier on an asset, under Financial on a contract, and in the person editor (Tickets → Users, Assets → Users; shown on their People page). The list offers the **active** cost centres of the record's **own company** (a person with no company: the Default company's). Something already charged to one that has since been made inactive keeps it. Moving a contract or person to another company needs one of the new company's cost centres, or none.

- **Assets → Table** has a *Cost centre* column to sort and filter by.
- The **asset import** takes a *Cost centre* column of **codes** (`0010`, `N1414`) - always read as codes, never as ids.
- **Domains** *(3.9.0, [#188](https://github.com/edmozley/freeitsm/issues/188))* choose theirs under **Edit → Cost centre**, from the domain's company. Domains from before 3.9.0 had a free-text box and are treated exactly like old contracts below: text matching a code was linked on upgrade, anything else shows as *previously recorded* until a cost centre is chosen. The domains CSV import, bulk edit and REST API still take text - as a **code**, refused if no cost centre has it.
- **Contracts from before 3.5.0** had a free-text box. Text matching a cost centre's code was linked on upgrade; anything else shows as *Previously recorded: …* until a cost centre is chosen.
- The **REST API** takes `cost_centre_id` on assets, contracts, requesters and domains; contracts and domains also take the code as `cost_centre` ([domains](REST-API-Domains)).

## An owner and a deputy *(5.10.0, [#160](Financial-Approvals-Design))*

Each cost centre can say **who answers for it** - the people who will approve requests charged to it once [financial approvals](Financial-Approvals-Design) arrive.

| | |
|---|---|
| **Owner** | One **person**, or a **people group** when a team shares the budget - controlling, or a third-party funded project. People groups can include portal users, so members need no service desk account |
| **Deputy** | A person who covers for the owner |

Set them in the cost centre's **Edit** window (search for a person by name or email). A named person must be **active** and in the cost centre's own company - someone with no company counts as the Default company's - and the deputy cannot be the owner. People groups belong to the whole install.

The **Owner** column shows both. A person who has since left is **kept and marked *left***, never quietly removed, so you can see what needs a new owner. A person's People page lists what they are **Responsible for**.

**From your finance system:** the import and the [API](REST-API-Cost-Centres) take **Owner email**, **Owner group** (the people group's name) and **Deputy email**, and the export writes them. An address that matches nobody in that company stops the whole import and is listed. Leave the columns out and the owners stay as they are; an empty cell clears that owner. German headings work too - *Verantwortlicher*, *Stellvertreter*.

## Observers *(7.1)*

Teams who may **see** what is charged to a cost centre - its orders and requests - without being its owner, and without approving or changing anything: a research office watching its own cost centres, a third-party funding team, Controlling.

- **Observers on a cost centre** - in its **Edit** window, below Owner and Deputy, tick one or more **people groups**. Tick **several** when more than one team watches the same cost centre (Research *and* Third-party funding on a funded project) - one cost centre, any number of observing teams. A group observing a cost centre also observes the ones **beneath** it.
- **Groups who observe every cost centre** - the panel at the top of the page, for a team such as Controlling. They may see everything charged to any cost centre, and the orders and requests with **no cost centre**, so the gaps can be found and fixed.

People groups can hold portal users as well as service desk staff, so observers need no service desk account. A group switched off counts for nothing, and stays on the cost centre marked *switched off*.

This records **who may see what**. The observers' own view of their orders is the next step. Until then a team can be emailed its orders by a [Report Pack](Report-Packs#the-purchase-orders-blocks-71-cost-centres) limited to its cost centres, and the [Purchase orders list](Purchase-Orders#search) filters by cost centre, including **No cost centre**.

**Guide with screenshots:** [Cost centres - observers, reports and orders without one (PDF)](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/guides/Cost-Centres-Observers-Reports-Guide.pdf)

![Observers in the Edit window of a cost centre](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/cost-centre-observers.png)

## Billing details (Bill to) *([#614](https://github.com/edmozley/freeitsm/issues/614))*

Where a purchase order charged to a cost centre is billed - so a main site that orders for several smaller ones can tell each supplier which site to invoice.

- **Bill to (organisation or site)** - the name the invoice should be made out to.
- **Billing address** - one line per line of the address.

Both are in the cost centre's **Edit** window and both are optional. A cost centre with none uses its **parent's**: give a site its billing details once and every department under it bills there too; a department billed elsewhere gets its own. The name and the address always come from the same cost centre, never one from each. The list shows each cost centre's **Bill to** under its description - in italics when it is the parent's.

![Billing details](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/614-cost-centre-billing.png)

![The list, with Bill to](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/614-cost-centres-list.png)

On a purchase order charged to the cost centre, **Bill to** shows on the PO page and is printed on the PDF sent to the supplier ([Purchase orders](Purchase-Orders#sending-a-po-to-the-supplier)). The REST API takes `billing_name` and `billing_address` too ([REST API - Cost centres](REST-API-Cost-Centres)). Step by step with pictures: [Purchase orders by site - how to use it (PDF)](https://github.com/edmozley/freeitsm/wiki/guides/Purchase-Orders-By-Site-Guide.pdf).

## Importing and exporting

- **Export** downloads the list as an **Excel workbook (.xlsx)** or **CSV**: Code, Name, Description, Parent code, Active. The easiest way to prepare an import is to export, edit, and import again.
- **Import** reads .xlsx or CSV with headings in the first row. Only **Code** is required (plus **Name** for a new one). Common alternatives are recognised (*Cost centre*, *Number*, *Kostenstelle*…), unknown columns are ignored, and CSVs with commas, semicolons or tabs all work.
- Codes already in the list are **updated**, new ones **added**, and nothing is deleted. Tick **Make cost centres that are not in the file inactive** when the file is your complete list.
- **Preview** shows exactly what will happen first. If any row has a problem, every problem is listed with its line number and **nothing** is imported.
- **Fixed the file? Choose it again.** Preview keeps a copy of the file as it was when you pressed it, and **Import** brings in exactly that copy. After you fix and save the file, choose it again before pressing Preview - if you forget, the screen names the file and asks you to *(after 6.6.2, [#557](Issue-557-Import-Kept-The-Old-File))*.

> ⚠️ **Excel and CSV eat leading zeros.** Open a CSV in Excel and save it, and `0010` becomes `10` before FreeITSM ever sees it. Edit your list in the **.xlsx export** instead — its codes are stored as text.

- **Want to see exactly what an import read?** Switch on **Reporting → Settings → Imports** and every Preview and Import is logged step by step - the file, its fingerprint, the columns and every row: [Import logs](Import-Logs).

## Syncing from your finance system

Your accounting or ERP system can send the whole list to **`POST /cost-centres/sync`** as often as you like — nightly is typical. It works exactly like an import: matched on code, nothing duplicated, all or nothing, with a dry-run option. See [REST API: Cost centres](REST-API-Cost-Centres).

## Who can manage them

Anyone who can open **System**. The full guide is in the app under **System → Help → Cost Centres**.

---

**Related:** [Cost centres — Developer Guide](Cost-Centres-Developer-Guide) · [REST API: Cost centres](REST-API-Cost-Centres) · [Multi-company](Multi-Tenancy-Concepts)
