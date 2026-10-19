# 🛠️ Forms on tasks - Developer Guide

How a task occurrence needs forms, how a submission is linked to it, how two people saving at once are kept apart, and how it all reaches the #181 record. Built for [#190](https://github.com/edmozley/freeitsm/issues/190) (phase 1). User guide: [Forms on tasks](Forms-on-Tasks). Design and decisions: [Task work view - design](Task-Work-View-Design).

**The one-line version:** `TaskForms` (`includes/services/task_forms.php`) owns every rule; the submission is an ordinary Forms submission made by `FormsService::submitForm()`, linked to its occurrence **inside that method's transaction**; completion goes through the **one** task gate; the answers follow **one** read rule everywhere.

---

## 1. The files

🗄️ schema · ⚙️ service · 🔌 endpoint · 🖥️ UI · 🔗 cross-module · 🧪 tests

| File | 🎨 | What happens there |
|---|---|---|
| `database/freeitsm.sql`, `includes/db_verify_schema.php`, `includes/db_verify_indexes.php` (generated) | 🗄️ | `task_forms`; `form_submissions.task_id`, `tenant_id`, `client_reference`, `superseded_by_id`; `uq_form_submissions_task_ref (task_id, client_reference)` |
| `includes/services/task_forms.php` | ⚙️ | `TaskForms`: `mayReadAnswers()`, `mayFill()`, `forTask()`, `answers()`, `forFill()`, `add/update/remove()`, **`saveDraft()`**, **`submit()`**, `outstanding()`, `copyForOccurrence()`, `deleteForTasks()`, `snapshot()`, **`submissionScopeSql()`**, `newestVersion()`; `TaskFormConflict` |
| `includes/services/forms.php` | 🔗 | `submitForm(..., array $link = [])` - the task columns and the in-transaction `within` callback; `assertNotTaskEvidence()` in `deleteSubmission()` / `deleteForm()`; `collectionSubmissions(..., $companyScope)` |
| `includes/services/checklists.php` | 🔗 | `taskCompletionCheck()` adds outstanding forms; `recordTaskCompletionOverride()` records them |
| `includes/services/task_recurrence.php`, `tasks.php`, `task_history.php` | 🔗 | The repeat copies requirements; `deleteTask()` removes them; `snapshot()` gains `forms` |
| `includes/task_evidence.php`, `api/tasks/evidence_export.php`, `tasks/evidence/report.php` | 🔗 | `formsOf()` per occurrence; the `form_answers` CSV; `form_submission` rows in the evidence CSV |
| `includes/capabilities.php`, `tasks/settings/manifest.php` | 🔗 | `Cap::TASKS_FORM_ANSWERS`, an everyday action with `restrict => null` (always restricted) |
| `api/tasks/forms.php` | 🔌 | GET the task's forms / the fill data; POST add, update, remove, draft, submit |
| `api/forms/get_submissions.php`, `get_collection_submissions.php`, `api/v1/resources/forms.php` | 🔌 | Company scope on every list and single read of submissions |
| `api/tasks/get_settings.php`, `save_settings.php`, `tasks/settings/index.php` | 🔌🖥️ | `tasks_forms_enabled` |
| `assets/js/tasks.js` (v58), `assets/css/tasks.css` (v49) | 🖥️ | `#taskFormsSection`: `loadTaskForms()`, `renderTaskForms()`, `postTaskForm()`, `openTaskForm()`; history labels; the BroadcastChannel listener |
| `forms/fill.php` | 🖥️ | `?task_form=N`: the shared draft, `showTaskConflict()`, the client reference, the banner |
| `tasks/help.php`, `lang/en/tasks.php` (`forms.*`, `help.forms_*`, `history.form_*`, `evidence.form_*`) | 🖥️ | Help and strings |
| `tests/task-forms.php` | 🧪 | 57 assertions, below |

---

## 2. The data

```sql
task_forms (id, task_id, form_id, title, is_required, requirement_mode ENUM('warn','block'),
            submission_id, draft_json, draft_by_id, draft_by_name, draft_datetime,
            revision, sort_order, added_by_id, added_datetime, is_demo)

form_submissions + task_id, tenant_id, client_reference, superseded_by_id
```

- **One row per form per occurrence.** `form_id` is the exact form **version** the occurrence is filled on: `add()` and `copyForOccurrence()` resolve the newest version in the chain (`newestVersion()`), because `submitForm()` accepts any active version and an older one can still be active.
- **`submission_id` is the submission that currently meets it.** A correction is a new submission; the old one gets `superseded_by_id` and keeps its `task_id`, so the record shows both.
- **🔴 No foreign keys** on `task_forms`, and the new submission columns have none either - the same rule as the #181 tables: a cascade would delete the evidence with the thing it is evidence about.
- **`tenant_id` on the submission** is the task's company when it was submitted. Forms are install-wide, so without it the Forms module could not scope the submission (section 6).
- **The draft lives on the requirement**, not in `form_drafts`: that table's key is one draft *per person* per form version, and decision 3 is one draft *per occurrence*, shared.

---

## 3. Two people at once: `revision`

Every write to a requirement's draft or submission is **conditional on the revision the writer last read**:

```php
// TaskForms::saveDraft()
$up = $conn->prepare("UPDATE task_forms SET draft_json = ?, ..., revision = revision + 1
                       WHERE id = ? AND revision = ?");
$up->execute([..., $taskFormId, $revision]);
if ($up->rowCount() !== 1) throw self::conflict($conn, $taskFormId);
```

> 🔴 **TRAP: the conditional UPDATE *is* the check.** Reading the revision, comparing, then writing would let two saves both pass the comparison. Never split it.

`TaskFormConflict` (a `ServiceError`, code `task_form_conflict`) carries `detail`: the current revision, who saved, when, whether it was a draft or a submission, and their draft answers. `api/tasks/forms.php` returns it as `conflict`; `fill.php`'s `showTaskConflict()` keeps the analyst's answers on screen and offers **Theirs** (reload) or **Mine** (repeat the last action from the revision just shown).

## 4. Submitting: one transaction, and the retry key

`TaskForms::submit()`:

1. **Retry first.** If a submission with this task and `client_reference` exists, return it (`replayed: true`) - before any other check, so a retry after a success never fails on, say, the revision having moved.
2. Guards: Tasks write, the task visible, the #181 completed-checklist lock, and Forms write access (`mayFill()`).
3. `FormsService::submitForm($conn, $ctx, $formId, $data, null, $link)` with `$link = ['task_id', 'tenant_id', 'client_reference', 'within']`. `submitForm()` writes the three columns, and calls **`within($conn, $submissionId)` before its own commit**. `within` does the conditional `UPDATE task_forms ... WHERE revision = ?` and marks the previous submission superseded. If the revision moved, it throws `TaskFormConflict` - and `submitForm()`'s own catch rolls the **submission** back with it.
4. History: `form_submitted` or `form_replaced`.

> 🔴 **TRAP: `submitForm()` opens its own transaction.** Wrapping it in an outer one throws ("already in a transaction"). That is why the link is a callback run inside it, not code around it.

Validation is untouched: required fields, conditional visibility, formats, options, lookups and grids are all `submitForm()`'s. Workflow events and the form's own *when submitted* actions run as they always do, with `task.id` added to the payload.

## 5. The one completion gate

`ChecklistsService::taskCompletionCheck()` now returns outstanding required forms beside outstanding mandatory steps (grouped under *Forms not submitted*), each `warn` or `block` through `effectiveClosureMode()` - so the company's *block all* floor applies. Nothing else changed: `assertTaskCompletionAllowed()` is still called before the status is written by `updateTask`, `moveTask`, `api/tasks/reorder.php` and `api/tasks/toggle_subtask.php`, and so by the REST API. `recordTaskCompletionOverride()` records forms completed without in the same `task_audit` row, which the #181 report reads as an exception.

> ⚠️ The window's `confirmChecklistCompletionById()` used to return early when `data.enabled` was false. `enabled` is the **checklist** switch, so with checklists off and forms on, the window skipped the warning entirely - the server still refused, but with no list first. It now only needs `success`.

Skipping an occurrence is still not gated (#181).

## 6. Who may read and fill

```php
TaskForms::mayReadAnswers($conn, $analystId)
    = analystModuleLevel(..., 'forms') !== null        // any Forms access
   || analystMayAct(..., Cap::TASKS_FORM_ANSWERS);     // or the narrow permission
```

Callers must have checked the task is visible first. One function, used by `forTask()` (the window), `TaskEvidence::report()` (screen and print) and so the CSV. The history shows form **names** only, never answers, so it needs no check.

`Cap::TASKS_FORM_ANSWERS` is an everyday action with `restrict => null` - **always restricted**: it bites from the moment it exists, so nobody gains it on upgrade. Administrators have it as they have every capability.

**Filling** needs `analystCanWriteModule('forms')` (`mayFill()`), checked in the service and by `fill.php` itself.

**The Forms module's lists** use `TaskForms::submissionScopeSql($conn, $companyScope, 's')`: `(s.task_id IS NULL OR COALESCE(s.tenant_id, <default>) IN (<scope>))`, or `1=1` for an all-companies scope or before Database Verification. Applied in `get_submissions.php`, `collectionSubmissions()`, and the REST API's list and single read.

## 7. Repeats, deleting, the frozen record

- `TaskRecurrence::createOccurrence()` calls `TaskForms::copyForOccurrence()` after the checklist copy: requirement, mode and order - **never** the submission or draft - on the newest form version at that moment.
- `TasksService::deleteTask()` calls `TaskForms::deleteForTasks()`. The submissions stay, still pointing at the task id.
- `TaskHistory::snapshot()` adds `forms`: requirements and every submission for the task (superseded included) with answers **and labels**, so a removed occurrence reads after its form is gone.
- `FormsService::assertNotTaskEvidence()` refuses `deleteSubmission()` for a task-linked submission and `deleteForm()` for a form with task-linked submissions or still required by a task (code `task_evidence`).

## 8. Before Database Verification

`TaskForms::columnsReady()` (cached) checks the new columns and table exist. Every reader that names them asks it first - a list that fails reads as "no submissions". `outstanding()` and `copyForOccurrence()` also swallow errors, so completing a task never starts failing on a part-upgraded install.

## 9. Traps

- **The conditional UPDATE is the check** (section 3).
- **`submitForm()` owns its transaction** (section 4).
- **`enabled` in the checklist check is the checklist switch** (section 5).
- **A new reader of `form_submissions` must apply `submissionScopeSql()`**, or a task's answers leak across companies through the Forms module.
- **A new place that shows answers must call `mayReadAnswers()`** - the rule is the same everywhere by being one function.
- **Tests must delete what they made directly**: `deleteSubmission()` and `deleteForm()` now refuse task evidence, so `tests/task-forms.php` tidies with SQL - history by task id and recurrence id included.

## 10. Tests

`php tests/task-forms.php [base-url]` - 57 assertions on a ZZ-TF form and tasks: the switch; newest version on add; block / warn / optional through the gate; the draft revision race and the conflict's detail; a stale submit leaving no submission; validation; linking; the retry key; correction and supersession; delete refusals with an ordinary-submission control; the repeat copy; the snapshot; delete; company scope with a control; the read rule (an analyst without Forms or the permission, when one exists); the #181 lock; the evidence report for both kinds of viewer; and over HTTP the endpoint, the conflict, and the form answers CSV. Also run: `task-evidence`, `task-read-only`, `module-access-coverage`, `task-recurrence-*`, `form-drafts`, `form-audiences`, `document-permissions`, `web-exposure-guard`.

---

## Related

- [Forms on tasks](Forms-on-Tasks) · [Task work view - design](Task-Work-View-Design)
- [Repeating task evidence - Developer Guide](Repeating-Task-Evidence-Developer-Guide) · [Checklists on tasks - Developer Guide](Checklists-on-Tasks-Developer-Guide)
- [Form designer - Developer Guide](Form-Designer-Developer-Guide) · [Module access - Developer Guide](Module-Access-Developer-Guide)
