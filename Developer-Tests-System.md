# 🧪 Developer Tests — System & infrastructure

Part of [Developer Tests](Developer-Tests). Database verification, `config.php`,
containers, clocks and the status portal.

🔑 **Every test on this page exists because the fault was invisible on a
developer's machine.** A UTC bug does not show on a server whose clock is already
UTC. An `open_basedir` bug does not show where `open_basedir` is unset. A
`config.php` bug does not show on the one install whose `config.php` *is* the
repository's. So these tests deliberately **do not ask "does it work here"** —
they ask the structural question, or they recreate the hostile condition on
purpose.

| Test | Needs |
|---|---|
| [`trust-center.php`](#teststrust-centerphp) | A TEST install (`FREEITSM_TEST_DATABASE`) |
| [`db-verify-indexes/run.php`](#testsdb-verify-indexesrunphp) | Nothing — **this is the one CI runs** |
| [`corner-spacing-guard.php`](#testscorner-spacing-guardphp) | Nothing (files only) - in CI |
| [`import-log.php`](#testsimport-logphp) | Nothing (no database) - in CI |
| [`spreadsheet-sheet-choice.php`](#testsspreadsheet-sheet-choicephp) | Nothing (temporary workbooks) - in CI |
| [`files-rename-redraw.php`](#testsfiles-rename-redrawphp) | Nothing (reads files-desktop.js) - in CI |
| [`sso-login-log.php`](#testssso-login-logphp) | Database (a ZZ provider, removed) + HTTP |
| [`project-task-visibility.php`](#testsproject-task-visibilityphp) | Database (ZZPTV analysts, project and tasks, removed) |
| [`project-report.php`](#testsproject-reportphp) | Database and the web address (a ZZREP project, two analysts, removed) |
| [`lms-policies.php`](#testslms-policiesphp) | Database (ZZ rows, removed) + HTTP |
| [`lms-policies-stage2.php`](#testslms-policies-stage2php) | Database (ZZ rows, removed) |
| [`bug-fixes-5-1.php`](#testsbug-fixes-5-1php) | Nothing |
| [`accounts.php`](#testsaccountsphp) | Database (rolled back) |
| [`accounts-http.php`](#testsaccounts-httpphp) | Database + HTTP + Chrome |
| [`purchase-orders.php`](#testspurchase-ordersphp) | Database |
| [`purchase-orders-api.php`](#testspurchase-orders-apiphp) | Database + HTTP |
| [`purchase-order-cost-centre-billing.php`](#testspurchase-order-cost-centre-billingphp) | Database (ZZ rows, removed) + HTTP |
| [`purchase-order-approvals.php`](#testspurchase-order-approvalsphp) | Database (ZZ rows, removed) |
| [`purchase-orders-settings.php`](#testspurchase-orders-settingsphp) | Database + HTTP |
| [`purchase-order-tax.php`](#testspurchase-order-taxphp) | Database (ZZ rows, removed) |
| [`purchase-order-budgets.php`](#testspurchase-order-budgetsphp) | Database (ZZ rows, removed) |
| [`purchase-order-send.php`](#testspurchase-order-sendphp) | Database + a local SMTP catcher |
| [`purchase-order-lines.php`](#testspurchase-order-linesphp) | Database (ZZ rows, removed) |
| [`purchase-order-lifecycle.php`](#testspurchase-order-lifecyclephp) | Database (ZZ rows, removed) |
| [`purchase-order-document-view.php`](#testspurchase-order-document-viewphp) | Database (ZZ rows, removed) + HTTP |
| [`purchase-order-company-workflow.php`](#testspurchase-order-company-workflowphp) | Database (a ZZ second company, removed) + HTTP |
| [`purchase-order-parties.php`](#testspurchase-order-partiesphp) | Database (ZZ suppliers, contacts, POs, removed) + HTTP |
| [`purchase-order-companies.php`](#testspurchase-order-companiesphp) | Database (a ZZ second company, removed) |
| [`purchase-order-assistant.php`](#testspurchase-order-assistantphp) | Database (ZZ rows, removed); optional stand-in AI |
| [`purchase-order-assistant-chat.php`](#testspurchase-order-assistant-chatphp) | Database + the stand-in AI server it starts |
| [`purchase-order-party.php`](#testspurchase-order-partyphp) | Database (ZZ rows, removed) |
| [`purchase-order-link-search.php`](#testspurchase-order-link-searchphp) | Database (ZZ rows, removed) |
| [`project-budget-accounts.php`](#testsproject-budget-accountsphp) | Database (+ HTTP) |
| [`project-task-accounts.php`](#testsproject-task-accountsphp) | Database (+ HTTP) |
| [`project-income-lines.php`](#testsproject-income-linesphp) | Database (+ HTTP) |
| [`project-account-breakdown.php`](#testsproject-account-breakdownphp) | Database (+ HTTP) |
| [`project-documents-api.php`](#testsproject-documents-apiphp) | Database + HTTP |
| [`contract-documents-api.php`](#testscontract-documents-apiphp) | Database + HTTP |
| [`config-not-load-bearing.php`](#testsconfig-not-load-bearingphp) | Nothing |
| [`container-detection.php`](#testscontainer-detectionphp) | Nothing |
| [`docker-php-extensions.php`](#testsdocker-php-extensionsphp) | Nothing - CI runs it |
| [`docker-storage-volumes.php`](#testsdocker-storage-volumesphp) | Nothing |
| [`header-ids-unique.php`](#testsheader-ids-uniquephp) | Nothing - CI runs it |
| [`waffle-script-present.php`](#testswaffle-script-presentphp) | Nothing |
| [`files-s3-followups.php`](#testsfiles-s3-followupsphp) | Database (one transaction, rolled back) and temporary folders; no S3 server |
| [`php-version-guard.php`](#testsphp-version-guardphp) | Docker (PHP 7.4, 8.4); section 0 needs nothing |
| [`cap-enum-usage.php`](#testscap-enum-usagephp) | Nothing |
| [`ai-provider-enum.php`](#testsai-provider-enumphp) | Nothing (a local stand-in server) |
| [`ticket-link-relation.php`](#teststicket-link-relationphp) | Database (one transaction, rolled back) |
| [`utc-connection.php`](#testsutc-connectionphp) | Database (temporary table only) |
| [`service-status-portal.php`](#testsservice-status-portalphp) | Database |
| [`portal-home-layout.php`](#testsportal-home-layoutphp) | Database (a ZZ portal user and seven tickets, removed; the layout settings put back) + HTTP |
| [`portal-designer.php`](#testsportal-designerphp) | Database (designs for two made-up companies and a ZZ portal user, removed; a stored default design put back) |
| [`api-portal-design.php`](#testsapi-portal-designphp) | Database (the default and one company's design, put back; a ZZ non-administrator analyst, removed) + HTTP |
| [`cost-centres.php`](#testscost-centresphp) | Database (rolled back) |
| [`cost-centre-observers.php`](#testscost-centre-observersphp) | Database (ZZ rows, removed) + HTTP |
| [`report-packs-po-cost-centres.php`](#testsreport-packs-po-cost-centresphp) | Database (rolled back) |
| [`report-pack-note-wrap.php`](#testsreport-pack-note-wrapphp) | Chrome (a one-off page, removed) - no database |
| [`cost-centre-assign.php`](#testscost-centre-assignphp) | Database (rolled back) |
| [`system-settings-search/run.php`](#testssystem-settings-searchrunphp) | Nothing |
| [`analyst-lifecycle.php`](#testsanalyst-lifecyclephp) | Database |
| [`money.php`](#testsmoneyphp) | Nothing |
| [`display-order.php`](#testsdisplay-orderphp) | Nothing |
| [`backup-manifest.php`](#testsbackup-manifestphp) | Database (Files storage settings switched to a ZZ S3 value for one check, put back) |
| [`project-plan-order.php`](#testsproject-plan-orderphp) | Database (a ZZPO project, removed) |
| [`projects-assistant-reads.php`](#testsprojects-assistant-readsphp) | Database (a ZZPR project, removed) |
| [`job-health.php`](#testsjob-healthphp) | Database (a made-up job key, removed) |
| [`job-run-details.php`](#testsjob-run-detailsphp) | Database (ZZ assets, Intune batches and a run, removed) |
| [`project-numbering.php`](#testsproject-numberingphp) | Database (ZZPN lists and projects, removed; numbering settings put back) |
| [`job-logs.php`](#testsjob-logsphp) | Database (ZZ runs and settings, put back), a temporary folder, and the install's `logs/` for the HTTP part |
| [`domain-transfer-lock.php`](#testsdomain-transfer-lockphp) | Nothing |
| [`domain-status-checks.php`](#testsdomain-status-checksphp) | Database (a zz- domain and a ZZ status, removed) |
| [`domain-cost-centre.php`](#testsdomain-cost-centrephp) | Database (zzcc domains and a ZZCC cost centre, removed) |
| [`job-scheduler.php`](#testsjob-schedulerphp) | Database (job_schedules rows; never starts a real job) |
| [`domains-internal-endpoints.php`](#testsdomains-internal-endpointsphp) | Nothing for parts 1-2 (local TLS servers it starts); part 3 the database (zz- rows, removed) |
| [`domains-expected-records.php`](#testsdomains-expected-recordsphp) | Nothing for part 1 (a stub resolver); part 2 the database (zz- rows, removed) |
| [`pdf-writer.php`](PDF-Writer-Developer-Guide#9-testing) | The web server and Chrome or Edge - no database |
| [`domains-split-dns.php`](Split-DNS-Developer-Guide#9-tests---testsdomains-split-dnsphp) | Database - one transaction, always rolled back |
| [`tenant-support.php`](#teststenant-supportphp) | Database - one transaction, always rolled back |
| [`api-domain-monitoring.php`](#testsapi-domain-monitoringphp) | Database **and** the install's URL (zz- domain and API keys, removed) |

---

## `tests/page-shell.php`

The [page shell](Page-Shell) ([#552](Issue-552-Lease-Page-Cut-Off-On-Desktop)), in headless Chrome. Finds every page with `<body class="page-shell">` by itself; for each, at 1600x900, 900x600 and 390x740, adds 3000px of content and a marker to the end of `.page-shell-main`, scrolls only what a person could scroll, and checks the marker is on screen and the box ends inside the window. **Control** above phone width: with the class taken off, the marker cannot be reached. Needs `FREEITSM_BASE_URL`; writes nothing.

```bash
FREEITSM_BASE_URL=http://localhost/<install> php tests/page-shell.php
```

## `tests/db-verify-indexes/run.php`

### What it tests

That the index backfill list understands `FULLTEXT`.

`database/freeitsm.sql` builds a **new** install; Database Verification upgrades
an **existing** one. Indexes bridge the two through a **generated mirror**
(`includes/db_verify_indexes.php`), so a grown install can be given an index it
never received. That mirror used to record a single boolean per index — unique or
not — which had nowhere to put a third kind.

Full-text search needs that third kind, and getting it wrong fails **quietly**:

1. **Type loss.** A `FULLTEXT KEY` parsed as an ordinary `KEY` still produces the
   right *number* of indexes, so a count check passes while **every full-text
   search silently returns nothing on upgraded installs**.
2. **The truthy trap.** The old third element was a bool read as
   `$unique ? 'UNIQUE KEY' : 'KEY'`. The new one is a string — and the string
   `'key'` is **truthy**, so any code path still using that ternary would build a
   **UNIQUE index over columns full of duplicates**.
3. **Drift.** The mirror is generated, so the generator and the drift self-check
   must agree about what an index "is". They share one parser precisely so they
   cannot disagree, and this suite pins that.

### Run it

```
php tests/db-verify-indexes/run.php
```

32 assertions, needs nothing.

🔑 **This is the only test currently wired into CI**, via `schema-drift.yml`,
which also runs `php scripts/gen_db_verify_indexes.php --check`.

### If it fails

The CI job will have failed too. A drift failure means the generated mirror and
`freeitsm.sql` disagree — regenerate the mirror rather than hand-editing it, and
work out which of the two files is actually wrong before you do.

---

## `tests/config-not-load-bearing.php`

### What it tests

That **`config.php` is not load-bearing**.

🔴 A change once put `dbConnectionOptions()` *into* `config.php` and pointed eleven
callers at it. But `config.php` is the **operator's file**: it ships as a template
carrying a credentials path, so every install edits it once and keeps that copy,
and the Docker image copies `docker/config.php` straight over the top. Upgrading
therefore delivered the callers and **left the definition behind** — HTTP 500,
empty body, every page in the product.

🔑 **The rule: `config.php` is for values the operator chooses. Behaviour lives in
`includes/`, which upgrades with the product.**

### How it works

⚠️ **Why the ordinary suite could not catch it:** the development machine's
`config.php` *is* the repository's `config.php`. On the one install where that file
is not customised, the function was present and everything worked.

So this test **never asks "does it work here"**. It asks the structural question:
does `config.php` declare any functions at all?

### Run it

```
php tests/config-not-load-bearing.php
```

13 assertions, needs nothing.

### If it fails

Something executable has been added to `config.php`. Move it into `includes/` and
have `config.php` call it. Remember `docker/config.php` is a *different file* with
different contents — it defines `DB_PASSWORD` and other things a hand install must
never have — so do not try to reconcile the two.

---

## `tests/container-detection.php`

### What it tests

`storagePersistenceInContainer()`, which gates the warning that tells an operator
that `docker compose up -d --build` is about to **destroy their uploads,
unrecoverably**. If it wrongly answers "no", the warning silently stops appearing
for the only people it was ever written for.

🔴 **The failure mode is invisible on a development machine.** It only appears when
`open_basedir` is set, which no developer here has, and its symptom is not an
error but **silence**. That is exactly how the reported bug reached a user.

### How it works

It **drives PHP as a subprocess with the restriction switched on**, rather than
testing the function in-process — the condition cannot be created any other way.

⚠️ **It also guards against the wrong fix.** The reported warning goes away if you
simply re-point the check at a path `open_basedir` allows — and that tests clean
on any machine not running Docker, because there the right answer is `false`
anyway. **Case 5 fails if anybody does that.**

### Run it

```
php tests/container-detection.php
```

12 assertions. Reads only: no database, no writes, nothing outside the repo.

### If it fails

If case 5 is the red one, read the warning above before "fixing" it — you are
probably about to make the test pass and the feature stop working.

---

## `tests/utc-connection.php`

### What it tests

The **database connection's clock**.

MySQL evaluates `NOW()`, `CURRENT_TIMESTAMP` and `CURDATE()` in the connection's
**session** time zone. That defaulted to `SYSTEM` — the database server's own
clock — while FreeITSM stores every instant in UTC. So any `INSERT` that did not
name a datetime column wrote a **local wall clock** through the column's
`DEFAULT CURRENT_TIMESTAMP`, and the screen read it back as a UTC instant. A note
came out the server's own offset into the future.

🔴 **The fault is invisible on a server whose clock is already UTC**, which is most
of them and every sensible container. **A suite that only ever runs on such a
machine agrees with the bug.**

So the assertions do not ask *"is the value right"*. They ask **"is the
connection's clock UTC"**, and then prove the consequence on a scratch table.

### Run it

```
php tests/utc-connection.php
```

Safe: writes only to a `TEMPORARY` table, which exists for this connection only
and disappears when the script ends. Nothing in the real schema is touched.

### If it fails

The connection is not being set to UTC. Every `DEFAULT CURRENT_TIMESTAMP` on the
install is now writing local time into a column everything else reads as UTC —
and on a UTC server you will not see it. Fix the connection setup, not the
columns.

---

## `tests/service-status-portal.php`

### What it tests

Internal versus external incident updates. **The point of this file is that an
internal update never reaches the portal.** Everything else is secondary, so each
check is written from the side that must be **refused** as well as the side that
must work.

### How it works

⚠️ It puts the portal settings back **exactly as it found them**. They are global,
and *a test that leaves the portal publishing would be worse than no test.*
`ZZSS`-named rows, removed including on failure.

### Run it

```
php tests/service-status-portal.php
```

### If it fails

An internal update reaching the portal is a disclosure to every customer at once —
internal updates are where engineers write frankly about what broke. Treat as
blocking.

If the run dies part-way, **check the portal settings by hand** before doing
anything else; the restore may not have run.
---

## `tests/api-portal-design.php`

### What it tests

System -> Portal home page's endpoint and page ([developer guide](Portal-Designer-Developer-Guide#stage-2-the-designer-screen)), over HTTP. 16 checks: a non-administrator gets 403 reading or saving, and is sent away from the page; a company that does not exist is refused and nothing is stored for it; a design with a widget twice comes back with the reason and nothing is stored; save, read back (the heading kept), what a company without its own inherits (the default once one is stored), its own design, remove, an unknown action refused; the page loads for an administrator.

### How it works

The default design and one real company's design are read first and put back exactly; a ZZ non-administrator analyst is added and removed. Sessions are written per call.

### Run it

```
FREEITSM_TEST_URL=http://localhost/<test install> php tests/api-portal-design.php
```

### If it fails

A non-administrator reaching the endpoint is a permissions hole - treat as blocking. A design stored for a company that does not exist would quietly apply to a company made later with that id.

---

## `tests/portal-designer.php`

### What it tests

The portal designer's page model (`includes/portal_designer.php`, [developer guide](Portal-Designer-Developer-Guide)). 36 checks:

- the **Classic template is the 7.8.0 page**, block for block, and Cards is #619's arrangement with the Appearance button settings;
- `portalDesignValidate()` refuses an unknown look, layout or widget, the wrong number of columns, **a widget twice** (its ids would repeat), a widget in a column it does not fit, a heading over 60 characters or with a control character, and options of the wrong kind;
- **who sees which design**: their company's, else the default, else the template - never another company's; removing a company's design falls back; saving again replaces;
- a portal user's company comes from their own row (`users.tenant_id`);
- deleting a design takes its sections and widgets with it (the foreign keys).

### How it works

Designs for made-up companies 990001 and 990002 and one ZZ portal user, all removed in `finally`. A stored default design that was there before is put back exactly.

### Run it

```
php tests/portal-designer.php
```

### If it fails

The Classic shape failing means an install that never touched the designer would see its home page change - treat as blocking. A design seen by the wrong company is a disclosure between companies - treat as blocking.

---

## `tests/portal-home-layout.php`

### What it tests

The portal home page layout - Classic or Cards ([PR #619](PR-619-Portal-Cards-Home-Page-Review), GH #604) - and, since the [portal designer](Portal-Designer-Developer-Guide)'s stage 1, a company's own design. 22 checks:

- no layout chosen, or an unknown stored one, is **Classic**;
- **System -> Self-service portal** (`api/system/self_service_portal.php`, over HTTP as an administrator) refuses an unknown layout, a button label over 60 characters and an unknown highlighted button, and stores good ones;
- the dashboard API returns **all seven** of a ZZ requester's tickets - not six - and how many are resolved (two closed of seven);
- each layout's page draws its blocks with **every element id at most once**, Cards shows the stored label and the highlighted button;
- a design stored for one company reaches its people - its layout, its order, a heading in its own words - and **never someone in another company**.

### How it works

It creates `zz-home-layout@example.invalid` with seven tickets `ZZ home layout N`, and removes them in `finally`; the four layout settings are read first and **put back exactly as they were**. The page is fetched over HTTP with a session file written for the call. The `<body>` tag's class is read, not the whole page - the page's own script names the Cards class.

**Control:** with the PR's own `get_dashboard.php` (`LIMIT 6`) the seven-tickets check fails with 6.

### Run it

```
FREEITSM_TEST_URL=http://localhost/<test install> php tests/portal-home-layout.php
```

### If it fails

The seven-tickets check failing means the API was shortened for Cards, which changes Classic for every install that never chose Cards - put `LIMIT 10` back and slice in the browser. A repeated id means a block's markup was copied into a second layout instead of called. If the run dies part-way, check `system_settings` for `self_service_home_layout` by hand.
---

## `tests/module-availability.php`

**[#217](https://github.com/edmozley/freeitsm/issues/217).** Switching a module off for the install: every REST API resource and every workflow trigger belongs to a module (drop one from `API_V1_RESOURCE_MODULES` or `TRIGGER_MODULES` and it fails); the maps and Watchtower cards name real modules; and the setting reader — no row means every module on, a list switches those off, Tickets and System can never be off, a broken value fails open — each case in its own process against SQLite. 16 checks (with the Tickets features: a ticket's SLA and time entries need their feature, no feature key collides with a module), no database. See [Module availability — developer guide](Module-Availability-Developer-Guide).

```
php tests/module-availability.php
```

---

## `tests/cost-centres.php`

**3.1.0, [#160](https://github.com/edmozley/freeitsm/issues/160).** `CostCentresService`: codes kept as text and unique per company ignoring case, a parent in the same company and never a loop, delete refused with children, company scope (404 outside), and `sync()` - matched on code, all or nothing with every error listed, `dry_run` writing nothing, `deactivate_missing`. 38 checks inside one transaction that is always rolled back. See [Cost centres — Developer Guide](Cost-Centres-Developer-Guide).

```
php tests/cost-centres.php
```

---

## `tests/cost-centre-observers.php`

**7.1.** Observers on a cost centre ([developer guide](Cost-Centres-Developer-Guide#observers-and-cost-centres-on-reports-71)): several People groups per cost centre; a parent's observer sees the cost centres beneath it; a person in two groups sees both sets (AND as well as OR); analysts and portal users both counted; a switched-off group counts for nothing and cannot be added; an observe-all group = every cost centre (`null`); removing a group; deleting a group removes it from the cost centre; the System endpoint lists (`?action=list&company_id=`) and saves observers and the observe-all groups. 17 checks; the ZZ rows removed in `finally`.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_BASE_URL=<test install> php tests/cost-centre-observers.php
```

## `tests/report-packs-po-cost-centres.php`

**7.1.** The Cost centres setting on the Purchase orders Report Pack blocks: every PO by default; *Only the ticked cost centres* = those and the ones beneath; *Only orders with no cost centre*; ticked with nothing ticked = **nothing** (the `1 = 0` TRAP); the spend chart and the period's figures follow the setting; the choices list. POs dated March 2001 so no real month is touched. 10 checks inside a transaction that is always rolled back.

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/report-packs-po-cost-centres.php
```

## `tests/import-file-snapshot.php`

**After 6.6.2, [#557](https://github.com/edmozley/freeitsm/issues/557).** System -> Cost centres and System -> Accounts import the bytes their Preview read: both pages load `assets/js/file-snapshot.js`, snapshot the file at Preview, send the snapshot to Import, never send `input.files[0]` straight to the server, forget the snapshot when another file is chosen, and name the file when it changed on disk (`import_changed`). Files only, 6 checks, in CI (*Imports send what they previewed*). **Control:** the same checks against the `v6.6.2` copy of the cost centre page must fail (skipped in a shallow clone). Story: [#557](Issue-557-Import-Kept-The-Old-File).

```
php tests/import-file-snapshot.php
```

## `tests/cost-centre-assign.php`

**3.5.0, [#160](https://github.com/edmozley/freeitsm/issues/160) stage 2.** Charging assets, contracts and people to a cost centre (`includes/cost_centre_assign.php`), 30 checks, rolled back:

- only active cost centres of the record's own company (none means the Default company);
- an inactive one already held is kept;
- moving company needs the new company's cost centre or none;
- the asset import matches by code, never treating digits as an id;
- the contracts API's code field and the old free text;
- delete is refused while anything is charged.

See [Cost centres — Developer Guide](Cost-Centres-Developer-Guide).

```
php tests/cost-centre-assign.php
```

---

## `tests/system-settings-search/run.php`

**3.5.0.** The System landing search finds settings inside cards (`systemAreaSettings()` in `system/includes/areas.php`). For every listed setting, the heading id must exist on the card's page and its label key must exist in `lang/en`; every card heading must be listed. It needs nothing, and fails when a heading is renamed or added without updating the list.

```
php tests/system-settings-search/run.php
```

---

## `tests/analyst-lifecycle.php`

### What it tests

**When an analyst leaves** - Deactivate, Anonymise, Delete ([#178](https://github.com/edmozley/freeitsm/issues/178), 3.7.0). See [When an analyst leaves](Analysts-Leaving).

1. **The map is complete.** Every column that refers to an analyst - found three ways: a foreign key to `analysts` in `freeitsm.sql`, a person-shaped integer column name, and a `principal/member/owner/target` type + id pair - must be in `analystReferenceRegistry()`, and every map entry must be a real column. This is the guard: a new table that points at analysts fails here until somebody decides what leaving does to it.
2. **The actions do what they say**, on throwaway analysts (`zz-test-lc-*`):
   - an analyst with only personal settings deletes cleanly, dashboard widgets and preferences with them (the #178 case);
   - an analyst with one ticket note cannot be deleted, and nothing changes;
   - open work blocks Delete; a ticket is unassigned through the ticket service (its history records it) and an article moves to another analyst; moving work to an inactive analyst is refused;
   - Deactivate keeps the name; Anonymise replaces the name, username and email, removes sign-in links, keeps their note credited to them, replaces the audit's copy of the name - and leaves a text that only *contains* it, and another analyst's name, alone;
   - you cannot do any of it to yourself.

### How it works

The throwaway tickets are written straight into the table with no priority and no requester, so creating them fires no `ticket.created` workflow and no email; work is moved to **nobody** for the ticket (an assignment can email the new assignee) and to a person only for the article. Every row - analysts, tickets, notes, audit rows, articles and the `system_logs` lines - is removed by id in a `finally` and checked gone.

### Run it

```
php tests/analyst-lifecycle.php
```

### If it fails

**"every column that refers to an analyst is in the map"** names the column. Add it to `analystReferenceRegistry()` in `includes/analyst_lifecycle.php` with the kind that fits - `personal`, `secret`, `live`, `setup` or `history` - or, if it does not refer to an analyst at all, to the test's `$notAnalysts` list with the reason.

---

## `tests/money.php`

### What it tests

**Currencies** ([#189](https://github.com/edmozley/freeitsm/issues/189)) - see [Currencies - Developer Guide](Currencies-Developer-Guide).

1. **The registry**: more than 150 currencies, every code three capital letters, every row named, decimals only 0, 2 or 3; IDR present with no decimals.
2. **Recognising a code**: typos, fund codes and gold refused; a retired currency (BGN) recognised but not offered; `normalise()` upper-cases, trims, and names the code it refuses.
3. **Cleaning settings as they are read**: unknown, duplicate and retired favourites dropped, at most five, the default moved to the front; a bad format key in any of its three parts refused; junk JSON survived.
4. **Writing an amount**: 20-odd cases - Indian grouping to a crore, three-decimal and no-decimal currencies, rounding that carries (`999.999` → `$1,000.00`) and rounds a half the PHP way (`1.005` → `$1.01`), a tiny negative not shown as `-£0.00`, multi-byte separators, an unknown code, blank and non-numeric input.

### How it works

No database. Every format is passed in explicitly, so an install's own settings can never change a result.

`assets/js/money.js` is the same algorithm. It cannot be run from the command line here, so when a case changes, check the JS too - the parity check for #189 ran these cases through both in headless Chrome.

### Run it

```
php tests/money.php
```

### If it fails

A formatting case names the input and both outputs. Fix `Money::format()` in `includes/money.php` **and** `format()` in `assets/js/money.js` together - a fix in one only makes the screen and the PDFs disagree.

---

## `tests/display-order.php`

### What it tests

**Saved orders** ([#187](https://github.com/edmozley/freeitsm/issues/187)) - the personal module order and the shared Watchtower card order. See [Display Order - Developer Guide](Display-Order-Developer-Guide).

1. **The merge rule**: a new key lands in its default place after the saved ones, a removed key drops out, duplicates and non-strings are ignored, every key comes back exactly once.
2. **Reading a stored order**: blank, null, junk and a bare number all mean "no order".
3. **One Watchtower card list**: every card in `wtCardRegistry()` has its element on the dashboard, a module colour and a settings label; every card on the dashboard is in the list (with a positive control that the dashboard's cards were found at all).
4. **One module list**: the home page, the waffle (drawer and Ctrl+K) and the Files start menu all draw from `analystVisibleModules()`.

### Run it

```
php tests/display-order.php
```

### If it fails

**"every card on the dashboard is in the list"** - a card was added to `watchtower/index.php` but not to `wtCardRegistry()`. Add it there, in its default place.

---

## `tests/backup-manifest.php`

### What it tests

**What to back up** - `scripts/backup_manifest.php` ([Backup companion tools](Backup-Companion-Tools#the-backup-manifest)). 21 checks: the readable list (exit 0, the four parts, how to restore and to test a restore); `--json` (format and version, every `FILE_STORES` store and every Docker volume folder listed, the configured key, `config.php`, the database without any user or password field); `--paths` (one per line, none inside another, the key, every store covered); with Files switched to a ZZ S3 setting (the bucket named, the warning, never the secret or the access key, no Files folder); no password, user name or key contents in any output; an unknown flag exits 2; not reachable over the web.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/backup-manifest.php
```

---

## `tests/projects-assistant-reads.php`

### What it tests

**The Projects assistant reads through the shared project reads** (MCP expansion Wave 1, after 6.0.3) - see [How AI fits together](How-AI-Fits-Together#two-untidy-spots-known-not-urgent). A ZZPR project with two stages, three tasks (open, overdue, done), two milestones (missed, to come) and two RAID entries (open risk, closed issue). 19 checks: `list_tasks` and the shared `project_tasks` list the same open tasks, overdue first, the assistant keeping ids, stage and dates (filters *done* and *overdue*; positive control: `open_only` off lists the done one); `list_stages` in order with ids, and `project_overview` names the same; `list_raid` the open risk with id and score, not the closed issue unless asked, and `project_raid` agrees; `list_milestones` MISSED and to come with ids, and `project_overview` agrees; the project removed.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/projects-assistant-reads.php
```

---

## `tests/project-plan-order.php`

### What it tests

**The order of tasks within a project stage** ([#184](https://github.com/edmozley/freeitsm/issues/184)) - `tasks.project_position`, see [Projects schema](Projects-Internals-2-Schema).

- A plan nobody has reordered keeps its old order (`board_position`).
- `orderTasks()` puts a lane in the order given; a task left out goes after the numbered ones (this one caught a real bug: the lane was not cleared first, so a left-out task kept its old number and tied).
- An id from another lane changes nothing.
- Moving a task to another stage clears its number, so it lands at the end of a numbered lane.
- Someone outside the project team is refused, and nothing changes.
- **Before Database Verification** it checks instead that ordering is refused politely and moving between stages still works.

### How it works

It creates a throwaway project, two stages and three tasks named **ZZPO**. The tasks are `INSERT`ed directly, not through `TasksService`, so no workflow, notification or email fires. Everything is removed in a `finally`, and the last check is that nothing named ZZPO is left.

### Run it

```
php tests/project-plan-order.php
```

---

## `tests/domain-status-checks.php`

Statuses that pause the security checks, and the cost that "changed" on every save ([#551](https://github.com/edmozley/freeitsm/issues/551)): an unchanged cost writes no history and a real change does (shown as `13.00`); a status with **Run security checks** off leaves its domains out of the scheduled checks and the weekly watches but not the registry lookups; the domain page is told which status paused it; a save without the field keeps it. 12 checks. Against the old code the first one fails - the reported bug. See [Domains developer guide §8.1](Domains-Developer-Guide#81-statuses-that-pause-the-checks-after-670-551).

```
FREEITSM_TEST_DATABASE=<db> php tests/domain-status-checks.php
```

---

## `tests/domain-transfer-lock.php`

What a registry's statuses say about a domain's transfer lock ([#188](https://github.com/edmozley/freeitsm/issues/188)): **on** only with a transfer-prohibited status, **off** only with evidence (a generic TLD, or another prohibition in the reply), otherwise **not known**; .uk and .de unchanged. 15 made-up replies, no network. Run against the code before the fix it fails 5 cases - the reported bug.

```
php tests/domain-transfer-lock.php
```

---

## `tests/domain-cost-centre.php`

A domain's cost centre from System → Cost centres ([#188](https://github.com/edmozley/freeitsm/issues/188)): choosing one drops old text; text sent the old way is a code (linked, refused if unknown, '' clears); choosing *none* keeps old text; an inactive one cannot be chosen but is kept if held; the delete-guard counts the domain; the page gets the label and the options. Creates throwaway `zzcc-*.example` domains and one inactive `ZZCC` cost centre, removed in a `finally`. Before Database Verification it checks instead that the old text still saves as before.

```
php tests/domain-cost-centre.php
```

---

## `tests/licence-seats-groups.php`

Licence seats filled from directory groups ([#578](https://github.com/edmozley/freeitsm/issues/578)). Needs `FREEITSM_TEST_DATABASE`. Over a ZZ578 provider, two groups, five people, an app and two licences, removed at the end. 19 checks: adding a group gives each member a seat marked with it, past the quantity; a hand-given seat gets no twin and stays hand-given; one seat for a person in two groups; the licence window's groups, member total and *from group*; a group seat cannot be removed by hand; after `syncProvider()` a new member gets a seat, a leaver from the group or the organisation loses theirs (kept, by the sync), a hand-given seat and a person still in another group keep theirs; removing a group; a per-device licence refuses a group.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/licence-seats-groups.php
```

## `tests/access-permissions-split.php`

Four narrower Access permissions ([#566](https://github.com/edmozley/freeitsm/issues/566)). Needs `FREEITSM_TEST_DATABASE`; `FREEITSM_TEST_URL` and `FREEITSM_SESS_DIR` for the HTTP part. One non-administrator per role, over ZZ566 rows removed at the end. 22 checks: *Manage access services* = all four; each `_high` includes low/medium, the plain ones never reach high; through `api/forms/access_services.php` - the list opens for any grant, members adds to medium not high, members_high to high, configure adds nobody but sees members, edits medium, cannot raise to high, edit high, or lower high; configure_high edits high; members edits nothing; Leavers stays with the full permission.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> FREEITSM_SESS_DIR=C:/wamp64/tmp php tests/access-permissions-split.php
```

## `tests/access-approvers.php`

Access approvers and *Changes need an approved request* ([#574](https://github.com/edmozley/freeitsm/issues/574)). Same variables. 25 checks: another company's person refused as an approver; approvers kept once each; who may approve now (people + group members); the step - any approver, never requester or recipient, the deputy covers, else nobody; end to end - the request waits, an approver gets the Approvals tab and the card says why, nothing of the owner's, one approval gives the access; the flag - the owner's add waits, an approver sees it on My access, the owner cannot decide, an approver approves and the access is given; over HTTP the desk's add is refused, an emergency add needs the Access umbrella and a reason, lands on the audit trail and the owner's portal bell.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> FREEITSM_SESS_DIR=C:/wamp64/tmp php tests/access-approvers.php
```

## `tests/access-request-for-someone.php`

Access asked for somebody else ([#572](https://github.com/edmozley/freeitsm/issues/572)) and People questions on the portal ([#330](https://github.com/edmozley/freeitsm/discussions/330)). Needs `FREEITSM_TEST_DATABASE`; `FREEITSM_TEST_URL` (and `FREEITSM_SESS_DIR`) for the two HTTP checks. Over ZZ572 people, a second company, a people group, a team, a by-hand access service and items, removed at the end. 31 checks: a People question is offered on the portal only when ticked AND to members of its chosen groups (fails closed with no person); the portal search finds by name not email, never a hidden, inactive or other-company person, and the submit check agrees; the request snapshots who it is for; a hidden person, somebody from another company or who has left is refused when it is sent; approval gives the access to the person chosen, not the requester; once the by-hand task is done they are told on their portal bell and My access says who asked; left empty it is for the requester; the owner asked for does not decide (the deputy does); the recipient's manager decides a `manager_rcpt` step, nobody when that manager asked, the requester's own with nobody named; the step keeps `manager_of`; end to end the request waits for the recipient's manager; over HTTP the head finds colleagues and a non-member is told it is not available.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> FREEITSM_SESS_DIR=C:/wamp64/tmp php tests/access-request-for-someone.php
```

## `tests/access-services.php` and `tests/access-services-stage2.php`

Access services ([#505](https://github.com/edmozley/freeitsm/issues/505)). Both need `FREEITSM_TEST_DATABASE`; stage 2 also `FREEITSM_TEST_URL` (it calls the REST API). Stage 1 (50 checks): services, grants, by-hand tasks, the Entra refusals, the owner step on the portal, the directory comparison. Stage 2 (19 checks), over a ZZ Active Directory connection, groups, a workflow and services removed at the end: an AD service needs an AD group; AD groups are offered as `ldap` with writes off; the AD refusals before connecting (writes off, an unencrypted connection, a group with no DN, a person never imported) are failed changes with the reason; Workflow with no workflow listening fails at once; with one the change waits; `POST /access-changes/{id}/result` refuses a bad result, finishes a waiting change (`done` gives the access), refuses a second report and a change made another way (409), and `failed` records the reason; the trigger is listed with its fields. Nothing talks to a real directory: the AD write itself is untested against a live AD. `tests/access-portal.php` (stage 3, 19 checks, needs `FREEITSM_TEST_URL`): through the portal endpoint as a member, the owner and the owner's line manager - My access lists only their own; giving up straight away, or waiting for the owner; only the owner decides; Keep at least stops the last removal; Add finds people of the company and adds at once; a second approval waits for the manager, who sees it on My access, the owner cannot decide it, a rejection changes nothing, and an owner with no manager is told so.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/access-services-stage2.php
```

## `tests/access-module-move.php`

The Access module, stage 1 ([design](Access-Module-Design)): access services moved out of Forms with nothing lost. 23 checks: the permission belongs to Access and the old key still resolves (alias); `accessModuleUpgrade()` on sample roles, a restricted analyst and a restricted team - with a role, an analyst and a team it must leave alone as controls - and that it runs once; a service and its member read the same through the endpoint; the form designer's list works from Forms alone while managing needs Access; a holder of the module without the permission lands on Help; the old Forms address forwards with `?service=`. ZZ rows removed, and the upgrade marker put back exactly as it was.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/access-module-move.php
```

## `tests/access-reviews.php`

Access reviews, the Access module's stage 2 ([design](Access-Module-Design), [developer guide](Access-Services-Developer-Guide#access-reviews-access-module-design-stage-2)). Needs `FREEITSM_TEST_DATABASE`; `FREEITSM_TEST_URL` for the last three (the portal endpoint, with forged portal sessions removed at the end). 41 checks over ZZ people, services and grants, every setting saved first and put back, and every service's `review_months` restored exactly: who reviews (owner; nobody -> Access managers; the named fallback; the saved order; an owner who has left -> deputy); starting (nothing starts by itself while the switch is off; a dry run sees the due service and writes nothing; one pending row per person; the flags left, moved, never, directory, self; *FreeITSM's record only* for a By hand group); deciding (a stranger and the owner's own row refused; a decision is written once; Remove needs a reason and is a real removal with source `review`; Access managers refused while the setting is off; Keep everyone refused while off, and when on one marked decision per person, never the reviewer's own); finishing (an item stays open while a removal is under way, done once it is); the owner's approval route, reassigning, a formula-safe CSV; Keep at least (held for the owner; with no owner, refused and nothing written - fails on the code before the fix, the control); the schedule (due after 3 months, not under one schedule of 6); saving settings validates and is logged; and the portal endpoint (the owner sees the review, may not decide their own row, a stranger is refused).

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/access-reviews.php
```

## `tests/access-audit.php`

The Access audit trail (`access_audit`). Needs `FREEITSM_TEST_DATABASE`; `FREEITSM_TEST_URL` for the last three. 14 checks over ZZ people, a team and services, removed afterwards with their rows, settings put back: a new service is one `created` row by the analyst; an edit is one row per field that changed, the owner by name with what it was before; a save that changes nothing, and a refused one, write nothing; changing the groups records their names; deleting leaves a `deleted` row and keeps the earlier ones; `auditTrail()` reads newest first with the analyst's name; a settings change lands with no service, the fallback reviewer by name; over HTTP the Audit trail tab and Settings -> History get their rows, and a service that does not exist is refused.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/access-audit.php
```

## `tests/access-stage3.php`

The Access module's stage 3 ([design](Access-Module-Design)). Needs `FREEITSM_TEST_DATABASE`. 29 checks: a new service starts at medium, then at the setting's choice; an unknown sensitivity is refused; high needs a reason to keep and never offers Keep everyone, each its own setting, and in a real review Keep without a reason and Keep everyone are refused while Keep with a reason works; a leaver still holding access is listed with each service, Watchtower counts them and the privileged grant, Remove all is refused for an active person and starts one removal per service through the normal path; the four Report Pack blocks run, the privileged table lists the holder, and an analyst with the Access module but not the permission is refused the blocks and not offered them (with the control that they can open the module); `access_overview` is registered with the capability, not offered without it, and answers with counts - never a person's name.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/access-stage3.php
```

## `tests/access-stage4.php`

The Access module's stage 4 ([design](Access-Module-Design)). Needs `FREEITSM_TEST_DATABASE`. 32 checks over ZZ people, a team, services, Knowledge articles and an LMS policy, all removed afterwards (with the tasks by-hand changes make): the how-to article - saved with its title, a missing one refused, audited, linked on My access only when readable on the portal (an internal article never - the control), cleared; a person's Access section - listed, not for a reader of another company, on the person page; limited time - the service's default, the giver's date winning, past and impossible dates refused, No end, audited by name, the owner refused on a second-approval service and allowed otherwise, a stranger refused, the daily run's dry run changing nothing, removal on the day with source `expired`, the reminder sent or given back, a grant not yet due untouched; a policy first - a missing policy refused, the grant waiting with no group change and the policy assigned to the person, settling leaving it waiting, removing it closing it, accepting giving the access, someone who already accepted getting it at once, a retired policy holding nothing up.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/access-stage4.php
```

## `tests/person-acts-for.php`

May also raise requests for ([#398](https://github.com/edmozley/freeitsm/issues/398)). Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. Part 1 in a transaction always rolled back: no list = no picker; their own company never added; the portal offers own first then the list, a retired company left out; a ticket for a listed company goes there, one not offered goes to their own; #228 supporters offered too as `with`; the change audited; the list replaced; a merge joins the lists and still deletes the duplicate; a delete removes it. Part 2 over ZZ398 records removed at the end: the person editor saves and reads it; an unknown company refuses the whole save; REST GET lists it, PATCH replaces it, a key not scoped to a company gets 403. 18 checks.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/person-acts-for.php
```

## `tests/tenant-support.php`

"Company B supports company A" ([#228](https://github.com/edmozley/freeitsm/issues/228)): with no links nothing changes; *Don't warn* is one way; *Portal* offers the requester's own company first then B, and only then accepts B as the ticket's company - any other id falls back; an inactive supporter is neither offered nor accepted; no company = no picker; a company cannot support itself; both ticks off deletes the link; the mailboxes offered follow the choice; a manager's ticket companies include supporters; deleting a company cascades. 27 checks in one transaction, always rolled back. Negative control: a resolver that accepts any company fails three. See [Company support links - Developer Guide](Company-Support-Links-Developer-Guide#tests).

```
php tests/tenant-support.php
```

---

## `tests/job-health.php`

### What it tests

Background job health (#182) - the four rules agreed on the issue, each with a positive control: freshness reads only **scheduled** runs (a page load alone is never seen; a scheduled success two hours ago is overdue although Run now and a page ran since); a **skip never clears a failure**; a failing **source stays failing until that source succeeds** or stops being expected; *not used here* and *not needed*. Also stuck runs, the "never finished" sweep, and `JobRun::clean()` removing credentials, query strings and tokens from messages.

### How it works

It uses a made-up job key, `zz_test_job`, with its own definition passed straight to `jobHealthOne()`, so nothing it writes affects a real job's health. With a base URL it mints a temporary API key, checks `GET /api/v1/jobs/health` (200, every job, no command lines), that `?strict=1` answers 503 while the install is unhealthy, and that a key without `job_health.read` is refused - then deletes the key.

### Run it

```
php tests/job-health.php http://localhost/freeitsm-app
```

See [Background jobs - Developer Guide](Background-Jobs-Developer-Guide).

## `tests/second-catalogue.php`

### What it tests

**A second account catalogue** ([Second account catalogue - Developer Guide](Second-Account-Catalogue-Developer-Guide)), 27 checks. The service: the catalogue's name (not set up, trimmed, too long refused), adding and changing catalogue accounts, a duplicate code refused ignoring capitals, mapping many to one, the mapped counts, deleting a mapped one refused, a catalogue account that does not exist refused. The regroup (`projectBreakdownByCatalogue()`): two accounts land together, one alone, the unmapped one on "Not mapped" last in its section; **every section total, the costs, income, net and not-assigned are identical to the accounts view**, with a control that the rows add up to the same amount in both. The portfolio by catalogue (two projects on one code) with the same totals; unmapping; deleting an unmapped one. With a base URL, over HTTP through `api/system/accounts.php` as the page calls it: the list carries the catalogue and each account's mapping; adding; mapping through `save`; the refused delete with its reason; and a **control**: without the security token nothing changes.

### How it works

ZZSC accounts, catalogue accounts and two ZZSC projects with budget lines, made through the real services; a forged administrator session for the HTTP part. `finally` deletes the projects through the service, then the accounts and catalogue accounts, restores the catalogue's name and checks nothing named ZZSC is left. (Its `$mk` is a `function () use (&$accounts)` - an arrow function would capture the list by value and the cleanup would never see the ids.)

### Run it

```
FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_SESS_DIR=C:/wamp64/tmp php tests/second-catalogue.php http://localhost/freeitsm-prtest
```

## `tests/project-nesting.php`

### What it tests

**Nested projects** ([Nested projects - Developer Guide](Nested-Projects-Developer-Guide)), 35 checks through the real service, on a tree TOP > DEPT > TEAM (all members-only) plus a sibling outside it. **Seeing**, both ways it is decided - `projectVisibleTo()` (opening one) and `projectVisibleSql()` (every list): the director on TOP sees the tree; **control**: not the sibling; staff on DEPT see down, not up; **control**: an outsider sees nothing; `loadForActor()` agrees. **Changing**: the director may change TOP but not DEPT or TEAM, and the service refuses the edit - seeing is inherited, changing is not. The tree rules: itself, a loop, a 5th level, a subtree moved too deep, a parent the person cannot see, one they can see but not change; moving in and out, with two history rows. The roll-up: own / beneath / together, dates, the over-budget warning, the children list; an outsider on a **public** TOP gets nothing listed or counted, only `hidden: 3`; the breadcrumb names only what the person may open; the parent lists never offer the project, anything beneath it, or a full level 4. Deleting a parent with sub-projects is refused and nothing is deleted.

### How it works

ZZNEST analysts (non-admin, all modules) and ZZNEST projects made through `ProjectsService::createProject()` as an administrator; membership written straight into `project_members`. `projects.change_policy` is set to `team` for the run and restored. `finally` takes every project out of its tree, deletes them through the service (so their members, budget lines and history go too), deletes the analysts, and checks nothing named ZZNEST is left.

### Run it

```
FREEITSM_TEST_DATABASE=freeitsm_prtest php tests/project-nesting.php
```

## `tests/project-numbering.php`

### What it tests

**Project numbering** ([Project numbering - Developer Guide](Project-Numbering-Developer-Guide)), 47 checks through the real service: numbering off changes nothing; the format is checked (the counter once, the year for a yearly reset, safe text, lists that exist); a number is issued only when every list has a value, and never changes after (values fixed, a new format or date ignored); one counter per department and per year; the counter's row lock (a second connection times out while the first holds it, then gets the next value); a counter wound back skips numbers in use; a narrower scope shares a counter; the start-date year waits for a start date; `projectIdFromRef()` finds a project by PRJ- code, by number in any case and by id; **Number existing projects** numbers only unnumbered projects with every value, oldest first, lists the waiting ones with what they need, does nothing new on a second press and never touches a numbered project. With a base URL (forged administrator session): the Numbering tab's screen, a refused format, the button with and without its CSRF token, the form's lookups and a project page's code.

### How it works

Two ZZPN lists with their own values make every counter key new, so earlier runs never collide. The `project_number_*` settings are read first and put back in `finally`; the projects, lists and their counters are deleted.

### Run it

```
FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_SESS_DIR=C:/wamp64/tmp php tests/project-numbering.php http://localhost/freeitsm-prtest
```

## `tests/job-logs.php`

### What it tests

**Job logs** ([Background jobs - Developer Guide §2b](Background-Jobs-Developer-Guide#2b-job-logs---a-file-per-run-630)), 35 checks:

- a run writes *Started*, each source and *Finished* (outcome and counts) with no change to the job; *Detail* is not written by default; a password in a message is blanked; each line is time, level, message;
- a job's own levels replace the default **with failures added back**, another job keeps the default, and a saved default without failures still logs them;
- *Write log files* off writes nothing; no run id writes nothing and does not fail;
- `path()` refuses `../etc`, `a/b`, `a\b`, an empty or 41-character key and run id 0; the folder gets its deny files;
- `read()` from 0 gives every line, from the end nothing, half a line nothing until it ends - then the whole line;
- `prune()` deletes a 40-day-old log and keeps a new one; over the size limit the oldest goes first;
- over HTTP (forged administrator session): `view=runs` says `has_log`, `view=log` returns the lines and the next offset (and nothing new from there), `view=log_download` the file, `view=logging` the settings with the folder; `action=logging` saves and puts failures back; 0 days is refused.

### How it works

The first part sets `FREEITSM_LOG_DIR` to a temporary folder for this process only; the HTTP part uses the install's own folder (the web server reads that one) and deletes what it wrote. The `job_log_*` settings and `job_health_config` are read first and put back in `finally`.

### Run it

```
FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_SESS_DIR=C:/wamp64/tmp php tests/job-logs.php http://localhost/freeitsm-prtest
```

## `tests/job-ask.php`

### What it tests

**Problems and Ask AI about a run** ([Background jobs - Developer Guide §2c](Background-Jobs-Developer-Guide#2c-problems-and-ask-ai-about-a-run-640)), 38 checks:

- `jobDigestShape()`: a name, a number and an address fold into one shape; different words stay apart;
- `jobRunDigest()`: per-level counts equal the file's own, five "not found" lines are one group of 5, errors before warnings, the last 20 lines with the newest last, a failed source cleaned of `password=`, the run before in `recent`; `jobRunDigestForAi()` fenced as outsider text with no email address;
- the `job_run` tool: its flags; off for Talk until ticked on System -> AI tools, on once ticked; the `job_ask` door allows exactly `job_run`, `search_knowledge`, `read_article` and refuses `my_tickets`; by run, by job, `before`, an unknown job;
- `jobAsk()` against the stand-in AI server (`tests/ai-compatible/mock.php`, model `script`): refused while Reporting AI is not set up; the three tools offered; the digest fenced and the question last; a tool call run through the door; no link to an article the person may not read;
- over HTTP (forged administrator session): `view=problems`, POST Ask, POST without the CSRF token refused, the viewer's Problems button, the Reporting AI panel on Reporting -> Settings.

### How it works

Runs of `sla_breach` are written into the install's own log folder (the web server reads that one) and deleted in `finally`, with their files. The Reporting AI keys, `ai_door_tools` and the job log settings are read first and put back. The stand-in AI server is started with `php -S` on a random port and stopped at the end.

### Run it

```
FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_SESS_DIR=C:/wamp64/tmp php tests/job-ask.php http://localhost/freeitsm-prtest
```

## `tests/job-failure-where.php`

### What it tests

**A failure says where** ([Background jobs - Developer Guide §2d](Background-Jobs-Developer-Guide#2d-a-failure-says-where-640)), 12 checks: the wording of `JobRun::where()`; `directorySyncFailureWhere()` for LDAP host:port, a CardDAV address and Entra; an undeliverable webhook writes a warning naming the delivery, its address, the try and System -> Webhooks (and nothing with no job running); a job's failed email is an error line with to whom, the subject, the error, the mailbox and Activity -> Outbound, a sent one a Detail line, a send from before the run is not in it.

### How it works

Runs of `webhook_deliveries` and `domains` with every level ticked; a delivery to `127.0.0.1:1` (nothing listens there) attempted for real; `emailLogRecord()` called directly. Runs, files, the delivery and the `email_send_log` rows (to `zz.*`) are deleted and the log settings put back in `finally`.

### Run it

```
FREEITSM_TEST_DATABASE=freeitsm_prtest php tests/job-failure-where.php
```

## `tests/intune-software-duplicates.php`

### What it tests

The Intune software sync when a device lists the same app twice ([Background jobs - Developer Guide](Background-Jobs-Developer-Guide#the-same-app-twice-on-one-device-fixed-after-640)), 7 checks: one row with the newer version, one app for a name in other capitals, the count is the rows written, and a write that fails part way keeps the previous list (with no transaction left open).

### How it works

A ZZ asset and ZZ applications, written through `intuneUpsertSoftwareForAsset()` directly; the part-way failure is a temporary `BEFORE INSERT` trigger that refuses one row, dropped again in `finally`. Test database only.

### Run it

```
FREEITSM_TEST_DATABASE=freeitsm_prtest php tests/intune-software-duplicates.php
```

## `tests/job-run-details.php`

### What it tests

A run's **Failed items** ([Job logs - design](Job-Logs-Design), Stage 1): `intuneAppSyncRunFailures()` lists the Intune devices that failed in batches started during the run, each with its reason - never one from a batch before the run, never a device that was read; a batch that failed as a whole is one row with its message; a deleted asset shows as `#id`; the limit cuts the list while `total` counts them all. `jobRunDetails()` returns null for a job without a reader. With a base URL, `api/reporting/job_health.php?view=run` returns `details` to an administrator (forged session).

### How it works

ZZ-tagged assets, `intune_app_sync_jobs` / `intune_app_sync_job_assets` rows and one `job_runs` row, removed by id in `finally`. Runs only when `FREEITSM_TEST_DATABASE` names the database `config.php` points at.

### Run it

```
FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_SESS_DIR=C:/wamp64/tmp php tests/job-run-details.php http://localhost/freeitsm-prtest
```

See [Background jobs - Developer Guide §2a](Background-Jobs-Developer-Guide#2a-what-failed-inside-a-run---the-details-reader-630).

## `tests/docker-php-extensions.php`

### What it tests

That **every PHP extension the code uses is in the official Docker image** ([#207](https://github.com/edmozley/freeitsm/issues/207)). Until 4.0.0 the image installed only `pdo_mysql`, so LDAP sign-in, SCORM course upload and reading .docx files could not work in it - and nothing noticed, because a developer's own PHP had the extensions.

`docker/php-extensions.txt` is the single list: the Dockerfile installs every extension in it, then refuses to finish the build if one does not load. This test checks the other direction. It scans the code for the functions and classes of each extension the base image does not build in (`ldap_*`, `ZipArchive`, `idn_to_ascii`, `imap_*`, `gd`, `bcmath` and others), and fails when the code uses one that the list neither installs nor names under **NOT IN THE IMAGE** with a reason. `imap` is the one excluded: see [Basic IMAP mailboxes](Basic-IMAP-Mailboxes).

It also checks that the Dockerfile's `docker-php-ext-install` line names every listed extension. Two controls make sure the scan really finds `ldap` and `zip`, so a broken pattern cannot pass everything.

The other half - that the extensions actually load - is checked inside the image: by the Dockerfile's own smoke-check step, and by the **Docker build check** workflow, which builds the image (without publishing) on every change to the Dockerfile or `docker/`, asks it for each extension, and starts it.

🔑 **Using a new extension?** Add it to `docker/php-extensions.txt` and to the `docker-php-ext-install` line (with its `-dev` package), or explain under NOT IN THE IMAGE why the container cannot have it. Add a row to `OPTIONAL_EXTENSIONS` in the test if it is not there yet.

### Run it

```
php tests/docker-php-extensions.php
```

Needs nothing. CI runs it in the **Web exposure** workflow.

## `tests/docker-storage-volumes.php`

### What it tests

That **every folder FreeITSM stores files in is on a Docker volume** (5.4.0, [PR #350](Docker-Volumes-PR-Review) by vsc55). Until then `docker-compose.yml` mounted three of the eleven, so a default Docker install lost the rest on every rebuild. 54 checks, reading files only:

- every folder in `storagePersistenceDirectories()` (`includes/storage_persistence.php`) is on a volume in `docker-compose.yml`, under the name System -> Setup gives it in its `docker-compose.override.yml`, and the volume is declared;
- the Dockerfile creates each folder, so a new volume is www-data's rather than root's;
- the code stores uploads in no folder the list lacks - it scans every `uploadStoreFile()`, `uploadPrepareDir()`, `uploadPrepareWebServableDir()` and `move_uploaded_file()` destination. Without the change, 9 checks fail.

⚠️ **TRAP**: a folder named by a constant (`TENANT_LOGO_DIR`, `DOCUMENT_STORAGE_DIR`) or built in another file is not seen by the scan. A new upload folder goes in all three places by hand: the list, the compose file and the Dockerfile.

### Run it

```
php tests/docker-storage-volumes.php
```

Needs nothing - no Docker, no database.

## `tests/waffle-script-present.php`

### What it tests

That **every file that draws the waffle button also prints its script**. `renderWaffleMenuButton()` draws `onclick="toggleWaffleMenu()"`, and that function is defined only by `renderWaffleMenuJS()`. The Global Search page's header (`search/includes/header.php`) called the first and not the second from 6.0.0 to 6.2.0, so its waffle did nothing - no error anyone saw without opening the console.

It reads every `.php` file outside `vendor/`, `node_modules/`, `tests/` and `engineering-wiki/`, and fails each one that contains `renderWaffleMenuButton(` without `renderWaffleMenuJS(`:

```
  FAIL search/includes/header.php draws the waffle button but never calls renderWaffleMenuJS()
```

**The control:** the 6.2.0 search header - 29 passed, 1 failed; with the fix, 30 passed.

## `tests/header-ids-unique.php`

### What it tests

That **no page reuses an element id of the shared header**, `includes/waffle-menu.php` (PR [#520](https://github.com/edmozley/freeitsm/pull/520) by Dr4inder). The header is on every analyst page, so its ids are on every page too, and `getElementById()` finds whichever comes first - the header's. The signed-in devices window (GH #443, 5.12.0) named its list `devicesList`; the asset page's Devices tab already had that id, so from 5.12.0 the tab drew its rows into the hidden window and spun for ever.

`tests/duplicate-element-ids.php` could not see it: it checks each page file on its own, and this clash only exists once the header is included.

It collects every `id="..."` in the header (35 today), then reads every other `.php` file - leaving out `vendor/`, `node_modules/`, `tests/`, `engineering-wiki/`, `lang/` and `local/` - and names each file and id they share:

```
  FAIL  asset-management/index.php uses id="devicesList", which the shared header has
```

**The control:** rename the window's list back to `devicesList` and the test names `asset-management/index.php`.

**What it cannot see:** an id in a `.js` file, one set with `element.id = ...`, or one written with single quotes (`id='...'`). Only double-quoted `id="..."` in PHP files is read.

🔑 **Adding an element to the header?** Give its id a prefix of its own (`signedInDevicesList`, not `devicesList`). See [Code traps](Code-Traps) and [Asset type layouts - Developer Guide § 11](Asset-Type-Layouts-Developer-Guide#11--the-shared-headers-ids-are-every-pages-ids-pr-520).

### Run it

```
php tests/header-ids-unique.php
```

Needs nothing - no database, no web server. CI runs it in the **Web exposure** workflow (*no page reuses the header's element ids*), beside `template-div-balance.php` and `duplicate-element-ids.php`.

## `tests/files-s3-followups.php`

### What it tests

The [storage series follow-ups](Storage-Series-Follow-Ups) that apply to Files' own S3 storage, built in PR [#528](https://github.com/edmozley/freeitsm/pull/528) by cloudcogsio. 39 checks in six parts:

1. **S1 - plain http:// to the internet is warned about.** `storageEndpointInsecure()`: a public address is warned about; a private (LAN) address, `127.0.0.1`, `localhost`, a dotless Docker name (`minio`), a `.local` name, the shared space 100.64.0.0/10, `https://`, an empty or broken endpoint are not. Both sides of 100.64.0.0/10 (`100.63.255.255`, `100.128.0.1`) are warned about - the edge controls. And the Storage tab reports it without refusing anything.
2. **S4 - a failed Test is audited.** A Test against a closed local port fails (**the control**), then: one Files audit row, as the person who pressed Test, with the endpoint, bucket and step - and neither the secret nor a `user:pass@` typed into the address.
3. **N1 - administrators are told.** The `storage.changed` notification type is on by default, offered to administrators only, links to `files/settings/?tab=storage` and has its labels. Changing where Files is stored gives each other ZZ administrator one bell and one email; the one who did it and a non-administrator get nothing; changing only the largest upload tells nobody; a move ended by the job is told; **Finish** is not told to whoever pressed it and is audited as them.
4. **R1 - the recorded size.** A stored file of the right size is sent whole (**the control**); one bigger or smaller than `size_bytes` answers 410 with nothing sent and no headers; a range further in is still sent; a missing file is still 410.
5. **R2** - the Files help's Settings paragraphs that `files/help.php` shows include `s3:ListBucket` and Skip.
6. **R3** - the Storage tab's move buttons have no `alert()`, report into `stoMoveMsg`, and the page loads `files-settings.js` past `v=17`.

**The last control:** the emails went to the recorder, so the test never emails anyone.

### How it works

Every write - ZZ administrators, settings, notifications, audit rows - is in one transaction that is always rolled back; files go in temporary folders that are removed. `StorageNotify::$mailer` is set to a recorder before anything runs, so `storageNotifyAdmins()` never reaches a real mailbox. No S3 server is needed: the S4 Test is pointed at a local port nothing listens on, and R1 uses a server folder.

### Run it

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/files-s3-followups.php
```

It refuses to run unless `FREEITSM_TEST_DATABASE` names the database `config.php` points at.

### If it fails

- *the failed Test is in the Files audit* fails - `api/files/settings.php` is calling `FilesStorageService::test()` directly again instead of `testAudited()`.
- *...never the secret* fails - an error message now carries the secret in a form `str_replace()` does not catch; mask it in `testAudited()`, never log it.
- *the other administrators get a bell* fails while *nobody is told* passes - `save()` no longer reaches `storageNotifyAdmins()` (look at `$moving`).
- *410* checks fail - `filesServeBytes()` lost the size check, or a caller stopped passing `size_bytes` in the version row.

How the six were built: [Files storage - Developer Guide § The follow-ups](Files-Storage-Developer-Guide#-the-storage-series-follow-ups-pr-528).

## `tests/php-version-guard.php`

### What it tests

That **a server on PHP older than 8.1 gets a sentence, not a parse error**. The floor became 8.1 in 4.0.0; see [Raising the PHP floor](Raising-the-PHP-Floor) and [Upgrading PHP](Upgrading-PHP).

It runs the real old PHP in throwaway containers - the development machine's oldest PHP is 8.0, which is how 8.x syntax crept in unnoticed in the first place - with the repository mounted read-only:

1. `includes/php_version_guard.php` itself parses on PHP 7.4.
2. PHP 7.4 from the command line, through `includes/functions.php`: the message, exit code 1.
3. PHP 7.4 serving pages - setup, a page, two API endpoints, the portal catalogue endpoint, the home page: **HTTP 500 and the message, never `Parse error`**.
4. **Control:** PHP 8.4 serving the same pages never shows the message, so the guard is not simply refusing everything.
5. **Every file the web server or cron runs directly** (2,181 of them - all `.php` outside an `includes/` folder and `tests/`) parses on PHP 7.4. PHP reads a whole file before running any of it, so PHP 8 syntax in an endpoint itself beats the guard. A control checks more than 1,000 files were actually examined.

Section 5 failed on its first run, on the two endpoints that broke the rule (`api/self-service/submit_catalogue_form.php`, `api/rfp-builder/upload_document.php`), before they were rewritten - so it is known to catch it.

⚠️ **Harness trap:** `exec()` runs through `cmd.exe` on Windows, which eats `%` and nested double quotes - so the script avoids `php -r "..."` and `curl -w '%{http_code}'`, and uses `set -f` so the shell does not expand `find` patterns.

CI covers sections 1 and 5 without Docker, in the **PHP floor** workflow, which also checks every file parses on **PHP 8.1**.

### Run it

```
php tests/php-version-guard.php
```

Needs Docker running. Exits 2 (skipped) if it is not.

## `tests/cap-enum-usage.php`

### What it tests

That **every `Cap::` in the codebase is used the safe way** (4.0). `Cap` is an enum: echoed or used as an array key it errors loudly, but compared with a string it is **silently false** - a check quietly denies, or a safeguard is quietly skipped. So, with PHP's tokenizer:

1. A bare `Cap::X` only as the direct argument of a guard; anywhere else `capKey(Cap::X)`. `Cap::X->value` is flagged too - it is PHP 8 syntax and would stop a settings page parsing on an old PHP.
2. A guard is handed `Cap::X`, `Cap::from(...)`, or (inside the guard wrappers) its own `Cap` parameter - never a raw string.
3. Every guard function declares its parameter as `Cap`.
4. `capSelfCheck()` is clean and the enum's methods agree with the string helpers.

Controls prove the scanner flags an array value, a comparison and `->value`, that `Cap::from()` throws on an unknown key, and that a `Cap` parameter refuses a string. See [Roles — Developer Guide](Roles-Developer-Guide#the-rule-that-comes-with-the-enum).

### Run it

```
php tests/cap-enum-usage.php
```

## `tests/ai-provider-enum.php`

### What it tests

That the `AiProvider` enum (4.0) sends what the old branches sent. Four providers now share one OpenAI-format path; `tests/azure-openai` and `tests/ai-compatible` cover Azure and a custom endpoint, and this covers **OpenAI** and **OpenRouter** by pointing them at the same local stand-in and reading back what arrived: the address, the Bearer key, the model, OpenRouter's attribution headers (and their absence for OpenAI), on both the chat and the tool-calling paths. Plus the enum itself: stored values, the Anthropic default, the error for an unknown provider.

### Run it

```
php tests/ai-provider-enum.php
```

No network: every request goes to 127.0.0.1.

## `tests/ticket-link-relation.php`

### What it tests

Ticket links through the `LinkRelation` enum (4.0): each of the four choices stores what it always stored (`child_of` as the inverse `parent`), the four guards still refuse (second parent, loop, second master, reciprocal related), the audit lines read the same, and **an unknown stored type is left out** rather than shown as related.

### Run it

```
php tests/ticket-link-relation.php
```

Uses three real tickets inside one transaction that is always rolled back - no link or audit row survives, and the last check proves it.

---

## `tests/job-scheduler.php`

**4.8.0, [#233](https://github.com/edmozley/freeitsm/issues/233).** The built-in scheduler - when a job is due, who gets to start it, and run locks. 38 checks, each with a positive control: interval and daily times across midnight and a clock change; two dispatchers racing for one job, exactly one claiming it; a job started twice running once (`JobRun::lock`), and two databases never sharing a lock; a runner started by the fallback recording itself as a page run; only `php cron/x.php --flag` commands ever being run; a job with no schedule row getting one with the registry's interval; a started job really starting, without the dispatcher waiting for it.

Writes `job_schedules` rows, so it runs only when `FREEITSM_TEST_DATABASE` names the database `config.php` points at. It never starts a real job.

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/job-scheduler.php
```

See [Background jobs - Developer Guide](Background-Jobs-Developer-Guide).

---

## `tests/domains-internal-endpoints.php`

**4.8.0, [#203](https://github.com/edmozley/freeitsm/issues/203) slice 2; part 2b 4.9.0, [#243](https://github.com/edmozley/freeitsm/issues/243).** Certificates on internal HTTPS endpoints, and the optional HTTP check. 38 checks without a database, 60 with one.

- **Part 1:** the rules with no connection - network ranges, ports, trust profiles.
- **Part 2:** real TLS. It makes a throwaway certificate authority and four small TLS servers on `127.0.0.1` (a good certificate, one inside its warning window, one for the wrong name, a closed port) and checks endpoints against them. A pretend DNS answer points the test names at `127.0.0.1`, because a Windows server's resolver does not answer for `localhost`. **Every refusal is proved to make no connection**, from the trace.
- **Part 2b:** the HTTP check. The test servers answer `/ok` with 200, `/moved` with a 301 to an outside address and anything else with 404. It proves the page is asked once, at the resolved address, after the certificate; a wrong status is a problem naming it; an expected redirect is healthy and **never followed** (nothing else in the trace); an untrusted certificate stops the check before the page is asked.
- **Part 3 (`FREEITSM_TEST_DATABASE`):** through `DomainsService` - saving endpoints and what is refused (including a bad HTTP path or status code, once Database Verification has added the columns), the check storing results and the domain's health, the expiry feeding the existing certificate alerts, a person without the permission not probing. Rows named `zz-...`, removed at the end.

Controls throughout: the good endpoint really is healthy and really is connected to, so a refusal means "refused", not "broken".

```
php tests/domains-internal-endpoints.php
FREEITSM_TEST_DATABASE=<throwaway db> php tests/domains-internal-endpoints.php
```

---

## `tests/domains-expected-records.php`

**4.9.0, [#243](https://github.com/edmozley/freeitsm/issues/243) (#203 slice 3).** Expected DNS records on an internal domain. 12 checks without a database, 23 with one.

- **Part 1:** the comparison, with a **stub resolver** - never real DNS. Values are compared normalised and sorted (order, case, a trailing dot and IPv6 spelling are never a change); an invalid value is dropped, never compared; no values means the type only has to exist; an SOA is compared by its primary name server; a missing record and different values are problems, the mismatch naming what was found; a resolver that could not be asked is "not checked" - **never a pass or a problem** - and leaves the run incomplete.
- **Part 2 (`FREEITSM_TEST_DATABASE`):** through `DomainsService` on a throwaway internal domain and a public one - a valid record saved normalised, empty values stored as "only has to exist", both in the domain's history; then refused: a name outside the domain, an invalid value (named in the message), an unknown type, two CNAMEs, the same name and type twice, a public domain. Rows named `zz-...`, removed at the end.

Control: a domain with no expected records produces exactly the findings it did before slice 3.

```
php tests/domains-expected-records.php
FREEITSM_TEST_DATABASE=<throwaway db> php tests/domains-expected-records.php
```

See [Internal Domain Monitoring - Developer Guide](Internal-Domain-Monitoring-Developer-Guide#5-tests).

---

## `tests/api-domain-monitoring.php`

**4.9.0, [#243](https://github.com/edmozley/freeitsm/issues/243).** The REST routes for endpoints, expected records and trust profiles, through **real HTTP**. 17 checks.

It proves: reading needs only `domains.read`; changing needs `domains.internal` **and** the key's analyst holding Internal monitoring (a key with both permissions acting as an analyst without it gets a 403 naming it); trust profiles need `domains.internal` even to list; a company-limited key cannot change trust profiles; PATCH is partial (a changed warning window keeps the HTTP path; emptied values keep the host); the screens' validation applies as 422s; a deleted endpoint is then a 404; every change is in the domain's history with source `api`. The analyst and company checks skip, saying so, when the install has no analyst without the permission or only one company.

It writes API keys into the database and calls the install at the URL, so **both variables are required and must be the same install**. Without `FREEITSM_BASE_URL` it refuses to run rather than call another install with keys that exist only here. Its domain, keys and their rate-limit rows are removed at the end.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_BASE_URL=http://localhost/<that install> php tests/api-domain-monitoring.php
```

See [Internal Domain Monitoring - Developer Guide](Internal-Domain-Monitoring-Developer-Guide#5-tests).

## `tests/bug-fixes-5-1.php`

The smaller 5.1.0 fixes, each pinned ([write-up](Small-Fixes-5-1-0)): the SLA resolution clock on a ticket closed with no closed date - and one closed, reopened and closed again (it must stop at the **last** close); `.ics` folding never splits a multi-byte character (four offsets); a blank War Room rename refused with `name_required`; SCORM read-only 403 for 1.2 and 404 for 2004; one `endDrag` in `tasks.js`. 22 checks, no database or web server - it calls the code directly or reads the file. Run against 5.0.0 it fails.

```
php tests/bug-fixes-5-1.php
```

## `tests/accounts.php`

The chart of accounts' rules ([#282](https://github.com/edmozley/freeitsm/issues/282), [developer guide](Chart-of-Accounts-Developer-Guide)): words mapped onto kinds (*Capex*, *Salaries*, *Anlagevermögen*, *Erlöse*), a kind required on create and never emptied, the cost-centre rules (codes as text, case-insensitive uniqueness, parents in the same company, no loops, company scope as not-found / forbidden), and `sync()` - a new account's kind taken from a parent in the same file or one already there, a new account with neither refused, all or nothing, a blank kind leaving it alone. 36 checks inside one transaction that is rolled back, including the second company it makes.

```
php tests/accounts.php
```

## `tests/accounts-http.php`

The same through the real web server, as a signed-in administrator: the page's API (save, a refused kind, list, an .xlsx export read back, a CSV import in German headings and kinds - preview then apply - and a refused delete), the REST API with a full key and a read-only key (`?kind=` filter and its 400, create, PATCH the kind, sync dry run with an inherited kind, a 422 that writes nothing, the read-only key refused a sync, delete then 404), and the page in headless Chrome drawing the chart with its kind badges. 25 checks; every ZZACC account, both keys and the session are removed in `finally`.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/accounts-http.php
```

## `tests/purchase-orders.php`

Purchase orders end to end through `PurchaseOrdersService` ([developer guide](Purchase-Orders-Developer-Guide)): numbering on by default and the direction part; statuses with their stage; one-off organisations; the module-managed Files folder - Download for someone who may see the PO, a hand-made Full grant ignored, **View on the year folder above it** (the `isset()`-on-null trap, failing first on the old code) and nothing for someone without the module; links by ticket number; the hover preview and `summary()` (with a positive control); `linkedTo()` for a supplier, an unknown type never reaching SQL; `totals()` leaving rejected POs out and never adding currencies; spend; the three AI tools and who is offered them. 55 checks; every ZZ PO, folder, supplier, analyst and setting is removed or restored in `finally`.

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/purchase-orders.php
```

## `tests/purchase-order-tax.php`

Purchase order tax (7.0.0 stage 3, [developer guide](Purchase-Orders-Stage-3-Developer-Guide#tax)): `PurchaseOrderTax::split()` typed net and gross (net + tax always exactly the gross typed); no rate = exactly as before; rates, one default, a comma read as the decimal point; on the total - the percent **copied** (editing the rate never changes an old PO), changing only the title leaves the tax alone, changing only the rate re-splits the amount as typed, No tax; amounts typed including tax and the stamp kept when the setting changes; per line; a retired rate refused on a new PO but kept on its own; delete only when unused; history names the rate. 39 checks.

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/purchase-order-tax.php
```

## `tests/purchase-order-budgets.php`

Budgets ([developer guide](Purchase-Orders-Stage-3-Developer-Guide#budgets)): the budget year (a 1 June start, the 31st of a 30-day month, 30 February refused), dates stamped and kept; ids from the numbering builder - with a counter, and **without one** (ZZB-2026-SW_LIC) where a clash is refused and nothing half-made kept, with a positive control that PO numbers still need their counter; received POs and other currencies refused; the cost centre's only budget picked; committed net or gross, approved or ordered, below zero; warn and block (Send refused, a PO that fits let through); close and delete; **Ordered / Delivered** - the delivered date, committed to spent, the actual cost net and gross, archiving keeps it spent, moving back takes it off, Block at Ordered. 49 checks; counters restored.

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/purchase-order-budgets.php
```

## `tests/purchase-order-send.php`

An issued PO sent to its supplier ([developer guide](Purchase-Orders-Stage-3-Developer-Guide#sending-a-po-to-its-supplier)), through a ZZ mailbox pointed at **`tests/helpers/smtp-sink.php`** - a tiny SMTP catcher on 127.0.0.1 the test starts itself, so nothing reaches a real person. Only issued, numbered POs; with an approval chain only fully approved; no mailbox chosen refused; bad addresses and non-PDFs refused; the email carries the PDF named after the PO, the typed message (decoded from base64) and the organisation in the subject; the PO moves to Ordered, the PDF is filed, history says who; a failed send puts the status back; a budget on Block stops it **before** anything is sent. 23 checks.

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/purchase-order-send.php
```

## `tests/purchase-order-lines.php`

Line items into assets and stock ([developer guide](Purchase-Orders-Stage-3-Developer-Guide#into-assets-and-stock-and-what-arrived)): lines saved in place (an edited line keeps its id); assets from a line - PO number, supplier, cost centre, net cost, serial, linked to the PO and line; hostnames in use or repeated refused; a received PO refused; a line into consumable stock (on hand up, the delivery naming the PO); a removed line's assets staying on the PO; received quantities - refused with the setting off, part delivered (Partially delivered when the install has that status, since #603), more than ordered refused, everything in = Delivered. 25 checks; assets, deliveries, stock and items removed.

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/purchase-order-lines.php
```

## `tests/purchase-order-lifecycle.php`

Discussion #603 ([developer guide](Purchase-Orders-Stage-3-Developer-Guide#after-ordered-partially-delivered-and-completed-discussion-603)): the meanings in order; Database Verification's Partially delivered and Completed, placed after Ordered and Delivered; the open rule (Delivered finished by default, open until Completed with the setting; Rejected, Completed, Archived never); the Open, Awaiting delivery, Delivered and Completed tiles and the list behind Open; Completed stamping the delivered date, Archived keeping it, going back clearing it; Partially delivered committed on a budget; receiving some lines then all of them, and never backwards; the AI tools using the same rule. 24 checks.

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/purchase-order-lifecycle.php
```

## `tests/purchase-order-document-view.php`

Discussion #603: a PO's documents in the shared viewer, over HTTP (`FREEITSM_TEST_URL`, `FREEITSM_SESS_DIR`). PDF and PNG go out as themselves, inline, under the sandbox CSP; Word and SVG as attachments (SVG can carry script); nosniff everywhere; the plain download unchanged; audited as a view; signed-out refused; Files and Purchase orders share one allowlist (`includes/files/view_types.php`). 15 checks.

```
FREEITSM_TEST_URL=<url> FREEITSM_SESS_DIR=<dir> php tests/purchase-order-document-view.php
```

## `tests/purchase-order-company-workflow.php`

Discussion #603 part 4 ([developer guide](Purchase-Orders-Parties-Developer-Guide#1-statuses-per-company)), with a ZZ second company added first: a company hides a shared status and adds its own, the other company unaffected; `statusIdFor()` / the default / the approvals move a PO into ITS company's status; a status the company does not use refused on save, the one a PO already has kept; hiding refused for a company's own status, a status an active chain uses (naming it) and the company's last In approval status; deleting a status forgets its hides; the dashboard tile choice - install, company, follow, unknown keys dropped, approval tiles per company, a meaningless empty tile hidden; and Settings over HTTP (`FREEITSM_TEST_URL`, `FREEITSM_SESS_DIR`). 40 checks.

```
FREEITSM_TEST_URL=<url> FREEITSM_SESS_DIR=<dir> php tests/purchase-order-company-workflow.php
```

## `tests/purchase-order-parties.php`

Discussion #603 part 1 ([developer guide](Purchase-Orders-Parties-Developer-Guide#3-contacts-and-other-organisations)): the seeded role lists; contact roles (several, a retired one kept not given, an unknown one refused); a PO's contacts and main contact (another supplier's refused, Send's order and the PDF's attention line, cleared when the supplier changes); other organisations - directory and one-off, the PO's own supplier / another supplier's contact / no role / a duplicate / a bad email refused, the setting stopping new ones only; search, the supplier's page (*As Manufacturer*), Send's Copy to; Add to suppliers for a row and for the PO's own one-off (an existing supplier reused); the role list; and the endpoints over HTTP, including a contact saved with and without `role_ids`. 49 checks.

```
FREEITSM_TEST_URL=<url> FREEITSM_SESS_DIR=<dir> php tests/purchase-order-parties.php
```

## `tests/purchase-order-companies.php`

Several companies ([developer guide](Purchase-Orders-Stage-3-Developer-Guide#several-companies)), with a ZZ second company added for the run: a PO sent to a supplier is from **its own** company (name, tax ID, logo fallback); a tax rate kept to one company refused on another's PO, a rate with no companies everyone's (positive control), a rate a PO already has kept; Company as an approval condition; each company's own mailbox and terms, falling back to the install's. 22 checks.

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/purchase-order-companies.php
```

## `tests/purchase-order-assistant.php`

Fill from a document ([developer guide](Purchase-Orders-Stage-4-Developer-Guide#fill-from-a-document)), with no AI: `interpret()` fed canned answers - the supplier matched by its legal or trading name and by its name without "Ltd"/"Limited", **never made up**, and no "read as" note when the document named it exactly; a tax rate chosen by percent, and not when the only one is kept to another company; dates that are not real dates, zero and negative lines and empty answers dropped; the total net, or gross when prices include tax; warnings for lines that do not add up and a different currency; `decodeJson()` with a code fence and a sentence round it. Then the gates: no AI set up, the setting off (the default), no Register permission, no text. With `FREEITSM_TEST_FAKE_AI_URL` pointing at an OpenAI-compatible stand-in it also runs end to end through the provider code. 32 checks.

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/purchase-order-assistant.php
```

## `tests/purchase-order-assistant-chat.php`

Ask AI and Draft ([developer guide](Purchase-Orders-Stage-4-Developer-Guide#ask-ai-on-a-po)), against `tests/ai-compatible/mock.php` (model `script`), which it starts with `php -S` - nothing paid, nothing leaves the machine. The sense checks and their negatives (no warning on a plain PO; a duplicate by reference, by the same total within 90 days, not 200 days ago, not a rejected PO; no budget; over budget by how much; waiting); not configured; the opening greeting with the checks in the prompt and the notes fenced; a proposal pending, applied as the person through `save()` - only the fields it named, in History - and not applied twice; a budget, category or date it may not use refused; a reader told in the prompt, refused proposing, applying and drafting; memory per person and per PO, Restart; the draft's prompt carrying the PO number and **not** the notes or budget; MCP's `get_purchase_order` equal to `facts()`. 47 checks.

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/purchase-order-assistant-chat.php
```

## `tests/purchase-order-party.php`

One organisation at a glance and the Dashboard ([developer guide](Purchase-Orders-Developer-Guide#the-dashboard-and-one-organisation-700)). A ZZ supplier with seven POs: named as the supplier; every PO counted; still open leaves out rejected and archived; waiting; one money block per currency, never added together; issued this year with the archived one counted and the rejected one never; last year; received on its own; the 12 months ending with this month (the control that caught the clock-change bug); statuses with the rejected one included; the People link. The list filtered by supplier, by **No cost centre** (7.1), by a one-off's exact name (not one that only starts the same) and by customer company. `overview()`: every PO the person can see, the busiest organisations for the last 12 months only and busiest first. Someone without the module refused both. 24 checks; the ZZ rows and the PO counters put back in `finally`.

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/purchase-order-party.php
```

## `tests/purchase-order-link-search.php`

The search behind Link on a PO's Linked records card: each record type found by number, name or (assets) make and model, the ones already linked left out, an empty search giving the latest, and only what the person can see. 20 checks.

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/purchase-order-link-search.php
```

## `tests/purchase-order-cost-centre-billing.php`

[#614](https://github.com/edmozley/freeitsm/issues/614): Complete, cost centre billing details (Bill to) and the Dashboard by cost centre - 34 checks. See [Purchase orders - Developer Guide](Purchase-Orders-Developer-Guide#complete-bill-to-and-the-dashboard-by-cost-centre-614).

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/purchase-order-cost-centre-billing.php
```

ZZ cost centres and purchase orders, removed in `finally`. Without `FREEITSM_TEST_URL` the HTTP checks are skipped.

## `tests/purchase-orders-api.php`

REST `/purchase-orders` through the real web server ([REST API: Purchase orders](REST-API-Purchase-Orders)): register (number issued, supplier as party, the full record), search by their number with paging, combined filters, a bad direction's 400, PATCH changing only what is sent, a company move refused, history, spend by supplier and its 400, statuses with their stage; a read-only key and a key without the permission refused; **a full key for an analyst without Register refused** for create, update and delete - after a positive control that the same key can read; 404 for a PO that does not exist; delete then 404. **Approvals (7.0.0):** `GET .../approval` before sending (status null), `POST .../approval` answering 201 on the chain that fits, the analyst who registered it refused (422), a decision without a typed name refused (422), the approver approving with the typed name and an IP address, the server-written signed record's SHA-256 in the answer, Reopen refused without Register (403) and allowed with it, and `requested_by`, `category` and `expected_delivery_date` on a PO. **Stage 3:** `tax_rate_id` on POST (total, net and tax), `budget_id`, PATCH `actual_cost`, `GET /purchase-orders/budgets` and `/budgets/{id}` (and its 404), `POST .../received` refused while the setting is off. 40 checks; the ZZ POs (and their approvals), the ZZ chain, keys, analyst and supplier are removed in `finally`.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/purchase-orders-api.php
```

## `tests/purchase-order-approvals.php`

Purchase order approvals end to end through `PurchaseOrdersService` and the generic engine ([developer guide](Purchase-Orders-Approvals-Developer-Guide#tests)): the chain picked by "Use this chain when"; the PO's status following each step; "Only when over 5,000 GBP" skipped for a 1,200 GBP PO and **run** for a EUR one; the fields and status locked while it waits, notes not; whoever registered it refused, even as the named approver; return and resubmit as a new round (and back to step 1 with the restart setting on); a team vote of 2 of 3, a second vote by the same member refused; a manager step for the Requested by person, decided on the portal; the portal documents setting off by default and its three gates when on; the signed record written at once, its fingerprint equal to Files' SHA-256 and to the page re-made from `record_data`, and never carrying script; lock vs warn after approval, Reopen, the PDF copy kept once; withdraw, reject, a fallback and an administrator's override; notifications counted by `event_count` (the bell coalesces) and Remind once a day; the five workflow triggers and the two actions; expected deliveries on the Calendar; Waiting for me, the AI tools (no IP addresses) and the dashboard tile; a deleted PO taking its approvals with it. 111 checks; the test's chain only fits its own ZZ supplier and is tried first, so real chains are never used, and every ZZ PO, chain, team, analyst, person, cost centre, workflow and setting is removed or restored at the end.

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/purchase-order-approvals.php
```

## `tests/purchase-orders-settings.php`

Purchase orders -> Settings through the real web server: the general settings, numbering lists and values, statuses with their order and the in-use rule. 19 checks.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/purchase-orders-settings.php
```

## `tests/project-budget-accounts.php`

Accounts on a project's budget ([#282](https://github.com/edmozley/freeitsm/issues/282) slice 2, [developer guide](Chart-of-Accounts-Developer-Guide#slice-2---accounts-on-budget-lines-510)): one account as one row at 100; splits by percentage and by amount (6,000 / 3,000 of 9,000 = 66.6667 / 33.3333); every refusal - amounts or percentages that do not add up, an account twice, an inactive one newly, another company's, an amount split with no amount - writing nothing; a save without `accounts` keeping them, `[]` clearing them, an account since made inactive kept; the install's defaults by code (capitals ignored), the project's own winning and recorded in History; the Budget tab's data; deleting an account in use refused; and with `FREEITSM_TEST_URL` the REST API (an amount split returned as 25 / 75, a PATCH without accounts keeping them, `PATCH /projects/{id}/budget`). 30 checks; the ZZPBA project, accounts, second company, key and settings are removed or restored in `finally`.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/project-budget-accounts.php
```

## `tests/project-task-accounts.php`

Accounts on tasks ([#282](https://github.com/edmozley/freeitsm/issues/282) slice 3, [developer guide](Chart-of-Accounts-Developer-Guide#slice-3---accounts-on-tasks-510)). A ZZPTA project with a task, its subtask and another task, time on four dates: labour counts the subtask's time (the 5.1.0 fix - 270 minutes, not 210); with no accounts everything is *not assigned*, with an account for time it counts there; a split that does not add up or uses amounts is refused; a 75/25 split covers the task and its subtask; saving it again writes no version; History reads *Task: 75% X, 25% Y*; a subtask's own account wins and, cleared, follows the parent again; on a dated history *all* follows the latest version and *from then on* each hour's version (and hours before the first version go to the account for time); with a project rate the cost per account adds up to the labour total; an account a task uses cannot be deleted; and the REST GET/PATCH and `labour_by_account`. 21 checks, everything removed or restored in `finally`.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/project-task-accounts.php
```

## `tests/project-income-lines.php`

Income on a project ([#282](https://github.com/edmozley/freeitsm/issues/282) slice 4, [developer guide](Chart-of-Accounts-Developer-Guide#slice-4---income-lines-510)): totals, income kept OUT of the budget's planned and actual, a line's account and dates, only income accounts offered, History; refused - no name, an expense account, received in the future, three decimals, another project's line; an inactive income account kept on its line but not offered to a new one; an account in use not deletable; delete; the REST POST / PATCH (keeping what it leaves out) / DELETE and `income` on `/budget`; the project's deletion removing its lines. 19 checks.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/project-income-lines.php
```

## `tests/project-account-breakdown.php`

Costs and income by account ([#282](https://github.com/edmozley/freeitsm/issues/282) slice 5, [developer guide](Chart-of-Accounts-Developer-Guide#slice-5---costs-and-income-by-account-510)) - that `projectAccountBreakdown()` always adds up to the Budget tab's planned / actual / forecast: a 70/30 split, one account and a line with none (*not assigned*); grouping by kind with subtotals; a project account for other spending catching the line with none; hours mode putting hours on the accounts and no invented money; priced labour landing on the task's account; a labour cover line larger than the time (the forecast follows the plan line) and smaller (labour wins); a dollar contract never added to pounds; income as its own section with the costs unchanged; net = income less costs; and over HTTP `by_account` on `GET /budget` and `GET /projects/by-account` (one breakdown per currency). 19 checks; settings and rates restored, everything named ZZPAB removed in `finally`.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/project-account-breakdown.php
```

## `tests/contract-documents-api.php`

A contract's documents in REST v1 ([#606](https://github.com/edmozley/freeitsm/issues/606), [developer guide](Project-Documents-API-Developer-Guide#-contract-documents-606)), over HTTP with real keys: upload (and the document takes the contract's company), the same upload again (200) and a different one with the same `client_reference` (409), a link, a `javascript:` link refused, a read-only key refused; the list and `?client_reference=`; content refused without `documents.download`, the exact bytes with it, the access-log row, a link's URL as JSON, the download guard (429); another contract's document, an unknown contract and a contract in a company the key is not limited to all 404; attach (201, then 200) and remove (lives on / last link / again 404). Adds a temporary ZZCD company so the company check runs on a single-company install. 26 checks; everything named ZZCD removed in `finally`.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/contract-documents-api.php
```

## `tests/project-documents-api.php`

A project's documents in REST v1 and the API's threat protection ([#287](https://github.com/edmozley/freeitsm/issues/287), [developer guide](Project-Documents-API-Developer-Guide), [threat protection](API-Threat-Protection-Developer-Guide)), over HTTP with real keys: upload, the same upload again (200) and a different one with the same `client_reference` (409), a link and a `javascript:` link refused, the list and `?client_reference=`; content refused without `documents.download`, the exact bytes with it, the access-log row with the key and bytes, a link's URL as JSON; another project's document, a members-only project and an unknown project all 404; attach and remove (lives on / last link). Then the download guard (alert once, 429 at the limit, switched off with a reason), allowed addresses and ranges, allowed hours (refuse, alert-only, an overnight window), a new address raising a bell, a probing key switched off, and an address blocked for bad keys; administrator keys (allowed / only with addresses / not allowed); the activity log (rows with status, error code, time and size; calls with no valid key; failures only); and the tidy-up (archive by day and by month - one zip, a CSV per day, named by first and last record and renamed as days join - delete, recent rows kept, the job registered). 45 checks; every setting restored and everything named ZZPD removed in `finally`.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/project-documents-api.php
```



## `tests/translations-upload.php`

Translations uploaded ([#329](https://github.com/edmozley/freeitsm/issues/329)). Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`; run it from the install's own folder (it reads the cache the web server writes there). Through `api/system/translations.php` as an administrator (and a non-administrator, turned away), with ZZ329 strings removed at the end. 16 checks: coverage; Download is a zip with the guide and a TSV per part; an upload uses the good line and refuses a lost placeholder and an invented key with reasons, and does not store a line left in English; the cache file is plain JSON; `I18n::tFor()` shows the uploaded string; English is never overridden; a zip upload works; a file for another language is refused; Export gives mergeable chunk pairs; `lang/` is never written; everything gone again, cache included.

```bash
cd <install> && FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/translations-upload.php
```

## `tests/record-delete.php`

Delete records ([#530](https://github.com/edmozley/freeitsm/issues/530)). Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. Through `api/system/delete_records.php` as a signed-in administrator (and a non-administrator, turned away), over ZZ530 records removed at the end. 32 checks: find and preview (history, holder, ticket link - and nothing changed); the typed name required; an asset and a person deleted into the bin with their own rows gone and a ticket kept but cleared; a restore refused while another person has the same email, with nothing half-restored; both restored exactly; a person's held asset is an assignment (removed, not left held by nobody); no second restore; Retire; a person a live directory source imports refused until its import is off; a purge past the bin's days; companies - the Default refused, one with a person in it listed and refused, its own domain going with it, deleted once empty and restored with its domain; every action in the system log.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/record-delete.php
```

## `tests/task-clone.php`

Clone a task ([#441](https://github.com/edmozley/freeitsm/issues/441) stage 3). Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. Over a ZZ441C task with two subtasks (one done), a tag and a comment, removed at the end, through `api/tasks/clone.php` as a signed-in administrator and the REST API with a throwaway key. 10 checks: cloned with two subtasks; title, description, priority, assignee and dates kept; starts open; same tags; subtasks re-made open; comments not copied; *cloned from* / *cloned to* from each end; a subtask is refused; REST 201 with the new task; everything gone again.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/task-clone.php
```

## `tests/task-boards.php`

Saved task boards ([#441](https://github.com/edmozley/freeitsm/issues/441) stage 2). Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. Through `api/tasks/boards.php` as two signed-in non-administrators, over ZZ441 boards and a ZZ441 team removed at the end. 12 checks: a board needs a name and a column; its config is cleaned (bad statuses dropped, unknown filter becomes *my*, nothing extra kept); *Only me* is not seen by the other analyst; a team board must be for one of your own teams, is seen by members only, and appears once the other analyst joins; *Everyone* is seen by all and marked as someone else's; only the owner can change or delete it; everything made is gone again. Since [#584](https://github.com/edmozley/freeitsm/issues/584) (15 checks): a saved view keeps the View group (board or list, columns by, hide done, card order, subtasks) and nothing extra; unknown values fall back to the defaults; *Update this view* replaces them in place; a view saved without them keeps `view: null`.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/task-boards.php
```

## `tests/task-links.php`

Links between tasks ([#441](https://github.com/edmozley/freeitsm/issues/441)). Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. Over four ZZ441 tasks, removed at the end, through `api/tasks/links.php` as a signed-in administrator and the REST API with a throwaway key. 17 checks: both ends read their own word (waits for / blocks, duplicated by / duplicates, relates); a loop, a self-link and a duplicate are refused; the board summary marks the blocked task; the completion rule only with the setting on, and lifted once the blocker is done; removal from both ends with both histories; deleting a task removes its links; REST list, link (201) and removal by id.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/task-links.php
```

## `tests/lms-policies.php`

Policies in the LMS ([Policies - Developer Guide](Policies-Developer-Guide)). Needs `FREEITSM_TEST_DATABASE`; the HTTP half needs the install URL as the argument and `FREEITSM_SESS_DIR`. 38 checks over ZZ articles, a ZZ learning group and an assignment, all removed afterwards: which articles may become a policy (a draft and one on an access list refused; the picker list); accepting the version on screen and refusing a stale one; the permanent record and progress marked completed; a minor change leaving acceptances standing (the `policy_version` TRAP) and *everyone must accept again* not - progress reset, deadline moved, logged, old row kept; overdue; who may ask again (a manager and the article's owner - the control - and nobody else); then over HTTP as an administrator (learner view, stale version refused, report, CSV, Knowledge's question) and as a portal user (the page, an analysts-only article refused and the manager warned, accepted once the audience includes the portal - the control; the report refused).

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_SESS_DIR=<session dir> php tests/lms-policies.php http://localhost/<install>
```

## `tests/lms-policies-stage2.php`

Policies stage 2 ([Policies - Developer Guide §7](Policies-Developer-Guide#7-stage-2-3483-3486)). Needs `FREEITSM_TEST_DATABASE` and Database Verification. 31 checks over a ZZ company, location, portal users (with a department, company, location and a manager), an analyst, an article and a policy, all removed afterwards: department rules matching whatever the case and spacing, not another department (control), both reach functions agreeing, a mover dropping one and picking up another, two departments on one course; company and location rules; seeding and a later joiner's own deadline, with the control (joiner days off); manager notices - one per manager per course, an analyst's manager through the same email, not before *N* days (control), sent again only when the list changes; the Report Pack block matching the policy page; Watchtower's count for an LMS manager and nothing for anyone else; My Courses; and *What changed?* - the paragraph diff, and only the changed paragraphs sent to the stand-in AI.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/lms-policies-stage2.php
```

## `tests/corner-spacing-guard.php`

Added by PR [#555](https://github.com/edmozley/freeitsm/pull/555) (@cloudcogsio, [review](Corners-Spacing-Tokens-PR-Review)). Counts the literal corners (`border-radius`) and spacing (`padding`, `margin`, `gap`) in every stylesheet and page and compares them with `tests/baselines/corners.json` and `spacing.json`: a file's count may only go down, and a new file starts at zero - use the `--radius-*` / `--space-*` tokens. It also checks `theme.css` still defines each token at the value the one-pass swap relied on. The files and exemptions (emails, TinyMCE's iframe, uploaded courses in `lms/content/`) are the font-size guard's, from `tests/support/font_size_scope.php`.

```
php tests/corner-spacing-guard.php            # check
php tests/corner-spacing-guard.php --update   # after a conversion lowers a count: lock it in
```

Runs in CI (*Web exposure* job), next to the font-size guard.

## `tests/project-report.php`

**After 7.6.0, discussion #394.** The project report, 19 checks: the default choices leave risks out and a ticked set is taken literally; a members-only project gives an outsider nothing (not found); over HTTP the page has the project, stage, tasks and people - and never an email address; risks only when ticked and never a decision; "Finished tasks too" unticked drops the finished task; viewing records nothing and `print=1` records one history line by the reader; an unknown id is a 404. See [Project report - Developer Guide](Project-Report-Developer-Guide).

```
FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_URL=http://localhost/freeitsm-prtest/ php tests/project-report.php
```

---

## `tests/project-task-visibility.php`

**After 7.1.0, [#585](https://github.com/edmozley/freeitsm/issues/585).** Who sees the tasks of a members-only project ([Projects internals 8.1](Projects-Internals-1-Architecture)): off by default and then nothing changes; on - an outsider no longer sees the task nor its subtask with no project of its own, the project manager sees both, the person the task is given to outside the team still sees it (not the subtask), an everyone project's task and a task with no project are untouched, a collaborator sees theirs, the system sees all and search fails closed; `analystCanAccessTask()`, `TasksService::canRead()` and `listFor()` follow it; every read door asks. 25 checks; everything ZZPTV and the setting put back in `finally`.

```
FREEITSM_TEST_DATABASE=<test db> php tests/project-task-visibility.php
```

## `tests/sso-login-log.php`

**After 7.1.0, [#586](https://github.com/edmozley/freeitsm/issues/586).** Single sign-on in the User logins log ([developer guide](SSO-JIT-and-Profile-Sync-Developer-Guide#8-sign-ins-in-the-log-after-710-586)): `loginLogWrite()` writes method, provider and reason with the address and browser; through the real `oidc_callback.php` with a forged session for a ZZ provider, a refusal (state mismatch) is logged as failed with the provider's name and the reason shown, on the service desk, and a sign-in cancelled at the provider is logged with the provider's words, marked portal. Success needs a live IdP: its two writes, and the viewer's tag and reason, are checked in the source. 11 checks; the ZZ provider and its rows removed in `finally`.

```
FREEITSM_TEST_DATABASE=<test db> FREEITSM_TEST_URL=<test install> php tests/sso-login-log.php
```

## `tests/files-rename-redraw.php`

**After 7.1.0, [#587](https://github.com/edmozley/freeitsm/issues/587).** Files never redraws under an open rename box ([#587 write-up](Issue-587-New-Folder-Error)): `render()` and `onChanged()` hold while renaming, the box marks and clears it, a held refresh is done when it closes, and the blur finishes on the next tick. 5 checks, in CI. **Control:** the file before the fix fails all five (`php tests/files-rename-redraw.php <old copy>`).

```
php tests/files-rename-redraw.php
```

## `tests/spreadsheet-sheet-choice.php`

**After 7.1.0, [#557](https://github.com/edmozley/freeitsm/issues/557) part 2.** Which sheet of a workbook the cost centre and Accounts imports read ([#557 write-up](Issue-557-Import-Kept-The-Old-File#part-2-the-wrong-sheet-20-december-2026)): several sheets with the second active reads the second; a hidden first sheet reads the first visible; a very hidden active tab falls back to the first visible; one sheet; a CSV reports no sheet; both endpoints return the sheet, both screens show it and the import log uses the same rule. Real workbooks built with `spreadsheetZipStore()` in a temp folder. 12 checks, in CI (*imports read the sheet that was showing*). **Control:** the old reader read the first sheet - the old copy.

```
php tests/spreadsheet-sheet-choice.php
```

## `tests/import-log.php`

Verbose import logs ([Import logs - Developer Guide](Import-Logs-Developer-Guide), GH #557). No database: drives an `ImportLog` built by reflection and reads its lines back - the heading row (each heading's column and what it was read as, the known columns not in the file, a missing Code as an error) and one line per row (skipped, refused with every reason and the values read, create, update with its fields, unchanged, inactive). Checks the temporary upload is deleted with logging off (`importLogDone(null, ...)`), and that both import endpoints start a log, hand it every stage and end through `importLogDone` - the 6.7.0 copy of `api/system/cost_centres.php` (from git) is the control and must fail.

```
php tests/import-log.php
```


## Domains: #551 monitoring improvements

| Test | What it proves | Needs |
|---|---|---|
| `tests/domains-dkim.php` | selector@subdomain hosts; a published Microsoft 365 selector is "found" or "waiting for its key" (info, 0 points), never "not published"; a selector with no record is still the warning (13) | internet (microsoft.com) |
| `tests/domains-accept-findings.php` | owner-only by default, reason required, a past review date refused, only a finding on the last check, never the fatal ones; points back, kept visible, history; a changed finding and a passed review date count again, the owner told once; withdraw; the "editors" setting (23) | test database, two non-admin analysts |
| `tests/domains-ct-kinds.php` | names and issuer families; the router's bell (none for renewals); first / renewal / same / new_name / new_issuer; serial backfill (13) | test database, no crt.sh |
| `tests/domains-registrar-expiry.php` | lookups never move the date while the registrar's is set; registry date kept; in grace; clearing goes back; reg_grace vs reg_expired (13) | test database; internet for the last part |

## `tests/trust-center.php`

System -> Trust Center (roadmap item 5): who may open it (never saved = administrators only; named people; every analyst; administrators always; an unknown stored value = administrators only; a page with no grant still refuses a non-admin) and what it shows (every registered AI feature, no API key anywhere in the facts, providers and hosts for set-up features, the no-telemetry line). 14 checks; both settings put back in `finally`. See [Trust Center - developer guide](Trust-Center-Developer-Guide).

```
php tests/trust-center.php
```

## `tests/report-pack-note-wrap.php`

Report Packs (#618): a table footnote, a block's snapshot note and the uptime and timeline blocks' empty messages wrap inside the block. Loads the real layout engine (`assets/js/report-packs/engine.js`) in headless Chrome and measures each at 120 mm - every line must end inside the block, and the long footnote must break onto several lines. `RP_ENGINE=<path>` points it at another engine: the old one fails all 5. See [Issue 618](Issue-618-Report-Pack-Notes-Wrap).

---

## `tests/api-org-data.php`

### What it tests

The REST routes for departments, teams and locations ([developer guide](Organisational-Data-API-Developer-Guide)), over HTTP, and the three screen endpoints that now share their services. 64 checks, each refusal beside a positive control: departments and teams refused for a key for one company and for an analyst without the right; a taken name 409 with `existing_id`; PATCH changes only what is sent; `PUT /departments/{id}/teams` replaces the list and refuses an unknown team without changing it; locations made in the key's company or `company_id`, another company's location 404 and unchangeable and refused as a parent, a move into its own subtree 422, `company_id` on PATCH 422; shared locations only for an all-companies key, seen and built under by a second company but not changeable by it, unsharing with a shared child 409; `?name=` / `?parent_id=` / `?active=`; and `save_department.php`, `save_department_teams.php`, `save_team.php`, `save_asset_location.php` answering with their old sentences.

### How it works

A ZZ second company is added so the install is multi-company for the run; throwaway API keys (all companies, company B only, and one for an analyst without the departments or locations right, when the install has one); a forged administrator session for the screen endpoints. Everything ZZ is removed in `finally`, children first.

### Run it

```
FREEITSM_TEST_DATABASE=<test db> FREEITSM_TEST_URL=http://localhost/<test install> FREEITSM_SESS_DIR=<session folder> php tests/api-org-data.php
```

### If it fails

A key for one company changing a department or team, or reaching another company's location, is a scope hole - treat as blocking. A screen endpoint answering differently means the move into the services changed behaviour.

---

## `tests/reporting-views.php`

### What it tests

The reporting views and worked queries ([developer guide](Reporting-Views-Developer-Guide)). **Files only** (54 checks, in CI): each view's SELECT gives exactly the columns its data dictionary lists, in order, every line aliased, every column described, no message bodies or descriptions, a positive control (an undocumented column is caught), and every worked query reads only the views. **With a database** (90): the views are created, a second run changes nothing, a dropped view comes back, the real columns match, row counts equal the tables', no row without a company, and ZZ tickets prove the rules - trash left out, a confidential subject NULL and flagged, the Default company filled in, owner_id over the stale assigned-analyst column, a closed status counted as closed, clock minutes to close; every worked query runs.

### Run it

```
php tests/reporting-views.php                                        # files only
FREEITSM_TEST_DATABASE=<test db> php tests/reporting-views.php       # also creates the views there and checks them
```

### If it fails

A column mismatch means the data dictionary and the view disagree - fix the view's `columns` or its SELECT, then regenerate the wiki pages (`php scripts/gen_reporting_docs.php <wiki folder>`). A confidential subject showing is a privacy fault - treat as blocking.

---

## `tests/powerbi-template.php`

### What it tests

The Power BI template ([developer guide](Power-BI-Template-Developer-Guide)). **Files only** (30 checks, in CI): the committed project is what `scripts/gen_powerbi_template.php` writes; every reporting-view column is in the model with a type; every query is one `Odbc.Query` SELECT with the demo filter; the measures table is Metrics; every measure has its card twin; every measure and column a visual uses exists; no table column is `active`; the `.pbit` holds every table and the generated measures, five parameters with no values, and nothing from a test install. **With `FREEITSM_TEST_URL`** (34): the download is refused without a session, the file is never served directly, a signed-in analyst gets it byte for byte, and an analyst without Reporting is refused.

### Run it

```
php tests/powerbi-template.php
FREEITSM_TEST_URL=http://localhost/<test install> FREEITSM_SESS_DIR=<session folder> php tests/powerbi-template.php
```

### If it fails

"Not what the generator writes": run `php scripts/gen_powerbi_template.php` and commit both. "Measures are not the generated ones": the `.pbit` was not saved again after a change - open `database/powerbi/FreeITSM/FreeITSM.pbip` in Power BI Desktop and Save as template (without refreshing).
