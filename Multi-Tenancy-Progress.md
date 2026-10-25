# Multi-tenancy: progress tracker

> Part of the [Multi-tenancy](Multi-Tenancy) section. **Planned / in active development.**
> Tracks the build against the plan. **Last updated: 2026-09-23.**

**Legend:** ✅ done &nbsp;·&nbsp; 🚧 in progress / next &nbsp;·&nbsp; ⬜ not started

**Where things stand:** the **tickets module is now solid for real multi-company use.** The foundation is complete; tickets scope by company; **per-company email routing** works end-to-end (pinned/shared mailboxes, sender-domain *and* individual-address routing, a triage safety net, and diagnostics); the first **per-company settings** are live (ticket types & origins); the whole ticket layer is **fully isolated** (every ticket read/write is access-checked — see [Data isolation & the audit](Multi-Tenancy-Isolation)); and you can now **control which companies each analyst may access**. What's left is rolling per-company scoping through the *other* modules, plus per-company departments/SLAs and the self-service portal.

---

## Phase 0 — Foundation ✅ *complete*

The invisible plumbing. None of this changes anything on a single-company install.

- ✅ `tenants` table + a silent **Default** company that owns all existing data
- ✅ `tenant_domains` table (for future email-domain routing)
- ✅ Analyst → company access model (which staff can see which companies, + an "all companies" flag) — **now with an admin UI** to grant/deny it per analyst (System → Analysts; see [Staff access](Multi-Tenancy-Staff-Access))
- ✅ **Team → company access** — a team can grant its members access to specific companies (or all), *additive* to each analyst's own access, set on System → Teams → Manage companies. Enforced through the same `getAccessibleTenantIds()` choke-point; defaults to granting nothing so upgrades never widen access. System → Analysts shows *effective* (direct + team-inherited) access. New table `team_tenant_access` + `teams.can_access_all_tenants`.
- ✅ `tenant_id` on tickets (every existing ticket assigned to the Default company)
- ✅ Shared tenancy helper — the single choke-point all tenant logic routes through
- ✅ Active-company session context
- ✅ **Company switcher** in the header (appears only once a 2nd company exists)
- ✅ **System → Companies** admin page (list / create / rename companies)

## Phase 1 — Tickets ✅ *core complete*

Making the tickets module company-aware.

- ✅ Ticket **list** scopes to the active company
- ✅ New tickets are stamped with the active company
- ✅ **Folder count badges** (departments / statuses / analysts / unassigned) scope to the active company
- ✅ **Full ticket-layer isolation (Phase 1.5)** — every ticket endpoint (detail, thread, attachments, notes, time, audit, CMDB, SLA, CSAT, and every action) is now access-checked, verified by a [three-sweep audit](Multi-Tenancy-Isolation). The tickets module is safe for real multi-company use.

## Phase 2 — Per-company mailboxes & email routing ✅ *core complete*

So an MSP can receive each client's email and have it land under the right company.

- ✅ Link mailboxes to companies (**pinned** = one mailbox per company, **shared intake** = one inbox sorted by sender) — set in Tickets → Settings → Mailboxes
- ✅ Register each company's email domains — managed in System → Companies
- ✅ Route incoming email to the right company by sender domain (covers both Microsoft & Gmail import)
- ✅ **Specific senders** — map an individual address to a company (e.g. `jane@gmail.com` → Acme), matched before the domain, so personal/webmail senders route correctly
- ✅ **Triage queue** for unmatched / unknown senders — reached from the company switcher, with one-click filing and "route this domain" *or* "always file this sender" (each sweeps the other queued mail and auto-routes future mail)
- ✅ Public-email (Gmail/Outlook/…) domains are never auto-mapped (different clients share them); the built-in list is **customisable** (add-only — extend it, can't un-protect a built-in)
- ✅ **"How email reaches this company"** — a read-only routing summary on each company's editor
- ✅ **Email routing test** — a dry-run diagnostic: type a sender + mailbox, see where it would land and why
- ⬜ A per-company **reply-identity override** (replies already go out from the mailbox the ticket arrived on; this is the only outbound piece left) *(next up)*

**Routing rule (first match wins):** reply to an existing ticket → inherits its company; otherwise a **pinned** mailbox → its company (sender ignored); otherwise a **shared** mailbox → matched by the exact **sender address**, then the **sender domain** → that company, or **triage** if nothing matches. On a single-company install this is invisible — everything lands under the one Default company exactly as before.

## Phase 3+ — Roll scoping through the other modules 🚧 *started*

- 🚧 Per-module **Settings**: global default + per-company override (the [add + hide](Multi-Tenancy-Settings) model). **Built: ticket types, ticket origins.** Next: categories, departments (with extra wiring), SLAs. Statuses/priorities/teams/mailboxes stay global on purpose — see [Settings rationale](Multi-Tenancy-Settings#why-some-settings-stay-global).
- ✅ **Change Management** — company-scoped like tickets/problems (list + calendar scope to the active company; new changes stamped with it; every by-id read/write, UI **and** REST API, isolated by company; a change in one company is a 404 to another). `changes.tenant_id`, NULL = Default; invisible at N=1.
- ✅ **Asset Management** — assets belong to a company (`assets.tenant_id`); the **list and dashboard** scope to it, agent **ingest** files machines by their API key's company (`apikeys.tenant_id`, so two clients can each have a `LAPTOP-01`), and every by-id read/write (incl. an asset's disks/software/history child reads), UI **and** REST API, is isolated. **Asset types, statuses** are per-company add/hide lists, and **locations** are a per-company tree (a client's sites are its own), except those marked **shared** (2.6.0), which every company sees - see [Shared asset locations](Shared-Asset-Locations). Assets can be **moved between companies** (2.6.0) - see [Moving an asset between companies](Moving-an-Asset-Between-Companies). **Suppliers** stay a shared registry (used by Contracts/RFP too — changeable later). *Deferred:* routing vCenter/Intune-synced machines to their company (they land in Default for now). See the [Developer Guide](Multi-Tenancy-Developer-Guide) — assets is its worked example.
- ✅ **Knowledge** — articles have a company *and* an audience (internal / customer / public), so a web chat widget can only ever be answered from its own company's articles plus shared ones, and only from articles deliberately marked public. Note this module intentionally breaks the usual `NULL` rule — blank means **shared with everyone**, not "the Default company's" — because an MSP's generic how-to legitimately serves every client.
- ✅ **Messaging & web chat — write isolation.** Channels and widgets are **connection** rows rather than scoped data: `NULL` means *shared intake* (one WhatsApp number serving every company, sorted by sender), not "Default's". The list stays install-wide, matching how mailbox connections have always behaved, but **writes are now gated** — an analyst can only pin a channel to a company they can reach, and only edit or delete one that's already theirs. Shared-intake channels remain administerable by anyone managing messaging, since they belong to no single company. Invisible at N=1.
- ✅ **CMDB** — a configuration item belongs to exactly one company (`cmdb_objects.tenant_id`, NULL = Default). The browse list, search and every picker scope to the active company; opening, editing or deleting a CI outside it is a not-found. **There are no shared CIs**, so a CI's parent, its relationships and its object_ref properties must all stay within one company — and that invariant binds **all-access** staff too, since scope checks alone would let someone who can reach both companies wire two clients' estates together. Ticket↔CI links check both ends and the CI's linked-tickets panel is ticket-scoped. **Classes, class properties, relationship types and icons stay install-wide** — they describe how the CMDB is *modelled*, not whose kit it is, so they're config rather than data. Network Mapper's CMDB reads and its node-write path are gated the same way. Invisible at N=1.
- ✅ **Tasks** — a task belongs to a company (`tasks.tenant_id`, NULL = Default, the usual scoped-data rule). Created **from a ticket it inherits that ticket's company**, created standalone it takes the analyst's active company, and a **subtask always follows its parent**. The board, its **sidebar status counts**, the detail view, comments, subtask toggling and drag reordering are all scoped, UI **and** REST API. Enforcement sits at the two choke points every by-id path already used — `TasksService::loadTaskRow()` and `apiLoadTask()` — rather than endpoint by endpoint, so the next by-id operation is scoped by default; the three endpoints deliberately off the service (`get`, `toggle_subtask`, `reorder`) carry `analystCanAccessTask()`. **Task statuses, priorities and tags stay install-wide** for now. Groundwork for [#83](https://github.com/edmozley/freeitsm/discussions/83). Invisible at N=1.
  - ✅ **Moving a task between companies** (2.5.0) — right-click a task on the board, table or timeline → **Move to company**. Built to the shape the CMDB deferral note below prescribes: the task **and its descendants** move as a unit in one transaction, a move is **refused** if it would leave a link straddling companies, and every task that moved gets its own audit row so opening a subtask later explains why its company changed. A subtask cannot be moved alone (the menu hides it; the service refuses it), because it has always inherited its parent's company. The target company is validated against **`ctx->companyScope`**, not just the analyst's own access — they agree for a session but not for an API key issued for one company, and checking only the latter would have let such a key move work into a company it was deliberately not given. A link to a **contract** blocks a move like any other since 3.5.0, when contracts gained a company — the check reads `contracts.tenant_id` at runtime, so it started applying by itself.
- ✅ **Contracts** (3.5.0) — every contract belongs to a company (`contracts.tenant_id`, NULL = Default); visibility is the owning company everywhere (`includes/contract_party.php`), the list follows the switcher, numbers are unique per company, and a contract's assets, projects and domains must be in its company. Customer contracts were filed under their customer's company on upgrade, so nobody's view changed. Who a contract is *with* stays separate. **RFPs** too (`rfps.tenant_id`): everything below an RFP follows it, one gate on every endpoint (`includes/rfp_scope.php`, guarded by `tests/rfp-companies.php`). See [Customer contracts — Developer Guide](Customer-Contracts-Developer-Guide) and [Contracts → RFP Builder](Contracts#rfp-builder-rfp-builder).
- ✅ **Workflow** (4.1.0, [#209](https://github.com/edmozley/freeitsm/issues/209)) — a workflow is **shared** (`workflows.tenant_id` NULL, runs for every company — every existing workflow) or **one company's own**: it runs only for that company's events and its actions may only touch that company's records, enforced in the engine rather than by a condition. Shared workflows are written only by someone who can see every company; the run log is filed under the event's company (`workflow_executions.tenant_id`) and shown only to those who can see it. UI and REST API, plus the Watchtower card. The Knowledge convention, so NULL is *shared*, not Default's. See [Workflow engine → Companies](Workflow-Engine-Developer-Guide#companies). Invisible at N=1.
- ✅ **Project people** (4.1.0, [#210](https://github.com/edmozley/freeitsm/issues/210)) — a project's analysts, teams and project manager must be able to see its company, as a Person from People always had to belong to it. Membership never let anyone past the company (every project read checks it first); now the pickers and the server agree. Members from before stay listed and flagged. See [Projects → People and roles](Projects#people-and-roles).
- ⬜ Calendar, Forms, Network Mapper (diagrams themselves)

> **Deferred in CMDB — moving a CI between companies.** There's no "move to company" action, unlike tickets and changes. It's deliberately out of v1: a CI isn't a standalone row, it sits in a tree with relationships and object_ref properties hanging off it, so moving one has to decide what happens to its parent, its children and every link — leave them and you've created exactly the cross-company links the invariant forbids; drag them along and one click silently re-homes a whole subtree. The sane shape when it's built: move the CI **and its descendants** as a unit, refuse (with a clear list) if any relationship or object_ref would end up straddling companies, and audit it. Until then, a wrongly-filed CI is deleted and recreated.

> **Closed in 3.10.0 - the projection endpoint.** `api/tasks/projected.php` drew *future* occurrences of fixed-schedule repeats with **no company filter**, and the repeat's own save and preview endpoints did not check company either. `TaskRecurrence::project()` now applies `activeTenantReadFilter()` for the analyst, and both endpoints call `analystCanAccessTask()`. It was the documented [perimeter case](Multi-Tenancy-Isolation): UI-only direct queries that never went through `TasksService`. See [Repeating tasks ignored company scope](Repeating-Tasks-Ignored-Company-Scope).

> **Network Mapper boundary.** CMDB objects are company-scoped but network **diagrams** are not yet, so `api/network-mapper/get_diagram.php` deliberately does *not* filter its nodes — doing so would make CIs silently vanish from existing diagrams. Both routes onto a canvas (the CI search and "add related objects") *are* scoped, so no new diagram can pick up a foreign CI; the residual is historical data only. Giving diagrams their own company is the first job of Network Mapper's own slice.

> **Still open in messaging:** `tenant_channel_senders` — the per-sender routing map that makes a *shared-intake* channel work — has no management UI, so rows must be inserted by hand and shared-intake routing isn't practically usable yet. Web chat also reads its channel's company directly instead of going through `resolveTicketTenantForChannel()`, so it skips the single-company default and the sender fallback; the two inbound paths should be reconciled.

## Self-service portal 🚧 *SSO built; ticket isolation still pending*

- ⬜ Global requester identity — one login, tickets across companies, each badged
- ⬜ Portal scoping + the "only your own tickets" guardrails
- ✅ **Per-company SSO** — requesters sign in via their **own company's** identity provider, routed by email domain (0 / 1 / 2+ IdPs → local / straight-through / picker); single-company and MSP both supported, invisible at N=1. Uses each provider's own credentials today; the credential-free "MSP multi-tenant app + consent" model is designed but not built. See [Single Sign-On](Single-Sign-On).

---

## Cross-cutting / housekeeping

- ✅ README — an "in development" multi-tenancy section is now in the project README
- ✅ **Admin visibility tools** — System → **Topology** (a company-rooted tree of mailboxes, domains, providers, analysts, ticket/requester counts across every company) and System → **Orphaned tickets** (find + rehome tickets stuck in a deleted department, which are hidden from every team queue). See [System](System).
- ⬜ **Isolation beyond the tickets module** — other modules that read tickets (self-service portal, CMDB→tickets, Tasks↔tickets, Watchtower, the SLA cron, templated/CSAT email) are **not yet company-scoped** (the workflow engine is, since 4.1.0); only matters at N>1, fix as each module gets its Phase-3 scoping. See [Data isolation](Multi-Tenancy-Isolation).
- ⬜ Companies: delete / archive management (today you can only deactivate)
- ⬜ Automated isolation tests (guarding against one company seeing another's data)
- ⬜ Tidy-up: remove the `api/tickets/debug_get_attachment.php` diagnostic (discloses server paths)

---

*This page is maintained by hand as work lands — see the [GitHub roadmap issue (#24)](https://github.com/edmozley/freeitsm/issues/24) for live discussion.*
