# 🛠️ Database Verification — Developer Guide

How the **System → Database Verification** page is built and how to keep it healthy: the two data flows behind it, how a table is filed under a module, and what to do when a foreign key or index is missing. This is the *maintenance* companion to [Database Integrity](Database-Integrity), which owns the deeper truth about foreign keys, delete rules and orphans — read that first if you're changing the schema itself.

- **Admins:** you don't need this page — just *run **System → Database Verification** after every update*. It's non-destructive.
- **Developers/contributors:** this is how the page works and the [checklist at the bottom](#-developer-checklist) for changing it.

---

## 🗺️ What the page shows

The results are a **card grid**, one card per table (~200 of them):

- A **module colour swatch** + label (Tickets, Assets, System, …) — which area of the app the table belongs to.
- A **status dot** — green *ok*, amber *created*, blue *updated*, red *error* — the outcome of this verification run.
- A **FIX** flag on any table whose orphaned rows are blocking a foreign key (see [Database Integrity → the MySQL gotcha](Database-Integrity#-the-mysql-gotcha-fks-wont-attach-while-orphans-exist)).
- A **search box** (filter by table name) and a **module dropdown** (narrow to one area, with counts).
- **Clicking a summary card** (OK / Created / Updated / Errors) filters the grid to just that status — click **Errors** to jump straight to the tables that need attention, click again to clear. All three filters (search, module, status) compose.

**Click a card** to open that table's *live* structure — columns, indexes and foreign keys as they exist in the database right now. Columns show their types, PK/UNIQUE badges, nullability and defaults; foreign keys show their on-delete rules.

---

## 🔀 Two data flows (keep them separate in your head)

The page is deliberately split into a **mutating** half and a **read-only** half. They never share code, which is what makes the pretty detail view safe to touch.

| Flow | Endpoint | Mutates? | Job |
|------|----------|----------|-----|
| **Verify** | `api/system/db_verify.php` | **Yes** — `CREATE TABLE` / `ADD COLUMN` / `ADD CONSTRAINT` | Bring a grown install's schema up to date. This is the [Database Integrity](Database-Integrity) machinery — `$schema`, `$uniqueIndexes`, the FK groups. |
| **Describe** | `api/system/db_describe.php` | **No** — pure `information_schema` reads | Report one table's current structure for the detail modal. |

> [!IMPORTANT]
> **The detail view reports what the database *holds*, not what it *should* hold.** `db_describe.php` reads `information_schema` and never compares against an expected schema. So a card can be green and its detail can show a table that is *missing* a foreign key — because "green" means "verification ran without error", and on a grown install a constraint is only present if it was explicitly backfilled. Answering "is anything *missing*?" is the Verify flow's job (it re-adds), not the Describe flow's.

### The one gotcha in `db_describe.php`

`information_schema` column names come back **UPPERCASE on some MySQL builds and lowercase on others**. Every `SELECT` in the endpoint therefore aliases each column to an explicit lowercase name (`SELECT column_name AS column_name …`) so the PHP that reads `$row['column_name']` is casing-independent. If you add a query here, alias its columns the same way — otherwise it works on your box and emits `Undefined array key` warnings (served as broken JSON) on someone else's.

---

## 🧩 How a table is filed under a module

The table→module mapping lives in **`includes/db_verify_modules.php`** and is **derived, not hand-maintained**. `dbVerifyModuleForTable('ticket_notes')` returns `'tickets'` by:

1. Checking `$DB_VERIFY_TABLE_OVERRIDES` — a short exact-name map for tables whose name doesn't carry their module (`users → tickets`, `servers → assets`).
2. Otherwise walking `$DB_VERIFY_MODULE_PREFIXES` **in order** and returning the first prefix that matches the start of the name (`ticket` → tickets, `sla_` → tickets, `cmdb_` → cmdb, …).
3. Falling back to **`'other'`** if nothing matches.

Colours and labels come from `dbVerifyModuleMeta()`, which reuses the app's own `getModuleColors()` ([`includes/module-colors.php`](Architecture)) so the cards match the waffle menu. Groups with no colour of their own (`rfp`, `other`) get a neutral slate.

### Adding a new table

Usually **nothing to do here** — if the table name starts with an existing module prefix (`ticket_*`, `knowledge_*`, `asset_*`), it files itself. Only touch this file if:

- the name doesn't match any prefix → it lands in **Other** (harmless, but add a prefix rule or an override to file it), or
- the name matches the *wrong* prefix → add an exact-name entry to `$DB_VERIFY_TABLE_OVERRIDES`.

> [!NOTE]
> This file holds **no schema truth**. A wrong guess only mis-colours a card or drops it into "Other" — it can never affect verification, break a migration, or lose data. That's why deriving-with-a-fallback is safe where a hand-maintained 200-row list would just drift.

### A table used by more than one module

Some tables genuinely serve several modules — `teams` is consumed by Tickets, Tasks, Contracts and the Workflow engine; `system_settings` backs almost everything. **Pick one primary owner** — the module that owns the table's *lifecycle* (where its rows are created and managed), not everywhere it's read. `teams` is filed under **System** because that's where teams are administered, even though four modules read it.

The grid is a **filing-and-filter aid, not a semantic contract**. One table = one card = one swatch; there's no notion of a table belonging to two modules, and that's deliberate — a card that appeared under two filters would double-count and confuse the totals. If the "right" owner is genuinely ambiguous, that ambiguity has no consequence: put it wherever a developer would look for it first (an override makes the choice explicit and self-documenting).

---

## 🔧 What if an index is missing?

**Database Verification restores it.** As of the index-backfill pass, `db_verify` carries the **complete** list of every named secondary index in `freeitsm.sql` (`includes/db_verify_indexes.php`) and, on each run, adds any that a grown install is missing — idempotently (present → skip, missing → add). So an index that was accidentally dropped, or that never existed on an old install, comes back on the next verify.

This closed a real gap. Historically `db_verify` only backfilled the *handful* of indexes it was explicitly told about, so a grown install could be missing foundational **unique keys** — `uq_users_email`, `uq_tickets_number` and others were found absent on a live install, which silently permits duplicate data (two users with one email). The backfill pass restores all of them.

### The one case it *won't* force: a unique key blocked by duplicate data

If a **UNIQUE** key can't be added because the table already contains duplicate rows, the backfill **reports it and moves on** — it never deletes data to force the constraint. Unlike orphaned FK child rows (which have a one-click Fix, because a parentless row is provably junk), a duplicate is a judgement call: *which* row do you keep? So the card turns red with *"Could not add unique index … — duplicate rows exist; resolve them, then re-run"*, and you clean the duplicates by hand (or with a considered query) before re-running. This is exactly what happens on a real install whose `software_inventory_detail` accumulated duplicate `(host_id, app_id)` rows before the unique existed.

### Adding a *new* index

Still the two-source discipline — the backfill list is generated *from* `freeitsm.sql`, not a substitute for it:

1. **`database/freeitsm.sql`** — add the index to the `CREATE TABLE` (a foreign key also needs its explicit delete rule — see the [conventions](Database-Integrity#-delete-rule-conventions-what-each-rule-means-here)).
2. **Regenerate the backfill list**: `php scripts/gen_db_verify_indexes.php` rewrites `includes/db_verify_indexes.php` from `freeitsm.sql`. Review the diff; commit both files together.

Foreign keys are **not** in this list — they're integrity constraints with delete rules, handled by `db_verify`'s FK groups (see below and [Database Integrity](Database-Integrity)). The index backfill covers `KEY` / `INDEX`, `UNIQUE KEY` and `FULLTEXT KEY` / `FULLTEXT INDEX`.

#### The third element is a *type*, not a boolean

Each generated row is `[table, name, type, columns]`, where `type` is `'key'`, `'unique'` or `'fulltext'`. It was a boolean (`isUnique`) until 2026-08; full-text search needed a third kind and a two-valued flag had nowhere to put it.

⚠️ **If you write code that reads this list, use `dbVerifyIndexTypeOf()` rather than testing the element directly.** It normalises both shapes, and the reason matters: the old idiom was `$isUnique ? 'UNIQUE KEY' : 'KEY'`, and **the string `'key'` is truthy** — so that ternary would now build a UNIQUE index over columns full of duplicates. A wrong index kind is a worse failure than a missing one, because a `FULLTEXT` index silently downgraded to an ordinary `KEY` still makes the *count* look correct while every full-text search on an upgraded install quietly returns nothing.

Two practical notes on full-text specifically:

- InnoDB full-text indexes only accept `CHAR`, `VARCHAR` and `TEXT` columns — `db_verify` says so in the error rather than passing MySQL's message through raw.
- The **first** full-text index on an InnoDB table rebuilds that table. In practice this costs nothing, because `db_verify` creates a missing table from `$schema` and indexes it while it is still empty; the slow path only exists if a full-text index is dropped from a table that already holds rows.

`tests/db-verify-indexes/run.php` pins all of this, including a control proving the drift guard can actually go red.

### Step 2 is enforced by CI — and only CI

The whole point of a generated mirror is that it can go stale: add an index to `freeitsm.sql`, forget to regenerate, and grown installs silently miss it — the exact drift the backfill exists to end.

There are two guards, and it matters which one is load-bearing.

**`.github/workflows/schema-drift.yml` is the one that works.** It runs on every push and pull request:

1. `php scripts/gen_db_verify_indexes.php --check` — the mirror matches the schema, naming any index that does not.
2. **Regenerating is a no-op.** This is what catches a *hand-edit* of the generated file, which step 1 can miss: a comment added to it changes nothing the parser sees.
3. `freeitsm.sql` and `db_verify_schema.php` agree about columns.
4. `tests/db-verify-indexes/run.php`.

**`dbVerifyIndexListSelfCheck()` is the backstop, and it runs in somebody else's installation.** ([`includes/db_verify_index_parse.php`](https://github.com/edmozley/freeitsm/blob/main/includes/db_verify_index_parse.php).) Database Verification re-parses `freeitsm.sql` on every run and compares it to the committed list. Since #1705 the row it produces is a **warning** addressed to the administrator reading it — *your database is fine, this is a fault in the release, please report it* — not a red error telling them to run a script they do not have.

Crucially, the **same parser** produces the list and audits it (both call `dbVerifyParseIndexesFromSql()`), so the generator and the checker can't disagree about what an index *is*. Whitespace is stripped from **both** sides of the comparison: a mirror generated before that normalisation carried `(a, b)` where a fresh parse yields `(a,b)`, and a user was shown that as drift.

> [!CAUTION]
> **This page used to say the check "only ever fires for a developer mid-change, because both files ship from one commit". That was wrong, and it shipped three times** — [#113](https://github.com/edmozley/freeitsm/issues/113), then 1.6, then 1.9 ([#121](Issue-121-Index-List-Out-Of-Date-After-Upgrading)). Two files shipping from one commit says nothing about whether they **agreed** in that commit.
>
> The fix after the first report was the `--check` mode, which is the right tool and caught **none** of the three, because nothing was obliged to run it: a checkbox on an internal list, and a CI workflow that only fires on a version tag. 🔑 **A guard a human has to remember is not a guard.** If you add a third generated mirror of the schema, give it a self-check *and a CI step*; the self-check alone only tells the user.

> [!WARNING]
> **Never hand-edit `includes/db_verify_indexes.php`** — that is what caused [#121](Issue-121-Index-List-Out-Of-Date-After-Upgrading). If the generator appears to be *dropping* an index you want, it is because the index is **not in `freeitsm.sql`**. Add it there. Do not keep it in the mirror, and do not simply regenerate either: regenerating deletes it, and if the code needs that index you have then quietly cost every grown install one. Work out which of the two files is wrong — that is the whole job, and it is not a one-liner.

> [!WARNING]
> `db_verify`'s `$schema` **never creates a foreign key**, not even for a brand-new table — only the FK groups do. Add a table's columns to `$schema` but forget its FK group and you ship a grown install with no referential integrity. This is the single most common schema-maintenance miss; the [Database Integrity checklist](Database-Integrity#-developer-checklist-adding-or-changing-tables) exists to catch it. (Indexes are now covered automatically by the generated list; FKs still need the manual group.)

## 🧬 The column drift guard

Indexes were the *easy* half. Columns are guarded too, and the two guards work differently for a reason worth understanding.

### Why columns are the harder case

| | Indexes | Columns |
|---|---|---|
| Sources | `freeitsm.sql` → **generated** mirror | `freeitsm.sql` **and** `db_verify_schema.php`, both hand-written |
| Drift means | "you forgot to regenerate" | the two authors disagreed |
| Directions | one | **two, each breaking a different install** |

Because both column files are maintained by hand, they can disagree either way — and the consequences are not symmetrical:

| Drift | Who breaks | Who's fine |
|---|---|---|
| 🔴 In `db_verify_schema.php` but **not** `freeitsm.sql` | a **NEW** install — missing the column until someone runs Verification | every existing install |
| 🟠 In `freeitsm.sql` but **not** `db_verify_schema.php` | an **EXISTING** install — never gains the column on upgrade | every fresh install |

### The bug that prompted it

When Asset Management went multi-company, `asset_locations.tenant_id` was added to Verification but **not** to `freeitsm.sql`, while `get_asset_locations.php` already filtered on it. Every existing install was fine. A **fresh** install fell over on the Locations tree and the asset location picker.

> 🔑 **Why it survived review — the part worth internalising.** While developing you only ever exercise the **upgrade** path. You run Database Verification, it goes green, everything works. The fresh-install path is invisible to you until a stranger downloads the project — and then it's the *only* path they take. A schema change can be fully "tested" and still be broken for every new user. Discipline can't close that; a check that runs every time can.

### How it works

`dbVerifyColumnSelfCheck()` ([`includes/db_verify_column_parse.php`](https://github.com/edmozley/freeitsm/blob/main/includes/db_verify_column_parse.php)) parses every `CREATE TABLE` block out of `freeitsm.sql` and compares it against `includes/db_verify_schema.php`, reporting worst-first with the *consequence* spelled out, not just the column name:

```
🔴 In Database Verification but MISSING from freeitsm.sql —
   a NEW install will not have: asset_locations.tenant_id
```

**`$schema` now lives in its own file.** It moved out of `db_verify.php` (2,503 lines of it) into `includes/db_verify_schema.php` as a returnable array, precisely so the guard can `require` it — the same reasoning as the generated index list. Regex-parsing PHP source was the alternative and is worse.

### ⚠️ The comparison is deliberately forgiving

It compares **base type + length + nullability** only. `DEFAULT`, `AUTO_INCREMENT`, `COMMENT`, `COLLATE`, whitespace and case are **ignored on purpose**, because those differ harmlessly between the two files today.

> 🔑 A guard that cries wolf gets switched off in someone's head long before it gets switched off in code. **Alarm fatigue is how a check like this dies.** There's an explicit noise-resistance test asserting that changing a `DEFAULT` produces *no* report — treat that test as load-bearing.

### Still worth doing by hand

The guard proves the two *files* agree. It can't prove either one is *right*. So when you change the schema, still **import `freeitsm.sql` into a throwaway database and run the feature against it** — the only way to see what a new user sees:

```php
putenv('MYSQL_PWD=' . DB_PASSWORD);   // keeps the password out of the command line
shell_exec("\"$mysql\" -u " . DB_USERNAME . " scratch_db < database/freeitsm.sql");
```

You can also run the whole of Database Verification headlessly against a scratch database — set `$_SESSION['setup_access'] = true` (the fresh-install path, no analyst required), point `DB_NAME` at the scratch schema, and `require` `db_verify.php`. That exercises table creation from `$schema` end to end. **Do this rather than trusting `php -l`:** a lint pass proves nothing here, since a PHP fatal in this endpoint is served as **HTTP 200** with a broken body.

### What's still unguarded

**Foreign keys.** They're built from the explicit FK groups in `db_verify.php`, and nothing compares those against `freeitsm.sql`. That's the natural next self-check — and per the warning below, a forgotten FK group is the single most common schema-maintenance miss.

---

## 🚫 Why we don't check against an exported "golden" database

A tempting idea: dump a known-good install's structure to JSON and have Database Verification diff every install against it. **We deliberately don't**, for three reasons:

1. **A live install is a *grown* schema, not a clean reference.** `db_verify` only ever *adds* columns — it never *modifies* them (see [db_verify only ever ADDs](Database-Integrity)). So any real database is the accumulation of every historical state, carrying drift a fresh `freeitsm.sql` import wouldn't have. Freezing it as "correct" would bless that drift as the standard.
2. **It creates a third source of truth.** There are already two — `freeitsm.sql` and `db_verify` — and keeping them in step is the standing discipline. A golden JSON makes three, tripling the drift surface for no new guarantee.
3. **Per-install noise.** MySQL names unnamed constraints per install, and engine/collation defaults vary, so an exact-match diff would false-positive on structures that are actually fine.

**The kernel worth keeping:** `db_verify` *adds* missing structure but is quiet about *what* — the detail modal shows live state, not a diff against expected. The index backfill now narrows this: it names each index it restores in the card's notes. If we ever want the same for a fuller "you were missing X" audit, the "expected" set must come from **the code that already defines it** (`$schema`, the generated index list, the FK groups — all mirrors of `freeitsm.sql`), compared to `information_schema` — **not** from a live box. That keeps the existing sources of truth authoritative instead of minting a third.

---

## 🔖 The verified version (GH #369)

Database Verification is the only thing that brings a database up to a new release - an upgrade only replaces files. [#369](Issue-369-Inbox-Empty-Until-Database-Verification) was an install that skipped it: `ticket_watchers` was missing, `ticketScopeFilter()` reads it for every analyst in a team, and their inboxes went blank with a raw SQL error while administrators (who skip the filter) saw nothing wrong.

So a run now leaves a mark, and FreeITSM reads it:

| Piece | Where | What |
|---|---|---|
| The mark | `api/system/db_verify.php`, end of a run | `dbVerifyRecordRun()` writes `system_settings.db_verified_version = FREEITSM_VERSION` - **only when no result has status `error`** |
| Behind? | `includes/db_verify_status.php` | `dbVerifyBehind($conn)` - the code's version and the recorded one when they differ, else null. **No row counts as behind** (every install upgraded before this) |
| The reminder | `includes/waffle-menu.php` | `renderDbBehindNotice()` from `renderWaffleMenuJS()`: administrators only, every analyst page except the Database Verification page, Verify / Hide (Hide = `sessionStorage`, per version) |
| The error | `includes/db_verify_status.php` | `dbErrorForPeople($e)`: SQLSTATE `42S02` / `42S22` becomes *The database needs updating... run System → Database Verification* (detail to the error log); any other error is unchanged |

> 🔴 **TRAP: this compares versions, not structure.** On a development box the version stays the same between releases, so a new table added mid-cycle does not raise the reminder there - run Database Verification yourself after pulling schema changes. On a release it always does, because `includes/version.php` is bumped in the release commit.

**Using it elsewhere:** an endpoint whose failure would otherwise show SQL can answer `dbErrorForPeople($e)` instead of `$e->getMessage()` - it changes nothing for any other error. Today the ticket list (`get_emails.php`) and folder counts (`get_ticket_counts.php`) do. Test: `tests/db-behind-notice.php`.

---

## ✅ Developer checklist

**Changing the DB Verify page itself:**

- Adding an `information_schema` query to `db_describe.php`? **Alias every selected column to lowercase** (casing gotcha above).
- Keep `db_describe.php` **read-only** — it must never mutate. The safety of the detail view rests on it being decoupled from `db_verify.php`.
- A new table lands in **Other**? Add a prefix rule or override in `includes/db_verify_modules.php`. A table filed under the wrong module? Add an exact-name override.
- A table serves several modules? File it under the module that owns its **lifecycle**, via an override for clarity.

**Adding or changing an index:** add it to `database/freeitsm.sql`, then run `php scripts/gen_db_verify_indexes.php` to rebuild `includes/db_verify_indexes.php`, and commit both. Database Verification restores it on grown installs automatically. If you forget the regenerate step, **CI fails the push** (`.github/workflows/schema-drift.yml`) naming the index. ⚠️ The in-app drift guard also reports it, but only once the release is in somebody else's hands — it was the only guard for three releases and caught none of [three reports](Issue-121-Index-List-Out-Of-Date-After-Upgrading). Never add the index to the generated mirror by hand instead; that is what caused the third one.

**Changing the schema** (the important one) — follow the full [Database Integrity checklist](Database-Integrity#-developer-checklist-adding-or-changing-tables): both `freeitsm.sql` *and* `db_verify` (`$schema` + regenerated index list + FK group), matching names, explicit delete rules, explicit children-first deletes in endpoints, tested on a grown database.

---

*See also: [Database Integrity](Database-Integrity) (FKs, delete rules, orphans — the schema truth) · [Architecture](Architecture) (database conventions) · [Admin Access Control](Admin-Access-Control) (why these endpoints are administrator-only).*
