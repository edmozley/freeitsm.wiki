# Reply templates for teams - Design

**Status: PROPOSAL** (14 December 2026) - waiting for answers to the [questions](#questions) from @bigtrodat.

Covers two requests about [canned responses](Canned-Responses) (reply templates):
- [#565](https://github.com/edmozley/freeitsm/issues/565) **Assign reply templates to a department or team**
- [#564](https://github.com/edmozley/freeitsm/issues/564) **Suggest a personal reply template as a department or team template**

They depend on each other: you can only suggest a template *to a team* once templates can *belong* to a team, so they are designed together.

## The requests, in their words

> **#565** It would be helpful to assign reply templates (in Tickets → Settings) to either global (no assignment) or a specific department/team. This helps to reduce the amount of visible reply templates to the minimum an analyst can see.

> **#564** It would be helpful if analysts could suggest their personal reply templates as department / team templates. The team lead can then decide if it makes sense to take over this reply template for the rest of the team.

## What exists today

- **Two kinds of template:** **Team** (shared, everyone sees them, managed on Tickets → Settings → Reply templates by people with *Manage the shared reply templates*) and **Mine** (private, saved from the reply window, only their author sees them).
- On a multi-company install a shared template is either a global default or belongs to one company.
- **No template belongs to a team or a department.** Every analyst sees every shared template.
- **There is no "team lead" in FreeITSM.** A team is a list of analysts; nobody in it is marked as leading it. Who may change shared templates is a permission (a role), not a team position.

## Two meanings of "department / team"

FreeITSM has both, and they answer different questions - which one is meant changes the design ([question 1](#questions)):

| | Team | Department |
|---|---|---|
| What it is | A group of analysts (System → Teams) | What a **ticket** is about / who it is routed to (Tickets → Settings → Departments) |
| A template limited to it shows... | to **analysts in that team**, on any ticket | on **tickets in that department**, to anyone answering them |
| Good for | "The Network team's own wording" | "Every HR ticket gets the HR wording, whoever answers" |

## The proposed shape

### Part A - Who a shared template is for (#565)

The template editor on Tickets → Settings → Reply templates gets one more field:

> **Shown to:** *Everyone* (default - today's behaviour) · *These teams: [Service Desk] [Network]* · *Tickets in these departments: [HR] [Finance]*

- *Everyone* is what every existing template keeps, so nothing changes on upgrade.
- In the reply window, the **Team** list shows only the templates for **everyone** plus those that match - the analyst's teams, or the department of the ticket being answered.
- The settings tab gets a filter by team / department and shows who each template is for, so a long list stays manageable.
- An administrator with the permission still sees and edits **all** of them on the settings tab.

### Part B - Suggesting your own template (#564)

In the reply window's **Mine** list, each private template gets **Suggest for the team...**:

1. The analyst chooses who it would be for (one of their teams, or everyone) and may add a note: *"I use this for every VPN ticket - worth sharing?"*.
2. The people who decide get a **notification** (bell, and email if they have chosen that) with a link.
3. On Tickets → Settings → Reply templates, a **Suggestions** list shows the template, who suggested it, the note and who it would be for. The decider can **Accept** (it becomes a shared template, with the wording editable first; the analyst keeps their private copy), or **Decline** with a reason.
4. The analyst is told either way.

Who decides is [question 2](#questions) - FreeITSM has no team lead today.

## What changes for existing installs

Nothing: every shared template stays *Everyone*, nobody is a deciding person until you say so, and *Suggest* only appears once there is somebody to suggest to.

## Stages

1. **Shown to** - teams and/or departments (#565).
2. **Suggestions** - suggest, notify, accept or decline (#564).

## Not in this

- Templates for the portal, WhatsApp or web chat (the picker is only on email replies today).
- Folders or categories of templates.
- Usage counts per template.

## Questions

Each option closest to ITIL 4 is marked. ITIL's *Knowledge management* practice wants shared answers to be **reviewed by someone accountable** before the whole team uses them, and *Service request / Incident management* want communication consistent for the type of work - which is what templates per team or category give.

1. **"Department / team" - which do you mean?**
   - A) **Teams** - a template shows to the analysts in chosen teams.
   - B) **Departments** - a template shows on tickets in chosen departments, whoever answers.
   - C) **Both, as two ways to choose on the same template.** **My recommendation.** **Closest to ITIL:** departments (the ticket's category decides the wording, so the customer gets the same answer whoever replies) - teams are handy for a team's own house style.
2. **Who decides on a suggested template?** FreeITSM has no team lead.
   - A) **Anyone with the existing *Manage the shared reply templates* permission** - no new concept. **My recommendation, closest to ITIL** (an accountable reviewer, set by role).
   - B) A new **Team lead** tick per member on System → Teams - the lead of the team it is suggested for decides; useful elsewhere later (approvals, reports).
   - C) Both: the team's lead if it has one, otherwise the permission holders.
3. **When a template is limited to teams, should analysts in other teams still be able to find it** (for example under *Other teams' templates* at the bottom of the list)?
   - A) **No - hidden, which is what #565 asks for.** **My recommendation.**
   - B) Yes, folded away under *Other teams*.
4. **When a suggestion is accepted, what happens to the analyst's private copy?**
   - A) **Kept** - they can delete it themselves. **My recommendation** (never delete somebody's work for them).
   - B) Removed, so they do not see it twice.
5. **Can an analyst who manages shared templates for one team only edit that team's templates?** Today the permission covers all shared templates.
   - A) **No - the permission stays all-or-nothing for now.** **My recommendation** (simpler; revisit if a second request asks).
   - B) Yes - managing templates becomes per team.

## Decisions

| Date | Decision | Options | Chosen, and why | Who |
|---|---|---|---|---|
| 2026-12-14 | One design page for #564 and #565 | Separate · together | **Together** - suggesting a template to a team needs templates that belong to teams | Me |
| 2026-12-14 | Existing templates on upgrade | Assign to a team · everyone | **Everyone** - today's behaviour stays the default | Me, house rule |
| | Questions 1-5 | | *waiting for answers* | @bigtrodat |
