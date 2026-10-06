# 🚀 Projects

Plan and run the bigger pieces of IT work - an office move, a laptop refresh, a mail migration - on top of the tasks you already have, and see at a glance whether each one is on track.

New in **3.2.0**. For how it is built, see the [Projects developer guide](Projects-Developer-Guide).

---

## What it does, in one screen

| | |
|---|---|
| 🗂️ **Portfolio** | Every project as a card in its own colour and icon, with a ring that shows how much is done and whether it is on track. Views for the questions people ask - *what is live, what do I lead, what needs attention*. |
| 📋 **A plan** | Phases, stages or sprints, each a lane of tasks with its own dates, status and progress. Add tasks in place, drag them between lanes. |
| ✅ **Real tasks** | Project work is ordinary tasks. They show on the Tasks board for the people doing them, with a project chip on the card. |
| 🚦 **Health worked out for you** | On track, At risk or Off track, from overdue work and the target date - or set by hand with a line saying why. |
| 🔀 **Your way of working** | Simple, Staged (PRINCE2-style) or Agile - and you can change your mind halfway through without losing anything. |
| 🔗 **Connections** | Link a project to the equipment, changes, tickets, contracts, configuration items and knowledge articles it touches. |
| 🕓 **History** | Every change to a project, who made it and when. |

---

## Who can use it

Projects is a module like any other. An analyst whose module access is unrestricted sees it in the waffle menu straight away; one with a restricted list needs **Projects** ticked in [Module Access](Module-Access-Control). Anyone who can open Projects can create, edit and delete projects in the companies they can see.

---

## The portfolio

Projects opens on the **Portfolio**: one card per project. Each card shows:

- the project's colour band, icon, reference (**PRJ-0042**) and status;
- its name and goal;
- the **ring** - the arc is the share of its tasks that are done, the colour is its health;
- **Now:** the phase in progress, if there is one;
- who leads it, the target date ("Due in 12 days", "3 days late", "Finished ...") and, on an install with more than one company, the company;
- how many tasks are done, how many are overdue, and a progress bar.

### Views

The views on the left filter the cards. The number beside each is how many projects it holds.

| View | Shows |
|---|---|
| **Live projects** | Proposed, Active and On hold |
| **Led by me** | Live projects where you are the project manager |
| **Need attention** | Live projects whose health is At risk or Off track |
| **Proposed** / **On hold** | Just that status |
| **Finished** | Closed and Cancelled |
| **Everything** | All of them |

The view you last picked is remembered in your browser. **Search** narrows whichever view is open, by name, goal, summary, reference, project manager or company.

### The tiles

Across the top: **Live projects**, **Need attention**, **Due in 30 days** (live projects whose target date falls in the next 30 days) and **Overdue tasks** (the overdue tasks across all live projects).

### Starting a project

Press **New**. The **New project** dialog asks for:

| Field | Notes |
|---|---|
| **Name** | Required |
| **What does done look like?** | The goal, in one sentence. It is the line everyone comes back to, so it sits under the name on the card and the banner |
| **How you run it** | Simple, Staged or Agile (below) |
| **Project manager** | You, unless you pick someone else |
| **Company** | Only on an install with more than one company, and only when creating. It starts on your active company |
| **Start** / **Target finish** | Optional. The finish cannot be before the start |
| **Summary** | What this is and why it matters |
| **Make it yours** | A colour and an icon for the card. The banner at the top of the dialog shows the result as you choose |

Press **Create** and the new project opens on its Plan tab, with a box ready to type the first task into. A new project starts as **Proposed** with its health worked out automatically.

---

## A project's page

### The banner

The banner carries the project's colour, icon, reference, status, how it is run ("Staged project"), its company (when there is more than one), name and goal. Below that: who leads it, its dates and how far it is from the target. On the right is the health ring, with **Worked out from the plan** or **Set by hand** under the health.

**Edit** opens the same dialog as **New**, with four more fields: **Status**, **Actual finish**, **Health** and, when health is set by hand, **Why?**. Setting a project to **Closed** fills in today as the actual finish if nobody has set one. **Delete** is covered [below](#deleting-a-project).

The page has four tabs: **Overview**, **Plan**, **Connections** and **History**. The tab you are on is kept in the address (`#plan`), so a link can open a project straight onto its plan.

### Overview

- Four tiles: **Progress**, **Open tasks**, **Overdue**, and **Days to target** (or **Days late** once the target has passed).
- **About** - the goal, the summary and, when health is set by hand, the reason given.
- **Happening now** - each phase in progress with its own progress bar.
- **Coming up** - the next six open tasks by due date. Each opens on the Tasks board.
- **Recent activity** - the last six changes, with **See all** for the History tab.
- **Connected to** - one chip per kind of linked record, with a count. A chip opens the Connections tab.

### History

Everything that has changed and who changed it: the project being created, renamed or re-planned, status and health changes, a change of method, phases added, removed, started and finished, and records linked or unlinked.

---

## Building the plan

The **Plan** tab shows each phase (or stage, or sprint) as a lane. A lane shows its name, goal, dates, status (**Planned**, **In progress** or **Done**), "3 of 8 done", and a progress bar. Tasks that are not in a phase yet sit in the last lane, **Not in a phase yet**.

1. Press **+ Add a phase** (or stage, or sprint). Give it a name and, if you like, a goal, dates and a status.
2. Under a lane, press **+ Add a task**. Type what needs doing, pick **Who** and **Due** if you like, and press **Add**. The box stays open so you can add several in a row; **Esc** closes it.
3. Press **Start** on a phase when work begins and **Finish** when it is done.

From then on the ring, the counts and the health keep themselves up to date.

- **Drag** a task onto another lane to move it (on a computer). On a phone, press the arrows button on the task's row and pick the lane from the list.
- **Click** a task to open it on the Tasks board, where it is edited like any other task.
- The **×** at the end of a task row takes it out of the project. The task itself is kept.
- The pencil on a lane edits it; its dialog also has **Delete**. Deleting a phase never deletes its tasks - they move to **Not in a phase yet**.

Finishing a phase, or closing a project, is marked with a short burst of colour and a message. If your computer asks for reduced motion, you get the message only.

---

## Simple, Staged and Agile

How you run a project decides what its time boxes are called and how they behave. Underneath, every project is built the same way, which is what makes it safe to change your mind.

| | Time boxes are called | In progress at once |
|---|---|---|
| **Simple** | Phases | Any number. For most projects, most of the time |
| **Staged** | Stages | One. Each stage is finished before the next starts, in a PRINCE2-style staged approach - for projects that report to a board |
| **Agile** | Sprints | One. For work that changes as you learn |

With Staged or Agile, starting a second stage while one is still in progress is refused: *"Build the network" is still active. Close it before starting another.*

### Changing method halfway through

Change **How you run it** in **Edit**. Nothing is lost:

- **Finished** time boxes keep the name they were run under - a finished stage stays a stage.
- **Open** time boxes (planned or in progress) take the new method's name straight away.
- If the new method allows only one time box in progress, the **earliest** stays in progress and the others go back to **Planned**.
- The change is written to the project's history.

> [!NOTE]
> PRINCE2® is a registered trademark. FreeITSM's Staged method is described in its own words as a PRINCE2-style way of working. It is not an official or certified PRINCE2 product, and none of its text comes from the PRINCE2 manual.

---

## How health is worked out

Unless somebody sets it by hand, a live project's health is worked out from its tasks and its target date **every time it is shown**. Nothing is stored, so it can never go stale after somebody ticks off a task on the Tasks board.

The rules, checked in this order:

| Health | When |
|---|---|
| 🔴 **Off track** | The target finish has passed and work is still open, **or** a quarter or more of the open tasks are overdue |
| 🟠 **At risk** | At least one open task is overdue, **or** the target finish is 14 days away or less and less than three quarters of the tasks are done |
| 🟢 **On track** | None of the above |

- A task is **overdue** when it is not in a closed status and its due date is before today.
- Only **top-level tasks** count. Subtasks belong to their task.
- A project with no tasks is On track.
- **Closed** and **Cancelled** projects have no health; the ring says **Finished**.
- **Proposed** and **On hold** projects do have a health, so a proposal with overdue work shows up under **Need attention**.

**Progress** is the share of the project's top-level tasks that are in a closed status.

To set health yourself, **Edit** the project, choose **On track**, **At risk** or **Off track**, and say why in **Why?**. The reason shows on the Overview. Choose **Work it out for me** to hand it back.

---

## Project tasks are ordinary tasks

A task added to a project is a normal task. It appears on the Tasks board, can be assigned, scheduled, timed, commented on and given subtasks and checklists, and sends the usual assignment email, notification bell and workflow events. One list of work per person, not two.

On the [Tasks](Tasks) board:

- a card that belongs to a project shows a **chip** with the project's name in the project's colour (hover it for the phase);
- the sidebar gains a **Project** filter - **All projects**, **Not in a project**, or one project. It lists the projects the tasks on the board belong to, and is hidden when none do;
- the task window has a **Project** field for top-level tasks. Pick a live project to add the task to it, or **Not in a project** to take it out; **Open** goes to the project's plan, and **Part of** names its phase. Choosing a project here puts the task in **Not in a phase yet** - file it into a phase on the Plan tab.

Analysts who cannot open Projects still see the project's name on the card and in the task window, as plain text.

> [!IMPORTANT]
> **Deleting a project never deletes its tasks.** They stay on the Tasks board and simply stop belonging to a project. Removing a phase works the same way: its tasks stay in the project, just not in a phase.

---

## Connections

The **Connections** tab links a project to the records it touches, from the rest of FreeITSM:

| Kind | For |
|---|---|
| **Equipment** | The laptops, servers and kit the project works on |
| **Changes** | Changes the project raises, with their status |
| **Tickets** | Tickets about the project - including the ones it caused |
| **Contracts** | Supplier contracts the project relies on |
| **Configuration items** | The services and systems in the CMDB it touches |
| **Knowledge** | Runbooks, plans and write-ups |

Type in the box under a kind (**Search to link...**) and pick a result to link it; the list leaves out anything already linked. The **×** on a row unlinks it. Both are written to the project's history. Unlinking never changes the record itself.

The rules:

- You see a kind only if you can open its module. Somebody without Contracts sees no Contracts box at all.
- You see a link only if you can open the record at the other end. A link you cannot see both ends of is left out, not shown as hidden - and you cannot remove it.
- On an install with more than one company, **equipment, changes, tickets and configuration items must belong to the project's own company**. Contracts and knowledge articles are not company records, so they are judged by their own permissions.
- Deleted tickets are never offered or shown.

For now a link shows on the project's page; the linked ticket, change or asset does not list the project yet.

If the tab says to run Database Verification, an administrator needs to run **System → Database Verification** once after upgrading.

---

## Companies

On an install with more than one company, a project belongs to one company - the one it was created in, or the one picked in the **Company** field when creating it. It cannot be moved afterwards.

- You only see projects for the companies you can see. The **All companies** view shows them together.
- A task added on the Plan tab belongs to the project's company.
- A task from another company cannot be put in a project.
- Opening a project from another company by its address shows *This project does not exist, or it belongs to a company you cannot see.*

---

## On a phone

The portfolio's search and views live behind a **Filter** button at the bottom of the screen, which also shows the view you are on. On a project's page, **Back**, **Edit** and **Delete** sit in a bar at the bottom, the tabs swipe sideways, and each task row has a button to move it to another lane. See [Mobile: Projects](Mobile-Friendly-Projects).

---

## Finding a project again

- **Global search** and the [command palette](Command-Palette) (**Ctrl+K** / **⌘K**) find a project by its name, its goal or its reference - `PRJ-0042`, `prj42` or just `42`. They search your active company.
- The [Recent](Recent-Trail) trail remembers the projects you open.

---

## Deleting a project

**Delete** on the banner asks first, and says how many tasks are affected. The project, its phases and its history are deleted, and its connections are removed. **Its tasks are kept** on the Tasks board and no longer belong to a project.

---

## Demo data

The **Tasks and Projects** card on **System → Demo Data** adds three projects alongside the Tasks demo:

- **Move to the Bradford office** - Staged, active, with three stages (one finished, one in progress, one planned);
- **Windows 11 laptop refresh** - Agile, active, with two sprints;
- **Firewall replacement** - Simple, proposed.

Between them they have 14 tasks of their own. They are part of the Tasks demo rather than a module of their own because both put rows in the same tasks table.

---

## Feature Bingo

Three cards light up as the module is used: **Run a project**, **A plan in phases** and **Projects joined to everything else**.

---

## Coming next

Projects is being built in stages. Next come the tools project people know - a RACI matrix, MoSCoW priorities, and a log of risks, issues and decisions - then tolerances for staged projects and project templates. Later, an AI project manager that drafts your status reports for you to check and approve.

---

## Related pages

- [Projects - Developer Guide](Projects-Developer-Guide)
- [Tasks](Tasks)
- [Module Access Control](Module-Access-Control)
- [Command palette](Command-Palette) · [Recent trail](Recent-Trail)
