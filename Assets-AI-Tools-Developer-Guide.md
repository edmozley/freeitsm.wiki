# Assets and the AI tools - Developer Guide

How an AI app (an MCP key) or Talk reads assets: `asset_summary` and `warranty_expiring`, added in MCP expansion Wave 2 (after 6.1.0). User side: [MCP server](MCP-Server) · [Assets](Assets).

---

## 📁 The files

| File | Role |
|---|---|
| `includes/services/assets.php` | `AssetsService::findFor()`, `summaryFor()`, `warrantyExpiringFor()` - the reads, scoped |
| `includes/mcp/tools.php` | The tool entries and `mcpToolAssetSummary()`, `mcpToolWarrantyExpiring()` - wording only, no SQL |
| `tests/mcp-asset-tools.php` | 21 checks - see [Developer tests](Developer-Tests-Integrations#testsmcp-asset-toolsphp) |

## 🔒 The scope

Every read takes a **reader** `['analyst_id' => int, 'company_scope' => ?int[]]` and limits `assets.tenant_id` with `readerCompanySql()`: the analyst's companies, narrowed by the key's, **never widened** - a key that names a company its analyst cannot reach gets nothing from it. A NULL company is the Default company. That is what makes both tools `company_safe`, unlike the War Room's `asset_lookup`, which reads every company and is therefore never offered to a company-limited key.

## 🔎 `asset_summary` - finding one asset

`findFor($conn, $reader, $words)` looks in the hostname, asset tag **and** service tag, exact matches first, live before retired:

```sql
WHERE (a.hostname LIKE ? OR a.asset_tag LIKE ? OR a.service_tag LIKE ?)$cSql
ORDER BY (a.hostname = ? OR a.asset_tag = ? OR a.service_tag = ?) DESC, COALESCE(ast.is_retired, 0), a.hostname, a.id LIMIT 10
```

The tool then keeps an **exact** match on its own if there is exactly one - so `LAPTOP-01` is read even though `LAPTOP-012` also contains it - and otherwise lists the matches and asks which.

`summaryFor($conn, $reader, $id)` returns names rather than ids, plus:

- **holders** - people (`users`) and analysts from `users_assets`, with since and due-back dates. Names only: contact details are personal data, which needs the `people_details` key tick and `person_summary`.
- **ci** - the live link from `asset_ci_links` (`unlinked_at IS NULL`); its name only with CMDB access, otherwise "linked to a configuration item".
- **software** - from `software_inventory_detail` (system components left out, as on the asset's Software tab): a count and up to 25 names.

The tool says a retired status with its reason, and a warranty or lease that has passed as ENDED.

## ⏳ `warranty_expiring`

`warrantyExpiringFor($conn, $reader, $days)` (1-365, default 30) lists assets **not in a retired status** whose `warranty_expiry` or `lease_expiry` falls in the window, soonest first by whichever is earlier, with the first holder. A lease is flagged "to hand back". It answers the same question as [Warranty and lease alerts](Warranty-and-Lease-Alerts-Developer-Guide) - those push it to a person on a schedule; this answers when asked.

```sql
ORDER BY LEAST(IF(a.warranty_expiry >= CURDATE(), a.warranty_expiry, '9999-12-31'),
               IF(a.lease_expiry >= CURDATE(), a.lease_expiry, '9999-12-31')), a.id
```

(`LEAST()` returns NULL if any argument is NULL, hence the far-future stand-ins.)

## Related pages

- [MCP server](MCP-Server) · [MCP expansion - design](MCP-Expansion-Design) · [AI tools dictionary](AI-Tools-Dictionary)
- [Warranty and lease alerts - Developer Guide](Warranty-and-Lease-Alerts-Developer-Guide) · [Asset and CI link - Developer Guide](Asset-CI-Link-Developer-Guide) · [REST API: Assets](REST-API-Assets)
