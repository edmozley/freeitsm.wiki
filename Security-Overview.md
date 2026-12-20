# 🛡️ Security overview

**System → Security overview** *(6.6.0)* lists every way someone outside can reach your FreeITSM on one page: whether each is on, the facts, what protects it right now, and where its activity is logged. It changes nothing - every row links to its own settings.

![Security overview](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/security-overview.png)

---

## The ways in

| Group | Ways in |
|---|---|
| **Signing in** | Analyst sign-in · Single sign-on and directories · Analyst forgotten password |
| **The self-service portal** | Portal sign-in (with its forgotten password) · Portal self-registration |
| **Apps, keys and machines** | REST API · AI apps (MCP, with keys or [MCP sign-in](MCP-Server#signing-in-instead-of-a-key---mcp-sign-in-after-651)) · Inventory agents · Phone system and monitoring (3CX, Zabbix) · Browser extension |
| **Links that work without signing in** | Calendar feeds · Satisfaction survey links · Competency test links · Web chat on your website |
| **Services that call in** | Messaging channels · Microsoft 365 calendar changes · Background jobs run over the web |

Each row shows:

- **Always there / On / Off** - *Always there* is a front door that cannot be switched off (the sign-in pages); *On* means something is set up that someone outside could use (an active key, a channel, a link that still works).
- **Now** - counted when the page opens: keys, keys acting as an administrator, links still open, connected apps.
- **Protected by** - lockout, IP bans, MFA, hashed keys, secret links that expire, signatures on incoming messages - as configured now.
- **Amber** - worth a second look, each saying why: administrators without MFA, an admin API key usable from any address, an LDAP directory without encryption or without groups, a chat widget allowed on any website, survey links that never expire, *(6.6.2)* local login off with no administrator able to use a FreeITSM password, and the [recovery switch](Locked-Out-Of-FreeITSM#6-the-recovery-switch-662-and-later) left on. Where it is about particular people or things it **names them** (the first ten, then "and N more"), each linking to where it is fixed - an administrator opens at `system/analysts/?edit=<id>`. Names only: never a secret link, token or key.
- **Settings** and **Log** links.

At the top: how many ways in are on, how many rows are amber, and how many addresses are banned. At the bottom: **Banned right now** - every address blocked at this moment by the analyst sign-in's IP ban, the portal's, or the API's (which also covers MCP and MCP sign-in), and until when.

## Where activity is logged

| What | Where |
|---|---|
| Analyst and portal sign-ins (successful and failed) | Reporting → Logs → User logins - portal rows carry a **Portal** tag; single sign-on rows a **Single sign-on** tag with the provider, and refused ones the reason (after 7.1.0, [#586](https://github.com/edmozley/freeitsm/issues/586)) |
| API and MCP calls | System → API → Activity (never the content) |
| API refusals, alerts, bans | System → API → Threat protection |
| Portal sign-ups | System → Security → Portal registrations |
| Survey answers | Tickets → CSAT |
| Background jobs | Reporting → Logs → Background jobs |

---

## For developers

| File | What it is |
|---|---|
| `includes/security_overview.php` | `securityOverview($conn)` - one function per door (`secoverAnalystLogin()` ... `secoverCron()`), each returning `key`, `group`, `state`, translated `facts` / `guards` / `warn`, and `settings` / `log` paths; `secoverBans()`; `securityOverviewDoorFiles()` (each door's endpoints); `securityOverviewSessionOnly()` (endpoints past the module check that still need a session). |
| `system/security-overview/index.php` | Draws it. Admin-only, like every System page (`page_gate.php`). |
| `system/help/security-overview.php` | In-app help. |
| `tests/security-overview-coverage.php` | Files only, **in CI**: every endpoint `tests/module-access-coverage.php` lets past the module check belongs to a door or to the session-only list; every door path exists; every door has its strings. |
| Strings | `lang/en/system.php` → `secover` (`door.*`, `f.*` facts, `g.*` guards, `w.*` warnings). |

A door is a plain function, each read wrapped so a table that is not there yet gives "could not be read" instead of a broken page:

```php
function secoverAgents(PDO $conn): array
{
    $n = secoverCount($conn, 'SELECT COUNT(*) FROM apikeys WHERE active = 1');
    $d = ['key' => 'agents', 'group' => 'apps', 'state' => $n ? 'on' : 'off', 'settings' => 'software/settings/?tab=api-keys', 'log' => null];
    $d['facts'][] = secoverT('f.agent_keys', ['n' => (int)$n]);
    $d['guards'][] = secoverT('g.agent_hashed');
    $unhashed = secoverCount($conn, 'SELECT COUNT(*) FROM apikeys WHERE apikey_hash IS NULL AND CHAR_LENGTH(apikey) > 8');
    if ($unhashed) $d['warn'][] = secoverT('w.agent_unhashed', ['n' => $unhashed]);
    return $d;
}
```

An amber line that names its items comes from `secoverItems()` - a SELECT of `id, name` and a function that turns an id into the page that fixes it:

```php
    if ($adminsNoMfa) $d['warn'][] = secoverItems($conn, 'wl.admins_no_mfa',
        'SELECT id, full_name AS name FROM analysts WHERE is_active = 1 AND is_admin = 1 AND (totp_enabled = 0 OR totp_enabled IS NULL) ORDER BY full_name',
        [], fn($id) => 'system/analysts/?edit=' . $id, ['of' => (int)$admins]);
```

> ⚠️ **TRAP:** names only - never select a token, key, secret link or password into an amber list. The page would become something worth stealing.

**Adding a way in:** a new endpoint reachable without the module check goes in `tests/module-access-coverage.php` (with its reason, as before) **and** in a door's list in `securityOverviewDoorFiles()` - or in `securityOverviewSessionOnly()` if it still needs a signed-in session. CI fails until it is in one of them. Then give the door (or the existing one) its facts and guards.

> ⚠️ **TRAP:** a door's *guards* must say what the **code** does, not what a setting's name suggests. This page is where an administrator decides whether something is safe; a wrong "protected by" is worse than no page. When a protection changes, change its door and the help.

*See also: [API Threat Protection](API-Threat-Protection) · [MCP Server](MCP-Server) · [Rate Guard](Rate-Guard-Developer-Guide) · [Code Traps](Code-Traps)*
