# Project numbering - Developer Guide *(6.4.0)*

How projects get numbers in an organisation's own format (`ORG-AP-IT-2027-0001`) instead of `PRJ-0042`. The user's view is in [Projects → Project numbers in your own format](Projects#project-numbers-in-your-own-format-640). The design and every decision behind it, dated, are on [Numbering, nested projects, second catalogue - design](Project-Numbering-Nesting-Accounts-Design). This is its stage 1.

Requested by a supporter of the project who runs projects for a public-sector organisation.

> [!NOTE]
> **7.0.0: the builder is now a shared engine.** The rules below were extracted, unchanged, into `NumberingEngine` (`includes/numbering_engine.php`) so Purchase orders could use the same builder. Each module hands it a **profile** - its settings keys, tables and columns; Projects' is `projectNumberingProfile()` in `includes/projects/numbering.php`, which wraps the engine so every function on this page still works as described. `tests/project-numbering.php` (47) proves Projects behaves exactly as before. Purchase orders' profile, with its own *direction* part, is in the [Purchase orders developer guide](Purchase-Orders-Developer-Guide#numbering-the-shared-engine).

---

## 1. The rules, and why

| Rule | Why |
|---|---|
| **Off by default** (`project_number_enabled = '0'`) | An install that does not number projects sees nothing new. |
| **The format is JSON parts**, built with buttons | No typed config: `{ORG}-{DEPT}` templates are how typos become numbers. |
| **Issued once, never rewritten** | People quote these numbers on paper. A later change of value, format or date never touches an issued number. |
| **Issued when every value the format needs is there** | A number never shows a value the project does not have. Until then the project shows `PRJ-0042`. |
| **One counter per scope and year** | `IT-2027-0001` and `HR-2027-0001` both exist (decision 1). A yearly reset is part of the counter's **key**, not a stored date, so nothing has to run on 1 January. |
| **A yearly reset needs the year in the number** | Otherwise next January would issue `IT-0001` a second time. Refused when the format is saved. |
| **`PRJ-0042` works for ever** | It is in old emails, calendar entries and reports. `projectIdFromRef()` finds a project by either. |
| **Number existing projects** only when pressed | Ed, 9 Dec 2026 (decision 10): optional, oldest first, idempotent. |

## 2. Files

| File | What it holds |
|---|---|
| `includes/projects/numbering.php` | The engine: config, validation, lists, values, issuing, the counter, the backlog, `projectNumberExisting()`, `projectIdFromRef()` |
| `includes/projects/read.php` | `projectCode($id, $number)`, `projectPrjCode()`, `projectCodeMap()`, `projectCodeUseConnection()`, `projectCodeRemember()` |
| `includes/services/projects.php` | `setNumberValues()` and `issueNumber()`, called from `createProject()` and `updateProject()` |
| `api/projects/numbering.php` | The Numbering tab: GET the screen; POST `save`, `list_save`, `list_delete`, `value_save`, `value_delete`, `number_existing` - every write behind `Cap::PROJECTS_NUMBERING` |
| `api/projects/lookups.php` | `numbering`: the lists in the format, in format order, with their switched-on values - the project form's dropdowns (`null` while off) |
| `projects/settings/index.php`, `projects/settings/manifest.php` | The *Numbering* tab and its permission |
| `assets/js/projects-numbering.js` | The tab: the parts as chips, the example, the lists dialogs, Number existing projects |
| `assets/js/projects.js` | The project form's dropdowns (`#pfNumberWrap`) and `number_values` in the save body |
| `projects/includes/project_form.php` | The form's numbering block |
| `api/v1/resources/projects.php` | REST: `number`, `number_values` on a project, `number_values` accepted on write, `?code=` on the list |
| `api/system/global_search.php`, `includes/search/records.php`, `includes/projects/assistant.php` | Lookups by number: Ctrl-K, the Global Search corpus, the AI assistant |
| `tests/project-numbering.php` | 47 checks - see [the tests](Developer-Tests-System#testsproject-numberingphp) |

## 3. The schema

Four tables and two columns, in `database/freeitsm.sql`, `includes/db_verify_schema.php` and (keys) `api/system/db_verify.php`:

```sql
-- projects (two new columns, and a unique index: two projects never share a number)
`number`                 VARCHAR(80) NULL,
`number_issued_datetime` DATETIME NULL,
UNIQUE KEY `uq_projects_number` (`number`),

CREATE TABLE `project_number_lists` (id, name UNIQUE, display_order, created_datetime);
CREATE TABLE `project_number_list_values` (id, list_id, code, label, display_order, is_active,
    UNIQUE KEY `uq_pnlv_list_code` (`list_id`, `code`));
CREATE TABLE `project_number_values` (project_id, list_id, value_id,
    PRIMARY KEY (`project_id`, `list_id`));          -- one value per list per project
CREATE TABLE `project_number_counters` (counter_key VARCHAR(190) PRIMARY KEY, next_value BIGINT, updated_datetime);
```

`project_number_values` (composite) and `project_number_counters` (`counter_key`) are both in `$primaryKeys` in `api/system/db_verify.php`. A table whose primary key is not `id` must be listed there, or Database Verification builds `PRIMARY KEY (id)` and the CREATE fails.

The settings live in `system_settings` and are written only by `api/projects/numbering.php`:

| Key | Default | Meaning |
|---|---|---|
| `project_number_enabled` | `0` | Numbering on |
| `project_number_format` | `''` | JSON parts: `[{"t":"text","v":"ORG"},{"t":"list","id":2},{"t":"list","id":1},{"t":"year"},{"t":"seq","digits":4}]` |
| `project_number_separator` | `-` | One of `-`, `/`, `.`, empty (`PROJECT_NUMBER_SEPARATORS`) |
| `project_number_scope` | `all` | The lists the counter counts within: `all`, or a JSON array of list ids |
| `project_number_reset` | `yearly` | `yearly` or `never` |
| `project_number_year` | `issued` | `issued` (the day the number is given) or `start` (the project's start date) |

## 4. Claiming a counter - one statement

The counter is the same design as ticket numbering ([#71](https://github.com/edmozley/freeitsm/issues/71)): the key carries the scope and the year, and one statement both locks the row and moves it on.

```php
function projectNumberCounterKey(array $cfg, array $vals, int $year): string
{
    $bits = [$cfg['reset'] === 'yearly' ? 'y' . $year : 'all'];
    $scope = projectNumberScopeLists($cfg);
    sort($scope);
    foreach ($scope as $listId) $bits[] = $listId . '=' . (int)($vals[$listId] ?? 0);
    return substr(implode('|', $bits), 0, 190);
}

function projectNumberClaim(PDO $conn, string $key): int
{
    $st = $conn->prepare("INSERT INTO project_number_counters (counter_key, next_value) VALUES (?, 1)
                          ON DUPLICATE KEY UPDATE next_value = LAST_INSERT_ID(next_value + 1)");
    $st->execute([$key]);
    return $st->rowCount() === 1 ? 1 : (int)$conn->lastInsertId();
}
```

`y2027|1=5|2=9` reads "2027, list 1 = value 5, list 2 = value 9". Next year is simply another key starting at 1.

Why one statement: a `SELECT` then an `UPDATE` lets two projects saved in the same second read the same value. The `INSERT ... ON DUPLICATE KEY UPDATE` takes the row lock and increments in the same breath; `LAST_INSERT_ID(expr)` hands the new value back to this connection only.

Why `rowCount()` first: MySQL returns 1 for a fresh insert and 2 for an update. On the insert path `lastInsertId()` means nothing (the table has no `AUTO_INCREMENT`), so the first number of every counter would be 0.

## 5. Issuing - after the save, never before

`projectNumberIssueIfReady()` does nothing unless numbering is on, the project has no number, and every list in the format has a value (plus a start date when the year comes from it). Then:

```php
for ($attempt = 0; $attempt < 20; $attempt++) {
    $n = projectNumberClaim($conn, $key);
    $number = projectNumberBuild($cfg, $vals, $codes, $year, $n);
    try {
        $upd = $conn->prepare("UPDATE projects SET number = ?, number_issued_datetime = UTC_TIMESTAMP() WHERE id = ? AND number IS NULL");
        $upd->execute([$number, $projectId]);
        if ($upd->rowCount() !== 1) return null;   // another save issued it first
        projectCodeRemember($projectId, $number);
        return $number;
    } catch (PDOException $e) {
        // 23000: the unique index - this number exists already (a format changed
        // back, a counter wound back by hand). Take the next one.
        if ((string)$e->getCode() !== '23000') throw $e;
    }
}
```

- `WHERE ... AND number IS NULL` is what makes "issued once" hold even if two requests race: the second finds the row already numbered and stops.
- The unique index is the last line of defence. A clash (a counter wound back by hand, a format changed back to an old one) winds the counter on and tries the next value. The test winds a counter to 0 and gets `0003`, skipping the two in use.
- The counter's digits are a floor, never a cut (`str_pad`): an install that outgrows 9999 gets 10000.

In the service the order matters:

```php
// createProject(): after the INSERT
self::setNumberValues($conn, $id, $in);
self::issueNumber($conn, $id);

// updateProject(): values once the fields are checked; issue AFTER the UPDATE
self::setNumberValues($conn, $id, $in);
...
self::issueNumber($conn, $id);   // a start date can be the last thing it needs
```

`projectNumberSetValues()` refuses to change values once a project has its number - they are part of a number people have quoted - and checks each value belongs to its list.

## 6. Showing it - `projectCode()` without N+1

`projectCode()` has around 25 callers (calendar titles, capacity, Report Packs, exports, reports, the AI tools). Most do not have the row, so it cannot ask for the number per call:

```php
function projectCode(int $id, ?string $number = null): string
{
    if ($number !== null && $number !== '') return $number;
    $map = projectCodeMap();
    return $map[$id] ?? projectPrjCode($id);
}

function projectCodeMap(): array
{
    if (isset($GLOBALS['__project_code_map'])) return $GLOBALS['__project_code_map'];
    $map = [];
    try {
        $conn = $GLOBALS['__project_code_conn'] ?? connectToDatabase();
        foreach ($conn->query("SELECT id, number FROM projects WHERE number IS NOT NULL AND number <> ''")->fetchAll(PDO::FETCH_KEY_PAIR) as $id => $n) $map[(int)$id] = (string)$n;
    } catch (Throwable) { /* no number column yet: every project is PRJ- */ }
    return $GLOBALS['__project_code_map'] = $map;
}
```

- A caller with the row passes `$p['number']` (`projectDecorate()`, the REST serialiser) and costs nothing.
- Everyone else shares **one** query per request for every issued number. A portfolio of 200 is one query, never 200.
- `api_bootstrap.php` calls `projectCodeUseConnection($conn)`, so the Projects API uses its own connection instead of opening another.
- `projectCodeRemember()` adds a number issued during the request, so the response shows it straight away.

The REST list loads every row's `number_values` in one `WHERE project_id IN (...)` query in `apiProjectDecorate()`, not one per project.

## 7. Finding a project by either reference

```php
function projectIdFromRef(PDO $conn, string $ref): ?int
{
    $ref = trim($ref);
    if ($ref === '') return null;
    if (preg_match('/^(?:PRJ-?)?0*(\d+)$/i', $ref, $m)) return (int)$m[1];
    if (!projectNumberingReady($conn)) return null;
    $st = $conn->prepare("SELECT id FROM projects WHERE number = ?");
    $st->execute([$ref]);
    $id = $st->fetchColumn();
    return $id === false ? null : (int)$id;
}
```

There is no scope check here on purpose: every caller still asks whether this person may see the project (`projectAssistRows()` with its scope, Ctrl-K's `activeTenantFilter` + `projectVisibleSql`, REST's company scope). The comparison is case-insensitive through the column's collation. Global Search indexes `number` in the project's corpus row (`includes/search/records.php`), and Ctrl-K also matches part of a number (`IT-2027`).

## 8. Number existing projects (decision 10)

```php
function projectNumberExisting(PDO $conn): array
{
    $cfg = projectNumberingConfig($conn);
    if (!$cfg['enabled']) throw new ServiceError('validation', 'invalid_field', 'Switch numbering on and save it first.');
    $backlog = projectNumberingBacklog($conn);
    $done = [];
    foreach ($backlog['eligible'] as $id) {
        $n = projectNumberIssueIfReady($conn, $id);   // null if another save numbered it meanwhile
        if ($n !== null) $done[$id] = $n;
    }
    return ['numbered' => $done, 'waiting' => $backlog['waiting']];
}
```

- `projectNumberingBacklog()` reads the unnumbered projects `ORDER BY created_datetime, id`, which is "oldest first". It splits them into those with every value (eligible) and those still waiting, with what each needs.
- Every project goes through `projectNumberIssueIfReady()`, so each one is claimed from the same locked counter as a new project, and a numbered one is skipped by `number IS NULL`. Pressing it twice numbers nothing new.
- **Names of waiting projects** are listed only for projects the person could open (`allAccessibleTenantsFilter` + `projectVisibleSql`); the counts cover every project. A settings page must not become a way to read another company's project names.
- The API records a history row for each (`field_name = 'number'`), re-indexes it for Global Search and re-syncs the Calendar once.

## 9. Traps

- **TRAP:** claim the counter in one statement - see §4. A SELECT-then-UPDATE gives two projects one number.
- **TRAP:** a yearly reset needs the year in the number. `projectNumberingValidate()` refuses the combination.
- **TRAP:** issue AFTER saving fields and values, never before - the number is built from what is stored.
- **TRAP:** `PRJ-` is never retired. Do not "simplify" `projectIdFromRef()` to the number only.
- **TRAP:** `define()`, not `const`, inside the `if (!defined(...))` guard of `numbering.php` - a `const` inside a block is a parse error.
- **TRAP:** the settings page's `.set-row input { width: 100% }` reaches the parts' own text and digit boxes; `projects.css` narrows them under `.prj-settings .set-row .prj-pn-part`.

## 10. Tests

`tests/project-numbering.php` - 47 checks, each with its positive control:

```bash
FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_SESS_DIR=C:/wamp64/tmp \
  php tests/project-numbering.php http://localhost/freeitsm-prtest
```

It covers: numbering off changes nothing; the format checks; issued only when complete and never changed; per-department and per-year counters; the row lock (a second connection times out while the first holds the counter, then gets the next value); a clash skipping numbers in use; a narrower scope; the start-date year; lookups by PRJ- code, by number in any case and by id; Number existing projects (oldest first, waiting ones listed with what they need, a second press numbers nothing, a numbered project untouched); and over HTTP the Numbering tab, a refused format, the button with and without its CSRF token, the form's lookups and the project page's code.
