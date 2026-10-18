# Recurring task evidence - design (#181)

> **Status: proposal - nothing here is built yet.** This page sets out what I plan to build for [issue #181](https://github.com/edmozley/freeitsm/issues/181), and why, written before any code so the approach can be checked first. Comments on the issue are welcome. The open decisions are in [section 7](#7-open-decisions).

**The request**, from [issue #181](https://github.com/edmozley/freeitsm/issues/181) (raised by @Dr4inder):

> *"For internal reviews and external audits, individual completed tasks do not provide the complete picture. Users also need to establish which executions were expected, whether they occurred on time, who performed the work, what results were recorded and which exceptions remain unresolved."*

## In plain words

It is about **repeating tasks** in the Tasks module, and the **checklists** that can be attached to them.

Take a task **"Check the backups restore"**, set to repeat on the 1st of every month, with a checklist: *restore a test file*, *compare the checksum*, *record the result*. Every month FreeITSM creates a new copy, somebody works through the checklist and marks it done.

An auditor then asks: **"Show me this check was done every month this year."**

Today the answer is to open twelve tasks one by one - and even then you cannot see that **March was never created**, that **June was done ten days late**, that in **August the task was ticked done although the restore failed**, or that **somebody edited the checklist in September**.

The request is for **one page per repeating task** that lists every occurrence that *should* have happened in a period, what actually happened to each, the gaps and the exceptions - printable to PDF and exportable as CSV, and never rewritten by later changes to the series or its checklist.

---

## 1. The principle: record first, then report

A report can only show what was recorded. So most of this work is **quiet record-keeping** underneath the tasks that already exist - who completed a task, when it was reopened, what each checklist step said - and only then a report that reads it.

Two consequences, stated up front:

- **History starts on the day this ships.** Some of what an auditor wants was never recorded (section 2). The report will say **"not recorded"** for it rather than guess - which is exactly what the issue asks: *"Historical information that was never recorded should be marked as unavailable rather than reconstructed as fact."*
- **Recording should ship first and on its own**, before the report, so that the history is already accumulating by the time the report exists (section 6).

Nothing about how anybody uses Tasks today changes unless they choose it. The one behaviour change that is not invisible - what happens when you delete an occurrence, or untick a step on a finished task - is a decision for section 7.

---

## 2. What FreeITSM records today

Mapped from the code (3.9.0), not from memory:

| The report needs | Today | Verdict |
|---|---|---|
| Every occurrence in a series | `tasks.recurrence_id` links them | ✅ Have it |
| When each was **created** | `created_datetime` (UTC) | ✅ Have it - shows late catch-up |
| The date it was **scheduled** for | Only `due_date`, which can be edited afterwards, and the original is not kept | ⚠️ From now on |
| When it was **completed** | `completed_datetime` - but cleared if the task is reopened | ⚠️ Partly |
| **Who** completed it | Not recorded anywhere | ❌ From now on |
| Status changes, reopening, due-date and assignee changes | Workflow events fire, but nothing is kept | ❌ From now on |
| **Checklist step results**, who and when | Each step keeps who ticked it and when - **until it is unticked, which wipes all three** | ⚠️ Current state only |
| Checklist **template** as it was | Saving a template deletes its steps and writes them again; old versions survive only in the copies on tasks | ❌ From now on |
| The **repeat rule** as it was | Overwritten in place; who stopped or changed it is not kept | ❌ From now on |
| A **skipped** occurrence | No such thing: the nearest is the *Cancelled* status | ❌ New |
| A **deleted** occurrence | Hard-deleted with its comments, time, checklists and history | ❌ From now on |
| Comments, time, attached documents | Kept, with author and time | ✅ Have it |
| A task's existing history (`task_audit`) | Written in three places, **shown nowhere** | ✅ Have it, unread |

**Can never be reconstructed for the past:** who completed any existing task; earlier completion times of reopened tasks; status, due-date and assignee changes made in the app; previous versions of rules and checklist templates; deleted occurrences. The report labels these honestly.

---

## 3. The proposal, in seven parts

### Part A - A task keeps its history

A new append-only **`task_events`** table: one row per thing that happened to a task, with **who** (an analyst, or *the system* for the scheduler), **when** (UTC), **what**, and the **before and after** values. Rows are never edited or deleted. Written inside the same database transaction as the change itself, in the one place every change already goes through (`TasksService`), so the board, the task window, the calendar, the REST API and the scheduler cannot disagree.

Events recorded:

| Event | Detail kept |
|---|---|
| Created | by a person, or by the repeat: **after completion**, **on schedule**, or **catch-up** |
| Status changed | from / to, and whether that means completed or reopened |
| Completed | **by whom** - the column that does not exist today |
| Reopened | the completion it undid is kept, not erased |
| Due date / start date changed | from / to |
| Assigned (analyst or team) | from / to |
| Skipped | reason (Part D) |
| Checklist attached / removed | which checklist, which template version |
| Evidence exported | Part F |

The existing `task_audit` rows (company moves, checklist overrides, calendar-sync changes) are shown alongside, so nothing already recorded is lost.

**Also new on each occurrence:** `scheduled_date` - the date the repeat created it for, set once and never edited. `due_date` stays editable as it is today. This is what lets the report tell *"scheduled for 1 March, moved to 8 March, done on 7 March"* from *"due 8 March, done 7 March"*.

A **History** tab on the task window shows these events. That also fixes the help text, which already promises that some changes are *"recorded in the task's history"* - a history nothing can currently display.

### Part B - A repeat keeps its rule history

Each save of a repeat writes a **version** of the rule (a JSON snapshot, who, when), and stopping, resuming and finishing are events with a cause: **stopped by a person**, **resumed by a person**, or **finished automatically** (end date or count reached).

That is what lets the report work out which dates were *expected* under the rule that applied at the time, and show a stopped period as **stopped**, not as missing.

There is no separate "pause" today - stopping and later saving the repeat again is the pause. I propose keeping that, and simply recording it.

### Part C - Checklist results become evidence

1. **Step history.** Every tick, untick and recorded value is a row in a new append-only step-history table: who, when, before and after. Unticking no longer erases who ticked it - the history keeps it.
2. **Results, not just ticks** *(optional per step)*. A template step can ask for a **result**: *Pass*, *Fail*, *Not applicable* - and *Fail* asks for a short **exception note**. This is the issue's point that *"completing a task should not imply that the underlying control had a successful result"*: the task can be done while a step records a failed restore, and the report shows it as an **exception**. Steps that do not ask for a result keep working exactly as now.
3. **Template versions.** Saving a template keeps the previous version instead of overwriting it, and each checklist on a task records **which version** it was copied from. The report shows the procedure as it stood for that occurrence.
4. **After a task is complete**, its checklist is evidence. Changing a step afterwards is either refused until the task is reopened, or allowed and recorded as a post-completion change - a decision for section 7.

### Part D - Skipping and removing occurrences

- **Skip** - a new action on an occurrence of a repeat: *"Skip this one"*, with a **reason**. It closes the occurrence as skipped (recorded as such, not just *Cancelled*), and in a repeat set to *after completion* it still creates the next one, as completing does today. The report shows it as **skipped, with the reason** - distinct from late, missing or done.
- **Deleting an occurrence** must not make it vanish from the record (acceptance criterion 7). Either deletion keeps a **tombstone** - the occurrence's number, dates and who deleted it - or occurrences in a series cannot be deleted at all and are skipped instead. A decision for section 7.

### Part E - The series report

Opened from a repeating task (the repeat section of the task window: **Execution history**), for a chosen period of **scheduled** dates.

**One row per expected occurrence**, each with: its scheduled date; any later due date; the task's number and current status; when it was created and when completed (local time, with UTC in the export); who it was assigned to and who completed it; the checklist results and exceptions; and an **outcome**:

| Outcome | Means |
|---|---|
| **On time** | completed on or before its due date |
| **Late** | completed after its due date |
| **Overdue** | not completed, and its due date has passed |
| **Open** | not completed, and not yet due |
| **Skipped** | skipped, with the reason |
| **Missing** | expected under the rule, but never created |
| **Removed** | created, then deleted (Part D) |
| **Created late** | a flag beside any of the above: the scheduler created it after its start date (a catch-up). It never makes the work look on time. |
| **Not recorded** | the history needed predates this feature |

"On time" compares the completion time **in the install's time zone** with the due date, because due dates are plain calendar days - a task completed at 00:30 on the 2nd in London was not completed on the 1st.

**The two kinds of repeat stay distinct**, as the issue asks:

- **On a fixed schedule**: expected dates come from the rule (and its versions), so a date with no occurrence is **missing**. Working this out **creates nothing** - viewing or exporting the report never generates a task (criterion 2).
- **After completion**: the next date only exists once the previous one is done, so there is no calendar to be missing from. The report lists the occurrences that exist and shows the **gap between one completion and the next**, without inventing missing rows.

A summary line at the top: *expected 12, on time 9, late 1, skipped 1, missing 1, exceptions 2*.

### Part F - Evidence and export

- **Print** - a server-rendered page built the same way as Change Management's *Export evidence* (3.8.0): the series and its rule as it stood, the summary, every occurrence with its checklist results and history, and references to attachments (name, size, who and when, and the file's sha256), comments and linked tickets, changes and follow-up tasks. **Times are labelled** with the time zone; the page states the period, the time zone and when it was produced, and the browser's *Print → Save as PDF* gives the PDF.
- **CSV** - three files with stable ids that join: **occurrences** (one row per expected occurrence, with series id, task id and outcome), **checklist results** (one row per step per occurrence, with task id), and **evidence** (one row per attachment, comment or link, with task id). UTF-8 with a BOM so Excel reads it, as the other exports do.
- **Every export is recorded** on the series' history - who, when, which period - as Change Management's evidence export is.
- **The viewer's permissions apply** to both: an occurrence in a company they cannot see is not listed, and a linked ticket they cannot open is named by number only.

### Part G - Read-only access for reviewers

Tasks gains the **Read only** module access that Change Management and Forms received in 3.8.0 (#180): an *Auditors* team can open Tasks, read every history and run the report and exports, and change nothing. Every write in Tasks and in task checklists then refuses a read-only user, enforced in the services as well as on the screens, with the same coverage test that keeps Change Management honest.

---

## 4. The issue's acceptance criteria

| # | Criterion | Where |
|---|---|---|
| 1 | Open the history from a series, choose a period by scheduled date | Part E |
| 2 | An expected but never-created occurrence is a gap; viewing creates nothing | Part E (fixed schedule) |
| 3 | Late creation and late completion are distinguishable; completion-based repeats keep their semantics | Parts A, E |
| 4 | Rule changes, pauses and template edits preserve earlier occurrences | Parts B, C |
| 5 | Checklist results show who and when; missing attribution is labelled | Parts C, E (*not recorded*) |
| 6 | Authorised users export occurrences, results, exceptions and evidence | Parts F, G |
| 7 | Archived, cancelled or removed occurrences do not disappear | Parts D, E |

---

## 5. Other things I found while mapping it

Not part of the request, but they would undermine the report, so they are fixed first:

- **Reopening and completing a task again creates a second next occurrence** in a repeat set to *after completion*. Only one should exist.
- **An occurrence the scheduler creates says it was created by the person who created the original task.** It should say it was created by the repeat.
- **The repeat counts "today" in UTC** rather than in the install's time zone, so completing a task just after midnight in summer can date the next one from the day before.
- **Deleting a task leaves its document links behind**, pointing at nothing.
- **The repeat's preview** only knows about occurrences whose due date was never moved.
- The REST API's notes for Tasks say tasks have no company and no history; both exist.

---

## 6. The order to build it in

Each phase is useful on its own and can ship in its own release:

1. **Record** - Part A (history and `scheduled_date`), Part B (rule versions) and the fixes in section 5. Nothing visible except the **History** tab. Ships first, so history starts accumulating.
2. **Checklist evidence** - Part C: step history, optional results and exceptions, template versions, and the after-completion rule.
3. **Skip and remove** - Part D.
4. **The report and exports** - Parts E and F.
5. **Read only** - Part G.

---

## 7. Open decisions

| # | Decision | My recommendation |
|---|---|---|
| 1 | After a task is complete, may its checklist still be changed? | **Allowed, but recorded** as a post-completion change and flagged in the report. Refusing outright would stop somebody correcting a genuine typo; recording keeps the evidence honest either way. A setting could make it *refused* for teams that want that. |
| 2 | Deleting an occurrence of a repeat | **Keep a tombstone** (number, dates, who deleted it, when) and show it as *Removed*. Blocking deletion entirely would surprise people who create a test occurrence by mistake. |
| 3 | Step results (Pass / Fail / Not applicable) | **Opt-in per template step**, so every existing checklist keeps working unchanged. |
| 4 | Who may run the report and exports | **Anyone who can see the series**, as with Change Management's evidence export, plus Read only for reviewers (Part G). No new permission unless asked for. |
| 5 | Where the report lives | **From the task** (the repeat section), as the issue asks. A list of all repeating series to pick from could come later. |
| 6 | History for ordinary, non-repeating tasks | **Yes** - Part A records it for every task, since the History tab and the record are the same work either way. |

---

## 8. Deliberately out of scope

As the issue itself says: no approval chains on tasks, no separate compliance module, and nothing that **certifies** a control was effective - the report shows what was recorded, and an exception is shown as an exception. Report Packs blocks for this report are not part of it.

---

## Related pages

- [Recurring tasks](Recurring-Tasks) · [Recurring tasks - Developer Guide](Recurring-Tasks-Developer-Guide)
- [Checklists and SOPs](Checklists-and-SOPs) · [Checklists on tasks - Developer Guide](Checklists-on-Tasks-Developer-Guide)
- [Approvals and evidence - design (#180)](Approvals-and-Evidence-Design) - the evidence export and Read only access this builds on
- [Tasks](Tasks)
