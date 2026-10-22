# 🛠️ Case reports - Developer Guide

How the case report ([#204](https://github.com/edmozley/freeitsm/issues/204)) is built. For what it does, see [Case reports](Case-Report).

---

## 1. 📁 The files

| File | What it does |
|---|---|
| `includes/case_report.php` | `CaseReport` - gathers the report: `forTicket()`, `forTask()`, `options()`, `recordExport()`, `body()` |
| `includes/case_report_page.php` | `caseReportPage()` - lays it out as one printable page, with the choices bar on screen only |
| `tickets/case-report.php` | Entry for a ticket: `?id=`. Gated on **Tickets** |
| `tasks/case-report.php` | Entry for a task on its own: `?id=`. Gated on **Tasks** |
| `lang/en/case-report.php` | Its strings (namespace `case-report`); it also reuses `tasks.evidence.*` for checklist results and task events |
| `assets/js/inbox.js` | `openCaseReport()` and the **Export** toolbar button (`pane-secondary`, so it folds into **More**) |
| `assets/js/tasks.js`, `tasks/index.php` | `openTaskCaseReport()` and the document button in the task window header |
| `tests/case-report.php` | The test - see section 7 |

The page URL is handed to the JavaScript as `window.CASE_REPORT_URL`, built from `BASE_URL` in each page, rather than worked out from `API_BASE`.

---

## 2. 🔑 Why a printed page and not Report Packs

Report Packs already makes PDFs, so it was the obvious thing to reuse. It is the wrong tool here, for a reason that is easy to miss: `assets/js/report-packs/render-pdf.js` draws text in the **PDF standard fonts**, which hold Western European Latin only. Its `safe()` turns every other character into `?` - a Polish ł, Ukrainian, every Indian script. Adding a font would not fix it either: jsPDF does not shape Indic or Arabic text.

A case report reprints people's own words. Turning a name or an error message into `?` is rewriting the record, which is the one thing it must not do. So it follows the evidence exports already in the product (`change-management/evidence.php`, `tasks/evidence/report.php`): the server builds the page, and the browser's **Print -> Save as PDF** makes the file. The browser prints every script the screen can show, keeps the text selectable, and runs long sections on across pages.

---

## 2a. 📄 Layout - the useful bits of Report Packs

The cover, contents, section breaks, running header and page numbers are borrowed from the Report Packs designer as **print CSS**, not by using its PDF engine (section 2):

| Choice (`options()` key) | How |
|---|---|
| Cover (`cover`) | A `.cr-cover` section with `break-after: page`, sized to fit inside Letter (Chrome's default) and A4 |
| Contents (`contents`) | A `.cr-toc` list of `#sec-*` and `#task-*` anchors; Chrome keeps internal links in the saved PDF. No page numbers - `target-counter()` is not supported in Chrome |
| Breaks (`breaks`) | `body.breaks h2.sec { break-before: page }` |
| Header and page numbers (`pagenums`) | `@page` margin boxes (`@top-left`, `@bottom-right` with `counter(page)` / `counter(pages)`), Chrome 131+ and Edge; ignored elsewhere. Off on the cover via `@page :first` |

A first visit (no `set`) gets cover, contents and page numbers; after that an unticked box is off. The "Page {page} of {pages}" string is one translatable template, split around its placeholders into the CSS `content` value, so a translator never sees two glued fragments. Notices (trash, unavailable, hidden counts) sit under the Overview heading so a section break never strands them on a page of their own.

## 3. 🔒 Permissions - checked per part, counted not named

`forTicket()` returns `null` (shown as "not found") unless `analystCanAccessTicket()` passes; `forTask()` needs **Tasks** access and `analystCanAccessTask()`. Then every part is checked again with the rule its own screen uses:

| Part | Rule |
|---|---|
| Linked tasks and subtasks | `analystCanAccessModule('tasks')` and `analystCanAccessTask()`, **each** - a subtask can sit in another company |
| Linked assets | `analystCanAccessModule('assets')` and the asset's company |
| Configuration items | `analystCanAccessModule('cmdb')` |
| Related tickets | `analystCanAccessTicket()` |
| Documents | `documentCanViewParent()` for the ticket, each included note (`ticket_note`) and each task |
| Form answers | `TaskForms::forTask(..., true)` - answers only where `mayReadAnswers()` |
| Procedures, follow-ups | `TaskProcedures::forTask()`, `TaskFollowUps::forTask()` - their own visibility rules |
| A task-only report's ticket | named only with **Tickets** access and `analystCanAccessTicket()` |

What fails a check goes into `$r['hidden']` as a **count**. The page prints the count and never the title, file name or link.

> 🔴 **TRAP - arrow functions.** The reads that count what they leave out take the report by reference. Wrapped in `fn() => ...`, PHP captures `$r` **by value**, so every count was thrown away and the report printed "0 left out". Use `function () use (..., &$r)`. `tests/case-report.php` catches it.

Internal notes (`ticket_notes.is_internal = 1`) are left out unless `?internal=1` is chosen, and counted in `hidden['internal_notes']`.

---

## 4. ⚠️ "Could not be read" is not "empty"

Every read runs through `CaseReport::attempt()` (or the per-task `$try`). A failure is logged and the section is marked in `$r['unavailable']` (or `$block['unavailable']`), and the page prints a red notice instead of "None recorded". A missing table on an older install is the usual cause.

---

## 5. 🧾 Recording the export

`?print=1` calls `CaseReport::recordExport()`: one `ticket_audit` row (field `Case report`) for a ticket, or one `task_audit` row for a task, naming who printed it and the sections chosen. Previewing and changing the ticks record nothing, so choosing what to include does not fill the history. If the row cannot be written the report still prints, with a notice saying so.

---

## 6. 🧹 Rendering stored text

Everything stored was written by a person. HTML (email bodies, notes, task descriptions, comments) goes through `CaseReport::body()`, which is `sanitiseUserHtml()` - the allow-list cleaner. It removes `<img>` as well as script and event handlers, which is deliberate: a remote image would beacon the reader's address when the page opens. A message whose `body_type` is `text` (a chat channel) is escaped with its line breaks kept. Everything else goes out through `htmlspecialchars`.

Email bodies are printed **as stored** - the reading pane's `stripQuotedThread()` is not applied, because trimming is a change to the record.

Times are UTC at rest and printed with `TaskEvidence::when()` in the install's zone, which the head of the report names. Due and start dates use `TaskEvidence::day()` and are not converted; scheduled work is printed as entered.

---

## 7. 🧪 The test

`php tests/case-report.php` - database, inside **one transaction that is rolled back**, so nothing it makes outlives the run. It builds a ZZ ticket with a hostile subject, email, description and comment (`<script>`, `<img onerror>`, a `javascript:` link), a shared and an internal note, a task with a passing and a failing checklist step and a step event, a subtask, and a ZZ analyst with Tickets only. It proves:

- no script, live image tag, event handler or `javascript:` link reaches the page, and the subject is escaped (with a control that the live-tag pattern does catch a live tag)
- the internal note is absent by default, **counted**, and the report says how many - and present when ticked in (the control)
- checklist results, the exception note, the step event and the subtask are all there
- a reader without Tasks gets the ticket, no task names, the reason - and no task-only report
- a section left out is left out and named as such
- printing writes the `Case report` audit row with the scope

---

## See also

- [Case reports](Case-Report)
- [Repeating task evidence - Developer Guide](Repeating-Task-Evidence-Developer-Guide) - `TaskEvidence::when()` and the per-task readers this reuses
- [Report Packs internals, part 2](Report-Packs-Internals-2-The-Layout-Engine) - the PDF builder, and its standard-font limit
