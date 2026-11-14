# Asset reconciliation — Developer Guide

**Since 3.1.0** · Built by **Sandy** ([@srinivasansanthosh](https://github.com/srinivasansanthosh)) in [PR #164](https://github.com/edmozley/freeitsm/pull/164), merged with the changes in [the review](Asset-Reconciliation-Tags-and-Labels-Review) · User side: [Assets → Help → Discovery & reconciliation](Assets)

How FreeITSM decides whether a device reported by the inventory agent or Intune is an asset it already has. Before 3.1.0 every source matched on **hostname** alone, so a renamed computer arrived as a second asset with none of its history. Now a device is matched by what it **is** (its serial number) before what it is **called**.

---

## 1. 📁 The files

| File | Role |
|---|---|
| `includes/services/assets.php` | `getIgnoredServiceTags()`, `isUsableServiceTag()`, `resolveAssetIdentity()` (reads only), `updateAssetHostname()`, `reconcileAsset()` (resolve + apply a rename), `createDiscoveredAsset()` |
| `api/external/system-info/submit/index.php` | The inventory agent: `reconcileAsset()` then update, or `createDiscoveredAsset()` |
| `api/external/software-inventory/submit/index.php` | The software agent: the same two calls (it only sends a hostname, so it always lands on tier 3) |
| `includes/intune.php` | `intuneLinkDevicesToAssets()` — renames for linked devices, then match-or-create for unlinked ones |
| `includes/service_context.php` | `ActorContext::system('Inventory agent' / 'Intune')` — the actor for changes no person made |
| `asset-management/settings/` | **Discovery & reconciliation** tab (the placeholder list, `Cap::ASSETS_RECONCILIATION`); **Intune** tab (company, renaming) |
| `tests/asset-reconciliation.php` | 24 checks, one rolled-back transaction |

🔑 **Every path that creates an asset now goes through `AssetsService`** — `createAsset()` for people, the REST API and imports; `createDiscoveredAsset()` for the agents and Intune. `INSERT INTO assets` appears in that one file and nowhere else. Keep it that way: it is what makes the tag, the transaction and the history row the same whichever source made the asset.

## 2. 🪜 The tiers — `resolveAssetIdentity()`

```
Tier 1  an authoritative connector link the caller already holds  -> that asset
Tier 2  a usable serial                                            -> the one asset with it
        ...but two or more assets share it                         -> no guess (ambiguous), unless serial AND name pick one
Tier 3  hostname                                                   -> that asset
        ...unless a usable serial CONTRADICTS it                   -> new asset, flagged hostname_reused
Tier 4  nothing                                                    -> new asset
```

It returns `['asset_id', 'matched_by', 'ambiguous', 'hostname_reused']` and **writes nothing**. `reconcileAsset()` wraps it and, for a match made by link or serial, applies a reported rename through `updateAssetHostname()`.

### 🔴 The laptop refresh (tier 3)

A replacement laptop is very often given the **old one's name**. It reports a good serial nobody has seen, so tier 2 finds nothing — and a plain hostname match would then write the **new** serial onto the **old** laptop's record. One record would describe two machines: the old one's purchase date and warranty now belong to the new one, and the old one, sitting in a cupboard for reuse, has no record at all.

So a hostname match only counts if it **cannot contradict the serial**:

```php
$contradicts = $serialUsable && self::isUsableServiceTag($theirs, $ignoredTags)
            && strcasecmp($theirs, $serial) !== 0;
```

Both serials usable and different → a different machine → tier 4, with `hostname_reused` = the old asset's id. `createDiscoveredAsset()` records that in the new asset's history (`hostname_reused`, value `#<id>`) so a person sees it and renames or retires the old one.

The case this must not break: an asset entered **without** a serial (by hand, or before the agent ran) still matches by name. That is how the agent finds a hand-entered asset the first time, and fills its serial in.

### The ambiguity guard (tier 2)

Two assets with the same serial (old duplicates, cloned VMs) are a question for a person. The resolver does not pick one. It accepts a match only if serial **and** hostname together identify exactly one — Sandy's original fell back to the hostname alone, which could still pick the wrong twin.

## 3. 🙈 Placeholder serials

`DEFAULT_IGNORED_SERVICE_TAGS` — `TO BE FILLED BY O.E.M.`, `DEFAULT STRING`, `NONE`, `SYSTEM SERIAL NUMBER`, `NOT SPECIFIED`, `123456789` — is what a motherboard reports when the maker never filled the field in. Matching on one would merge every such machine into one asset.

The list is editable (`asset_reconciliation_ignored_serials`, one per line, compared case-insensitively). A stored list **replaces** the defaults rather than adding to them, so an administrator can remove one that turns out to be a real serial on their estate.

## 4. ✏️ Renames — `updateAssetHostname()`

- Hostname is **unique per company**, so a rename onto a name another asset in the **asset's own company** already has is skipped and reported as `hostname_conflict`. The asset's own company — not the caller's — because a person may have moved the asset since the source last saw it.
- Truncated to 50 characters (`assets.hostname` is `VARCHAR(50)`; Intune names can be 256).
- Recorded in history through `auditWrite()` with **no analyst** (`ActorContext::system()` has actorId 0, written as NULL) and the source in the new value: `LON-LT-042 (inventory agent)`.
- 🔑 **The history write is best-effort.** Before Database Verification has relaxed `asset_history.analyst_id` (it was `NOT NULL`), the write fails — and an agent's whole report must not fail over its own audit row. It is logged with `error_log()` instead.

## 5. 🆕 Creating — `createDiscoveredAsset()`

Takes a whitelist of discovered columns, the company, the source and an optional `hostname_reused`. It runs through `AssetTagsService::createWithTag()`, so a company with [automatic tags](Asset-Tag-Numbering-Developer-Guide) switched on gets one here too, inside the same transaction as the insert.

🔴 **Its history row is `asset_discovered`, not `asset_created`.** Database Verification's `last_seen` repair (#1583, `api/system/db_verify.php`) treats an `asset_created` row as *proof that a person or an import made the record*, and blanks `last_seen` wherever it equals `first_seen` — which it does on every machine found by an agent. Writing `asset_created` here would have blanked `last_seen` on every newly discovered machine at the next verification. Don't "tidy" the two names together.

## 6. ☁️ Intune — `intuneLinkDevicesToAssets()`

| | Behaviour |
|---|---|
| **An existing link** (`intune_devices.asset_id`) | **Trusted, wherever the asset now is.** The MSP workflow is: a stub lands in one company, an analyst *moves* it to the client it belongs to ([Moving an asset between companies](Moving-an-Asset-Between-Companies)). A link is never second-guessed because its asset is in a different company — a person put it there. |
| **A renamed device** | Found with one query (`device_name` ≠ the asset's hostname), not a reconcile per device per sync. The asset takes the new name **only if `intune_sync_hostnames` is on** (below). |
| **An unlinked device** | `reconcileAsset()` — serial, then name — in the company set under **Settings → Intune**. **Unset** (every install after upgrade) matches across **all** companies, exactly as the old hostname-only link did. No match → `createDiscoveredAsset()` in that company (Default if unset). |

### `intune_sync_hostnames` — off after an upgrade

On the install this was developed against, **65 of 582** linked devices had been renamed or reassigned in Intune since they were linked (`NWUNIFI01` in Intune, still `BWBUNIFI01` on the asset). Renaming them is the right result — it's what the feature is for — but doing it silently on the first sync after an upgrade breaks the rule that an upgrade changes nothing until somebody chooses to.

So it's a switch on the Intune tab. `freeitsm.sql` seeds it `'1'` (a new install has nothing to rename) and Database Verification seeds `'0'`; `INSERT IGNORE` means a new install keeps its `'1'` and an upgraded one gets `'0'`.

## 6b. ☁️ Holders from Intune — `intuneAssignPrimaryUsers()`

*(4.8.0, [PR #236](https://github.com/edmozley/freeitsm/pull/236) by [vsc55](https://github.com/vsc55); review: [Assets from their Intune primary user - PR review](Intune-Primary-User-PR-Review).)*

Called by `intuneRunSync()` straight after `intuneLinkDevicesToAssets()`, **and** (5.3.0, [PR #334](https://github.com/edmozley/freeitsm/pull/334)) by `entraSyncRun()` at the end of a live import through `intuneAssignAfterDirectoryImport()` - the join needs the device (an Intune sync) and the person's object id (an Entra import), so running it from one side only made the order of the two syncs decide whether an asset got a holder. Only when `intune_assign_primary_user` is `'1'`; the Entra side reads only that setting (the devices are already in `intune_devices`), never runs in a preview, and never fails the import - an error is logged. It gives each linked asset **nobody holds** to its device's primary user, through `AssetsService::assignUser()` with `ActorContext::system('Intune')` - so the assignment, the custody row, the asset's history and the `asset.assigned` workflows are exactly a manual assignment's.

**🔑 Matched by object id, never by name.** A managed device's `user_id` (Graph `userId`) is the primary user's Entra object id. The Entra import stores the same id per person in `user_sso_identities.source_ref` ([Entra directory sync - developer guide](Entra-Directory-Sync-Developer-Guide)). One query joins them:

```
intune_devices d → assets a → user_sso_identities i (source_ref = d.user_id)
                 → auth_providers p (protocol = 'oidc') → users u (is_active = 1)
  where nobody holds the asset, the person's company is the asset's (NULL = Default),
        the asset is not retired
  group by asset having COUNT(DISTINCT u.id) = 1
```

| Rule | Where | Why |
|---|---|---|
| Only an asset with no holder | `NOT EXISTS (… users_assets …)` | Who has a laptop is a fact a person may have corrected; Intune's primary user is often whoever enrolled it |
| Never unassign | - | It only fills gaps |
| Not a leaver | `u.is_active = 1` | |
| Not a retired asset | `assetNotRetiredSql()` | Retired kit keeps its last holder |
| Same company | `COALESCE(u.tenant_id, default) = COALESCE(a.tenant_id, default)` | The rule a company move enforces |
| One person per asset | `HAVING COUNT(DISTINCT u.id) = 1` | Two linked devices naming two people is a question for a person, not a coin toss |

Each asset is assigned in its own `try`: one failure is counted and logged (`[intune] assign primary user to asset N`) and the rest carry on; the sync's message adds how many were assigned to their primary user and, if any, how many could not be.

**Setting.** `intune_assign_primary_user` is `'0'` in `freeitsm.sql` **and** in Database Verification - unlike `intune_sync_hostnames`, a new install is off too, because this writes people's custody records. It is in the Intune tab's `setting_keys` in `asset-management/settings/manifest.php`, so the tab's permission covers it.

> **TRAP: an actor id of 0 is "nobody", never a foreign key.** `AssetsService::assignUser()` used to write `$ctx->actorId` into `users_assets.assigned_by_analyst_id` and `asset_checkout_log.analyst_id`. The system actor's id is 0, which `fk_users_assets_analyst` refuses, so every automatic assignment failed (#2690, found by this PR). It now stores `NULL`, as `auditWrite()` already did. Any service method a system actor can call must do the same.
>
> **TRAP: `source_ref` has two readers.** The Entra import writes it; this reads it. Change what the import stores there and assets silently stop being assigned - `tests/intune-primary-user.php` would catch it.

**When it runs.** Only inside the Intune sync, which `api/intune/sync.php` starts (the **Sync** button). The Intune sync is not one of the scheduler's jobs.

**Test.** `FREEITSM_TEST_DATABASE=<throwaway db> php tests/intune-primary-user.php` - 10 checks in a transaction that is always rolled back, with `asset.assigned` workflows paused for the run, pinning each rule above: an existing holder kept, a leaver skipped, two devices disagreeing skipped, an object id nobody imported skipped, another company's person skipped - and the assignment itself, stored with a NULL actor.

## 7. 🏢 Companies

- **The agents** match only within their key's company (`tenant_id <=> ?`, NULL-safe so a Default-company key matches NULL rows). Unchanged from before.
- **Intune** — see the table above. `resolveAssetIdentity(..., $anyCompany = true)` drops the company condition; nothing else should pass it.
- `idx_assets_tenant_service_tag (tenant_id, service_tag)` serves tier 2.

## 8. ✅ Tests

`php tests/asset-reconciliation.php` — 24 checks inside one transaction that is always rolled back, rows prefixed `ZZREC-`: placeholders; a renamed machine found by serial and renamed, with an analyst-less history row; the ambiguity guard with a positive control; the laptop refresh (new asset, flagged, old serial untouched) with a positive control; a rename collision; `createDiscoveredAsset()` writing `asset_discovered`; company isolation and "any company"; and Intune — a moved asset keeps its link, an unlinked device links by serial with no stub, and renaming follows the setting. It runs against the install's real Intune devices too, inside the transaction, and leaves them as they were.

## 9. Extending it

- **Another source** (vCenter, Jamf, a network scan): build an `ActorContext::system('<source>')`, call `reconcileAsset()`, and `createDiscoveredAsset()` on no match. Don't write an `INSERT`.
- **A stronger identifier** — the SMBIOS UUID is better than the serial for virtual machines (cloned VMs can share a serial). It would slot in between tier 1 and tier 2. Not MAC addresses: docks and Wi-Fi randomisation move them between machines.

---

**See also:** [Asset tag numbering — Developer Guide](Asset-Tag-Numbering-Developer-Guide) · [The review (PR #164)](Asset-Reconciliation-Tags-and-Labels-Review) · [Inventory agent](Inventory-Agent) · [Multi-Tenancy — Developer Guide](Multi-Tenancy-Developer-Guide) · [Developer Tests — Assets](Developer-Tests-Assets)
