# War Room

Chat that runs on your own server, for when **Teams, Slack or the internet are unavailable**.

> **It is not a Teams replacement and does not try to be.** Nobody is giving up their real chat tool for it. The point is that it works on the day the real one cannot.

🔧 Building on it? See the **[War Room Developer Guide](War-Room-Developer-Guide)**.

---

## Why it exists

When the internet drops, the on‑premise service desk is often the last thing still running on the LAN — and it already knows every analyst, which team they are in, and what is currently on fire. So it is the natural place for people to gather.

The alternative, on the day it happens, is everybody standing up and shouting across the office, or a WhatsApp group on personal phones that half the team is not in.

> 🔑 **Being a fallback is not a licence to make it thin.** The first version had team channels and nothing else, on the argument that a break‑glass tool should stay minimal. That was the wrong instinct: a tool nobody enjoys using in calm conditions is not the one they reach for at 3am, and an outage is the worst possible moment to discover you cannot start a side conversation or find what somebody said forty minutes ago.

---

## What it does

| | |
| --- | --- |
| **Everyone** | An all‑hands room that always exists and is always first |
| **Team channels** | One per team you belong to, taken from the teams you already have |
| **Your own channels** | Anyone can create one, give it a topic, make it private, archive it afterwards |
| **Direct messages** | Between any two analysts |
| **Mentions** | `@name` or `@everyone`, with a bell on every page in FreeITSM |
| **Search** | Across every conversation you can see, or just this one |
| **Attachments** | Up to five per message; screenshots show inline |
| **Edit and delete** | Your own messages; administrators can delete anyone's |
| **Warbot** | An assistant that looks things up for you |
| **Situation report** | Drafts the update you would send to the business |
| **Retention** | 7 days to forever. Attached files go with the message |

Analysts only. The self‑service portal does not get this.

### Still deliberately absent

No threads, no emoji reactions, no message permalinks. These are polish on a tool people use all day; this is not that tool.

> 🔄 **Changing (21 Nov 2026):** Ed has asked for threads, reactions, permanent links and more - see [Doing things with a message - design](War-Room-Message-Actions-Design). This section is replaced as each piece ships.

---

## Channels

**Everyone** always exists and is always first — in a real outage you want one obvious place for everybody, not six team rooms and an argument about which to use.

**Team channels** come straight from the teams already set up in System. There is nothing to create and nothing to manage: rename the team and the channel follows, delete the team and the channel goes with it. You cannot rename or archive one, because its identity is not yours to change.

**Channels you create** are for an incident. Any analyst can make one — during an outage, needing an administrator to give you a room is exactly the wrong dependency. Tick *Private* and choose who can see it. Only the creator, or somebody who can manage the war room, can rename or archive it.

> **Archiving does not hide anything.** It stops new messages; the conversation stays readable, because it is the record of what was said during the incident.

**Direct messages** are between the two of you and nobody else.

---

## Mentions and the bell

Type `@` and start typing a name, then pick it from the list or just keep typing. **Backspace at the end of a name removes the whole mention in one press.** By default the picker inserts the first name and only adds a surname when two people share one — you can change that in the panel on the left.

`@everyone` notifies the whole channel. In a war room that is a normal thing to want, not an etiquette problem.

> 🔑 **A mention reaches you anywhere in FreeITSM.** When somebody names you, a bell appears in the header of whatever page you are on — Tickets, Assets, anywhere — showing who, in which channel and what they said, with a click straight through. Optionally a desktop notification too, which is a personal setting and off unless you ask for it.

Being *named* shows differently in the channel list from merely having *missed* something, because they are different problems.

---

## Search

Searches every conversation you can see, or just the one you are in.

> 🔑 **Short things work.** `P1`, `DC2`, an error code, one octet of an IP address. That sounds obvious and is not: the database's own full‑text index refuses to record anything under three characters, so a search for `P1` there would return **nothing at all, with no error** — the worst way for a search to fail during an incident. This search deliberately does not use it.

---

## Attachments

Up to five files per message. Screenshots appear in the conversation rather than as a filename you have to open.

Files are only ever reachable through FreeITSM, which checks you can read the channel first — a link to one is no use to anybody who cannot. They are deleted along with their message, including when retention removes it.

---

## Editing and deleting

You can edit your own messages, and delete your own; an administrator can delete anybody's.

> **Both are recorded rather than silent.** An edited message is marked *edited*, and a deleted one leaves a line saying who removed it. The text and any files really are destroyed — so a mistakenly pasted password is genuinely gone — but the conversation does not get an unexplained gap. A reader cannot otherwise tell whether something was removed or never said, and that is exactly what a post‑incident review needs to know.

---

## Warbot

An assistant that sits in the room. Mention it — `@Warbot how many P1s are open?` — or use a command.

It can tell you: open tickets at any priority · which services are degraded and what customers are being told · **what changed recently** · who is on call · a machine by hostname or asset tag · what depends on a configuration item · whether there is a runbook · *(3.3.0)* which [projects](Projects) are off track, how one is going, and which project dates - a go-live, a move - are coming up, which is often what is behind an incident.

> 🔑 **The commands work when the internet does not.** Warbot's lookups are ordinary database queries running on your own server. Only understanding a plain‑English question needs an AI provider — so if one is not configured, or cannot be reached, Warbot says so and these still work:
>
> ```
> /p1        open critical tickets      /open     all open tickets
> /status    service status             /changes  what changed recently
> /oncall    who is on call             /asset <name>   look up a machine
> /impact <name>  what depends on it    /kb <words>     find a runbook
> /projects  live projects, health     /project <name> how a project is going
> /dates [days]   project dates coming up
> /help      this list
> ```

`/changes` is the one that earns its place: *what changed this morning?* is usually the first useful question in an incident, and it matches on when the work or outage was scheduled rather than when the change was written up — so a change raised three weeks ago and carried out at 06:00 is the one it finds.

**Warbot can only read.** It cannot raise, change or close anything, and it will not read a ticket out to a room — it points you at the ticket. Every reply is labelled as coming from a bot, and everyone in the channel sees it.

**Projects** questions and the three project commands are offered only to people who can open Projects, and answer about the projects they can see in the company they are working in (or every company they can see, under *All companies*) - the same list as their portfolio. Warbot never mentions a project's money in a channel.

---

## Situation report

For the person who has to tell the business what is going on and cannot read four hundred messages first. Choose how far back to look and whether to cover every channel you can see or just this one, and it drafts: where things stand, what has changed, who is doing what, what is still unknown, and a paragraph you could send as‑is.

It is told to keep speculation labelled as speculation and never to invent a cause or an ETA. **Read it before you send it** — it is a draft written from a chat transcript, and it goes out under your name.

> ⚠️ **The irony is acknowledged rather than hidden.** This and Warbot's plain‑English mode are the only parts of the war room that need the internet. Both are strictly additive: the chat never calls them, never waits for them, and does not degrade without them.

---

## Settings

Two decisions belong to an administrator, in **War room → Settings**:

- **How long messages are kept** — a week to forever. Old messages are removed as new ones arrive, so there is no scheduled job to set up.
- **The AI provider** — one setting powers both Warbot's plain‑English mode and the situation report. Leaving it unset is a perfectly good choice.

Two belong to you, in the panel on the left of the war room: whether to show a desktop notification when you are mentioned, and whether picking a name inserts the first name or the full name.

> 🩺 **Check it before you need it.** `System → Debug Tools → D008` confirms the whole module works — channels, delete rules, attachments, retention and Warbot's lookups. Worth running on a quiet day, because this is a tool you open when things are already going wrong.

---

## What makes it dependable

- **Nothing on the page comes from the internet** — no CDN script, no web font, no remote image. 🔑 *What rots is dependencies, not code.* A break‑glass chat is fine **because** it has nothing that can go stale.
- **Retention is applied as messages arrive**, not by a scheduled job somebody may never have set up.
- **Deleting an analyst does not delete the conversation.** These messages are the record of what was said; losing half of it because somebody left the company would be the wrong trade. Those lines show as *Former analyst*.
- **Using it needs no special permission** — including creating a channel and opening a DM. During an outage you do not want a permission between an analyst and the only chat that still works.

---

## Known gaps

- 🌐 **Translated** into 22 languages besides English (`lang/*/war-room.php`). A locale without the file falls back to English rather than erroring.
- Messages are not linked to an incident record.
- The [MCP server](MCP-Server) (3.2.0) exposes most of the same tools to an outside AI assistant; it adds its own company gate, because the older Warbot tools are not company-scoped.

---

## Reference

- 🔧 **[War Room Developer Guide](War-Room-Developer-Guide)** — files, architecture and the traps
- Related: [Teams](System) (team channels come from here) · [Service Status](Service-Status) · [Mobile‑Friendly](Mobile-Friendly)
- Changelog: **#1008**, **#1009**, **#1010**, **#1011**, **#1012**
