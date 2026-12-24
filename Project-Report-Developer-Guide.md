# Project report - Developer Guide

> **What:** one project as a printable page - Print on a project -> `projects/report.php?id=N` -> Save as PDF.
> **Asked for in:** [discussion #394](https://github.com/edmozley/freeitsm/discussions/394) by @acelr22 (after 7.6.0).
> **User page:** [Projects - A project on paper](Projects#a-project-on-paper---the-project-report-after-760)

## Files

| File | What |
|---|---|
| `includes/projects/report.php` | `ProjectReport` - the choices (`options()`), the data (`build()`), the timeline's dates (`span()`), the history line (`recordExport()`) |
| `projects/report.php` | The page: banner, choices panel, the paper; print CSS |
| `projects/view.php` | The **Print** button in the banner's actions |
| `lang/en/projects.php` | `report.*`, `view.print`, `view.print_title`, `history.report_printed`, `help.print` |
| `projects/help.php` | The help section `print` (3 paragraphs) |
| `includes/feature_bingo/cards/projects.php` | Card `projects.print_report` |
| `tests/project-report.php` | 19 checks |

## The same reads as the project page

The report never queries projects or tasks itself. `build()` makes exactly the calls `api/projects/get.php` makes, so it inherits every rule they apply - company scope, members-only projects (`projectVisibleTo()` inside `loadForActor()`), and the members-only task rule (GH #585) that `projectDetail()` already honours:

```php
try {
    $row = ProjectsService::loadForActor($conn, $ctx, $projectId);
} catch (ServiceError $e) {
    return null;
}
$pid = (int)$row['id'];
$detail = projectDetail($conn, $row);
```

`null` is "not found" - the page answers 404, the same as an id that does not exist, so a hidden project cannot be told apart from a missing one.

## What is left out, on purpose

People are copied field by field, so the member rows' `email` (and the stakeholder `power`, `interest`, `stance`) never reach the page even by accident:

```php
$people = array_map(fn($m) => [
    'name'         => (string)($m['name'] ?? ''),
    'kind'         => (string)($m['kind'] ?? ''),
    'role'         => $m['role_name'] ?? null,
    'job_title'    => $m['job_title'] ?? null,
    'organisation' => $m['supplier_name'] ?? null,
], ProjectToolsService::members($conn, $pid));
```

The budget is never read. The RAID section keeps only what could still go wrong, open:

```php
const RAID_TYPES = ['risk', 'assumption', 'issue', 'dependency'];
...
if (($r['status'] ?? '') === 'closed' || !in_array($r['type'] ?? '', self::RAID_TYPES, true)) continue;
```

## The choices

`options()` reads the query string. Before the panel is used there is no `set`, so the defaults apply; once it is, the ticks are taken literally - unticking everything gives nothing, not the defaults:

```php
if (empty($q['set'])) return ['sections' => self::DEFAULT_SECTIONS, 'done' => true];
$s = array_values(array_intersect(self::SECTIONS, array_map('strval', (array)($q['s'] ?? []))));
return ['sections' => $s, 'done' => !empty($q['done'])];
```

Each tick submits the form (a GET), so the URL always describes the report on screen. **Print** is a link to the same URL plus `print=1`: that load records the line in the project's history (`ProjectsService::audit(..., 'report_printed', null, 'overview, plan, ...')`) and opens the print dialog. Changing the ticks records nothing.

## The timeline

Drawn in plain HTML and CSS so it prints exactly as it shows. `span()` takes the earliest and latest date anything has (the project, stages, milestones, tasks); each bar is placed by percentage:

```php
$pos = fn($d) => max(0, min(100, (strtotime(substr((string)$d, 0, 10)) - $f0) / 86400 / $days * 100));
$bar = function ($a, $b, string $cls) use ($pos) {
    $l = min(99.4, $pos($a)); $w = min(100 - $l, max(0.6, $pos($b) - $l));
    return '<span class="tl-bar ' . $cls . '" style="left:' . round($l, 2) . '%;width:' . round($w, 2) . '%"></span>';
};
```

A task with only a due date is a short bar on that day; a task with no date is counted in the key ("3 task(s) have no date") rather than drawn. Month ticks are labelled with `IntlDateFormatter` (`MMM yyyy`) in the reader's language, falling back to `2026-10` where intl is not installed. Every bar keeps its colour on paper because of `print-color-adjust: exact`.

## Paper colours, and the guards

A report is paper, whatever the reader's theme. Every colour, size and gap is written the house way - `var(--pr-line, #ccc)`, `var(--font-size-sm, 12px)`, `var(--space-3, 12px)` - with none of the `--pr-*` variables defined, so the fallback is what prints, and the colour, font-size and corner/spacing guards count zero for the new file. The project colour arrives as one inline custom property on `<body>` (`--pr-accent`, from `getModuleColors()['projects']`).

## Why a printed page, not a PDF built on the server

The same reason as the [ticket case report](Case-Report): the PDF standard fonts hold Western European Latin only, so a Polish surname or a Hindi task title would print as "?". The browser prints every script the screen shows, with selectable text.

## Design decisions

| Date | Decision | Options | Why |
|---|---|---|---|
| 2026-12-24 | A printable page, Save as PDF | A server-built PDF; a spreadsheet | Every script prints; the house route (case report, change evidence) |
| 2026-12-24 | Sections are ticks, risks **off** by default | Everything always | A report may go to a supplier: what could go wrong is a choice, not an accident |
| 2026-12-24 | Never emails, money, business case, stakeholder scores - no tick for them | A tick each | The request is for managers, stakeholders and vendors; those belong on the project page. Asked for later, a tick is a small change |
| 2026-12-24 | Reads through `loadForActor()` + `projectDetail()` | Its own queries | It can never show more than the project page does, and new visibility rules apply to it for free |
| 2026-12-24 | Each print is a history line | No record | The project's history says who sent it out and what was in it, like the case report |
| 2026-12-24 | Only open risks, assumptions, issues and dependencies | The whole RAID log | Decisions and lessons are a record, not something a stakeholder acts on |

## Tests

`tests/project-report.php` - see [Developer tests - System](Developer-Tests-System#testsproject-reportphp).
