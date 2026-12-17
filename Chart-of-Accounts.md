# 📒 Chart of accounts

**New in 5.1.0 · [#282](https://github.com/edmozley/freeitsm/issues/282) · System → Chart of Accounts · Developers: [Chart of accounts — Developer Guide](Chart-of-Accounts-Developer-Guide) · API: [REST API: Chart of accounts](REST-API-Accounts)**

The accounts your finance department reports costs and income by - *2.0.3.0.4 Software Licences*, *2.1.0.3.2 Computer Equipment*, *1.3.0.0.1 Employee Payroll* - kept in FreeITSM for each company.

---

## Why there are two lists

Accountants keep two separate dimensions:

| | Says | Example |
|---|---|---|
| **[Cost centre](Cost-Centres)** | **Who** pays - a department or budget holder | 0010 IT |
| **Account** | **What kind of cost** it is | 2.0.3.0.4 Software Licences |

FreeITSM has had cost centres since 3.1.0. The chart of accounts adds the second list beside it - it never replaces it. A project's spending can then be reported the way finance reports it: by account, not just in total.

## What an account has

| | |
|---|---|
| **Code** | Exactly as your finance system writes it - `2.0.3.0.4`, `4000-100`, `0010`. Kept as text, so leading zeros stay; capitals are ignored when matching |
| **Name** | *Software Licences* |
| **Kind** | **Expense**, **Fixed asset**, **Payroll** or **Income** - chosen from a list |
| **Description** | Optional |
| **Parent** | Optional, for the hierarchy (`2.0.3.0.4` under `2.0.3.0`) |
| **Active** | Retire, don't delete: an inactive account stays on anything already charged to it but is not offered for anything new. *(5.1.0)* An account a budget line or a project's defaults use cannot be deleted at all |

**The kind** decides which section of a project's costs-by-account an account is counted in, so income is never added to costs:

- **Expense** - running costs, spent and gone (licences, professional services)
- **Fixed asset** - equipment that is capitalised and kept, including the time spent building it
- **Payroll** - people's time and pay
- **Income** - money coming in: a charge to a client, grant funding

A new account placed under a parent starts with the parent's kind.

**Every account belongs to one company**, like cost centres: two companies can both have a `2.0.3.0.4`. With **All companies** chosen in the top bar you see every company's chart at once.

## Getting your chart in

- **By hand** - **Add**.
- **From a spreadsheet** - **Import** an Excel workbook (.xlsx) or CSV whose first row is headings. Only **Code** is required; a new account also needs a **Name** and a **Kind**, or a **Parent code** to take the kind from. Kinds can be written the way your finance system writes them - *Opex*, *Capex*, *Salaries*, *Revenue*, or German (*Aufwand*, *Anlage*, *Personal*, *Ertrag*) - and headings like *Account*, *GL code*, *Konto* or *Kontoart* are understood. **Preview** shows every change first; one bad row and nothing is imported.
- **From your finance system, every night** - `POST /api/v1/accounts/sync` ([REST API: Chart of accounts](REST-API-Accounts)), matched on code: nothing is ever duplicated or deleted.

**Export** gives the chart back as .xlsx or CSV - the easiest way to get an import's layout right is to export, edit, and import.

> 💡 **Leading zeros.** Opening a CSV in Excel and saving it turns `0010` into `10` before FreeITSM sees it. Edit in the **.xlsx** export instead - its codes are stored as text.

**Want to see exactly what an import read?** Switch on **Reporting → Settings → Imports** and every Preview and Import is logged step by step: [Import logs](Import-Logs).

## What it is used for

The list is part 1 of [the design](Project-Chart-Of-Accounts-Design). All five parts shipped together in 5.1.0:

1. ✅ **Accounts on project budget lines** - one account, or a split by amount or percentage - and each project's default accounts. *(5.1.0 - see [Projects → Accounts](Projects#accounts-510))*
2. ✅ **Accounts on tasks** - for the time logged on them, split by percentage; subtasks use their parent's. *(5.1.0 - see [Tasks → Account](Tasks#account-510))*
3. ✅ **Income lines** on a project, against an income account. *(5.1.0 - see [Projects → Income](Projects#income-510))*
4. ✅ **A project's costs and income by account** - planned, actual and forecast per account, subtotalled by kind - plus a view across all projects, a Report Packs block, export and the API. *(5.1.0 - see [Projects → Costs and income by account](Projects#costs-and-income-by-account-510))*

## A second catalogue *(6.4.0)*

Some organisations must report the same spending twice: in their own chart of accounts, and under a catalogue someone else lays down - a lender's, or the public budget codes every purchase is made under. The **Second catalogue** keeps those other codes and maps your accounts to them, so nothing is entered twice. Requested by a supporter of the project; the design and its decisions are on [Numbering, nested projects, second catalogue - design](Project-Numbering-Nesting-Accounts-Design) (stage 3).

### Setting it up

1. On **System → Chart of Accounts**, below your accounts, give **Second catalogue** a name - *Public budget codes*, say - and **Save**. With no name, nothing about it shows anywhere (its accounts and mappings are kept if you clear the name later).
2. **Add** its accounts - a code and a name each, for each company, with the same code rules as your own (text, unique ignoring capitals).
3. **Map** your accounts: edit an account and choose **Maps to (Public budget codes)**. Several of your accounts can map to the same one.

![The accounts list with a Public budget codes column (Telephony is Not mapped), and the Second catalogue panel below with its three accounts and how many of yours map to each](images/second-catalogue-panel.png)

![An account's edit window with Maps to (Public budget codes) set to 2.6.1 Equipment and furniture](images/second-catalogue-maps-to.png)

The accounts list gets a column named after the catalogue, showing each account's mapping or **Not mapped**; the catalogue's list says how many of your accounts map to each of its accounts, and how many of yours are still unmapped.

### Seeing the figures either way

A project's **Budget → Costs and income by account**, the portfolio's **Charts** view and the **Project costs by account** report pack block (option **Group by**) can show the same figures grouped by the catalogue. The panel gets a **Show by** switch beside the export - *Our accounts* or the catalogue's name - and your browser remembers the choice; the export follows it.

| Our accounts | Public budget codes |
|---|---|
| ![By our accounts: Software licences, IT services and Telephony separately](images/second-catalogue-budget-ours.png) | ![The same project by Public budget codes: licences and services together under 2.2.8 Goods and services, Telephony as Not mapped](images/second-catalogue-budget-catalogue.png) |

**The totals are always the same.** It is the same breakdown regrouped through the mapping - nothing is worked out again - so the two views can never disagree. An account not mapped yet is listed as **Not mapped**, never left out, so the gap shows. Sections stay by kind (expense, fixed asset, payroll, income), because the kind belongs to your own account.

### Good to know

- **Every company has its own catalogue accounts**, like its own accounts, and an account maps only within its company. The catalogue's **name** is one for the whole install.
- A catalogue account **your accounts map to cannot be deleted** - map them elsewhere, or switch it off: an inactive one is not offered for new mappings, and accounts already mapped keep it.
- **REST API**: an account returns `catalogue_account` and takes `catalogue_account_id`; a project's `/budget` returns `by_catalogue`; `GET /projects/by-account?by=catalogue` groups the portfolio by it. See [REST API: Accounts](REST-API-Accounts).

How it is built: [Second account catalogue - Developer Guide](Second-Account-Catalogue-Developer-Guide).

**Related:** [Cost centres](Cost-Centres) · [Projects](Projects) · [The design](Project-Chart-Of-Accounts-Design)
