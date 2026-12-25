# 🚨 Major incidents

> **Preview (7.7.0), growing.** 7.7.0 shipped the first stage: declaring, roles, one timeline, resolving and standing down. The next release adds **child tickets**, **updates on a clock** (the status page, the people affected, stakeholders, the War Room), the **post-incident review**, **your own playbooks** (stages, checklists, steps) and **signals** that suggest a major incident - see [Not yet](#not-yet-later-stages) for what comes after.

When something big breaks, a major incident gives the response a shape: **one person in charge, clear roles, one timeline everyone can follow, a meeting link, and a clean ending**. The incident itself stays a ticket, so nothing about tickets changes - emails with the people affected, notes, assignment, SLAs and reports all work as normal. The major incident adds the procedure around it.

It is ITIL's *major incident procedure*: a separate, shorter path for the incidents that need everyone at once.

- **Where:** the app launcher -> **Major incidents** (Dashboard, Major incidents, Settings, Help)
- **Who:** anyone who can open the ticket can see its major incident and add to its timeline; declaring needs the **Declare major incidents** permission (System -> Roles); its manager can run it without that permission.
- **Guide with screenshots:** [Major incidents - how to use it (PDF)](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/guides/Major-Incidents-Guide.pdf)
- **Developers:** [Major incidents - Developer Guide](Major-Incidents-Developer-Guide) · [REST API: Major incidents](REST-API-Major-Incidents) · [design and decisions](Major-Incidents-Design)

![The Major incidents Dashboard](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-dashboard.png)

## Setting it up

Two lists in **Major incidents -> Settings**, both ready to use from the start:

- **Criteria** - what makes an incident major for *your* organisation. Four to start with: many people or more than one site affected, a business-critical service down or badly degraded, customers or the public affected, security or personal data at risk. Whoever declares ticks the ones it meets, so later you can see why each was declared. Rename, reorder, add your own; untick **In use** to retire one (major incidents already declared keep it).
- **Roles** - who does what while it runs. Three to start with: **Major incident manager** (always held, cannot be removed, can be renamed), **Communications lead** and **Technical lead**. Tick **Required** on a role that must be held before a major incident can be resolved.

**General** (after 7.7.0) holds how it behaves: what happens to the [child tickets](#child-tickets) on Resolve (ask each time, always, never) and the status they move to; how often a major incident should be **updated** (every 30 minutes unless you change it) and the **stakeholders** each new one starts with. A role's **Reminded when an update is due** tick (Roles) decides who gets the bell besides the manager - the Communications lead, to begin with.

**Playbooks** (after 7.7.0) holds your major incident procedure - see [Playbooks](#playbooks-your-own-procedure). **Review** (after 7.7.0) holds the questions every [post-incident review](#the-post-incident-review) asks - five to start with. General says whether a review is required (the default) and how many working days it is due in (five).

Then give **Declare major incidents** to the people who may call one - service desk leads, duty managers - through a role in **System -> Roles**. Administrators have it already.

## Declaring one

**From a ticket:** open it and press **Declare** in its toolbar (on a narrow screen it is under **More**). Write a short summary, tick the criteria it meets, choose the manager (you, unless you pick someone else), add the meeting link if there is a call, and press **Declare**. The ticket gets a red banner and an internal note.

**From the module, when there is no ticket yet:** press **Declare** in Major incidents, give it a subject and say what is happening. FreeITSM creates the incident ticket and declares on it in one step. **Reported by** starts with your own address; change it to whoever reported it and they become the ticket's requester.

A ticket can have only one live major incident at a time.

## The major incident page

![A live major incident](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-record.png)

- **Left:** the summary (**Edit** changes it, and the meeting link, as the picture changes), the meeting link with **Join**, and the **timeline**.
- **Right:** the ticket, the **roles** and who holds them, and the **criteria** it met.
- The clock at the top shows how long it has been running.

**Roles:** each has a list - choose who holds it, or **Nobody** to take it away. The manager role always has someone: give it to another person to hand over.

**The timeline:** FreeITSM writes the big moments itself - declared, roles given, summary and meeting link changed, resolved or stood down. Add your own lines with the box at the top: a short sentence on what was found or decided. Newest at the top.

## Signals: suggested major incidents

*(after 7.7.0)* FreeITSM can notice something big - **a person decides**. Two signals can *suggest* a major incident (Settings -> General -> **Signals**):

| Signal | What it looks for | Default |
|---|---|---|
| **A Service Status major outage** | An open Service Status incident with a service at the worst impact level, not already a major incident | Suggest |
| **Many tickets about one CMDB object** | Open tickets naming the same CMDB object, raised in a short time (5 in 30 minutes unless you change it) | Off |

A suggestion reaches everyone allowed to declare who can see it: the bell, the **Suggested** list on the Dashboard, Watchtower, and an amber banner on the ticket:

![Suggested on the Dashboard](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-suggested.png)

![The suggestion banner on a ticket](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-suggest-banner.png)

**Declare** opens the declare form already filled in - on the ticket, or (for an outage) with the Service Status incident linked. **Dismiss** says it is not one; the same thing is not suggested again. Every suggestion is kept with what became of it.

A signal can also be set to **declare one by itself**, with the manager you choose. That is off by default: declaring is a judgement, and a false alarm at 3am wakes everyone.

## Playbooks: your own procedure

*(after 7.7.0)* Every major incident follows a **playbook** - the procedure your organisation agreed. One ships, as the ITIL starter: **Service outage**, with four stages (*Declared, Investigating, Fix applied, Monitoring*) and a short checklist each, opening a War Room channel when it is declared.

**While it runs**, the **Playbook** card shows the stages and the checklist of the stage it is in. Tick items as they are done - who ticked and when is kept. **Next** moves on; anything not ticked is named and you are asked, never stopped: at 3am the next step matters more than the box.

![The Playbook card](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-playbook-card.png)

**Designing one** - **Major incidents -> Settings -> Playbooks**:

![Settings -> Playbooks](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-settings-playbooks.png)

- **Add** a playbook, or edit one: its name, whether it is the default (there is always one) and in use, **what happens when it is declared** - open a War Room channel, open a Service Status incident (titled as the ticket, nothing public yet - whoever runs it writes what people read), set the ticket's priority - and **its own settings** where this playbook differs from Settings -> General: the update interval, the child tickets on Resolve, the review.

  ![A playbook](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-playbook-dialog.png)
- **Stage** adds a stage, with its checklist one item per line. The arrows put stages in order; untick **In use** to retire one (a stage is never deleted - major incidents point at it). Editing a checklist keeps a tick while an item's words stay the same.

  ![A stage](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-stage-dialog.png)
- **Step** on a stage adds a step: a new workflow on *A major incident enters a stage of its playbook*, already set to that stage, opened in [Workflows](Workflows) where you choose what it does - send an email, post to Teams or Slack, create a task, call a webhook. **Everything Workflows can do, a stage can do**, and the steps are listed under the stage.

Several playbooks can exist - *Cyber incident* beside *Service outage* - and **Declare** offers the choice when there is more than one. Major incidents declared before playbooks run under the default one.

## Child tickets

*(after 7.7.0)* When twenty people report the same outage, link their tickets to the major incident as **child tickets** instead of working each one separately.

![Child tickets on a major incident](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-children.png)

- **Add** in Child tickets: search, tick the tickets, **Link**. They are ordinary parent / child [ticket links](Linking-Tickets), so each ticket shows its parent too. **Unlink** takes the link away and leaves the ticket alone.
- **Might be about the same outage** suggests open tickets raised since just before it was declared that share a CMDB object, or words in the subject, with it - in the same company. Nothing is linked until you press **Add**.
- **Update everyone** sends one update to the person who raised each open child ticket - by email, **on their own ticket**, from its mailbox, so a reply comes back to it.
- **Resolve** can move the open child tickets to a closed status with it, each with an internal note naming the major incident and what fixed it. Ask each time (the default), always or never: **Settings -> General**.

## Updates and communication

*(after 7.7.0)* ITIL asks for regular updates while a major incident runs - to the people affected, to the business, on the status page. The **Communication** card puts that on a clock.

![The Communication card](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-comms-card.png)

**The update interval.** Every 30 minutes unless you change it - for every major incident in Settings -> General, or for this one in its card. The card says when the next update is due; when it is late, the card and a banner at the top turn red:

![The overdue banner](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-overdue.png)

When an update is due, the **manager** and whoever holds a role marked **Reminded when an update is due** get a bell - once for each due time, and the reminder goes on the timeline, so a late update shows in the review.

**Update** writes it once and sends it where you tick:

![Send an update](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-send-update.png)

| Audience | What happens |
|---|---|
| (always) | It is written on the timeline, and the update clock starts again |
| **Status page** | A **public** update on the linked Service Status incident - it shows on the status page and the self-service portal |
| **People affected** | An email to whoever raised each open child ticket, on their own ticket |
| **Stakeholders** | An email to each address listed on the major incident, from its ticket - so a reply comes back to it |
| **War Room channel** | A message in its War Room channel, with its reference |

**Own wording** under an audience gives it a different text - plain words for the status page, more detail for the team. If one audience fails (no mailbox, say), the others still go, the toast names the one that failed and so does the timeline. Teams, Slack or a webhook: a [workflow](#workflows) on *A major incident update is sent* takes every update there.

**Service Status.** **New** opens a Service Status incident for it - the services affected, how badly, and the first message people see - and links the two; **Link** chooses one already open. The [Service Status](Service-Status) board shows the major incident beside its incident:

![New Service Status incident](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-status-new.png)

![The Service Status board, with the major incident beside it](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-status-board.png)

**War Room.** **New** opens a public [War Room](War-Room) channel named after it; **Link** chooses a channel you can post in. **Unlink** (either) takes the link away and leaves the incident or channel exactly as it is.

**Stakeholders** - managers, service owners, the business - are listed on each major incident (**Edit**, one address per line). A new one starts with the list in Settings -> General.

**Who may send updates:** anyone holding a role on it (the Communications lead writes most of them), its manager, and anyone allowed to declare. Linking the status page or the War Room, and the interval and stakeholders, are for whoever may run it.

## Ending it

| | When | What it asks |
|---|---|---|
| **Resolve** | The service is back | Optionally what fixed it. Refused while a required role is held by nobody - the message names them. |
| **Stand down** | It turned out not to be major | Why - required, and kept. |

When it has a Service Status incident, **Resolve** offers to resolve that too (ticked), with what fixed it as the public message:

![Resolve, with the status page too](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-resolve-status.png)

Both go on the timeline and as an internal note on the ticket. **The ticket stays open** so it is closed in the usual way. An ended major incident stays in the list and on the Dashboard as history.

## The post-incident review

*(after 7.7.0)* ITIL expects every major incident to be reviewed, so resolving one **starts its review**: owned by its manager (who gets a bell), due in five working days (Monday to Friday). Standing one down never starts a review. If your install makes reviews optional (Settings -> General), Resolve offers one with a tick, and a resolved major incident has **Start**.

![The post-incident review](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-review.png)

- **What the timeline says** - when it was declared and resolved, how long it ran, how many updates went out and how many reminders said one was late, how many child tickets - is worked out for you.
- **The questions** come from **Settings -> Review**. A review copies them when it starts, so changing the template never rewrites a review already written.
- **Root cause:** *Known* - write what it was. *Not known yet* - press **New** to open a [problem](Problem-Management) linked to the major incident's ticket, so problem management finds it.
- **Actions:** each one becomes a [task](Tasks) on the major incident's ticket, with a person and a date, so it is followed up in Tasks - and its status shows on the review.
- **Owner and due date** can be changed on the review; a new owner gets the bell.
- **Complete** when every question is answered and the root cause is decided. After that it cannot be changed.

Who may write it: its owner, the major incident manager, and anyone allowed to declare. The Dashboard counts the **Reviews outstanding**, the list filters on *Review outstanding* and *Review overdue*, and Watchtower says when one is past its due date:

![A review due, in the list](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-review-list.png)

![Settings -> Review](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-settings-review.png)

## Notifications

- **Given a role** on a major incident (the manager when one is declared) - you are told in the bell, and by email if you choose.
- **One you hold a role on has ended** - resolved or stood down.
- **Something may be a major incident** - a signal suggests one, and you are allowed to declare *(after 7.7.0)*.
- **The next update is due** on one you manage, or hold a role reminded about updates on *(after 7.7.0)*.
- **A post-incident review is yours** - it started (you managed it) or was handed to you *(after 7.7.0)*.

Never to the person who made the change. Each can be switched off in **Preferences**.

## Workflows

Six triggers in **Workflows**: *A major incident is declared*, *is resolved*, *is stood down*, *A major incident update is sent*, *A major incident review is completed* and *A major incident enters a stage of its playbook* (a playbook's steps). Every one carries the playbook and the stage, so a workflow can act on one playbook only - post to the Teams or Slack channel, text the duty manager, email the leadership team, the moment someone declares; and take every update to the same channel as it is sent (`{{major_incident.update.message}}`).

## Everywhere else in FreeITSM

- **Global Search and the command palette** (Ctrl-K): type `MI-0043`, `mi43`, words from the summary or the ticket number.

  ![The command palette finding a major incident](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-palette.png)
- **Hover preview and Recently viewed**, like every other record.
- **The ticket** shows a red banner while it is live, with **Open**.
- **A person's page** lists the major incidents on tickets they raised.
- **An asset's Tickets tab** marks a ticket that is (or was) a major incident with its reference - solid red while it is live.

  ![An asset's ticket marked with its major incident](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-asset-pill.png)
- **Watchtower** has a Major incidents card - live now, roles to fill, ended in the last 30 days - on the page and in the browser extension. It never narrows to one person or team: a live major incident is everybody's.

  ![The Watchtower card](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-watchtower-card.png)
- **Report Packs** have four blocks under *Major incidents*: a summary (declared, resolved, stood down, average time to resolve, live now), major incidents over time, the list, and *(after 7.7.0)* **Post-incident reviews** (completed, on time, root cause known, actions raised and still open, outstanding).
- **The AI assistant** (MCP and Talk) can find major incidents and read one - who holds each role, the latest of the timeline. A major incident on a **confidential** ticket keeps its summary and timeline at home, under the policy in Tickets -> Settings -> General.
- **The REST API** can list, declare, update, give roles, resolve and stand down - [REST API: Major incidents](REST-API-Major-Incidents).
- **Demo data:** System -> Demo data has a Major incidents pack (it needs Core and Tickets).

**A major incident is never more visible than its ticket** - everywhere above uses the same company and department rules as the ticket.

## Not yet (later stages)

The [design](Major-Incidents-Design) builds the rest in stages, in this order:

1. ✅ Declare, roles, the timeline, resolve and stand down - **this release**
2. ✅ **Children** - linking the other tickets the outage caused, one reply to all of them, resolving them together - **next release**
3. ✅ **Communication** - updates to chosen audiences on an interval, the two-way link with Service Status, a War Room channel - **next release**
4. ✅ **The review** - the post-incident review with its template, actions to tasks and problems - **next release**
5. ✅ **The playbook designer** - your own major incident procedure: stages, a checklist in each, steps from Workflows, several playbooks (a cyber incident beside a service outage). One ships as the ITIL starter - **next release**
6. ✅ **Signals and reporting** - suggestions to declare, the reviews Report Pack block - **next release**

Still to come after that: the REST API for the stage 2-6 features, a playbook per company, a Process Mapper drawing of a playbook, and an "out of hours top-priority ticket" signal.

## Why it works this way

The decisions - a module on top of a ticket, a permission to declare, a playbook designer rather than a blank process designer, the order of the stages - are recorded, dated, on the [design page](Major-Incidents-Design#decisions).
