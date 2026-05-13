# Assets

**Folder**: `asset-management/`
**Colour**: Green `#107c10`

IT asset management with VMware vCenter and Microsoft Intune integration. Tracks the estate from physical and virtual machines down to user-asset assignments.

## Assets Tab

Searchable asset list with user assignments (many-to-many — one machine can have multiple users, one user can be assigned to multiple machines). Asset detail panel shows hardware specs, network adapters, disks, GPU, TPM, BitLocker state, installed software, and (when matched) Intune device data.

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
