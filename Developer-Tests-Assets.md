# 🧪 Developer Tests — Assets & CMDB

Part of [Developer Tests](Developer-Tests). Seven suites covering the asset
estate: importing it, extending it with custom fields, what the inventory agent
reports, and the CMDB's typed properties.

**All seven touch the database.** Each creates only rows with its own prefix and
sweeps them before *and* after, including on failure. Several of these services
open their own transactions, so wrapping the test in one is impossible — the
prefix-and-sweep pattern is what replaces it.

| Test | Prefix it uses | Needs |
|---|---|---|
| [`asset-import.php`](#testsasset-importphp) | `zzimp` | Database |
| [`asset-custom-fields.php`](#testsasset-custom-fieldsphp) | `zz_af_` | Database |
| [`asset-physical-disks.php`](#testsasset-physical-disksphp) | `ZZPD` | Database + local HTTP |
| [`asset-disk-hiding.php`](#testsasset-disk-hidingphp) | `ZZDH` | Database + local HTTP |
| [`asset-last-seen-repair.php`](#testsasset-last-seen-repairphp) | `ZZLS` | Database |
| [`cmdb-typed-fields.php`](#testscmdb-typed-fieldsphp) | `zz_parity` | Database |
| [`contract-assets.php`](#testscontract-assetsphp) | `ZZCA` | Database |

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
