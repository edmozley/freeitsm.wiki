# Assets

**Folder**: `asset-management/`
**Colour**: Green `#107c10`

IT asset management with VMware vCenter and Microsoft Intune integration. Tracks the estate from physical and virtual machines down to user-asset assignments.

## Assets Tab

Searchable asset list with user assignments (many-to-many — one machine can have multiple users, one user can be assigned to multiple machines). Asset detail panel shows hardware specs, network adapters, disks, GPU, TPM, BitLocker state, installed software, and (when matched) Intune device data.

## Table View (`table.php`)

Full-screen spreadsheet-style alternative to the split-pane Assets tab. Built for power users who want to slice, sort and export the estate rather than drill into one asset at a time. Reachable from the **Table** button in the module nav (between Assets and Dashboard).

**Sort, search and filter**

- **Click a column header** to sort — cycles ascending → descending → ascending. Active sort column's arrow highlights in blue.
- **Funnel icon on each header** opens an Excel-style dropdown listing the distinct values in that column with row counts and an inline search box. Untick a value to hide rows that have it; tick again to show. *Select all* and *Clear* shortcuts at the top.
- **Cascading filters** — the distinct-values list for one column is narrowed by whatever other column filters are active, so the dropdown only shows values that actually appear in the rows still visible (matching Excel's behaviour exactly).
- **Global search box** at the top matches the typed term as a substring across every *visible* column (so hiding a column also takes it out of search scope).
- **Reset** button clears every filter, the search box and the sort in one click.

**Customise columns**

The default visible set is Hostname, Type, Status, Manufacturer, Model, OS and Assigned users. Click the **Columns** button on the toolbar to open a drawer with:

- A checkbox per column for show/hide.
- Drag handles (⋮⋮) to reorder. Drag-reorder also works directly on the table headers themselves.

The available hidden-by-default columns include Feature release, Build, Service tag, CPU, CPU speed, Memory and BIOS. **Visible columns, column order and sort direction persist per analyst** — saved against the account via `user_preferences` (key: `asset_table_v1`) so the layout follows the user across browsers. Search and active filters are deliberately *transient* session state.

**Export**

- **CSV** — UTF-8 with a byte-order mark so Excel opens it cleanly; embedded commas, quotes and newlines properly escaped. Exports the current view (visible columns, after filters / search / sort).
- **PDF** — landscape A4, blue header band, company logo on the top left, "{visible} of {total} — {timestamp}" subhead. Text is selectable (not a rasterised screenshot) because it's generated with jsPDF + autotable, the same library and approach the morning-checks module uses.

**Extensibility**

The whole feature is driven by a single `COLUMNS` catalogue at the top of `assets/js/asset-table.js`. Adding a future asset field is two lines (append to that array, ensure `api/assets/get_assets.php` returns the field) and sort, filter, search, CSV and PDF will all pick it up automatically — no per-column wiring.

**Design decision: client-side**

All filtering / sorting / searching happens in JS against the data loaded once from `get_assets.php`. We chose this over server-side AJAX after debating it: at FreeITSM's realistic scale (< 10k assets per install), instant filter / sort beats round-tripping the server per keystroke, and the Excel-style per-column distinct-values filter is much cleaner against an in-memory dataset. If a customer ever lands with 20k+ assets and the page feels sluggish we'd add server-side mode then, triggered automatically by row count rather than as an admin-facing toggle.

## Servers Tab (`servers/`)

Virtual machine inventory synced from the VMware vCenter REST API.

- Displays VM name, guest OS, IP, host, cluster, CPU, memory, disk
- Clickable rows open a detail modal with the **raw vCenter JSON** for that VM
- Stores all API response data in `servers.raw_data` so future fields can be surfaced without re-syncing

## Dashboard (`dashboard/`)

Per-analyst customisable Chart.js dashboard.

- 13 pre-built widgets (bar, pie, doughnut) covering OS, manufacturer, model, memory, GPU, TPM, BitLocker, etc.
- Each analyst picks widgets for their own dashboard
- Status filtering on supported widgets
- Drag-and-drop reordering

## Intune Integration

Pulls all managed devices from **Microsoft Intune** (via Microsoft Graph `/deviceManagement/managedDevices`) into the `intune_devices` table and links them to `assets` by hostname. Unknown hostnames auto-create stub assets so nothing is dropped.

- The asset detail panel shows an extra **Intune** tab when a device matches
- Sync runs as a **background worker** with a live progress bar in the settings page
- Reporting → Intune Dashboard provides curated analytics on top of this data

## PowerShell Inventory Agent

`scripts/Invoke-AssetInventory.ps1` runs on Windows machines and posts to two external API endpoints:

- `api/external/system-info/submit/` — hardware, disks, network, GPU, TPM, BitLocker, installed software
- `api/external/device-manager/submit/` — Windows Device Manager devices (category, name, driver, status)

Both endpoints authenticate with an API key generated at **Software → Settings → API Keys**.

## Settings

- **vCenter**: server URL, username, password (all encrypted at rest)
- **Microsoft Intune**: tenant ID, client ID, client secret, verify-SSL toggle (sensitive values encrypted)
- **Sync button**: kicks off the Intune device-import background worker

## Help

Interactive guide at `asset-management/help.php` covering asset overview, detail screen, inventory script deployment, collected data, server management, and dashboard widgets.

## Key Tables

| Table | Purpose |
|-------|---------|
| `assets` | Core asset record |
| `user_assets` | Many-to-many user assignments |
| `servers` | vCenter-synced VM inventory (incl. `raw_data` JSON) |
| `intune_devices` | Intune-synced managed devices |
| `asset_disks`, `asset_network_adapters` | Inventory detail tables |
| `asset_software`, `software_inventory` | Installed software |
| `asset_device_manager` | Windows Device Manager enumeration |
