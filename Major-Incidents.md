# 🚨 Major incidents

> **Preview (7.7.0).** This is the first stage of the module: declaring, roles, one timeline, resolving and standing down, and everywhere else in FreeITSM that shows it. Children, communication, the review and the playbook designer come in later releases - see [Not yet](#not-yet-later-stages).

When something big breaks, a major incident gives the response a shape: **one person in charge, clear roles, one timeline everyone can follow, a meeting link, and a clean ending**. The incident itself stays a ticket, so nothing about tickets changes - emails with the people affected, notes, assignment, SLAs and reports all work as normal. The major incident adds the procedure around it.

It is ITIL's *major incident procedure*: a separate, shorter path for the incidents that need everyone at once.

- **Where:** the app launcher -> **Major incidents** (Dashboard, Major incidents, Settings, Help)
- **Who:** anyone who can open the ticket can see its major incident and add to its timeline; declaring needs the **Declare major incidents** permission (System -> Roles); its manager can run it without that permission.
- **Developers:** [Major incidents - Developer Guide](Major-Incidents-Developer-Guide) · [REST API: Major incidents](REST-API-Major-Incidents) · [design and decisions](Major-Incidents-Design)

![The Major incidents Dashboard](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/mi-dashboard.png)

## Setting it up

Two lists in **Major incidents -> Settings**, both ready to use from the start:

- **Criteria** - what makes an incident major for *your* organisation. Four to start with: many people or more than one site affected, a business-critical service down or badly degraded, customers or the public affected, security or personal data at risk. Whoever declares ticks the ones it meets, so later you can see why each was declared. Rename, reorder, add your own; untick **In use** to retire one (major incidents already declared keep it).
- **Roles** - who does what while it runs. Three to start with: **Major incident manager** (always held, cannot be removed, can be renamed), **Communications lead** and **Technical lead**. Tick **Required** on a role that must be held before a major incident can be resolved.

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

## Ending it

| | When | What it asks |
|---|---|---|
| **Resolve** | The service is back | Optionally what fixed it. Refused while a required role is held by nobody - the message names them. |
| **Stand down** | It turned out not to be major | Why - required, and kept. |

Both go on the timeline and as an internal note on the ticket. **The ticket stays open** so it is closed in the usual way. An ended major incident stays in the list and on the Dashboard as history.

## Notifications

- **Given a role** on a major incident (the manager when one is declared) - you are told in the bell, and by email if you choose.
- **One you hold a role on has ended** - resolved or stood down.

Never to the person who made the change. Each can be switched off in **Preferences**.

## Workflows

Three triggers in **Workflows**: *Major incident declared*, *Major incident resolved* and *Major incident stood down* - post to the Teams or Slack channel, text the duty manager, open a Service Status incident, email the leadership team, the moment someone declares.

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
- **Report Packs** have three blocks under *Major incidents*: a summary (declared, resolved, stood down, average time to resolve, live now), major incidents over time, and the list.
- **The AI assistant** (MCP and Talk) can find major incidents and read one - who holds each role, the latest of the timeline. A major incident on a **confidential** ticket keeps its summary and timeline at home, under the policy in Tickets -> Settings -> General.
- **The REST API** can list, declare, update, give roles, resolve and stand down - [REST API: Major incidents](REST-API-Major-Incidents).
- **Demo data:** System -> Demo data has a Major incidents pack (it needs Core and Tickets).

**A major incident is never more visible than its ticket** - everywhere above uses the same company and department rules as the ticket.

## Not yet (later stages)

The [design](Major-Incidents-Design) builds the rest in stages, in this order:

1. ✅ Declare, roles, the timeline, resolve and stand down - **this release**
2. **Children** - linking the other tickets the outage caused, one reply to all of them, resolving them together.
3. **Communication** - updates to chosen audiences on a cadence, the two-way link with Service Status, a War Room channel.
4. **The review** - the post-incident review with its template, actions to tasks and problems.
5. **The playbook designer** - your own major incident procedure: stages, a checklist in each, steps from Workflows, several playbooks (a cyber incident beside a service outage). One ships as the ITIL starter.
6. **Signals and reporting** - suggestions to declare, widgets, more for the AI.

## Why it works this way

The decisions - a module on top of a ticket, a permission to declare, a playbook designer rather than a blank process designer, the order of the stages - are recorded, dated, on the [design page](Major-Incidents-Design#decisions).
