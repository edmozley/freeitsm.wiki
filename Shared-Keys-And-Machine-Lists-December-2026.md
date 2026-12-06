# Security: a Software key opened the Watchtower summary, and Software named other companies' machines

**Fixed in 6.1.0 · Both found while building 6.1.0 · Present in every version before 6.1.0 · Modules: Watchtower (browser extension), Software**

---

## Timeline

| Date | What happened |
|---|---|
| 6 December 2026 | **Found**, both while building 6.1.0: the machine lists while building the Software tools of the [MCP expansion](MCP-Expansion-Design), the shared key while redesigning the [browser extension](Browser-Extension-Design). |
| 6 December 2026 | **Fixed and released in 6.1.0**, and this write-up published after the tag. |

Upgrading to 6.1.0 and running **Database Verification** is the fix. If people use the browser extension, an administrator also ticks who may connect on **System → Browser extension**, and those people click **Connect**.

## 1. A Software key could open the Watchtower summary

### The short version

The browser extension authenticated with a key from **Software → Settings → API Keys**. That is the same table, `apikeys`, as the keys the **inventory agents** use - and an agent is run on every PC with its key on the command line (`-ApiKey "..."`), where it is usually readable in the scheduled task or deployment script. The extension's endpoint, `api/watchtower/get_dashboard_ext.php`, accepted **any** active key in that table whose maker could open Watchtower, and answered as that maker.

So **anyone who could read an inventory agent's command line on a managed PC could read the Watchtower summary** - ticket counts, change and contract names, Knowledge titles, asset figures - as the administrator who made the key, across every company that administrator sees. Nothing could be changed: the endpoint only reads.

The October 2026 fix (keys with no owner, or an owner without Watchtower, refused) did not cover this: an agent key always has an owner - whoever made it.

**Who was affected:** installs that run inventory agents. Without agents, the only Software keys in use were the ones made for the extension.

### The fix

The two kinds of key are now told apart, without touching inventory:

- **Inventory agents record their use.** The three agent endpoints (`api/external/software-inventory`, `device-manager`, `system-info`) call `extStampAgentUse()` once a key is accepted, setting `apikeys.agent_used_datetime`. They accept every Software key exactly as before.
- **A key an agent has used never opens the summary** - refused with a sentence telling the person to click Connect:

```php
// includes/extension_keys.php - extAuthenticate(), an old Software key
if (!empty($row['agent_used_datetime'])) {
    return $refuse('This key belongs to an inventory agent, so it no longer opens the browser extension. Open the extension settings and click Connect to use your own.');
}
$until = extLegacyDeadline($conn);
if (gmdate('Y-m-d') > $until) {
    return $refuse('Shared keys from Software -> Settings no longer open the browser extension. ...');
}
```

- **Other old keys** keep working with the extension for 30 days from the first request after the upgrade, then stop.
- **Personal keys replace them**: each person connects their own browser with **Connect** (`watchtower/connect.php`), only the key's SHA-256 is stored (`extension_keys`), and every request re-checks the person, their Watchtower access and **System → Browser extension** (only the analysts ticked, by default). See [Browser Extension - Developer Guide](Browser-Extension-Developer-Guide#7-personal-keys-and-connect-61-extension-120).

TRAP (in `includes/extension_keys.php`): any new endpoint that accepts an `apikeys` key for an agent must call `extStampAgentUse()` - an agent key that is never stamped keeps opening the summary.

A second problem went with it: one key was often shared by a team, so every analyst using it saw **its maker's** summary - an analyst limited to one company saw the administrator's view. Personal keys end that too.

## 2. Software named machines in companies the reader cannot see

### The short version

An application's machine list (**Software → Inventory**, an application's machines) and the drill-down from the **Software dashboard** listed every machine the application is installed on, whatever company the machine belongs to. An analyst limited to some companies saw **other companies' machine names and the versions installed** on them. Licence seats already followed the company rule; the machine lists did not.

**Who was affected:** installs with more than one company, where some analysts are limited to some companies.

### The fix

Both lists read one function, `SoftwareSeats::machinesFor()`, which names only the reader's companies' machines and **counts** the rest - "and 3 more in companies you cannot see" - so the total stays honest without naming anything:

```php
// includes/services/software_seats.php
[$cSql, $cArgs] = readerCompanySql($conn, $reader, 'h.tenant_id');
$all = $conn->prepare("SELECT COUNT(DISTINCT d.host_id) FROM software_inventory_detail d INNER JOIN assets h ON h.id = d.host_id WHERE $where");
...
return ['rows' => $rows, 'hidden' => max(0, (int)$all->fetchColumn() - $seen)];
```

The `who_uses` AI tool (MCP and Talk) reads the same function, so it follows the same rule.

## Tests

- `tests/browser-extension-keys.php` - an agent key refused after an agent uses it (positive control: it opened the summary before), all three agent endpoints still accepting it, the 30-day grace and its end, personal keys and every policy.
- `tests/mcp-software-tools.php` - the A-only analyst's machines named and the other company's counted (positive control: an all-companies analyst sees both), and both Software screens' endpoints answering by the same rule.

See [Developer tests - Integrations](Developer-Tests-Integrations).
