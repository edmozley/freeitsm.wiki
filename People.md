# People

**Folder**: `people/` · **Colour**: Plum `#a21caf` · Raised in [#153](https://github.com/edmozley/freeitsm/issues/153)

**One page per person and per company, with everything FreeITSM knows about them from every module.**

The people who raise tickets are the same people who hold laptops, take courses, fill in forms and — since [contracts with customers](Customer-Contracts) — buy from you. Each module already knew its own part. People puts the parts together, without moving or copying anything: every section is read from the module that owns it, at the moment you open the page.

---

## The pages

| Page | What it shows |
|---|---|
| **People** | Everyone in Users. Search by name, email, job title or employee ID; show current people, leavers or everyone; narrow to one company. |
| **Organisation** *(4.8.0)* | Who reports to whom, as a tree or a chart, with the gaps: leavers who still manage people, and directory people with no manager. Export as PNG, SVG, PDF, CSV, JSON or XML. See [Organisation chart](Organisation-Chart). |
| **Companies** | Each company you can see, as a card: its ticket code and email domains, then its **people**, **open tickets** and **equipment** - the same figures its own page shows, and the ticket and equipment figures only if you can open Tickets and Assets. A search box above the cards finds a company by name or ticket code. |
| **A person** | Their details, manager and the people who report to them — then their **tickets** (how many are open), the **equipment they hold**, **contracts** and **domains** where they are the customer, their **courses** and how far through each, the **forms** they submitted from the portal, and the **projects** they are part of, with their role and what they are accountable or responsible for *(3.2.0)*. |
| **Groups** *(after 4.11.0)* | Groups imported from Microsoft Entra ID, with a page per group and its members. The tab appears once a group has been imported, and the People list gains a **Group** filter. See [Groups in People](Importing-People-from-Entra-ID#groups-in-people). |
| **A company** | Its people (with a filter), and the same sections for the whole company: its tickets, its equipment and who holds it, contracts with it as the customer, its domains, how many of its people have finished or started each course, and forms its people submitted. |
| **Suppliers** *(3.1.0)* | Every organisation in Contracts → Suppliers, with its type, where it is, and how many contacts and contracts it has. Search by the supplier's name, the town, or the name or email of anyone who works there; show current suppliers or all of them. |
| **A supplier** *(3.1.0)* | Its details and its **contacts**, then the **contracts** with it, the **equipment** bought from it, and its **domains** — where it is the registrar, the customer, or the technical contact through one of its people. An **As** column says which. *(3.3.0)* **Tasks with them**: work given to the supplier as a [contractor](Projects#contractors-330), open first, with its project and who here chases it (needs Tasks). |
| **A supplier contact** *(3.1.0)* | How to reach them, their supplier, and the **domains** they are named on as customer or technical contact. *(3.3.0)* The **tasks** given to them as a contractor. |

Each section shows ten rows, with **Show all** for the rest. The coloured counts across the top jump to their section.

## Getting there

- **The waffle menu** and the landing page — *People*.
- **⌘K** — type a name, an email, a company, a supplier or a supplier's contact.
- **From a record** — a contract's customer, and a domain's customer and technical contact, link to their pages.
- **From Tickets → Users and Assets → Users** — the **People** button on someone opens their page.

## Why a section is missing

Each section comes from its own module and appears **only if you can open that module**. An analyst who cannot open Tickets sees no Tickets section — not an empty one, which would wrongly suggest the person has never raised a ticket.

**Suppliers and their contacts** belong to Contracts, so the **Suppliers** tab and their pages need **Contracts** as well as People. Without it the tab is not shown and the pages read as *not found*.

Everything is also limited to **the companies you can access**. A person in a company you cannot see reads as *not found*, and so does their company. Tickets, equipment and domains follow the same rule: you see the ones in companies you can access, whichever company the header is set to.

## Email addresses and history *(5.2.0)*

People write from a **private address** exactly when they cannot get into their work account (MFA trouble, a locked account) - and that used to make a second person, whose tickets never showed in their portal. Asked for in [#308](https://github.com/edmozley/freeitsm/issues/308).

A person's page has two more cards under **Details**:

- **Email addresses** - their main address, and any **linked** ones, each saying how it was added (*linked by Sam*, *added by them in the portal*, *from a merged person*). Mail from a linked address is **theirs**: a new ticket from it is raised for them and shows in their portal, and it files with their company. Replies still go to the address they wrote from. **A linked address never signs anybody in** - signing in, password resets and single sign-on stay on the main address, so a compromised private mailbox is not a way into the account.
- **History** - who linked or removed which address, people merged in, an address a directory took back.

**Adding one.** The person can add it themselves in the portal (*My account → Your email addresses*): a link is emailed to the address, and it is linked only when they open it - proof the mailbox is theirs. Or anyone who can edit people (Tickets) types it into **Email addresses → Link**: no link is needed, you vouch for it, and History records your name. **Remove** takes a link off; tickets already raised from it stay where they are.

**One owner per address.** An address is linked to one person only, and is never another person's main address. Tickets → Users, the REST API and portal registration refuse an address linked to someone else. A **directory wins**: when Entra, LDAP, CardDAV or single sign-on makes an address somebody's main address, it is taken off whoever had it linked, and their History says so.

**A duplicate person.** Linking an address that is already somebody's main address - nearly always a person made the first time they wrote from it - offers to **merge** them in: their tickets move to this person (each ticket's history says *Requester: old → new*), the address becomes one of this person's, and the duplicate is **removed** - or, when something else still refers to them (an asset, a group, a case...), **switched off** with no address. Never merged: someone who **signs in** (a portal password or single sign-on - a real account), someone a **directory** keeps up to date (it would only bring them back), or someone in **another company**.

The ticket side - changing a ticket's requester - is on [Tickets](Tickets#changing-the-requester-520). Developers: [Linked email addresses - Developer Guide](Linked-Email-Addresses-Developer-Guide).

## Changing someone

**Edit** at the top of a person's page changes their details, manager, company and sign-in **without leaving People** *(5.8.0, GH #397)* - the same editor as Tickets → Users and Assets → Users, so it behaves exactly as it does there (a field owned by a directory stays read-only; a manager you cannot see is kept). It is there for anyone who can open Tickets or Assets. Save, and the page shows the change. **Open in → Tickets / Assets** opens the person in that module instead - for Delete (Tickets) or Deactivate (Assets), which stay on those screens. A supplier or a supplier contact still has **Edit in Contracts**.

### New *(5.7.0)*

*([#397](https://github.com/edmozley/freeitsm/issues/397), [#398](https://github.com/edmozley/freeitsm/issues/398), asked by @pappas81.)* The **People**, **Companies** and **Suppliers** lists each have a **New** button. Because People only reads, it opens the screen that creates that record with its Add dialog already open: **Tickets → Users** for a person, **System → Companies** for a company, **Contracts → Suppliers** for a supplier. Each button shows only to someone who can create there: write access to Tickets or Contracts, and a system administrator for companies. Those pages take `?new=1` to do this.

Editing someone without leaving People - the third button @pappas81 asked for - came in 5.8.0 (**Edit**, above).

### A new company while editing someone *(5.8.0, the full form since 5.9.0)*

*([#398](https://github.com/edmozley/freeitsm/issues/398) and [#419](https://github.com/edmozley/freeitsm/issues/419), asked by @pappas81.)* In the person editor (People, Tickets → Users, Assets → Users) the **Company** list ends with **+ New company...** for a system administrator. It opens **the same company form as System → Companies**, over the person editor - name, ticket code, outside reference, tax ID and the company's custom fields - so a company made while filing a person is complete, with no second trip to System → Companies. Saved, it is chosen for the person, and the cost centres, locations and custom fields that depend on the company are filled in again. Nobody else sees the choice: making a company is an administrator's job.

Two things the form does for a company made this way:

- **It uses the person's email.** For `jane@acme-engineering.co.uk` it suggests the name *Acme Engineering* and ticks **Also route acme-engineering.co.uk to this company**, so future mail from that domain is filed to the new company - the same tick Tickets → Triage offers. For a public provider (Gmail, Outlook ...) it never routes the domain: it offers **Always file mail from jane@gmail.com here** instead, and suggests no name.
- **It warns before you make a duplicate.** As you type, it lists companies with the same tax ID (written any way - `EL 123 456 789` matches `123456789`), the same outside reference, a very similar name (*Acme Engineering Ltd* matches *ACME Engineering*), or that already receive that domain's mail - with **Use** to choose that company instead.

**People → Companies** has **New** and each company's page has **Edit**, both opening the same form in place.

### Suppliers are shown here, not moved here

A supplier's contacts stay in **Contracts → Contacts**. They are not users: they cannot sign in to the portal, they are not offered when picking who raised a ticket, and directory sync never touches them. People gives them a page and puts them in ⌘K — nothing about them changes. Why it was done this way is on the [roadmap page](People-Customers-and-Suppliers-Roadmap).

## Help in the app

**People → Help** is the guide in the same layout as every other module's: a contents rail, then nine sections - what People is for, finding someone, a person's page (each section explained), companies, suppliers and their contacts, getting there, why a section is missing, changing someone, and who can open People.

## Who can open People

People is a module like any other in **System → Analysts → Module access**. Analysts with access to every module have it straight away; anyone restricted to chosen modules needs it ticked.

---

**See also:** [Contracts with customers](Customer-Contracts) · [People, customers and suppliers — roadmap](People-Customers-and-Suppliers-Roadmap) · [People — Developer Guide](People-Developer-Guide)
