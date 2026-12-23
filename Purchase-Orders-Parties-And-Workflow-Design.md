# Purchase orders: several organisations, contacts, and a workflow per company - design

**Status: AGREED and BUILT** (23 December 2026). Asked for in [discussion #603](https://github.com/edmozley/freeitsm/discussions/603) by @acelr22, who answered both questions the same day (as @acelr1322): **1a** and **2a**. Built the same evening - in the next release.

- How to use it: [Purchase orders](Purchase-Orders#contacts-and-other-organisations) · [Contracts -> Contact roles](Contracts#contact-roles)
- How it is built: [Purchase orders: organisations, contacts and statuses per company - developer guide](Purchase-Orders-Parties-Developer-Guide)

Two other parts of #603 are already built (next release): documents open on the page without downloading, and the life of a PO after Ordered (Partially delivered, Completed, the Open / Delivered / Completed tiles, and statuses the approvals need protected). See [Purchase orders](Purchase-Orders#ordered-delivered-and-the-actual-cost).

---

## Part 1 - more than one organisation on a PO, and their contacts

### The request

> Would it be possible to support multiple associated vendors/suppliers or organizations within a single PO? ... separate contact information for each, such as account representatives, sales contacts, service representatives, email addresses and phone numbers. Ideally, we could maintain a vendor directory and reuse these details when creating future POs.

### What exists today

- **The vendor directory exists.** Contracts -> Suppliers is shared with Purchase orders: legal and trading name, address, type, status, and **Contacts** (Contracts -> Contacts) - name, job title, email, mobile, direct dial, switchboard. A PO picks its supplier from that list, and a new supplier can be added from the PO form.
- **A PO has one other party**: a supplier, a customer, or a one-off organisation typed on the PO.
- **Contacts are used by Send**, which offers the supplier's contacts as recipients. The PO's page does not list them, and a contact has no *role*.

### The proposed shape

1. **Contact roles.** A contact gets a role from a list you keep: Contracts -> Settings -> **Contact roles**, starting with *Account manager*, *Sales*, *Service and support* and *Accounts and billing*. A contact can have several roles, or none.
2. **A Contacts card on the PO.** It lists the supplier's contacts by role, with email and phone, each one click to email or call. **Main contact for this PO** picks one: Send offers that contact first, and the PDF can name them.
3. **Other organisations on a PO.** Beside the supplier, a PO can list other organisations involved, each with a role and, optionally, a contact. Roles come from a list you keep (Purchase orders -> Settings -> **Organisation roles**, starting with *Reseller*, *Manufacturer*, *Service provider*, *Installer* and *Finance company*). Each can be a directory supplier or a one-off. They show on the PO, on the supplier's page ("involved in N POs") and in search.
4. **Save a one-off to the directory.** A one-off organisation on a PO gets **Add to suppliers**, so details typed once are reused next time.
5. **Copy the PO to them** (optional, per send): Send can copy the other organisations' main contacts.

### Settings

| Setting | Where | Default |
|---|---|---|
| Contact roles | Contracts -> Settings | the four above |
| Organisation roles | Purchase orders -> Settings | the five above |
| Other organisations on a PO | Purchase orders -> Settings -> General | on (nothing shows until one is added) |

### Not in this

- **Splitting the money across suppliers** - see question 1.

---

## Part 2 - the workflow and dashboard, per company

### The request

> Let each organization customize which PO stages and dashboard cards they actually use ... enable or disable individual lifecycle stages and dashboard cards, customize stage display names, configure which stages count as open, completed, or archived, configure approval requirements. Settings should apply independently to each organization ... disabling a stage shouldn't delete historical records ... prevent administrators from disabling stages required for an active workflow ... dashboard cards for disabled stages should no longer appear.

### What exists today

| Asked for | Today |
|---|---|
| Enable or disable stages | ✅ Settings -> Statuses: untick **In use**. Nothing is deleted; POs keep their status. |
| Rename them | ✅ Any status can be renamed and coloured. |
| Which count as open, completed, archived | ✅ Each status has a **meaning**. The Open tile follows the meaning, and Settings -> General sets whether Delivered is already finished. |
| Approval requirements | ✅ Settings -> Approvals: chains of steps, with conditions (supplier, total, cost centre, **company**...). |
| Refuse disabling a stage an active workflow needs | ✅ Built for #603: refused while an active approval chain uses it, or when it is the last status approvals need. |
| Choose the dashboard cards | ❌ The tiles are fixed. |
| All of this per company | ❌ Statuses are one list for the install. Approval chains can be per company (the Company condition). |

### The proposed shape

1. **Choose the dashboard tiles** - Purchase orders -> Settings -> General -> **Dashboard tiles**: tick the tiles to show, all ticked by default. On an install with several companies, each company can have its own choice, falling back to the install's. A tile for a meaning with no status in use (no Partially delivered status, say) hides itself anyway.
2. **Statuses per company** - the shape depends on question 2.

### Settings

| Setting | Where | Default |
|---|---|---|
| Dashboard tiles | Purchase orders -> Settings -> General (per company where there are several) | all |

---

## Questions

1. **Does one PO ever pay more than one supplier?** For example, the laptops from a reseller and the warranty from the manufacturer, on one PO with one total.
   - **a) No - the other organisations are involved but not paid on this PO** (reseller, manufacturer, installer). Money stays with the one supplier, and a second supplier paid means a second PO. *Closest to ITIL*: supplier management and purchasing keep one order per supplier, so each supplier's spend, contracts and performance stay clear. **My recommendation.**
   - b) Yes - each line can name the supplier it is paid to. Totals, budgets, tax, Send and the supplier's spend would all have to split by line. Much bigger, and it blurs each supplier's spend.
2. **With several companies, does each company need its own list of statuses, or one list it can hide statuses from?**
   - **a) One shared list; each company hides the statuses it does not use and can add statuses of its own** (each with one of the shared meanings). Reports and the AI compare like with like across companies, because the meanings are shared. This is how asset types and statuses already work per company. *Closest to ITIL*: one consistent lifecycle, tailored. **My recommendation.**
   - b) A completely separate list per company - most freedom, but "Delivered" in one company can mean something different in another, and cross-company figures stop lining up.

## Decisions

| Date | Decision | Options | Chosen, and why | Who |
|---|---|---|---|---|
| 23 Dec 2026 | Build documents-in-the-viewer, Partially delivered/Completed, the Open/Delivered/Completed tiles and the status guard straight away | build now · wait for the design | **Build now** - nothing in them needed a decision; each judgement call became a setting | Me (house rule) |
| 23 Dec 2026 | Is a Delivered PO finished? | always · never · a setting | **A setting, default Delivered** (as the dashboard always counted); teams that close a PO after the invoice choose Completed | Me (configurable where opinions differ) |
| 23 Dec 2026 | Which statuses can be switched off | any · none · not those approvals need | **Not those approvals need** (an active chain's step status, or the last of an approval meaning); the stages after approval stay optional | Me, from @acelr22's "prevent disabling stages required for an active workflow" |
| 23 Dec 2026 | Contact roles and organisation roles | fixed words · lists you keep | **Lists you keep, with a starter list** (no typed config) | House rule |
| 23 Dec 2026 | Q1: does one PO ever pay more than one supplier? | a) no - the others are involved, not paid (*closest to ITIL*) · b) each line names who it is paid to | **a)** - "One supplier being paid per PO makes the most sense." The other organisations carry no money: totals, tax, budgets and supplier spend never read them | @acelr22 |
| 23 Dec 2026 | Q2: statuses per company | a) one shared list, each company hides and adds (*closest to ITIL*) · b) a separate list per company | **a)** - "keeps things flexible without making configuration unnecessarily complicated" | @acelr22 |
| 23 Dec 2026 | Where a company tailors its statuses | the active company (as Assets -> Settings does) · a Company picker on the Statuses tab | **A picker on the tab** - Purchase orders -> Settings already sets per-company things in place (tax rates, the send mailbox) without switching company; the hide layer is the same `tenant_config_hidden` table | Me (consistency with the module) |
| 23 Dec 2026 | Can a company edit a shared status? | yes · only hide it | **Only hide it** - editing a shared status from one company would change it for every company; a company adds its own instead | Me (as asset statuses) |
| 23 Dec 2026 | A PO already in a status its company then hides | moved · kept | **Kept** - hiding never strands a PO; it just stops being offered (`statusesFor()` keeps the PO's own) | Me (nothing is lost) |
| 23 Dec 2026 | A company's own status as the default | allowed · shared ones only | **Shared ones only** - the default is one flag for the install; a company that hides it starts new POs in its first status | Me |
| 23 Dec 2026 | Hiding a status the approvals need | allowed · refused | **Refused** - the same rule as switching one off, counted in that company's list | @acelr22's "prevent disabling stages required for an active workflow" |
| 23 Dec 2026 | Dashboard tiles | fixed · install-wide choice · per company | **A choice for the install, each company following it or having its own**, every tile by default (today's dashboard); the dashboard follows the company being worked in. A tile also hides itself when no status in use has its meaning and nothing is in it | Me (configurable where opinions differ) |
| 23 Dec 2026 | A one-off organisation into the directory when a supplier of that name exists | a second supplier · reuse it | **Reuse it** - the same name match the PO form already uses (`matchSupplier()`), so the directory does not fill with duplicates | Me |
| 23 Dec 2026 | Add to suppliers on an approved, locked PO | refused (lock) · allowed | **Allowed, written to the history** - it is the same organisation, so nothing the PO was approved on changes | Me |
| 23 Dec 2026 | Send's limit | 5 addresses · 10 | **10** - the supplier's own plus the other organisations' contacts copied in | Me |
| 23 Dec 2026 | A supplier's page | no PO panel · its own POs · its own and those it is involved in | **Both**, an involved one saying as what ("As Manufacturer"), and **no totals** - an organisation involved in a PO is not paid on it | Me, from the design ("involved in N POs") |

Related: [Purchase orders](Purchase-Orders) · [Purchase orders design](Purchase-Orders-Design) · [Stage 3 developer guide](Purchase-Orders-Stage-3-Developer-Guide)
