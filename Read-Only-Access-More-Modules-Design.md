# Read only access for more modules - design

**Status: AGREED** (18 Dec 2026 - @BWS-Support: "go with the smaller modules first"; building from 20 Dec 2026, Projects first). Was **PROPOSAL** (18 Dec 2026) - for [#585](https://github.com/edmozley/freeitsm/issues/585), raised by @BWS-Support.

## The request, in short

System -> Modules lets an analyst or team have a module at **Full** or **Read only**. Read only exists today for **Changes, Forms and Tasks** only (#180, #181). Everywhere else the choice is *no access* or *full access*. So an information security officer or an auditor, internal or external, who must inspect tickets, projects, assets and CMDB records, their history and exports, cannot be given that without also being able to change or delete them.

Asked for: the same Full / Read only level on the remaining modules, with the same behaviour as #180. Most needed for audit: Tickets, Projects, Assets, CMDB, Knowledge, Contracts and Software.

## What exists today - the pattern to repeat

#180 built it properly, and this design reuses it as it is:

- **A level on every grant** (an analyst or a team, per module): `analystModuleLevel()` gives `full`, `read` or no access, using the same most/least rule as module access itself.
- **Reading is access.** `analystCanAccessModule()` is unchanged, so every page and every read endpoint lets a read-only person in without being touched.
- **Every write asks.** Each write endpoint calls `requireModuleWriteJson('<module>')`, and the module's service layer checks again (the backstop), so a write cannot slip through an endpoint that was missed.
- **A module joins only when all of that is true.** `MODULES_WITH_READ_ONLY` lists the modules that offer Read only, and `tests/module-access-coverage.php` fails if one of their write endpoints does not ask. Read only is never a promise with a hole in it.
- **Named roles keep working.** A change's named approver can still approve with Read only access, because deciding is identity, not editing.

So the work for each module is an **audit**: find every write - endpoint, REST route, MCP tool, workflow action started by the person, scheduled action - make it ask, add the backstop, hide the controls, and only then add the module to the list.

## How big each module is

Write endpoints, counted roughly from `api/<module>/`:

| Module | Endpoints | Writes, roughly |
|---|---|---|
| Tickets | 211 | ~139, plus REST and MCP |
| Assets | 99 | ~58 |
| Knowledge | 38 | ~25 |
| CMDB | 37 | ~20 |
| Contracts | 34 | ~20 |
| Software | 22 | ~13 |
| Projects | 23 | ~8, plus the plan's own endpoints |

Tickets alone is about as much as all the others together.

## The shape

For each module, exactly as #180 did for Changes:

- **A read-only person can** open and search records, see history and revisions, and export.
- **They cannot** create, edit, delete, assign, comment as an analyst, or start actions. Every write is refused at the endpoint and again in the service layer, including through an API key acting as them and workflows or scheduled actions they started.
- **The screen hides or disables** write controls instead of showing buttons that fail.
- **Named roles keep working**, as they do on changes.
- **Upgrading changes nothing:** today's ticks stay Full.

**Tickets has one extra rule** (as asked, like #497): a read-only analyst is **not offered in assign lists**, and cannot be made a ticket's owner by accident.

## Settings

No new settings. The level is the existing **Full / Read only** choice in System -> Modules, per analyst and per team, which now appears for each module as it joins. Default **Full**, so existing grants do not change.

The suggested alternative - one "read only in every granted module" switch per analyst - is not needed once the per-module level exists: an auditor is given the modules they need at Read only. It can be added later if someone asks for it.

## Stages

Each stage ships on its own, a module at a time, each one audited, tested and added to `MODULES_WITH_READ_ONLY` only when complete:

1. **Projects, CMDB, Knowledge, Contracts, Software** - the smaller modules, about 86 writes between them.
2. **Assets.**
3. **Tickets** - the largest: every endpoint, the REST API, the MCP tools, the assign lists and the owner rule.
4. **The rest** (Problems, Domains, People, Process mapper, Network mapper, Checklists, Reporting...), as they are asked for.

## Not in this

- Which departments or companies a person may see. Read only is about what they may *do*. An auditor who must see every department is given those departments too, as today.
- Field-level hiding (seeing a ticket but not a field).

## Question

Anything that could differ between teams is already the per-module level. The one thing left is the order:

1. **Tickets first, or the smaller modules first?** Tickets is the module auditors look at most, but it is the biggest. Doing the five smaller modules first gets something usable out sooner. *My recommendation: the smaller five first, then Assets, then Tickets - unless Tickets is the one you need before anything else.*

## Decisions

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 18 Dec 2026 | Reuse #180's pattern unchanged | a new mechanism / **#180's** | #180's | it is complete, tested, and already guarded by a coverage test | me |
| 18 Dec 2026 | A module joins only when every write asks | partial / **all or nothing** | all or nothing | a partial Read only would be a promise with a hole in it | #180's rule |
| 18 Dec 2026 | "Read only everywhere" switch | build it / **not now** | not now | the per-module level covers the case; add it later if asked | me |
| 18 Dec 2026 | Order | Tickets first / **smaller modules first** | smaller first: **CMDB, Projects, Knowledge, Contracts (and suppliers, if not already covered by Contracts), Assets** - Tickets matters least to their auditors | the modules their audit needs | @BWS-Support |
| 20 Dec 2026 | Tasks of a members-only project (asked while planning Projects) | follow Tasks / follow the project / **a setting** | a setting, default today's behaviour: Projects -> Settings -> General -> *Who sees the tasks of a members-only project* - for everyone, not only Read only people ([Projects internals 8.1](Projects-Internals-1-Architecture)) | some teams want tasks handed outside the team to stay visible; confidential work does not | Ed |
| 20 Dec 2026 | Which module first | **Projects** | Projects | the reporter's members-only question was about Projects; fewest writes of the five | me |
