# Switching modules off

*Added in the release after 4.2.0, from [#217](https://github.com/edmozley/freeitsm/issues/217). Developers: [Module availability — developer guide](Module-Availability-Developer-Guide) · Design and what comes next: [Module availability — design](Module-Availability-Design).*

If your organisation doesn't use part of FreeITSM, you can switch that module off for the **whole installation**. It disappears for everybody — not hidden from a few people, but gone from the product until you switch it back on.

**Where:** **System → Modules → Availability**, at the top of the page. One switch per module.

---

## What "off" means

Say you switch **Tasks** off. Then, for everyone — administrators included:

| Where | What happens |
|---|---|
| **Menus** | No Tasks tile in the waffle, on the home page, in the sidebar or in the ⌘K palette |
| **Its own pages** | Opening a Tasks address takes you back to the home page |
| **Other modules** | No *Link to… → Task* on a ticket, no task pills, no *Link task* on the right-click menu; no related tasks on a contract; no *Raise task* in Morning Checks; task names in a project plan are plain text, not links |
| **The self-service portal** | The same idea for the modules the portal shows: the Help Centre (Knowledge), Training (LMS), My equipment (Assets) and the Catalogue (Forms) disappear with their module, along with their dashboard panels |
| **The REST API** | Every Tasks endpoint answers `403 module_disabled`, whatever the API key is allowed to do |
| **Workflows** | Workflows triggered by a task event don't run; a *Create a task* step is skipped and the run says why; the editor stops offering Tasks triggers and actions for new workflows |
| **Scheduled jobs** | Task repeats don't run. **System → Background jobs** shows the job as switched off rather than overdue |
| **Notifications, search, Watchtower** | Task notifications, task search results and the Tasks card are not shown |

A switched-off module's address or endpoint says **"Tasks is switched off for this installation."** — not "you don't have access", so nobody goes looking for a permissions problem.

---

## Nothing is deleted

Switching a module off **changes nothing in your data**. Its records, its settings and everyone's access grants stay exactly as they were. Switch it back on and everything returns, for the same people.

What happens to things that would have happened while it was off:

- **Scheduled work is skipped, not saved up.** Training reminders, domain checks and task repeats don't run while their module is off, and switching it back on doesn't send a backlog.
- **Webhook deliveries wait.** Any already queued when Workflows is switched off are sent once it is back on.
- **Notifications come back.** Ones about a switched-off module are hidden, not deleted, and reappear with it.

---

## Tickets and System are always on

**Tickets** is what everything else hangs from, and switching **System** off would lock every administrator out of the switch. Both show *Always on*.

## Upgrading changes nothing

Every module is on unless an administrator switches it off. FreeITSM only records the modules that are **off**, so an upgrade, a Database Verification run or a fresh install never switches anything off.

---

## Availability is not access

| | Availability | Access |
|---|---|---|
| Decides | whether the installation uses a module at all | **who** may use it |
| Applies to | everybody, administrators included | individual analysts and teams |
| Set in | System → Modules → **Availability** | System → Modules → the access table ([Module Access Control](Module-Access-Control)) |

The **Effective access checker** on the same page shows a switched-off module as *Switched off for the whole installation*, whatever the person's grants say.

---

## Good to know

- **Checklists off:** a rule that *a ticket cannot be closed without a checklist* stops applying, because nobody could attach one. Tickets can be closed as normal.
- **Knowledge off:** **Ask AI** on a ticket and the web chat's AI answers stop too, because they answer from the knowledge base. Web chat visitors still reach a person.
- **Tasks off, Projects on:** a project's plan is made of tasks, but it belongs to Projects - so plans, the timeline and capacity keep working inside Projects. What goes is the Tasks module: the board, standalone tasks, and tasks on tickets, contracts and Morning Checks. Task names in a plan are plain text rather than links to the board.
- **Calendar off:** Assets, Software, Domains, Projects and Leases stop adding their dates to the calendar. A ticket's own **Schedule** is part of Tickets and keeps working.
- **Existing workflows** on a switched-off module still open in the editor and save. They just don't run.

**Not yet covered:** features that live *inside* Tickets — CSAT, SLA, time tracking, the duty rota — can't be switched off this way yet. That is the next step; see the [design page](Module-Availability-Design).

---

**See also:** [Module Access Control](Module-Access-Control) · [Module availability — developer guide](Module-Availability-Developer-Guide) · [Module availability — design](Module-Availability-Design)
