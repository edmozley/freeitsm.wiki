# 📄 Case reports - a ticket and its work as one PDF

When a reviewer or an auditor asks how a case was handled, the answer is spread across FreeITSM: the ticket and its emails, the notes, the tasks that did the work, their checklist results and form answers, and the files attached along the way. A case report puts all of it in one printable document, so nobody has to copy it out by hand.

It is a copy of the record, not a write-up of it. Nothing is reworded, summarised or generated - what was stored is what prints - and the ticket and its tasks in FreeITSM remain the authoritative record.

Requested by @Dr4inder in [#204](https://github.com/edmozley/freeitsm/issues/204).

---

## 🧭 At a glance

| | |
|---|---|
| **Where** | **Export** in a ticket's toolbar, or the document button in a task's window |
| **Who** | Anyone with access to **Tickets** (for a ticket) or **Tasks** (for a task). It is read-only - making one changes nothing on the record except one history line when it is printed |
| **What you get** | A page in a new tab, laid out as paper, with a panel of choices beside it. **Print -> Save as PDF** makes the file |
| **What it covers** | The ticket, its conversation, notes, checklists, every linked task and subtask, their history, and an index of the evidence |
| **What it leaves out** | Anything you could not open yourself (counted, never named), internal notes unless you tick them in, and the attached files themselves |
| **Best in** | Chrome or Edge - they print the header and page numbers. Any browser prints the content |

---

## 🧪 A worked example

A server was compromised through a vulnerable web plugin. The case ran like this:

- the alert arrived as an email and became ticket **INC-0412**
- the team replied to the reporter twice and added a note for each other
- a task **Isolate and rebuild web01** was linked to the ticket, with a containment checklist. One step, *Rotate service account passwords*, failed first time with an exception note, and was passed the next day
- a subtask **Restore from last clean backup** was done by a second analyst, with the restore log attached as a document
- the ticket was resolved with a root cause in the closure fields

A month later the security lead asks for "everything on INC-0412". Open the ticket, choose **Export**, leave every section ticked, and leave **Internal notes** unticked because the report is going outside the team. Press **Print**, choose **Save as PDF**, and untick the browser's own *Headers and footers*.

The PDF holds a cover page; a contents page linking to each section and to both tasks; the overview with the closure fields; both emails and both replies in order; the shared notes; the containment checklist with the failed step, its exception note and its later pass; the subtask with its restore log listed in the evidence index along with its SHA-256 fingerprint; and the ticket's and each task's history, including who changed each checklist step and when. The internal note is not in it, and the report says *Internal notes are not included (1 left out)* so the reader knows one exists.

The ticket's activity trail now shows a line such as:

> **Case report** - Exported by Sam Patel: conversation, notes, checklists, tasks, history, evidence

---

## 🖱️ Making one

**From a ticket:** open the ticket and choose **Export** in its toolbar (it moves under **More** when the reading pane is narrow). The report opens in a new tab with the ticket and every task linked to it.

**From a task on its own** - work with no ticket behind it: open the task and click the **document** button at the top of the task window. The report covers the task and its subtasks. A task that belongs to a ticket can be reported this way too; the report names its ticket if you may open it.

The report opens as a page of paper beside a panel of choices, under a banner with your logo and a **Print** button.

1. **Tick the sections you want.** The page redraws as you tick. Nothing is recorded while you choose.
2. **Decide on internal notes** (under *Notes*). They are off by default.
3. **Choose the layout** (below).
4. **Print**, from the panel or the banner, and choose **Save as PDF** as the printer.

### Layout

| Choice | What it does |
|---|---|
| **Cover page** (on) | A first page with your logo, the ticket's title, reference and status, a few key facts, and who produced the report, when, and what it covers |
| **Contents page** (on) | The numbered sections, with each task listed under *Work performed*. In the saved PDF every entry is a link to its section |
| **Start each section on a new page** (off) | A page break before every section - easier to read on paper, longer to print |
| **Header and page numbers** (on) | The report's reference at the top of each page, *Page 3 of 12* and the production time at the bottom, and CONFIDENTIAL on a confidential ticket |

The choices are in the page's address, so a report you have set up can be bookmarked and opened again the same way.

### Printing tips

- **Untick the browser's own *Headers and footers*** in the print dialog. Otherwise the browser adds its own date, address and title on top of the report's.
- **Paper size** - the cover fits both A4 and US Letter, so either works.
- **Background graphics** do not need to be ticked - the report asks the browser to keep its own colours.
- **On a phone** the panel moves above the report. Printing from a phone works, but a phone's print dialog offers fewer choices - a desktop is easier for anything you are sending on.

---

## 📚 What goes in

| Section | What it holds |
|---|---|
| **Overview** (always) | Reference, subject, status, priority, type and category, department and team, who it is assigned to, the requester, company, sensitivity, when it was created, last updated and closed, the closure category and resolution, scheduled work, the custom fields that have a value, linked assets and configuration items, and related tickets |
| **Conversation** | Every message on the ticket, oldest first, as received or sent - with who sent it, to whom, and when. Quoted earlier messages inside them are kept |
| **Notes** | Notes shown to the requester; internal notes only when you tick them in |
| **Ticket checklists** | Each step as it stands now |
| **Work performed** | Each linked task with its subtasks: who it was assigned to (an analyst, a team or a supplier), dates, the description, checklist results (pass, fail, not applicable, with exception notes and who completed each step), form answers, the procedures followed and the version used, follow-ups and comments |
| **History** | The ticket's activity trail and each task's history, including every change to a checklist step and whether it was made after the task was completed |
| **Evidence index** | Documents and links attached to the ticket, its notes and its tasks - with who added them, when, and the SHA-256 fingerprint FreeITSM recorded - and the files that came in with emails, with their size |

Sections are numbered in the order above, so "see section 5" means the same thing to everyone holding a copy.

---

## 🔒 Who sees what

A case report only ever shows what the person printing it may see on screen, checked part by part:

- the ticket by its company, each task by **Tasks** access and its company - a subtask is checked on its own, because it can sit in a different company from its parent
- linked assets only with access to **Assets**, configuration items only with access to the **CMDB**
- related tickets only if you could open them
- documents by the same rule as the Documents panel
- form answers only with access to **Forms** or the *Read form answers on tasks* permission

Anything left out for that reason is **counted, not named** - "2 linked tasks are not included because you do not have access to them" - because a title, a file name or a link can give away as much as the record it points at. Someone without **Tasks** access gets the ticket with a line saying its tasks are not included, and cannot make a report for a task on its own.

If a section cannot be read when the report is produced, the report says so in red rather than printing it as empty: "could not be read" and "there was nothing" never look the same.

### Companies

On an install with more than one company, the report shows the ticket's company in the overview. Each linked record is checked against your own company access, so a report made by an analyst who covers one company never names a task, asset or document from another.

### Deleted tickets

A ticket in the bin can still be reported, and the report says at the top that it is in the bin. Its documents are not listed - the Documents panel does not show them for a deleted ticket either - and the report counts them as not included.

---

## 🧾 What is recorded

**Printing** writes one line on the ticket's activity trail (or the task's history for a task on its own): the field is *Case report*, and the value says who printed it and which sections it covered, plus *(with internal notes)* when they were ticked in. That way anyone looking at the ticket later can see that a copy left the system, when, and how much was in it.

**Previewing does not.** Opening the report and changing the ticks records nothing, so trying different choices does not fill the history. If the line cannot be written, the report still prints, with a notice saying the export was not recorded.

---

## 🕐 Times

Every time is shown in the install's time zone, which the report states at the top - so a printed page means the same to every reader, wherever they are. A due date is a calendar day and is not converted. Scheduled work is shown as it was entered.

---

## 🚫 What it will not do

- **It does not include the files themselves.** The evidence index records that a file or link was attached, with its fingerprint; its contents are not part of the report, and the report says so. Hand over the files alongside the PDF if they are needed - the fingerprint proves they are the same ones.
- **It does not show pictures inside emails.** A picture embedded in a message can load from somebody else's server when the page opens, so messages are printed as text and formatting only. Attached files are still listed.
- **It does not invent history.** Only what FreeITSM recorded at the time is shown. A change made before history was kept does not appear, and ticket checklists show each step as it is now because their earlier changes were never recorded (task checklists do keep every change).
- **It does not include internal notes unless you ask.** They are for colleagues, and a report usually leaves the team.
- **It does not trim emails.** The reading pane hides the quoted earlier messages at the foot of a reply; the report keeps them, because trimming would change the record.
- **It goes three levels of subtasks deep.** A task, its subtasks and theirs. Anything deeper is counted, not shown.

---

## ❓ Questions

**Why does it open a page and not download a PDF straight away?**
So that every language prints correctly. A PDF built inside FreeITSM can only use a handful of built-in fonts, and those turn names and messages in many languages - Polish, Ukrainian, every Indian script - into question marks. The browser prints any text it can show on screen, keeps it selectable and searchable, and runs long sections on across pages. It also lets you see exactly what you are about to send before you send it.

**Why are there no page numbers on the contents page?**
No browser can yet print "this section starts on page 7". Each contents entry is a link instead, which works in the saved PDF.

**I don't see a header or page numbers.**
Use a current Chrome or Edge, and make sure **Header and page numbers** is ticked. Other browsers print the report without them. If you see *two* headers, untick the browser's own *Headers and footers*.

**Can I edit it before sending?**
Not in FreeITSM - it is a copy of the record, so what it shows is what was stored. To change what is in it, change the ticks; to change the wording, change the ticket.

**Does it matter whether I use the Print button or Ctrl+P?**
Yes. The report's own **Print** button records the export on the ticket and then opens the print dialog. The browser's Ctrl+P prints the same page but FreeITSM never hears about it, so nothing is recorded. Use the button for anything leaving the team. Each press of the button is recorded, so printing twice shows twice.

**Does making a report change the ticket?**
Only by adding the one *Case report* line to its history when you print. Nothing else is touched.

**Someone else made a report and it has less in it than mine.**
It shows what they could open. Their report counts what it left out, so they can see something is missing even though it is not named.

---

## See also

- [Case reports - Developer Guide](Case-Report-Developer-Guide) - how it is built
- [Repeating task evidence](Repeating-Task-Evidence) - the evidence report for a repeating task
- [Approvals and evidence - design (#180)](Approvals-and-Evidence-Design) - the evidence export for a change
