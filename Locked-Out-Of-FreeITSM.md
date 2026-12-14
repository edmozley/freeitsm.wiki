# 🔑 Locked out of FreeITSM?

Every way back in when nobody can sign in - most often after setting up single sign-on. Work out which case you are in, get an administrator in, and stop it happening again.

> 📄 **The same guide as a PDF:** [Locked out of FreeITSM (PDF)](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/guides/Locked-Out-Of-FreeITSM.pdf) - handy when you are working away from the install.

> ⚠️ **Before you change anything in the database, take a backup of it.** Every change below touches only a few rows, but a backup makes each one safe to undo. The queries in [section 2](#2-ask-the-database-read-only) only read.

---

## 1. Which case are you in?

| What you see | Most likely cause | Go to |
|---|---|---|
| Everyone is refused with *"Your account is not in the group that gives analyst access"* | Entra sends no groups at all, or the **Analyst group** does not match what it sends | [2](#2-ask-the-database-read-only), then [3](#3-entra-sends-no-groups) or [4](#4-the-analyst-group-is-a-name) |
| The administrator gets *"This account signs in with single sign-on"* | The admin account was moved onto single sign-on (by hand, or copied from a team) | [5](#5-get-an-administrator-in) or [6](#6-the-recovery-switch-662-and-later) |
| There is no password box on the login page | **Allow local login** is off - the form is only hidden | [5](#5-get-an-administrator-in) |
| *"Account locked"* or *"too many attempts from your network"* | The lockout or IP ban after wrong passwords | [7](#7-lockouts-and-ip-bans) |

> 💡 **The quickest way in, whatever the cause:** open `https://<your FreeITSM address>/login?local=1`. It always shows the password form, and an administrator with a FreeITSM password can always use it - even with *Allow local login* switched off.

## 2. Ask the database (read-only)

FreeITSM writes down the groups the provider sent at the most recent sign-in attempt (`auth_providers.oidc_groups_last_seen`) and keeps every group it has ever received (`sso_groups_seen`). One query compares those with your **Analyst group** and says what is wrong in plain words.

**First, get fresh evidence:** ask one person who *should* be an analyst to try signing in with single sign-on once. They will be refused - that is expected - and their attempt is what the query reads.

Then run this against the FreeITSM database. It works on MySQL 8 and later and on MariaDB, and changes nothing.

```sql
SELECT
  x.id,
  x.display_name,
  x.analyst_group_setting,
  x.setting_looks_like_guid,
  x.setting_is_name_of_entra_group,
  x.last_sign_in_by,
  x.last_sign_in_at_utc,
  x.groups_sent_at_last_sign_in,
  x.setting_in_last_sign_in,
  x.setting_ever_sent_by_entra,
  CASE
    WHEN x.analyst_group_setting IS NULL OR x.analyst_group_setting = ''
      THEN 'No Analyst group is set - the group check is off, so it is not the cause'
    WHEN x.last_sign_in_at_utc IS NULL
      THEN 'Nobody has signed in since group reading was switched on - no evidence yet'
    WHEN COALESCE(x.groups_sent_at_last_sign_in, 0) = 0
      THEN 'Entra sent NO groups at the last sign-in: the groups claim is missing from the app registration, or the person is in more than 200 groups'
    WHEN x.setting_in_last_sign_in = 1
      THEN 'The Analyst group WAS in the last sign-in - the group setting is not the cause; check the account (auth_provider_id, is_active)'
    WHEN x.setting_looks_like_guid = 0 AND x.setting_is_name_of_entra_group IS NOT NULL
      THEN 'CONFIRMED: the Analyst group is set to a group NAME, but Entra sends GUIDs - use the GUID shown in setting_is_name_of_entra_group'
    WHEN x.setting_looks_like_guid = 0
      THEN 'CONFIRMED (most likely): the Analyst group is a name, not a GUID, and it is not among the groups Entra sent'
    ELSE 'The Analyst group is a GUID but was not in the last sign-in: that person is not in the group, or it is the wrong GUID'
  END AS verdict
FROM (
  SELECT
    p.id,
    p.display_name,
    p.oidc_analyst_group AS analyst_group_setting,
    p.oidc_analyst_group REGEXP '^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$' AS setting_looks_like_guid,
    (SELECT GROUP_CONCAT(CONCAT(d.display_name, ' = ', d.external_id) SEPARATOR '; ')
       FROM directory_groups d
      WHERE LOWER(d.display_name) = LOWER(p.oidc_analyst_group)) AS setting_is_name_of_entra_group,
    JSON_UNQUOTE(JSON_EXTRACT(p.oidc_groups_last_seen, '$.who')) AS last_sign_in_by,
    JSON_UNQUOTE(JSON_EXTRACT(p.oidc_groups_last_seen, '$.at'))  AS last_sign_in_at_utc,
    JSON_LENGTH(p.oidc_groups_last_seen, '$.groups')            AS groups_sent_at_last_sign_in,
    JSON_SEARCH(LOWER(p.oidc_groups_last_seen), 'one', LOWER(p.oidc_analyst_group), NULL, '$.groups') IS NOT NULL AS setting_in_last_sign_in,
    (SELECT COUNT(*) FROM sso_groups_seen s
      WHERE s.provider_id = p.id AND LOWER(s.group_name) = LOWER(p.oidc_analyst_group)) AS setting_ever_sent_by_entra
  FROM auth_providers p
  WHERE p.protocol = 'oidc'
) x;
```

You get one row per single sign-on provider. Note its `id` - the steps below call it `<provider id>`.

| Verdict starts with | What it means | What to do |
|---|---|---|
| **Entra sent NO groups** | The sign-in had no groups in it at all, so nobody can match the Analyst group. | [Section 3](#3-entra-sends-no-groups) |
| **CONFIRMED: the Analyst group is set to a group NAME** | The setting is the name of an imported Entra group; Entra sends that group's code instead. | [Section 4](#4-the-analyst-group-is-a-name), with the code shown in `setting_is_name_of_entra_group` |
| **CONFIRMED (most likely): the Analyst group is a name** | The setting is not a code and was not among the groups sent. | [Section 4](#4-the-analyst-group-is-a-name); copy the group's Object ID from the Entra admin centre |
| **The Analyst group is a GUID but was not in the last sign-in** | The setting is a code, but not one this person's sign-in carried. | Check they are a member, and that it is the right group's code |
| **The Analyst group WAS in the last sign-in** | The group setting is fine. | Look at the account itself - [section 5](#5-get-an-administrator-in) |
| **No Analyst group is set** | The group check is off. | The refusal comes from the account, not the group - [section 5](#5-get-an-administrator-in) |
| **Nobody has signed in since group reading was switched on** | No evidence yet. | Have someone try once, then run the query again |

> 📌 **Run it before you fix anything.** The record only holds the most recent attempt: after a fix, the query describes the fixed state, not the problem you had.

## 3. Entra sends no groups

The most common cause. FreeITSM can only check the Analyst group against groups the provider puts in the sign-in, and Microsoft Entra ID does not put any in until you ask it to.

1. In the Entra admin centre open **App registrations → your FreeITSM app → Token configuration**.
2. Choose **Add groups claim**, tick *Security groups* (or *Groups assigned to the application*), and save.
3. Have an analyst sign in again. They get in straight away; nothing needs changing in FreeITSM.

Someone in more than 200 groups gets no list at all, even with the claim. Choose *Groups assigned to the application* and assign the analyst group to the app, so the list stays short.

> ✅ **From 6.6.2** FreeITSM refuses to save an Analyst group until the provider has sent at least one group, so this can no longer lock everyone out: set *where the groups come from*, sign in once, then choose the group from the list.

## 4. The Analyst group is a name

**Entra ID sends each group as its object ID** - a code such as `3f2b9c1e-8a4d-4e6f-9b21-7c5d0e8a1f34` - not its name. A setting that holds the name matches nobody. Find the code:

```sql
SELECT external_id, display_name
FROM directory_groups
WHERE display_name LIKE '%<part of the group name>%';
```

`external_id` is the code (you can also copy the group's **Object ID** from the Entra admin centre). Then either put the code in:

```sql
UPDATE auth_providers
SET oidc_analyst_group = '<the code>'
WHERE id = <provider id>;
```

or switch the group check off for now and set it properly from the screen once you are in:

```sql
UPDATE auth_providers
SET oidc_analyst_group = NULL
WHERE id = <provider id>;
```

> ⚠️ **Before switching the check off, look at `auto_create_analysts`** for that provider. If it is `1`, anyone in your tenant who signs in while the check is off is given an analyst account. Switch it off for the time being with `UPDATE auth_providers SET auto_create_analysts = 0 WHERE id = <provider id>;` and back on afterwards.

## 5. Get an administrator in

With **Allow local login** off, the password form is hidden - but an administrator's FreeITSM password still works. Open `https://<your FreeITSM address>/login?local=1` to get the form back.

If the administrator is told *"This account signs in with single sign-on"*, the account has been moved onto single sign-on. Find it:

```sql
SELECT id, username, email, is_active, is_admin,
       auth_provider_id, auth_follow_team, failed_login_count, locked_until
FROM analysts
WHERE is_admin = 1;
```

A value in `auth_provider_id` means the password form refuses that account. Use the [recovery switch](#6-the-recovery-switch-662-and-later) (6.6.2 and later, no database change), or make it a password account again:

```sql
UPDATE analysts
SET auth_provider_id = NULL,
    auth_follow_team = 0,
    failed_login_count = 0,
    locked_until = NULL,
    is_active = 1
WHERE id = <admin id>;
```

`auth_follow_team = 0` stops a team's sign-in method being copied back onto the account.

### If the administrator password is lost as well

```bash
php -r "echo password_hash('Choose-A-Long-Password-1', PASSWORD_DEFAULT);"
```

On Docker, run it inside the app container (`docker compose exec app php -r "..."`). Then store the hash, and make FreeITSM ask for a new password at the next sign-in:

```sql
UPDATE analysts
SET password_hash = '<the hash printed above>',
    must_change_password = 1
WHERE id = <admin id>;
```

## 6. The recovery switch (6.6.2 and later)

When no administrator can get in, someone with access to the server can bring the password form back without touching the database:

| Install | Add |
|---|---|
| A normal install | `define('FREEITSM_FORCE_LOCAL_LOGIN', true);` in `db_config.php` |
| Docker | `FREEITSM_FORCE_LOCAL_LOGIN=1` in the container's environment (for example `docker-compose.override.yml`), then restart it |

While it is on, the login page opens on the password form and any **active administrator** can sign in with their FreeITSM password - even one moved onto single sign-on. Nobody else gains anything, and the lockout and IP ban still apply. **System → [Security overview](Security-Overview)** shows a warning until you take it out again: do that as soon as you have fixed the cause.

Why a file and not a setting: settings live in the database, and the database is exactly what a locked-out administrator cannot change from the browser. Only someone with access to the server can set it, so it opens nothing an attacker on the web could reach.

## 7. Lockouts and IP bans

Too many wrong passwords lock the account for a while; too many failed attempts from one address ban the address. Both end on their own. To end them now:

```sql
UPDATE analysts
SET failed_login_count = 0, locked_until = NULL
WHERE id = <admin id>;

DELETE FROM rate_guard
WHERE scope = 'login' AND subject = '<your IP address>';
```

## 8. Once you are in

1. Open **System → Single Sign-On** and your provider. The **Groups seen** table lists every group code the provider has sent. Give the ones you use a name - from then on the lists show the name, but store the code.
2. Choose the **Analyst group** from the list, never by typing it. If it shows *not seen yet*, nobody has signed in with that group yet: do not save until it is in the list.
3. Test with a second browser (or a private window) **before** you sign out: sign in as an analyst in the group and check they get in.
4. If you switched `auto_create_analysts` off, switch it back on. If you used the recovery switch, take it out.

> 🔑 **Keep a way back in.** One administrator with a FreeITSM password and no single sign-on means a mistake in the sign-in settings can always be undone from the screen. From 6.6.2, System → Single Sign-On shows the `?local=1` address and how many administrators it lets in as soon as you untick *Allow local login*, asks before saving, and turns red when there are none.

![The note under Allow local login](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/sso-local-off-note.png)

## Checklist

- [ ] Database backed up
- [ ] Someone tried once, then the query in section 2 run - verdict noted
- [ ] Groups claim added in the Entra app registration (if no groups were sent)
- [ ] Analyst group set to the code, or cleared (with `auto_create_analysts` checked)
- [ ] Administrator in: `?local=1`, the recovery switch, or a password account again
- [ ] Lockout and IP ban cleared if needed
- [ ] Analyst group chosen from the list and tested in a second browser
- [ ] Recovery switch taken out; `auto_create_analysts` back as it was

---

## For developers

| File | What it does |
|---|---|
| `includes/local_login_recovery.php` | `localLoginForced()` (the switch) and `localLoginAdminCount()` (active admins not assigned to a provider) |
| `auth/login.php` | The switch opens the password form and lets an SSO-assigned **administrator** through the password check |
| `api/system/save_sso_provider.php` | Refuses a new or changed Analyst group while `sso_groups_seen` has no row for the provider |
| `system/sso/index.php` | The note and confirmation under *Allow local login* |
| `includes/security_overview.php` | Warnings: the switch is on; local login off with no admin able to use a password |
| `docker/config.php`, `db_config.sample.php`, `includes/config_requirements.php` | Where the switch is set and listed |
| `tests/sso-lockout-recovery.php` | 19 checks on a scratch database, each with its control |

The save check, from `api/system/save_sso_provider.php`:

```php
$fAnalyst = (string)($vals[array_search('oidc_analyst_group', $cols, true)] ?? '');
$storedAnalyst = (string)($existing['oidc_analyst_group'] ?? '');
if ($protocol === 'oidc' && $fAnalyst !== '' && strcasecmp($fAnalyst, $storedAnalyst) !== 0) {
    $seenCount = 0;
    if ($id > 0) {
        try {
            $sc = $conn->prepare('SELECT COUNT(*) FROM sso_groups_seen WHERE provider_id = ?');
            $sc->execute([$id]);
            $seenCount = (int)$sc->fetchColumn();
        } catch (Throwable $e) { $seenCount = 1; }   // cannot tell: do not block
    }
    if ($seenCount === 0) {
        bail('This provider has not sent any groups yet, so an Analyst group would refuse every analyst. ' /* ... the fix ... */);
    }
}
```

Only a **new or changed** value is checked, so a working provider is never blocked on re-save. It counts `sso_groups_seen`, not `oidc_groups_last_seen`: one sign-in that sent nothing must not hide groups seen before.

The switch in the login page, from `auth/login.php`:

```php
$recoveryAdmin = false;
if ($analyst && $assignedProviderId > 0 && localLoginForced()) {
    $adm = $conn->prepare('SELECT is_admin FROM analysts WHERE id = ?');
    $adm->execute([(int)$analyst['id']]);
    $recoveryAdmin = (int)$adm->fetchColumn() === 1;
}
```

A recovery administrator then takes the ordinary local branch: `password_verify()`, lockout and IP ban unchanged. See also [Single Sign-On](Single-Sign-On#break-glass--sso-only-mode), [Installation](Installation#getting-back-in-when-single-sign-on-locks-everyone-out) and [Code traps](Code-Traps).
