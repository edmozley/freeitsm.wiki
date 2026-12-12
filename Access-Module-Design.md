# 🔐 The Access module, and access reviews - design

**Status: stage 1 BUILT** (12 December 2026, after 6.5.1) - the Access module, with access services moved in and nothing lost: [developer guide](Access-Services-Developer-Guide#the-access-module-access-module-design-stage-1), [Access services](Access-Services). Every question answered, see [section 8a](#8a-answers-12-december-2026). **Stage 2 (access reviews) BUILT** (12 December 2026, after 6.5.1): [user page](Access-Services#access-reviews), [developer guide](Access-Services-Developer-Guide#access-reviews-access-module-design-stage-2). **Stage 2a (the audit trail) and stage 3 BUILT** the same day: sensitivity and privileged access, Access -> Leavers, the Watchtower Access card, Report Pack Access blocks and the MCP tool `access_overview` ([user page](Access-Services#privileged-access)). **Stage 4 BUILT** the same day: access for a limited time, a policy accepted first, a Knowledge article per service, an Access section on a person's page - and Access -> Settings in tabs.

**Where stage 3 differs:** a Report Pack block can now require a capability as well as a module (`rpBlockAllowed()`), so the Access blocks need *Manage access services* like the Access pages; privileged-access reporting is a table that names people, which Ask AI never reads (only headings and row counts); the MCP tool is `access_overview` (not `access_reviews_due`) and covers leavers and privileged access as well as reviews; demo data has no leaver, because only Core may add demo people.

**Where stage 2 differs:** the settings switch is *Start reviews by themselves* - it governs only reviews started by the schedule; a review can always be started by hand, and the daily run still emails reviewers of any review that is open. Campaigns carry no `tenant_id`: each item's service does, and the fallback reviewer is chosen per company from it. The reviewer's manager notice (listed under stage 3) was built in stage 2. A reviewer's own access is not sent to the fallback reviewer: it is flagged *You* on the same review and decided by an Access manager in the module (always allowed for that row). A removal that would break *Keep at least* waits for the owner, and with no owner the Remove is refused. Endpoints: `api/access/reviews.php` and `api/access/settings.php`; on the portal, `review_decide` / `review_keep_all` on `api/self-service/access.php`. Removal is either direct (default) or the service's own give-up approval; a give-up request goes to the owner only when someone other than the owner, deputy or owning group decided it.

**Where stage 1 differs:** the screen's endpoint stays at `api/forms/access_services.php` (the form designer's *Give access to* list uses it too, and nothing outside FreeITSM calls it); the old `forms.access_services` grant also keeps working through a capability **alias** until Database Verification rewrites it; the Access module is added only for restricted analysts and teams who **hold** the permission (all-access ones need nothing); demo data covers services only - reviews add theirs in stage 2.

Access services ([#505](https://github.com/edmozley/freeitsm/issues/505), requested by @bigtrodat) already record who has which access, change directory groups, and let owners manage their services on the portal. This design does two things:

1. **Gives access its own module.** Access services move out of **Forms -> Settings** into a new **Access** module, with nothing recorded lost or changed.
2. **Adds access reviews.** Every so often, each service's owner confirms who still needs access, and anyone they say no to is removed through the normal removal process, with a permanent record for auditors.

It is built so that segregation of duties, risk scoring and connectors to other systems can be added later without starting again.

---

## In plain words

Every quarter, the owner of "Finance share" gets an email: *12 people have access to Finance share - please check they all still need it.* They open the list on the portal and, for each person, choose **Keep** or **Remove**. Each row says how long the person has had the access, why they got it, and whether anything has changed - they have left, moved team, or were found in the directory without FreeITSM adding them. When they finish, the people they removed are taken out of the group exactly as if they had asked to leave. FreeITSM keeps a record of who reviewed what, when, and what they decided.

## Decided so far (12 December 2026)

| # | Decision |
|---|---|
| D1 | **Access reviews are worth building** - the consolidation list's second idea, after policy sign-off. They replace the review part of paid identity-governance tools (SailPoint, Saviynt, Lumos) for a team-sized install. |
| D2 | **Access gets its own module** (option B, closest to ITIL: access management is its own process). Access services leave Forms -> Settings. |
| D3 | **Nothing recorded is moved or lost.** The module reads and writes the same tables. Everyone who can manage access services today keeps that ability, and the REST API address used by integrations never changes. |
| D4 | **Small first, with room to grow.** Quarterly reviews first; segregation of duties, risk scoring and connectors later, on foundations laid now (section 5). |
| D5 | **Two honesty rules** (from the downsides discussed): a review always says how far its list can be trusted (section 3.5), and a **Remove** decision always becomes a real removal that is chased until done (section 3.6). |

## 1. What FreeITSM has today

| What | Where |
|---|---|
| Services, with an owner (person or team), a deputy, removal rules and *Keep at least N* | `access_services` - **Forms -> Settings -> Access services** |
| Each service's groups and how each is changed (Entra ID, Active Directory, Workflow, By hand) | `access_service_groups` |
| Who has what: since when, why, and how it ended | `access_grants` - with `source` (request, added by hand, found in the directory) and an empty `expires_at` kept for later |
| Every change FreeITSM made or tried | `access_changes` |
| Portal requests to give access up, waiting on owners | `access_requests` |
| Compared with Entra after every import (*Found in the directory* / *Removed in the directory*) | the Entra import |
| **My access** and **Services I own** on the portal | `self-service` |
| Permission: *Manage access services and who has them* | `Cap::FORMS_ACCESS_SERVICES` |
| REST: `POST /access-changes/{id}/result`, the workflow trigger *Access change approved* | `api/v1/resources/forms.php`, Workflows |

## 2. Part A - the Access module

A new module, **Access**, in the waffle menu, with its own colour, help, settings, permissions, Feature Bingo cards and Watchtower card.

| Tab | What it holds |
|---|---|
| **Services** | Today's access services list and editor, unchanged |
| **Who has what** | Every current grant across services: search a person to see everything they hold, or a service to see its members (today's Members window) |
| **Reviews** | Review campaigns: current, due and finished (Part B) |
| **Settings** | Review defaults, reminders, and later segregation-of-duties rules |

### 2.1 Moving without losing anything

| What | How it is kept safe |
|---|---|
| **The data** | Not moved. The same five tables, read and written by the new screens. No conversion, no Database Verification step for the move itself. |
| **Permissions** | Database Verification gives the new module to everyone who can manage access services today (`forms.access_services` or the Forms settings umbrella). The old capability key keeps working until roles are re-saved. |
| **REST API** | `/access-changes/{id}/result` stays at exactly that address. It is what an outside system calls back on. |
| **Workflows** | The trigger *Access change approved* keeps its name and behaviour. |
| **Links** | `forms/settings/?tab=access_services` forwards to the new module. Help and wiki links are updated. |
| **Catalogue items** | Unaffected: they point at a service by its id. "Give access to" stays on the form designer and lists the same services. |
| **Portal** | *My access* and *Services I own* are unchanged (reviews are added to Services I own). |
| **Feature Bingo** | The access-service cards move to the Access module's set. Ticks come from the data, so none are lost. |

**Proof, as part of the build:** on the test install with sample services, grants and changes, a test checks before and after the move that every service, grant and change reads the same, that someone with today's permission can still open everything, that the REST call still works, and that the old address forwards.

## 3. Part B - access reviews

### 3.1 A review campaign

A **campaign** is one round of review: *Q1 2027 - all services*, or *Finance share, March*. It has:

- which services it covers (all, chosen ones, or those due by their own schedule);
- a **due date**;
- a reviewer for each service (section 3.3);
- its state - open, finished, or closed with items left - and progress (*9 of 12 services done*).

Each service has its own **review schedule** (default: every 3 months; or 1, 6, 12 months, or never). FreeITSM starts the campaign for services that are due, so most installs never make one by hand. A campaign can also be started by hand, for an audit or after an incident.

### 3.2 What the reviewer sees

One row per person who has the access, with:

- **since when** and **why** (*Request #1234*, *Added by ...*, *Found in the directory*);
- **flags**: *Has left* (no longer active), *Moved* (department or manager changed since the access was given), *Never reviewed*, *Found in the directory* (FreeITSM did not add them);
- **Keep** or **Remove** (a reason is required for Remove; optional for Keep).

Flagged rows are listed first. The reviewer can save part-way and come back.

### 3.3 Who reviews

The service's **owner**, or their **deputy**, or anyone in the owning team - the same people who see it under *Services I own* today. If the service has **no valid owner** (left, never set), it goes to the **fallback reviewer** (section 8, question 5) and the campaign shows it as *needs an owner* - never silently skipped.

Reviews are done on the **portal**, under *Services I own -> Reviews*, from a link in the reminder email. Reviewers do not need the Access module or an analyst account.

### 3.4 Reminders and chasing

Uses the same pattern as LMS reminders: an email when the review opens, a reminder before the due date, then chasing every few days after it. Optionally, the reviewer's manager is told once a review is a set number of days overdue. Overdue reviews show on Watchtower's Access card and in the module.

### 3.5 How far the list can be trusted (honesty rule 1)

A review only covers the access FreeITSM knows about. Each service in a review is marked:

| Mark | Meaning |
|---|---|
| **Checked against Entra ID / Active Directory** | The service's groups are compared with the directory after each import, so access given outside FreeITSM shows up as *Found in the directory*. |
| **FreeITSM's record only** | Groups changed *By hand* or through a Workflow: FreeITSM cannot see access given in the other system. The reviewer and the campaign report both say so. |

### 3.6 Remove means removed (honesty rule 2)

A **Remove** decision starts an ordinary removal - the same path as an owner removing someone on *Services I own* today: the directory change for Entra and AD groups, a task for *By hand*, a callback for *Workflow*. The review counts as the approval, so the service's *Giving it up* setting is not asked again. *Keep at least N* still applies: a removal that would go below it is held and shown to the owner.

The campaign tracks every removal until it is done. A removal that fails or is never finished keeps the review **not complete**, and shows on Watchtower - so a review can never say "removed" while the person still has the access.

### 3.7 The record

Every decision is kept, append-only (like policy acceptances): who reviewed, which person and service, the decision, the reason, when, and the access source at the time. It survives the service or the person being deleted. Each campaign has a report and a **CSV export** for auditors: *every decision in Q1, and the removals it led to, with when each was done*.

### 3.8 Elsewhere in FreeITSM

- **Watchtower:** an Access card - reviews overdue, removals not done, services with no owner.
- **Report Packs:** an Access area with *Review progress* and *Access removed by reviews*.
- **MCP / AI:** a read-only `access_reviews_due` tool (what is due, how far along). It does not list who has access to what (section 6).
- **Bell:** a review assigned to an analyst, and failed removals, use the existing notifications.

## 4. Settings (Access -> Settings -> Reviews)

| Setting | Level | Default |
|---|---|---|
| How reviews are scheduled | Module | **Each service has its own schedule**; or *the same schedule for every service* (answer 2) |
| Review schedule | Per service (or module, per the setting above) | Every 3 months |
| Days to complete a review | Module | 14 |
| Reminder before the due date / chase every | Module | 3 days before / every 7 days |
| Tell the reviewer's manager when overdue | Module | Off; after 7 days when on |
| Allow a "Keep everyone" button | Module | **Off**. When on: a confirmation box, and a separate audited decision for every person it keeps (answer 3) |
| A removal decided in a review | Module | **Goes ahead straight away** (the review is the approval); or *goes through the service's Giving it up approval* (answer 6) |
| Fallback reviewer | Module | A named person per company, else everyone who manages Access (answer 5) |
| Starting sensitivity for a service | Module | **Medium**; or low, high, or *not set until someone chooses* (answer 8) |
| Reason required to keep | Module | Off |
| Analysts can review in the Access module | Module | **Off** (answer 7) |

## 5. Laid now, built later

| Later | What is laid now so it fits |
|---|---|
| **Segregation of duties** - "nobody holds both *Approve payments* and *Create suppliers*" | Grants are already per person and service; a rules table and a check on grant come later. |
| **Risk scoring** | A **sensitivity** field on each service (low / medium / high, default medium) from the start. Later it drives review frequency and puts risky people first. |
| **Connectors** - Entra enterprise apps, Google Workspace, CSV import of an app's user list | Grants already record their `source`; a new source type per connector. Reviews already mark how trusted a list is. |
| **Time-limited access** ("for 90 days") | `access_grants.expires_at` already exists. |
| **Leavers** | The *Has left* flag here; a leavers case can later remove everything at once. |

## 6. Security and privacy

- **Who has what is sensitive.** The *Who has what* tab needs the module's own permission; a reviewer only ever sees the members of services they review.
- **Company scope:** services belong to a company (`tenant_id`); campaigns, reviewers and reports follow it.
- **AI:** no tool lists people's access. The MCP tool reports counts and progress only.
- **Reviewers cannot review their own access**: a row for the reviewer themselves goes to the fallback reviewer.

## 7. Build stages

| Stage | What | Why first |
|---|---|---|
| **1** | Part A: the Access module, with access services moved and nothing lost (the proof test) | The home everything else lives in, and the riskiest part to get right |
| **2** | Part B: campaigns, schedules, the portal review screen, Keep/Remove, removals through the normal path, the record and CSV, reminders | The feature itself |
| **2a** | The audit trail: every change to a service itself and to Access -> Settings (`access_audit`), on the service's **Audit trail** tab and under Settings -> **History** - BUILT 12 December 2026 | A gap found after stage 2: service edits left no trail |
| **3** - BUILT 12 December 2026 | Sensitivity (low / medium / high = privileged) with stricter rules for high; the Watchtower Access card; **leavers still holding access**, with one Remove for everything a person has; Report Pack blocks (review progress, removed by reviews, privileged access, leavers holding access, access given per month); the read-only MCP tool. (Manager notices were built in stage 2.) | Elsewhere in FreeITSM - and the two findings auditors raise most |
| **4** - BUILT 12 December 2026 | Access for a limited time (an end date, the owner reminded before it, removed on the day, extendable); an **Access** tab on a person in People; a service can require a **policy** to be accepted before the access is given; a **knowledge article** per service, shown on My access | Each one makes the record do work |
| **Each stage** | `is_demo` on its tables and its part of the Access demo data; in-app help. The HTML + PDF guide once stage 2 is done | So the demo shows everything built so far |
| Later, only if asked | A panel beside a ticket with the requester's access; links to CMDB items; segregation of duties; connectors | When wanted |

### Decided 12 December 2026 (stages 3 and 4)

I asked for more value from the module - Ask AI, links to other modules, policies, knowledge, privileged access reports - "where data doesn't get recorded for its own sake". The test for each idea: does it make someone act (remove, chase, answer an auditor)? Agreed:

| Decision | |
|---|---|
| Stages 3 and 4 as in the table above | Agreed |
| **Privileged access is reporting and stricter rules, not a PAM tool** - no vault, session recording or temporary admin rights | Agreed - those stay with specialist products |
| **Ask AI stays small**: only over the Report Pack Access blocks (counts and trends) and the read-only MCP tool; no AI lists who has what (section 6) | Agreed |
| Tickets panel, CMDB links, segregation of duties | Later, only if asked |
| The audit trail (stage 2a) | A fix before 6.6.0; 6.6.0 itself waits until more is built |

Where people could reasonably want it differently, it is a setting (Access -> Settings), today's behaviour the default.

## 8. Questions

Each has a recommendation; the one closest to ITIL is marked.

1. **The module's name?** (a) **Access** (b) Access management (c) Identity and access. *Recommended: (a)* - short, and the waffle menu uses one word. *Closest to ITIL: (b)*, the ITIL v3 process name; ITIL 4 folds it into Information security management.
2. **Review frequency: per service, or one schedule for everything?** (a) **Per service, default quarterly** (b) one schedule for all. *Recommended and closest to ITIL: (a)* - ITIL asks for access to be reviewed regularly in line with risk, and a payroll system needs checking more often than a printer queue.
3. **A "Keep everyone" button?** (a) **No - a decision per person** (b) Yes, with a confirmation (c) Yes. *Recommended and closest to ITIL: (a)* - an attestation should be a decision about each person; "keep all" is how reviews turn into rubber-stamping. Keep stays one click per row.
4. **A review still unanswered after its due date?** (a) **Stays open, chased and escalated - nothing changes automatically** (b) everyone unreviewed is removed (c) everyone unreviewed is kept. *Recommended and closest to ITIL: (a)* - automatic removal can lock people out of systems they need; automatic keeping makes the review meaningless.
5. **Fallback reviewer for a service with no owner?** (a) **Everyone who manages the Access module** (b) a named person per company (c) both - a named person, else the managers. *Recommended: (c)*; today's default (a) until someone is named.
6. **Should Remove from a review skip the service's *Giving it up* approval?** (a) **Yes - the review is the approval; *Keep at least N* still holds** (b) No - it goes through the usual approval. *Recommended and closest to ITIL: (a)* - the owner deciding is the authorised decision ITIL looks for; a second approval for the same decision only slows removals.
7. **Can analysts review in the Access module as well as owners on the portal?** (a) **Owners on the portal only; managers of the module can reassign a review** (b) both. *Recommended: (a)* - the owner is the one who knows who needs access.
8. **Does stage 3's sensitivity field start medium for every service?** (a) **Yes** (b) unset until someone chooses. *Recommended: (a)* - a sensible default, so nothing waits on it.

## 8a. Answers (12 December 2026)

| # | Answer | What the design does |
|---|---|---|
| 1 | **Access** | The module is called Access. |
| 2 | Per service - and a setting if possible | A module setting: *each service has its own schedule* (default) or *the same schedule for every service*. |
| 3 | Make it a setting; if the button exists, a confirmation box, and every decision and change audited | *Allow a "Keep everyone" button*, **off** by default. When on, it asks for confirmation and writes a separate decision for each person it keeps, marked *kept with Keep everyone*, by whom and when - the record never shows one bulk entry. Turning the setting on or off is itself logged. |
| 4 | Agreed | An overdue review stays open, chased and escalated; nothing changes automatically. |
| 5 | Agreed - and don't box ourselves in if this changes later | Reviewers are worked out by an **ordered list of rules** (owner -> deputy -> owning team -> named fallback -> Access managers), stored as data, not written into the code, so a rule can be added, removed or reordered later without changing reviews already done. Each decision records who reviewed and which rule made them the reviewer. |
| 6 | Make it a setting | *A removal decided in a review*: **goes ahead straight away** (default) or *goes through the service's Giving it up approval*. *Keep at least N* applies either way. |
| 7 | Make it a setting | *Analysts can review in the Access module*: **off** by default - owners review on the portal, and Access managers can hand a review to someone else. When on, an Access manager can also make Keep / Remove decisions in the module, and each decision records who actually made it (owner, or analyst on the owner's behalf). |
| 8 | Make it a setting | *Starting sensitivity for a service*: **medium** by default; low, high, or not set. Each service can still be changed on its own. |

All settings changes on the Access module are recorded in the system log (who, when, old and new value).

### Also asked for (12 December 2026)

- **Demo data.** Every table in the module gets an `is_demo` column - the five existing access tables and the three new review tables - and **System -> Demo data** gets an **Access** card (`database/demo-data/access.json`, following the [Demo data developer guide](Demo-Data-Developer-Guide#8--adding-demo-data-for-a-new-module)). It seeds a handful of services with owners and deputies, members with different sources (request, added by hand, found in the directory), a leaver and a mover to show the flags, one review finished with its decisions and a removal, and one review in progress and overdue. **TRAP to build in: demo services only ever use the *By hand* method**, so importing demo data can never add or remove anyone in a real Entra ID or Active Directory, and re-importing clears demo rows only (`is_demo = 1`).
- **Documentation.** In-app help for the module **and** an HTML + PDF guide with screenshots (from the demo data): setting up a service, running a review as an owner, what the flags mean, removals, the settings, and the auditor's export.

## 9. Not in this design

- Segregation of duties, risk scoring and connectors (section 5) - laid for, not built.
- Reviewing access FreeITSM has no record of. Each service says plainly when its list may be incomplete (section 3.5).
- Creating groups, licences or app roles - as in [Access services](Access-Services-Design#8-not-in-this-design-yet).

## For developers

Proposed new tables (stage 2):

| Table | Holds |
|---|---|
| `access_review_campaigns` | id, tenant_id, name, due_date, state, started_by, started_datetime, closed_datetime |
| `access_review_items` | campaign_id, service_id, reviewer (user or analyst), state, completed_datetime |
| `access_review_decisions` | append-only: campaign_id, service_id, grant_id, user_id, decision, reason, decided_by, decided_datetime, source_at_review, removal change id |

New columns: `access_services.review_months` (default 3), `access_services.sensitivity` (stage 3). The module would follow the existing module conventions ([Module access](Module-Access-Developer-Guide), [Module availability](Module-Availability-Developer-Guide)): manifest, `Cap::ACCESS_*` capabilities with the old `forms.access_services` honoured, `includes/services/access_reviews.php` with thin API endpoints, and tests for the move (stage 1) and for reviews (stage 2).

## See also

- [Access services](Access-Services) · [design](Access-Services-Design) · [developer guide](Access-Services-Developer-Guide)
- [Policies - design](Policies-Design) - the same pattern of an append-only record and reminders
- [Major incidents - design](Major-Incidents-Design)
