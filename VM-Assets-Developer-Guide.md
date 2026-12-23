# VM assets - Developer Guide

> Virtual machines → assets ([#607](https://github.com/edmozley/freeitsm/issues/607)). How to use it: [Virtual machines as assets](Virtual-Machines-As-Assets).

The Servers page lists VMs from four sources, and until #607 none of them was linked to an asset. This feature turns VMs into assets (or links them to the asset that already has their name), remembers which asset is which VM, shows the VM live on the asset, and notices when a VM has gone. Every rule lives in one service; the endpoint, the screens and the sync hooks only call it.

---

## Files

| | File | What it does |
|---|---|---|
| 🟢 | `includes/services/vm_assets.php` | `VmAssetsService` - plan, apply, the asset view, gone, retire, unlink, after-sync |
| 🟢 | `includes/servers_list.php` | `serversCollect()` and `serversParseKey()` - every source's VM rows in one shape (moved out of `get_servers.php`) |
| 🟢 | `api/assets/vm_assets.php` | The endpoint: `?gone=1`, `?asset_id=N`, POST `preview` / `create` / `retire` / `unlink` |
| 🟢 | `assets/js/vm-assets.js` | `VmAssets` - the Create assets dialog, the gone notice and list, the Retire dialog, the asset page's tab and notice |
| 🟢 | `tests/vm-assets.php` | 38 checks (see [Tests](#tests)) |
| 🟡 | `api/assets/get_servers.php` | Calls `serversCollect()`, then `VmAssetsService::annotate()` for the Asset column; adds `vm_assets_ready` |
| 🟡 | `asset-management/servers/index.php` | Tick boxes, the selection bar, the Asset column, the gone notice, Create asset in a VM's details, `?q=` |
| 🟡 | `asset-management/index.php` | Mounts the Virtual machine tab and the `#vmNotice`; `vm_link` in the History field keys |
| 🟡 | `asset-management/settings/index.php`, `manifest.php` | The **Virtual machines** tab (`Cap::ASSETS_VM_ASSETS`, four `vm_assets_*` settings) |
| 🟡 | `api/assets/get_vcenter.php`, `includes/proxmox_sync.php`, `includes/vcloud_sync.php`, `includes/services/virtual_estate.php` | The after-sync hook, one per source |
| 🟡 | `includes/services/asset_merge.php` | `asset_vm_links` follows a merge (`agent_only`: one link per asset) |
| 🟡 | `includes/analyst_lifecycle.php` | `asset_vm_links.linked_by_id` is history |
| 🟡 | `database/freeitsm.sql`, `includes/db_verify_schema.php`, `api/system/db_verify.php`, `includes/db_verify_indexes.php` | The table, its foreign key, its two unique keys |

---

## The table

```sql
CREATE TABLE IF NOT EXISTS `asset_vm_links` (
    `id`               INT NOT NULL AUTO_INCREMENT,
    `asset_id`         INT NOT NULL,
    `vm_key`           VARCHAR(191) NOT NULL,
    `source`           VARCHAR(20) NOT NULL,
    `vm_name`          VARCHAR(255) NULL,
    `linked_how`       VARCHAR(10) NOT NULL DEFAULT 'created',
    `linked_by_id`     INT NULL,
    `linked_datetime`  DATETIME NOT NULL,
    PRIMARY KEY (`id`),
    UNIQUE KEY `uq_asset_vm_links_vm` (`vm_key`),
    UNIQUE KEY `uq_asset_vm_links_asset` (`asset_id`),
    CONSTRAINT `fk_asset_vm_links_asset` FOREIGN KEY (`asset_id`) REFERENCES `assets` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

- **The two UNIQUE keys are the rule "one VM, one asset"**, enforced by the database as well as by `plan()`. A race (two people linking the same VM at once) ends in a duplicate-key error that `apply()` reports as *failed* for that VM.
- **`vm_name` is the name when linked.** It is what the asset shows once the source no longer lists the VM.
- **Nothing else about the VM is stored here.** The asset page reads the VM live (see [Reading a VM](#reading-a-vm-servers_listphp)).
- `linked_how`: `created` (a person made the asset), `matched` (a person's run linked an asset that already had the name), `auto` (the after-sync setting).

---

## One key for every source

Every Servers row already had a `vm_id` unique across all four sources. `serversParseKey()` turns it back into the source, connection and record:

```php
function serversParseKey(string $vmKey): array
{
    if (preg_match('/^(proxmox|vcloud|hyperv)-(\d+)-(.+)$/', $vmKey, $m)) {
        return ['source' => $m[1], 'key' => $vmKey, 'conn' => (int)$m[2], 'id' => $m[3]];
    }
    return ['source' => 'vcenter', 'key' => $vmKey, 'conn' => null, 'id' => $vmKey];
}
```

| Source | vm_key | Identity |
|---|---|---|
| vCenter | `vm-123` | vCenter's own VM id (one install-wide connection) |
| Proxmox | `proxmox-<connection>-<vmid>` | `proxmox_vms.vmid` |
| Cloud Director | `vcloud-<connection>-<uuid>` | `vcloud_vms.vm_uuid` |
| Hyper-V | `hyperv-<connection>-<VM Id>` | `virt_vms.external_id` |

**TRAP:** the connection is the **first number after the prefix**. A Cloud Director uuid and a Hyper-V VM Id both contain dashes, so splitting the whole key on `-` gives the wrong id.

**Why not `servers.id`?** vCenter's sync deletes and re-inserts rows, so a row number does not survive. The VM's own id does.

---

## Reading a VM (`servers_list.php`)

The code that built the Servers list was inline in `api/assets/get_servers.php`. It moved, unchanged, into `serversCollect(PDO $conn, ?int $analystId, ?string $onlyKey = null)`, so that four callers read a VM the same way:
- the page;
- `plan()`;
- the asset page;
- the after-sync hook.

The output was compared before and after the move on the Virtualisation demo (24 VMs from all four sources). It was identical, apart from one new field: Hyper-V rows now carry `tenant_id`.

- **`$analystId = null` means the system**, and gives every company's Hyper-V VMs. It is used by `forAsset()`, `gone()` and `afterSync()`. **TRAP:** the asset page reads the VM as the system, not as the analyst. A Hyper-V VM in a company other than the reader's *active* one is still this asset's VM, and the reader can open the asset.
- **`$onlyKey`** adds a `WHERE` to just the one source's query, so the asset page does not load every VM's `raw_data`.

---

## Plan, then apply

`plan()` writes nothing and returns one row per VM: `create`, `link`, `linked`, or `skip` with a `reason`. `apply()` **plans again on the server** and does what that plan says, so it never trusts a list of outcomes sent back by the browser.

The name match is the heart of it. The same name in the same company is the same asset. Only an exact name matches, and two candidates are never chosen between:

```php
            // An asset of this name in this company already: link it, unless it has a VM.
            $store = ($tenant !== null && $tenant === $default) ? null : $tenant;
            $m = $conn->prepare("SELECT id, hostname FROM assets WHERE hostname = ? AND tenant_id <=> ?");
            $m->execute([$name, $store]);
            $found = $m->fetchAll(PDO::FETCH_ASSOC);
            $claimed[$claimKey] = true;
            if (count($found) === 1) {
                if (isset($linkedAssets[(int)$found[0]['id']])) { $p['reason'] = 'asset_has_vm'; $out[] = $p; continue; }
                $p['outcome'] = 'link';
                $p['asset_id'] = (int)$found[0]['id'];
                $p['asset_name'] = (string)$found[0]['hostname'];
            } elseif (count($found) > 1) {
                $p['reason'] = 'ambiguous';   // two assets already share the name - never choose
            } else {
                $p['outcome'] = 'create';
            }
```

- **The Default company is stored as NULL** on assets, as everywhere in Assets, so `$store` normalises it before the `<=>` match.
- **`$claimed`** stops two VMs of one name in a single run from both becoming that name (`same_name`).
- **Skip reasons**, in the order they are checked:
  - `not_found` - gone since the page loaded;
  - `not_seen` - Hyper-V reports the VM not seen;
  - `linked`;
  - `no_company`;
  - `company_denied`;
  - `no_name`;
  - `name_too_long` - over 50, the `assets.hostname` limit;
  - `same_name`;
  - `lookup_wrong_company` - the type, status or location is not that company's, the same check as `create_asset.php`;
  - `asset_has_vm`;
  - `ambiguous`.

`apply()` creates through `AssetsService::createAsset()`, so these come for free:
- the duplicate-hostname refusal;
- asset tags;
- the `asset_created` history line;
- the retired stamp.

It also sends the workflow `asset created` event, as the New asset dialog does. Each asset is given:
- the VM's name;
- the type chosen (and the status and location, if chosen);
- *manufacturer* VMware, Proxmox or Microsoft;
- *model* `Virtual machine`;
- `memory` in bytes (the unit `assets.memory` uses);
- `operating_system`, when the guest OS fits in 50 characters.

One VM failing never stops the rest. It comes back as `failed`, with the reason.

---

## Gone - worked out live, never stored

```php
    public static function state(PDO $conn, array $link, ?array $vm): array
    {
        if ($vm !== null) {
            return !empty($vm['not_seen_since'])
                ? ['state' => 'gone', 'since' => (string)$vm['not_seen_since']]
                : ['state' => 'present', 'since' => null];
        }
        return ['state' => self::sourceExists($conn, (string)$link['vm_key']) ? 'gone' : 'source_missing', 'since' => null];
    }
```

- **vCenter, Proxmox and Cloud Director delete a VM's row** when a sync no longer sees it. Proxmox and Cloud Director first pass their own safety guards, which refuse to delete when far fewer VMs than usual were seen. So no row means gone.
- **Hyper-V marks `not_seen_since`**, which also gives the date.
- **`sourceExists()`** tells the two kinds of missing apart. For vCenter, the `vcenter_server` setting must be non-empty; for the others, the connection row must exist. A connection that was **taken away** is `source_missing`: never "gone", never offered for retirement. Removing a Proxmox server from Settings is not evidence that every VM on it was deleted.
- **Not stored, on purpose.** A stored "gone since" would need writing from four sync paths, and could disagree with the source. The cost is that vCenter, Proxmox and Cloud Director cannot say *when* the VM went, so the list says *At a sync after* the link date.

`gone()` lists live (unretired) assets whose state is `gone`, in companies the analyst can reach. Retired assets are done with and never listed.

### Retire

`retire()` checks, for each asset:
- that the analyst can reach it;
- that the status is one of **its company's** statuses ticked Retired (`retiredStatuses()`).

It then calls `AssetsService::updateFields($conn, $ctx, $id, ['asset_status_id' => …, 'retired_reason' => …])`. That is the same path as the status dropdown, so `retired_datetime` is stamped by the service ([Retired assets](Assets#retired-assets-450)). The link stays: it is the record of which VM the asset was.

---

## After each sync

```php
    // #607: VMs not yet assets become assets, when the setting says so. Its result goes in
    // the connection's sync message, where a failure is seen. Never on a failed sync.
    if ($summary['status'] !== 'error') {
        require_once __DIR__ . '/services/vm_assets.php';
        $summary['vm_assets'] = VmAssetsService::afterSync($conn, 'proxmox', $connectionId);
        $summary['message'] .= VmAssetsService::afterSyncSentence($summary['vm_assets']);
    }
```

Cloud Director has the same hook. vCenter's sits in `get_vcenter.php`, which only runs when someone presses **Sync hypervisors**. Hyper-V's runs in `VirtualEstateService::submit()`, after the report and the CMDB step, and only when the report did not fail.

`afterSync()`:
- **returns null when the setting is off** or no type is chosen;
- otherwise runs `apply()` for every unlinked, still-seen VM of that source (and connection), as `ActorContext::system('Virtual machine sync')`, with `linked_how = 'auto'`;
- **never throws**: a sync must not fail because of this. A failure is written to `error_log` and returned as `error`, which `afterSyncSentence()` puts in the sync message, where people already look (the *failures logged and surfaced* rule).

### Settings

| Key | Default | Read by |
|---|---|---|
| `vm_assets_auto` | `'0'` (off) | `VmAssetsService::settings()` → `afterSync()` |
| `vm_assets_auto_tenant_id` | empty (the Default company) | the company for vCenter, Proxmox and Cloud Director VMs |
| `vm_assets_auto_type_id` | empty | required while on - `afterSync()` does nothing without it |
| `vm_assets_auto_status_id` | empty | optional |

All four live in `system_settings`, written through `save_system_settings.php` and gated by the **vm-assets** tab's `setting_keys` in `asset-management/settings/manifest.php` (`Cap::ASSETS_VM_ASSETS`, `assets.vm_assets`). The person-led part on Servers needs only module access, as **New** on the asset list does.

---

## The endpoint

`api/assets/vm_assets.php` (module access `assets`; CSRF through the request guard):

| Call | Returns |
|---|---|
| `GET ?gone=1` | `{ready, gone: [...]}` |
| `GET ?asset_id=N` | `{vm: null \| {link, vm, state, since, source_label, retired, retired_statuses}}` - `raw_data` left out |
| `POST {action: 'preview', vm_keys, tenant_id, asset_type_id, asset_status_id, location_id}` | `{rows}` |
| `POST {action: 'create', …same}` | `{rows, created, linked, skipped, failed}` |
| `POST {action: 'retire', asset_ids, asset_status_id, reason}` | `{retired, failed: [{asset_id, error}]}` |
| `POST {action: 'unlink', asset_id}` | `{success}` |

`get_servers.php` adds `asset` to each row (`null`, `{id, name, tag, retired}`, or `{restricted: true}` for an asset in a company the reader cannot reach), and `vm_assets_ready`.

---

## The screens (`assets/js/vm-assets.js`)

- **One file for both pages**, so retiring from the Servers list and from the asset cannot behave differently.
- **Dialogs are built in the canonical layout** (`.modal` / `.modal-content` / `.modal-header` / `.modal-body` / `.modal-footer` from `inbox.css`), which both pages already load. Confirmations use the shared `showConfirm()`, and messages use `showToast()`.
- **The preview runs again on every change** of type, status, location or company. A sequence number drops a slower, older answer.
- **The dialog remembers** the last type, status, location and company, in `localStorage` (this browser only).
- **The asset tab uses the asset page's own `.asset-info-grid` / `.info-item`**, as its Intune tab does.
- **TRAP:** `.vma-notice`, `.vm-select-bar` and the footer buttons are `display: flex` or `inline-block`, which beats the `hidden` attribute. Each has an explicit `[hidden] { display: none }`. Without it, the selection bar stayed on screen saying "0 selected", and Cancel stayed beside Close (found on the screen, not by the tests).

---

## Tests

`tests/vm-assets.php` (38 checks; run against prtest with `FREEITSM_TEST_URL` and `FREEITSM_SESS_DIR` for the HTTP part). It uses a throwaway ZZ Proxmox connection with ZZ VMs; no hypervisor is called. It covers:
- the preview outcomes, and that the preview writes nothing;
- what a created asset is given;
- linking by name;
- History;
- that running it again changes nothing;
- the Asset column;
- present, then gone;
- the gone list;
- Retire refusing a status that is not Retired, then retiring;
- Unlink, and linking again;
- the after-sync setting off and on;
- merge;
- the endpoint over HTTP (with a CSRF token);
- a removed connection being `source_missing`.

Everything it makes is removed in `finally`.

---

## Design decisions

| Date | Decision | Options | Chosen, and why | Who |
|---|---|---|---|---|
| 23 Dec 2026 | Make VMs into assets by hand, one or many | Not at all (the original design kept discovery and assets apart) · by hand · automatically | **By hand, with a preview.** The [Hyper-V design](Hyper-V-and-Cluster-Discovery-Design) says discovery never creates assets *by itself*; a person choosing VMs does not break that. | Ed |
| 23 Dec 2026 | New VMs after each sync | Never · always · a setting | **A setting, off by default** (Assets → Settings → Virtual machines). Closest to ITIL: asset management records what the organisation decides to manage, not everything a tool discovers - so the default is a person deciding. | Ed |
| 23 Dec 2026 | A VM that has gone | Retire the asset automatically · flag it · nothing | **Flag it and offer Retire, never act.** A VM can vanish because it moved host or cluster, or was rebuilt under the same name. Ed: "Not automatic but if there's a way of making it more convenient ie if an asset is live but retired as a vm then a 'retire asset' button is visible". | Ed |
| 23 Dec 2026 | A VM whose name is already an asset | Create a second · link · ask | **Link**, exact name, same company; two candidates are never chosen between. Hostname is unique per company and the inventory sources match on it, so a second asset would split one machine's records. | House rule (no duplicates; refuse to guess) |
| 23 Dec 2026 | A name over 50 characters | Cut it · skip it | **Skip, and say why.** Cutting could merge two VMs into one asset name. | Me |
| 23 Dec 2026 | Where VM facts live | Copy onto the asset · read live | **Read live.** The source is the authority on what a VM is now; copies go stale, and the asset's own fields stay the person's. Same rule as the CI link's *From the asset* card. | House rule |
| 23 Dec 2026 | "Gone" | Stored on each sync · worked out live | **Live**, from the source's own rows - one place, nothing to drift. A removed connection is not "gone". | Me |
| 23 Dec 2026 | The link key | `servers.id` · the VM's own id | **The VM's own id** (`vm_id`) - vCenter's sync re-creates rows. | Me |
| 23 Dec 2026 | Permission | A new capability for the dialog · module access | **Module access** for the dialog, Retire and Unlink, like **New** on the asset list; a capability (`assets.vm_assets`) only for the after-sync setting. | Me, following `create_asset.php` |

**Known limit:** Proxmox reuses a `vmid` after a VM is deleted. If VM 101 is deleted and a new VM 101 appears in the same sync, the link follows the new VM; its name on the tab will differ from the name it was linked under.

---

Related: [Virtual machines as assets](Virtual-Machines-As-Assets) · [Proxmox and Cloud Director - Developer Guide](Proxmox-and-Cloud-Director-Developer-Guide) · [Hyper-V discovery - Developer Guide](Hyper-V-Discovery-Developer-Guide) · [Asset ↔ CI link](Asset-CI-Link-Design) · [Code traps](Code-Traps)
