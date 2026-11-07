# 🟦 Microsoft Entra ID

If your organisation runs on Microsoft 365, Entra ID already holds your people, their managers and their groups. FreeITSM can use it in four ways: for signing in, for importing people before they ever sign in, for giving Intune laptops to the right person, and for drawing the organisation chart.

This page is the front door. It says what each part does, the order to set them up in, and where each one is documented. Most of the detail lives on pages shared with LDAP and CardDAV, because all three use the same import engine.

The whole Entra integration is tracked in issue [#234](https://github.com/edmozley/freeitsm/issues/234). Most of it was built by [vsc55](https://github.com/vsc55).

---

## What you get

| Part | What it does | Since | Page |
|---|---|---|---|
| 🔑 **Signing in** | Analysts and portal users sign in with their Microsoft account | - | [Single Sign-On](Single-Sign-On) |
| 📥 **Importing people and groups** | People, managers, job titles and groups come across from Entra, so a new starter exists before their first sign-in | 4.7.0 | [Importing people from Microsoft Entra ID](Importing-People-from-Entra-ID) |
| 🏷️ **Group names in sign-in mappings** | Entra sends groups as long ids. Imported groups get their real names, so the team and role mappings read "Finance" rather than `78d21822-…` | 4.7.0 | [Single Sign-On](Single-Sign-On) |
| 💻 **Intune primary user** | An asset nobody holds is given to its device's primary user in Intune, matched by Entra object id, never by name | 4.8.0 | [Assets - Intune integration](Assets#intune-integration) |
| 🏢 **Organisation chart** | Who reports to whom, from the managers the import brings in | 4.8.0 | [Organisation chart](Organisation-Chart) |
| ⏱️ **Importing on a schedule** | The import runs once a day by itself, with LDAP and CardDAV | 4.8.0 | [Scheduled tasks](Scheduled-Tasks) |

## Set it up in this order

1. **Sign-in first.** Add a Microsoft Entra provider under **System → Authentication**. The issuer is `https://login.microsoftonline.com/<tenant-id>/v2.0`. See [Single Sign-On](Single-Sign-On).
2. **Then the import.** Make a separate app registration with `User.Read.All` and `GroupMember.Read.All`, connect it to the same provider, press **Preview**, then **Import now**. See [Importing people from Microsoft Entra ID](Importing-People-from-Entra-ID).
3. **Then Intune, if you use it.** Switch on **Assets → Settings → Intune → Assign assets to their primary user in Intune**. It only works for people the import brought in, because it matches on their Entra object id.
4. **The organisation chart needs nothing.** It appears under **People → Organisation** once managers have been imported.

The order matters less than it looks, with one catch. People the import creates can sign in straight away, to the same record. But somebody who signed in *before* the import already has a record, and the import only finds it by sign-in name or email. Whether it then takes that record over is up to **When somebody is already here** on the import's settings. Check that setting before the first import, and use **Preview** to see who it would match.

## Not built yet

These are part of [#234](https://github.com/edmozley/freeitsm/issues/234) but aren't in a release yet. Each is in its own pull request.

| Part | What it will do | Where |
|---|---|---|
| 👥 **Groups in People** | A group filter on the People list, a Groups tab with a page per group, and groups on a person's and a company's page | [PR #237](https://github.com/edmozley/freeitsm/pull/237) |
| 🛡️ **Imported people can't be deleted** | Today, deleting an imported person loses their history, and the next import creates them again as somebody new. This will refuse the delete and say why | [PR #238](https://github.com/edmozley/freeitsm/pull/238) |
| 📜 **Group moves in the history** | The run history will say who joined and left each group, not just how many | [PR #238](https://github.com/edmozley/freeitsm/pull/238) |
| ⏱️ **A schedule per source** | Choose hourly to daily for each source, rather than once a day for all | [PR #239](https://github.com/edmozley/freeitsm/pull/239) |

One known limit has no pull request yet: when a leaver's email or sign-in name goes to a new starter, the import shows a conflict and leaves the new starter out. There's no screen to separate the two. See [When a sign-in name or email is reused](Importing-People-from-Entra-ID#when-a-sign-in-name-or-email-is-reused).

## For developers

- [Entra directory sync - developer guide](Entra-Directory-Sync-Developer-Guide): Graph calls, the identity rules, the first sign-in
- [Directory sync - developer guide](Directory-Sync-Developer-Guide) and [Extending directory sync](Extending-Directory-Sync): the engine Entra shares with LDAP and CardDAV
- [Asset reconciliation - developer guide §6b](Asset-Reconciliation-Developer-Guide#6b-%EF%B8%8F-holders-from-intune--intuneassignprimaryusers): the Intune primary-user match
- [Organisation chart - developer guide](Organisation-Chart-Developer-Guide)

**Pull request reviews**, each saying what was checked and what was changed:

- [Microsoft Entra ID import (#235)](Entra-Directory-Sync-PR-Review)
- [Assets from their Intune primary user (#236)](Intune-Primary-User-PR-Review)
- [Organisation chart (#242)](Organisation-Chart-PR-Review)

## Also from Microsoft, but not Entra

These use Microsoft services but don't depend on Entra ID being set up as above:

- [Microsoft Teams channel](Microsoft-Teams) and [Microsoft Teams alerts](Microsoft-Teams-Alerts)
- Microsoft 365 mailboxes for email tickets: see [Mailbox authentication](Mailbox-Authentication)
- Exchange calendar sync: see [Ticket calendar sync](Ticket-Calendar-Sync)
