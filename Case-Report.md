# 📄 Case reports - a ticket and its work as one PDF

When a reviewer or an auditor asks how a case was handled, the answer is spread across FreeITSM: the ticket and its emails, the notes, the tasks that did the work, their checklist results and form answers, and the files attached along the way. A case report puts all of it in one printable document, so nobody has to copy it out by hand.

It is a copy of the record, not a write-up of it. Nothing is reworded, summarised or generated - what was stored is what prints - and the ticket and its tasks in FreeITSM remain the authoritative record.

Requested by @Dr4inder in [#204](https://github.com/edmozley/freeitsm/issues/204).

---

## Making one

**From a ticket:** open the ticket and choose **Export** in its toolbar (it moves under **More** when the reading pane is narrow). The report opens in a new tab with the ticket and every task linked to it.

**From a task on its own** - work with no ticket behind it: open the task and click the **document** button at the top of the task window. The report covers the task and its subtasks.

The report opens as a page of paper beside a panel of choices. Tick the sections you want - the page redraws as you tick - then press **Print** (in the panel or the banner) and choose **Save as PDF**. Changing the ticks records nothing; printing is recorded on the ticket's activity trail (or the task's history) with who printed it and what it covered.

### Layout

| Choice | What it does |
|---|---|
| **Cover page** (on) | A first page with your logo, the ticket's title, reference and status, a few key facts, and who produced the report, when, and what it covers |
| **Contents page** (on) | The numbered sections, with each task listed under *Work performed*. In the saved PDF every entry is a link to its section |
| **Start each section on a new page** (off) | A page break before every section |
| **Header and page numbers** (on) | The report's reference at the top of each page, *Page 3 of 12* and the production time at the bottom, and CONFIDENTIAL on a confidential ticket |

In the print dialog, **untick the browser's own Headers and footers** - the report prints its own. The header, footer and page numbers need a current Chrome or Edge; other browsers print the report without them. The contents page lists sections without page numbers, because no browser can print those yet - the entries are links instead.

---

## What goes in

| Section | What it holds |
|---|---|
| **Overview** (always) | Reference, subject, status, priority, type and category, department and team, who it is assigned to, the requester, company, sensitivity, when it was created, last updated and closed, scheduled work, the custom fields that have a value, linked assets and configuration items, and related tickets |
| **Conversation** | Every message on the ticket, oldest first, as received or sent - quoted earlier messages inside them are kept |
| **Notes** | Notes shown to the requester; internal notes only when you tick them in |
| **Ticket checklists** | Each step as it stands now |
| **Work performed** | Each linked task with its subtasks: who it was assigned to, dates, the description, checklist results (pass, fail, not applicable, with exception notes), form answers, the procedures followed and the version used, follow-ups and comments |
| **History** | The ticket's activity trail and each task's history, including every change to a checklist step and whether it was made after the task was completed |
| **Evidence index** | Documents and links attached to the ticket, its notes and its tasks - with who added them, when, and the SHA-256 fingerprint FreeITSM recorded - and the files that came in with emails |

---

## What it will not do

- **It does not include the files themselves.** The evidence index records that a file or link was attached; its contents are not part of the report, and the report says so.
- **It does not show pictures inside emails.** A picture embedded in a message can load from somebody else's server when the page opens, so messages are printed as text and formatting only. Attached files are still listed.
- **It does not invent history.** Only what FreeITSM recorded at the time is shown. A change made before history was kept does not appear, and ticket checklists show each step as it is now because their earlier changes were never recorded.
- **It does not include internal notes unless you ask.** They are for colleagues, and a report usually leaves the team.

---

## Who sees what

A case report only ever shows what the person printing it may see on screen, checked part by part:

- the ticket by its company, each task by **Tasks** access and its company
- linked assets only with access to **Assets**, configuration items only with access to the **CMDB**
- documents by the same rule as the Documents panel
- form answers only with access to **Forms** or the *Read form answers on tasks* permission

Anything left out for that reason is **counted, not named** - "2 linked tasks are not included because you do not have access to them" - because a title, a file name or a link can give away as much as the record it points at.

If a section cannot be read when the report is produced, the report says so in red rather than printing it as empty: "could not be read" and "there was nothing" never look the same.

---

## Times

Every time is shown in the install's time zone, which the report states at the top - so a printed page means the same to every reader, wherever they are. A due date is a calendar day and is not converted. Scheduled work is shown as it was entered.

---

## See also

- [Case reports - Developer Guide](Case-Report-Developer-Guide)
- [Repeating task evidence](Repeating-Task-Evidence) - the evidence report for a repeating task
- [Approvals and evidence - design (#180)](Approvals-and-Evidence-Design) - the evidence export for a change
