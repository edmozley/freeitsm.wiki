# Licence seats from a directory group - Design

**Status: AGREED and BUILT** (18 Dec 2026, after 6.8.0; @BWS-Support: "go with your recommendations on all four points"). How it is built: [Licence seats - Developer Guide](Licence-Seats-Developer-Guide#seats-filled-from-directory-groups-after-680-578).

## The request

A licence's seats are given to people or devices one by one. Entra groups and their members are already imported (`directory_groups`, `directory_group_members`). Let a licence name **one or more groups**; its seats are filled from the members and kept in step on each Entra sync - leaving the group frees the seat. Seats given by hand keep working alongside. *Used of quantity* shows when a group has more members than the licence has seats.

## What exists today

- Seats ([Licence seats - Developer Guide](Licence-Seats-Developer-Guide)): `software_licence_assignments` - a person (`user_id`) or a device (`asset_id`), with who gave it and when; a removed seat is kept (`removed_datetime`) as an *earlier holder*. Over-allocation is allowed and shown in red.
- The directory sync keeps `directory_group_members` (group -> person) up to date.

## The proposed shape

1. **Groups on a licence.** On a licence's **Seats**, *Fill from a group*: pick one or more directory groups (search by name). Stored in a new `software_licence_groups (licence_id, group_id)`.
2. **Seats from a group are marked.** A new `source_group_id` on `software_licence_assignments`: a seat that came from a group shows *From group {name}*. Seats given by hand have none and are never touched by the sync.
3. **Kept in step after each directory sync** (and when a group is added to a licence):
   - a member with no seat on the licence gets one (`source_group_id` set, given by *Directory sync*);
   - a group seat whose person is no longer in **any** of the licence's groups is removed (kept as an earlier holder, removed by *Directory sync*);
   - a person who already has a hand-given seat is left alone - no second seat.
   - Removing a group from a licence removes the seats it gave (same rule).
4. **Used of quantity** counts all live seats as today; when the groups' members alone exceed the quantity, the licence shows *Group has {n} members for {q} seats* in red - the same over-allocation red as now.
5. **Devices**: groups give seats to **people**; a *Per device* licence does not offer *Fill from a group* (see question 2).

## What changes for existing installs

Nothing until a group is chosen on a licence.

## Settings

| Setting | Level | Default |
|---|---|---|
| Groups that fill a licence | Per licence | None |

## Stages

1. The table, the picker, the first fill and the markers.
2. Keeping in step after each sync, the over-allocation line, history.
3. Help, wiki, tests (join, leave, a person in two groups, a hand-given seat that stays).

## Questions

1. **A member removed from the group but given the seat by hand earlier** - keep it (hand-given seats are never touched)? *My recommendation: yes, keep it.*
2. **Device groups** - Entra also has device groups; should a *Per device* licence fill from those (matched to assets by Entra device id)? *My recommendation: not in the first version - people groups first.*
3. **Over the quantity** - fill every member and show red (as asked), or stop at the quantity? *Closest to ITIL (software asset management: record actual use, then true-up): fill everyone and show red. My recommendation: fill everyone.*
4. **Nested groups** - count members of groups inside the group? The directory sync imports direct members today. *My recommendation: direct members only, as the sync records them; say so on the screen.*

## Decisions

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 17 Dec 2026 | Group seats marked with their source group | separate table / marker column | marker column | one seat list, one "used" count, history kept the same way | me |
| 18 Dec 2026 | Q1: a hand-given seat when the person leaves the group | **keep it** / take it back | kept - hand-given seats are never touched by the sync | the person who gave it decided | @BWS-Support |
| 18 Dec 2026 | Q2: device groups | **later** / now | people groups only; a per-device licence refuses a group | people first, as asked | @BWS-Support |
| 18 Dec 2026 | Q3: more members than seats | **fill everyone, show red** / stop at the quantity | fill everyone (closest to ITIL software asset management: record actual use, then true up) | the record must say who really uses it | @BWS-Support |
| 18 Dec 2026 | Q4: nested groups | **direct members only** / expand | direct, as the import records them; said on screen | their groups are flat | @BWS-Support |
| 18 Dec 2026 | Removing a group seat by hand | allow / **refuse, with why** | refused | the next import would only give it back; the fix is the group or the licence's group list | me |
| 18 Dec 2026 | When the seats are brought in step | a schedule of its own / **straight after each directory import**, and when a group is added or removed | after each import, beside the access services' reconcile | the members only change when the import runs | me |
