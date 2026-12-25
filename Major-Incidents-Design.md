# 🚨 Major incidents - design

**Status: AGREED** (24 December 2026 - every question answered, see [Decisions](#decisions)). **Stage 1 BUILT** - shipped in 7.7.0 as a preview; the New-Module-Checklist rows done 25 Dec 2026 ([user page](Major-Incidents), [developer guide](Major-Incidents-Developer-Guide)). **Stage 2 BUILT** (children, 25 Dec 2026), **Stage 3 BUILT** (communication, 25 Dec 2026) **Stage 4 BUILT** (the review, 25 Dec 2026) **Stage 5 BUILT** (playbooks, 25 Dec 2026) and **Stage 6 BUILT** (signals and the reviews block, 25 Dec 2026) - every stage of the design is built, for the next release. Was **PROPOSAL** (11 December 2026).

## The request

11 December 2026: *"do you think FreeITSM provides sufficient tool for major incident handling in the ITIL sense"*, and then *"write up a design page for major incidents - do you think we can come up with a major incident process designer that is flexible and adapts to differing needs of differing organisations"*.

## What ITIL asks for

ITIL 4's incident management practice treats a **major incident** as an incident with significant business impact, handled by **a separate procedure with shorter timescales and greater urgency**. In practice that means:

1. **Clear criteria** for when something is a major incident, and someone with the authority to **declare** it.
2. **A major incident manager** who runs it, and a team that comes together around it.
3. **One incident at the centre** - every ticket from an affected person tied to it rather than worked separately.
4. **Regular communication** - to the people affected, to the business and to management, at a known interval.
5. **A clear end**, and a **post-incident review** that feeds problem management, so it does not happen again.

## What exists today

FreeITSM has most of the pieces. What it does not have is **a major incident as a thing you can declare** - the glue that makes the pieces one procedure.

| Need | Today | Gap |
|---|---|---|
| Declare it | A high priority is the only signal | No flag, no criteria, no "declared by / at" |
| Bring people together | [War Room](War-Room) channels, @everyone, situation report; Teams and Slack alerts; following a ticket | The War Room page itself lists *"Messages are not linked to an incident record"* |
| Tell users | [Service Status](Service-Status) incidents with per-service impact, public updates, the portal, Watchtower | A status incident is a separate record: `status_incidents` has no link to a ticket |
| One incident at the centre | Parent / child [ticket links](Linking-Tickets) | Links are *informational*: nothing updates or resolves the children with the parent ("a planned, Workflows-driven phase") |
| Who is running it | Assignee, team, followers | No major incident manager or other roles, no single timeline |
| Afterwards | [Problem Management](Problem-Management): root cause, known error, workaround, the fixing change | Nothing prompts it; no post-incident review record |
| Out of hours | Bell, email, Teams / Slack alerts, the rota | No paging of whoever is on call |

## The shape

**Decided 24 Dec 2026: a Major incidents module that sits on top of a ticket** - the way Problem management sits beside tickets.

- **The module** owns everything that is about the major incident as a procedure: declaring, the criteria, the roles, the timeline, communication and its cadence, the playbooks, the post-incident review, its own menu entry, dashboard and full-width pages, its own permissions and settings (**Major incidents -> Settings**), and the links to things that are not tickets (changes, CMDB objects, Service Status incidents, the War Room channel, a meeting link). It can be switched off like any module.
- **The incident itself stays a ticket.** Assignment, SLAs and their clock, priority, email threading with the people affected, notes, attachments, company and department visibility, the confidential-ticket AI rule, the audit history, workflows, reports, search, the REST API and mobile all keep working on it unchanged. The ticket gains a **red banner and a Major incident panel** linking to the module's page; nothing else in Tickets changes.
- **Declared from anywhere.** From a ticket (Declare major incident), or from the module itself - including a monitoring signal - when **declaring creates the ticket** if there is none yet. So "how many incidents last month" and "time to resolve" still count the major ones, and engineers write in one place.

Why not a separate record: it would still begin as a ticket (users report by email and the portal), so one event would be two records with a split timeline; every ticket feature and visibility rule would be rebuilt (the 25-point New-Module-Checklist); and incident reporting would need two sources. Why not only a ticket flag: the lifecycle, roles, comms, playbooks and review would make the ticket screen ever more complicated, and major incidents would sit buried among ordinary ones.

Wherever this page below says *Tickets -> Settings -> Major incidents*, read **Major incidents -> Settings**.

### 1. Declaring

- A **Declare major incident** action on a ticket (header and right-click), for anyone with a new capability, *Declare major incidents*.
- The declare dialog shows **your organisation's criteria** as a checklist to tick ("more than one site affected", "a business-critical service down"...) and asks for the major incident manager. The criteria are rows you set up, not typed text.
- **Suggestions, never automatic by default.** FreeITSM can *suggest* declaring - a banner on the ticket, a bell for the people who may declare - when a configured signal fires: a Service Status major outage, several tickets about the same CMDB object within a set time, a P1 opened out of hours. Whether a signal may declare on its own is a setting, off by default.
- **Stand down.** A declaration made in error can be withdrawn, with a reason; it stays in the history.

### 2. The major incident panel

A declared ticket gets one panel at the top of the reading pane, which is the hub:

- **Roles** - major incident manager, plus the roles your organisation uses (communications lead, technical lead, scribe...). The role list is yours to edit; the manager is the one that always exists.
- **The timeline** - one list, in time order: declared, roles changed, updates sent, children linked, status changes, key War Room messages pinned to it, resolved. Built from what already happens, not typed in twice.
- **Linked records** - the War Room channel, the Service Status incident, child tickets (with a count), CMDB objects, and later the problem and the review.
- **Next update due** - a countdown to the next communication (section 4).

### 3. The children

- Tickets about the same outage are **linked as children** - by hand, from the parent's "Link tickets" picker with several ticked at once, or *suggested* (same CMDB object, same service, words in common) for an analyst to confirm.
- **One reply to everyone**: an update written on the major incident can go to every child ticket's requester, each on their own ticket, in their own thread.
- **Resolve together**: when the major incident is resolved, the children can be resolved with it, with the resolution note copied. A setting, because some teams want to confirm each one.
- This is the parent / child cascade the Linking Tickets page already promises, built once and used by major incidents first.

### 4. Communication

- **One update box, several audiences.** An update is written once and ticked for where it goes: internal only, the Service Status page, the children's requesters, a Teams / Slack channel, a stakeholder list. Each audience can have its own wording; the War Room situation report can draft it.
- **A cadence.** "Update every 30 minutes" (per priority, or per major incident). When an update is due, the manager and the communications lead get a bell and a banner; overdue is shown, never silent.
- **Linking Service Status.** Declaring offers to open a Service Status incident for the affected services, linked both ways; resolving the major incident offers to resolve it.

### 5. Closing and the review

- **Resolve** closes the major incident (and, by setting, its children and its status incident).
- **Post-incident review.** Resolving creates a review, due within a set number of days, owned by the manager: the timeline is already in it; the questions are your template (what happened, impact, what went well, what didn't, root cause known?); actions become **tasks**, and "the root cause is not known" becomes a **problem** linked to the major incident.
- The review is a record with a status, so "reviews outstanding" is something Watchtower and a report can show.

### 6. Seeing it

- A **Major incidents** view in Tickets: open ones at the top, then history.
- Reporting: how many, time to declare, time to resolve, updates on time, reviews done, by service and by month - a Report Pack block and dashboard widgets.
- **AI** (the tools-first rule): an AI tool that reads a major incident - roles, timeline, children count, last update - under the usual ticket rules (confidential tickets, company and department scope). The War Room's situation report gains "about this major incident".

## The question: a major incident process designer?

**Yes - but a playbook designer, not a general process designer.**

Organisations really do differ here: who may declare, what the criteria are, which roles exist, how often to update and whom, whether children resolve automatically, what the review asks. A fixed procedure would fit some teams and annoy the rest, and "configurable where opinions differ" points straight at making it theirs.

But a blank canvas that can draw any process is the wrong tool, for three reasons:

- **FreeITSM already has two.** [Workflows](Workflows) runs "when this happens, do that" with conditions, branches and a full action library; [Process Mapper](Process-Mapper) draws processes. A third engine would duplicate both, and be the one nobody understands at 3am.
- **During a major incident nobody reads a flowchart.** People need *the next thing to do*, ticked off in order.
- **An empty designer gets left empty.** The teams that most need a procedure are the ones without one written down.

So the proposal is a **Major incident playbook** - Major incidents -> Settings:

| Part of the playbook | What you choose | Default (the ITIL starter) |
|---|---|---|
| **Criteria** | The checklist shown when declaring | 4 sensible criteria |
| **Who may declare** | A capability, given through roles | Administrators; give it to any role you choose |
| **Signals** | Which may *suggest*, and whether any may *declare* | Suggest only |
| **Roles** | The list of roles, which are required | Manager (required), Communications, Technical lead |
| **On declare** | Ticked steps: open a War Room channel, open a Service Status incident, alert a Teams / Slack channel, notify people or teams, set priority - plus **any workflow you choose** | Channel + status incident + notify the manager |
| **Stages** | Ordered stages (Declared -> Investigating -> Fix applied -> Monitoring -> Resolved), each with its own checklist and its own steps on entering it | The five above, with a short checklist each |
| **Cadence** | Update interval and audiences, per priority | 30 minutes, internal + status page |
| **Children** | Resolve with the parent, or ask | Ask |
| **Review** | Template questions, due in N days, required or optional | 5 questions, 5 working days, required |

The **steps** inside a playbook are the existing Workflows actions (*create a ticket*, *send an email*, *send a webhook*, *add a note*...), picked from a list - so everything Workflows can do, a playbook can do, and anything new added to Workflows is in playbooks for free. The **stage checklists** are the same kind of checklist the Checklists module already keeps. And Process Mapper can **draw** the playbook (an export), so the procedure document and the thing FreeITSM actually runs are the same.

**Several playbooks** can exist - say, *Cyber incident* beside *Service outage*, or one per company on a multi-company install - with one picked when declaring. One ships, as the ITIL starter.

## What changes for existing installs

Nothing until someone declares a major incident. The playbook ships with the defaults above but nothing happens without a declaration; there is no automatic declaring, no new emails, and the Linking Tickets cascade only acts on declared major incidents unless a later setting extends it.

## Settings, and where they live

| Setting | Level | Default |
|---|---|---|
| The playbook(s) - criteria, roles, stages, steps, cadence, review | Major incidents -> Settings (per company where companies differ) | The ITIL starter |
| Who may declare | Capability *Declare major incidents*, through roles | Administrators, plus any role it is given to |
| Signals that suggest | Major incidents -> Settings | Service Status major outage only |
| Whether a signal may declare by itself | Same page, per signal | Off |
| Children resolve with the parent | Per playbook | Ask |
| Whether I get the "update due" banner when I'm not in a role | User preferences | Off |

## Building it, in stages

1. **Declare + the panel** - the flag, roles, the timeline, the criteria; Major incidents view; capability. Small and useful on its own.
2. **Children** - linking several, one reply to all, resolve together (the Linking Tickets cascade).
3. **Communication** - the update box with audiences, the cadence, the two-way Service Status link, the War Room channel linked.
4. **The review** - the record, the template, actions to tasks and problems, Watchtower.
5. **The playbook designer** - stages, checklists and steps from Workflows; several playbooks; the Process Mapper export.
6. **Signals and reporting** - suggestions, the Report Pack block, widgets, the AI tool.

Stages 1-4 work with one fixed, sensible procedure; stage 5 makes it yours. That order means something useful ships early, and the designer is built once the real procedure has been used.

## Not included

- **Paging / on-call** (SMS, phone calls, escalation until someone answers). That is a product of its own (PagerDuty, Opsgenie and similar); a playbook step can already call them by webhook. See question 6.
- **Conference bridges.** A link to a Teams / Zoom meeting can be put in the panel; FreeITSM does not host calls.
- **Security incident response** as its own discipline (evidence, chain of custody). A *Cyber incident* playbook covers the coordination side only.

## Questions

1. ~~**Where does a major incident live?**~~ **Decided 24 Dec 2026: a module on top of a ticket** - see [The shape](#the-shape).
   - **A - a ticket declared major** (recommended, **Closest to ITIL**: ITIL treats it as an incident with its own procedure, not a different record).
   - B - a separate Major Incidents module that links tickets.
2. **Who may declare?**
   - **A - anyone given the *Declare major incidents* capability** (recommended, **Closest to ITIL**: ITIL expects defined authority, which a capability gives).
   - B - any analyst.
   - C - administrators only.
3. **May a signal declare a major incident by itself?**
   - **A - suggest only, a person declares** (recommended, **Closest to ITIL**: declaring is a judgement by someone with authority).
   - B - allow it, as an opt-in setting per signal.
4. **Children when the major incident is resolved:**
   - A - always resolved with it.
   - **B - ask each time, by default; a playbook setting can make it automatic** (recommended).
   - C - never; each is resolved by hand. ITIL is silent on the mechanics; it only expects the people affected to be told.
5. **The process designer:**
   - **A - a playbook designer as above, steps taken from Workflows** (recommended).
   - B - a fixed procedure only, with a few settings.
   - C - a free-form process designer that runs anything Process Mapper can draw.
   ITIL says to have a documented procedure and follow it; A is the closest, because the documented procedure and the one FreeITSM runs are the same.
6. **Paging out of hours:**
   - **A - out of scope; a webhook step to a paging service** (recommended).
   - B - basic SMS / call via a provider in FreeITSM.
7. **Is the post-incident review required by default?**
   - **A - required, due in 5 working days** (recommended, **Closest to ITIL**: a review of every major incident is expected).
   - B - optional.

## Decisions

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 24 Dec 2026 | Where a major incident lives (Q1) | a ticket declared major (Closest to ITIL) / a separate module and record / **a module on top of a ticket** | a module on top of a ticket | the procedure (lifecycle, roles, comms, playbooks, review) gets its own place and prominence, while the incident stays a ticket so SLAs, emails, permissions, audit and reporting are not rebuilt; declaring can create the ticket, so monitoring can declare | Ed |
| 24 Dec 2026 | Incident bridges | host calls / **a meeting link on the incident** | a Teams / Zoom link shown in the panel | FreeITSM does not host calls | me, with Ed |
| 24 Dec 2026 | Who may declare (Q2) | **a capability** (Closest to ITIL) / any analyst / admins only | the *Declare major incidents* capability, given through roles | ITIL expects defined authority | Ed |
| 24 Dec 2026 | May a signal declare by itself (Q3) | **suggest only** (Closest to ITIL) / allow, opt-in per signal | suggest by default; declaring automatically is an opt-in setting per signal | declaring is a judgement; a false alarm at 3am wakes everyone | Ed |
| 24 Dec 2026 | Children when resolved (Q4) | always / **ask** / never | ask, set per playbook | some teams confirm each child | Ed |
| 24 Dec 2026 | The designer (Q5) | **a playbook designer, steps from Workflows** / a fixed procedure / a free-form designer | the playbook designer | the documented procedure and the one FreeITSM runs are the same; no third engine | Ed |
| 24 Dec 2026 | Paging (Q6) | **out of scope, a webhook step** / basic SMS | out of scope | paging is a product of its own | Ed |
| 24 Dec 2026 | Post-incident review (Q7) | **required, due in 5 working days** (Closest to ITIL) / optional | required, 5 working days (the playbook can change both) | a review of every major incident is expected | Ed |
| 24 Dec 2026 | Stage 1 in a release before the New-Module-Checklist is done | hide it until done / **ship it as a preview** / hold the release | shipped in 7.7.0 as a preview: visible, and the release notes say it is stage 1 and not yet in Global Search, Report Packs, the REST API or the AI assistant | the release also carried security fixes that should not wait; the checklist rows follow in the next releases | Ed |
| 24 Dec 2026 | When the playbook designer comes (people designing their own major incident process) | bring it forward, before stages 2-4 / **keep the agreed order** | keep the order: stages 2-4 first with the one sensible procedure, the playbook designer (stage 5, with the ITIL starter playbook) after | "as long as it comes in due course that's fine" - something useful ships early, and the designer is built once the real procedure has been used | Ed |
| 25 Dec 2026 | Stage 2: the children are | **ticket links (parent / child)** / a list of their own | ticket links | Linking Tickets already promised the parent / child cascade; each ticket shows its parent, nothing is stored twice | me, following the design |
| 25 Dec 2026 | Stage 2: suggestions | shared CMDB object, words in the subject, same company, since just before it was declared / automatic linking | suggest only - nothing is linked until someone presses Add | same rule as declaring: a person decides | me, following Q3 |
| 25 Dec 2026 | Stage 3: where an update goes | **the timeline always; the status page, the people affected, stakeholders, the War Room channel as ticked**; Teams / Slack built in | Teams / Slack through a workflow on the new trigger *A major incident update is sent* | Workflows already post to Teams, Slack and webhooks; no second integration to maintain | me, following "steps from Workflows" (Q5) |
| 25 Dec 2026 | Stage 3: the default interval | 15 / **30** / 60 minutes / none | 30 minutes, set in Settings -> General and per major incident | the design's starter value ("update every 30 minutes"); per priority waits for the playbooks (stage 5), where the cadence belongs (**Closest to ITIL**: regular, scheduled updates) | me, following the design |
| 25 Dec 2026 | Stage 3: who is reminded | everyone with a role / **the manager and the roles ticked** | the manager always; a role's *Reminded when an update is due* tick, set once for the Communications lead | a technical lead should not be paged about comms; who writes updates differs between teams, so it is a setting | me, house rule "configurable where opinions differ" |
| 25 Dec 2026 | Stage 3: who may send updates | the manager only / **anyone holding a role, the manager, anyone allowed to declare** | anyone holding a role (plus run permission) | the Communications lead writes most updates; linking the status page and War Room stays with whoever may run it | me |
| 25 Dec 2026 | Stage 3: the "update due" banner when I am not in a role (the design's user preference) | a preference / **the banner shows to everyone who opens it** | no preference: the banner is on the page for anyone looking; only the bell is limited to the roles | nothing to switch off - it is not sent anywhere | me |
| 25 Dec 2026 | Stage 3: opening the status page incident on Declare | a tick in the Declare form / **a prompt on the major incident until one is linked** | the prompt (*Tell users: open a Service Status incident*) with New and Link | Declare stays short at the worst moment; the services affected are often known only minutes later | me |
| 25 Dec 2026 | Stage 3: resolving the status page incident | always / **offered, ticked** / never | the Resolve dialog offers it, ticked, with what fixed it as the public message | the design: "resolving the major incident offers to resolve it" | me, following the design |
| 25 Dec 2026 | Stage 4: when the review starts | **on Resolve, by itself** / a button only | on Resolve when required (the default); a tick on Resolve when optional; never on Stand down | Q7: a review of every major incident is expected (**Closest to ITIL**); a declaration made in error has nothing to learn from | Ed (Q7), me for Stand down |
| 25 Dec 2026 | Stage 4: the questions | fixed / **a template in Settings, copied onto each review** | a template (Settings -> Review), five ITIL questions seeded, copied when a review starts | teams ask different questions; a review already written must never change under its author | me, house rule "configurable where opinions differ" |
| 25 Dec 2026 | Stage 4: "working days" | Monday to Friday / the SLA calendar with bank holidays | Monday to Friday | the SLA calendars are per company and per priority; a review is a team's own deadline - the owner can move the date | me |
| 25 Dec 2026 | Stage 4: actions and the unknown root cause | a list on the review / **tasks and a problem** | tasks on the major incident's ticket; a problem linked to it | the design: "actions become tasks, root cause not known becomes a problem" - followed up where the work is done | me, following the design |
| 25 Dec 2026 | Stage 4: who may write it | the manager only / **its owner, the manager, anyone allowed to declare** | those three | the owner can be handed on (a new owner gets the bell) | me |
| 25 Dec 2026 | Stage 4: overdue reviews | an email every day / **Watchtower and the list** | Watchtower (amber) and the Review overdue filter; the bell only when it starts or is handed on | a daily nag teaches people to ignore it; Watchtower is where the team looks | me |
| 25 Dec 2026 | Stage 5: how a stage's steps are stored | a new action list in the playbook / **ordinary workflows on a "enters a stage" trigger, conditioned on the stage** | workflows: Step creates one and opens it in the Workflows editor | Q5: "steps from Workflows" - no second action editor, and anything new in Workflows is in playbooks for free | me, following Q5 |
| 25 Dec 2026 | Stage 5: the starter's on-declare steps | the design's "channel + status incident + notify the manager" / **channel + notify the manager** | the War Room channel on; the Service Status incident OFF (one tick to switch on) | a status incident is public the moment it exists; what the public reads is a person's decision - the Communication card prompts for it | me (deviates from the design table; said here) |
| 25 Dec 2026 | Stage 5: "Resolved" as a stage | five stages ending in Resolved / **four stages; Resolve ends it** | Declared, Investigating, Fix applied, Monitoring - then Resolve | Resolve already exists with its own rules (required roles, children, review); a "Resolved" stage would be a second way to say it | me |
| 25 Dec 2026 | Stage 5: an unticked checklist | blocks Next / **asked, never blocked** | Next names what is left and asks | at 3am the next step matters more than the box; the timeline keeps what was left | me |
| 25 Dec 2026 | Stage 5: criteria, roles and review questions per playbook | per playbook now / **shared by all playbooks for now** | shared; per playbook when someone needs it | the interval, children and review settings are what differ most between procedures; the lists stay one place to keep | me |
| 25 Dec 2026 | Stage 5: per-company playbooks and the Process Mapper export | in this stage / **later** | not yet - one install-wide list; the Process Mapper drawing later | keep stage 5 to what runs the procedure; both are additions, nothing to undo | me |
| 25 Dec 2026 | Stage 6: which signals | the three in the design (Service Status major outage, many tickets about one CMDB object, a P1 out of hours) / **the first two** | the first two; "a P1 out of hours" later | "out of hours" needs the SLA calendars' business hours per company - its own small piece of work | me |
| 25 Dec 2026 | Stage 6: defaults | **outage suggests, CMDB off** / both on / both off | the outage suggests; the CMDB signal is off; neither declares by itself | the design's settings table ("Service Status major outage only"); Q3: suggest only (**Closest to ITIL**) | Ed (Q3), the design |
| 25 Dec 2026 | Stage 6: a dismissed suggestion | can come back / **never suggested again** (an outage: that status incident; CMDB: that object for a day) | never again for the same thing | a dismissal is a person's judgement; a nag teaches people to ignore the bell | me |
| 25 Dec 2026 | Stage 6: "widgets" and more for the AI | build them now / **a Report Pack block now, the rest later** | the Post-incident reviews block; the AI tool already reads the review state and the stage (stage 4-5) | Report Packs are FreeITSM's reporting; the Dashboard and Watchtower already carry the live numbers | me |

## Related pages

- [Tickets](Tickets) · [Linking tickets](Linking-Tickets) · [War Room](War-Room) · [Service Status](Service-Status) · [Problem Management](Problem-Management)
- [Workflows](Workflows) · [Process Mapper](Process-Mapper) · [Checklists and SOPs](Checklists-and-SOPs) · [Watchtower](Watchtower) · [Report Packs](Report-Packs)
