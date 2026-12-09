# Project numbering, nested projects and a second account catalogue - design

**Status: AGREED** (8 December 2026). Requested by email by a supporter of the project who runs projects for a public-sector organisation. Ed agreed the numbering design on 30 November 2026. The requester answered the open questions on 30 November 2026, and the answers are recorded below. The build runs in three stages, in the order below. **Stage 1 (numbering) is BUILT** - 9 December 2026, see [Project numbering - Developer Guide](Project-Numbering-Developer-Guide) and [Projects → Project numbers in your own format](Projects#project-numbers-in-your-own-format-640). **Stage 2 (nested projects) is BUILT** - 9 December 2026, see [Nested projects - Developer Guide](Nested-Projects-Developer-Guide) and [Projects → Projects inside projects](Projects#projects-inside-projects-640). **Stage 3 (the second catalogue) is BUILT** - 9 December 2026, see [Second account catalogue - Developer Guide](Second-Account-Catalogue-Developer-Guide) and [Chart of accounts → A second catalogue](Chart-of-Accounts#a-second-catalogue-640). **All three stages are built.**

Related: [Projects](Projects), [Projects - Developer Guide](Projects-Developer-Guide), [Chart of Accounts](Chart-of-Accounts), [Project Chart of Accounts design](Project-Chart-Of-Accounts-Design).

---

## The request, in their words

- Project codes in their own format, such as `ORG-AP-IT-2027-0001`, instead of `PRJ-0042`.
- Projects inside projects: *"ORG-AP 2027 contains IT-2027-0001, which contains HR-2027-0001 and OPS-2027-0001, each with its tasks"*. A director sees everything beneath them, and department staff see only their own.
- A second account catalogue, the lender's or public-sector catalogue, alongside their own chart of accounts.

## Decisions

| # | Question | Answer | Date |
|---|---|---|---|
| 1 | One counter for all departments, or one each? | **One each, restarting every year.** `IT-2027-0001` and `HR-2027-0001` can both exist. | 30 Nov 2026 |
| 2 | Is `ORG` fixed? | It is the organisation, and could be different in another install, so it is **text an administrator sets**, not something hard-coded. | 30 Nov 2026 |
| 3 | How is AP or SP chosen? | The SP (strategic plan) covers 4-5 years; each AP (annual plan) is aligned to it. So **the plan is chosen per project from a list**, like the department. | 30 Nov 2026 |
| 4 | How deep can projects nest? | **4 levels** (a project, and up to 3 levels beneath it). | 30 Nov 2026 |
| 5 | Does a parent have its own tasks and budget? | **Yes.** A parent has its own tasks and budget, and the top-level parent holds the overall budget. | 30 Nov 2026 |
| 6 | Can a director change what is beneath them? | **View only.** Membership of a parent lets someone **see** everything beneath it. They can **change** a project only where they have a role on that project itself. | 30 Nov 2026 |
| 7 | Second catalogue: a mapping, or two accounts on every line? | **(a) A mapping.** One or more of the install's accounts map to one main account in the second catalogue. Nobody enters anything twice. | 30 Nov 2026 |
| 8 | Does the second catalogue apply to every project? | **Every project.** An item not in the approved plan cannot be bought. | 30 Nov 2026 |
| 9 | Format design (agreed with Ed) | Lists an administrator defines, each used as a token in a format such as `ORG-{PLAN}-{DEPT}-{YYYY}-{####}`. The counter's scope (which lists it counts within) and its reset (yearly or never) are settings. A number is issued **once**, when every value the format needs is set, and **never changes**. Until then the project shows `PRJ-0042`, and every old `PRJ-` reference keeps working. Numbering is **off by default**, so an existing install keeps `PRJ-`. | 30 Nov 2026 |
| 10 | Numbering projects that already exist | **A "Number existing projects" action, off unless pressed** (Ed). Shown only while numbering is on and some projects have no number. It numbers, once, every project with no number that has every value the format needs, **oldest first**, through the same counter as a new project; the ones still waiting are listed with what they need. A numbered project is never renumbered, and pressing it again numbers only the newly ready. Projects-settings permission only. | 9 Dec 2026 |
| 11 | Is the summary of decisions 1-8 right? | **Confirmed by the requester:** "You understood perfectly." Stages 2 and 3 are built as written above. | 9 Dec 2026 |

## Stage 1 - project numbering - BUILT (9 Dec 2026)

- **Projects → Settings → Numbering**:
  - a switch (off by default);
  - the format, built from fixed text and tokens with buttons, never typed codes: fixed text, each list, the year, and the counter with its number of digits;
  - which lists the counter counts within (default: every list in the format);
  - when it restarts: every year (default) or never;
  - a live example.
- **Lists**, for example *Department* (IT, HR, OPS) and *Plan* (AP, SP). Each list has a name and values. A value has a **code**, which is what goes into the number, and a **label**. A value cannot be deleted once a project uses it, only switched off.
- **On each project**: a dropdown for each list in the format. When the last one is set, the number is issued and shown everywhere `PRJ-0042` is shown today (25 places through `projectCode()`). Search, deep links and the REST API accept both.
- **Counters** live in their own table, keyed by scope and year, and are claimed under a row lock so two projects can never share a number.

## Stage 2 - nested projects *(BUILT 9 Dec 2026)*

> Built as below, with two choices made while building, both following the module's existing rules: a roll-up adds up **only the sub-projects the viewer may open** and says how many it left out (so a public parent's totals never give away a members-only budget), and budgets add up only in the parent's currency. To use a project as a parent you must be able to see **and change** it. The portfolio's Roadmap draws the hierarchy as an indented tree (9 Dec 2026, changelog 3460).


- **Parent** on a project: any project the analyst may change, at most 4 levels deep, and never one of its own descendants.
- **Rolled up on the parent**: progress, dates (earliest start, latest end), budget and actual cost. Shown as the parent's own figures, then its sub-projects', then the total. The top-level budget is the overall budget, and a warning shows when what its sub-projects hold exceeds it.
- **Sub-projects** tab on the parent, plus the hierarchy in the portfolio list and the timeline.
- **Visibility**: a member of a project (person or team) can **see** every project beneath it, and nothing above or beside it. **Changing** a project still needs a role on that project. This goes into the existing members-only check, `projectVisibilityFilter` / `analystCanSeeProject`, in one place, so every list, search, report and AI tool follows it.

## Stage 3 - a second account catalogue *(BUILT 9 Dec 2026)*

> Built as below, with these choices made while building: the catalogue's accounts are **one company's**, like the chart of accounts itself (the name stays one install-wide setting); the catalogue lives on the same page as the accounts (a **Second catalogue** panel), not a separate page; Report Packs get a **Group by** option on the existing *Project costs by account* block rather than a new block; a mapped catalogue account cannot be deleted, only switched off.


- **System → Chart of accounts → Second catalogue** (name it, for example *Public budget codes*): its accounts (code, name, active).
- **Mapping**: each account in the chart can be mapped to one account in the second catalogue. Many map to one.
- **Reports**: budget and actual by account can be shown in either catalogue, in the project's budget view, Report Packs and CSV. Unmapped accounts show as *Not mapped*, never hidden.
- Applies to every project. Optional: an install that does not set it up sees nothing new.

## Not included

- Approval of purchases against the plan (decision 8 explains why the catalogue matters; enforcing it is not asked for).
- Changing an issued number.
- Nesting deeper than 4 levels.
