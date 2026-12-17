# Access requested for someone else - Design

**Status: PROPOSAL** (17 Dec 2026) - for [#572](https://github.com/edmozley/freeitsm/issues/572), raised by @Dr4inder. Nothing is built yet.

## The request

A team lead or the board office requests access to an application **for a member of staff**. Today the approval chain runs and then the access goes to **the person who asked**, because `AccessServicesService::afterApproval()` grants to `submitted_by_user_id`. The only way round it is **Services I own -> Add**, which skips the approvals and leaves no request on the access record.

## What exists today

- A form can already ask for a person: a lookup question with the source **People**.
- An approval step can already read a value chosen on the form - a cost centre owner step can use "the cost centre chosen in a question on the form" ([Catalogue group approvals](Catalogue-Group-Approvals-Design)).
- Access services check that a member belongs to the service's company, record *why* someone has the access (*Request #1234*), and show it on **My access** ([Access services](Access-Services)).
- "Nobody decides their own request" is already a rule of the approval steps.

## The proposed shape

Built almost entirely on @Dr4inder's suggestions:

1. **Who gets it.** Beside **When approved -> Give access to** on a catalogue item, a new choice **To**: *the requester* (default - today's behaviour) or *the person chosen in a People question on the form* (a dropdown of that form's People questions). Left empty on the form, the requester gets it.
2. **The manager step.** The **The manager** approval step gets an option: *the requester's manager* (default, as today) or *the recipient's manager*.
3. **Nobody decides their own request** is widened: neither the requester nor the recipient decides any step. If that leaves nobody, the existing deputy/escalation rules apply; the request never decides itself.
4. **Company.** The recipient must belong to the service's company; a request for someone in another company is refused **when it is submitted**, with a clear message - not after the approvals.
5. **What the recipient sees.** They are told when the access is given (the existing access notification), and **My access** shows *Requested by {name}, Request #1234*. The requester keeps seeing the request as today.
6. **Who may request for others.** Anybody who can open the item - the approvals are the control, and catalogue audiences ([#547](https://github.com/edmozley/freeitsm/issues/547)) can limit an item to, say, team leads.
7. **One person per request.**

## What changes for existing installs

Nothing: *To* defaults to the requester and the manager step to the requester's manager.

## Settings

| Setting | Level | Default |
|---|---|---|
| Give access to: the requester / a People question | Per catalogue item | The requester |
| Manager step: requester's / recipient's manager | Per approval step | Requester's manager |

## Stages

1. Recipient on the item, grant to the recipient, company check at submit, the audit line (`requested_by`).
2. Recipient's manager option, the widened "nobody decides their own request".
3. My access wording, the recipient's notification, help and wiki.

## Not in this

- Several people in one request (asked for later, if at all).
- Requesting **removal** for someone else - the same choice could be added to removal items later.

## Questions

1. **Recipient is a leaver or deactivated** when the request is approved: refuse the grant and tell the service's people (as a failed grant is today), or hold it? *My recommendation: refuse and tell, as today.*
2. **Should the recipient be told when the request is raised**, or only when the access is given? *Closest to ITIL (access management: the user is informed of the outcome): only when given. My recommendation: only when given.*
3. **The People question left empty** - fall back to the requester (your suggestion), or make the question required when the item gives access to a recipient? *My recommendation: your fallback, plus a hint on the item that the question should be marked required.*
4. **Does a manager step that points at the recipient's manager also apply when requester = recipient?** Then it is simply the requester's manager - I assume yes, no special case.

## Decisions

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 17 Dec 2026 | Base the design on the requester's suggestions | own design / theirs | theirs, unchanged in substance | they fit the existing patterns (form-chosen value, company check, nobody decides their own) | me |
