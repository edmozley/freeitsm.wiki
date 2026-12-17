# CMDB

**Folder**: `cmdb/`
**Colour**: Magenta gradient

**Configuration Management Database** — model your IT estate as a graph of typed objects (servers, databases, applications, etc.) with a strict containment hierarchy and a separate user-defined relationships layer.

The original design rationale and roadmap lives at [`docs/cmdb.md`](https://github.com/edmozley/freeitsm/blob/main/docs/cmdb.md) in the main repo — read it for *why* the module is shaped this way, but note it is a pre-build design doc and this page is what the module actually does.

**Setting one up?** See also [Designing your CMDB](Designing-your-CMDB) - what to put in it, how to shape classes and properties, and a starter set to copy - and the [Starter classes](#starter-classes) button and [CMDB assistant](#the-cmdb-assistant) (5.3.0), which build it for you.

Developer guides: [CMDB foundations](CMDB-Developer-Guide) (the data model and the rules you cannot break) · [Impact analysis](CMDB-Impact-Analysis-Developer-Guide) (how the blast radius is computed) · [Data quality](CMDB-Data-Quality-Developer-Guide) (the audit checks) · [CMDB assistant](CMDB-Assistant-Developer-Guide).

## Browse Page (`cmdb/`)

Class sidebar with each class's object count → table of objects in the selected class showing name, parent, child count, last updated. The class name, a search box, **Filter**, **Columns** and **New** sit in the action row under the module header ([UI style guide](UI-Style-Guide)); New waits until a class is picked. It creates an object inline and opens it for editing — for classes with required properties, the modal also collects those up front.

### Search, filters and columns

**Search** matches the object's name *and* any text or drop-down property value of the class - typing `Production` finds every server whose Environment is Production.

**Filter** (in the action row, once the class has properties) adds a filter row: pick a property, a condition and a value. The conditions fit the property's type:

| Property type | Conditions |
|---------------|-----------|
| Text | contains |
| Number | equals, is at least, is at most |
| Date | is on or before, is on or after |
| Yes/No | is Yes / is No |
| Drop-down | is one of its options |
| Object reference | is a picked object of the target class |
| Person, analyst, team, location, company, supplier, contract | is a picked record |
| Any | is set, is empty |

Several filters combine - an object must match **all** of them ("Class Server, Owner is Sarah, Warranty end is on or before 01/01/2027"). Each shows as a chip with an × to remove it; **Clear** removes them all. "Is No" means a stored No - an object that has never had the value set is found by **is empty**.

**Columns** adds up to three property values to the table, with drop-down colours, and people, locations and linked objects shown by name (under the same company rules as the object page).

**The address bar keeps it all** - class, search, filters and columns - so a filtered list can be bookmarked or sent as a link, and survives a reload. If a filter's property has since been deleted, the list opens without it and says so.

Filters work within the company you are working in, like the rest of the list. A person or location filter offers the records of that company.

## Object Detail Page (`cmdb/object.php?id=X`)

The page leads with what the item *is and matters to*, not with its fields.

### Header

The **class icon** (from the icon assigned to the class), the name — click to edit, saves on Enter or blur — and a row of chips: the class, the item's **signal value**, whether it is **in service or only planned** (click to flip), its **parent** (click to change or detach), and a warning if nothing has touched it in over six months.

**The header is coloured by the item's own data.** A rail down the left takes its colour from a dropdown that says how much the thing matters — a field named for criticality or severity wins, otherwise any coloured dropdown, otherwise a value like *Critical* / *High* / *Low*. A critical production server and a decommissioned wall switch no longer render identically. Nothing to configure; it reads what you already recorded.

The two actions on the header are **Generate summary** and **Open as diagram**. Delete lives at the foot of the page.

### The four numbers

Directly under the header, and clickable to jump to the relevant panel:

| Number | Means |
|--------|-------|
| **things break if this fails** | the size of the blast radius |
| **open tickets** | tickets currently referencing this item |
| **connections** | everything attached, of every kind |
| **days since anyone touched it** | turns amber past six months, matching the [data-quality](#data-quality-cmdbauditphp) staleness rule |

### Details
Every property with a value, as cards. **Empty fields collapse behind a single line** — *"2 fields are empty — show them"* — instead of a row each saying *(not set)*, with a completeness meter in the header. **Type-aware inline editors**:

| Type | Editor |
|------|--------|
| `text` | Single-line input |
| `number` | Numeric input |
| `date` | Date picker |
| `boolean` | Yes-No select |
| `dropdown` | Coloured pill dropdown (colours come from the property's option definitions) |
| `object_ref` | Autocomplete picker scoped to the property's target class — renders the value as a clickable pink pill that navigates to the referenced object |
| Person, Analyst, Team, Location, Company, Supplier, Contract | Autocomplete over the real records (see [below](#properties-that-point-at-real-records)) — shows the record's current name, a link where it has a page |

Click any value to edit in place. Saves on Enter / blur. Escape cancels. Required-field validation server-side.

**Web addresses in a text property are links** (PR #522, by @Dr4inder). Put a documentation page, a vendor portal or a runbook address in a text property - *Documentation URL: https://docs.example.com/wiki/Server_01* - and the address shows as a link that opens in a new tab. Only addresses starting `http://` or `https://` become links; anything else stays plain text. A full stop or comma that ends a sentence is not part of the link, and nor is a closing bracket the address did not open, so *(see https://help.example/x).* links just the address. The text around the address stays as you typed it.

Because a click on the link now opens it, a value with a link in it gets a small **pencil** beside it: click the pencil to edit the value, with the address exactly as you typed it. A click anywhere else on the field edits it too. A text value with no address in it works as before - click it to edit. The links show on the item's own page only; the list on the Browse page shows the text as it is.

The class in the **breadcrumb** at the top of the page (*Browse › Servers › web-01*) opens the Browse page on that class (PR #532, by @Dr4inder). Before, it opened the Browse page with no class picked.

A ⚙ cog appears on each card on hover, opening a **floating draggable modal** to edit the property's *definition* — label, key, type, dropdown options and colours, required, *this is a dependency* — without leaving the page. It edits the **class**, so the change applies to every object of that class.

### Connections

**One panel for everything attached to this item**, replacing what used to be four: what points at it on the left, the item itself in the middle with its parent above and its descendants below, and what it points at on the right. Every entry carries its class icon and a short sentence naming both ends with the relationship's verb, so a row reads *"VM-A runs on HOST-A"* - on the VM's page and on the host's page alike. *(Before [PR #297](CMDB-Relationship-Wording-PR-Review) it read "hosts this" / "this runs on", which put the incoming side backwards and could not be translated.)*

It opens with a count of each **kind**, and **every figure is shown including the zeros** — *"none"* and *"we didn't look"* are different answers, and only one of them is reassuring:

| Kind | How one is created |
|------|--------------------|
| **descendants** | from the *child's* page, by naming this item as its parent |
| **relationships** | **+ Add**, right there on the count |
| **property links** | by filling in the field, in **Details** |
| **parent** | **+ Set** / **Change**, on the count |

The counts are by kind rather than by direction precisely because each kind is created a different way — a single *"add"* button over a merged panel would imply it could make all four when it can only ever make one. Direction is still legible from the column headings and the verb on every row.

Descendants are counted **all the way down**, not just direct children, and anything deeper than one level says so.

**Removing a relationship** is the × on the row, with a confirmation. There is deliberately no × on a property link or a descendant: those are unlinked by clearing the field, or by re-parenting the child.

### Adding a relationship — in either direction

The modal asks **which way round** before anything else: *this object does it*, or *the other one does it*. A preview spells out the exact sentence that will be stored, and how it reads from the far end:

> **SolarWinds Monitoring** monitors **SQLSVR01**
> Read from the other end: **SQLSVR01** is monitored by **SolarWinds Monitoring**

Without this, a verb could only ever be recorded pointing away from the item you were looking at, so *"something monitors this server"* meant navigating to that something first.

### Deleting

At the foot of the page, in its own bordered area rather than the header. The confirmation counts the **whole subtree**, not just direct children, because the delete cascades all the way down.

## History *(after 5.19.0, [#508](https://github.com/edmozley/freeitsm/issues/508))*

The **History** card near the bottom of an object lists every change, newest first:

- **What**: the name, the parent, *Planned*, every property (the old value and the new), and every relationship added or removed - which shows on **both** objects, each read its own way (*depends on HV02* on one, *is depended on by SQL01* on the other).
- **Who and from where**: the person, the API key, the workflow or the discovery source, and whether it came from **FreeITSM**, the **REST API**, **discovery** (Hyper-V), the **CMDB assistant** or a **workflow** - so a value discovery overwrote can be told apart from one somebody typed.
- An object since deleted reads *(removed)*; one in a company you cannot see reads *(not visible to you)*.
- **A deleted object keeps its history**, with one last line naming its class and how many objects beneath it went with it. There is no page for a deleted object; the REST API returns its history (`GET /cmdb/objects/{id}/history`).

It starts from the upgrade - changes made before it were never recorded. Needs Database Verification.

![The History card: a rename, a relationship added by discovery, a property changed through the REST API, created](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/508-history.png)

How it works and why: [CMDB history - Developer Guide](CMDB-History-Developer-Guide).

## Retiring an object *(after 5.19.0, [#510](https://github.com/edmozley/freeitsm/issues/510))*

When something leaves service - a server decommissioned, a subscription cancelled, a switch replaced - **Retire** it (at the bottom of the object) rather than deleting it:

- **Everything is kept**: its properties, relationships, the tickets that mention it, and its history.
- **It leaves**: the list, the pickers (parent, object references, relationship targets), the class counts, **If this failed** - nothing is reached *through* a retired object either - and data quality's *not touched in a while* check.
- **Everything beneath it is retired too**: in this CMDB a child cannot outlive its parent.
- A retired object shows a **Retired** chip and a band saying since when, with **Restore** to bring it (and what is beneath it) back. Tick **Show retired** on the list to see retired objects, each with a *Retired* pill.
- **Delete** is for objects made by mistake. When an object has tickets or a history, the delete dialog says Retire keeps them.
- Every retire and restore is in the object's **History**. *Planned* is unchanged - planned, in service and retired are the three states.
- REST: `retired` / `retired_at` on every object, `PATCH {"retired": true}` to retire (or `false` to restore), and `GET /cmdb/objects?include_retired=1` to list them.

![A retired object: History shows Retired, and the band offers Restore; Delete below](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/510-retired.png)

How it works: [CMDB history - Developer Guide §10](CMDB-History-Developer-Guide#10--retiring-a-ci-510).

## Changes *(after 5.19.0, [#509](https://github.com/edmozley/freeitsm/issues/509))*

The **Changes** card on an object lists the changes it is linked to - open ones first, each with its number, status and work window. Links are made on the change (**Configuration items**, below Linked tickets - see [Change Management](Change-Management#configuration-items-on-a-change-after-5190-509)), and the change then shows what else the object could affect and warns when another change works on it at the same time. The card shows to people who can open Change Management; with no changes linked it says where to link one.

![The Changes card on an object: two changes, each with its status and work window](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/509-ci-changes.png)

REST: `GET /cmdb/objects/{id}/changes` ([REST API - CMDB](REST-API-CMDB#-get-cmdbobjectsidchanges--linked-changes--changesread)).

## AI Summary

Pink-tinted card at the top of every detail page with a sparkle ✨ label. Click *Generate* (or *Regenerate*) to have Claude produce a 2-3 sentence prose synthesis covering class + hierarchy + owner + what depends on it.

Locked-down prompt — factual prose only, no speculation, no markdown, no bullets. Pulls the full context (properties with resolved object_ref names, parent, children, both directions of relationships, impact references). Cached on the row in `ai_summary` + `ai_summary_generated_at` so no AI call per page view.

## "If this failed" — the blast radius

The panel opens with a headline (*"4 other things would be affected, up to 2 steps away."*) and then draws the failure as a **chain running left to right**: this object, then everything one step away, then everything two steps away. A server takes out the databases it contains, which take out the applications that depend on them, which take out the service your customers notice — and you read it in that order rather than reconstructing it from a list.

Every entry says how it was reached — *"contained by SQLSVR01"*, *"depends on FREEITSM"*, *"Host Server points at SQLSVR01"* — so a surprising entry can be traced rather than doubted.

**Only edges you have said carry impact are followed.** Otherwise the panel would report that a server failing affects the building it sits in. Three kinds of link feed it:

| Link | Carries impact when |
|------|---------------------|
| **Containment** (parent → children) | Always — a child cannot outlive its parent here (the same rule that makes delete cascade) |
| **Relationships** | The *type* is set to spread impact — see [Relationship Types](#relationship-types) below |
| **Object-reference properties** | The property is ticked as *"This is a dependency"* — for a Database whose **Host Server** points at a Server |

Out of the box only the **depends on** relationship type carries impact (*"A depends on B"*: B fails, so A is affected); *connects to* and *managed by* do not, and every Object Reference property starts with **This is a dependency** off. If nothing is configured yet the panel says so explicitly rather than showing an empty list — *"nothing depends on this"* and *"nothing is set up to spread impact"* look identical otherwise, and they mean very different things.

Very large estates are capped, and when the cap bites the panel says the list is partial rather than presenting it as the whole answer. On a multi-company install the trace never leaves the company that owns the object.

### Clusters, failover and the four grades (#199)

A failure that reaches a VM in a two-node cluster does not always take it down: if it is a **highly available role**, the cluster will try to restart it on the other node. Mark two of your relationship types so the panel can say so - **CMDB → Settings → Relationship types → Redundancy**:

| Redundancy | Use it for | What it does |
|---|---|---|
| **Redundant membership** | "is a member of" (a node to its cluster) | Losing some members gives the group **Redundancy reduced**; losing all of them, **Affected** |
| **Placement with failover** | "runs on", **only for highly available roles** | When the host fails, the role **May be interrupted** while its cluster has another member, and is **Affected** when it has none |
| **Redundant supply** *(after 6.8.0, [#523](https://github.com/edmozley/freeitsm/issues/523))* | "is powered by", "uplinks to", a service on two servers - a consumer's alternative supplies | Losing **some** of its supplies gives the consumer **Redundancy reduced**; losing **all** of them, **Affected** - which then travels on through its other dependencies |
| None | everything else | An ordinary dependency: **Affected** |

A VM that merely runs on a cluster node and is not a clustered role is an ordinary dependency - give it an ordinary "runs on" type, so it shows as **Affected**.

With either marked, every item in the panel carries a grade:

| Grade | Means |
|---|---|
| **Affected** | Nothing in the model suggests it survives |
| **May be interrupted** | It may stop; the model shows another node it may restart on, and says nothing about whether that will work |
| **Redundancy reduced** | One or more members of a redundant group are lost. **Not a statement that it keeps working** |
| **Unknown** | The model does not have the facts to say |

**How paths combine:** an item takes the grade of what it depends on, and the **most severe** grade among its paths wins. A possible failover on one path never softens a hard dependency on another: an application that needs both a highly available VM and an ordinary one is **Affected**. **Unknown is never hidden:** an item graded by one path still says *"Also unknown, by way of …"* for another.

Under the chain, **What this analysis does not know** is always listed when grades are used - quorum and the witness, shared storage, capacity, placement rules - and which members were **assumed available** because nothing records their state. **CMDB → Settings → Impact** decides what such a member counts as: *assume available, and say so* (the default) or the stricter *treat as unknown*. The headline tile then counts only what is **affected**.

### Redundant supplies and "If these failed" *(after 6.8.0, [#523](https://github.com/edmozley/freeitsm/issues/523))*

**A server with two power feeds keeps running when one UPS fails.** Mark your *is powered by* (or *uplinks to*, or *is served by*) type as **Redundant supply** and the panel says so: when UPS-A fails, SERVER-A shows **Redundancy reduced** - UPS-B remains - and a server fed only by UPS-A shows **Affected**. It is one generic kind, not power only: a directory service on two domain controllers, or DNS on two resolvers, works the same way.

- **Two PDUs on one UPS are not independent.** If both of a server's feeds come from PDUs that hang off the same UPS, that UPS failing takes both PDUs, so the server is **Affected**.
- **Other dependencies still count on their own.** A server's storage or switch makes it **Affected** whatever its power does.
- **What it does not know** now also lists **capacity and switching**: a remaining feed is no proof it can carry the whole load, or that the switch-over works.

**If these failed.** Beside *If this failed* on an item's page, **Add another** adds more items that fail at the same time - both UPSs, say. The panel becomes **If these failed**, lists them all under *Starts here* (each with a × to take it out), and works the result out for them **together**: both UPSs failing makes SERVER-A **Affected**, which two separate single failures could never show. The page address keeps the scenario (`?id=…&also=…`), so you can share or bookmark it. A **change**'s *could affect* ([Change Management](Change-Management)) now works out its linked items together in the same way, so a change that works on both UPSs in one window shows the server affected.

![If these failed: both UPSs, and the servers and VM they reach](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/523-if-these-failed.png)

How it was agreed: [CMDB redundant supply - Design](CMDB-Redundant-Supply-Design).

It is a what-if view: it never opens an incident or changes a status page. [Hyper-V discovery](Hyper-V-Discovery) (#199, 4.2.0) can draw these relationships for you; they work just as well on relationships drawn by hand, which is how every other source is modelled for now.

### Discovered CIs

A CI made or bound by [Hyper-V discovery](Hyper-V-Discovery#building-the-cmdb-from-it) has a **Discovered** card - source, state, host, cluster, highly available, last seen - read live and never copied into its properties. Discovery keeps its name and the relationships it made in step; everything else on the CI is yours.

### Open as diagram

**Open as diagram** builds a [Network Mapper](Network-Mapper) diagram from the blast radius: the failed object at the centre, one ring per step outwards, connectors drawn along the impact path — solid for relationships, dashed for containment and property links, labelled with the verb.

It opens zoomed to fit, and from there it is an ordinary diagram: drag it into whatever shape you want, annotate it, version it, export it to PNG or PDF, attach it to a change or an incident review. The panel answers the question; the diagram is what you send to somebody.

The button only appears if you have access to Network Mapper.

Pure graph traversal — no AI required for the data — but the AI summary uses the same info to write its prose.

**Everything attached to the object, impact-carrying or not, is in the [Connections](#connections) panel** below. Impact, the mini-graph, the hierarchy and the relationship lists used to be four separate panels asking one question in four ways; on a sparsely-connected item that produced four separate empty states and said the same fact up to four times.

## Properties that point at real records

**Since 5.3.0 · [#312](https://github.com/edmozley/freeitsm/issues/312) · Developer guide: [CMDB record references](CMDB-Record-References-Developer-Guide)**

An *Owner*, *Support team* or *Location* used to be an Object Reference to a "Person" or "Site" CI kept by hand beside the real person or site. A property can now point at the record FreeITSM already holds:

| Type | Points at | Which ones are offered |
|---|---|---|
| **Person** | a person in People | the CI's own company |
| **Analyst** | an analyst | any active analyst |
| **Team** | a team | any active team |
| **Location** | a location ([System → Locations](Locations)) | the CI's own company, and locations shared by every company - shown as a full path, *UK > London > Floor 2* |
| **Company** | a company | any company **you** can reach - e.g. a client's server *Maintained by* your own company |
| **Supplier** | a supplier | any active supplier |
| **Contract** | a contract | the CI's own company |

Pick them in **Settings → Classes → Properties** (the type list has a *Points at a record* group). On a CI the value shows the record's **current** name - rename the person and every CI says the new name - with a link to it where it has a page (people, companies, suppliers, contracts).

- **Retired records:** an inactive team, supplier, analyst, company or contract is no longer offered, but a CI that already names one keeps it and shows *(inactive)*.
- **Deleted records:** deleting a person, team, location or supplier that CIs point at is allowed, but the delete dialog first says which CIs point at it. Afterwards those CIs show *(removed)* and **Data quality** lists them under *References to removed records*.
- **Other companies:** someone who cannot reach the company a **Company** property names sees *(another company)*, never its name.
- **Analysts leaving:** a CI whose *Analyst* property names someone shows up in their [leaving checks](Analysts-Leaving), so the CI gets a new owner.
- **Changing the type** of a property that already has values is refused when the values would be read as something else (a Person property cannot become a Team property) - add a new property instead.
- **Suggest with AI** now suggests these types for owners, teams, sites and vendors, rather than creating a Person class.
- The [REST API](REST-API-CMDB) writes them as the record's id and returns `value_record` {id, type, name, state}.

## Data Quality (`cmdb/audit.php`)

A read-only health check, reached from **Data quality** in the module header. It reports how many objects it examined and what it found, one card per check.

**Every check is shown even when it finds nothing.** A clean check is information — and hiding it would leave you unable to tell a passing check from one that never ran.

| Check | What it means |
|-------|---------------|
| **Impact tracing is switched on** | If no relationship type or property carries a failure, every blast radius is empty however good the data is. This one makes the others moot, so it is listed first |
| **Broken object references** | A property pointing at an object that no longer exists. The only check rated as an error — it is dangling data, not an omission |
| **References to removed records** | A Person, Team, Location or other record property naming something that has since been deleted (5.3.0). A warning: the CI still says what it named, there is just nothing to follow - pick the current one |
| **Required fields left empty** | The class says the property is required but the object has no value. Usually means the property was made required *after* those objects were created |
| **Dependencies not filled in** | A property ticked *"This is a dependency"*, left blank — a hole where a blast-radius link should be |
| **Connected to nothing** | No parent, no children, no relationships, no references either way. Can never appear in anyone's blast radius, and nobody will reach it by navigating |
| **Not touched in a while** | Nothing has updated it in six months — how a CMDB quietly stops matching reality |

The checks are derived from declarations you have already made (a property marked required, a property ticked as a dependency, a relationship type set to carry impact). There is no rule builder and no new schema — the audit only reports where reality has drifted from what the install already says it wants.

**Nothing here changes your data**, and a finding is not automatically a mistake — plenty of things genuinely do stand alone. Long lists are capped, and the card says so rather than presenting a partial list as the whole answer. On a multi-company install you only ever see your current company's objects.

## Settings (`settings/`)

Three tabs:

### Classes
Define types of things (e.g. *Server*, *Database*, *Application*).

- Each class can have an **icon**, picked from the same set asset types use. The classes list shows it, the object pages show it, and every node of that class on a [network diagram](Network-Mapper) uses it unless the node picks its own - so a diagram drawn by hand does not need hundreds of icons changed one at a time
- Each class has its own auto-generated immutable `class_key` plus an editable display name (so renaming labels never breaks references)
- Click the property-count badge to manage that class's properties:
  - **Property fields**: label, immutable key, type (`text` / `number` / `date` / `boolean` / `dropdown` / `object_ref`, or a [record](#properties-that-point-at-real-records): Person, Analyst, Team, Location, Company, Supplier, Contract), target class for object references, required flag, dropdown options, display order
  - Property keys are immutable — renaming labels is safe
- **Dropdown options** use a row-based editor with per-option colours (click a swatch to set, × to clear); colours render as tinted pills on the object detail page

### Relationship Types
Define the verbs that link objects (e.g. *depends on* ↔ *is depended on by*). Three defaults seeded on first run: *depends on*, *connects to*, *managed by*.

**When something fails** says whether a failure travels along this kind of link, and which way. Under it a live example reads the two verbs as you type them - *A depends on B · B is depended on by A* - and the choices are **Nothing else is affected**, **B fails → A is affected** or **A fails → B is affected**. For *depends on*, pick *B fails → A is affected*: when the thing depended on fails, the thing that depends on it is affected. *(The A/B form came in with [PR #297](CMDB-Relationship-Wording-PR-Review); stored settings did not change.)*

### AI Integration
The shared [AI Providers](AI-Providers) panel (provider / model / key + Test connection) plus a custom-instructions textarea — pick any provider the shared panel offers (Anthropic, OpenAI, OpenRouter, or your own OpenAI-compatible endpoint such as Ollama). Kept as its own per-feature key (separate from Knowledge AI / Reply Cleanup / Forms / Workflows) for granular billing visibility.

## Starter classes

**Since 5.3.0 · [#313](https://github.com/edmozley/freeitsm/issues/313) · Background: [Designing your CMDB](Designing-your-CMDB#a-starter-set)**

New to the CMDB, or starting a fresh one? **Settings → Classes → Starter classes** offers nine common classes - *Service, Application, Server, Virtual machine, Database, Network device, Laptop / desktop, Mobile device* and *Subscription* - each with a handful of properties (owners and support teams point at the real people and teams), plus the *runs on* and *is part of* relationship types.

- **A preview comes first.** Every class, property and relationship type is listed as **New**, **Existing** or **Skipped** with the reason. Untick anything you do not want, then **Apply**.
- **Only what is missing is added.** A class you already have - even one named *Servers* - gets just the properties it lacks. Nothing already there is changed or removed, so it is safe to run on a CMDB that is already in use, and safe to run twice.
- **It is a starting point, not a standard.** Rename, remove or add to it freely afterwards.

## The CMDB assistant

**Since 5.3.0 · [#313](https://github.com/edmozley/freeitsm/issues/313) · Developer guide: [CMDB assistant](CMDB-Assistant-Developer-Guide)**

An AI configuration manager that gets to know the company, then suggests what to add to its CMDB. Open it with **Assistant** in the CMDB header; it slides in from the right on every CMDB page.

### What it asks

At most three questions at a time, in roughly this order: what the company does and its key services, what each service runs on, where things are hosted, what you want the CMDB to answer (the impact of a failure, ownership, renewals, audits), what to leave out, and who owns what. The panel shows where it has got to - **Getting to know the company**, then **Designing** once it knows the basics, then **Refining** once the CMDB is in use - and suggests a next step under the conversation.

### What it remembers - Noted, Undo and the Learned tab

- Each thing it notes from your answers shows under its reply as **Noted: ...** with **Undo**. It saves straight away - there is nothing to approve - and Undo takes it back (or puts back what it said before, if it corrected something). Something it already knew is not noted again.
- The **Learned** tab lists everything it knows about the company, grouped by topic (organisation, services, applications, hosting, what to track, what to leave out, ownership, conventions and so on). Edit a fact in place, delete one, or **forget everything about this company**.
- **Your conversation is private to you. What it learns is shared** by everyone who works on that company's CMDB, so a colleague's assistant already knows what yours was told.
- **Start again** clears your conversation and keeps what it learned. When you come back after a while it reminds you where you got to; a long conversation is summarised so it remembers the gist of earlier turns.
- The Learned tab works even with AI switched off: **Settings → Classes** links to it once it has learned something.

### Suggested classes

When it knows enough it puts a suggestion on a card in the conversation: classes, properties and relationship types to add. **Review** shows every line against your CMDB as it is now - **New**, **Existing**, or **Skipped** with the reason - untick what you do not want and click **Apply**.

It only ever **adds**: a class you already have gets just the properties it lacks, and nothing already there is changed or removed. If it thinks something should change, it says so in its reply and you make the change yourself. Relationship types need the permission to manage them; without it those lines are skipped. How the classes link (*Application runs on Server*) is kept on the Learned tab as conventions.

### Suggested configuration items

Once the classes exist it can offer to create the services, applications and servers you told it about - **never names it made up**. They are always created in **the company you are working in** (the company switcher at the top), and the Review dialog names it. Each shows its class, property values, parent and relationships; one already there with that name is skipped. **Apply** creates everything ticked, or nothing at all if any of it fails - so it is safe to try again.

People, teams, locations, companies, suppliers and contracts are never configuration items: they are records FreeITSM already keeps, and a configuration item points at the real one through a property of that type (a *Support person* property, a *Site* location property). The assistant looks those records up before suggesting values, and cannot create them - it tells you where they are added (for example **System → Locations** or **Assets → Settings → Locations**).

**Continue** - applying a suggestion does not start the assistant's next turn by itself, so right after an **Apply** the first suggestion under the conversation is **Continue**. Click it and the assistant carries on, for example proposing the configuration items it said it would once the classes existed.

### Setting it up

- The CMDB's AI provider must be set up under **CMDB → Settings → AI Integration** (any provider from [AI Providers](AI-Providers), including your own OpenAI-compatible server). Until it is, the **Assistant** button does not show. Your **custom instructions** there are passed to the assistant too.
- You need access to the CMDB and the permission to design classes (`cmdb.classes`). Creating the suggested configuration items needs CMDB access.
- After upgrading, run **System → Database Verification** once so its tables are created.

## AI Suggest Properties

Two-stage wizard in the Properties manager:

1. **Stage 1 — clarifying questions**: Claude is given the class name + description + existing properties and asks 3-5 short questions about the analyst's specific environment (e.g. for *Database*: *"What kind — SQL Server / Postgres / Mongo?"*, *"Do you track schemas separately?"*)
2. **Stage 2 — suggestions**: answers are sent back; Claude returns 6-12 property suggestions, each with label / immutable `property_key` / type / required-flag / one-line *why* rationale. Dropdown suggestions include generated option lists; object_ref suggestions include a target-class hint

**People, teams, sites and vendors are suggested as [record properties](#properties-that-point-at-real-records)** (5.3.0) - *Owner* as a Person, *Support team* as a Team - pointing at the real records. **Auto-creates missing target classes** only for genuine CI references - if Claude proposes *Host → Server* on a Database class but no Server class exists, the flow auto-creates the class with sensible defaults and points the property at it.

The analyst sees a checked-by-default list with the AI's reasoning visible inline, unticks anything unwanted, and clicks **Add Selected** — properties are bulk-created via the existing `save_class_property.php` endpoint.

## Tickets ↔ CMDB Linking

Tickets get an **Affected CMDB Objects** section in the reading pane — type to search across every CMDB object, click to link, X to unlink. Each linked object renders as a clickable info card showing class + parent context.

The CMDB object detail page reciprocally gets an **Activity** panel below Details: open tickets (live) and recent closed tickets (capped at 20, total count shown) — each rendered as a card with status pill in the lookup colour, priority, assignee, department, and last-updated/closed date. Clicking any ticket card deep-links via `tickets/?ticket_id=X`.

The AI summary prompt also pulls open + closed ticket counts so the synthesis can mention things like *"currently has 2 open tickets including a P1 backup failure"* — turning the CMDB into a live operational map rather than a static inventory.

## Linked assets (#201)

A configuration item can be linked to **one** asset - *the same piece of equipment*. The **Asset** card under Details shows the asset's details read live from it (CMDB → Settings → **Asset card** chooses which), with **Link**, **Replace**, **Unlink** and a link history. The link is never part of "If this failed". See [Linking an asset to its configuration item](Asset-CI-Link).

## Planned Objects (Future-State Architecture)

A nullable boolean `is_planned` flag on `cmdb_objects` lets you record **future-state architecture in the same CMDB as your real estate** without forking the data. Toggle it in the New Object modal and on the object detail page header.

- Planned objects render with a **dashed border + amber PLANNED pill** across every surface that shows the object — the browse table, the detail header, and search picker results
- When the object goes live, toggle the flag off — a single column flip, no migration
- The AI summary prompt is taught to surface planned status near the start of the synthesis and frame the sentence in future tense (*"will host…"*, *"is proposed to…"*) so the reader knows immediately the object isn't yet in service
- Designed hand-in-hand with the [Network Mapper](Network-Mapper), where planned nodes render in the same dashed-amber style — so a diagram can show as-is and to-be architecture side by side

## Multi-company

On an install with more than one company (see [Multi-tenancy](Multi-Tenancy)), a **configuration item belongs to exactly one company**. The browse list, the search box and every picker (parent, relationship target, linked-object property) show only the company you're currently working in, and opening, editing or deleting a CI from another company reports it as *not found* — the app never confirms it exists.

**There are no shared CIs.** A client's servers, services and applications are entirely their own; there is no equivalent of the "shared with everyone" knowledge article. That one decision drives the rest:

- a CI's **parent**, its **relationships** and any **object_ref property** must all point within the same company;
- that rule binds staff with access to **every** company too. A permission check alone wouldn't stop them — they can legitimately reach both sides — and a cross-company link is a side channel even when the other CI is unreadable, because you can still confirm it exists and bind your own records to it;
- linking a CI to a **ticket** checks both ends, and a CI's linked-tickets panel lists only same-company tickets.

**What stays shared:** classes, class properties, property options, relationship types and icons. They describe *how you model* your CMDB rather than whose equipment it is, so they remain install-wide admin config — the same call made for ticket statuses and priorities.

**Not yet possible: moving a CI between companies.** Tickets and changes have a *move to company* action; CMDB deliberately doesn't. A CI isn't a standalone row — it sits in a tree with relationships hanging off it, so a move must decide the fate of its parent, its children and every link, and either default is wrong (leave them and you create exactly the cross-company links the model forbids; take them and one click silently re-homes a whole subtree). For now a wrongly-filed CI is deleted and recreated. The shape this would take when built is sketched on the [progress tracker](Multi-Tenancy-Progress).

On a single-company install none of this is visible — every CI simply belongs to your one company.

## Data Model

8 tables, all prefixed `cmdb_`:

| Table | Purpose |
|-------|---------|
| `cmdb_icons` | Curated icon lookup |
| `cmdb_classes` | Class definitions |
| `cmdb_class_properties` | Property definitions per class |
| `cmdb_class_property_options` | Dropdown options (with optional colour) |
| `cmdb_objects` | Object instances (incl. `parent_id` for the containment hierarchy) |
| `cmdb_object_properties` | Property values per object |
| `cmdb_relationship_types` | Verb definitions (verb + inverse) |
| `cmdb_object_relationships` | Edges between objects |

Plus `ticket_cmdb_objects`, which carries the ticket ↔ CI links described above.

**Strict cascade-delete on `parent_id`** (per the design's *ontological dependency* parent semantics — if the parent goes, the children go too). **Cycle prevention** on parent assignment walks up to 100 hops.

## Asking AI about the CMDB

Through [Talk](Talk) or an AI assistant connected through MCP *(after 6.1.0)*:

- **"What is EXCH01 connected to?"**, **"What runs on the SAN?"** - `ci_summary`: one configuration item by name - class, company, parent, whether it is in service, planned or retired, every relationship one hop away worded from it ("runs on SAN01") with which way a failure travels, and the asset linked to it. A related item in a company you cannot see is counted, not named.
- **"What breaks if the SAN goes down?"** - `impact_of` (the War Room tool; not offered to a key limited to some companies).

The CMDB assistant reads classes and items through the same code as `ci_summary`.

The tools only read, and answer as the person asking: only what they could open on screen, in their companies. See [Talk](Talk) and [MCP server](MCP-Server); which tools Talk and Warbot may use is chosen on [System → AI tools](AI-Tools-Settings).

## Help

Interactive help guide at `cmdb/help.php` with sticky scroll-spy navigation and 14 sections covering when to use the module, the five core concepts, classes & properties, AI Suggest Properties, adding objects, parent & children, relationships, the synthesis layer (AI summary / Impact / Map), linking tickets, data quality, the settings tour, companies, and tips & conventions.

## Domains (3.0.0)

A CI's page has a **Domains** panel listing the domains it depends on, with each one's expiry and security grade - link and unlink them there, or from the domain's own Connections tab. It is shown only to analysts who can open Domains, and a CI can only be linked to a domain in the same company. See **[Domains → Connections](Domains#connections-300)**.
