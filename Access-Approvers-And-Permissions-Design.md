# Access: approve-only approvers and finer permissions - Design

**Status: PROPOSAL** (17 Dec 2026) - for [#574](https://github.com/edmozley/freeitsm/issues/574) (@Dr4inder) and [#566](https://github.com/edmozley/freeitsm/issues/566) (@srinivasansanthosh). Both ask the same underlying thing - **separation of duties in Access** - one for portal approvers, one for analysts, so they share one design. Nothing is built yet.

## The requests

- **#574:** a board member must approve access to a finance application **from the portal**, without an analyst account and without being able to add or remove members. Today the only portal decider is the service **owner**, who also manages members under *Services I own*. Asked for: an **approval-only** step (a person or a people group) on a form or approval chain, independent of the owner; the approver sees only the request; requester and recipient excluded; deputy/escalation; IT fulfils without approving; optionally require the approval path for direct membership changes too, with an auditable emergency override.
- **#566:** split the analyst permission *Manage access services and who has them* (`access.services`) two ways - **by sensitivity** (low/medium vs high) and **by duty** (configure services vs manage membership) - a matrix of four.

## What exists today

- Capabilities: `access.manage` (umbrella - everything in Access) and `access.services` (services and who has them).
- Services have `sensitivity` low / medium / high; high is *privileged access* (stricter reviews, on Watchtower).
- Catalogue approvals ([Catalogue group approvals](Catalogue-Group-Approvals-Design)) already have steps by **named person**, **team**, **the requester's manager**, **a cost centre's owner**, and **the access service's owner**; people decide in the portal; "nobody decides their own request"; deputies.

## The proposed shape

### A. Approval-only steps from the portal (#574)

The catalogue approval steps already let a **named person** or **a people group** decide in the portal - the gap is that, for access items, the only *access-specific* portal decider is the owner. So:

1. Document and test that a **named person / people group** step on an access item is **approval-only**: the decider sees the request (who, for whom, which service, the reason) and nothing else - no *Services I own*, no member list, no grant/revoke. (Today's code already gives a step-approver nothing more; this makes it a tested rule.)
2. Requester **and recipient** ([#572](Access-Request-For-Someone-Else-Design)) never decide; if a step has nobody eligible it waits for its deputy, never auto-approves.
3. **Fulfilment** stays the existing Access route (Directory write, or a manual task for IT); the task assignee can complete it but cannot approve.
4. **Optional, per service: "Changes need an approved request".** When on, *Services I own -> Add* and analysts' direct adds become **requests** that run the item's approval chain; an **emergency add** stays possible for `access.manage`, needs a reason, and is flagged in the audit trail and on Watchtower.

### B. Finer analyst permissions (#566)

Keep `access.services` as it is (no change on upgrade) and add four narrower capabilities, each one tick in **System -> Roles**:

| Capability | Lets you |
|---|---|
| `access.services.configure` | create and edit **low / medium** services |
| `access.services.configure_high` | create and edit **high** (privileged) services - includes low/medium |
| `access.members` | add and remove members of **low / medium** services |
| `access.members_high` | add and remove members of **high** services - includes low/medium |

`access.services` keeps meaning "all four"; `access.manage` keeps meaning everything. A service moved to **high** needs `configure_high` (so nobody can lower the bar on a service and then add themselves).

## What changes for existing installs

Nothing: existing roles keep `access.services`/`access.manage`, which still mean what they did; the per-service "needs an approved request" is off by default.

## Settings

| Setting | Level | Default |
|---|---|---|
| Four new capabilities | System -> Roles | not granted (existing roles unchanged) |
| Changes need an approved request | Per access service | Off |
| Emergency add allowed for | `access.manage` | - |

## Stages

1. B - the four capabilities and their checks (services, members, the sensitivity rule), tests per cell of the matrix.
2. A1-A3 - the approval-only rule tested and documented; requester and recipient excluded.
3. A4 - "Changes need an approved request" with the emergency add.

## Questions

1. **#574:** is a **named person or a people group** step (which exists) enough as the "approval-only approver", or do you need a new *Access approvers* list on the service itself (so each service names its business approver once, and every item that grants it uses them)? *Closest to ITIL (access management: access is authorised by the service's business owner, separately from IT): the per-service list. My recommendation: the per-service list - it keeps the approver with the service, as the owner is today.*
2. **#574:** emergency add - who may do it (`access.manage` only?), and should it notify the service owner straight away? *My recommendation: `access.manage` only, and yes.*
3. **#566:** are the four capabilities right, or is the split by sensitivity alone (two) enough for you? *Closest to ITIL (least privilege, separation of duties): all four. My recommendation: all four.*
4. **#566:** should *configure* include seeing the member list (read only)? *My recommendation: yes - you cannot configure a service sensibly without seeing who is in it.*

## Decisions

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 17 Dec 2026 | One design for #574 and #566 | two pages / one | one | both are separation of duties in Access and touch the same checks | me |
| 17 Dec 2026 | Keep `access.services` meaning all four | rename / keep | keep | no role changes on upgrade | me, house rule |
