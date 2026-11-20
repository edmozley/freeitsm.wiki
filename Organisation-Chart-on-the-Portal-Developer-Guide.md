# 🛠️ Organisation chart on the portal - Developer Guide

The internals of the portal's [Organisation chart](Organisation-Chart-on-the-Portal) ([discussion #414](https://github.com/edmozley/freeitsm/discussions/414)). It shares nothing with the analyst chart's code ([Organisation chart - Developer Guide](Organisation-Chart-Developer-Guide)) except the `users.manager_id` column: the `peopleOrg*` helpers are scoped by an **analyst's** company access, which a portal user does not have, and they return contact details the portal must not.

---

## 1. 📁 Files

| File | What it does |
|---|---|
| `includes/portal_org_chart.php` | The rules: `portalOrgChartAllowed()` (who may see it) and `portalOrgChartPeople()` (what they see). `PORTAL_ORG_CHART_MAX` = 5000 |
| `api/self-service/org_chart.php` | GET, no parameters. The user comes from `$_SESSION['ss_user_id']`. 401 signed out, 403 when not allowed or People is off |
| `self-service/org-chart.php` | The page. Guards **before** `header.php` (see below), then draws whatever the endpoint returns |
| `self-service/includes/header.php` | The `org_chart` nav item with `'cap' => 'org_chart'`, resolved by `$portalNavCap`; mapped to the `people` module in `$portalNavModules` |
| `self-service/help.php` | The `org` help section, only when `$portalNavCap('org_chart')` |
| `includes/self_service_settings.php` | `org_chart` and `org_chart_groups` in `selfServicePortalSettings()`; `SELF_SERVICE_ORG_CHART_MODES` |
| `api/system/self_service_portal.php` | Saves the two settings |
| `system/self-service/index.php` | The admin control: a select and the People group ticks |
| `tests/portal-org-chart.php` | The rules, against a throwaway database |

No new table and no new column: two `system_settings` rows.

## 2. ⚙️ Settings

| Key | Values |
|---|---|
| `self_service_org_chart` | `off` (default) / `all` / `groups`. Anything else reads as `off` |
| `self_service_org_chart_groups` | Comma-separated `directory_groups.id`s. The save checks every id exists, so a made-up id is dropped |

```php
'org_chart'        => in_array($get('self_service_org_chart'), SELF_SERVICE_ORG_CHART_MODES, true)
                      ? $get('self_service_org_chart') : 'off',
'org_chart_groups' => array_values(array_filter(array_map('intval', explode(',', $get('self_service_org_chart_groups'))))),
```

`selfServicePortalSettings()` caches for the request. It now takes `bool $fresh = false`; only a test that changes a setting mid-run passes `true`.

## 3. 🔒 Who may see it

```php
function portalOrgChartAllowed(PDO $conn, int $userId): bool
{
    try {
        if ($userId <= 0 || !moduleIsEnabled($conn, 'people')) return false;
        $s = selfServicePortalSettings($conn);
        if ($s['org_chart'] === 'all') return true;
        if ($s['org_chart'] !== 'groups' || !$s['org_chart_groups']) return false;
        // ...a member of one of the chosen groups that is still active
    } catch (Throwable $e) {
        return false;   // fails closed
    }
}
```

The group test joins `directory_group_members` to `directory_groups ... AND g.is_active = 1`, so a group the directory stopped sending lets nobody in.

**TRAP: three callers, one rule.** The nav tab, the page and the endpoint all call `portalOrgChartAllowed()`. The endpoint is the permission; the others only decide what is drawn. The page's guard runs before `require header.php` for the reason `my-equipment.php` records: after the header has echoed the doctype, `header('Location: ...')` has nothing to send and the page would return 200 with the full markup.

## 4. 👥 What they see

```sql
SELECT u.id, u.display_name, u.preferred_name, u.email, u.username, u.job_title, u.department, u.manager_id
  FROM users u
 WHERE u.is_active = 1
   AND (u.tenant_id = ? OR u.tenant_id IS NULL)   -- the Default company; otherwise just u.tenant_id = ?
 ORDER BY COALESCE(NULLIF(u.preferred_name, ''), NULLIF(u.display_name, ''), u.email, u.username)
 LIMIT 5001
```

The company clause is only added on a multi-company install (`isMultiTenant()`), and the reader's own `tenant_id` decides it - NULL is the Default company, as in `peopleCompanyMatch()`.

Each row goes out as exactly `id`, `name`, `job_title`, `department`, `manager_id`. The name is `peopleName()` - preferred name, display name, then email, username or `#id`. So somebody with no name is shown **by their email**, on purpose (Ed, 2026-11-20): the box itself says there is a record to fix, where leaving them out would hide the problem. `email` and `username` never go out as fields of their own.

## 5. 🌳 The page

All in the page's `$pageScripts` nowdoc (a few hundred lines; no separate file).

- **`ocBuild()`** makes `kids` and `parent` maps from `manager_id`. A manager not in the list (left, another company, or the person themselves) makes a **root**. Roots without a team, and anybody a walk from the roots never reaches (a loop in bad data), go into the **Not in a reporting line** group - so everybody returned is somewhere on the page.
- **`ocOpen()`** draws a person's children the first time they are opened, so a big company draws one level at a time.
- **`ocReveal(id)`** opens every manager above a person (walking `parent`, bounded) and scrolls to them. On load it reveals the reader; with a single root it also opens that root.
- **`ocSearch()`** filters the list in memory (name, job title, department; 2 characters at least, 25 results).

Fonts and colours are tokens with fallbacks (`var(--font-size-lg, 14px)`, `var(--accent, #546e7a)`), so the CSS guards pass and dark mode follows the portal theme. The expand arrow is a CSS chevron (two borders, rotated), because the triangle characters render tiny in most portal fonts.

## 6. 🧪 Tests

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/portal-org-chart.php
```

15 checks, all inside a transaction that is rolled back: off / everyone / groups (outside, member, colleague outside, inactive group, none chosen), an unknown stored value reads as off, the manager and a colleague are on it, a leaver is not, a nameless person IS - named by their email - and no other `@` address is anywhere in the JSON, exactly five keys per person, and nobody from another company. On a one-company database the test adds a temporary second company first, before anything asks `isMultiTenant()` (it caches for the process), so the company rule is always exercised.

## Related pages

- [Organisation chart on the portal](Organisation-Chart-on-the-Portal)
- [Organisation chart - Developer Guide](Organisation-Chart-Developer-Guide) - the analyst chart
- [What people can do - Developer Guide](Self-Service-Portal-Actions-Developer-Guide) - the other portal switches
