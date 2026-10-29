# Starters & leavers

**Folder**: `starters/` · **Colour**: Golden brown `#a16207` · New in 4.6.0

**Everything that has to happen when someone joins, moves or leaves - on the right days, by the right teams - from one case.**

A new starter needs an account, a laptop, a phone and access to the right systems before their first day. A leaver needs all of it taken back on their last. Each job belongs to a different team and has its own deadline, and the usual way of keeping track - an email to five people and a spreadsheet - loses something every time.

Starters & leavers is built from the modules you already use. The work is **tasks** in Tasks, kit is **custody** in Assets, the person is the one in **Users**, and anything automatic is a **workflow**. Nothing is kept twice, so everything those modules already do - notifications, checklists, history, the handover document - works here as well. (How it is built: [Starters & leavers - Developer Guide](Starters-and-Leavers-Developer-Guide).)

---

## The pages

| Page | What it shows |
|---|---|
| **Cases** | Every case in the companies you can see: the person, starter / mover / leaver, the date (and how soon), the template, a progress bar, the owner and the status. Filter by kind and status, search by name or email. Open cases come first, soonest date first. |
| **A case** | The person and the date, then its **steps** (each a task, with who has it and when it is due), **kit** (from Assets), the **account** (for a leaver), **documents** and the **history**. |
| **Settings → Templates** | What should happen for each kind of change. |
| **Help** | The in-app guide. |

## Opening a case

**New** asks:

1. **What is happening?** - a **starter** (someone joining), a **mover** (a new role, team or office) or a **leaver**.
2. **Who?** - a starter can be somebody **not in Users yet**: give their name and, if you know it, their email and job title. Movers and leavers are always somebody **already in Users**, found by name or email.
3. **The date** - the first day, the move date or the last day.
4. **Owner** - who looks after the case (you, by default).
5. **Template** - the steps to add (see below). **None** opens just the case.

The case itself becomes a task, due on the date, called something like *Leaver: Jane Smith (31 Oct 2026)*. Each step of the template becomes a **subtask** of it, given to the step's team or analyst and due its number of days from the date. So the work is on the Tasks board for the people doing it, with Tasks' own notifications, and the case reads its progress straight back - close a step in Tasks and it is ticked on the case.

If a step cannot be added (a team that has since been deleted, say), the case is still opened with the others, and its history says which step failed and why.

## Templates

**Settings → Templates** (permission: *Manage templates*). A template is for one kind - starters, movers or leavers - and lists its steps:

| Column | Meaning |
|---|---|
| **Step** | What has to happen - "Order a laptop", "Disable the account". |
| **Team** / **Analyst** | Who it goes to. Either, both or neither. |
| **Days** | When it is due, from the case's date: **-5** is five days before, **0** is on the day, **2** is two days after. |
| **Checklist** | A [checklist](Checklists-and-SOPs) from Tasks, attached to the step's task - for a step with several parts, like building a laptop. |

Changing a template never changes cases already opened from it - their tasks are already made. Switch a template **off** to stop offering it without deleting it.

## Kit

Once a case is linked to a person, **Kit** lists everything they hold in Assets.

- **Issue** - find an asset by name, model or serial and give it to them.
- **Recover** - take one back, and optionally set its status at the same time: *In stock*, *Awaiting wipe*, or a status ticked **Retired**, which [retires the asset](Assets#retired-assets-450) with the date as anywhere else.
- **Handover** - the Assets [handover document](Asset-Handover) for the person, listing what they hold, ready to print and sign.

Both Issue and Recover are the same custody change Assets makes, so each asset's history, the `asset.assigned` / `asset.unassigned` events and any workflow listening for them all see it. Kit needs access to **Assets** as well as to Starters & leavers.

A starter added to Users after their case was opened: on the case, **Person → Link** joins them up, and Kit appears.

## Leaving

On a leaver's case, **Account → Left** switches the person off in Users - exactly what the person screen does - with the date. Their tickets, assets and history stay as they are.

A person **kept up to date from a directory** (LDAP, Entra, CardDAV) is not switched off here: the next sync would switch them straight back on. The case says so; disable them in the directory and the sync marks them as left.

## Done and cancelled

**Done** closes the case, **Cancel** shelves it, **Reopen** brings it back. None of them touches the tasks: a step still open is somebody's work, and closing it quietly would hide that. Done asks first, and says how many steps are still open.

Anyone working on a case can mark it done. Cancelling and reopening are for the case's **owner** or somebody with **Manage Starters & leavers**.

## Workflows

Two [Workflow](Workflows) triggers:

| Trigger | Fires when |
|---|---|
| **A starter, mover or leaver case is opened** (`jml.case_created`) | A case is created - after its steps are in Tasks. |
| **A starter, mover or leaver case is marked done** (`jml.case_completed`) | **Done** is chosen. |

Both carry `jml_case.id`, `kind`, `person_name`, `person_email`, `user_id`, `effective_date`, `status`, `template_name` and `parent_task_id`, so a workflow can check the kind or the template first - *"if a leaver, email HR and post in #it-ops"*. Each step is an ordinary task, so the **task** triggers fire for them too.

## On a person's page

[People](People) shows a **Joining, moving and leaving** section on a person's page: each of their cases with its date, status and how many steps are done.

## Companies

A case belongs to the person's company; a starter not yet in Users belongs to the company you are working in. Analysts see the cases of the companies they can see - a case in another company reads as not found. Templates are shared by every company.

## Permissions

| What | Needs |
|---|---|
| See, open and work on cases | Access to the **Starters & leavers** module |
| Issue and recover kit | ...and access to **Assets** |
| Change templates | **Manage templates** (`starters.templates`) |
| Cancel or reopen any case | **Manage Starters & leavers** (`starters.manage`), which also covers templates - or be the case's owner |

When an analyst leaves, the [analyst-leaving tool](Analysts-Leaving) lists the open cases they own and hands them on with the rest of their work.

## Feature Bingo

Four cards: a template with steps, a first case, a step with a checklist, and a workflow on a Starters & leavers trigger.
