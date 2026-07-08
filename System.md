# System

**Folder**: `system/`
**Colour**: Blue-grey `#546e7a`

System administration and configuration — analyst accounts, teams, encryption keys, module access control, demo data, and global settings.

## Analysts (`system/analysts/`)

Manage the analyst accounts that staff sign in with. Promoted out of Tickets → Settings because analysts are the app's users and work across every module, not just tickets. Each row supports:

- **Create / edit / deactivate** an analyst (username, full name, email, active flag)
- **Password reset**
- **Sign-in method** — assign a single sign-on provider (or leave as local password); this is how existing analysts are migrated to SSO (see [Single Sign-On](Single-Sign-On))
- **Team membership** — pick which teams the analyst belongs to
- **Per-company access** (multi-company installs only) — an *"Access all companies"* toggle, or tick specific companies; the control is hidden at N=1 (see [Staff access](Multi-Tenancy-Staff-Access))

The endpoints stay under `api/tickets/` — the move is UI-only, no data migration.

## Teams (`system/teams/`)

Manage the teams analysts belong to. Teams are a shared entity consumed by Tickets, Tasks, Contracts and the Workflow engine (assignment + access), so they live at the install level rather than inside one module's settings. Teams are **global** — no per-company scoping — so there's no company filter even on a multi-company install (see [Settings rationale](Multi-Tenancy-Settings#why-some-settings-stay-global)).

- **Create / edit / deactivate** a team, with live department + analyst counts
- **Manage departments** — pick which departments the team serves
- **Manage members** — pick which analysts belong to the team
- **Manage companies** (multi-company installs only) — grant the team access to specific companies, or toggle *Access all companies*

The department↔team and analyst↔team links are many-to-many and editable **from either side**: here on the team side, from the analyst side on Analysts (above), and from the department side on Tickets → Settings → Departments (departments are a ticket concept and stay there). Every side writes the same join tables (`department_teams` / `analyst_teams`).

**Team company access is additive** — an analyst can reach a company if their own access *or any team they belong to* grants it (see [Staff access](Multi-Tenancy-Staff-Access)). Team grants **default to nothing** (unlike the analyst all-access default), so existing teams never widen access on upgrade; access is enforced through the single `getAccessibleTenantIds()` choke-point in `includes/tenancy.php`, so it applies to every company-scoped surface at once. The team stays global — it isn't *owned* by a company, it just carries company grants (new table `team_tenant_access` + a `teams.can_access_all_tenants` flag).

## Encryption (`system/encryption/`)

Guided interface for managing the AES-256-GCM encryption key.

- **Status card** shows whether the key file is configured / missing / invalid, with a colour-coded indicator
- **One-click key generation** — writes a fresh 256-bit key directly to `C:\wamp64\encryption_keys\sdtickets.key`
- **Instructions** on key placement, backup importance, and what data is encrypted
- **No regenerate button** — preventing accidental key destruction is more important than convenience. Replacing the key after data is encrypted means losing access to all encrypted values, so the UI is deliberately one-way

See [Security](Security) for what's encrypted and how.

## Module Access (`system/modules/`)

Per-analyst module access control.

- **Toggle matrix**: analysts as rows, modules as columns
- **"All Access" toggle** per analyst — the default state, backward-compatible with installs that pre-date this feature
- **System module cannot be disabled** — always accessible to active analysts so admins can't accidentally lock themselves out
- **Auto-saves on toggle** with debounced API calls and toast notifications
- **Enforced on**: the homepage cards and the waffle-menu nav so a restricted analyst won't even see modules they're not permitted to use

## Demo Data (`system/demo-data/`)

One-click import of realistic sample data across all modules — perfect for evaluation and demos.

Populates:
- Tickets (sample queue with attached emails)
- Assets (devices with disks, network, software, GPU, TPM)
- Knowledge articles
- Changes with risk + CAB votes
- Calendar events
- Morning checks (definitions + sample results)
- Contracts (with terms, suppliers, contacts)
- Services + incidents
- Software inventory + licences
- Forms (definitions + submissions)
- Tasks (with subtasks)
- Process Mapper flowcharts (auto-laid-out — JSON omits coords, server-side layered-DAG pass assigns x/y)
- **CMDB** — 8 classes, 39 objects, ~30 relationships across six verbs, demonstrating the synthesis layer end-to-end
- Analysts (demo password `demo1234`)
- End users (for ticket requesters)

Designed for **fresh installations** — each module can be imported once. Existing data is preserved.

## Preferences (`system/preferences/`)

Per-analyst preferences page surfaced via the **avatar menu** (top-right). Replaces the older browser-local approach — every preference is now stored in `user_preferences` keyed by analyst, so settings follow the user across devices and browsers.

Consolidated panel covers:

- **Toast position** — visual 3×3 grid picker (top-left through bottom-right) and animation choice (slide / fade)
- **Knowledge sidebar** — collapsed / expanded default
- **Process Mapper sidebar** — collapsed / expanded default
- **Morning Checks chart fill** — plain vs gradient bar style (mirrored on Morning Checks → Settings → Chart)

Module-specific preferences (e.g. the Morning Checks chart split percentage, Forms editor tab memory) live in the same `user_preferences` table but are managed from each module's own UI rather than this central page.

## Help (`system/help/`)

In-app, step-by-step guides for every System area — written in plain English (System is English-only).

- **Searchable landing card** (`system/help/index.php`) — a card per System area, driven by the same `system/includes/areas.php` registry as the System landing, so the two stay in step
- **A dedicated help page per area** — encryption, modules, database verification, module colours, branding, security, preferences, demo data, debug tools, companies, email routing test, and a flagship **Single Sign-On** guide
- The **SSO guide** spells out the two paths clearly: **single-company** (one IdP, three steps) vs **multi-company / MSP** (per-client domains + company-owned providers, the email-first router, the 0/1/2+ picker, what to collect from each client, break-glass safety)
- All pages share one indigo layout (`_init`/`_top`/`_bottom`) with a left-nav + scroll-spy, matching the existing module help style
- **Discoverability**: the System landing has a distinct **Help & guides** card (rendered directly so it doesn't recurse onto the help landing), and the **Companies** page carries a banner linking straight to the SSO guide

## Topology (`system/topology/`)

A read-only, collapsible **company-rooted tree** that pulls the whole configuration into one screen so you can see how everything fits together.

- Each **company** expands to its:
  - **Mailboxes** — with signed-in / active badges, and expandable address / kind / folder detail
  - **Domains** & specific senders
  - **Sign-in providers**
  - **Analysts with access**
  - **Requester** count (by email domain) and **ticket** totals
- A **Global / shared** node for things that serve every company — shared mailboxes, global SSO providers, all-access analysts. Honours the model's many-to-many shape rather than faking a strict hierarchy
- **Health hints** — a company with no sendable mailbox is flagged, and mailboxes show a *not signed in* badge
- Totals bar, company filter, expand / collapse-all, and **deep-links** out to the relevant editors (Companies, Single Sign-On, Analyst settings)
- Aggregation endpoint `api/system/get_topology.php`; searchable System landing card (*map / overview / relationships / structure*). *v1 is read-only*

## Orphaned Tickets (`system/orphaned-tickets/`)

Finds and rehomes tickets stuck in a deleted department.

- A ticket whose `department_id` points at a department that no longer exists is **invisible to every team-filtered queue** (neither "no department" nor in anyone's departments), so it silently disappears from the inbox — exactly what the Topology view surfaced
- Lists every such ticket (ticket #, subject, company at N>1, requester, status, the dead department id)
- **Reassign** them to a real department — or to "No department" — **one at a time or in bulk** (select-all + assign)
- Writes a `ticket_audit` entry per change. Shows a clean "✅ none" state when everything resolves
- Endpoints `api/system/get_orphaned_tickets.php` (lists orphans + valid departments) and `api/system/assign_ticket_department.php` (validates the target, updates `tickets.department_id`, audits). Searchable System landing card (*orphaned / stuck / deleted department / reassign*)

## Debug Tools (`system/debug-tools/`)

A **searchable catalogue** of diagnostics, restructured so each tool lives on its own page.

- A **registry** (`system/debug-tools/includes/tools.php`) drives a grid of cards (ID badge, icon, category, short description) that **filters live on every keypress**, like the System landing
- Each card opens that tool on **its own page** at `system/debug-tools/<slug>/index.php` (e.g. `d001/`, `d002/`) instead of everything stacked inline. A per-tool page is two lines — set the slug and include the shared `includes/tool-page.php` renderer; the diagnostic's metadata lives in the registry. Backend scripts (`api/system/debug-tools/Dnnn_*.php`) are unchanged
- **Adding a tool is now: a registry entry + a two-line page + the API script**

Tools:

- **D001 — Demo Core Data Import**
- **D002 — Delete Ticket** (SQL trace; keeps its destructive-delete warning)
- **D003 — Self-Service SSO check** (by email). Type a requester's email and it traces the whole self-service SSO path end to end and prints a verdict with blockers: schema readiness, global SSO config, single- vs multi-tenant mode, how the email maps to a company (sender override → domain mapping → freemail detection), the user account state (exists / passwordless / TOTP / pinned provider / linked identities), the **predicted login outcome** — local / sso / choose (mirroring `resolve_login.php`), **provider health with a live, secret-free OIDC discovery test** (issuer match + authorization/token/jwks/end-session endpoints reachable, *without* the client secret), and the exact **redirect URI** to register. **Read-only and safe to share** — secrets/hashes reported as present/absent only, IdP subject masked, and identifiers (client IDs, tenant GUIDs) partially masked (first/last chars). Backend `api/system/debug-tools/D003_selfservice_sso.php`; registry slot `d003/`
- **D004 — Local login check** (password / hash). Diagnoses why a username/email + password sign-in fails — built for the *"I bulk-imported password hashes but accounts can't log in"* case. Pick the account type (analyst / self-service user), enter the username/email, and **optionally** the password. Runs **hash forensics** — detects bcrypt/argon vs an imported **MD5 / SHA-1 / SHA-256 / phpass / Django / LDAP** hash that PHP's `password_verify()` can never read — flags whitespace/length anomalies, checks account-state blockers (inactive, locked, password expired, SSO-pinned, TOTP required, IP bans), and for MFA users whether the **encryption key** can decrypt the TOTP secret. Prints a plain-English verdict + fix. If you supply the password it runs `password_verify()` and, when that fails on a raw digest, **pinpoints the wrong-hash-type import** (e.g. the stored hash equals `MD5(password)`). **Safe to share:** **POST-only** (never in the URL/logs), the password is never echoed, and the stored hash is never printed (only its format/cost/length). Backend `api/system/debug-tools/D004_local_login.php`; registry entry + `d004/` page. The **multi-field debug-tools input framework** (text / password / select over POST) was added for D004

## General Settings

Other system-wide settings live at the **Tickets → Settings** or appropriate per-module locations. The System module specifically covers cross-cutting administration.

## Toast Notifications

Global notification system shipped at `assets/js/toast.js` — used across every module. Four types (success, error, warning, info), nine configurable screen positions via a visual grid picker in **avatar menu → Preferences**. The position and animation are stored per-analyst in `user_preferences`; pages emit them as `window.TOAST_POSITION` / `window.TOAST_ANIMATION` so the toast library picks them up without an extra round-trip. Falls back to localStorage on pages that haven't been signed into yet. Slide-in / fade animations, 4s auto-dismiss, manual close button.

## Key Tables

| Table | Purpose |
|-------|---------|
| `system_settings` | Key-value store for global config (sensitive values encrypted) |
| `analyst_module_access` | Per-analyst module access toggles |
| `user_preferences` | Per-analyst preferences (toast position / animation, sidebar collapsed states, module-specific UI prefs) |
| `system_event_logs` | Administrative action audit |
