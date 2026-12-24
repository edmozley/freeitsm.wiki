# System

**Folder**: `system/`
**Colour**: Blue-grey `#546e7a`

System administration and configuration — analyst accounts, teams, encryption keys, module access control, demo data, and global settings.

## Landing page (`system/index.php`)

Unlike other modules, System has too many areas to fit the header navbar, so navigation lives entirely in a **searchable grid of cards** — one per area, the single way in to everything below; the header "System" title links back here from any sub-page. A search box filters the cards live by title, description and hidden keyword synonyms (typing *oidc*, *saml* or *idp* surfaces the Single Sign-On card). The areas come from one registry (`system/includes/areas.php`) that drives both the cards and the search, and stays fully i18n — titles, descriptions and keywords are all translation keys.

**By topic, or A-Z** *(5.3.0, [PR #347](https://github.com/edmozley/freeitsm/pull/347) by [vsc55](https://github.com/vsc55))*: beside the search, **By topic** (the default) puts a heading over each group of cards - Getting started, People and access, Sign-in and security, Self-service portal, Organisation, Look, language and preferences, Integrations, Health and maintenance, More - and **A-Z** sorts every card by its title in your language, Help & guides first. Your browser remembers which. The search works the same in both and hides a heading whose cards it has all hidden. Each card's group is set in the registry (`'group'`, `systemAreaGroups()`); a new card must name one - [System page layout §6](System-Page-Layout#6-%EF%B8%8F-the-landings-card-groups). ([review](System-Cards-By-Topic-PR-Review))

**Searching for a setting inside a card.** The search also matches the section headings *inside* each area: typing *name* shows the Branding card because it holds **System name**. A matching card shows a small count in its corner ("1 setting"); hovering over it, focusing it with the keyboard, or tapping the count on a phone opens a panel over the card listing the matching settings, each a link straight to that section (`branding/#system-name`). The panel floats over the grid, so cards never change height. Arriving by such a link scrolls the section into view and briefly rings its card (`system/includes/header.php`). Enter on a single remaining card opens it - or its one matching setting.

The headings are listed per card in `systemAreaSettings()` (`system/includes/areas.php`) by the **same translation keys the pages print**, so the search matches the page in every language, and each heading carries the matching `id`. **When you add a section to a System page, add it there too** - `php tests/system-settings-search/run.php` fails if a listed id is missing from its page, so a renamed heading cannot leave a dead link.

## Feature Bingo (`system/feature-bingo/`)

The first card on the page. One card for each of **over 600 features** across every module, with a star that lights once it is set up here, an explainer of what it is and why it is worth doing, a **Take me there** link, and **Not for us** for anything that will never apply. Search and filter by module, category and tier. See [Feature Bingo](Feature-Bingo).

## Analysts (`system/analysts/`)

Manage the analyst accounts that staff sign in with. Promoted out of Tickets → Settings because analysts are the app's users and work across every module, not just tickets. Each row supports:

- **Create / edit / deactivate** an analyst (username, full name, email, active flag)
- **When someone leaves** (3.7.0) — the bin icon opens a window that moves their open work to another analyst (or nobody), lists what is set up for them, and offers **Deactivate**, **Anonymise** or **Delete** (only for an account with no history). See [When an analyst leaves](Analysts-Leaving)
- **Password reset**
- **Password for a new analyst** - needed when they sign in with a local password or **Follow team**; **not needed** when you pick a single sign-on provider as their sign-in method (the box says so and loses its star). Added 24 Dec 2026, discussion #602 - see [Single Sign-On](Single-Sign-On#adding-a-single-sign-on-analyst-by-hand)
- **Sign-in method** — **Follow team** (the default for new analysts), local password, or a specific single sign-on provider; this is how existing analysts are migrated to SSO (see [Single Sign-On](Single-Sign-On#setting-the-method-on-a-team)). An analyst who follows their team but whose teams set different methods shows a **Sign-in conflict** badge; clicking it explains which team says what and the three ways to resolve it
- **Team membership** — pick which teams the analyst belongs to
- **Per-company access** (multi-company installs only) — an *"Access all companies"* toggle, or tick specific companies; the control is hidden at N=1 (see [Staff access](Multi-Tenancy-Staff-Access))
- **Effective access display** — the company chip and the edit dialog show the companies an analyst can *actually* reach, whether granted directly or inherited from a team; team-granted companies appear read-only here, with a note pointing to System → Teams

The endpoints stay under `api/tickets/` — the move is UI-only, no data migration.

## Teams (`system/teams/`)

Manage the teams analysts belong to. Teams are a shared entity consumed by Tickets, Tasks, Contracts and the Workflow engine (assignment + access), so they live at the install level rather than inside one module's settings. Teams are **global** — no per-company scoping — so there's no company filter even on a multi-company install (see [Settings rationale](Multi-Tenancy-Settings#why-some-settings-stay-global)).

- **Create / edit / deactivate** a team, with live department + analyst counts
- **Manage departments** — pick which departments the team serves. A team's departments decide the department folders its members get in Tickets and what the folder numbers count (those departments, plus every ticket with no department, plus their own); they organise the folder list rather than lock tickets away. A team with **members but no departments** is flagged with a **Check** badge and a note at the top of the page (3.7.0), and when no departments exist yet the departments window points to Tickets → Settings → Departments
- **Manage members** — pick which analysts belong to the team
- **Manage companies** (multi-company installs only) — grant the team access to specific companies, or toggle *Access all companies*
- Each team row also carries a **company-access chip** summarising its grants at a glance
- **Sign-in method** — a default for members set to *Follow team* (not set, local password, or a provider); the row shows it as a chip, plus *N sign-in conflicts* when members' teams disagree. See [Setting the method on a team](Single-Sign-On#setting-the-method-on-a-team) and the [developer guide](Team-Sign-In-Method-Developer-Guide)

The department↔team and analyst↔team links are many-to-many and editable **from either side**: here on the team side, from the analyst side on Analysts (above), and from the department side on Tickets → Settings → Departments (departments are a ticket concept and stay there). Every side writes the same join tables (`department_teams` / `analyst_teams`).

**Team company access is additive** — an analyst can reach a company if their own access *or any team they belong to* grants it (see [Staff access](Multi-Tenancy-Staff-Access)). Team grants **default to nothing** (unlike the analyst all-access default), so existing teams never widen access on upgrade; access is enforced through the single `getAccessibleTenantIds()` choke-point in `includes/tenancy.php`, so it applies to every company-scoped surface at once. The team stays global — it isn't *owned* by a company, it just carries company grants (new table `team_tenant_access` + a `teams.can_access_all_tenants` flag).

## Encryption (`system/encryption/`)

Guided interface for managing the AES-256-GCM encryption key.

- **Status card** shows whether the key file is configured / missing / invalid, with a colour-coded indicator
- **One-click key generation** — writes a fresh 256-bit key directly to `C:\wamp64\encryption_keys\sdtickets.key`
- **Instructions** on key placement, backup importance, and what data is encrypted
- **No regenerate button** — preventing accidental key destruction is more important than convenience. Replacing the key after data is encrypted means losing access to all encrypted values, so the UI is deliberately one-way

See [Security](Security) for what's encrypted and how.

## Security (`system/security/`)

**Self-service registration** and, from 5.12.0, **who may sign up** - approved domains, and whether anybody else waits for approval or is refused - with a **Portal sign-ups** card to approve or decline whoever is waiting and see every attempt ([Self-Service Portal § Who may sign up](Self-Service-Portal#who-may-sign-up-5120)). Trusted device (skip the one-time code), **[Keep me signed in](Keep-Me-Signed-In)** *(5.12.0, #443)* - stay signed in on a browser for 1 to 30 days, Off by default - password expiry, account lockout, IP ban and attachment limits. Each card is explained in the page's help. The IP ban counts through the shared [rate guard](Rate-Guard-Developer-Guide) since 5.12.0.

## Links (`system/links/`) *([#591](https://github.com/edmozley/freeitsm/issues/591))*

The other tools your team uses every day - a password manager, tenant admin portals, remote access, network monitoring - on a **Links** tab in the app launcher (the waffle menu), beside **Modules** and **Recent**, so FreeITSM is the one place to start from and a tool is never mistaken for a module. Until the first link is added, the launcher has no Links tab.

**Add** asks for a **name**, a **web address** (`https://` or `http://` only - it opens in a new tab), an **icon** from about 30 drawn in the same outline style as the module icons (a padlock, a key, a cloud, a monitor for remote access, a pulse line for monitoring...) or the name's first letter, and a **tile colour** from twelve that work in light and dark mode. The arrows set the order.

**Only for these roles**: tick none and everyone sees the link; tick roles and only people holding one of them (directly or through a team) see it - so a tenant admin portal shows only for the people who use it. Administrators always see every link. **Per company**: each company has its own links - the page edits the company chosen in the company switcher, and each person sees their working company's links.

Deliberately not included: uploaded logos (every one a different shape, and an uploaded SVG can carry a script) and icons fetched from the sites (FreeITSM does not call out to third parties on its own).

![The Links tab in the app launcher](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/app-launcher-links.png)

Developer detail: [App Launcher Links - Developer Guide](App-Launcher-Links-Developer-Guide).

## Branding (`system/branding/`)

Organisation-wide logo and default header/footer text used by [Network Mapper](Network-Mapper) diagrams (and future PDF/PNG exporters).

- **System name** (3.5.0, moved here from Tickets → Settings → General) - the first part of every page title, in the browser tab and bookmarks. Blank = *Service Desk*.
- **Link back to your site** (3.5.0) - a small *Back to …* link at the top of the self-service portal, the analyst screens or both, for people who reach FreeITSM from an intranet or website. Text, an http(s) address, and where to show it; leave both blank for none. On the analyst screens it shrinks to an arrow on narrower windows.
- For developers: [System → Branding — Developer Guide](System-Branding-Developer-Guide).

- **Logo upload** supports PNG, JPG or SVG (2 MB cap, extension + mime whitelist); SVG is recommended for crisp print/export. Old logos are torn down before the new file is saved
- **Six header/footer slots** (header left/centre/right, footer left/centre/right) accept free text mixed with template tokens — `{{logo}}`, `{{title}}`, `{{author}}`, `{{version}}`, `{{modified}}`, and since 5.15.0 `{{page}}` and `{{pages}}` (the page number and the number of pages) — resolved client-side at render time. Used on **Network Mapper diagrams** and, since 5.15.0, on every page of **Knowledge article PDFs** ([#493](https://github.com/edmozley/freeitsm/issues/493)) - see [Knowledge § The Branding header and footer](Knowledge#the-branding-header-and-footer-5150). A PDF prints *Page 1 of 3* in the first empty footer box by itself unless a box uses `{{page}}`; a diagram is one page, so there both tokens print 1
- **Sensible defaults** are preloaded on a fresh install (logo top-left, title top-centre, author + version + modified along the bottom), with a per-page "Reset to defaults" button
- Stored as seven `system_settings` key/value rows (`branding_logo_path`, `branding_header_left`, …, `branding_footer_right`) so no new table is needed; uploads land in `system/uploads/branding/` (gitignored)
- The logo path is **sanity-checked against disk on every read** — a stale DB row pointing at a deleted file surfaces as "no logo" rather than 404ing every diagram open

### Files desktop

A card on the same page decides the logo in the corner of the [Files](Files) desktop, for everyone (each person can only change their own desktop colour):

- **Logo** - *the company logo of the person signed in, or the organisation logo if their company has none*, or **No logo**
- **Position** - **Top right** or **Bottom right**
- Saved with the rest of the page as two `system_settings` rows, `files_logo_mode` (`company` | `none`) and `files_logo_position` (`top-right` | `bottom-right`)

### Company logos (System → Companies)

Each existing company can have a logo of its own: open it on **System → Companies** and use **Choose** under **Logo** (**Remove** takes it away). It is saved straight away, not with the company's Save. PNG, JPG, GIF or WebP up to 2 MB - no SVG, because it is served from FreeITSM's own address and SVG can carry script. It is stored under a random name FreeITSM chooses, in `system/uploads/branding/companies/` and recorded in `tenants.logo_path`. Today it is used only by the Files desktop; a company without one falls back to the organisation logo above. See the [Files developer guide](Files-Developer-Guide#12-capabilities-settings-and-logos).

## Module Access (`system/modules/`)

Per-analyst module access control.

- **Toggle matrix**: analysts as rows, modules as columns
- **"All Access" toggle** per analyst — the default state, backward-compatible with installs that pre-date this feature
- **The System module sits outside module access** — it is gated by the administrator flag (`analysts.is_admin`) instead, so an administrator can always reach System → Modules to fix a misconfiguration (see [Admin Access Control](Admin-Access-Control))
- **Auto-saves on toggle** with debounced API calls and toast notifications
- **Enforced on**: the homepage cards and the waffle-menu nav so a restricted analyst won't even see modules they're not permitted to use

The model has since grown considerably — grants to **teams** as well as individuals (`team_modules`), a configurable **most/least-permissive policy**, an **effective-access checker**, and real **server-side enforcement** (page + JSON guards on ~230 write endpoints) — see [Module Access Control](Module-Access-Control) for the full picture. The System module itself is now gated separately by the administrator flag rather than by module access — see [Admin Access Control](Admin-Access-Control).

## Roles (`system/roles/`)

Grant a non-administrator the right to manage **one specific module's settings** — down to the individual settings tab — without making them a full System administrator: RBAC "Layer 2", sitting on top of module access. Fully documented on [Roles & Permissions](Roles-and-Permissions) and the [Roles — Developer Guide](Roles-Developer-Guide); the original design document lives in the repository at `docs/design/rbac.md`.

## API (`system/api/`)

Manage keys for the public REST API (`api/v1/`) and explore it interactively. Key creation (the full `fitsm_…` key is shown once and stored only as a SHA-256 hash in the `api_keys` table — separate from the legacy plaintext `apikeys` table used by `api/external/`), granular per-resource × per-action permissions, acts-as-analyst attribution, company scoping, expiry dates, rate-limit overrides and last-used tracking are all documented on [REST API — How It Works](REST-API); the built-in interactive documentation and live tester (`system/api/docs.php`) on [REST API Documentation Page](REST-API-Documentation-Page).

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

## Calendar sync (`system/calendar-sync/`)

The connections that write analysts' scheduled tickets and tasks into their own calendars - **any number, Microsoft 365 and CalDAV servers side by side** - each added, tested and deleted on its own. Each analyst picks one under Preferences → My work calendar. Changing a connection's type or server, or deleting it, asks first and resets only the analysts on that connection. Also on this page: whether a change made in a calendar may unschedule a ticket, the Microsoft notification address, who is on which connection, and the install-wide subscription-link policy. Full guide: [Scheduled work in your own calendar](Ticket-Calendar-Sync).

## Microsoft 365 (`system/integrations/microsoft365/`)

*(5.4.0, [PR #352](https://github.com/edmozley/freeitsm/pull/352) by [vsc55](https://github.com/vsc55), [#263](https://github.com/edmozley/freeitsm/issues/263); [review](Microsoft-365-Integrations-PR-Review))* **System → Integrations → Microsoft 365** is one place for what FreeITSM reads from a Microsoft tenant. It replaces the Microsoft Entra ID card that used to send you to Authentication. Entra ID and Intune are still **two connections** - often to the same app registration in Entra - so nothing was moved or re-entered on upgrade. The card says *Configured* when either is set up.

| Part | What it shows | Where you set it up |
|---|---|---|
| **Entra ID** - people, groups and managers | Each Entra ID sign-in, whether it imports people, whether sign-in is on, and when it last imported and how many | **Import** opens that sign-in's import ([Importing people from Entra ID](Importing-People-from-Entra-ID)); **Sign-in** opens System → Authentication, where signing in with Entra stays |
| **Intune** - devices, their primary users and apps | Whether it is set up, and when the device sync and the software sync last ran and how | **Connection** and **Import**, below |
| **Also from Microsoft** *(administrators)* | Everything else that talks to Microsoft 365, each with how it stands: Microsoft 365 mailboxes (how many, how many signed in), Outlook calendars, Teams channel alerts, Teams chat | **Open** goes to where each is set up - Tickets → Settings → Mailboxes, System → Calendar sync, System → Integrations → Microsoft Teams, Tickets → Settings → Messaging. Nothing moved |

**Intune** was Assets → Settings → Intune. It is now two pages, the way Entra ID is set up:

- **Connection** - the tenant, the app and its secret. Saves only those three.
- **Import** - what the connection brings in, in three tabs: **Devices** (the company, renaming, assigning and following the primary user, the device sync and its schedule), **Asset types** (the asset type for each kind of device, and creating the missing ones) and **Software** (the batch size, the software sync, the freshness chart and the sync history). One **Save** covers the three tabs and never touches the connection.

The settings themselves did not change. The old Intune tab on Assets → Settings is now a link here, and old links to it redirect.

**Who can open it.** System is for administrators, with **one exception**: an analyst with the **Assets** module and **Configure the Intune connection** (System → Roles, under Assets) - the people who could set up Intune on the old tab - may open the Microsoft 365 page and the two Intune pages. They see only the Intune half: no Entra ID, no *Also from Microsoft*, and every other System page still turns them away.

**With Assets switched off** the Microsoft 365 page has no Intune part, the card does not count Intune as set up, and the Intune pages say *Assets is switched off* - Intune brings devices in as assets.

The page has its own guide (**Help** on the page, administrators). Searching System for *Intune*, *Microsoft 365*, *M365*, *Entra* or *Graph* finds the Integrations card.

## Managers (`system/managers/`)

Whether people in the self-service portal can see the tickets of the people they manage, and on what terms: the master switch (off until changed), whether each person's Manager field counts (direct reports or the whole chain), whether managers may reply or close, what they see of a confidential ticket (nothing by default, a stub, or everything), whether leavers' tickets stay visible (on), and who may set up management lines (administrators, or anyone who can edit people). Below the settings, every manager - searched and paged on the server - with how many people they can see, worked out as if managers were on, and warnings for managers who have left and department lines that match nobody. See [Portal managers](Portal-Managers).

## Portal profile (`system/portal-profile/`)

Which of their own contact details people may change under **My Account** in the self-service portal - job title, office, phone and mobile, all four until changed - and, off by default, whether people from a CardDAV address book (with write-back on) may change theirs too, their change going to the address book first. Department, employee ID, manager and email are shown as never offered, with the reason. See [Contact details](Contact-Details).

## Preferences (`system/preferences/`)

Per-analyst preferences page surfaced via the **avatar menu** (top-right). Replaces the older browser-local approach — every preference is now stored in `user_preferences` keyed by analyst, so settings follow the user across devices and browsers.

Consolidated panel covers:

- **Toast position** — visual 3×3 grid picker (top-left through bottom-right) and animation choice (slide / fade)
- **Knowledge sidebar** — collapsed / expanded default
- **Process Mapper sidebar** — collapsed / expanded default
- **Morning Checks chart fill** — plain vs gradient bar style (mirrored on Morning Checks → Settings → Chart)
- **Interface language** — the analyst's UI language (see [Internationalisation](Internationalisation))
- **Module order** (Display tab) — the analyst's own order for the modules in the waffle menu, on the home page and in the Ctrl+K "Go to" list (so Ctrl+K then Enter opens their first module). Drag a module by its handle, use the arrows, or Alt+arrow; **Reset** restores the default. It never changes which modules they can open, a module they cannot open keeps its place, and a module added later joins on its own. Stored as `module_order` ([#187](https://github.com/edmozley/freeitsm/issues/187), [Display Order - Developer Guide](Display-Order-Developer-Guide))
- **Money** — how amounts are written for this analyst, for every currency or particular ones (see [Currencies](Currencies))
- **My work calendar** — off, a subscribe link, or appointments written into their own calendar; with more than one calendar connection, **Which calendar** picks theirs (see [Scheduled work in your own calendar](Ticket-Calendar-Sync))
- **Left panels** — per-module control of whether a module's left panel stays pinned open (*Always visible*) or collapses to a thin 16px strip that expands on hover (*Show on hover*, freeing space for the main content). Covers every module that has a left panel — Knowledge, Process Mapper, Contracts, Calendar, Tasks, CMDB, Change Management, Asset Management and System Wiki — each stored as `<module>_sidebar_mode`. Modules with their own settings page also expose the same toggle on a **Left panel** tab there, and the module header applies the choice on every page

Module-specific preferences (e.g. the Morning Checks chart split percentage, Forms editor tab memory) live in the same `user_preferences` table but are managed from each module's own UI rather than this central page.

## Help (`system/help/`)

In-app, step-by-step guides for every System area — written in plain English (System is English-only).

- **Searchable landing card** (`system/help/index.php`) — a card per System area, driven by the same `system/includes/areas.php` registry as the System landing, so the two stay in step
- **A dedicated help page per area** — encryption, modules, database verification, module colours, branding, security, preferences, demo data, debug tools, companies, email routing test, and a flagship **Single Sign-On** guide
- The **SSO guide** spells out the two paths clearly: **single-company** (one IdP, three steps) vs **multi-company / MSP** (per-client domains + company-owned providers, the email-first router, the 0/1/2+ picker, what to collect from each client, break-glass safety)
- All pages share one indigo layout (`_init`/`_top`/`_bottom`) with a left-nav + scroll-spy, matching the existing module help style
- **Discoverability**: the System landing has a distinct **Help & guides** card (rendered directly so it doesn't recurse onto the help landing), and the **Companies** page carries a banner linking straight to the SSO guide
- **Help registry** (`system/help/_registry.php`) — one entry per guide, owning its hero, standfirst, section list and search synonyms. It drives three things at once so they cannot drift apart: the card on the landing grid, the guide's own left-hand nav (a page never restates its sections — it just names its slug), and the search index. Cards are produced by joining the registry to `system/includes/areas.php`, which crucially means **an area with no guide yet gets no card** — the gap is listed as "not yet documented" at the foot of the grid rather than a card linking to a page that doesn't exist
- **Search** — filters the guides live by title, description, keyword synonyms, standfirst and section headings, indexed by what you'd *call* the problem ("locked out", "can't see tickets", "not sending", "wrong company") as well as by feature name. A match on a section heading deep-links straight to that section of the guide. Press `/` to jump to the box; `?q=` prefills it, so a search result can be linked to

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

## Storage usage (`system/storage-usage/`)

*(5.6.0.)* Where FreeITSM keeps files on the server, in one list. Administrators only, and **read only** - nothing on it moves, creates or deletes anything.

- One row per folder: ticket and change attachments, documents attached to records, Files, asset imports, report download links, archived API logs, recordings, learning (LMS) content, RFP builder uploads, branding, War Room attachments, form images, label fonts and the encryption key. Any other folder found inside `uploads` is listed too, by its name.
- For each: the **full path**, how many **files**, their **size** and the **newest file**. A folder never needed yet shows *Not created yet*. A total row underneath, and the **free space** left on the drive.
- **Files** follows Files → Settings → Storage: its own folder if one is set, or a note that new files go to S3-compatible storage, which is not counted.
- **In Docker**, a **Survives an update** column: *No - inside the container* means that folder is emptied at the next update - add a volume for it first.
- Counting starts as the page opens, a few folders at a time. On a very large folder it stops after a few seconds and shows *at least*.
- A full backup is the database **plus every folder on this page**. Keep a separate copy of the encryption key.
- In-app help: **System → Help → Storage usage**. How it works: [Storage usage - Developer Guide](System-Storage-Usage-Developer-Guide).

Choosing where files are kept, and moving them, is [PR #361](https://github.com/edmozley/freeitsm/pull/361) - a separate page.

## Maintenance (`system/maintenance/`)

*([#263](https://github.com/edmozley/freeitsm/issues/263), [PR #291](System-Maintenance-PR-Review) by @vsc55.)* The tools that find data left behind - a ticket in a department that was deleted, say - and put it right, in one place. Administrators only.

- One card per tool, with a search box over them. Each card says how much its tool has found **right now**: *Found: 3* in amber, or *Nothing found*. A count that cannot be worked out shows nothing rather than stopping the page.
- Click a card to open the tool. Its first tool is **Orphaned tickets**, below.
- **Assets whose Intune user differs** *(5.3.0, [PR #338](Intune-User-History-PR-Review))*: assets held by one person here while a linked Intune device names somebody else as its primary user - a laptop handed on in Intune but not here, or a holder corrected here that Intune still disagrees with. One row per asset, with who holds it and who Intune names (or *Not imported from Entra ID*). Open an asset to see its device's whole primary user history on its **Intune** tab. See [Assets](Assets#intune-integration).
- **Assets whose Intune device is left out** *(after 5.19.0, [#512](https://github.com/edmozley/freeitsm/issues/512))*: assets whose device was imported from Intune before, and that the Intune import filter (*Devices to import* - company-owned only, say) now leaves out. Kept as they were, never deleted - one row per asset, with the device, its owner in Intune, since when it is left out and its last check-in. Retire, move, or tick its kind again; an asset that also has a device still imported is not listed. See [Assets](Assets#intune-integration).
- **Deleted folders kept** *(5.4.0, [#293](Files-Recycle-Bin-Design))*: folders in the Files recycle bin that the retention period would have deleted, kept because whoever deleted them could not delete everything in them. One row per folder: its path, who deleted it and when, whether it is past its date, and the folders inside that are in the way - with what to do. The card counts those past their date. See [Files § Settings](Files#settings).
- Searching the System page for a tool's name - *orphaned*, say - still finds Maintenance.
- In-app help: **System → Help → Maintenance**. How a tool is added: [the review page](System-Maintenance-PR-Review#worth-knowing).

## Delete records (`system/delete-records/`)

*(After 5.19.0, [#530](https://github.com/edmozley/freeitsm/issues/530) by @bbieganski.)* A Maintenance tool: find an asset or a person made by mistake, see every row that depends on it, **Retire** it (it keeps its history) or **Delete** it with its name typed - into a bin of its own, with everything its delete removed or cleared, from which **Restore** puts it all back. See [Delete records](Delete-Records); internals in the [developer guide](Delete-Records-Developer-Guide).

## Orphaned Tickets (`system/orphaned-tickets/`)

Finds and rehomes tickets stuck in a deleted department. Opened from **System → Maintenance** (its card shows how many there are); the page keeps its own address and has a **← Maintenance** link back.

- A ticket whose `department_id` points at a department that no longer exists is **invisible to every team-filtered queue** (neither "no department" nor in anyone's departments), so it silently disappears from the inbox — exactly what the Topology view surfaced
- Lists every such ticket (ticket #, subject, company at N>1, requester, status, the dead department id)
- **Reassign** them to a real department — or to "No department" — **one at a time or in bulk** (select-all + assign)
- Writes a `ticket_audit` entry per change. Shows a clean "✅ none" state when everything resolves
- Endpoints `api/system/get_orphaned_tickets.php` (lists orphans + valid departments) and `api/system/assign_ticket_department.php` (validates the target, updates `tickets.department_id`, audits). Its words (*orphaned / stuck / deleted department / reassign*) are searched through the Maintenance card, which replaced its own System card

## Imported people (`system/directory-maintenance/`)

*([#261](https://github.com/edmozley/freeitsm/issues/261), [PR #264](Directory-Maintenance-PR-Review) by @vsc55, 5.3.0.)* The second Maintenance tool: people whose directory source was deleted, people a source no longer brings in, and Remove imported people - keep, mark as leavers or delete, never anybody with history or anybody an import adopted - with a "what if" preview before a source or an import is undone, as a PDF or emailed to yourself. See [Imported people](Imported-People); internals in the [developer guide](Directory-Maintenance-Developer-Guide).

## Emailed reports (`system/emailed-reports/`)

*(5.3.0.)* What an emailed report carries - in the body, attached, a download link, any mix - and every download link sent, with Revoke and recent activity. See [Emailed reports](Emailed-Reports); internals in the [developer guide](Emailed-Reports-Developer-Guide).

## Preference Templates (`system/preference-templates/`)

Named sets of preferences, taken from somebody's real ones, given to chosen people in one go - and optionally to every new analyst. See [Preference templates](Preference-Templates). *(3.13.0)*

## Cost Centres (`system/cost-centres/`)

Your finance department's cost centres, per company, with a hierarchy - kept in step with your accounting system by .xlsx/CSV import or the REST API sync. See [Cost centres](Cost-Centres). *(3.1.0)*

## Chart of Accounts (`system/accounts/`)

The accounts your finance department reports costs and income by, per company - each an Expense, Fixed asset, Payroll or Income - with a hierarchy, kept in step with your finance system by .xlsx/CSV import or the REST API sync. Built like Cost Centres. See [Chart of accounts](Chart-of-Accounts). *(5.1.0)*

## Photo Album (`system/photo-album/`)

Just for fun: your webcam picture drawn in text characters, live, with no AI. Your album is yours alone. See [Photo Album](Photo-Album). *(3.1.0)*

## Contributors (`system/contributors/`)

A card for each person who has made a substantial contribution to FreeITSM — name, GitHub username, what they did and when. Added in 2.0.0, when the project received its first whole module from outside ([Checklists & SOPs](Checklists-and-SOPs), from Santhosh Srinivasan), because a line in a changelog is not adequate thanks for that.

🔑 **The list is a code file, not a table** — `includes/contributors.php`. A table would need a migration, a schema entry, an editing screen and a permission deciding who may use it, all so that a list which grows a handful of times a year can change without a deploy. It is also not an operator's data: it is part of what FreeITSM *is*, so it reads the same on every install rather than being something each site curates.

⚠️ **Ask before adding somebody.** Putting a name and a GitHub handle on a public product page is their decision, not the maintainer's. Sandy was asked in [discussion #138](https://github.com/edmozley/freeitsm/discussions/138) and chose how he wanted to be credited. And write the *what* properly — "helped with the project" credits nobody.

## Database Verification (`system/db-verify/`)

Checks every table and column exists, auto-creates anything missing, then adds known foreign keys and **restores every missing index** — strictly **non-destructive**, it never deletes data. Results are a searchable card grid (one card per table, with a module colour swatch, a status dot and a click-through to that table's live structure). The schema machinery, the index backfill and the orphaned-row **Fix** flow are documented on [Database Integrity](Database-Integrity); how the page itself works — and how to maintain it — on the [Database Verification — Developer Guide](Database-Verification-Developer-Guide). **After an upgrade, also check the pages:** under the backup notice the page shows when **Page health** (Debug Tools D019) last checked every page and what it found - green, red, or a reminder when it has never run or ran before this version.

## Debug Tools (`system/debug-tools/`)

A **searchable catalogue** of diagnostics, restructured so each tool lives on its own page.

- A **registry** (`system/debug-tools/includes/tools.php`) drives a grid of cards (ID badge, icon, category, short description) that **filters live on every keypress**, like the System landing
- Each card opens that tool on **its own page** at `system/debug-tools/<slug>/index.php` (e.g. `d001/`, `d002/`) instead of everything stacked inline. A per-tool page is two lines — set the slug and include the shared `includes/tool-page.php` renderer; the diagnostic's metadata lives in the registry. Backend scripts (`api/system/debug-tools/Dnnn_*.php`) are unchanged
- **Adding a tool is now: a registry entry + a two-line page + the API script**
- Each diagnostic is a **single PHP file** under `api/system/debug-tools/` that emits a plain-text, section-delimited report — designed so the user can click **Run**, click **Copy**, and paste the entire report back to support without back-and-forth
- **Defensive by design**: every section is wrapped so one failure doesn't kill the rest, and each diagnostic carries its own expected-state data so it works even when `db_verify.php`, `config.php`, the import script or the JSON files are missing or broken

Tools:

> ⚠️ **This list is incomplete and should not be used as an inventory.** It stops at D004 and resumes at D015 — the tools added in between were never written up here. **The registry (`system/debug-tools/includes/tools.php`) is the only source of truth**, and the in-app catalogue at **System → Debug Tools** is generated from it, so a tool missing from this page still exists and is still searchable in the product. Worth backfilling when somebody has an hour; worth knowing about in the meantime.

- **D001 — Demo Core Data Import**. A 9-section report covering environment (PHP, OS, extensions, limits), config files (`config.php`, `db_config.php`, DB constants), required files, `core.json` parse + record counts, DB connection (server version, charset), per-table schema sanity (expected vs actual columns, row counts, redacted sample row), a transactional write probe (a sentinel insert per table inside a rolled-back transaction), and a live import attempt that captures the real response, any PHP warnings and post-import row counts
- **D002 — Delete Ticket** (SQL trace; keeps its destructive-delete warning). For when a ticket won't delete because of a foreign-key error (e.g. `1451 Cannot delete or update a parent row` on `email_attachments`). Its card carries a **text input** (a diagnostic can declare an `input` and the value is passed through to the report) — enter the ticket reference and it resolves the ticket, audits every table the delete touches (existence, key columns, each foreign key and its `ON DELETE` rule), counts the child rows that will go, then performs the delete inside a transaction echoing **every** `DELETE` statement, its parameters and rows affected, COMMITs, verifies nothing is left and removes the orphaned attachment files. **Destructive** — on success the ticket and all its data are permanently deleted; on any error the transaction rolls back
- **D003 — Self-Service SSO check** (by email). Type a requester's email and it traces the whole self-service SSO path end to end and prints a verdict with blockers: schema readiness, global SSO config, single- vs multi-tenant mode, how the email maps to a company (sender override → domain mapping → freemail detection), the user account state (exists / passwordless / TOTP / pinned provider / linked identities), the **predicted login outcome** — local / sso / choose (mirroring `resolve_login.php`), **provider health with a live, secret-free OIDC discovery test** (issuer match + authorization/token/jwks/end-session endpoints reachable, *without* the client secret), and the exact **redirect URI** to register. **Read-only and safe to share** — secrets/hashes reported as present/absent only, IdP subject masked, and identifiers (client IDs, tenant GUIDs) partially masked (first/last chars). Backend `api/system/debug-tools/D003_selfservice_sso.php`; registry slot `d003/`
- **D004 — Local login check** (password / hash). Diagnoses why a username/email + password sign-in fails — built for the *"I bulk-imported password hashes but accounts can't log in"* case. Pick the account type (analyst / self-service user), enter the username/email, and **optionally** the password. Runs **hash forensics** — detects bcrypt/argon vs an imported **MD5 / SHA-1 / SHA-256 / phpass / Django / LDAP** hash that PHP's `password_verify()` can never read — flags whitespace/length anomalies, checks account-state blockers (inactive, locked, password expired, SSO-pinned, TOTP required, IP bans), and for MFA users whether the **encryption key** can decrypt the TOTP secret. Prints a plain-English verdict + fix. If you supply the password it runs `password_verify()` and, when that fails on a raw digest, **pinpoints the wrong-hash-type import** (e.g. the stored hash equals `MD5(password)`). **Safe to share:** **POST-only** (never in the URL/logs), the password is never echoed, and the stored hash is never printed (only its format/cost/length). Backend `api/system/debug-tools/D004_local_login.php`; registry entry + `d004/` page. The **multi-field debug-tools input framework** (text / password / select over POST) was added for D004

- **D015 — CardDAV health**. Walks the connection to each address book **one rung at a time** — reach the server, sign in, read the chosen book, and *may this account write to it* — because those fail for entirely different reasons and a single verdict leaves four things to check. Reports which authentication scheme the server actually offered, which is usually the whole diagnosis: a stock Baikal ships **Digest** and answers Basic with a flat 401 that reads exactly like a wrong password. Calls out the mismatch that looks fine and is not: **write-back switched on while the account holds no write privilege**, where every change saves locally and every one is refused. Also reports FreeITSM's own side — people managed, and how many are **missing the card reference a write-back needs**, which is what an import from before write-back existed leaves behind. 🔴 **Writes nothing**: the permission question is a `current-user-privilege-set` PROPFIND, not a create-and-delete probe that can fail halfway and leave a contact called "FreeITSM test" in a real address book. Server address masked to its shape and the account to its first letter, so the report can be sent on
- **D016 — CardDAV drift**. A top-to-bottom comparison: every imported person against their card as it stands, **detail by detail with both values side by side**, plus cards that have vanished from the server and contacts on the server that never came here (usually correct — outside the chosen group or tag). Finishes with **which details drift most across everybody**, which is the honest evidence for whether two-way sync earns its keep and for which fields. 🔴 **No "fix it" button, deliberately** — which side is right is a judgement, and one button reconciling hundreds of contacts is how a careful integration becomes a data-loss incident, in the one direction that cannot be undone. ⚠️ Names the trap it reveals: a drifted value is exactly what makes a later write-back get *refused*, so import first and edit second. Slower than the others, because there is no way to ask a CardDAV server which cards changed. Contact names and details appear in the output, so the report is personal data. Full detail on [CardDAV write-back — when it goes wrong](CardDAV-Write-Back-Troubleshooting)
- **D017 — Config completeness** (3.0.0). Compares the `config.php` this server is running with the list of settings this version knows about (`includes/config_requirements.php`), one by one: **needed** (the four database settings, normally in `db_config.php`), **has a default** (`BASE_URL`, `SSL_VERIFY_PEER`, `SSL_CA_BUNDLE` - the app copes without them), or **optional** (`ENCRYPTION_KEY_PATH`, `TRUST_PROXY_HTTPS`). For each it says whether your file sets it and, where it does not, what happens instead and the exact line to add. Also lists constants the version does not know about (usually leftovers) and **functions declared inside `config.php`** - the shape behind [GH #129](Issue-129-Every-Page-Returned-HTTP-500). 🔒 **Never prints a value**: names and yes/no only, so the report is safe to send on. Run it after an upgrade or a server move
- **D018 - Ticket folder counts** (3.6.1). For when somebody's inbox folder list says 0 on All Tickets, the statuses and the departments while there are plainly tickets. Pick the affected analyst and it follows every ticket through the same filters the counts use - the Trash, merged tickets, snoozed tickets, the company in use, and the departments their teams can see - showing how many each step removes, so the step that takes the number to zero is obvious. 🔑 **The usual cause is not the database**: an analyst in a team gets folders and counts only for the departments that team is linked to, plus tickets with no department and their own (the ticket list itself is not narrowed by team). Up to 3.6.1 a team linked to **no** department counted nothing at all bar the analyst's own folder - so **"My tickets" had a number while everything else said 0**, even on an install with no departments yet. 3.7.0 fixed that: such a team now counts the tickets with no department, and the tool only raises it when tickets that ARE in a department are being left out. **System → Teams** now warns about a team with members but no departments. Also lists every team on the install (active or not, members, departments, ticket count), departments no team covers, analysts in no team, and links left pointing at deleted teams, departments or analysts. ⚠️ An **inactive** team, or a membership of a **deleted** team, still narrows what its members see - the tool flags both. Checks the tables and columns the counts read and tickets on a missing or inactive status. Run for yourself, it also calls the real counts endpoint and prints its numbers beside its own. Read-only; shows names and counts, never ticket content
- **D019 - Page health** (4.4.0). **Run it after every upgrade, next to Database Verification.** It opens every page in FreeITSM and checks, **in your browser**, that each page's scripts can be read - written into the page or loaded from a file - *without running them*. One unreadable line stops a page's whole script, so the page looks loaded and nothing on it works, and the server cannot see it: in 4.3.0 the Assets page sat on its spinner for exactly this reason ([#222](Issue-222-Assets-Page-Never-Loaded)). Press **Run** and a progress bar works through every page, four at a time, with a row per module turning green or red; modules with a problem move to the top, open. A problem gives the page, the line, the browser's message and the code around it; a script file the page asks for that is missing, and a page answering HTTP 500, count too. Pages of switched-off modules, and pages that need a record to show (they redirect or answer 400/403/404 on their own), are skipped with the reason. **Problems only**, **Copy** and **Download** give the report for a bug report. Keeps only the result - date, who, counts - so **Database Verification shows when the pages were last checked** and says when that was before the current version. The same check runs on GitHub for every change, so a page like 4.3.0's is stopped before a release. Developers: [Page health](Page-Health-Developer-Guide)
- **D020 - Files: can this person delete or move this folder?** (5.4.0). Deleting or moving a folder in Files needs Modify on it and on every folder inside it, and the person refused is told about one folder at most - only one they can see - so a refusal can never be used to learn the names of folders kept from them. This is the administrator's whole picture: pick the person and the folder, and get the verdict (with the exact sentence they are shown), then every folder inside as a tree with their level, whether it inherits, PASS or FAIL and why, and every file under its folder. The usual cause is a subfolder that stopped inheriting and was never shared with them. Administrators only; read-only. Developers: [Folder control](Files-Folder-Control-Developer-Guide)
- **D021 - Notification bell: did that person really do it?** (5.8.0, [#365](https://github.com/edmozley/freeitsm/issues/365)). For when the bell says *"Handed to your team by ..."*, *"Assigned to you by ..."* or *"... changed the status"* and that person says they never touched the ticket. The bell does not store its sentence - each row keeps an event type and a **copy of a name**, and the browser builds the words - while the ticket's **Audit** records who really made each change, or **System** when a workflow did. Name the ticket and it lists every bell row raised for it (the words, the name kept, who received it - a change sent to a whole team appears once), the ticket's history, and the workflows that ran on it, then pairs each bell row with the history line of the same kind (Team, Owner, Status, Priority, Ticket Created, the note itself, the reply's email) nearest in time and gives a verdict: **MATCH**, **MISMATCH**, **AUTOMATIC CREDITED TO A PERSON**, **NOT FOUND** or **NOT CHECKED**. ⚠️ Up to 5.7.0 the bell named whoever was signed in for the request a change ran inside, so a workflow that assigned a team was announced under the name of whoever's browser happened to trigger it - often just someone with the inbox open; the tool calls that out. ⚠️ It pairs by kind and time, not by a link (rows before 5.8.0 keep no id of the change), and when several events reach someone's bell before they read it the bell merges them into one row that keeps only the latest - the report says so. Administrators only; read-only.

## General Settings

Other system-wide settings live at the **Tickets → Settings** or appropriate per-module locations. The System module specifically covers cross-cutting administration.

## Toast Notifications

Global notification system shipped at `assets/js/toast.js` — used across every module. Four types (success, error, warning, info), nine configurable screen positions via a visual grid picker in **avatar menu → Preferences**. The position and animation are stored per-analyst in `user_preferences`; pages emit them as `window.TOAST_POSITION` / `window.TOAST_ANIMATION` so the toast library picks them up without an extra round-trip. Falls back to localStorage on pages that haven't been signed into yet. Slide-in / fade animations, auto-dismiss after 4s by default, manual close button. `showToast()` takes an optional third argument to hold one open longer — used where a message is an **instruction rather than an acknowledgement** (a CardDAV write-back refusal tells you to import and try again, which cannot be read and acted on in four seconds). Omitting it keeps the original behaviour exactly, which matters because most pages load `toast.js` with no cache-buster and a stale copy simply ignores the argument. Each type carries its own icon and colour bar — success green, error red, warning amber, info blue.

## Key Tables

| Table | Purpose |
|-------|---------|
| `system_settings` | Key-value store for global config (sensitive values encrypted) |
| `analyst_module_access` | Per-analyst module access toggles |
| `user_preferences` | Per-analyst preferences (toast position / animation, sidebar collapsed states, module-specific UI prefs) |
| `system_event_logs` | Administrative action audit |
