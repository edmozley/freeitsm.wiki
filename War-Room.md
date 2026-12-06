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

### Was "deliberately absent" - now on its way

This page used to say *"no threads, no emoji reactions, no message permalinks - polish on a tool people use all day; this is not that tool."* On 21 Nov 2026 Ed asked for all of them and more ([design](War-Room-Message-Actions-Design)): **reactions, quotes and permanent links shipped first, then pin, save and mark as unread, then reading the room in your own language, then threads, forward and *Seen by*, then sharing files from Files** - everything in the [design](War-Room-Message-Actions-Design) is now built.

---

## Channels

**Everyone** always exists and is always first — in a real outage you want one obvious place for everybody, not six team rooms and an argument about which to use.

**Team channels** come straight from the teams already set up in System. There is nothing to create and nothing to manage: rename the team and the channel follows, delete the team and the channel goes with it. You cannot rename or archive one, because its identity is not yours to change.

**Channels you create** are for an incident. Any analyst can make one — during an outage, needing an administrator to give you a room is exactly the wrong dependency. Tick *Private* and choose who can see it. Only the creator, or somebody who can manage the war room, can rename or archive it.

> **Archiving does not hide anything.** It stops new messages; the conversation stays readable, because it is the record of what was said during the incident.

**Direct messages** are between the two of you and nobody else.

---

## Mentions and the bell

Type `@` and start typing a name, then pick it from the list or just keep typing. **Backspace at the end of a name removes the whole mention in one press.** By default the picker inserts the first name and only adds a surname when two people share one — you can change that in **Preferences → War room**.

`@everyone` notifies the whole channel. In a war room that is a normal thing to want, not an etiquette problem.

> 🔑 **A mention reaches you anywhere in FreeITSM.** When somebody names you, a bell appears in the header of whatever page you are on — Tickets, Assets, anywhere — showing who, in which channel and what they said, with a click straight through. Optionally a desktop notification too, which is a personal setting (Preferences → War room) and off unless you ask for it.

Being *named* shows differently in the channel list from merely having *missed* something, because they are different problems.

---

## Search

Searches every conversation you can see, or just the one you are in.

> 🔑 **Short things work.** `P1`, `DC2`, an error code, one octet of an IP address. That sounds obvious and is not: the database's own full‑text index refuses to record anything under three characters, so a search for `P1` there would return **nothing at all, with no error** — the worst way for a search to fail during an incident. This search deliberately does not use it.

---

## Doing things with a message

**Right-click a message**, or use its **⋯** button (on a phone, press and hold), for one menu:

- **Ten quick reactions** - 👍 ❤️ 😂 😮 😢 🎉 👀 ✅ 🙏 🔥 - and **+** for every emoji, with a search box (by English name), a tab per group and your recently used ones first. Reactions show under the message with a count; **click one to add or take away yours**, hover to see who. Yours is outlined.
- **Quote** - your reply shows the message in a box above it, with who said it and when; click the box to jump to the original. It is a reference, not pasted text: if the original is deleted, or removed by retention, the box says so.
- **Copy text** - just the message. **Copy with name and time** - the same, with who said it and when. Attachments are copied by name.
- **Copy link** - a permanent link to the message. Opening it shows the conversation scrolled to that message, highlighted, even if it is older than what normally loads. It only works for somebody who can read that conversation; anyone else, or anyone following a link to a message that has gone, is told it is not available.
- **Pin** - puts the message in the **📌 pinned bar** at the top of the conversation, for everyone. The bar shows the newest pin - who wrote it and the start of it, in your language when it has been translated - and clicking it goes to the message (or its thread); with two or more, **Pinned (3) ▸** at the right opens them all. Anyone who can post in the conversation can pin and unpin; who pinned it, and when, shows on the 📌 and in the list. Up to 50 pins per conversation.
- **Save** - keeps the message in your own **Saved** list (the button beside Search), across every conversation; nobody else sees it, and a 🔖 marks it for you. Leave a private conversation and its saved messages drop out of your list.
- **Mark as unread** - the conversation shows as unread from that message, and stays so until you leave it and come back - so you can carry on reading and still be reminded later. (Your own messages never count as unread.)
- **Edit** and **Delete**, as below - they stay on the message too. Deleting a message also unpins it and takes it off everyone's Saved list.

Reacting needs nothing more than being able to post in the conversation: an archived channel shows its reactions but takes no new ones.

> 📵 **Still nothing from the internet.** The emoji are the ones your computer already draws, and the full list ships with FreeITSM as a file. Emoji search is by English names - 1,800 names are not translated; the group names are.

---

## Threads

**Reply in thread** (right-click a message) opens it in the panel on the right with its own reply box, so a side conversation - who is going to floor 3, what the error said - does not fill the main one.

- The message then shows **💬 3 replies · last 17:07**; click it to open the thread.
- Tick **Also send to this conversation** when everyone should see a reply. It appears in both places, marked *↪ replied in a thread*, which opens the thread.
- Replying to a reply adds to the same thread - one level, as in Teams and Slack.
- A thread-only reply does not make the conversation show as unread; one also sent to it does. Mentioning somebody in a thread notifies them as usual, and the bell takes them straight to the reply - so do links, pins and saved messages that point at one.
- Reactions, pins, saving, copying, links and translation all work inside a thread.

---

## Forward and Seen by

**Forward to...** sends a message to another conversation or to a person (their direct message opens if need be), with an optional comment posted just before it.

- The forward carries the **text and any files** - the people there may not be able to read the original - under *↪ Forwarded from Sarah Williams in Everyone · 10:42*, which links back to the original for anybody who can read it.
- Files are **copied**, so deleting a message still really destroys its own files.
- **@names in forwarded text notify nobody again** - forwarding "@Sarah can you look?" does not ping Sarah a second time.

**Seen by** lists who has read a message and when - the first time each person's place in the conversation passed it - and, in a conversation of 30 people or fewer, who has not read it yet. The author is never listed. A reply that lives only inside a thread has no Seen by: reading the conversation does not mean reading the thread.

**Switching Seen by off (administrators):** War room → Settings → **Message retention** → *Seen by*. It is **on by default** - in an outage, knowing an update has actually been seen is half its value - and turning it off **stops recording read times**, it does not just hide them.

---

## Reading in your own language

When an administrator switches it on, **everyone reads the war room in their own FreeITSM language**, whatever language each message was typed in. Four people writing in English, French, Spanish and German each see the whole conversation in their own language.

- A message always shows **as written** first; its translation **fades in** when it arrives (usually a second or two), with a quiet line under it: *Translated from French · Show original*. Click it to see the original, again to go back.
- **Show messages in my language**, in **Preferences → War room**, turns it off (or back on) just for you.
- Names after @, server names, IP addresses, ticket and change references, error codes and anything that looks like code are kept exactly as written.
- An edited message is translated again; a deleted one takes its translations with it.

**Switching it on (administrators):** War room → Settings → **AI** → *Translate messages* → tick, **Save**. It uses the AI provider set on the same tab.

> 🔒 **It is off by default, for a reason.** Switching it on sends the text of war room messages to that AI provider to be translated. Leave it off if messages must not leave the server. Without the provider, or without the internet, nothing breaks - everybody simply sees the messages as they were written, as the chat never waits for it.

> 💷 **What it costs.** Each message is translated **once into each language** and the translation is kept, and each message's own language is worked out once - so an English message is never sent anywhere for an English reader, and a second person reading in German costs nothing. With Claude Haiku 5.5 a busy room (a thousand messages a day, read in four languages) comes to pennies a day. A small, fast model is the right choice for this; the big ones do not translate a two-line chat message any better.

---

## Attachments

Up to five files per message. Screenshots appear in the conversation rather than as a filename you have to open.

**+ offers Computer or Files** (Files only for people who can use the Files module). A file from **Files** is shared as a **link**, not a copy - a card with the file's type icon, name and size and *from Files*:

- It always opens the **latest version** - edit the document tomorrow and everybody who clicks the card sees the new one.
- Each reader gets **their own Files permissions**: View only opens without download (and with the folder's watermark, if it has one); no access shows the card with the file's name, greyed - *You don't have access to this file in Files* - so they know what to ask for.
- A file **deleted or moved to the bin** shows *No longer available in Files*; restore it and the card works again.
- Up to five per message; you can only share a file you can see yourself. Forwarding a message forwards the same link.

**Click a file to open it in a window you can move and resize** - the same viewer Files and Tickets use: PDFs, Word and Excel documents, pictures, video, audio and text, without downloading, with **Download** beside them. The viewer needs no internet either; a type it cannot show simply downloads. Ctrl+click (or a middle click) still opens the file in a new tab.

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

An administrator chooses which lookups Warbot may use on [System → AI tools](AI-Tools-Settings) - its answers go to the AI provider set up for the War Room.

**Warbot can only read.** It cannot raise, change or close anything, and it will not read a ticket out to a room — it points you at the ticket. Every reply is labelled as coming from a bot, and everyone in the channel sees it.

**Projects** questions and the three project commands are offered only to people who can open Projects, and answer about the projects they can see in the company they are working in (or every company they can see, under *All companies*) - the same list as their portfolio. Warbot never mentions a project's money in a channel.

---

## Situation report

For the person who has to tell the business what is going on and cannot read four hundred messages first. Choose how far back to look and whether to cover every channel you can see or just this one, and it drafts: where things stand, what has changed, who is doing what, what is still unknown, and a paragraph you could send as‑is.

It is told to keep speculation labelled as speculation and never to invent a cause or an ETA. **Read it before you send it** — it is a draft written from a chat transcript, and it goes out under your name.

> ⚠️ **The irony is acknowledged rather than hidden.** This and Warbot's plain‑English mode are the only parts of the war room that need the internet. Both are strictly additive: the chat never calls them, never waits for them, and does not degrade without them.

---

## Settings

An administrator decides these, in **War room → Settings**:

| Tab | What |
|---|---|
| **Message retention** | **How long messages are kept** - a week to forever. Old messages are removed as new ones arrive, so there is no scheduled job to set up. **Seen by** - whether people can see who has read each message; on unless you turn it off, and off stops recording read times. |
| **AI** (5.9.0: was *Situation report*) | **The AI provider** - one setting for Warbot's plain-English mode, the situation report and translation. Leaving it unset is a perfectly good choice. **Translate messages** - off until you switch it on, because it sends message text to the provider. |

Each person decides these in **Preferences → War room** (your user menu; the ⚙ Preferences link under the war room's channel list goes straight there), each with a sentence saying what it does:

| Section | Choice |
|---|---|
| **When someone mentions you** | A desktop notification from your browser for each new mention, while FreeITSM is open in a tab. Off until you switch it on; your browser asks permission the first time. War room mentions have their own button in the header, separate from the bell, so this is separate from the bell's desktop notifications under Preferences → Notifications. |
| **Messages in other languages** | *Show messages in my language* - only shown when an administrator has translation on; on unless you turn it off. |
| **Picking a name** | What goes in when you type @ and pick someone: the first name unless two people share it, always the full name, or the full name with backspace taking the surname off first. |

Until 5.9.0 these sat in the war room's left panel, too cramped to explain them.

> 🧰 **Upgraded but not run Database Verification yet?** The war room still works - the newer features simply stay off - and administrators see *"Some newer war room features are switched off until Database Verification has been run"* with a link to it. Earlier 5.9.0 builds failed with an error page instead.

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
