# Access requested for someone else - Design

**Status: AGREED and BUILT** (18 Dec 2026, after 6.8.0) - for [#572](https://github.com/edmozley/freeitsm/issues/572), raised by @Dr4inder, who answered the questions on 18 Dec. User side: [Access services - For somebody else](Access-Services#for-somebody-else-after-680-572); how it is built: [Access services - Developer Guide](Access-Services-Developer-Guide#access-for-somebody-else-after-680-572).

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
| 18 Dec 2026 | Q1: recipient left or deactivated by the time it is approved | refuse and tell / hold | **refuse and tell the service's people** (as any failed grant) - and also refused when the request is SENT | nothing waits on somebody who cannot have it | @Dr4inder |
| 18 Dec 2026 | Q2: when the recipient is told | when raised / when given | **only when given** (closest to ITIL access management: the user is told the outcome) - their portal bell, `access.given` | a request may be rejected; telling them early promises what may not come | @Dr4inder |
| 18 Dec 2026 | Q3: the People question left empty | fall back to the requester / make it required | **fall back**, plus the item's hint says to mark the question Required | keeps the item usable for "for myself" too | @Dr4inder |
| 18 Dec 2026 | Q4: "recipient's manager" when requester = recipient | special case / their own manager | **their own manager, no special case** | it is the same person | @Dr4inder |
| 18 Dec 2026 | The recipient's manager IS the requester | let them / nobody | **nobody** - the step goes to its fallback, else Stuck; a line in the help says so | "nobody decides their own request" has no exceptions (@Dr4inder's note) | @Dr4inder, me |
| 18 Dec 2026 | "Exclude the requester" ticked off on a named-person step | respect it / force it for these requests | **forced on** when the request names somebody else | the design says neither decides ANY step; access for yourself is exactly what the rule is for | me (design point 3) |
| 18 Dec 2026 | How the head of department picks the person on the PORTAL | a new picker / the People lookup | **the People lookup, opened to the portal under discussion #330's three rules** (chosen people groups, own company + names only, a per-person "never appear") | a People question was staff-only, so the design's "a form can already ask for a person" held for analysts only. The #330 rules were already promised publicly and approved by me on 20 Nov | me |
| 18 Dec 2026 | Setting levels | - | **per item**: To (default *The person who asks*); **per step**: whose manager (default the requester's); **per question**: the people groups; **per person**: Never appear in portal lookups (default off) | today's behaviour is every default, so nothing changes on upgrade | house rule |

Not in this, as agreed: several people in one request; requesting removal for someone else; the per-service Access approvers ([#574](Access-Approvers-And-Permissions-Design), next).
