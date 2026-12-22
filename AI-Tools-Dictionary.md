# AI tools dictionary

*Generated from the code by `scripts/gen_ai_tools_dictionary.php` on 8 December 2026 (FreeITSM 6.1.0). Do not edit by hand - rerun the script.*

Every question an AI can ask FreeITSM, module by module. A **tool** is one ready-made question FreeITSM knows how to answer safely - it checks who is asking and returns only what that person could see on screen. How the pieces fit together, and the rule for adding tools, is on [How AI fits together](How-AI-Fits-Together).

| Toolbox | Who uses it | Tools |
|---|---|---|
| **Shared tools** (`mcpTools()`, `includes/mcp/tools.php`) | **MCP** (an outside AI, by API key) and **Talk** (voice, signed in) | 54 read-only |
| **Room-safe tools** (`warbotTools()`, `includes/warbot/tools.php`) | **Warbot** in the War Room - answers everyone in a channel can read | 18 read-only, 17 of them also shared |
| **Projects assistant** (`projectChatTools()`, `includes/projects/assistant_chat.php`) | the Projects assistant only | 6 read, 13 propose (a person applies them) |
| **CMDB assistant** (`cmdbAssistTools()`, `includes/cmdb/assistant.php`) | the CMDB assistant only | 7 read, 4 memory |

No tool changes a record. The assistants' *propose* tools only suggest a change, which a person reviews and applies on the screen.

## Coverage by module

Sorted so the gaps come first. **Shared** = MCP and Talk; **Room** = Warbot also; **Assistant** = only inside that module's own assistant.

| Module | Shared tools | Room-safe | Assistant-only | |
|---|---|---|---|---|
| War Room | 0 | 1 | - | Warbot only |
| Wiki | 0 | - | - | **none** |
| Calendar | 1 | - | - |  |
| Checklists | 1 | - | - |  |
| Domains | 1 | - | - |  |
| Files | 1 | - | - |  |
| LMS | 1 | - | - |  |
| Network Mapper | 1 | - | - |  |
| People | 1 | - | - |  |
| Process Mapper | 1 | - | - |  |
| Reporting | 1 | - | - |  |
| Watchtower | 1 | - | - |  |
| Workflow | 1 | - | - |  |
| CMDB | 2 | 1 | 11 |  |
| Contracts | 2 | 1 | - |  |
| Forms | 2 | - | - |  |
| Morning Checks | 2 | 1 | - |  |
| Problems | 2 | 1 | - |  |
| Service Status | 2 | 1 | - |  |
| Software | 2 | - | - |  |
| Starters | 2 | - | - |  |
| Assets | 3 | 1 | - |  |
| Logistics | 3 | - | - |  |
| Knowledge | 3 | 1 | - |  |
| Changes | 4 | 1 | - |  |
| Tasks | 4 | - | - |  |
| Projects | 6 | 5 | 19 |  |
| Tickets | 8 | 4 | - |  |

**2 of 28 modules have no shared tool at all**, so MCP and Talk cannot answer anything about them.

Two gaps are deliberate: **War Room** stays out of MCP and Talk because its search covers private messages (see `mcpWarbotToolMap()`); **Wiki** is the old System Wiki module, due to be retired - the Engineering wiki that replaces it is searched by `search_wiki` (administrators only).

## Shared tools (MCP and Talk)

Each is offered only to a caller with access to its module. **Per company** = scoped to the companies the caller can reach; **install-wide** = the same for everyone (a rota, the services list). **Key tick** = the API key needs that tick as well. **Sensitive** = it starts off for Talk and Warbot until allowed on [System -> AI tools](AI-Tools-Settings).

### Assets

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `asset_lookup` | Find a machine by hostname, asset tag or service tag, and return its operating system, status, location and warranty date - and, for a reader with Logistics, the open shipment it is in and whether it is locked (22 Dec 2026). | per company | - | yes |
| `asset_summary` | One asset in full, found by hostname, asset tag or service tag: type, status, company, location, make and model, operating system, who holds it, last seen and last user, purchase, warranty and lease dates, supplier, its configuration item and the software found on it. Use it for "tell me about LAPTOP-042", "who has asset LT0001", "is that machine still under warranty". | install-wide | - | - |
| `warranty_expiring` | Assets still in service whose warranty or lease ends in the next N days, soonest first, with who holds each. Use it for "what warranties run out this quarter", "which leased laptops are due back". | install-wide | - | - |

### Calendar

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `whats_on` | Calendar events today, tomorrow or over the next week - the time (or all day), title, location and category, day by day. Use it for "what is on today", "anything in the calendar this week". It is the shared team calendar; for who is on call use on_call. | install-wide | - | - |

### Changes

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `recent_changes` | Changes whose work or outage window falls in the last N days. Use this for "what changed", "did anything go out this morning", which is usually the first useful question in an incident. | per company | - | yes |
| `my_approvals` | Changes waiting for the person: those where they are the approver, and those where they sit on the CAB and have not voted yet. Use it for "what is waiting for my approval", "do I have any CAB votes". | install-wide | - | - |
| `change_summary` | One change in full: status, type, priority, risk, the work and outage windows, who asked for it, who is doing it, who approves it, the CAB and their votes, its description, reason and rollback plan, the linked tickets and configuration items. Use it for "tell me about CHG-0042" or "what is the rollback plan for change 42". | install-wide | - | - |
| `upcoming_changes` | Changes in their work window now, and those starting in the next N days - soonest first, with status, risk, the outage window and who is doing them. Use it for "what changes are happening this week" or "is anything going on tonight". FreeITSM has no change freezes to report. | install-wide | - | - |

### CMDB

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `impact_of` | What depends on a CMDB object - the blast radius if it is down. Use this for "what else does this affect". | per company | - | yes |
| `ci_summary` | One configuration item (CI) from the CMDB by name: its class, company, parent, whether it is in service, planned or retired, every relationship one hop away in both directions with the verb and which way a failure travels, and the asset linked to it. Use it for "what is EXCH01 connected to", "what runs on the SAN". | install-wide | - | - |

### Contracts

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `supplier_contact` | Find a supplier, their contract, and the people to ring - direct dial, switchboard, mobile and email. Use this for "who is our supplier for X", "what is the support number", "do we have a contract for this". | install-wide | - | yes |
| `renewals_due` | Contracts with a notice date or an end date in the next N days - the ones someone must decide about (renew, give notice, re-tender) - soonest first, with the supplier or customer, owner, value and whether the notice date has already passed. Use it for "what contracts are up for renewal", "anything I need to give notice on this month". | install-wide | - | - |

### Domains

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `expiring_soon` | Domain registrations and certificates (checked by Domains or recorded by hand) that end in the next N days, or ended in the last 30, soonest first - with the registrar or issuer, whether the domain auto-renews, and its owner. Use it for "which domains expire this month", "are any certificates about to run out". | install-wide | - | - |

### Files

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `find_file` | Find folders and files in Files by NAME (not their contents) - anywhere the person can see - with the folder path, size and when changed. Wildcards: * and ? (e.g. *.pdf, invoice-2026-*). Use it for "where is the network diagram PDF", "do we have the firewall config backup". | per company | - | - |

### Forms

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `requests_waiting` | Requests (form submissions) waiting for the person's approval - as their approver, a member of the approving team who has not voted, or the current step of a multi-step approval: the form, who asked, when, and which step. Use it for "what requests need my approval", "is anything waiting for me in Forms". Changes waiting for approval are my_approvals. | per company | - | - |
| `request_status` | Where one request (form submission) has got to: approved, rejected or waiting - and if waiting, on whom and at which step - plus the ticket it raised. Use it for "where has request 812 got to", "has the laptop request been approved". Give the request number. | per company | - | - |

### Knowledge

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `read_article` | Read one Knowledge article in full - its steps as plain text. Use it after search_knowledge when the person wants to know HOW to do something, so you can walk them through it instead of sending them to read it. | install-wide | - | - |
| `search_knowledge` | Search published Knowledge articles - titles AND text, any word order, the same search as the Knowledge page - with a line from each showing where the words appear. Use it for "do we have an article about X", "is there a runbook for X", "how do we do Y". Try a second search with other words (VPN for remote access) before saying there is none. | install-wide | - | yes |
| `reviews_due` | Knowledge articles overdue for review or due in the next N days, soonest first, with their owner - by default the ones the person owns, or every article they can read. Use it for "which of my articles need reviewing", "what knowledge is out of date". | install-wide | - | - |

### LMS

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `training_due` | Training (LMS courses) due in the next N days or overdue and not yet finished - your own by default; your teams' only if you manage the LMS. Use it for "what training do I have to do", "is anyone in my team behind on training". | install-wide | - | - |

### Logistics

*(22 Dec 2026, #554)* Read only, through `LogisticsService`: every company the reader may see, narrowed by the key's companies - not the company last chosen on screen. [Logistics](Logistics) · [developer guide](Logistics-Developer-Guide#9-ai-tools-mcp-and-talk).

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `search_shipments` | Shipments by words (reference, tracking reference, what is in it, a person at either end, an asset), direction, or one of the Dashboard's filters - open, being prepared, in transit, delivered but not received, exception, waiting for acknowledgement, overdue, closed in 30 days. | per company | - | - |
| `get_shipment` | One shipment by its reference (SHP-00012) or courier tracking reference: from and to, courier and tracking link, state, dates, acknowledgement, whether its assets are locked, the assets and the history. | per company | - | - |
| `logistics_attention` | What needs chasing: the Dashboard counts, then the shipments in exception, past their expected date, delivered but not received, and waiting for acknowledgement. | per company | - | - |

### Morning Checks

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `morning_checks` | The results of the morning checks for a given day, and which ones failed. Use this for "did the checks pass this morning" - an incident at 09:30 is often something the 08:00 checks already caught. | install-wide | - | yes |
| `morning_check_history` | Morning check results over the last N days, per check, worst first: how many days each was not clear, its results by status, and the last time it was not clear with the note. Use it for "which checks keep failing", "how has the backup check done this month". For one day use morning_checks. | install-wide | - | - |

### Other (several modules)

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `global_search` | Full-text search across tickets (subjects, messages, notes, attachments), tasks, changes, problems, contracts, projects, knowledge and documents. Use it for "where did anyone mention X" when you do not know which module or record. Accepts in:<group>, after:YYYY-MM-DD, before:YYYY-MM-DD and company:<name> in the query. | install-wide | `sensitive` | - |
| `search_wiki` | Search the Engineering wiki - how this FreeITSM install is built (its tables, files and functions) and the team's engineering handbook - by words, with the page name and a line showing where they appear. Administrators only. Use it for "which table holds leases", "what does our handbook say about comments". | install-wide | - | - |
| `find_diagram` | Find which diagrams show something: network diagrams (latest versions) whose title or description has the words or that place a CMDB item with that name, and process maps whose title, description or a step has them. Use it for "which diagrams show the core switch", "is there a process map for onboarding". | per company | - | - |
| `checklist_progress` | The checklists on one ticket or one task: each checklist with its steps done and outstanding, which are mandatory, who did each and any results recorded. Use it for "how far through the new starter checklist is ticket 1234", "what steps are left on task 88". Give either ticket or task. | install-wide | - | - |

### People

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `person_summary` | One person: job title, department, company, manager, email and phone, and what they have - open tickets, assets, licences, courses, access and projects. Use it for "who is Jane Smith", "what does Sam have", "who is her manager". Give a name, email address, username or employee ID. | per company | `key tick: mcp.people_details`, `sensitive` | - |

### Problems

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `known_errors` | Search Problem Management for known errors, root causes and workarounds. Use this for "have we seen this before", "is there a workaround", "is this a known error" - ask it EARLY, before diagnosing from scratch. | per company | - | yes |
| `problem_summary` | One problem record in full: status, priority, whether it is a known error, who has it, its description, root cause and WORKAROUND, the linked tickets (open ones first), linked changes and the latest notes. Use it for "tell me about PRB-00012", "is there a workaround for the printer problem". | install-wide | - | - |

### Projects

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `list_projects` | List projects with their health (green / amber / red, worked out from the plan), status, progress, target finish, project manager and any tolerance exceptions. Use it for "which projects are off track", "what is Sam running", "what finishes this month". | install-wide | - | yes |
| `project_overview` | One project in full: goal, health and why, progress, dates, its stages with their gates, its milestones (reached, missed or due), open risks and issues, budget against actual, linked changes not yet approved, and recent history. Use it before writing a status report or answering "how is X going". | install-wide | - | yes |
| `project_raid` | A project's RAID log - risks (with probability x impact score), assumptions, issues, dependencies, decisions (who decided, when and why) and lessons, with what is escalated. | install-wide | - | yes |
| `project_budget` | A project's budget: planned against actual in its own currency, each budget line, and the labour from time logged on its tasks. It does not list hourly rates; with labour costed per analyst and only one person's time logged, cost divided by hours is that person's rate - as on the Budget tab. | install-wide | - | - |
| `project_tasks` | A project's tasks - overdue first, then by due date - with stage, status and who has them. | install-wide | - | yes |
| `project_dates` | Project dates coming up across every project - stage ends, milestones and target finishes in the next N days - and milestones already missed. Use it for "is any project doing something big this week". | install-wide | - | yes |

### Reporting

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `report_packs` | The Report Packs the person can open - their own and those shared with them - with the description, owner, whether they may edit it, and when it last changed. Names only: it does not run a pack or read its figures (open it in Reporting for that). Use it for "what report packs do we have", "is there a pack about SLAs". | install-wide | - | - |

### Service Status

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `service_status` | The current state of published services and any open service-status incidents. Use this for "is the VPN down", "what is degraded", "what are we telling customers". | install-wide | - | yes |
| `status_history` | Service Status history over the last N days: each service's uptime and downtime and the incidents that touched it, worst first - the same figures as the Service Status page. Use it for "how reliable was email this month", "which services had outages this quarter". For right now use service_status. | install-wide | - | - |

### Software

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `licence_status` | Software licences: seats used and free, any over their quantity, and renewal dates - optionally for one application or publisher, or only those renewing soon. Use it for "how many Visio licences are left", "which licences renew this quarter", "are we over on anything". | install-wide | - | - |
| `who_uses` | Who uses an application: the people and devices holding its licence seats, and the machines it is installed on (as the inventory reports them). Use it for "who has Visio", "which machines have Chrome 119", "who is using our Adobe seats". | per company | - | - |

### Starters

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `starters_upcoming` | Open starter, mover and leaver cases due within the next N days (overdue ones included): who, which company, the date, how many steps are done, and who owns the case. Use it for "who starts on Monday", "who is leaving this month", "are we ready for the new starters". | install-wide | `key tick: mcp.people_details`, `sensitive` | - |
| `case_status` | One starter, mover or leaver case: the person, date, status, its steps done and outstanding (with who has each), and its tickets. Use it for "is Sam's starter case ready", "what is left for the leaver on Friday". Give the case number or the person's name. | install-wide | `key tick: mcp.people_details`, `sensitive` | - |

### Tasks

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `my_tasks` | The open tasks the person is working on - assigned to them or where they are a collaborator - soonest due first, with status, priority and due date. Use it for "what tasks have I got", "what am I working on", "what is on my plate". | install-wide | - | - |
| `tasks_due` | Open tasks that are overdue or due soon - the person's own, their teams', or every task they may see. Use it for "what tasks are overdue", "what is due this week", "is my team behind". | install-wide | - | - |
| `task_summary` | One task in full: status, priority, dates, who it is assigned to, its description, subtasks done and outstanding, collaborators, project and stage, and its latest history. Use it for "tell me about task 512" (find its number with my_tasks or tasks_due first if the person names it by title). | install-wide | - | - |

### Tickets

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `open_incidents` | Count and list the open tickets at a given priority, newest first. Use this to answer "how many P1s are open" or "what is outstanding". | per company | - | yes |
| `ticket_spike` | Compare how many tickets have been raised in the last hour against the usual rate for the same hour on previous days. Use this to answer "are we seeing a spike", "how many people are affected", or to check whether something is bigger than it looks. | per company | - | yes |
| `related_tickets` | Tickets linked to a given ticket number - duplicates, children, related. Use this to find out whether several reports are the same thing. | per company | - | yes |
| `on_call` | Who is on call today, and who is on shift, from the rota. | install-wide | `feature: rota` | yes |
| `my_tickets` | The open tickets the person owns, most urgent priority first, with how long each has been open and where it stands against its SLA. Use it for "what is in my queue", "what am I working on", "do I have any P1s". | install-wide | - | - |
| `sla_watch` | Open tickets that have breached their SLA target, or will within the next N hours - every ticket the person may see, or only their own. Use it for "what is about to breach", "are we missing any SLAs", "anything urgent". | install-wide | - | - |
| `ticket_summary` | One ticket: subject, priority, status, owner, age, SLA, and - where this connection may read ticket text - its requester and what has happened (the latest AI summary from the ticket, or its last few messages and notes). Use it for "tell me about ticket 1234", "where are we with the VPN ticket" (find its number first). | install-wide | - | - |

### Watchtower

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `alerts_now` | What is red or amber on Watchtower right now - urgent tickets, unapproved changes, failed morning checks, services down, overdue tasks, expiring contracts, domains, warranties and the like - red first. Use it for "is anything on fire", "what needs my attention this morning". Optionally only your own work or your team's. | per company | - | - |

### Workflow

| Tool | What it answers | Scope | Extra permission | Warbot |
|---|---|---|---|---|
| `workflow_failures` | Workflows whose runs failed or were aborted in the last N days, the one failing most first: how many times, the trigger, when last, and the last error message. Use it for "did any workflows fail overnight", "why is the new-starter workflow failing". | install-wide | - | - |

## Warbot only

| Tool | What it answers |
|---|---|
| `search_chat` | Search the war room conversations this person can see. Use this for "what did we say about X", "who mentioned the certificate", or when somebody joins late and asks what has happened. |

## Projects assistant (its own toolbox)

| Tool | Kind | What it does |
|---|---|---|
| `list_tasks` | read | The project's tasks with their ids, stage, status, dates, estimate and assignee. |
| `list_stages` | read | The project's stages, phases or sprints with ids, dates and status. |
| `list_raid` | read | The RAID log: risks, assumptions, issues, dependencies, decisions, lessons, with scores and owners. |
| `list_milestones` | read | The milestones with due dates and whether reached. |
| `list_analysts` | read | Analysts who could be given work or roles, with ids. Optional search by name. |
| `list_suppliers` | read | Suppliers (contractors) that could be given work, with ids and their contacts' ids. Optional search by name. |
| `propose_project_details` | propose | Propose setting the project's own details. Give only what should change. |
| `propose_stage` | propose | Propose a new stage (or phase, or sprint). |
| `propose_task` | propose | Propose a new task. Stage by id or by name (a stage proposed in this turn counts). |
| `propose_task_contractor` | propose | Propose giving an existing task (by id from list_tasks) to a contractor: a supplier, and optionally a person there. supplier_id 0 takes it off the contractor. |
| `propose_task_dates` | propose | Propose new start and/or due dates for an existing task (by id from list_tasks). |
| `propose_milestone` | propose | Propose a milestone: a date the project promises. |
| `propose_raid` | propose | Propose a RAID entry. Risks have probability and impact 1-5. |
| `propose_scope_item` | propose | Propose a deliverable for the scope, with its MoSCoW priority. |
| `propose_dependency` | propose | Propose that a task cannot start until another finishes. Tasks by id, or by title (a task proposed in this turn counts). |
| `propose_budget_line` | propose | Propose a budget line. |
| `propose_benefit` | propose | Propose a benefit the project should deliver, with how it is measured. |
| `propose_member` | propose | Propose adding someone to the project team with a role (by name, e.g. Project Manager, Team member): an analyst (analyst_id), or a contractor - a supplier (supplier_id) and optionally a person there (contact_id), from list_suppliers. Giving tasks to a contractor does not put them on the team; when a firm is doing real work on the project, offer this too. |
| `propose_tools` | propose | Propose switching on tools for this project. |

**Overlap:** the shared set also has 6 Projects tools (`list_projects`, `project_overview`, `project_raid`, `project_budget`, `project_tasks`, `project_dates`). Since Wave 1 the assistant's `list_tasks`, `list_stages`, `list_raid` and `list_milestones` read through the same functions, keeping the ids its proposals need - see *Two untidy spots* on [How AI fits together](How-AI-Fits-Together).

## CMDB assistant (its own toolbox)

| Tool | Kind | What it does |
|---|---|---|
| `list_classes` | read | The CMDB classes (shared by every company): key, name, how many configuration items THIS company has in each, and each property as key:type. |
| `get_class` | read | One class in detail: its properties (label, type, required, what an object reference points at and whether it spreads impact, dropdown options) and the asset types mapped to it. |
| `list_relationship_types` | read | The relationship verbs (verb / inverse verb) and whether a failure travels along them. |
| `list_asset_types` | read | The asset types this company uses and the CMDB class each is mapped to ("Create linked CI"), or that it is not mapped. |
| `list_objects` | read | Names of this company's configuration items in one class (at most 50), optionally searched by name. |
| `list_records` | read | The real FreeITSM records of one type that a configuration item in THIS company may point at through a property of that type (at most 50, optionally searched by name): people and contracts of this company, locations of this company plus shared ones, any analyst, team or supplier, the companies the user can reach. Look them up before proposing a CI with such a property. |
| `list_facts` | read | Everything noted about this company, with ids (for forget), optionally one topic. |
| `remember` | memory | Note one fact about this company at once - what the user told you that matters for its CMDB. The same topic and subject again replaces the statement (use that to correct one). The user sees it and can undo it. |
| `forget` | memory | Forget a fact that is wrong or no longer true, by its id (from list_facts or the noted facts). |
| `propose_schema` | propose | Propose ONE plan of classes, properties and relationship types to ADD to the CMDB. It goes on a card the user previews and applies or dismisses. Add-only: a class already there gets only the new properties; nothing already there is changed or removed - say in your reply what you would change instead. People, teams, locations, companies, suppliers, contracts and analysts are property types (person, team, location, company, supplier, contract, analyst), never classes. object_ref points at another CI class (target: its key or name, here or in this plan); spreads_impact when its failure affects this CI. |
| `propose_objects` | propose | Propose configuration items (CIs) to create in THIS company - the services, applications, servers and so on the user told you about. Never invent names: only what the user said. Never people, teams, locations, companies, suppliers or contracts - they are records a CI points at through a property of that type (list_records names them); CIs in a class named like one (Person, Location...) are refused. At most 25 per call. It goes on a card the user previews and applies or dismisses; one whose name is already in that class here is skipped. class_key and property keys from list_classes / get_class; values as text (a dropdown: one of its options; a person, team, location, supplier... property: the record's name; an object_ref: the CI's name). parent and relationship targets name another CI in this proposal or already in this company; verbs from list_relationship_types. |

**Overlap:** the shared set also has 2 CMDB tools (`impact_of`, `ci_summary`). Since Wave 2 the assistant read tools `list_classes`, `get_class`, `list_relationship_types`, `list_asset_types` and `list_objects` read through `CmdbService` (`classesFor()`, `classDetailFor()`, `relationshipTypes()`, `assetTypeNames()`, `objectNamesFor()`), the same service `ci_summary` reads - see *Two untidy spots* on [How AI fits together](How-AI-Fits-Together).

## See also

- [How AI fits together](How-AI-Fits-Together) - the rule: tools first, screens and voice are doors
- [Talk](Talk) - the voice door
