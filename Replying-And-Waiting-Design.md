# Replying and waiting - Design

**Status: AGREED** (17 December 2026) - @bigtrodat answered the [questions](#questions) on 15 December, all as recommended, with one addition (answer 5: the wake-up status is also something workflows can decide). The answers are in the [decisions](#decisions) table; the build follows them. Built in 6.8.0 - see [Replying and waiting](Replying-And-Waiting).

Covers two requests that meet in the same place - what happens to a ticket once an analyst has answered and is waiting for the requester:
- [#560](https://github.com/edmozley/freeitsm/issues/560) **Action when replying to a ticket**
- [#562](https://github.com/edmozley/freeitsm/issues/562) **Ticket statuses connected to snooze**

## The requests, in their words

> **#560** It would be great if replying to a ticket by an analyst would have some following actions (maybe by workflow?) like: set status to "awaiting response", snooze until reply, if ticket responsibility owner is empty set to currently answering analyst, if ticket responsibility team is empty set to classification department, ...

> **#562** Some ticket statuses are connected to snooze, such as "Awaiting Response", "On Hold". Beside intentionally setting tickets on hold by right click Snooze with a specific date, it might make sense to connect snoozing a ticket to its status as well, to move them out of sight and free the view for the important tickets. Of course this could be achieved by snoozing a ticket manually. But this is always an additional click and you have to specify a wake-up date. With a Reminder and Auto-Close Workflow you can keep effort for those unanswered tickets low.

## What exists today

| Piece | What it does now |
|---|---|
| **Snooze** (right click, or the ticket's menu) | Hides a ticket from the queue until a date and time (*Later today*, *Tomorrow*, *Next week*, or a date). **A reply from the requester wakes it at once.** It always needs a date. |
| **Statuses** (Tickets → Settings → Statuses) | Each has *Closed* and *Pauses the SLA* ticks. *On Hold* and *Awaiting Response* pause the SLA by default. Nothing hides a ticket because of its status. |
| **Workflow trigger** *A ticket has waited a number of days in its status* ([#504](https://github.com/edmozley/freeitsm/issues/504)) | The reminder-then-close chain: remind after 3 days in *Awaiting Response*, again after 7, close after 14. It counts from the last status change or the last message a person wrote, and **runs for snoozed tickets too**. |
| **Workflow triggers** on tickets | Created, assigned, team assigned, status changed, priority changed, **reply received (from the requester)**, note added, and more. **There is no "an analyst replied" trigger.** |
| **Workflow actions** on tickets | Set status, set priority, assign to an analyst, assign to a team, set department, category, type or a field, add a note, send an email... **There is no "snooze" action**, and no way to say "the analyst who replied". |
| **Conditions** | Any ticket field *is empty* / *is not empty* - so "if the owner is empty" can already be written. |

So most of #560 is a **new trigger plus two small additions to what workflows can say**, and #562 is a **new setting on a status**.

## The proposed shape

### Part A - "An analyst replied" (#560)

1. **A new workflow trigger: *An analyst replied to a ticket*.** It fires after a reply or forward has been sent from a ticket (email or a chat channel), with the ticket, the **analyst who replied** and whether it was a reply or a forward. Any condition, any action - the workflows Daniel listed are written once, by an administrator, for everyone:
   - *Set status to Awaiting Response* - already an action.
   - *If Owner is empty → Assign to **the analyst who replied*** - assign is already an action; new is being able to pick **"the analyst who replied"** instead of a named person.
   - *If Team is empty → Assign to a team* - already an action; *which* team is [question 4](#questions).
   - *Snooze* - a **new action, *Snooze ticket*** (Part C).
2. **Optionally, a choice beside Send.** Many service desks want the status to be chosen **per reply** - *Send* for a quick update that keeps the ticket open, *Send and wait* when the ball is now in the requester's court. A small menu on the Send button: **Send** / **Send and set to [Awaiting Response]**, with which status it offers set in Tickets → Settings. See [question 1](#questions).

### Part B - Statuses that put a ticket to sleep (#562)

On **Tickets → Settings → Statuses**, each status gets a new setting:

> **Snooze tickets in this status:** *No* (default) · *Until the requester replies* · *Until the requester replies, or for at most [14] days*

When a ticket **enters** such a status (by hand, by a workflow or by the Send menu), it is snoozed exactly as if an analyst had right-clicked it - the same *Snoozed* folder, the same banner on the ticket, the same audit line - with **no date to pick**. It wakes:
- when the **requester replies** (as every snooze does today);
- when the **days run out**, if a limit is set;
- when its status is **changed again** by anybody - leaving *Awaiting Response* means it is no longer waiting.

The [reminder-then-close workflows](Workflows) keep working underneath: they already run for snoozed tickets, so a ticket can be out of sight **and** still be chased after 3 and 7 days and closed after 14 - exactly the combination described in #562.

### Part C - A *Snooze ticket* workflow action

For anything Part B does not cover: *for [3] days*, *until [a date field]*, or *until the requester replies* (with the same optional limit). It uses the same snooze code as the right-click menu.

## What changes for existing installs

Nothing until someone sets it up: no status snoozes by default, no workflow uses the new trigger, and Send stays a single button unless the option is switched on. A ticket already snoozed by hand keeps its date.

## Stages

1. **The trigger** *An analyst replied*, **"the analyst who replied"** as an assignee, and the **Snooze ticket** action. (Covers all of #560.)
2. **Snooze per status** on Tickets → Settings → Statuses. (Covers #562.)
3. **The Send menu** - only if question 1 says yes.

## Not in this

- Snoozing on anything other than tickets.
- Changing how a requester's reply wakes a ticket (it always has).
- A new kind of "waiting" view - snoozed tickets stay in the existing *Snoozed* folder.

## Questions

Each option closest to ITIL 4 is marked. ITIL's *Incident management* and *Service request management* practices expect a ticket that is waiting for the user to be clearly marked as waiting (a status), to pause the clock, to be **followed up** and, if the user never answers, closed after a defined time - not to be left in the queue or forgotten.

1. **Where should "after I reply" live?**
   - A) Only as a workflow (*An analyst replied*) - an administrator decides for everyone.
   - B) Only as a choice beside Send (*Send and set to Awaiting Response*) - each analyst decides per reply.
   - C) **Both** - the workflow for the rules that are always true (assign if empty), the Send choice for the status. **My recommendation. Closest to ITIL:** the status records an honest fact about *this* reply (is it now waiting for the user?), which only the analyst knows.
2. **"Snooze until reply" - should there always be a limit?**
   - A) Until the requester replies, no limit.
   - B) **Until the requester replies, or at most N days (you choose N, default 14).** **My recommendation, closest to ITIL** - nothing can sleep for ever unseen.
   - C) Always a fixed number of days.
3. **"If the owner is empty, set it to the analyst who replied" - a workflow, or a plain setting?**
   - A) Only by a workflow (*An analyst replied* + *Owner is empty* → *Assign to the analyst who replied*).
   - B) **Also a tick on Tickets → Settings → General: *Replying to an unowned ticket makes you its owner* (off by default).** **My recommendation** - it is the commonest rule and should not need a workflow. **Closest to ITIL:** every incident has one owner from first response.
4. **"If the team is empty, set it from the classification department" - which team?** A department can be looked after by several teams today.
   - A) **A new *Default team* on each department** (Tickets → Settings → Departments); empty means leave the team alone. **My recommendation, closest to ITIL** (routing by category to one resolver group).
   - B) The department's team when it has exactly one, otherwise leave it.
   - C) The replying analyst's own team.
5. **When a snoozed-by-status ticket wakes because the requester replied, should its status change?**
   - A) Leave it (it stays *Awaiting Response*, but awake and back in the queue).
   - B) **Move it to a status you choose on that status (e.g. *Awaiting Response → Open*), default *leave it*.** **My recommendation, closest to ITIL** - the ticket is no longer waiting for the user, so the status should say so.
6. **Which statuses should snooze on a fresh install?** None (my recommendation - nothing changes until you choose), or *Awaiting Response* and *On Hold*, as you described?

## Decisions

| Date | Decision | Options | Chosen, and why | Who |
|---|---|---|---|---|
| 2026-12-14 | One design page for #560 and #562 | Separate · together | **Together** - "snooze until reply" in #560 and #562 are the same feature, and the Send choice sets the status that does the snoozing | Me |
| 2026-12-15 | Where "after I reply" lives | Workflow · Send choice · Both | **Both** - the workflow for rules that are always true, the Send choice for the status of this reply (closest to ITIL) | @bigtrodat |
| 2026-12-15 | A limit on "snooze until reply" | None · Until reply or at most N days · Fixed days | **Until the requester replies, or at most N days (default 14)** - nothing sleeps for ever unseen (closest to ITIL) | @bigtrodat |
| 2026-12-15 | Owner empty -> the analyst who replied | Workflow only · Also a tick | **Both** - the workflow, and a tick on Tickets -> Settings (off by default) | @bigtrodat |
| 2026-12-15 | Team empty -> which team | Default team per department · The only team · Replying analyst's team | **A Default team on each department** (closest to ITIL) | @bigtrodat |
| 2026-12-15 | Status when a snoozed-by-status ticket wakes on a reply | Leave it · Move it | **Move it to a status chosen on that status, AND let workflows decide too** (the workflow trigger *reply received* already sees the ticket wake) | @bigtrodat |
| 2026-12-15 | Statuses that snooze on a fresh install | None · Awaiting Response and On Hold | **None** - with a clear note in the help that the option exists | @bigtrodat |
| 2026-12-17 | Status | | **AGREED** - build stages 1-3 | Me |
