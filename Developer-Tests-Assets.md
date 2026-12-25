# 🧪 Developer Tests — Assets & CMDB

Part of [Developer Tests](Developer-Tests). Twenty-six suites covering the asset
estate: importing it, extending it with custom fields, what the inventory agent
reports, recognising a renamed machine, numbering and labelling it (label designs
from 4.8.0), the CMDB's typed properties, the Proxmox and Cloud Director syncs,
and holders from Intune - plus the Network Mapper's drawing features from GH #433 (see [Network Mapper suites](#network-mapper-suites) at the end).

**Almost all touch the database** (`asset-label-designs.php` only from its part 2). The older suites create only rows with their own
prefix and sweep them before *and* after, including on failure, because the
services they drive open their own transactions. The three added in 3.1.0 can
do better: the reconciliation and tag services **join** a transaction the caller
already holds, so those suites run inside one that is always rolled back, and
the labels suite only reads. A sweep is only ever by the suite's own prefix —
never a broad pattern like `COMP%` that could match a real machine.

| Test | Prefix it uses | Needs |
|---|---|---|
| [`asset-import.php`](#testsasset-importphp) | `zzimp` | Database |
| [`asset-custom-fields.php`](#testsasset-custom-fieldsphp) | `zz_af_` | Database |
| [`asset-type-layout.php`](#testsasset-type-layoutphp) | `ZZ Layout` | Database (rolled back) |
| [`asset-physical-disks.php`](#testsasset-physical-disksphp) | `ZZPD` | Database + local HTTP |
| [`asset-disk-hiding.php`](#testsasset-disk-hidingphp) | `ZZDH` | Database + local HTTP |
| [`asset-last-seen-repair.php`](#testsasset-last-seen-repairphp) | `ZZLS` | Database |
| [`cmdb-typed-fields.php`](#testscmdb-typed-fieldsphp) | `zz_parity` | Database |
| [`cmdb-relationship-direction.php`](#testscmdb-relationship-directionphp) | ZZ class, objects, relationship type, analyst | Database + HTTP |
| [`cmdb-text-links.php`](#testscmdb-text-linksphp) | — | Chrome or Edge, no database |
| [`cmdb-breadcrumb-class.php`](#testscmdb-breadcrumb-classphp) | — | Chrome or Edge, no database |
| [`contract-assets.php`](#testscontract-assetsphp) | `ZZCA` | Database |
| [`asset-reconciliation.php`](#testsasset-reconciliationphp) | `ZZREC-` | Database (rolled back) |
| [`asset-tag-numbering.php`](#testsasset-tag-numberingphp) | `ZZTAG-` | Database (rolled back) |
| [`asset-labels.php`](#testsasset-labelsphp) | — | Database (read-only) |
| [`hypervisor-sync.php`](#testshypervisor-syncphp) | `ZZHV` | Database (rolled back) |
| [`vm-assets.php`](#testsvm-assetsphp) | `ZZVM` | Database (removed) + HTTP |
| [`leases.php`](#testsleasesphp) | `ZZLEASE` | Database (rolled back) |
| [`contract-description-lines.php`](#testscontract-description-linesphp) | `ZZ611` | Database (removed) + HTTP + Chrome (a one-off page, removed) |
| [`contract-customer-party.php`](#testscontract-customer-partyphp) | `ZZ` | Database (rolled back) |
| [`contracts-data-protection.php`](#testscontracts-data-protectionphp) | `ZZ569` | Database (deleted in finally) |
| [`contract-delete.php`](#testscontract-deletephp) | `ZZCD` | Database (deleted in finally) + HTTP (the page and the real endpoint) |
| [`contract-notice.php`](#testscontract-noticephp) | `ZZ-NT` | Nothing for the arithmetic; the database (deleted in finally) |
| [`rfp-companies.php`](#testsrfp-companiesphp) | `ZZ` | Database (rolled back) |
| [`asset-label-designs.php`](#testsasset-label-designsphp) | test company `987654` | Nothing; part 2 the database |
| [`intune-primary-user.php`](#testsintune-primary-userphp) | `ZZ` | Database (rolled back) |
| [`intune-last-seen.php`](#testsintune-last-seenphp) | `ZZ-LS-` | Database (rolled back) |
| [`intune-device-filter.php`](#testsintune-device-filterphp) | `zz512-` | Database (rolled back) |
| [`software-licence-term.php`](#testssoftware-licence-termphp) | `zz_lterm_` | A scratch database it creates and drops; the mysql client |
| [`network-mapper-node-style.php`](#testsnetwork-mapper-node-stylephp) | `ZZ node style` | Database, two CMDB objects |
| [`network-mapper-shapes.php`](#testsnetwork-mapper-shapesphp) | `ZZ shapes` | Database, two CMDB objects |
| [`network-mapper-pages.php`](#testsnetwork-mapper-pagesphp) | `ZZ pages` | Database, two CMDB objects |
| [`network-mapper-connectors.php`](#testsnetwork-mapper-connectorsphp) | `ZZ connectors` | Database, two CMDB objects |
| [`network-mapper-icon-libraries.php`](#testsnetwork-mapper-icon-librariesphp) | `ZZ icons` library slug | Database, two CMDB objects |
| [`network-mapper-articles.php`](#testsnetwork-mapper-articlesphp) | ZZ articles + ZZ diagram | Database, a non-admin analyst with Network Mapper + Knowledge |
| [`files-save-export.php`](#testsfiles-save-exportphp) | `ZZ export test` folder | Database + file store, Files module on |
| [`api-network-mapper-drawing.php`](#testsapi-network-mapper-drawingphp) | `ZZ api drawing` + a temporary API key | Database + local HTTP, two CMDB objects |
| [`vcenter-connection-test.php`](#testsvcenter-connection-testphp) | — | Nothing: no database, no real vCenter. Ports 28443-28445 and 28449 free on 127.0.0.1 |
| [`asset-inventory-runtimes.php`](#testsasset-inventory-runtimesphp) | — | Nothing: files only |

---

## `tests/vcenter-connection-test.php`

### What it tests
The **Settings → vCenter → Test** steps in `includes/vcenter_diagnose.php` ([#445](https://github.com/edmozley/freeitsm/issues/445), 5.12.0) - eight scenarios, 33 checks:

1. Everything works - all nine steps ok, the totals (VMs, running, vCPUs, memory, storage), the version, the certificate's issuer
2. A pasted `https://host:port/ui/` - a warning, the right URL, and still signs in; `vcenterBaseUrl()`, which the sync uses, strips the same
3. A name that does not resolve, 4. a closed port, 5. a certificate this server does not trust, 6. an older vCenter with only `/rest`, 7. a wrong password, 8. a user who sees no VMs

**The control:** each failure scenario asserts the step that should fail *and* that every step after it was skipped and none before it failed - a check that silently passed would show up as the wrong first red line. Every scenario also asserts that neither the password, the session id nor an `Authorization` value appears anywhere in the result.

### How it works
It makes a throwaway certificate authority (`ZZ Test VMCA`) and a server certificate for `localhost` with PHP's openssl functions, then starts three small TLS servers on 127.0.0.1 with `proc_open`: one answers like vSphere 8 (`/api`), one like 6.7 (`/rest`, answers wrapped in `{"value": ...}`), one returns no VMs. `SSL_CA_BUNDLE` points at the throwaway CA, so certificates are verified as an install would verify them. Scenario 5 runs in a child process that keeps the shipped bundle, because constants cannot be redefined.

### Run it
```
php tests/vcenter-connection-test.php
```
Needs only PHP with openssl. Removes its certificates and stops its servers in a `finally`.

### If it fails
- *stub on 28443 did not start* - something is using the port.
- *first red line is the certificate* fails in scenario 1 - the throwaway CA was not used; check `SSL_CA_BUNDLE` handling in `sslApplyCurl()`.
- *session id never appears* fails - `vcDiagRedact()` missed a header or the body; that is a leak to whoever pastes the result into an issue.

---

## `tests/asset-inventory-runtimes.php`

### What it tests
`AssetInventoryService::isRuntime()` in `includes/services/asset_inventory.php` (PR [#519](https://github.com/edmozley/freeitsm/pull/519), Dr4inder): which installed programs are runtime libraries, kept with the **components** whatever the source says. Windows lists the Visual C++ redistributables and the .NET runtimes in Programs and Features, so every inventory source reported a dozen of them per PC as applications. 20 checks:

1. **13 runtimes** - real names read from Windows 11 PCs: Visual C++ redistributables from 2010 to v14 (including a *Minimum Runtime*), the .NET Runtime, Host FX Resolver and Targeting Packs (.NET and .NET Framework 4.8), ASP.NET Core Shared Framework and Runtime, the Windows Desktop Runtime, and Edge WebView2 in English and German (*WebView2-Laufzeit*).
2. **7 that stay applications** - the controls: an ordinary program (*STARFACE App*), a .NET SDK, a .NET templates pack, the .NET Framework 4.8 SDK, Visual Studio Code, Microsoft Edge and *Paint.NET*.

**The control:** empty `AssetInventoryService::RUNTIMES` and every "is a runtime" check fails; a pattern loosened to match any `.NET` fails the *Paint.NET* and SDK checks.

### How it works
Loads the service file and calls `isRuntime()` on each name - no database, no class bootstrap. Where the result is used (`applySection()`, for the agent and REST alike) is described in [Inventory freshness - Developer Guide § 9](Inventory-Freshness-Developer-Guide#9--what-the-agent-sends-devices-one-program-per-name-runtimes-pr-519).

### Run it
```
php tests/asset-inventory-runtimes.php
```

### If it fails
- *is a runtime: ...* fails - a pattern in `RUNTIMES` was narrowed, or Microsoft renamed the product; add the new name to the test and a pattern anchored on `^Microsoft ...`.
- *stays an application: ...* fails - a pattern is too loose. Every PC that reports that program would move it to the components at its next report, so fix the pattern, not the test.

---

## `tests/asset-import.php`

### What it tests

Not *"does it read a CSV"* — it obviously does — but the four things that make an
import safe to leave running unattended on a schedule:

1. **Reconciliation.** The same file twice must **update, never duplicate**, and
   an ambiguous match must **refuse rather than guess**.
2. **Preview.** Reports exactly what a live run would do, and **writes nothing**.
3. **The holding area.** A bad row is kept, with its reason *and its source
   line*, so somebody can see what to correct.
4. **Rows that vanish.** Handled by an explicit policy, never a default guess.

### How it works

Writes a real CSV to the system temp directory and runs the import service
against it, then runs it again to test reconciliation. Sweeps `zzimp`-prefixed
rows out of `asset_import_runs`, `asset_import_run_entries`, `assets`,
`asset_history` and the field-set tables before and after.

### Run it

```
php tests/asset-import.php
```

### If it fails

- **Reconciliation** — a repeat import is now duplicating assets. This is the one
  that silently doubles a customer's estate overnight, so treat it as blocking.
- **Preview wrote something** — the preview path has picked up a write. Anyone
  using preview to check a risky file is now being changed by the check.
- **The holding area lost the source line** — a rejected row is no longer
  traceable to the line it came from, which makes a failed import unfixable.

---

## `tests/asset-type-layout.php`

### What it tests

Per-type layouts ([#200](https://github.com/edmozley/freeitsm/issues/200)) and the storage rule they rest on: **no row means shown**. A type nobody configured shows everything; saving the default layout stores no rows; a tab added in a later release still appears on a type saved before it existed; an unknown stored key is ignored; `normalise()` can never hide identity or move Key info; every preset names real keys; deleting a type takes its layout with it. See [Asset type layouts - Developer Guide](Asset-Type-Layouts-Developer-Guide#8--testing-it).

### How it works

Drives `AssetTypeLayout` directly against a `ZZ Layout` type, inside one transaction that is always rolled back.

### Run it

```
php tests/asset-type-layout.php
```

### If it fails

A failure in *stores no rows* or *still appears* means an upgrade would change installs nobody configured - fix that before anything else.

---

## `tests/asset-custom-fields.php`

### What it tests

The scenario the feature was built for, end to end, exactly as it was described:

> *"We buy 10 TVs for our meeting rooms and on day 1 my manager says record make,
> model and size. Then 6 months later he wants to pilot making SOME of them smart
> — can I add IP address, MAC address and Netflix enabled to SOME of the TVs and
> leave the others?"*

So the test **buys ten televisions**, records three fields on all of them, then
six months later adds three more fields to three of them, and asserts the other
**seven are untouched** — no rows, no fields, nothing to fill in.

### How it works

Drives `AssetFieldsService` directly. `errOf()` captures `ServiceError` messages
so refusals can be asserted by their text. It never edits an existing field set,
only `zz_af_`-prefixed ones.

### Run it

```
php tests/asset-custom-fields.php
```

### If it fails

The assertion about the **other seven** is the important one. If adding fields to
a subset touches assets outside that subset, the feature has become "add these
fields to everything", which is the opposite of what it is for.

---

## `tests/asset-physical-disks.php`

### What it tests

Physical disks reported by the inventory agent. The agent has sent
`disks.physical` — model, **serial**, size, media type, interface — since its
first version, and the ingest endpoint read only `disks.logical` and **dropped
the rest on the floor**.

### How it works

🔑 **It drives the real ingest endpoint over HTTP**, with a real agent-shaped
payload, auth header and JSON body — because that is how the agent reaches it. A
direct include would skip half of what can go wrong. It then reads the data back
**the way the asset screen does**, not the way the writer wrote it.

Creates an asset and an API key, both prefixed `ZZPD`, and removes them plus
whatever rows the endpoint wrote.

### Run it

```
php tests/asset-physical-disks.php
```

Needs the app reachable at `http://localhost/freeitsm-app`, or set
`FREEITSM_BASE_URL`.

### If it fails

If every assertion fails at once, check the base URL first — the test is probably
not reaching the app at all. A single field missing means the ingest endpoint has
stopped reading that part of the agent's payload.

---

## `tests/asset-disk-hiding.php`

### What it tests

Hiding a physical drive you do not care about.

🔴 **The test that matters is "a hidden drive stays hidden after the agent reports
again".** `asset_physical_disks` is cleared and rewritten on every run and **the
row ids are reissued**, so any implementation that remembers a disk by id, or by
a column on its row, passes every other test here and then fails silently, hours
later, on a customer's scheduled task.

### How it works

By **genuinely re-posting to the real ingest endpoint**, not by simulating one.
That is the only way to exercise the clear-and-rewrite the agent actually causes.

### Run it

```
php tests/asset-disk-hiding.php
```

Needs the app reachable over HTTP, as above.

### If it fails

If only the "stays hidden after the agent reports again" assertion is red,
something is identifying a disk by a value that does not survive a re-report.
A hidden disk must be remembered by something stable — its serial or model —
not by its row.

---

## `tests/asset-last-seen-repair.php`

### What it tests

The repair that `db_verify.php` runs on upgrade. Creating an asset by hand used
to stamp `last_seen` as well as `first_seen`, as though something had reported
it. Once `last_seen` went on screen, **every television and SIM card in every
install started reading "21 days ago" in amber** — and had been inflating the
Watchtower "not seen" count all along.

It pins down five things:

- the repair fires on a hand-added asset that never reported
- 🔴 it **never** touches an asset an agent has reported
- the date is not destroyed, only de-duplicated — `first_seen` keeps it
- it is **idempotent**, so it needs no run-once flag
- the **preview counts the same rows the repair updates** — the two are
  maintained by hand in different files and will drift the first time somebody
  edits one of them

### Run it

```
php tests/asset-last-seen-repair.php
```

### If it fails

- **"does not touch a reported asset"** — the repair has become too broad and is
  rewriting real agent data. Blocking.
- **Preview/repair disagree** — exactly the drift the last assertion exists to
  catch. Whoever edited one file must edit the other; the preview is what an
  admin reads before agreeing to the change.

---

## `tests/cmdb-relationship-direction.php`

CMDB relationships read the right way round wherever they are put into words (5.1.0, [write-up](CMDB-Relationships-Read-Backwards)). Makes a host, a VM and an app linked *runs on / hosts*, then checks what the AI summary is told (`cmdbObjectSummaryMessage()`: source first, forward verb, never "hosts this", no "What depends on this object") and calls the real `api/network-mapper/get_related_objects.php` with a signed-in session (the VM incoming, labelled *runs on*). 8 checks; everything it makes is removed in `finally`.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=<that install's URL> php tests/cmdb-relationship-direction.php
```

## `tests/cmdb-text-links.php`

A web address in a CMDB text property is a link, and the value can still be edited (PR #522, by @Dr4inder; [developer guide](CMDB-Developer-Guide)). Runs the shipped `propCard()`, `propValueHtml()`, `linkifiedText()`, `wireProps()` and `beginEdit()` from `cmdb/object.js` in headless Chrome through `tests/support/ticket-workspace-browser.php`, with a fake CI. Checks: a URL is a link to that exact address (query string and `&` intact), opening in a new tab with `rel="noopener noreferrer"`; a pencil beside it named for the field; plain text gets no link and no pencil; in a sentence the full stop and an unopened closing bracket stay outside the link and the text around it is kept; a bracket the address opened stays in it; `javascript:`, `data:` and markup stay text; a click on the link does not open the editor; the pencil opens it with the address as typed, and Enter saves the new one; a click on a plain value still edits it.

```
php tests/cmdb-text-links.php
```

12 checks, no database. Control: drop the `text` branch in `propValueHtml()` and the link and pencil checks fail.

## `tests/cmdb-breadcrumb-class.php`

The class in a CI's breadcrumb opens the CMDB list on that class (PR #532, by @Dr4inder). Runs the shipped `breadcrumbHtml()` from `cmdb/object.js` and `readUrlState()` from `cmdb/browse.js` in headless Chrome, so the link and the list are checked against each other: the class link points at the CMDB list, and when the list reads that address its `classId` is the CI's class.

```
php tests/cmdb-breadcrumb-class.php
```

2 checks, no database. Control: put the old `./#class-N` link back and the class check fails.

## `tests/cmdb-typed-fields.php`

### What it tests

A **parity** test for the CMDB's property write path after the typed-field engine
was extracted. Three things must be identical to before the extraction:

- every type stores in the **right column**
- every validation still fires
- every error message is **byte-identical** — they are the REST API's published
  error bodies, so a reworded message is a breaking API change

### How it works

Creates only `zz_parity`-prefixed classes and objects, and sweeps before and
after. ⚠️ **It never edits an existing class** — doing so would rewrite the real
Criticality option list on your database.

### Run it

```
php tests/cmdb-typed-fields.php
```

### If it fails

A wrong column means data is being written where nothing will read it. A changed
error message means an API consumer that matched on the old text has broken —
change it back, or treat it as a deliberate API change and document it.

---

## `tests/contract-delete.php`

### What it tests

Deleting a contract (#615), 7 checks. A ZZ contract with a purchase order and a document linked to it: the contract page carries the Delete button; the real `api/contracts/delete_contract.php` endpoint deletes it; the contract is gone; the purchase order and the document still exist and neither points at the contract any more. On the old code 3 fail (no button, the purchase order still linked, the document still linked). See [#615 write-up](Issue-615-Contracts-No-Delete).

### Run it

```
FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_TEST_URL=http://localhost/freeitsm-prtest FREEITSM_SESS_DIR=C:/wamp64/tmp php tests/contract-delete.php
```

---

## `tests/contract-notice.php`

### What it tests

Notice deadlines (#570), 59 checks. **The arithmetic** (no database): the request's example (31 Dec 2027, six months -> 30 Jun 2027; renewed 12 months -> 30 Jun 2028), month ends and leap years, ending at the end of a quarter or year, a renewing contract past its deadline, open-ended contracts, days and weeks, bad values. **Saving**: worked out on save, follows the end date, a typed date kept, an older caller's fields untouched, nothing moves for an existing contract. **Stage 2**: the decision with who and when; `contract.notice_due` - nothing recorded with nobody listening, one decision task 30 days before (due on the deadline, linked to the contract), no duplicates, never after notice sent, catch-up fires once, a moved deadline fires again; Watchtower's undecided count. **Stage 3**: roll-forward on the day after the end date, the ended term kept with its own deadline, terminated + sent does not roll, a by-hand date moves on, a long-off job catches up, a second run rolls nothing. See [Notice deadlines - Developer Guide](Contracts-Notice-Developer-Guide).

### Run it

```
php tests/contract-notice.php
FREEITSM_TEST_DATABASE=freeitsm_prtest php tests/contract-notice.php
```

---

## `tests/contracts-data-protection.php`

### What it tests

Data protection on suppliers and contracts (#569): the supplier's DPA and TOMs showing on its contracts, the per-contract override, transfers, validation refusing bad input before anything is written, the TOMs review reminder, and - the important one - that `contractDpEffective()` (PHP) and `contractDpOpenSql()` (the list filter) pick exactly the same open contracts. See [Contracts data protection - developer guide](Contracts-Data-Protection-Developer-Guide).

### Run it

```
php tests/contracts-data-protection.php
```

### If it fails

A PHP/SQL disagreement means one copy of the open rules changed without the other. A validation check going red means bad input is now accepted.

## `tests/contract-assets.php`

### What it tests

Assets covered by a contract — every query in `includes/contract_assets.php`
against the real database.

🔑 **It checks the guards from the attacker's side as well as the happy path.**
A scoped list is not a gate: a list that only *shows* you your own records says
nothing about what happens when someone asks directly for a record that is not
theirs. So the gate is tested separately, with a `refuses()` helper that asserts
a call throws.

### Run it

```
php tests/contract-assets.php
```

### If it fails

A `refuses()` assertion going red means a guard has stopped refusing — someone
can attach or read an asset across a boundary. A happy-path failure with the
guards still green usually means a query changed shape; read the label for which.
---

## `tests/asset-reconciliation.php`

**3.1.0, from Sandy's PR #164.** How an incoming device is matched to an existing asset — serial before hostname — and the Intune link rules. 24 checks inside **one transaction that is always rolled back**: possible here because `createDiscoveredAsset()` and the tag service join a transaction the caller already holds. Covers placeholder serials, a renamed machine found by serial, the ambiguity guard, the **laptop refresh** (a new serial under an old name is a new asset), rename collisions, company isolation, and Intune (a moved asset keeps its link; an unlinked device links by serial with no stub). See [Asset reconciliation — Developer Guide](Asset-Reconciliation-Developer-Guide).

```
php tests/asset-reconciliation.php
```

## `tests/asset-tag-numbering.php`

**3.1.0.** `AssetTagsService`: formats, the counter, the one lock, forward-only, scope, and a failed create giving its number back. 29 checks. Settings come from `AssetTagsService::withSettings()`, never the live rows; the writes are in one rolled-back transaction. See [Asset tag numbering — Developer Guide](Asset-Tag-Numbering-Developer-Guide).

```
php tests/asset-tag-numbering.php
```

## `tests/asset-labels.php`

**3.1.0.** Label fields and their translated names, the asset tag always printed first, QR error correction for a logo, the sheet sizes, and the label URL built on `publicBaseUrl()`. 20 checks, **read-only**: it changes no setting, because a test that rewrote the install's public address would leave every emailed link broken if it crashed half-way.

```
php tests/asset-labels.php
```

## `tests/hypervisor-sync.php`

**3.1.0, from Andrew's PR #167.** The Proxmox VE and VMware Cloud Director syncs, run for real against a **stand-in of each API** answering through `HypervisorHttp::$testTransport`, so no server is needed. 48 checks in **one transaction that is always rolled back**, most of them about what gets **deleted**: a Proxmox node whose `qemu` list failed keeps its VMs, an offline node keeps its VMs, the safety guard, Director read past its own page cap, a failed page removes nothing, edge gateways only after every page. Also https only, the secret stored encrypted and never returned, both Proxmox logins, IPs only from the VM's own NICs, Director's logout, and an unreachable server named as such. With the PR's original deletion rules put back, 7 checks fail. See [Proxmox and Cloud Director — Developer Guide](Proxmox-and-Cloud-Director-Developer-Guide#the-test).

```
php tests/hypervisor-sync.php
```

---

## `tests/vm-assets.php`

**#607.** Virtual machines as assets (`VmAssetsService`, `api/assets/vm_assets.php`), 38 checks on a throwaway ZZ Proxmox connection with ZZ VMs; no hypervisor is called. It covers:

- the preview's outcomes (create, link to an asset of the same name, a name over 50 characters, two VMs of one name, an unknown VM) and that it writes nothing;
- what a created asset is given, the links, the History lines;
- that running it again changes nothing;
- the Servers rows naming their asset;
- a VM that goes: the asset view and the gone list;
- Retire refusing a status that is not ticked Retired, then retiring with the reason;
- Unlink, and linking again;
- the after-sync setting off and on, and its sentence for the sync message;
- merging two assets keeping one VM link;
- the endpoint over HTTP with a forged session and CSRF token;
- a removed connection being "source missing", never gone.

Everything is removed in `finally`. Set `FREEITSM_TEST_URL` and `FREEITSM_SESS_DIR` for the HTTP part. See [VM assets - Developer Guide](VM-Assets-Developer-Guide#tests).

```
php tests/vm-assets.php
```

---

## `tests/leases.php`

**3.5.0.** Assets → Leases (`includes/leases.php`), 47 checks in one transaction that is always rolled back. It covers:

- a lease starts with one schedule;
- dates and costs are validated;
- the asset's lease dates follow the schedule, and a schedule change moves every active asset except one with its own dates;
- typing a date on the asset becomes its own date, and typing the schedule's date back clears it;
- outcomes (a closed one stamps today and leaves the dates alone);
- one active lease per asset;
- Due back windows (overdue always included);
- the calendar "Lease notice" entries, on and off;
- history on the asset;
- every company rule, as an analyst who can reach one company: another company's lease, schedule and asset rows are *not found*, and its contract and cost centre are refused;
- delete, after which the assets keep their dates.

See [Leases — Developer Guide](Leases-Developer-Guide).

```
php tests/leases.php
```

---

## `tests/contract-description-lines.php`

A contract's description keeps its line breaks on the contract page ([#611](Issue-611-Contract-Description-Line-Breaks)). Opens the real `contracts/view.php` in headless Chrome (a forged administrator session, removed after) for a ZZ611 contract with a seven-line description, and checks the lines drawn and `white-space: pre-wrap`. 3 of its checks fail on the code before the fix.

```
FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_TEST_URL=http://localhost/freeitsm-prtest FREEITSM_SESS_DIR=C:/wamp64/tmp php tests/contract-description-lines.php
```

## `tests/contract-customer-party.php`

**3.5.0.** Contracts belong to a company (`includes/contract_party.php`, `ContractsService`): ownership decides visibility, the list follows the switcher, numbers are unique per company, and links (assets, projects, domains, Warbot) stay within one company. This applies to all-access actors too. 58 checks, rolled back. See [Customer contracts — Developer Guide](Customer-Contracts-Developer-Guide).

```
php tests/contract-customer-party.php
```

---

## `tests/rfp-companies.php`

**3.5.0.** RFPs belong to a company (`includes/rfp_scope.php`): `rfpGate()` on every RFP Builder endpoint, `rfpCanView()` on the five streaming ones, the list follows the switcher, and a contract stays in the same company. It **fails if an endpoint is added without the gate**. 25 checks, rolled back.

```
php tests/rfp-companies.php
```

---

## `tests/asset-label-designs.php`

**4.8.0, [#229](https://github.com/edmozley/freeitsm/issues/229).** Label designs, sizes, fonts and the label designer's saves. 45 checks.

- **Part 1 (no database):** every A4 sheet fits its page at Avery's positions; a size out of range is refused; every ready-made layout keeps every item inside the label on every size, with and without a logo; a font is recognised by its first bytes (a PNG renamed `.ttf`, a WOFF named `.woff2` and a `.ttc` collection are refused).
- **Part 1b (no database):** what the designer may save - `assetLabelSanitiseItems()` drops unknown item types and properties, holds every number to a range, falls back on any choice outside its list, keeps only offered fields, makes every picture the settings logo, replaces odd or repeated ids, keeps at most 100 items; a designed label prints its own items while a template design still follows the settings.
- **Part 2 (`FREEITSM_TEST_DATABASE`):** on test company `987654`, which no install uses - Standard is made once and is the default, one default per company, a stale version saves nothing, an unknown layout is refused, another company's font falls back to Noto Sans. Its rows are deleted at the end.

```
php tests/asset-label-designs.php
FREEITSM_TEST_DATABASE=<throwaway db> php tests/asset-label-designs.php
```

The drawing and the PDF are checked in a browser - see [QR asset labels - Developer Guide §6b-6c](Asset-QR-Labels-Developer-Guide).

---

## `tests/intune-primary-user.php`

**4.8.0, [PR #236](https://github.com/edmozley/freeitsm/pull/236) by vsc55.** `intuneAssignPrimaryUsers()` gives an unheld asset to its Intune device's primary user, matched by Entra object id. 10 checks pinning every way it could pick the wrong person or overwrite a person's decision: an existing holder kept, a leaver skipped, two devices naming two people skipped, an object id nobody imported skipped, another company's person skipped - and the assignment itself, stored with a `NULL` actor (it **fails without #2690**, the fix for actor id 0).

Runs in a transaction that is **always rolled back**, with `asset.assigned` workflows paused for the run and switched back on in `finally` - they dispatch on their own connection, outside the transaction. The function reads every Intune device on the install, so real unheld assets are assigned too, inside the same transaction, and rolled back with it.

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/intune-primary-user.php
```

See [Asset reconciliation - Developer Guide §6b](Asset-Reconciliation-Developer-Guide#6b-%EF%B8%8F-holders-from-intune--intuneassignprimaryusers).

---

## Network Mapper suites

Added with GH #433 (5.11.0). Each goes through `NetworkMapperService` the way the editor's save does, makes only ZZ rows and removes them in `finally`, and pairs every refusal with a positive control. How the features work: [Shapes, pages and layers](Network-Mapper-Shapes-and-Layers-Developer-Guide) · [Icon libraries and images](Network-Mapper-Icon-Libraries-Developer-Guide) · [Knowledge links and export](Network-Mapper-Knowledge-and-Export-Developer-Guide).

## `tests/network-mapper-node-style.php`

A node's own colour and box size (`colour_override`, `w`, `h` on `network_diagram_nodes`), saved through `NetworkMapperService::saveDiagram`. A colour must be `#rrggbb` (an `rgba()` is refused, `#0d9488` passes), a width under 20 or a height over 2000 is refused while 20 and 2000 pass, an empty colour means none, and `createVersion` carries both across. 11 checks.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=<that install's URL> php tests/network-mapper-node-style.php
```

## `tests/network-mapper-shapes.php`

Freestanding shapes (`network_diagram_shapes`) and the style JSON. `sanitiseStyle` keeps only known keys with sane values (colour lower-cased, width rounded, unknown keys and bad values dropped, nothing usable = NULL); shapes save in z order with text, rotation and layer; a `shape_type` with capitals or spaces is refused and the refused save changes nothing. The key rule: a save that does not send `shapes` (metadata only, or nodes and connectors only) **leaves them alone**, while an empty list clears them. `createVersion` copies shapes and node styles, `deleteDiagram` removes them. 21 checks.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=<that install's URL> php tests/network-mapper-shapes.php
```

## `tests/network-mapper-pages.php`

Pages and layers (`network_diagram_pages`, `network_diagram_layers`) and the `page_key` / `layer_key` / `group_key` every node and shape carries. A repeated page key is dropped, a long name cut to 100, a layer of a missing page dropped, a malformed group key saves as no group; a diagram with **no pages at all** is refused (single page = positive control). A metadata-only save keeps them; a new version copies pages, layers, groups and every item's placement; deleting a version removes them. 14 checks.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=<that install's URL> php tests/network-mapper-pages.php
```

## `tests/network-mapper-connectors.php`

Connectors between anything: an end is a node (`from_node_id` / `to_node_id`) or a shape (`from_shape_uid` / `to_shape_uid`). Node-node, shape-shape and shape-node all save; dotted is a line style; the connector style JSON is cleaned; a CMDB relationship is never kept on a shape end; DB Verify's own orphan sweep (read from `api/system/db_verify.php` and run as a SELECT) would not delete a shape-end connector; a shape connected to itself, an end with nothing usable and an unknown line style are refused (good list = positive control). A new version copies both kinds - the shape one by uid - and the node connector points at the **new** version's node. 14 checks.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=<that install's URL> php tests/network-mapper-connectors.php
```

## `tests/network-mapper-icon-libraries.php`

Icon libraries and My images without touching icons.diagrams.net. The SVG cleaner (script, `foreignObject`, every `on*` handler, `javascript:` and outside addresses go; a local `#ref` stays; an entity / DOCTYPE trick and non-SVG are refused); image types checked by their bytes; a retried import batch cannot duplicate an icon; an `icon` shape keeps only a real icon id and survives a new version; removing a library keeps the shapes with no picture. Then My images: a PNG goes in with its size, any SVG (even a clean one), HTML named `.png`, a fake PNG header and anything over 4 MB are refused while a 1 MB picture goes in; `deleteUpload` will not touch an icon from an imported set; only the uploader or an admin can remove a picture, and My images can't be removed as a set. 31 checks; the ZZ library is built by hand and removed in `finally`.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=<that install's URL> php tests/network-mapper-icon-libraries.php
```

## `tests/network-mapper-articles.php`

Knowledge links, from the side of an **ordinary analyst** (both modules, no `KNOWLEDGE_MANAGE` - an admin would see everything and prove nothing). Positive control first: they read the open article; the restricted one comes back with **no title**; the picker offers only the open one; a draft and an archived article are readable with their state (not "no access") while a restricted draft stays hidden, and the picker offers drafts but not archived articles; they can add only the open one; a save keeps a link to a readable article and drops one **typed in** for a restricted article, but keeps a restricted link a colleague already made; a node keeps its article; a new version copies the related list and every item's link, and the article lists back only the current version. 21 checks.

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=<that install's URL> php tests/network-mapper-articles.php
```

## `tests/files-save-export.php`

Save to Files for an export a page made in the browser (`FilesSave::saveExport`), used by the Network Mapper's PNG / PDF and open to any page. Makes a top-level ZZ folder with a FULL grant for the admin. A real PNG, a PDF and a CSV save (positive controls); the same name again asks first, exactly as an upload does; HTML renamed `.png`, a PDF renamed `.png`, a non-export extension (`.html`, `.svg`, `.exe`) whatever it holds, a binary renamed `.csv` (checked through the whole file, not its first 4 KB), any zip renamed `.xlsx` that is not a workbook (a real workbook is the positive control) and a missing folder are all refused. Removes the folder, its files and their stored bytes in `finally`. 14 checks. See [Knowledge links and export - Developer Guide](Network-Mapper-Knowledge-and-Export-Developer-Guide).

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=<that install's URL> php tests/files-save-export.php
```

## `tests/api-network-mapper-drawing.php`

The REST API and the drawing features, over real HTTP with a temporary key (`network_diagrams` read / create / update). A ZZ diagram holds a styled node on a second page and layer in a group, two shapes, a dotted shape-to-shape connector with its own look, and a locked layer. GET must return all of it (the shape connector used to be hidden by an inner join); then the test **reads the diagram and writes it back** through a full-replace PATCH, the way an agent would, and checks nothing was lost - the bug it was written for. Then the single-node PATCH (new fields set, unsent fields left alone, a bad colour and a width under 20 are 422s, `null` clears) and the connector endpoints (a shape-to-node connector with its style cleaned, an unknown shape uid is a 422, no CMDB relationship on a shape end, label and style can change). 16 checks; against the pre-5.11.0 resource 12 of them fail. See [Shapes, pages and layers - Developer Guide, part 2](Network-Mapper-Shapes-and-Layers-Developer-Guide-2#the-rest-api).

```
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=<that install's URL> php tests/api-network-mapper-drawing.php
```

## `tests/intune-last-seen.php`

An asset's Last seen follows its Intune device's last check-in ([#436](Issue-436-Intune-Last-Seen-Not-Updating)). `intuneRefreshLastSeen()`: a stale Last seen moves up to the check-in (positive control - the reported bug), an empty one is filled, a **newer agent report is never pulled back**, two devices give the later check-in, a check-in in the future is ignored, a device with no check-in or no asset changes nothing, a second run changes nothing more - and the same through the sync's real `intuneLinkDevicesToAssets()` (skipped, with a note, on a database holding unlinked Intune devices it would link). 11 checks, all inside a transaction that is rolled back.

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/intune-last-seen.php
```

## `tests/software-licence-term.php`

Software licences: **Counted by** (`licence_type`) and **Term** (`licence_term`), 5.11.0 ([Software](Software#counted-by-and-term-5110)). 32 checks on a scratch `zz_lterm_*` database it drops at the end, pass or fail:

1. **`SoftwareService`** - per device + perpetual saved; perpetual clears the renewal date and notice period; perpetual with maintenance keeps them; an unknown term and "neither" refused; a term alone is enough; an update that does not send the term keeps it, `null` clears it.
2. **The old types, sent** - `"Subscription"` becomes the term; `"Perpetual"` with a date becomes perpetual with maintenance, without one perpetual; a term sent as well wins.
3. **`migrateLegacyTerms()`** - stored Subscription / Perpetual rows moved (with odd case and spaces), other types (`Per User`, `Volume (MAK)`) untouched, a second run moves nothing.
4. **The endpoints** - `api/software/get_licences.php`, REST get / create / PATCH (to perpetual clears the date, a bad term refused) and the app's licence list.
5. **Report Packs** - `rpSoftwareLicenceTypeText()`: "Per device · Perpetual", unknown types as they are, a term alone.
6. **Before Database Verification** - the column dropped: saving, the list and REST still work, the migration does nothing.

```
php tests/software-licence-term.php
```

## `tests/intune-device-filter.php`

The Intune import filter ([#512](https://github.com/edmozley/freeitsm/issues/512)): only devices of the ticked owners become assets. Runs a sync the way `intuneRunSync()` does - `intuneDeviceAllowed()` + `intuneUpsertDevice()`, then `intuneSettleExcluded()` and `intuneLinkDevicesToAssets()` - over made-up Graph rows, without calling Microsoft. 31 checks: the setting (`''` and all three mean every device; none ticked refused, never "import nothing"; unknown values dropped); an owner Microsoft adds later counts as unknown; with Company-owned only a new personal device is never written, one imported before is kept, not refreshed, stamped and listed; a second sync keeps the first date; a stamped device with no asset never gets one; an asset with another imported device is not listed; ticking Personal again brings the device back and clears the stamp. All inside a transaction that is rolled back.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/intune-device-filter.php
```

See [Asset reconciliation - Developer Guide §6e](Asset-Reconciliation-Developer-Guide#6e-%EF%B8%8F-only-some-devices---the-intune-import-filter-gh-512).

## `tests/cmdb-history.php`

Each CI's change history ([#508](https://github.com/edmozley/freeitsm/issues/508)). Through the real `CmdbService` over a ZZ508 class and three CIs, removed at the end. 15 checks: created, rename, a property change with label and old/new, an unchanged save writes nothing, the four sources (app, api, discovery, assistant), a relationship stored once and read from both ends with each verb, removing it, a hidden CI not named, a delete row with the class and descendant count and the deleted CI's history still readable, and the REST route.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/cmdb-history.php
```

## `tests/cmdb-retire.php`

Retiring a CI ([#510](https://github.com/edmozley/freeitsm/issues/510)). Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. Through the real `CmdbService`, `cmdbBlastRadius()` and the list / picker / class endpoints as a signed-in analyst, over ZZ510 CIs removed at the end. 13 checks: retiring keeps the CI and its relationships, retires the CI beneath it, writes a history row each; the blast radius stops before it; the list (unless Show retired), the picker and the class count leave it out; the REST serialiser; restoring undoes it all.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/cmdb-retire.php
```

---

## `tests/software-licence-contract.php`

A licence linked to the contract it is bought under ([#577](https://github.com/edmozley/freeitsm/issues/577)): it saves with a contract and keeps it when a save leaves the field out; an unknown contract is refused; the list endpoint, over HTTP as the analyst, gives the contract's label, offers it in the picker and lists the licence under `?contract_id`; deleting the contract and an empty value both clear the link. 9 checks; its ZZ application, contract and licence are removed. See [Cloud applications and renewals - Developer Guide §8](Cloud-Applications-and-Renewals-Developer-Guide#8--a-licence-under-a-contract-577).

```
FREEITSM_TEST_DATABASE=<db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/software-licence-contract.php
```

---

## `tests/cmdb-redundant-supply.php`

Redundant supplies and combined failures ([#523](https://github.com/edmozley/freeitsm/issues/523)) - the requester's own table and acceptance cases on CIs drawn by hand: one UPS gives SERVER-A *redundancy reduced* and SERVER-B *affected*; both UPSs together give SERVER-A *affected* (the union of single failures cannot); the outage travels on to the VM; two PDUs on one UPS are not independent; other dependencies stay mandatory; *treat as unknown* keeps it visible; `supply_switching` is listed; nothing marked = as before; the single-CI call is unchanged. 18 checks, ZZRS rows removed. See [CMDB impact analysis §10c](CMDB-Impact-Analysis-Developer-Guide#10c--redundant-supply-and-several-failed-cis-after-680-523).

```
php tests/cmdb-redundant-supply.php
```

---

## `tests/cmdb-impact-scenario.php`

"If these failed" over HTTP ([#523](https://github.com/edmozley/freeitsm/issues/523)): the CI page's endpoint with `also=` (SERVER-A affected, the other CI named, an unreadable or non-existent id refused), `GET /cmdb/impact?objects=` (and 422 without), and a change linked to both UPSs showing SERVER-A affected. 10 checks; its CIs, type, change and key are removed.

```
FREEITSM_TEST_DATABASE=<db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/cmdb-impact-scenario.php
```
