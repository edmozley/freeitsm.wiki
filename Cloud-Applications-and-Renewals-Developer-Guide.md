# 🛠️ Cloud applications and renewals — Developer Guide

How manually added applications coexist with agent discovery, and how licence renewals reach Watchtower and the calendar. Shipped as **#1549–#1553** in **1.5.0**.

The user-facing page is [Cloud applications and licence renewals](Cloud-Applications-and-Renewals).

---

## 1. 📁 The files involved

Colour key: 🗄️ schema · ⚙️ shared · 🔌 API · 🖥️ page · 🌍 i18n

| 🎨 | File | What it does |
|---|---|---|
| 🗄️ | `database/freeitsm.sql` | `source`, `app_url`, `notes`, `created_by` on `software_inventory_apps` |
| 🗄️ | `includes/db_verify_schema.php` | The same four, for an existing install |
| 🔌 | `api/external/software-inventory/submit/index.php` | **The guard.** The agent may adopt a manual row, never overwrite it |
| 🔌 | `api/software/save_app.php` / `delete_app.php` | Manual-only CRUD, with three delete guards |
| 🔌 | `api/software/get_apps.php` | Adds `source` and the **seat** subquery |
| ⚙️ | `includes/software_licence_calendar.php` | Renewals → calendar. Twin of `asset_warranty_calendar.php` |
| ⚙️ | `includes/services/software.php` | Resyncs the calendar after any licence write |
| ⚙️ | `includes/watchtower_queries.php` | The Software card's three counts |
| ⚙️ | `includes/watchtower_settings.php` | Registers the card; marks it impersonal |
| 🔌 | `api/software/sync_renewal_calendar.php` | On-demand rebuild when the setting is saved |
| 🖥️ | `software/index.php`, `software/settings/index.php`, `watchtower/index.php` | The UI |

---

## 2. ⭐ The unlock nobody asked for directly

`software_licences.app_id` is **`NOT NULL`** with a foreign key to `software_inventory_apps`.

That single line is why this feature is worth more than "type in an app name". The entire licence machinery — `renewal_date`, `notice_period_days`, `quantity`, `cost`, `currency`, `portal_url`, `vendor_contact`, `purchase_date` — already existed and was **completely unreachable for anything you don't install on a machine**, because there was no app row to hang it on.

The only ways in were the inventory agent, the system-info submit and Intune. A cloud platform installs nothing, so nothing could discover it, so it could not be recorded at all.

---

## 3. 🔴 The agent may ADOPT a manual row, but must never OVERWRITE it

The agent's lookup is:

```sql
SELECT id, display_name, publisher, source FROM software_inventory_apps
 WHERE display_name = ? AND (publisher IS NULL OR publisher = ?)
```

A hand-typed *"Adobe Creative Cloud"* with **no publisher** therefore already matches what an agent later reports. **That match is correct and deliberate** — the installs should attach to the row somebody already curated rather than starting a duplicate.

What must not happen is the rest of the block running on it:

```php
if (($appRow['source'] ?? 'agent') !== 'manual') {
    // ... the "normalise to the latest values" update
}
```

The agent reports a registry `DisplayName` and `Publisher`. A person typed a name they chose, and possibly a URL and notes beside it. Letting the agent normalise would silently replace curated text with whatever an installer wrote into the registry, with nothing on screen to say it had happened. `source` stays `'manual'` for the same reason: the row's origin is a fact about **who is responsible for its fields**, not about what has since been found installed.

### Verified against the real endpoint

Posting a genuine agent payload naming a manual app returned `updated_apps: 0`, with the publisher, URL and notes intact and `install_count` going 0 → 1. Without the guard that would have been `updated_apps: 1` and a rewritten publisher.

> ⚠️ The submit endpoint authenticates with a plain `Authorization: <key>` header (no `Bearer`), against the **`apikeys`** table — not `software_api_keys`, which does not exist.

---

## 4. 🪑 Seats are not a fallback for installs

```sql
COUNT(DISTINCT d.host_id) as install_count,
(SELECT COALESCE(SUM(l.quantity), 0) FROM software_licences l
  WHERE l.app_id = a.id AND l.status = 'Active') as seats
```

⚠️ **A correlated subquery, not a second LEFT JOIN.** Joining two one-to-many tables in one `GROUP BY` multiplies the rows against each other, and `install_count` would become *hosts × licences*. The same double-counting trap that a many-to-many ticket category would have been.

The two are reported side by side because they answer different questions. A cloud app is installed nowhere, and a `0` there must not be read as "nobody uses this".

---

## 5. 📅 Renewals → the calendar

Reuses the mechanism asset warranties have used for a while rather than inventing one. `calendar_events.source` exists precisely so a generator can wipe and reinsert **its own** entries without touching anything a person typed:

```php
$conn->exec("DELETE FROM calendar_events WHERE source = 'software_renewal'");
```

A cheap full resync — licence edits are rare, the event set is small, and regenerating the lot is the only version with no drift in it.

### Two events per licence

The renewal date is when the money goes out. The **notice deadline** — `renewal_date` minus `notice_period_days` — is the last day you can still walk away, and it is the one that actually costs money. A calendar showing only the renewal tells you about the deadline on the day it is already too late.

Unlike contracts, which store their own `notice_date` column, this one is **derived**. A licence with no notice period gets no notice event: there is no deadline to miss, and defaulting to 30 days would put a fictional commitment in somebody's calendar.

### It can never fail a licence save

```php
private static function resyncRenewalCalendar(PDO $conn): void {
    try { … } catch (Throwable $e) { error_log(…); }
}
```

The licence is the record; its calendar entries are derived from it. A calendar table that is missing, mid-migration or momentarily locked must not turn *"save this licence"* into an error — the licence is already committed by the time this runs, so throwing would report a failure for something that succeeded.

---

## 6. 📊 The Watchtower card

The gap this closes: `software_licences` has carried `renewal_date` and `notice_period_days` since it shipped, and both already drove a "due soon" colour — but only for somebody who happened to open the Licences page that week. A contract expiring the same day shouted from the dashboard.

Counted with the **same three windows as Contracts** (30 days, 90 days, notice periods due) so the two cards can be read against each other. The notice window is expressed the other way round, because the date is derived rather than stored:

```sql
DATE_SUB(renewal_date, INTERVAL notice_period_days DAY)
  BETWEEN {$todaySql} AND DATE_ADD({$todaySql}, INTERVAL 30 DAY)
```

A licence with no notice period is **excluded** rather than defaulted to 30 — an invented deadline is worse than none.

Registered as **impersonal** in `wtImpersonalCards()`. A licence has no owner column at all, so scoping it to a person would hide a £12k renewal from everybody — the same reasoning already applied to Contracts.

### ⚠️ No `software_renewal_days`

An equivalent of `asset_warranty_days` was built and then **removed**. This card reports three fixed windows, so a *"warn me N days ahead"* number would change none of them — a setting that visibly does nothing. Assets can afford one because its card has a single window for it to mean.

The surviving `software_renewal_surface` key is declared as `setting_keys` on the Renewals tab in `software/settings/manifest.php` and derived by `settingKeyOwners()`, rather than being listed in the explicit block in `includes/settings_keys.php` — that block is documented as System-only.

> `capSelfCheck()` requires every `Cap::` constant to be claimed by exactly one manifest tab. Adding `SOFTWARE_RENEWALS` without the tab fails it.

---

## 7. 🔍 A finding worth recording

The claim *"nothing in FreeITSM reminds anyone about renewals"* was **wrong**, and Ed corrected it.

Watchtower already surfaced **contracts expiring** (`expiring_30d` / `expiring_90d` / `notice_periods_30d`) and **asset warranties**. Software was the only one of the three never wired in.

The mistake behind the wrong claim: a `grep` of `watchtower/` returned nothing, so the conclusion was "no reminders exist anywhere". The card data is built in **`includes/watchtower_queries.php`**, not in `watchtower/`. A negative from one shallow grep is not evidence of absence.

---

## 8. 📄 A licence under a contract (#577)

After 6.7.0 ([#577](https://github.com/edmozley/freeitsm/issues/577)) `software_licences.contract_id` (`INT NULL`, index `idx_software_licences_contract`; `ON DELETE SET NULL` in `freeitsm.sql`) names the contract a licence is bought under.

**The rule: software has no company, the contract does.** So the link is allowed to any contract the person saving can **see**, and a licence shows its contract's name only to someone who can see that contract:

```php
// SoftwareService::checkContract() - on save
[$vis, $args] = contractVisibilitySqlForScope($conn, $ctx->companyScope, 'k');
$st = $conn->prepare("SELECT 1 FROM contracts k WHERE k.id = ?$vis");

// api/software/get_licences.php - on read
[$kVis, $contractArgs] = contractVisibilitySql($conn, $analystId, 'k');
$contractCols = ", l.contract_id,
        (SELECT CONCAT(k.contract_number, ' - ', k.title) FROM contracts k WHERE k.id = l.contract_id$kVis) AS contract_label";
```

- `saveLicence()` writes `contract_id` on update **only when it is sent** - the form sends it only when it offered the field (`licenceContracts !== null`), so an analyst without Contracts cannot clear a link by saving.
- A licence linked to a contract the reader cannot see gets the option *A contract you cannot see* with that id, so saving keeps it.
- `get_licences.php?with=contracts` adds the picker list (null without Contracts access); `?contract_id=N` lists one contract's licences for `contracts/view.php` (`loadRelatedLicences()`, behind `CT_SHOW_SOFTWARE`).
- TRAP: Database Verification creates no foreign keys, so `ContractsService::deleteContract()` clears `software_licences.contract_id` itself, beside tasks, calendar events, RFPs and (since #615) purchase orders; it also detaches the contract's documents with `documentsDetachParent()`.
- `contractLinkReady()` guards every use - before Database Verification the field is hidden and nothing is written.

Tests: `tests/software-licence-contract.php` (9 checks, including the list endpoint over HTTP).

Not in this (yet): keeping the licence's renewal date and notice period in step with the contract's - the requester called that a bonus; the link is the part that removes the double entry from view.

## See also

- [Cloud applications and licence renewals](Cloud-Applications-and-Renewals) — the user-facing page
- [Software](Software) · [Watchtower](Watchtower) · [Scheduled Tasks](Scheduled-Tasks)
