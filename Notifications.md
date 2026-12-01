# Notifications

The bell in the header: what puts something in it, what deliberately does not, and how to change that for yourself. The technical version is [Notifications — Developer Guide](Notifications-Developer-Guide).

Asked for in [discussion #55](https://github.com/edmozley/freeitsm/discussions/55) by Daniel (dschipfel). Shipped in `bbd49c50`.

---

## What it is

A bell at the top of every screen, in every module, showing what has happened on the tickets and tasks that are yours. A red count is how many you have not read. Click one and it opens the ticket.

That is the whole of it. The interesting part is what it *doesn't* do.

---

## 🔑 It is built to stay switched on

A notification bell has one failure mode that matters: it fills up faster than anyone can read it, everybody starts ignoring it, and the feature is dead while still appearing to work. An analyst carrying forty tickets would get there within a day.

So four rules apply to everything, and they are not optional extras:

### 1. You are never told about your own actions

You changed the status. You do not need a notification saying the status changed.

This removes more noise than the other three put together, because analysts make most of the changes on their own tickets.

The exception is deliberate: something the *system* did — an SLA warning, for instance — still reaches you even though the ticket is yours, because nobody performed that action.

### 2. Bulk changes produce nothing

Select fifty tickets, change the status, and the person they belong to gets **no** notifications rather than fifty.

Everything else about a bulk change is unaffected: workflows fire, the audit trail records every ticket. Only the bell is quiet.

### 3. Several changes to one ticket become one entry

If somebody changes the status, then the priority, then adds a note — that is one line in your bell showing **×3**, not three lines.

Entries merge while they are unread and within half an hour of each other. The line shows the most recent thing that happened, so if a ticket was assigned to you and then the requester replied, you see the reply. For a domain or a project, whose line says what happened (*Bradford move: amber to red*), the line is the newest one too.

### 4. Only things worth interrupting you for are on

| Event | On by default |
|---|---|
| A ticket is assigned to me | ✅ |
| A requester replies to my ticket | ✅ |
| Someone adds a note to my ticket | ✅ |
| Someone changes the status of my ticket | ✅ |
| Someone changes the priority of my ticket | ✅ |
| My ticket is approaching its SLA target | ✅ |
| My ticket breaches its SLA target | ✅ |
| A ticket is raised | ❌ |
| A task is created for me | ❌ |
| A task of mine is completed | ❌ |
| A domain I own is expiring, its certificate is expiring, or it changed | ✅ |
| The health of a project I manage changes | ✅ |
| A project I manage goes beyond a time or risk tolerance | ✅ |
| A stage of a project I manage ends in 7 days, and the day before | ✅ |
| A stage of a project I manage closes | ❌ |
| A Hyper-V collector stops reporting, or a cluster's storage cannot be read (people who manage Hyper-V connections, 5.4.0) | ✅ |

"A ticket is raised" is off because that is what the inbox is for. A bell for every new ticket on a busy desk is the definition of noise.

---

## Changing it for yourself

**Preferences → Notifications.** Every type above has a switch. It is your setting and changes nothing for anyone else — there is no administrator setting that overrides it.

If the bell is still busier than you want, the two worth turning off first are **status changed** and **priority changed**: they are the highest-volume and the least likely to need you immediately.

The same tab has two more ways of being told, both **off until you turn them on** (2.10.0):

### On your desktop

**Show desktop notifications** makes each new item in the bell appear as a notification on your computer as well — in Edge on Windows, an ordinary Windows notification, the kind Outlook and Teams raise. You see it while working in another window, and clicking it opens the ticket or task.

- **Your browser asks first.** Turning the switch on brings up the browser's own *Allow notifications?* question. Say no and the switch goes back off, with a line underneath saying how to allow them later (the padlock beside the address). A setting that is on but can never show anything would be a promise the page cannot keep.
- **Test** shows a sample, so you can check it before relying on it.
- **FreeITSM has to be open in a tab.** Minimised, or behind other windows, is fine. With the browser closed nothing arrives — see *What it does not cover* below.
- **Several tabs do not mean several pop-ups.** The tabs share a note of what has already been shown.
- **A burst is not a flood.** At most three appear at once; past that, one line says how many more are waiting in the bell.
- **Only things that reach the bell.** The switches above still decide what counts — turning *status changed* off turns it off here too.

### By email, when a task is yours

**Email me when a task is assigned to me** sends an email whenever a task lands on you: created with you as the owner, or handed to you by somebody else — from the board, the API, a workflow or a repeating task.

- **Nothing for your own actions.** Assigning yourself a task sends nothing, as with the bell.
- **In your language.** The email is written in *your* interface language, not that of whoever assigned it.
- **It needs a mailbox that can send.** It goes out through the same mailbox as password resets and training reminders, and every one — sent or failed — is listed in the send log as **Task assigned**.
- **Bulk changes send nothing**, for the same reason they put nothing in the bell.
- It is separate from the bell's own *task assigned* switch, so you can have the email without the bell entry, or the other way round.

---

## Who gets told

**The analyst the ticket is assigned to, and only them.**

That is a deliberate limit. The alternative — telling everyone who ever touched a ticket — cannot be switched off and turns the bell into exactly the firehose the four rules exist to prevent.

Domains tell their owner and projects tell their [project manager](Projects#alerts-and-workflows). A Hyper-V collector that stops tells everyone who may set up Hyper-V connections in that company, once ([When the collector stops](Hyper-V-Discovery#when-the-collector-stops)).

The cost of that rule - **a ticket you worked on all week goes quiet the moment it is reassigned** - is what **watching a ticket** is for: anyone who watches a ticket is told about it too, whoever it is assigned to ([Watching a ticket](Ticket-Watchers-Developer-Guide)).

---

## Who the bell says did it *(5.8.0)*

Each row names what made the change: a **person**, **the workflow "..."** that did it, **email** for something that arrived by mail, or **FreeITSM** for its own scheduled work. Up to 5.7.0 it named whoever was signed in at the time, so a workflow's change could be credited to someone who never touched the ticket - and left them out of their own team's notification ([#365](Issue-365-Bell-Credited-The-Wrong-Person)).

If a name ever looks wrong, **System → Debug tools → D021** shows a ticket's notifications beside its history and says whether they agree. The ticket's **Audit** (under **⋯ More**) is always the record of who really made each change.

## Why is this here? - the (i) button *(5.8.0)*

Every row in the bell has an **(i)** beside its **x**. Click it and the row opens to explain itself:

| | |
|---|---|
| **Done by** | the person, or **the workflow "..."**, **email** or **FreeITSM** - marked *automatic* when nobody did it by hand |
| **How** | on screen, through the REST API, by a workflow, when new mail arrived, by a scheduled job |
| **When** | in your own time zone |
| **Why you** | you own the ticket, it was assigned to you, you are in the team it was handed to, you are watching it... |
| **Ticket history** | the matching line from the ticket's Audit, and **✓ The ticket history agrees** - or **⚠** with who the history says made the change |
| **Workflows then** | any workflow that ran on the ticket at that moment |

It only ever explains **your own** notifications, and if you can no longer see the ticket it says so instead of showing its history. A row that stands for several merged updates explains the latest. Rows from before 5.8.0 say *only a name was kept*, and still show the matching history line. An administrator looking into a ticket for somebody else uses debug tool **D021**, which gives the same answer from the same code.

## Working down a long list *(5.15.0)*

Contributed by @cloudcogsio in [PR #455](https://github.com/edmozley/freeitsm/pull/455) ([#439](https://github.com/edmozley/freeitsm/issues/439)).

- **The bell stays open while you clear.** Clearing a row with its **x** - Clear or Cancel in the box that asks - no longer closes the list, so you can work down it without reopening the bell each time. Clearing the **last** row closes it, because nothing is left. A row's open **(i)** explanation goes with it.
- **Keyboard users keep their place.** After a clear, focus moves to the next row's **x** - or back to the bell when the list is empty - instead of jumping to the top of the page.
- **Jump to the end.** When the list is longer than the panel, a small round button sits at the bottom centre: an arrow down (**Jump to the end**) while there is more below, and an arrow up (**Back to the top**) once you reach the end. It is hidden when everything fits, and it sits in the middle so it never covers a row's **(i)** or **x**. If your computer is set to reduce motion, it jumps straight there instead of scrolling smoothly.
- **Clear all** is unchanged: it empties the list and the bell stays open.

Both bells get this - the analyst bell and the self-service portal's.

## The portal has one too

Since [portal managers](Portal-Managers), the self-service portal has the same bell for every manager - telling them, when **System → Managers** says to, that someone on their team has raised a ticket. It looks and works exactly like this one, because it *is* this one.

---

## What it does not cover

**War Room mentions are separate.** Being @mentioned in a channel lights up the speech-bubble icon next to the bell, not the bell itself. Both work; they are simply two widgets. See [War Room](War-Room).

**Desktop notifications need https, and an open tab.** Browsers only allow them on a site opened over https, so an install on plain http cannot offer them; the bell itself needs neither. And they come from the open page, so a closed browser gets nothing. Arriving with the browser closed would need *Web Push* — a push service, signing keys and a background worker — which is a separate piece of work, not a setting.

**No email for anything but task assignment.** The task email is the only one so far; everything else is the bell (and the desktop notification, if you have it on).

**SLA notifications need the SLA cron.** `cron/sla_breach_check.php` is what produces SLA warnings and breaches. If that is not scheduled, those two types will never fire — the wiring is there, the trigger is not. See [Installation](Installation).

---

## Related pages

- [Notifications — Developer Guide](Notifications-Developer-Guide)
- [Workflows](Workflows) — the same events drive the bell and your automation rules
- [War Room](War-Room) — mentions, which are the other notification surface
