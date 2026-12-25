# 🛠️ Power BI template - Developer Guide

How the FreeITSM Power BI template is built, tested and changed (7.9.0). User guide: [Power BI template](Power-BI-Template) · design: [Power BI template - design](Power-BI-Template-Design) · the views it reads: [Reporting views - Developer Guide](Reporting-Views-Developer-Guide).

**The idea in one line:** the template is *generated as text* from the reporting views' own definitions, opened in Power BI Desktop to check it, and saved from there as the `.pbit` that FreeITSM hands out. Add a column to a view and the next generator run puts it in the template too.

## Files

| | File | What it does |
|---|---|---|
| 🟢 | `scripts/gen_powerbi_template.php` | Writes the Power BI **project** (`.pbip`: TMDL model + PBIR report JSON) from `includes/reporting_views.php`. `--check` (CI) fails if the committed project differs; `--out DIR --set Name=value` writes a copy with other parameter defaults, for trying it against a test install |
| 🟢 | `database/powerbi/FreeITSM/` | The generated project, committed - every change to the template shows in git |
| 🟢 | `database/powerbi/FreeITSM.pbit` | The template people download, saved from that project in Power BI Desktop |
| 🟢 | `database/powerbi/theme/Fluent2-CY26SU12.json` | Power BI's base theme, copied once from a project Power BI Desktop saved |
| 🟢 | `api/reporting/powerbi_template.php` | The download: signed in, with the Reporting module |
| 🟡 | `reporting/help.php`, `lang/*/reporting.php` (`help.pbi_*`) | Reporting -> Help, section 5: the download and how to use it |
| 🧪 | `tests/powerbi-template.php` | Files only (CI) and, with a test URL, the download over HTTP |

**Why `database/`:** Apache (`database/.htaccess`), nginx (`location ^~ /database/`) and IIS (`database/web.config`) all refuse it, so the only way to the `.pbit` is the endpoint.

## The model

- **Five parameters** - `Server`, `Port`, `Database`, `OdbcDriver`, `IncludeDemoData` - each with a description that Power BI shows as the question's tooltip. A `.pbit` keeps no values: everyone gives their own.
- **One table per reporting view**, every column typed. The type comes from the column's name - the same rule Power BI's own detection produced for every column of a project it saved:

```php
function pbColumnType(string $col): string
{
    if (preg_match('/_utc$/', $col) || in_array($col, ['purchase_date', 'warranty_expiry', 'lease_expiry'], true)) return 'dateTime';
    if ($col === 'purchase_cost') return 'double';
    if (preg_match('/(^|_)id$|_count$|^is_|^status_is_|^status_pauses_sla$|^minutes_|^first_time_fix$|^risk_score$|^cab_required$|^pir_was_successful$|^assigned_people$/', $col)) return 'int64';
    return 'string';
}
```

- **Date** (a calculated calendar, from the first ticket's year to the end of next year) joined to each view's *created date*; tickets' *closed date* joins too, **inactive** - the closed measures switch to it with `USERELATIONSHIP`. Power BI's automatic date tables are off (`__PBI_TimeIntelligenceEnabled = 0`).
- **Company** - every company in any view, so one slicer filters every page.
- **Metrics** - the measures, each with its rule in its description. **TRAP:** the table cannot be called *Measures*; Power BI refuses to open the model ("Unsupported Table name").

## The query for each view

```php
    // TRAP: one plain SELECT through Odbc.Query, not Odbc.DataSource's navigation table. Browsing
    // the database asks the MySQL ODBC driver (26.7) for schema details on several connections at
    // once, and it crashed the query engine doing so (0xC0000005 in myodbc26w.dll, 25 Dec 2026).
    $m = "let\n"
       . "    Rows = Odbc.Query(\"Driver={\" & OdbcDriver & \"};Server=\" & Server & \";Port=\" & Port & \";Database=\" & Database,\n"
       . "        \"SELECT * FROM `$view`\" & (if IncludeDemoData then \"\" else \" WHERE is_demo = 0\"))";
    // Buffer the rows once: the steps below then run in Power BI, never as SQL sent back to the
    // driver. The demo filter is already in the SELECT, so only the rows wanted cross the wire.
    $m .= ",\n    Local = Table.Buffer(Rows)";
```

After the buffer, an empty dimension becomes **"(not set)"** (show incomplete records, never hide them), a confidential ticket's empty subject becomes **"(confidential)"**, and the date-only join columns are added.

**The wrong turns, kept:** the first version used `Odbc.DataSource` with navigation, as Power BI's own Get Data writes it. It loaded once, then crashed the query engine intermittently inside the driver; buffering the later steps did not cure it. One plain `SELECT` per view did.

## The measures and the cards

Charts and tables need a measure that is **blank** where there is nothing - a blank drops the category or row. A card shows a blank as *(Blank)*. So each measure stays blank-able, and the card shows a hidden text twin:

```php
    // TRAP: a card shows "(Blank)" for nothing, and "+ 0" in the measure itself makes charts and
    // tables keep every empty category and row. So the measure stays blank, and each card shows a
    // hidden text twin: "0" for an empty count, "-" for an empty percentage or average.
    $empty = $fmt === '#,0' ? '0' : '-';
```

The card's label is the measure's own name, through the projection's `displayName`.

Rules worth knowing in the DAX:
- **A blank date is "earlier than today"** in DAX, so *Out of warranty* and *Not seen for 30 days* also require `NOT ISBLANK(...)` - without it, assets with no warranty date counted as out of warranty (found by comparing the card, 29, with the donut, 3).
- **Open counts ignore the period** (`REMOVEFILTERS('Date')`); opened counts use it; closed counts use the closed date.
- **Merged tickets count once** (`ISBLANK(merged_into_ticket_id)`).
- The tables' last column is a per-row measure (*Age (days)*, *Warranty days left*, *Tickets on open problems*) that is blank for rows that do not belong, so the table shows only the open ones.

## The report

Pages are 1600 x 900. Each starts with `pageTop()`: a title, the Period slicer (not on Assets), a Company dropdown and a row of cards; the charts below are `chart()` and `table()` calls. **TRAP:** a table's columns must not carry `"active": true` - that is for a chart's category axis, and on a `tableEx` it broke the table ("An error occurred while rendering the report") and dropped its measure, so every row showed. Titles are on, subtitles off (they repeated the title).

## Changing the template

1. Edit the generator (or a view in `includes/reporting_views.php`), run `php scripts/gen_powerbi_template.php`.
2. Try it against a test install:
   ```
   php scripts/gen_powerbi_template.php --out <scratch> --set Server=localhost --set Database=<test db> --set IncludeDemoData=true
   ```
   open `<scratch>/FreeITSM.pbip`, **Refresh**, and look at every page.
3. Open the **committed** project (`database/powerbi/FreeITSM/FreeITSM.pbip`) and **File -> Save as -> Power BI template files (*.pbit)** over `database/powerbi/FreeITSM.pbit`, with the description. **Do not refresh it first**: its defaults (`localhost`, `freeitsm`) may point at a real database on the build machine, and a template keeps no data anyway.
4. `php tests/powerbi-template.php` - it fails if the `.pbit`'s measures are not the generated ones (step 3 forgotten).
5. **TRAP: names are what saved reports refer to.** A renamed measure breaks every report someone built on the template - add, never rename.

## Tests

`tests/powerbi-template.php` - files only, 30 checks (CI, schema-drift workflow): the project is what the generator writes (a hand-edited file fails it - control run), every view column in the model with a type, every query one `Odbc.Query` SELECT with the demo filter and no navigation table, Metrics not Measures, every measure with its card twin, four pages, every measure and column a visual uses exists, no `active` on table columns; the `.pbit` holds every table and the generated measures, five parameters with no values, and nothing from a test install or a password. With `FREEITSM_TEST_URL`, 34: no session 401, the file itself 403/404, a signed-in analyst gets it byte for byte, an analyst without Reporting is refused.

## Design decisions (25 Dec 2026)

| Decision | Options | Chosen, and why | Who |
|---|---|---|---|
| Source | REST API / reporting views | **Reporting views** | Ed |
| How it is made | built by hand in Power BI / **generated text, checked in Power BI** | generated: reviewable in git, follows the views | Me |
| Where it is offered | wiki only / **in FreeITSM, Reporting -> Help** | in FreeITSM, so the template always matches the install's views | Ed asked; agreed |
| Who may download | anyone / **Reporting users** | it is not secret, but it describes the views; no reason to hand it to anyone who asks | Me |
| Demo data | always in / **out unless a parameter says so** | real reports must not count demo rows; a demo install can still try it | Me |
| Pages | one / **four** (Overview, Tickets, Changes and problems, Assets) | one page per question a service desk manager asks; more as views are added | Me |

Related: [Power BI template](Power-BI-Template) · [Reporting views - Developer Guide](Reporting-Views-Developer-Guide) · [Code traps](Code-Traps)
