# ✅ Checklists & SOPs

Write a procedure once, attach it to any ticket, and see at a glance which steps are done.

Some jobs are done the same way every time, and the cost of getting one step wrong is high. A new starter with no mailbox on day one. A leaver whose VPN token is still live a month later. This module holds those procedures as reusable templates and tracks them per ticket, so nothing is finished from memory.

> **Contributed by [Santhosh Srinivasan](https://github.com/srinivasansanthosh).** Designed and built from scratch and offered to the project unprompted — the first whole module FreeITSM has received from the community. It arrived in **2.0.0**, which is why that release is a 2. Developers: see the [Checklists & SOPs — Developer Guide](Checklists-and-SOPs-Developer-Guide).

---

## 🗺️ How it fits together

| | |
|---|---|
| **A template** | A procedure written once — a title, a description, and an ordered list of steps. Lives in **Checklists**. |
| **An attached checklist** | A **copy** of a template's steps, living on one ticket. Ticking a step records who and when, on that ticket only. |
| **A mandatory step** | A step marked as one that must actually happen. FreeITSM can warn — or refuse — when a ticket is closed with one outstanding. |

**Editing a template never changes work already in progress.** An attached checklist is a copy taken at the moment it was attached, so an analyst half way through an onboarding keeps the steps they started with, and every *future* ticket gets the improved procedure.

---

## ✍️ Writing a procedure

**Checklists → New template** opens the editor on its own screen. It is a writing job rather than a dialogue, and it needs the room.

| Field | What it is for |
|---|---|
| **Title** | What the procedure is, as somebody searching would say it. *New starter onboarding*, not *Process 4b*. |
| **Category** | Groups templates on the list and colours their pill. Yours to define, in **Settings → Categories**. |
| **Applies to** | Whether it is offered on tickets, on tasks, or on both. The template's card shows it as a badge: *TICKET*, *TASK* or *TICKET & TASK* (after 6.8.0, PR [#582](Checklist-Badge-And-Report-Card-Titles-PR-Review)). |
| **Description** | When and why to use this one. This is what somebody reads when choosing between two similar procedures. |
| **Keywords** | Comma separated, and the reason a procedure finds its own ticket — see below. |

### Steps

A step is **one thing the analyst does**. If it cannot be answered yes or no, it is two steps: a step reading *set the account up* cannot be ticked off honestly, and a procedure full of those gets ignored.

Each step carries:

- **A title** — what the analyst does.
- **A suggested role** — *IT*, *HR*, *Facilities*. Guidance printed beside the step, **not a permission**: anybody can tick any step. Roles are defined in **Settings → Roles**.
- **Mandatory** — this must be done before the ticket is closed. See [below](#-mandatory-steps-and-closing-a-ticket).
- **Ask for a value** — the step prompts the analyst to type something as they tick it: an asset tag, a serial number, a reference. Set the prompt so it is obvious what is wanted; the answer is stored against that ticket's step and shown beside it.
- **Description** *(optional)* — a line or two shown under the step on the ticket or task: where to look, what good looks like.
- **Ask for a result** *(#181, and on tickets since #271)* — on a task **or a ticket**, the step records **Pass**, **Fail** or **Not applicable** instead of a tick, and **Fail** asks what went wrong. The task or ticket can still be closed with a failed step - the failure is on the record, not hidden: the task's [evidence report](Repeating-Task-Evidence) lists it as an exception, and on a ticket it is noted in the ticket's notes and shown in the case report. A step with no result yet is outstanding, like an unticked one.

**Drag a step by the handle on its left to reorder it.** The numbers renumber themselves. Order is the point of a procedure, so it is worth getting right rather than living with "do step 6 before step 4".

Removing a step asks first and names it. Deleting a template removes its steps with it.

**Every save keeps a version** *(#181)*. The steps are rewritten when you save, but the version before is kept, and every checklist on a task records which version it was copied from - so the evidence for an old task shows the procedure as it stood then.

---

## 🎫 Using one on a ticket

Open a ticket and find the **Checklist** panel.

1. **Attach a checklist** — search by name or keyword and press **Attach**. More than one can be attached to the same ticket. *Without opening the ticket:* right-click it in the inbox and point to **Attach checklist** — best matches first, ones already attached ticked, **Search all checklists…** for the full picker. Right-click a selection to attach one to every selected ticket at once (a ticket that already has it is skipped).
2. **Best match** — if a template's keywords match the ticket, FreeITSM offers it at the top without being asked. *This is what keywords are for*, and it is the difference between a library people use and one they forget exists.
3. **Tick steps off** as you do them. Each tick records who and when; a step set to ask for a value prompts for it.
4. **The ticket history records it.** A note is added each time a step is completed or reopened, so the ticket tells the story on its own — useful months later, and to anybody auditing the work.
5. **Remove** takes a procedure off the ticket. It asks first, because the ticks go with it.

> [!TIP]
> Spend a minute on keywords, and use the words a **requester** would use rather than the words you would — *"cannot get in"*, not *"authentication failure"*. A procedure nobody can find is a procedure nobody follows.

---

## 🔒 Mandatory steps and closing a ticket

A mandatory step is only worth marking if something happens when it is skipped. Since 2.5.0 that is decided **per checklist**, by whoever wrote it:

| Level | What happens when somebody closes with mandatory steps outstanding |
|---|---|
| **Standard** *(default)* | They are warned, may go ahead, and the override is recorded - which steps, who closed it, and whether from the web interface or the API. |
| **Critical** (padlock) | The close is refused until the steps are done, and the message names them. |

**Tickets → Settings → Checklists** adds a company-wide floor (**block every ticket with outstanding steps**) and a rule for closing a ticket with **no checklist at all**. The full story is on [Stopping a ticket closing with a checklist outstanding](Checklist-Closure-Gating).

> [!IMPORTANT]
> **Whichever applies is enforced everywhere a ticket can be closed**, not just on the button in front of you: bulk actions, the REST API and workflow automation all obey it. A rule that only lives in one screen is not a rule, and a gate that can be walked around reports control that is not there.

**Be sparing with mandatory.** Mark everything and people learn to close through the warning without reading it. Mark the three that matter and the warning still means something.

---

## 📋 Using one on a task

*New in 2.10.0, from [discussion #138](https://github.com/edmozley/freeitsm/discussions/138).* Off by default: an administrator switches it on in **Tasks → Settings → Checklists**. Santhosh, who built the module, thought checklists might sit awkwardly beside subtasks for some teams - so it is offered rather than imposed, the same way time recording is.

Once it is on, every task and subtask has a **Checklist** section:

1. **Attach** any checklist set to apply to *Tasks* or *Both* (its **Applies to** field). The task gets its own copy of the steps, so editing the template later never changes work already in progress.
2. **Tick steps off** as you go. Each tick records who and when; a step that asks for a value cannot be ticked without one. A step that asks for a result shows Pass / Fail / Not applicable instead. Every tick, untick, value and result goes on the task's **History** with who and when - unticking no longer erases who ticked it. *(#181)*
3. **Completing the task** follows the same two levels as a ticket. A **Standard** checklist asks before you complete it with mandatory steps outstanding, and the task's history records who did it and what was skipped. A **Critical** one refuses until those steps are done - whether you use the status box, drag the card into a closed column, tick a subtask, or use the API. The company *block every ticket* floor applies to tasks too.
4. **Repeating tasks** give each new occurrence a fresh, unticked copy of the checklists - from the current version of the template where it still exists.
5. **More than one, in your order.** A task can carry several checklists. Drag a checklist by the **⋮⋮** handle in its heading to move it up or down, or drag a step by its own handle to change the order inside that checklist. A step stays in its own checklist - it cannot be dragged into another one. *(2.10.0)*

Once a task is complete, changing its checklist is either allowed and flagged in the evidence, or refused until the task is reopened - **Tasks → Settings → Evidence**. The *no checklist at all* rule is tickets-only: on tasks it would gate every to-do on the board. Switching the feature off hides the section and stops enforcing it; it never deletes a checklist. How it works underneath: [Checklists on tasks - Developer Guide](Checklists-on-Tasks-Developer-Guide).

---

## ⚙️ Settings

Two screens, doing different jobs.

**Checklists → Settings**

- **Categories** — group templates and colour their pills.
- **Roles** — fill the *suggested role* list on a step.
- **Left panel** — a per-account preference: keep the template sidebar always visible, or let it appear on hover.

Categories and Roles both tell you how many templates or steps use an entry before you delete it.

**Tickets → Settings → Checklists** — the company floor and the no-checklist rule, as above. It sits with the ticket settings rather than with the module because it is a rule about *closing tickets*, and that is where somebody will look for it.

**Tasks → Settings → Checklists** — switches checklists on tasks on or off.

---

## 🎬 Seeing it work first

**System → Demo data** seeds five realistic procedures — onboarding, offboarding, server decommissioning, VPN troubleshooting and a firewall change — with 29 steps between them, 22 mandatory and 7 not. Removing the demo data removes exactly those and nothing you wrote.

---

## Asking AI about checklists

Through [Talk](Talk) or an AI assistant connected through MCP *(after 6.1.0)*:

- **"How far through the new starter checklist is ticket 1234?"**, **"What steps are left on task 88?"** - `checklist_progress`: each checklist on the ticket or task, its steps done and to do, which are mandatory, who did each and any result, and whether mandatory steps block closing. On a confidential ticket, what was typed into a step is not shared (unless Tickets → Settings allows confidential tickets to go to AI).

The tools only read, and answer as the person asking: only what they could open on screen, in their companies. See [Talk](Talk) and [MCP server](MCP-Server); which tools Talk and Warbot may use is chosen on [System → AI tools](AI-Tools-Settings).

## 📖 Also

- **In-app help:** the **Help** button in the Checklists header.
- **Developers:** [Checklists & SOPs — Developer Guide](Checklists-and-SOPs-Developer-Guide) and [Checklists module — house style](Checklists-Module-House-Style).
- **Tickets:** [the Tickets module](Tickets).

## Related

- [🛠️ Right-click Attach checklist - Developer Guide](Right-Click-Attach-Checklist-Developer-Guide)
- [🛠️ The same step types on tickets as on tasks - Developer Guide](Ticket-Checklist-Step-Types-Developer-Guide)
