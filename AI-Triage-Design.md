# AI triage suggestion - design

**Status: PROPOSAL** (22 December 2026). Nothing is built. [Enterprise readiness roadmap](Enterprise-Readiness-Roadmap), phase 1, item 2. Questions at the end.

---

## The need

A new ticket - especially one that arrived by email - comes in with no type, category, priority or team. Someone reads it and fills those in before it can be routed. Organisations evaluating an ITSM tool ask whether AI can do that first read: suggest the classification, say why, and let a person accept it in one click. Some want it applied automatically once they trust it.

## What exists today

- **Tickets AI** (Tickets -> Settings -> AI, namespace `tickets_reply_cleanup`) already drives summaries, reading aids, reply clean-up and Translate ([Ticket AI reading](Ticket-AI-Reading-Developer-Guide)). Every call is recorded in [AI activity](AI-Activity).
- **Confidential tickets** never go to AI unless Tickets -> Settings says so (`ticketAiAllowed()`).
- The fields triage fills: `ticket_type_id`, `category_id` (categories nest), `priority_id`, `assigned_team_id`, `department_id`.
- **Routing already follows the category**: `ticket.category_changed` fires when a category really changes, and workflows route on it ([Workflow category routing](Workflow-Category-Routing-Developer-Guide)). An accepted suggestion therefore sets off the routing that already exists - triage adds no second routing engine.

## The shape

### What the AI is given

- The ticket's subject and first message (as plain text; the same cleaning as the reading aids), the requester's company, department and location.
- **The choices, as lists**: the active ticket types, the category tree, the priorities with their descriptions, the teams with their descriptions. The AI can only pick from these - an answer naming anything else is discarded.
- Optionally (a setting, **off** by default): a handful of **recent similar tickets and how they were classified**, so it learns the organisation's habits. Off by default because it sends more ticket text to the provider.
- Never: confidential tickets (unless allowed), attachments, internal notes.

### What it returns

For each field: the choice, a **confidence** (high / medium / low), and a **one-line reason** in the analyst's language ("Mentions VPN and remote access - Network"). A field it cannot judge is left empty rather than guessed.

### What the analyst sees

A **Suggested** strip at the top of an untriaged ticket: *Type: Incident · Category: Network > VPN · Priority: 3 · Team: Infrastructure*, each with its reason on hover, and **Accept** (all), accept one field, or **Dismiss**. Accepting writes through `TicketsService::updateTicket()`, exactly as a person changing the fields - history, workflows and SLA follow as normal, and the history says *accepted AI suggestion*.

### Apply automatically (a setting)

Tickets -> Settings -> AI -> **AI triage**:

| Setting | Choices | Default |
|---|---|---|
| AI triage | Off / **Suggest** / Apply automatically | Off (new installs and upgrades alike) |
| Which fields | Type, category, priority, team, department - ticked each | Type and category |
| Apply only when confidence is | High / High or medium | High |
| Which tickets | Email, portal, phone/manual - ticked each | Email and portal |
| Learn from recent similar tickets | Yes / no | No |

Rules for automatic mode, so it stays safe:

- **Never overwrites** a field a person, a rule, a portal form or a workflow has already set.
- Runs **once**, when the ticket is created; never again on its own.
- Every automatic change is in the ticket history as *Set by AI triage* with its reason, and **Undo** puts the fields back.
- A field below the confidence bar is left as a suggestion for a person.

### Seeing how well it does

A small report (Reporting, and the Trust Center) - suggestions made, accepted as they were, changed, dismissed, per field - so a team can decide on evidence whether to move from *Suggest* to *Apply automatically*.

### What changes for existing installs

Nothing: AI triage is off until switched on, and needs Tickets AI set up.

## The build, in stages

1. Suggest mode: the call, the strip, accept / accept one / dismiss, history, AI activity, confidential tickets kept out; tests.
2. Apply automatically with its rules and Undo; the accuracy report.
3. Learning from recent similar tickets (the optional setting).

## Not in this

- Training or fine-tuning a model - the organisation's own examples are passed in the request when that setting is on, nothing more.
- Rewriting the subject or replying to the requester.
- Triage of changes, problems or requests (could follow the same pattern later).

## Questions

1. **Priority.** ITIL derives priority from **impact** and **urgency** (a matrix), and FreeITSM's SLA timers follow priority. Should the AI suggest priority at all?
   - a. **Suggest impact and urgency, and let the matrix give the priority** - *closest to ITIL*: priority stays the organisation's rule, the AI only reads the text. Needs impact and urgency on tickets, which FreeITSM does not have today - a larger change.
   - b. Suggest priority directly, suggest mode only by default (my recommendation for now - no new fields, a person confirms).
   - c. Leave priority out of triage.
2. **Team versus category.** Many installs route to a team from the category through a workflow. If both are suggested and they disagree, should the team suggestion be dropped when a workflow would route the category anyway? (My recommendation: yes - show the team the workflow will choose, not a second opinion.)

## Decisions

| Date | Decision | Options | Chosen | Why | Who |
|---|---|---|---|---|---|
| 21 Dec 2026 | Automatic or suggested | always apply / **suggest by default, apply as a setting** | setting | teams differ on how far they trust AI with routing; a person stays in charge by default | Ed (roadmap) |
| 22 Dec 2026 | What the AI may choose | free text / **only from the install's own lists** | lists | an answer must map to a real record, and an unknown answer is discarded | me |
| 22 Dec 2026 | Overwriting | allowed / **never** | never | a person's or a rule's choice outranks a guess | me |
| 22 Dec 2026 | Learning from past tickets | always / **a setting, off** | setting | sends more ticket text to the provider; the organisation decides | me (house rule) |
