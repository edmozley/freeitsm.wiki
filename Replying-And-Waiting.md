# Replying and waiting

*New in 6.8.0 ([#560](https://github.com/edmozley/freeitsm/issues/560), [#562](https://github.com/edmozley/freeitsm/issues/562)).*

Once you have answered a ticket, the ball is often in the requester's court. These options let FreeITSM handle that moment for you: set the status in the same click as Send, take tickets out of the queue until the requester answers, and bring them back - with the right status - when they do.

📘 **Step-by-step guide with screenshots:** [What's new in FreeITSM 6.8.0 (PDF)](https://github.com/edmozley/freeitsm/wiki/guides/Whats-New-In-6.8.0.pdf) - this feature and everything else in 6.8.0.

**None of it is switched on in a new install.** Every status behaves as before, there is one Send button, and replying assigns nothing, until you choose otherwise.

---

## Send and set to...

**Tickets → Settings → General → After you reply → Second Send button** - choose a status, for example *Awaiting Response*.

The reply window then has a second button beside **Send**:

![Send and set to Awaiting Response, beside Send](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/replying-waiting-send-buttons.png)

It sends your reply (or forward) and moves the ticket to that status in one click. Plain **Send** leaves the status alone, so a quick update to an open ticket stays open. Chat channels (WhatsApp, Telegram and the others) get the same button.

| | |
|---|---|
| **Where** | Tickets → Settings → General |
| **Default** | *Off - one Send button* |
| **Which statuses** | Any active status that is not closed. If the chosen status is later closed or switched off, the button disappears |

---

## Statuses that snooze

**Tickets → Settings → Statuses → a status → Snooze tickets in this status**:

| Choice | What happens to a ticket that enters the status |
|---|---|
| **No** *(default)* | Nothing - as before |
| **Until the requester replies** | Snoozed until the requester answers |
| **Until the requester replies, or for at most a number of days** | Snoozed until they answer, or the days run out - whichever comes first. 14 is a good start |

![The status editor with Snooze tickets in this status](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/replying-waiting-status-snooze.png)

A snoozed ticket leaves the queue for the **Snoozed** folder, with the same banner and history line as a right-click snooze - but with no date to pick. It wakes:

- when the **requester replies** (by email, the portal or a chat channel);
- when the **days run out**, if you set a limit;
- when its **status changes again** - leaving *Awaiting Response* means it is no longer waiting.

**When the requester replies, move it to** - pick a status such as *Open*, and a reply moves the ticket there as it wakes. *Leave the status as it is* keeps today's behaviour. A status that snoozes shows a 💤 **Snoozes** label in the list.

Your reminder-then-close workflows ([#504](https://github.com/edmozley/freeitsm/issues/504)) keep running for snoozed tickets, so a ticket can be out of sight **and** still be chased after a few days and closed after two weeks.

> A good setup: *Awaiting Response* and *On Hold* snooze until the requester replies or 14 days, and move to *Open* on a reply; the second Send button sets *Awaiting Response*.

---

## Replying assigns the ticket

**Tickets → Settings → General → After you reply** - *Replying to a ticket nobody is assigned to makes you its assigned analyst*. Off by default. A forward never does it - forwarding to a supplier is not taking the ticket on.

![The After you reply settings](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/replying-waiting-general-settings.png)

---

## Workflows

For anything else, **Workflows** has a new trigger and three new actions:

| | |
|---|---|
| **Trigger: An analyst replied to a ticket** | Runs after every reply or forward sent from a ticket, by email or a chat channel. It knows who replied (`{{analyst_id}}`), whether it was a reply or a forward (`{{kind}}`) and the channel (`{{channel}}`) |
| **Assign ticket to the analyst who replied** | Use with that trigger, usually with the condition *Assigned analyst is empty* |
| **Assign ticket to its department's default team** | Uses the **Default team** set on each department (Tickets → Settings → Departments). A department with no default team leaves the team alone |
| **Snooze ticket** | Until the requester replies (with at most a number of days), or for a number of days |

For example: *An analyst replied to a ticket* + *Assigned team is empty* → *Assign ticket to its department's default team*.

To change the status when a requester replies to a ticket in a waiting status, use the status's own **move it to** setting - or, for anything more particular, the existing trigger *The requester replies to a ticket* with a condition on the status.

---

## Why it works this way

The choices - both a workflow and a Send button, a limit of 14 days, a default team per department, nothing on by default - were agreed with @bigtrodat and are recorded on [Replying and waiting - Design](Replying-And-Waiting-Design).

## See also

- [Tickets](Tickets)
- [Workflows](Workflows)
- [Replying and waiting - Developer Guide](Replying-And-Waiting-Developer-Guide)
- [Snoozing tickets - Developer Guide](Snoozing-Tickets-Developer-Guide)
