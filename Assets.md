# Assets

**Folder**: `asset-management/`
**Colour**: Green `#107c10`

IT asset management with VMware vCenter and Microsoft Intune integration. Tracks the estate from physical and virtual machines down to user-asset assignments.

The **Users** tab turns that last part around: rather than asking which person an asset belongs to, it shows everything one person holds and produces a handover document for them to sign — with the layout yours to design. See [Who holds what, and handover documents](Asset-Handover).

## Assets Tab

Searchable asset list with user assignments (many-to-many — one machine can have multiple users, one user can be assigned to multiple machines). Asset detail panel shows hardware specs, network adapters, disks, GPU, TPM, BitLocker state, installed software, and (when matched) Intune device data.

**CPU speed and memory in GHz and GB** *(PR [#520](https://github.com/edmozley/freeitsm/pull/520) by [Dr4inder](https://github.com/Dr4inder))*: the inventory stores them as it receives them - hertz and bytes - and Key info now shows them as people read them, e.g. **3.30 GHz** and **29.7 GB**. Memory counts as Windows does (1 GB = 1,024 MB, as the drive sizes do). A value too small to be hertz or bytes (under a million - typed by hand in MHz or GB, for example) is shown exactly as stored. The [Table View](#table-view-tablephp) shows its CPU speed and Memory columns the same way.

**The Devices tab** lists the hardware from Windows Device Manager that people ask about - graphics, network, disks, monitors, printers, cameras, audio, Bluetooth, keyboards, mice, card readers, fingerprint readers, the TPM and the battery - plus any device Windows reports a problem with, grouped by category with driver details and status badges. With an inventory agent from before PR #519 it still holds the whole Device Manager list until that PC's agent is updated; an agent run with `-AllDevices` sends the whole list on purpose. See [The inventory agent § Which devices it sends](Inventory-Agent#which-devices-it-sends-pr-519). *(From 5.12.0 to 5.19.0 the tab kept spinning and never showed its list: the signed-in devices window in the header, added in 5.12.0, used the same element id. Fixed in PR #520.)*

**Group by type** *(5.3.0, [PR #340](https://github.com/edmozley/freeitsm/pull/340) by [vsc55](https://github.com/vsc55))*: tick it beside *Show retired* and the list gets one heading per asset type - its icon, its name and how many there are - in the types' own order, then **No type** last. Click a heading to close or open its group. Search, Show retired, the right-click menu and Ctrl/Shift selection work within the groups, and the asset you have open is always shown. Your browser remembers the switch and which groups you closed. Off, the list is the plain A-Z list it always was. The **Table** is unchanged - it can already filter and sort by type. ([review](Assets-Group-By-Type-PR-Review))

## QR Labels

Every asset can carry an **asset tag** (the number you write on kit — *LT0001*) and a printable **QR label**. Print one from the asset, or **Ctrl/Shift-click** several in the list and print a batch onto standard label stock — straight from the browser, with no PDF step, and with the codes generated inside your own install rather than by an outside service.

Scanning a label with any phone camera opens a **phone-shaped page** for that asset — what it is, who has it, serial, warranty, last seen — and lets you **change its status and location on the spot**, which turns an asset audit into something you do while walking round rather than something you write down and type up afterwards.

**Asset tags by asset type** *(after 5.19.0, [discussion #521](https://github.com/edmozley/freeitsm/discussions/521))* - give each asset type a **Tag code** (Assets → Settings → Asset types: PC for Computers, SVR for Servers) and put **{TYPE}** in the tag format (Assets → Settings → Asset tags): `{TYPE}{YY}{####}` gives **PC260001**, **SVR260001**. Set **Count** to *Each asset type counts on its own*, and **Restart the count** to *Every year* so 2027 starts again at PC270001. Two types with the same code (Laptop and Desktop both PC) share one run of numbers; a type with no code uses the first three letters of its name. With {TYPE} in the format, an asset that arrives with no type (Intune creates them untyped) **waits for its tag** and gets it the moment its type is set - never a half-filled tag.

![Asset tags by type](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/asset-tags-by-type.png)

**Asset tags are unique per company**, so two companies on one install can each run their own LT0001. For durable labels there's a **CSV export for a print house**, and for companies that buy pre-printed sequential tags there's **Assets → Assign tags**: scan the manufacturer's serial, scan the tag, save, repeat.

**See the dedicated [QR asset labels](Asset-QR-Labels) page** for printing, scanning and both tagging directions — plus the [Developer Guide](Asset-QR-Labels-Developer-Guide) for why the code encodes neither the tag nor the asset id, and why per-company uniqueness cannot be a unique index.

## Check-In / Check-Out

Assigning a user to an asset records a **check-out** (with an optional expected return date shown as *"Due back"*); removing them records a **check-in**. A **Custody** button on the asset opens the full check-out/check-in trail — who held it, when, the due-back date, and which analyst actioned it — stored in `asset_checkout_log`.

## Which company an asset belongs to

On a multi-company install, **Key info** shows the asset's **Company**, and changing it moves the asset. **Add asset** asks which company it is for. See [Moving an asset between companies](Moving-an-Asset-Between-Companies).

## Retired assets (4.5.0)

Kit that has left the estate - disposed of, decommissioned, or transferred to another organisation - stays on record but stops counting as an active asset. Asked for by a supporter of the project in public-sector IT, where equipment no longer in use is handed to another institution with a list of what went and when.

- **Choose what "retired" is called.** Under **Settings → Asset statuses**, edit a status (*Retired*, *Disposed*, *Transferred* - whatever you use) and tick **Retired - assets in this status have left the estate**. Off for every status by default, so nothing changes on upgrade. Ticking it on a status already in use retires the assets in it from that moment; unticking brings them back.
- **Retire an asset** by giving it that status - from its panel, the right-click menu, the scanner, bulk stocktake, an import or the REST API. It is stamped with the date, and a **reason** can be typed into the banner on its panel (*Transferred to the Ministry of Education*). Give it an ordinary status again and the date and reason are cleared.
- **Out of the estate.** A retired asset leaves the asset list, the Table, the dashboard widgets (unless a widget is filtered to a retired status), Watchtower's counts, warranty and lease alerts, the warranty calendar, the warranty workflow trigger, and the Report Pack asset figures.
- **Still a record.** **Show retired** above the list (and on the Table, remembered in your browser) brings them back with a *Retired* marker. A link to a retired asset - from a ticket, a search, the address bar - still opens it. The Table's **Retired on** and **Reason** columns export to CSV or PDF: the list to send with a transfer. The Report Pack block **Retired assets** lists those retired in a period, with serial number, type, date and reason.
- **Devices that still report.** A retired machine that the inventory agent or Intune still sees is **recognised** - matched as before, so no duplicate is created - but its record is **not changed**: no new hardware details, software, drives or devices, and no rename. Only *last seen* moves, so a retired machine still on the network shows up.
- **REST API.** `GET /assets` leaves retired assets out by default; `?retired=include` returns every asset and `?retired=only` just the retired ones. Each asset carries `retired_at` and `retired_reason`.

How it is built: `includes/asset_retirement.php` - `assets.retired_datetime` is the one answer to *is it retired?*, set and cleared by `AssetsService` with the status, and every list, count and alert asks `assetNotRetiredSql()`. Tests: `tests/asset-retirement.php`.

## Location, Procurement & Warranty

Each asset can be placed in the physical location hierarchy (kept on [System → Locations](Locations) since 5.3.0, and still editable under **Settings → Locations** below; on a multi-company install a location can be [shared by every company](Shared-Asset-Locations)) and carry **purchase date, cost, supplier, order number and warranty expiry** — all editable inline on the detail panel and shown in the table view. Every change is logged to asset history.

**Supplier is normalised** — it's a dropdown of suppliers from the shared registry, chosen in **Settings → Suppliers** (see below), not free text.

### Net or gross purchase cost (5.7.0)

*([#403](https://github.com/edmozley/freeitsm/issues/403), asked by @Dr4inder.)* Under the **Purchase cost** on an asset's **Financial** tab sits a choice: **Net (excl. tax)**, **Gross (incl. tax)** or **Not specified**. It says whether the amount includes VAT or sales tax, so `1,000.00` net and `1,190.00` gross can never be mixed up without anyone noticing.

- **Every amount entered before 5.7.0 shows Not specified.** Its basis cannot be guessed, so nothing is assumed - pick one when you know.
- **Changing it never changes the amount.** It is a label on the number, not a tax calculation.
- It goes everywhere the cost goes: a **Cost basis** column in the [table view](#table-view-tablephp) (and so in its CSV export), the CSV **import** (a column called *Cost basis*, *Tax basis* or *Net/Gross*, with the values `net` or `gross`), the asset **history**, and the REST API as `purchase_cost_basis`. When two assets are merged, the basis moves only together with the cost it describes.
- A value other than net or gross - in an import or over the API - is refused, never guessed.

*Decided (19 Nov 2026):* one amount with a basis, rather than storing both net and gross, as the issue suggested: no tax rates to keep up to date, and nothing ever recalculated behind your back.

## Missing information (5.8.0)

Each asset type can say which fields its assets should have filled in eventually - purchase date, supplier, cost centre and so on - and **Assets → Missing information** lists every asset still lacking one, naming the field. Nothing is ever refused. See [Missing information](Asset-Missing-Information).

## Consumables (5.8.0)

**Assets → Consumables** keeps count of the things you count rather than track one by one - toner, paper, mice, RAM - with stock levels, issuing against tickets, low-stock alerts, a reorder form and stock takes. See [Consumables](Consumables).

## Table View (`table.php`)

Full-screen spreadsheet-style alternative to the split-pane Assets tab. Built for power users who want to slice, sort and export the estate rather than drill into one asset at a time. Reachable from the **Table** button in the module nav (between Assets and Dashboard).

The **Table** view supports [saved views](Saved-Table-Views): save the columns, sort and filters under a name, share it with a team or everyone, and set one as the view the table opens with.

**Sort, search and filter**

- **Click a column header** to sort — cycles ascending → descending → ascending. Active sort column's arrow highlights in blue.
- **Funnel icon on each header** opens an Excel-style dropdown listing the distinct values in that column with row counts and an inline search box. Untick a value to hide rows that have it; tick again to show. *Select all* and *Clear* shortcuts at the top.
- **Cascading filters** — the distinct-values list for one column is narrowed by whatever other column filters are active, so the dropdown only shows values that actually appear in the rows still visible (matching Excel's behaviour exactly).
- **Global search box** at the top matches the typed term as a substring across every *visible* column (so hiding a column also takes it out of search scope).
- **Reset** button clears every filter, the search box and the sort in one click.

**Customise columns**

The default visible set is Hostname, Type, Status, Manufacturer, Model, OS, Assigned users and Last seen. Click the **Columns** button on the toolbar to open a drawer with:

- A checkbox per column for show/hide.
- Drag handles (⋮⋮) to reorder. Drag-reorder also works directly on the table headers themselves.

The available hidden-by-default columns include Feature release, Build, Service tag, CPU, CPU speed, Memory, BIOS and First seen. **CPU speed** and **Memory** show GHz and GB *(PR #520)*, but still sort by the number underneath, so 16 GB sorts below 32 GB. **Visible columns, column order and sort direction persist per analyst** — saved against the account via `user_preferences` (key: `asset_table_v1`) so the layout follows the user across browsers. Search and active filters are deliberately *transient* session state.

**Export**

- **CSV** — UTF-8 with a byte-order mark so Excel opens it cleanly; embedded commas, quotes and newlines properly escaped. Exports the current view (visible columns, after filters / search / sort).
- **PDF** — landscape A4, blue header band, company logo on the top left, "{visible} of {total} — {timestamp}" subhead. Text is selectable (not a rasterised screenshot) because it's generated with FreeITSM's shared PDF writer (PDFKit and bundled Noto fonts since #254, with the same `autoTable` tables jsPDF gave before), the same approach the morning-checks module uses.

**Click-through** — click any row to jump to that asset's detail in the split-pane view.

**Extensibility**

The whole feature is driven by a single `COLUMNS` catalogue at the top of `assets/js/asset-table.js`. Adding a future asset field is two lines (append to that array, ensure `api/assets/get_assets.php` returns the field) and sort, filter, search, CSV and PDF will all pick it up automatically — no per-column wiring.

**Design decision: client-side**

All filtering / sorting / searching happens in JS against the data loaded once from `get_assets.php`. We chose this over server-side AJAX after debating it: at FreeITSM's realistic scale (< 10k assets per install), instant filter / sort beats round-tripping the server per keystroke, and the Excel-style per-column distinct-values filter is much cleaner against an in-memory dataset. If a customer ever lands with 20k+ assets and the page feels sluggish we'd add server-side mode then, triggered automatically by row count rather than as an admin-facing toggle.

## Servers Tab (`servers/`)

Virtual machine inventory synced from the VMware vCenter REST API and, since 3.1.0, from any number of **[Proxmox VE](Proxmox-VE)** and **[VMware Cloud Director](VMware-Cloud-Director)** servers ([PR #167](https://github.com/edmozley/freeitsm/pull/167)). A **Source** column says which; **Sync hypervisors** syncs them all. How it works: [Proxmox and Cloud Director — Developer Guide](Proxmox-and-Cloud-Director-Developer-Guide).

- Displays VM name, guest OS, IP, host, cluster, CPU, memory, disk, and the VM's **asset**
- Clickable rows open a detail modal with the **raw vCenter JSON** for that VM
- Stores all API response data in `servers.raw_data` so future fields can be surfaced without re-syncing

**Sync flow**

1. The settings page stores the vCenter credentials (encrypted at rest)
2. `api/assets/get_vcenter.php` authenticates with the vCenter REST API
3. Fetches hosts, clusters, and VMs — including guest identity and filesystems
4. Builds host / cluster maps by querying the VMs per host and per cluster
5. Stores everything, including the raw JSON, in the `servers` table

### Virtual machines as assets (#607)

Tick VMs on the Servers page and press **Create assets** to turn them into assets, or link them to the asset that already has their name. The asset gets a **Virtual machine** tab read live from its source, and when a VM disappears from its source the asset says so and offers **Retire** - never automatically. **Assets → Settings → Virtual machines** can do it for every new VM after each sync (off by default). Full guide: [Virtual machines as assets](Virtual-Machines-As-Assets) · how it is built: [VM assets - Developer Guide](VM-Assets-Developer-Guide).

### Testing the vCenter connection (5.12.0)

*([#445](https://github.com/edmozley/freeitsm/issues/445))* **Settings → vCenter → Test** checks the connection before you save it, one step at a time, and stops at the first one that fails so the first red line is the one to fix:

| Step | What it checks | When it fails, it tells you |
|---|---|---|
| **Address** | What is in the box is a server name. A pasted `https://vc.example.com/ui/` is cut back to `vc.example.com` (a warning) | Type the name or IP address only |
| **Name lookup** | The name resolves **from the FreeITSM server** | Check the spelling, or use the IP address |
| **Connection** | Port 443 (or the port you typed) answers | A firewall is probably in the way |
| **Certificate** | The certificate is trusted, and whose it is | vCenter's own authority (VMCA) is not trusted yet - where to download its root certificate (`https://<vcenter>/certs/download.zip`) and how to point `curl.cainfo` at a bundle that holds it |
| **vCenter API** | The `/api` the sync uses (vSphere 7.0 Update 2 or later), or only the older `/rest` | vCenter needs updating before it can sync |
| **Sign in** | The user name and password | Use the `user@domain` form, e.g. `administrator@vsphere.local` |
| **Version** | Product, version and build (a warning only - the sync does not need it) | The user may not read the appliance's details |
| **Inventory** | Hosts, clusters, datastores and VMs the user can see, with totals (VMs, running, vCPUs, memory, storage) | A user who sees no VMs needs the Read-only role on the whole vCenter, with *Propagate to children* |
| **Sign out** | The test leaves no session open on vCenter | - |

Each step has a **Response** link that shows the requests it made - method, address, status, time, headers and the start of vCenter's answer. **Copy** puts the whole result on the clipboard for a support request. The password, the `Authorization` header and vCenter's session id are always shown as *(hidden)*.

- **The test writes nothing**, in vCenter or in FreeITSM.
- **It tests what is in the form**, saved or not. An empty password means the saved one, but **only for the saved server and user**: change either and the test asks for the password. **Save** has the same rule since 5.12.0 - changing the server or the user needs the password typed again, so a saved password is never sent to an address it was not typed for.
- **A pasted address also works for the sync now.** Before 5.12.0 the sync put `https://` in front of whatever was saved, so a pasted `https://vc.example.com` became `https://https://vc.example.com` and failed on a name lookup for a host called *https*.

How it works: `includes/vcenter_diagnose.php` (`vcenterDiagnose()`, `vcenterNormaliseServer()`, `vcenterBaseUrl()`), called by `api/assets/test_vcenter.php`. Test: `tests/vcenter-connection-test.php` runs a stand-in vCenter over real HTTPS with a throwaway certificate authority - one like vSphere 8, one with only `/rest` - and checks every failure above, and that no password or session id ever appears in a result.

**Hyper-V and Failover Clusters** (#199) are pushed by a read-only collector instead of synced: the page shows when each connection last reported (On time, Late, Overdue), the hosts and clusters, and which VMs are highly available. Since 5.4.0 ([PR #351](Hyper-V-Cluster-Shared-Volumes-PR-Review)) it also lists each cluster's **Cluster Shared Volumes** - path, filesystem, state, coordinator, total / free / used - when the collector runs with `-IncludeStorage`, and says *No report for N hours* when a collector goes quiet, with one notification to the people who manage Hyper-V. See [Hyper-V and Failover Cluster discovery](Hyper-V-Discovery#cluster-shared-volumes).

The **Hosts** and **Clusters** cards count every source and open a tree of clusters and their hosts, with the VMs on each; clicking a host filters the table to its VMs. Hosts are Hyper-V's own host records, Proxmox nodes, and the distinct ESXi hosts named on vCenter VMs (its sync records hosts only there). Cloud Director shows a tenant no hosts, so its virtual data centres are listed and never counted as clusters. Built by `serversEstate()` in `api/assets/get_servers.php`. Before #2631 the Hosts card counted only VMs whose guest OS was "VMware ESXi", so it nearly always read 0, and Clusters counted Cloud Director data centres.

## Dashboard (`dashboard/`)

Per-analyst customisable Chart.js dashboard.

- 13 pre-built widgets (bar, pie, doughnut) covering OS, manufacturer, model, memory, GPU, TPM, BitLocker, etc.
- Each analyst picks widgets for their own dashboard
- Status filtering on supported widgets
- Drag-and-drop reordering

## Intune Integration

Pulls all managed devices from **Microsoft Intune** (via Microsoft Graph `/deviceManagement/managedDevices`) into the `intune_devices` table and links them to `assets` by hostname. Unknown hostnames auto-create stub assets so nothing is dropped.

**Where it is set up** *(5.4.0, [PR #352](Microsoft-365-Integrations-PR-Review))*: **System → Integrations → Microsoft 365 → Intune**, beside Entra ID - it was Assets → Settings → Intune, and that tab is now a link there (old links redirect). It has two halves: **Connection** (tenant, app, secret) and **Import**, with three tabs - **Devices** (company, renaming, primary users, the device sync), **Asset types** (the mapping) and **Software** (batch size, the software sync, the freshness chart, the jobs). Nothing about the settings changed. **Asset managers keep it:** an analyst with Assets and *Configure the Intune connection* may open the Intune pages, even though the rest of System is administrators-only. See [System → Integrations → Microsoft 365](System#microsoft-365-systemintegrationsmicrosoft365).

- The asset detail panel shows an extra **Intune** tab when a device matches
- Sync runs as a **background worker** with a live progress bar on the Import page
- Reporting → Intune Dashboard provides curated analytics on top of this data
- **Holders from Intune** *(4.8.0, [PR #236](https://github.com/edmozley/freeitsm/pull/236) by [vsc55](https://github.com/vsc55))*: switch on **Assign assets to their primary user in Intune** under **System → Integrations → Microsoft 365 → Intune → Import → Devices** (Assets → Settings → Intune before 5.4.0), and at each sync every linked asset **nobody holds** is given to its device's primary user. Since 5.3.0 ([PR #334](https://github.com/edmozley/freeitsm/pull/334)) this also runs at the end of every **Entra import**, so a new starter's laptop is assigned as soon as they are imported, whichever of the two syncs runs first. The match is exact - by the Entra object id that both Intune and the [Entra import](Importing-People-from-Entra-ID#laptops-from-intune) carry - never by name or email, so it needs people imported from Entra ID. An asset that already has a holder is never changed, nothing is ever unassigned, and leavers, retired assets, a person in another company and an asset two devices disagree about are skipped. The sync's message says how many were assigned. Off until you switch it on. ([Internals](Asset-Reconciliation-Developer-Guide#6b-%EF%B8%8F-holders-from-intune--intuneassignprimaryusers) · [review](Intune-Primary-User-PR-Review))
- **Who had a device before, and following a handover** *(5.3.0, [PR #338](https://github.com/edmozley/freeitsm/pull/338) by [vsc55](https://github.com/vsc55))*: every sync now keeps a **Primary user history** for each device - who Intune named, when, and what FreeITSM did about it - shown on the asset's **Intune** tab. The tab also says when Intune's primary user is not the asset's holder. Switch on **Follow changes of primary user** (on top of *Assign assets to their primary user*; off by default) and, when a laptop is handed on in Intune, its asset moves to the new person at the next sync - recorded in the custody trail like any handover. **Only an asset Intune itself gave to somebody is ever moved.** A holder chosen in FreeITSM, or through the API, stays where it is; so does an asset whose new person is a leaver, in another company, not imported from Entra ID, or whose devices disagree. **System → Maintenance → Assets whose Intune user differs** lists every asset where the two disagree, to decide by hand. Needs Database Verification after upgrading. ([Internals](Asset-Reconciliation-Developer-Guide#6c-%EF%B8%8F-primary-user-history-and-following---intunefollowprimaryusers) · [review](Intune-User-History-PR-Review))
- **Asset types from Intune** *(5.3.0, [PR #339](https://github.com/edmozley/freeitsm/pull/339))*: Intune says what each device is - laptop, desktop or workstation, server, phone, tablet, other mobile. Under **System → Integrations → Microsoft 365 → Intune → Import → Asset types** (Assets → Settings → Intune before 5.4.0), choose one of your own asset types for each kind, and every Intune asset **with no type** gets the type for its kind at the next sync (in its history). A type somebody chose is never changed, and an asset whose devices disagree gets nothing. When Intune does not know, only iOS, iPadOS and Android devices are told apart by their operating system - they get *Other mobile device*; a computer is never guessed. A type whose name matches a kind (*Laptop*, *Portátil*, *Phones*...) is suggested beside it - press **Use**, then **Save**. **Create** gives every kind still set to *No type* the type it is known by, or a new one named after it, and saves. Nothing happens until you map a kind. ([Internals](Asset-Reconciliation-Developer-Guide#6d-%EF%B8%8F-asset-types-from-intune---intuneapplyassettypes) · [review](Intune-Asset-Type-PR-Review))
- **Only company devices** *(after 5.19.0, [#512](https://github.com/edmozley/freeitsm/issues/512))*: Intune holds every device enrolled in your tenant - including the phones and tablets people own themselves and enrol for email (BYOD). Under **System → Integrations → Microsoft 365 → Intune → Import → Devices**, **Devices to import** has a tick for **Company-owned**, **Personal** and **Owner not known**; untick Personal and only company-owned devices become assets. All three are ticked until you change them, so nothing changes on upgrade, and you cannot save with none ticked. **A device imported before that the filter now leaves out is never deleted**: its asset stays as it was, the sync stops updating it, and it is listed on **System → Maintenance → Assets whose Intune device is left out** to check - retire it, move it, or tick its kind again (the next sync then imports it again and it leaves the list). Its **Intune** tab says so in a band above the details. Needs Database Verification after upgrading for that list; until then new devices are still kept out. ([Internals and why it works this way](Asset-Reconciliation-Developer-Guide#6e-%EF%B8%8F-only-some-devices---the-intune-import-filter-gh-512))

| Before | After |
|---|---|
| ![Before: no choice of devices](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/512-before.png) | ![After: Devices to import - Company-owned ticked, Personal and Owner not known unticked](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/512-after.png) |

![System → Maintenance → Assets whose Intune device is left out](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/512-maintenance.png)

- **The syncs run on their own** *(5.3.0, [PR #344](https://github.com/edmozley/freeitsm/pull/344))*: once the [built-in scheduler](Scheduled-Tasks) is running, the device sync runs every 6 hours and the software sync once a day - reading batch after batch until every device has been read, rather than one batch per press. Change when in **Reporting → System logs → [Background jobs](Background-Jobs)** (*Intune device sync*, *Intune software sync*), where **Run now** starts either at once. The Intune Import page says when each last ran there and how it went; **Sync** and **Sync software** still work and are never run at the same time as a scheduled sync. ([review](Intune-Scheduled-Syncs-PR-Review))
- **Why a device's software could not be read** *(6.3.0)*: click a software sync run in [Background jobs](Background-Jobs#failed-items-630) - **Failed items** lists each device that failed in that run with Microsoft Graph's reason; Docker's log has the first 50 too.

## PowerShell Inventory Agent

`scripts/Invoke-AssetInventory.ps1` runs on Windows machines and posts to two external API endpoints:

- `api/external/system-info/submit/` — hardware, disks, network, GPU, TPM, BitLocker, installed software
- `api/external/device-manager/submit/` — Windows Device Manager devices (category, name, driver manufacturer, driver version, status), displayed grouped by device class on the asset detail screen. Since PR #519 the agent sends the hardware people ask about and every device with a problem, not all of Device Manager (`-AllDevices` sends everything); it also sends one entry per program name, and runtimes such as the Visual C++ redistributables, .NET runtimes and WebView2 are kept with the **Components** on the Software tab - see [The inventory agent](Inventory-Agent#which-devices-it-sends-pr-519)

Both endpoints authenticate with an API key generated at **Software → Settings → API Keys**.

**See [The inventory agent](Inventory-Agent)** for running it, rolling it out as a scheduled task, what it collects, and what to do when FreeITSM is behind a self-signed certificate.

**Might two records be one machine?** Two assets sharing a serial, a reused name, or a device a tool reported that matches nothing wait in **Settings → Review** to be merged, marked different or ignored - with corrected names and models protected from being overwritten, and one name per maker - see [Asset review](Asset-Review).

**What is plugged into what?** The **Connected** tab records a monitor on a computer or a phone in a dock, from both ends, confirmed by a person or observed by a tool - see [Connected assets](Connected-Assets).

**How fresh is each list?** Since 3.15.0 every asset says, above Storage, Devices and Software and in an **Inventory sources** panel on Key info, which tool reported each list, when, and whether the last attempt worked - see [Inventory freshness](Inventory-Freshness).

**Which configuration item is it?** The **Configuration item** card on Key info links the asset to its CI in the CMDB - the same piece of equipment - and shows what would be affected if it failed. See [Linking an asset to its configuration item](Asset-CI-Link).

## Is this asset still reporting?

Every agent report stamps **First seen** and **Last seen** on the asset - and so does the Intune sync, from each device's last check-in in Intune (it only ever moves Last seen forward, so a newer agent report is kept; [#436](Issue-436-Intune-Last-Seen-Not-Updating)) - and both are shown on the **Key info** tab alongside how long ago that was — *"20.08.2026 16:29 · 21 days ago"*, in your own timezone. Once a machine has gone more than **seven days** without reporting the relative phrase turns amber, which is the same seven days the Watchtower dashboard counts as *"not seen"*.

An asset that no agent will ever report — a television, a SIM card, anything added by hand — says **Never reported** rather than showing a blank, so the two cases are distinguishable at a glance.

**Last seen** is also a column in the [Table view](#table-view-tablephp), visible by default and sortable; sort it ascending and the machines that stopped reporting come to the top. **First seen** is available in the column picker.

From the Watchtower **Assets** card, the *"N assets not seen in 7+ days"* line is a link: it opens the asset table filtered to exactly those machines, with a banner saying so and a **Show all** link back out.

## Drives

The **Storage** section of an asset's Key info tab lists two things:

- the **volumes** — C:, D:, their labels, how full they are
- the **Drives** underneath them — the physical disks, each with its model, **serial number**, capacity, media type and interface

They are separate because one drive can carry several volumes and one volume can span several drives. The serial is the useful part: it is what a warranty claim and a disposal certificate both ask for, and nothing else in FreeITSM records it. A drive that reports no serial — common with USB enclosures and virtual disks — says **No serial reported**.

The Drives panel is hidden entirely on an asset that has none, so a hand-entered asset does not carry an empty section around. Drives need **System → Database Verification** to have been run on this version; until then the rest of the agent's report still lands normally.

Also available over the API as `GET /api/v1/assets/{id}/physical-disks`.

### Hiding drives you don't want to see

Windows reports mounted virtual disks through the same class as real hardware, so most machines carry a ~31 MB **Microsoft Virtual Disk** beside their actual drive. One is a curiosity; six hundred is a panel nobody reads.

Hover a drive card and press **Hide**. The dialog offers to take the rest with it — *"Also hide the other 49 drives like this, across every asset"* — with the count worked out live and scoped to the companies you can see. A **Show hidden (n)** link appears in the Drives header whenever something is being withheld.

Hiding is a display choice. The drive stays in the database and stays in the REST API; all that changes is whether the asset screen draws it.

**Rules describe the drive, not the row.** A rule matches on the model *and* the exact size, and there are no wildcards — a drive with the same model at a different size stays visible until you hide that one as well. That is deliberate: a rule tuned to the data in front of you behaves unpredictably on data nobody has seen yet. It also has to work this way, because the inventory agent deletes and reinserts every drive row on every report, so anything remembered against a row would be forgotten by the next run.

**Show** is broader than **Hide**: it clears every rule that could be hiding that drive, estate-wide ones included. The dialog tells you when that is about to bring other drives back before you confirm.

## Tickets raised against an asset

Every asset has a **Tickets** tab listing what has been reported against it — open first, then history. It is populated by linking equipment to a ticket, from the ticket's **Affected equipment** section or by a requester choosing their own device in the portal. See **[Linking equipment to tickets](Linking-Equipment-to-Tickets)**.

**Which assets cause the most work?** *(5.2.x, [#310](https://github.com/edmozley/freeitsm/issues/310))* The **Table** has a **Tickets** column - how many tickets name each asset - and an **Open tickets** column under **Columns**. Sort by either to bring the busiest assets to the top; filter or sort by **Model** to see the models that cause the most. Both count only tickets you could open (your companies and departments), never one in the trash, and are blank for someone without Tickets. For a period, use the Report Packs **Assets** blocks (most tickets, by model).

## Settings

- **vCenter**: server URL, username, password (all encrypted at rest), and **Test** — see [Testing the vCenter connection](#testing-the-vcenter-connection-5120)
- **Intune**: since 5.4.0 a link to **System → Integrations → Microsoft 365 → Intune**, where it is set up now - **Connection** (tenant ID, client ID, client secret, sensitive values encrypted) and **Import** (Devices, Asset types, Software, with the **Sync** buttons). Both Intune syncs also run on a schedule (see [Intune Integration](#intune-integration))
- **Warranty alerts**: choose where to surface assets whose warranty has expired or is expiring within a configurable number of days — a red card on the Watchtower dashboard, events on the [Calendar](Calendar) (auto-synced into a *"Warranty"* category), both, or off. Calendar events are regenerated whenever a warranty date changes or the setting is saved, so they stay in step without a cron job
- **Suppliers**: the asset supplier is normalised against the shared `suppliers` registry (the same one the [Contracts](Contracts) module uses) via a `supplies_assets` flag. The tab searches the registry and toggles which suppliers are *available for assets*, and can quick-add a new supplier by name (creating a minimal registry row you can flesh out later in Contracts). Only flagged, active suppliers appear in the asset supplier dropdown
- **Locations**: since 5.3.0 ([#311](https://github.com/edmozley/freeitsm/issues/311)) the list also lives on [System → Locations](Locations), because forms use it too; this tab edits the same list (same editor, `assets/js/locations-tree.js`) for asset managers who are not administrators, with a note saying so. Build an arbitrary-depth physical location hierarchy (adjacency-list tree in `asset_locations`) — nest as deep or shallow as you like and each branch is independent (e.g. `UK › London › Office 1` alongside a flat `Datacentre`). Add a sub-location from any node, rename, re-parent (with cycle protection), collapse/expand branches, and delete (blocked while a location still has children). On a multi-company install, someone with access to every company can mark a location **Shared with every company** - see [Shared asset locations](Shared-Asset-Locations)

## Help

Interactive guide at `asset-management/help.php` covering asset overview, detail screen, inventory script deployment, collected data, server management, and dashboard widgets.

## Key Tables

| Table | Purpose |
|-------|---------|
| `assets` | Core asset record (incl. `asset_tag` + `qr_token` — see [QR asset labels](Asset-QR-Labels)) |
| `user_assets` | Many-to-many user assignments |
| `servers` | vCenter-synced VM inventory (incl. `raw_data` JSON) |
| `intune_devices` | Intune-synced managed devices (`chassis_type` since 5.3.0) |
| `intune_device_user_history` | Every primary user Intune has named for a device, and what FreeITSM did about each (5.3.0) |
| `asset_disks`, `asset_network_adapters` | Inventory detail tables |
| `asset_physical_disks` | The physical drives behind the volumes — model, serial, capacity, media type, interface |
| `asset_disk_hide_rules` | Drives you have chosen not to display; matched on model + exact size, never on a disk row id |
| `asset_software`, `software_inventory` | Installed software |
| `asset_devices` | Windows Device Manager enumeration |
| `asset_checkout_log` | Check-out / check-in custody trail |
| `asset_locations` | Physical location hierarchy (adjacency-list tree) |
| `suppliers` | Shared supplier registry (with Contracts); `supplies_assets` flags availability for assets |

---

## Asking AI about assets

Through [Talk](Talk) or an AI assistant connected through MCP *(after 6.1.0)*:

- **"Who has LT0001?"**, **"Tell me about LAPTOP-042"** - `asset_summary`: by hostname, asset tag or service tag (an exact match wins). Type, status, company, location, make and model, operating system, who holds it and when it is due back, last seen and last user, purchase, warranty and lease dates, the supplier, its configuration item and the software found on it.
- **"What warranties run out this quarter?"**, **"Which leased laptops are due back?"** - `warranty_expiring`: assets still in service whose warranty or lease ends in the next 30 days (or as many as you ask), with who holds each.

Unlike the War Room's `asset_lookup`, both work for a key limited to some companies.

The tools only read, and answer as the person asking: only what they could open on screen, in their companies. See [Talk](Talk) and [MCP server](MCP-Server); which tools Talk and Warbot may use is chosen on [System → AI tools](AI-Tools-Settings).

## On a phone

Assets is mobile-friendly — the list, the asset itself, the Devices/Software tabs, the History and Custody trails, and the table view, dashboard, settings and Servers pages. See **[Mobile: Assets](Mobile-Friendly-Assets)**.

## Right-click an asset

Right-clicking any asset in the list opens a menu of the things most often done to one piece of equipment, without opening it:

- **Status**, **Type** and **Location** — submenus of everything configured, with a **tick against the current value**, so the menu says what it *is* as well as what it could be
- **Add to a contract** — the picker from [Equipment covered by a contract](Linking-Equipment-to-Contracts)
- **Assign to somebody**
- **Print label**
- **Copy asset tag** / **Copy serial number** — shown only when the asset has one

> 🔑 **Right-clicking selects the asset first**, so the detail panel and the menu can never disagree about which machine is being changed.

Every entry goes through the same endpoints the detail panel uses, so validation, the audit trail and the warranty-calendar sync come with them rather than being reimplemented. The menu itself reuses `.ticket-context-menu` from `inbox.css`, which this page already loads.
