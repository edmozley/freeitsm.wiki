# AI change review - design

**Status: PROPOSAL** (22 December 2026). Nothing is built. [Enterprise readiness roadmap](Enterprise-Readiness-Roadmap), phase 1, item 9. Questions at the end.

---

## The need

Before a change goes to the CAB, someone should ask: what could go wrong, what is missing from the plan, what else depends on the things it touches, and what happened last time a change like this ran? Organisations evaluating an ITSM tool ask for "change risk intelligence" - help with that assessment, as **advice for the people who decide**, never a decision.

## What exists today

- A change holds its description, reason, **risk evaluation**, **test plan**, **rollback plan**, work and outage windows, type, category, priority, impact, and a risk score from the organisation's own [risk policy](Change-Risk-Policies) ([Change Management](Change-Management)).
- **The configuration items it touches** (`change_cmdb_objects`, #509), and the **blast radius** of those items through the CMDB (`cmdbBlastRadius()` in `includes/cmdb_impact.php` - [CMDB impact analysis](CMDB-Impact-Analysis-Developer-Guide)).
- **Past changes and how they went**: the post-implementation review (`pir_was_successful`, `pir_lessons_learned`, `pir_follow_up`), linked tickets, and the audit trail.
- **CAB and approvals**: votes, the approvals page, evidence.
- No AI provider for Changes yet, and no change freeze periods.

## The shape

### Ask AI to assess this change

A button on a change, **Assess**, available to anyone who can edit or approve it. It gathers:

1. The change itself - every field above, as text.
2. Its configuration items and their **blast radius** - the services and CIs that depend on them, by name and class.
3. **Similar past changes** - same CIs first, then the same category and type - with their outcome and lessons learned (up to a handful, newest first).
4. **Changes overlapping it** - other changes whose work window overlaps this one and which touch the same CIs or anything in the blast radius. *This part is worked out by FreeITSM, not guessed by the AI* - it is a plain query, and the AI is only told about it.
5. Open incidents and problems on those CIs.

### What comes back

A short report, in the analyst's language, in fixed sections:

| Section | Example |
|---|---|
| Risks | "The database cluster is a dependency of Payroll and the HR portal; the outage window covers the payroll run on the 28th." |
| Gaps in the plan | "The rollback plan does not say how long a rollback takes or who decides to start it." |
| Clashes | "CHG-0412 patches the same SAN in an overlapping window." (from FreeITSM's own check) |
| Lessons from past changes | "CHG-0377 (same cluster) failed in March: the failover was not tested beforehand." |
| Questions for the CAB | "Is the payroll team aware of the window?" |

Every point names its source (a field, a CI, a change number), so the CAB can check it. The AI **never changes the risk score, never approves, never edits the change**.

### Where it is kept

The assessment is saved on the change as a dated **AI assessment** - who asked for it, which model, and what it said - shown on the change and to approvers, and kept as part of the change's evidence. Running it again adds a new one; earlier ones stay. Every call is in [AI activity](AI-Activity).

### Settings

Changes -> Settings -> **AI**:

| Setting | Choices | Default |
|---|---|---|
| AI provider for Changes | the usual AI settings panel (new namespace `changes_ai`) | not set up - the button does not show |
| Assess automatically when a change is submitted for approval | yes / no | no |
| Include similar past changes | yes / no | yes |
| How many past changes to include | 3 / 5 / 10 | 5 |

### What changes for existing installs

Nothing until a Changes AI provider is set up.

## The build, in stages

1. **The clash check on its own** (no AI): overlapping changes on the same CIs or their blast radius, shown on the change and the CAB view. Useful by itself - see question 1.
2. **Assess**: gathering, the call, the saved assessment, approvers see it, AI activity; tests.
3. Assess automatically on submission for approval.

## Not in this

- Approving, rejecting or scoring changes by AI.
- Change freeze periods (FreeITSM has none today; a separate idea - see question 2).
- Writing the plan for the requester (the existing AI drafting helpers can be pointed at change fields later).

## Questions

1. **Build the clash check first, without AI?** Overlapping changes on the same configuration items are a plain query, and ITIL's change schedule exists largely to spot them.
   - a. **Yes - stage 1 on its own, AI after** - *closest to ITIL*: change scheduling and conflict detection are part of change enablement whether or not AI is used. (My recommendation.)
   - b. Only as part of the AI assessment.
2. **Change freeze periods** (no changes over year end, during a launch) - worth a design page of their own? The clash check would report them too.

## Decisions

| Date | Decision | Options | Chosen | Why | Who |
|---|---|---|---|---|---|
| 22 Dec 2026 | What the AI may do | score / approve / **advise only** | advise | the CAB decides; the advice is evidence, not a vote | me |
| 22 Dec 2026 | Clashes | AI guesses / **FreeITSM computes, AI is told** | computed | a clash is a fact, not an opinion | me |
| 22 Dec 2026 | Keep the assessment | transient / **saved on the change** | saved, dated, never overwritten | it is part of the change's evidence for audit | me |
