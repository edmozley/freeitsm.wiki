# 🛠️ Reporting views - Developer Guide

How the reporting views are built, kept in step with their documentation, and extended (7.9.0). User guide: **[Reporting on your data](Reporting-On-Your-Data)** · [Data dictionary](Reporting-Data-Dictionary) · [Reporting queries](Reporting-Queries).

**Why it exists.** People want to report from Excel and Power BI, and the enterprise readiness work (RFI row AR-17) asks for *published reporting views*. Pointing a BI tool at the raw tables gives wrong numbers - the assignee stored twice, NULL meaning the Default company, *Resolved* not being closed, the trash in the same table - and breaks whenever a release changes a table. Views fix both: each trap is settled once, and a view's columns are a promise.

## Files

| | File | What it does |
|---|---|---|
| 🟢 | `includes/reporting_views.php` | **The single source**: each view's description, its columns with their meanings, and its SELECT; `reportingViewsApply()` creates them; `reportingViewsFingerprint()` |
| 🟢 | `includes/reporting_queries.php` | The worked queries, by module |
| 🟢 | `scripts/gen_reporting_docs.php` | Writes `Reporting-Data-Dictionary.md` and `Reporting-Queries.md` (with `--samples`, real results from a test install) |
| 🟢 | `tests/reporting-views.php` | Files only (in CI): each SELECT gives exactly its documented columns; queries read only views. With a database: the views made, a second run changes nothing, the rules proved with ZZ rows, every query runs |
| 🟡 | `api/system/db_verify.php` | Calls `reportingViewsApply()` last, after tables, columns and indexes |
| 🟡 | `includes/db_verify_preview.php` | `reporting_views`: which views a run would create or refresh (read only) |
| 🟡 | `.github/workflows/schema-drift.yml` | Runs the files-only half of the test |
| 🟡 | `reporting/help.php`, `lang/*/reporting.php` (`help.own_*`) | Reporting -> Help, section 5: *Your own reports: Excel, Power BI and SQL*, linking the wiki front page |

## One file, three readers

`reportingViews()` returns, per view, what one row is, a `columns` map of name to meaning, and the SQL. Database Verification creates the views from it; the generator writes the data dictionary from it; the test checks the SQL against it. So the dictionary can never describe a column that is not there.

**TRAP - one column per line, always `expression AS name`.** The test reads the aliases between `SELECT` and the first `FROM` line and compares them, in order, with the `columns` keys:

```php
/** The aliases of a view's top-level SELECT, in order (the lines between SELECT and FROM). */
function reportingViewAliases(string $sql): array
{
    $head = substr($sql, 0, (int)strpos($sql, "\nFROM "));
    preg_match_all('/\sAS\s+([a-z_0-9]+),?\s*$/m', $head, $m);
    return $m[1];
}
```

A sub-select inside a column (`(SELECT COUNT(*) FROM problem_tickets ...) AS linked_ticket_count`) is fine: it is on its line, and the main `FROM` starts a line of its own.

## The traps, settled once

From `reporting_tickets` - each line is the fix for a trap documented elsewhere:

```sql
    CASE WHEN t.sensitivity = 'confidential' THEN NULL ELSE t.subject END AS subject,
    COALESCE(t.tenant_id, (SELECT d.id FROM tenants d WHERE d.is_default = 1 ORDER BY d.id LIMIT 1)) AS company_id,
    COALESCE(ts.is_closed, 0) AS status_is_closed,
    t.owner_id AS owner_id,
    COALESCE(NULLIF(TRIM(u.display_name), ''), u.email) AS requester_name,
    t.created_datetime AS created_utc,
    ...
WHERE t.deleted_datetime IS NULL
```

- **owner_id, never assigned_analyst_id** - the two disagree on real installs and the older one points at analysts who no longer exist (Code-Traps). Do not "reconcile" them in a view either.
- **The Default company** owns NULL-company rows everywhere in FreeITSM; the view says so instead of leaving NULL for a BI tool to drop.
- **A nameless requester shows by email** - an incomplete record is shown, not hidden.
- **Trash excluded, merged and demo kept** - the same rule as Report Packs (`includes/report_packs/blocks_tickets.php`: `WHERE t.deleted_datetime IS NULL`), so the two never disagree; `merged_into_ticket_id` and `is_demo` let a report leave them out.
- **`_utc` in every time column's name** - the trap is in the name, where nobody can miss it.

**Privacy.** No bodies, notes, descriptions, root causes or workarounds (the test refuses a column with those names). A confidential ticket keeps its row - counts would be wrong otherwise - but loses its subject. The views run `SQL SECURITY DEFINER`, so a reporting account granted `SELECT` on the views alone reads them without any table rights; proved on a test server with a throwaway account that read all four views and was refused on `tickets` and `analysts`.

**Not in the views: SLA met.** `sla_ticket_outcome()` works over business calendars and pause history in PHP (`sla_get_state()`); SQL cannot reproduce it honestly. `minutes_to_close` is clock time and says so. A stored SLA-outcome table is the way to add it later.

## Creating them: only when needed, never blocking

```php
    $missing = array_values(array_diff(array_keys($views), $have));
    if ($stored === $fingerprint && !$missing) {
        return ['status' => 'ok', 'details' => []];
    }

    $done = []; $failed = [];
    foreach ($views as $name => $v) {
        try {
            // TRAP: CREATE OR REPLACE, never DROP then CREATE - a reporting tool reading the
            // view in between would get "table not found" instead of the old rows.
            $conn->exec("CREATE OR REPLACE SQL SECURITY DEFINER VIEW `$name` AS " . $v['sql']);
            $done[] = $name;
        } catch (Throwable $e) {
            $failed[] = "$name: " . $e->getMessage();
        }
    }
```

- **Idempotent:** the SQL's fingerprint is stored in `system_settings.reporting_views_fingerprint`; a run with the same SQL and every view present does nothing (Database Verification must change nothing the second time).
- **A warning, not an error:** a database user without `CREATE VIEW` is common on shared hosting. An error would stop Database Verification recording the run and leave its reminder on every page for ever; a warning says what to ask the database host for, and everything else carries on.
- **Last in the run:** a view reads the columns made earlier in the same run.
- **The definer** is the account Database Verification ran as. Restoring the database onto a server without that account breaks the views until Database Verification runs there - which a restore needs anyway ([Backup and restore](Backup-And-Restore)).

## Adding to it

**A column** - add it at the END of the view's SELECT and of its `columns`, with a meaning a non-developer can read. **TRAP: never rename or remove a column** - every workbook built on it breaks silently on upgrade. A wrong one gets a correct one beside it and "deprecated - use x" in its meaning.

**A view** (the next modules) - add an entry to `reportingViews()` (the test's first check lists the expected names: update it), a few queries to `reportingQueries()`, run the test, then regenerate the wiki:

```
php scripts/gen_reporting_docs.php <wiki folder>              # from any checkout
php scripts/gen_reporting_docs.php <wiki folder> --samples    # from the TEST install - its results are published
```

Then add the view to the `GRANT` list on [Reporting on your data](Reporting-On-Your-Data#2-create-a-read-only-account-that-sees-only-the-views).

**A query** - add it to its module's list. Read only `reporting_*` views (the test checks), filter `is_demo = 0`, and say in its note what it does not count.

## Tests

`tests/reporting-views.php` - files only, 54 checks (CI, schema-drift workflow): the four views, each SELECT's columns equal to its documentation, every line aliased, every column described, no bodies or descriptions, a positive control (an undocumented column is caught), every query reads only views. With `FREEITSM_TEST_DATABASE`, 90: the views created, a second run changes nothing, a dropped view comes back, the real columns match, counts equal the tables', no row without a company, and ZZ tickets proving trash left out, confidential subject NULL and flagged, the Default company filled in, owner_id used over the stale column, a closed status counted as closed, clock minutes; every query runs.

## Design decisions (25 Dec 2026)

| Decision | Options | Chosen, and why | Who |
|---|---|---|---|
| Which modules first | All at once / four first | **Tickets, changes, problems, assets first**, more added each day | Ed |
| A reporting section in the wiki | - | Yes: front page, data dictionary, worked queries, connection guides | Ed |
| Document views or tables | Tables / views | **Views**: a stable, versioned interface; the tables stay free to change | Me, from the RFI answer that the database "is not a versioned interface" |
| Hand-written or generated dictionary | - | **Generated** from the view definitions, checked by a test in CI | Me |
| Confidential tickets | Leave out / include without subject | **Include, subject NULL**: counts stay right, content stays private | Me |
| Trash, merged, demo | - | **Trash out** (as Report Packs), **merged and demo in, flagged** | Me, matching Report Packs |
| A failed CREATE VIEW | Error / warning | **Warning**: never blocks Database Verification | Me |
| SLA met in the views | Approximate in SQL / leave out | **Leave out** - an approximation would disagree with the ticket's own SLA pane | Me |

Related: [Reporting on your data](Reporting-On-Your-Data) · [Data dictionary](Reporting-Data-Dictionary) · [Report Packs - developer guide](Report-Packs-Developer-Guide) · [Code traps](Code-Traps)
