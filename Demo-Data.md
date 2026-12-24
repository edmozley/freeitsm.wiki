# Demo Data

FreeITSM can seed itself with realistic sample data so you can evaluate it, test a feature, or take screenshots without hand-building a database first. It lives at **System → Demo Data** (administrators only).

> **Use it on an evaluation or fresh install, not a live one.** Importing a module **replaces** that module's data — it clears the relevant tables first (see [What "import" does](#what-import-does)). It is perfect for a demo or a throwaway Docker instance; it is not something to run against a system holding real tickets.

> **No browser? (6.9.0)** A hosting platform, Docker image or deploy script can import all of it - every module, the bonus packs and the virtualisation demo - with one command: `php scripts/demo_data_cli.php --all --apply`. See [Unattended install](Unattended-Install).

---

## Start with Core Data

Every other module builds on **Core Data**, so import it first. It seeds the people and structure the rest of the app hangs off:

- **4 analysts** (log in with any of them — password `demo1234`) and **15 end users** (portal requesters)
- **5 departments**, **5 ticket types**, **4 ticket origins**
- **2 teams** — *Service Desk* and *Escalation Team* — wired up as a **worked role-based-access example** (below)

Then import whichever module areas you want — Tickets, Assets, Knowledge, Changes, Calendar, CMDB, Contracts, and so on — from the cards below Core Data.

---

## The role-based access example

Since the demo is where people first meet FreeITSM's permissions, Core Data now seeds a **realistic RBAC setup** rather than a flat one — a pattern you can explore under **System → Analysts / Teams / Roles** and copy for your own organisation:

| | Service Desk | Escalation Team |
|---|---|---|
| **Members** | James Smith, Sarah Williams | Michael Jones, Laura Brown |
| **Module access** | a first-line subset — Watchtower, Tickets, Assets, Knowledge, Changes, Problems, Calendar, Morning checks, Service status, Wiki, Tasks, CMDB | **all modules** |
| **Role** | *Service Desk* — **no settings access** (use the modules, change no settings) | *Escalation Team* — **every settings capability** (full settings access across the app) |

Two principles the example is built to demonstrate:

- **No demo analyst is an administrator.** Administrators bypass all permissions; a realistic desk grants access deliberately instead.
- **Access comes from the team, not the person.** Each analyst has "all modules" turned **off** at their own level — what they can reach is granted by the team they're in. That's how a real install should be set up, because it scales: change the team, and everyone in it changes with it.

So an Escalation analyst can open and configure anything; a Service Desk analyst can work in the day-to-day modules but can't change their settings — exactly the split most service desks run.

---

## What "import" does

- It reads `database/demo-data/<module>.json` and writes the rows in one transaction — if anything fails, the whole import rolls back and nothing changes.
- It **removes the sample rows it created last time** (every row it writes is marked `is_demo`), so importing is repeatable: run it again and you get a clean copy, not duplicates. Your own rows are never touched.
- **Your administrator account is preserved.** The import matches it by username and leaves it untouched, so you never lock yourself out.
- Dates are **relative to today**, so a freshly imported ticket looks like it came in recently, not in 2019.

---

## Consumables: a stock room with a history

**Consumables** (5.8.0) gives you a working stock room to try **Assets → Consumables** on:

- **15 items** in five types - toner, mice, keyboards, headsets, chargers, cables, batteries, USB drives - with part numbers, unit costs, reorder points and, on the toner, custom fields (*Colour*, *Fits printer*, *Page yield*).
- **Four months of history**: four deliveries (three with a purchase order number, one bought on the company card with none), stock used every few days, a headset written off with a reason, and an issue booked to the wrong person and undone.
- **Two stock takes** that found things missing - including two black toners - so the **Differences** report has losses and their cash value to show.
- **Some items running low** and one out of stock, so the *Low stock* filter and the Watchtower count have something in them.

Import **Core**, **Tickets** and **Contracts** first if you can: then the stock is handed to the demo people, used on the demo tickets (it shows in each ticket's Links) and delivered by the demo supplier. Without them it still imports - the stock is simply used off the shelf.

Importing it again replaces the whole history with a fresh one, dated from today.

## Virtualisation: Hyper-V, Proxmox and VMware

A separate card at the bottom of the page, and the only one with a **Remove** button. It does not need Core Data. It gives you something to look at for [Hyper-V discovery](Hyper-V-Discovery) and [linking an asset to its configuration item](Asset-CI-Link) without a real estate:

- **Hyper-V** - a connection called *Demo Hyper-V estate*: cluster DEMO-CL01 with nodes DEMO-HV01 and DEMO-HV02, and a standalone host DEMO-HV03 with no usable hardware UUID (so it shows *Name only*). Three reports an hour apart give it a live migration (DEMO-WEB02), a VM no longer seen (DEMO-OLD01) and an identity change waiting for review (DEMO-BUILD01).
- **CMDB** - the estate mapped and synced: a CI for the cluster, each host, each VM and the file server role, with *is a member of* / *runs on* relationships. A hand-made CI called DEMO-DC01 is left as a same-name match for you to confirm. *Payroll (demo)* and *Intranet (demo)* depend on the VMs, so failing a host shows the [four grades](CMDB#clusters-failover-and-the-four-grades-199).
- **Assets** - two hosts and five VMs. Five are linked to their CIs; DEMO-APP01 and DEMO-NEW01 are not, so you can try **Create linked CI** (one offers the discovered CI of the same name, the other makes a new one). DEMO-WEB01 and DEMO-WEB01-OLD share a serial and are each linked to a different CI, so merging them from the review list asks which link ends.
- **Proxmox, Cloud Director, vCenter** - a three-node Proxmox cluster with VMs and containers, a Cloud Director organisation and five vCenter VMs, so **Assets -> Servers** shows every source side by side. The Proxmox and Cloud Director connections are switched off, so nothing tries to reach them.

**Remove** takes away exactly this set: everything in its demo CMDB classes (including any CI you made there while trying it), every CI bound to the demo connection, its assets and asset types, links, review cases, and the Proxmox, Cloud Director and vCenter rows. Relationship types and classes it reused from your own CMDB are left alone.

---

## Access: services, members and a waiting request *(after 6.5.1)*

**System -> Demo data -> Access** adds four access services: a finance share (with a deputy), an HR system, remote access, and design software with **no owner**, so it shows *Needs an owner*. Thirteen members, given by analysts, by owners and found in the directory; someone who moved team and lost access; a change that **failed**, to try **Retry** on; and a request to give access up, **waiting for its owner** on the portal's *Services I own*.

Every group is **By hand** - never Entra ID or Active Directory - so importing it can never add or remove anyone in a real directory. Import **Core** first.

## Problems, Purchase orders, Files and War Room *(after 6.9.0)*

From 7.0.0 every module has demo data. These four were added together:

- **Problems** - six problems from *New* to *Closed*: one being investigated, one with its root cause found (a failing switch module), a **known error** with a workaround, one resolved and one closed - each with notes and history, and linked to the incidents behind it.
- **Purchase orders** - ten purchase orders, received and issued, in every status - two of them **overdue** - with their history. They are numbered by your own format (**Purchase orders -> Settings -> Numbering**), so the numbers carry on from your counter.
- **Files** - four folders (*IT policies*, *Network diagrams*, *Suppliers*, *Projects / Office move 2027*) with nine real documents - policies, a network diagram, a VLAN plan, supplier contacts, a project plan - one of them with **two versions**. The administrator has full control, the Service Desk may download from three folders, and *Suppliers* is for the Escalation Team, so you can see a folder someone is not given.
- **War Room** - a major incident room about email delays, from the first call to resolved, with a pinned status update and reactions, and a room planning a network upgrade weekend. Team channels and direct messages are never seeded, so a demo can never clash with one a real person has opened.

## Major incidents *(24 Dec 2026)*

- **Major incidents** - three major incidents on the Tickets demo's own tickets: one **active now** (the server room's air conditioning has failed) with a manager, a communications lead and a technical lead, a meeting link and a running timeline; one **resolved** three days ago (email to customers delayed - the same story, people and times as the War Room demo's *Major incident: email delays* room); and one **stood down** (network timeouts that turned out to affect one floor). Open the server room ticket to see the red banner.

This is the one pack that **needs Tickets as well as Core**: a major incident always sits on a ticket. Without the Tickets demo the import stops and says so. It only ever uses the Tickets demo's own tickets - never a real ticket that happens to have the same subject.

### Which demo data needs which

Every pack needs **Core** (the demo analysts, teams and people). Some also link to another module's demo data **when it is there** - without it they still import, just without those links:

| Pack | Needs | Links to, when present |
|---|---|---|
| Problems | Core | Tickets (each problem's incidents) |
| Purchase orders | Core | Contracts (six POs are issued to its suppliers - without Contracts those six are left out, the other four import), Tickets and Assets (a PO linked to a ticket and a laptop) |
| Files, War Room | Core | - |
| Major incidents | Core **and Tickets** | - (the criteria and roles are the ones Database Verification sets up, found by name) |

**Import all** (and `php scripts/demo_data_cli.php --all --apply`) already imports everything in an order that satisfies this.

### Removing a pack, and refreshing one others depend on *(24 Dec 2026)*

Every pack except Core has a **Remove** button once it is imported. It removes only the sample records that pack created - never your own - and if another pack's demo data still depends on it, nothing is removed and you are told which pack to remove first.

That is how you refresh a pack others depend on. For example, to get the latest **Tickets** demo when other packs hang off it: remove the packs the message names, import **Tickets** again, then import them again.

When something that is *not* demo data points at the demo - time you logged on a demo ticket, a real ticket linked to a demo one - the message names the table and how many rows, so you can delete or move them. A demo ticket's own **history** is the exception: it goes with the ticket, as it does when any ticket is deleted for good.

## Tips

- On a throwaway **Docker** instance (`docker compose up`), import Core Data and you can log straight in as `admin` / `freeitsm`, or as a demo analyst with `demo1234`.
- If an import ever fails or seems to do nothing, the **[SSL / HTTPS](HTTPS-Certificates-and-CA-Bundles)**-style **Debug Tools** have a dedicated *Demo Core Data Import* diagnostic (**System → Debug tools → D001**) that traces exactly what happened.
- Building your own demo data, or adding it for a new module? See the **[Demo Data — Developer Guide](Demo-Data-Developer-Guide)**.
