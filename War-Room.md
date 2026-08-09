# War Room

Chat that runs on your own server, for when **Teams, Slack or the internet are unavailable**.

> **It is not a Teams replacement and does not try to be.** Nobody is giving up their real chat tool for it. The point is that it works on the day the real one cannot.

---

## Why it exists

When the internet drops, the on‑premise service desk is often the last thing still running on the LAN — and it already knows every analyst, which team they are in, and what is currently on fire. So it is the natural place for people to gather.

The alternative, on the day it happens, is everybody standing up and shouting across the office, or a WhatsApp group on personal phones that half the team is not in.

---

## 🔑 Being a fallback is not a licence to make it thin

The first version had team channels and nothing else, on the argument that a break‑glass tool should stay minimal and that every feature added is a lifecycle to maintain.

That was the wrong instinct, and it is worth recording why, because the same argument will come up again:

- **A tool nobody enjoys using in calm conditions is not the one they reach for at 3am.** Familiarity is what makes a fallback usable, and familiarity comes from using it.
- **An outage is the worst possible moment to discover a gap.** Not being able to start a side conversation, or to find what somebody said forty minutes ago, costs real minutes exactly when minutes are expensive.
- The lifecycle argument was **true but narrow**. It correctly identified the cost of user‑created channels and then applied it to everything, including features (search, attachments, DMs) that carry no lifecycle at all.

So: channels you create, direct messages, search, attachments, and a situation report. What survived the rethink is listed under [What did not change](#what-did-not-change) — those decisions were right.

---

## What it does

| | |
| --- | --- |
| **Everyone** | An all‑hands room that always exists and is always first |
| **Team channels** | One per team you belong to, derived from your teams |
| **Your own channels** | Any analyst can create one, give it a topic, make it private, and archive it afterwards |
| **Direct messages** | Between any two analysts |
| **Search** | Across every conversation you can see, or just the one you are in |
| **Attachments** | Up to five per message; screenshots show inline |
| **Situation report** | Reads the chat and drafts the update to the business |
| **Presence** | Who is here, and who is in the war room but in another channel |
| **Retention** | A setting: 7 days to forever. Attached files go with the message |

Analysts only. The self‑service portal does not get this.

### Still deliberately absent

No threads, no @mentions, no emoji reactions, no editing or deleting a message, no message‑level permalinks. These are polish on a tool people use all day; this is not that tool.

---

## Channels: four kinds, one table

Everything is a row in `warroom_channels` with a `kind`, so a message needs exactly one foreign key instead of a nullable column per kind. The kinds differ in **where their identity comes from**:

| Kind | Identity | Lifecycle |
| --- | --- | --- |
| `all` | Fixed. One row, seeded. | None |
| `team` | `team_id`, UNIQUE, CASCADE. **The name is not stored** — it is read from `teams` at display time. | None: managed by managing teams |
| `custom` | A stored name. | Create, rename, archive |
| `dm` | `dm_key` = `"<lower id>:<higher id>"`, UNIQUE. | None |

> 🔑 **A team channel still cannot go wrong.** It cannot be duplicated (UNIQUE on `team_id`), cannot be orphaned (CASCADE), and cannot be renamed into something the team is no longer called (the name is never stored). All the properties that made "a channel IS a team" attractive are kept by the constraint, without that constraint having to be the whole design.

> ⚠️ **The `dm_key` UNIQUE is not tidiness.** Without it, two people opening a DM with each other at the same moment get one conversation each and neither sees the other's — precisely the failure you would hit mid‑incident, when both are trying to reach the other.

Channels are created **on demand at list time**, not by an installer or a scheduled job, so a team created ten minutes ago has a channel the first time anybody looks.

> 🔑 The **Everyone** channel always exists and is always first. In a real outage you want one obvious place for everybody, not six team rooms and an argument about which to use.

**Archiving stops new messages and nothing else.** The conversation stays readable, because it is the record of what was said during an incident. Only the creator, or somebody with `war_room.manage`, can rename or archive.

---

## Search: why it does *not* use the full‑text index

FreeITSM has a full‑text search corpus, built for tickets. The war room deliberately does not use it, and instead scans with `LIKE`.

Two reasons, both of which bite exactly the strings people type into a war room:

1. **Minimum token size.** MySQL's full‑text index refuses to record anything shorter than three characters. `P1`, `AD`, `DB`, `VM`, `DC`, `HQ` and any single octet of an IP address are all below it. A search returns **nothing at all, with no error** — the worst way for a search to fail during an incident.
2. **Tokenisation.** Full text splits on non‑word characters, so `10.0.0.5`, `SRV-01` and a UNC path are broken into pieces and cannot be matched as one string without boolean‑mode syntax nobody should have to know.

Chat volumes are small — retention bounds the table, and it holds one row per *message* rather than per document — so a scan is the right trade here even though it would be the wrong one for tickets.

> ⚠️ If war room volumes ever stop being small, the fix is an index, **not** moving to full text. That would silently reintroduce problem 1.

Scoping happens **inside** the query, not by filtering results afterwards. Filtering afterwards is the version that looks correct and quietly starves the result set.

---

## Attachments

Storage goes through `includes/uploads.php`, the one home for the rules, so it inherits all three defences: an extension **and** mime whitelist, a random stored filename drawn from our own list rather than the caller's string, and directory protection.

> ⚠️ **There is no `content_type` column, and that is the point.** What an attachment is served as is worked out from its extension against our own map at serve time ([security finding F5](Security)). Storing the uploader's claim would only leave something for a future endpoint to trust by mistake, so the temptation is removed rather than merely documented.

The directory is **denied wholesale**, not just for dangerous extensions: everything reaches a browser through `api/war-room/attachment.php`, which authorises against the channel the message is in. Guessing an attachment id from a DM you are not in returns 404 — the same answer as a file that does not exist, so the two cannot be told apart.

> ⚠️ **Retention is not the only way a message disappears.** Deleting a *team* cascades its channel, its messages and their attachment rows — and nothing in that chain touches the filesystem. So an orphan sweep runs on the send path, rate‑limited to once an hour, **regardless of the retention setting**. Without it, "keep forever" would mean the rows go and the bytes stay. Found by clearing test data and noticing two files left behind.

---

## The situation report

During an incident somebody has to send an update to the business every half hour and cannot read four hundred messages first. The report reads the chat over a chosen period and drafts: where things stand, what changed, who is doing what, what is still unknown, and a paragraph they could send as‑is.

The prompt is written for that one reader, and its most important instruction is about **restraint**: say when analysts are speculating, never promote a guess to a cause, never offer an ETA the chat has not given, and say so plainly when the conversation is too thin to brief on. A summary that invents a cause reads exactly like one that found a cause — and it goes out to the whole company under somebody's name.

> ⚠️ **The irony is acknowledged rather than hidden.** The war room exists for when the internet is down, and this is the one part of it that needs the internet. So it is strictly additive: the chat never calls it, never waits for it, and does not degrade without it. When the provider is unreachable the panel says exactly that, and the settings page says it too, so an administrator reads it before an incident rather than during one.

The transcript is scoped to the channels the **caller** can read, in SQL — a manager's summary can never quote a DM they are not in, which would be a novel way to leak one.

Configured under **War room → Settings → Situation report**, using the shared AI provider panel (namespace `warroom_ai`, default Sonnet — the job is judgement, not summarising).

---

## Warbot

An assistant that sits in the room. Mention it — `@Warbot how many P1s are open?` — or use a command.

### 🔑 The hands and the brain are separate, and that is the whole design

| | Needs the internet? | |
| --- | --- | --- |
| **The hands** — the tools in `includes/warbot/tools.php` | **No.** Plain SQL. | `open_incidents`, `service_status`, `recent_changes`, `on_call`, `asset_lookup`, `impact_of`, `search_knowledge` |
| **The brain** — the language model | Yes | Chooses a tool, phrases the answer |

The war room exists for the day the internet is down. A bot whose every answer needed a remote model would be useless in exactly the situation it was built for — and *worse* than useless, because a bot sitting silently in the room reads as broken rather than as absent.

So Warbot **degrades instead of dying**. When the provider is unreachable it says so, and the slash commands still run the same handlers with no model involved:

```
/p1        open critical tickets      /open     all open tickets
/status    service status             /changes  what changed recently
/oncall    who is on call             /asset <name>   look up a machine
/impact <name>  what depends on it    /kb <words>     find a runbook
```

> 🔑 `/changes` is the one that earns its place. "What changed this morning?" is usually the first useful question in an incident, and it matches on the **work or outage window**, not on when the change was typed up — a change raised three weeks ago and executed at 06:00 is exactly the one you are looking for.

### The registry is the product, not the bot

Each tool is declared once — name, description, JSON schema, required capability, PHP handler. Warbot is one consumer of that array. **An MCP server is a second one, and a thin adapter rather than a rewrite.** That is why the registry came first and the protocol later: it lets the tools that actually earn their place during an incident be discovered before any transport is built around them.

### Safety posture

- ⚠️ **Every tool is read-only.** Warbot reads chat, so anyone in the room can type instructions at it, and the moment it reads ticket content a customer could plant instructions in an email. Read-only makes prompt injection *embarrassing* rather than dangerous. Verified with a real attempt: it declined, and could not have complied.
- **Answers are operational, not personal.** Warbot replies in a channel, so its audience is everyone present. The tools return counts, states, hostnames and what changed — never ticket bodies or requester details. Asked to read out a ticket, it points at the Tickets module instead.
- **Tools run as the message's author**, not as whoever triggered the answer, so nobody can have their question answered with somebody else's permissions.
- **Always labelled `bot`.** Somebody arriving mid-incident must not mistake a machine's answer for a colleague's, especially when it is about to be repeated to the business.
- The reply is triggered by the browser after the send, so no message waits on a model round trip. The endpoint re-derives the channel, the asker and whether Warbot was addressed, and **refuses to answer the same message twice**.

> ⚠️ **A PHP trap worth knowing if you touch the tool loop.** A tool that takes no arguments arrives from Anthropic as `"input": {}`. `json_decode(…, true)` turns that into an empty PHP **array**, and re-encoding produces `[]` — a JSON array. The API then rejects the echoed turn with `tool_use.input: Input should be an object`. It fails *intermittently*, only once the model reaches for a parameterless tool, so it looks like a flaky provider rather than a bug. `aiProviderChatTools` casts every `tool_use` input back to an object.

Configured with the **same `warroom_ai` provider as the situation report** — one key, both features. Leave it unset and Warbot is commands-only, which is a perfectly good answer.

## What did not change

These were right the first time and survived the rethink.

- **No external dependencies.** The page loads nothing from the internet — no CDN script, no web font, no remote image. 🔑 *What rots is dependencies, not code.* A break‑glass chat is fine **because** it has nothing that can go stale; the same could not be said of a video call, which needs a working certificate on every participant's device.
- **Retention applied on write, not by cron.** An emergency tool must not depend on somebody having configured a scheduled job.
- **Polling, not SSE.** Apache + mod_php holds one process per open connection, so thirty analysts each keeping an `EventSource` open would sit on thirty workers indefinitely — during an incident, when the rest of the app is busiest. The 3‑second poll also carries presence, the channel list and the unread counts, so all four cost one request. It stops while the tab is hidden.
- **`analyst_id` is `SET NULL`, not `CASCADE`.** Delete an analyst and the conversation survives. These messages are the record of what was said; losing half of it because somebody left the company would be the wrong trade. Those rows render as *Former analyst*.
- **Using it is plain module access.** Creating a channel and opening a DM included — during an outage you do not want a permission between an analyst and the only chat that still works. Only the two administrator decisions (retention, AI provider) are gated by `war_room.manage`.

---

## Security

- **Channel access is checked server‑side on every read and every write**, not by rendering a shorter channel list — verified with a positive control (the same account, same module, a channel it *is* entitled to) so a passing 403 cannot be a module‑level refusal in disguise.
- **Every piece of message text is inserted with `textContent`.** Never `innerHTML`, never a template string built from a body, never a filename dropped into markup — including the AI report, which is model output rendered as pre‑wrapped text rather than markdown. There is no sanitiser on purpose: not producing HTML is stronger than cleaning it afterwards.
- The retention and AI keys are declared in the module's settings manifest, so the tab that shows a setting and the capability that guards it cannot drift apart, and the generic writer refuses any key nobody owns.

---

## Known gaps

- ⚠️ **English only at present.** The other 23 locales have no `lang/<locale>/war-room.php`. Safe — a missing namespace file falls back to English rather than erroring — but outstanding work, not a decision.
- No help page yet, unlike every other module.
- No **D008** Debug Tools health check yet. Worth having precisely because this is a break‑glass feature: an admin should be able to confirm it works *before* they need it.
- Messages are not linked to an incident record.

---

## Reference

- Service layer: `includes/warroom.php`
- Endpoints: `api/war-room/` — `poll.php`, `send.php`, `channels.php`, `search.php`, `attachment.php`, `sitrep.php`
- Page: `war-room/index.php` · Settings: `war-room/settings/` · Strings: `lang/en/war-room.php`
- Attachments: `war-room/attachments/` (`.htaccess` + `web.config`, both denying the directory)
- Mobile: `assets/css/mobile.css` **LAYER 19** — see [Mobile‑Friendly](Mobile-Friendly)
- Changelog: **#1008**, **#1009**
- Related: [Teams](System) (team channels come from here) · [Service Status](Service-Status) (where an outage gets recorded) · [Full‑Text Search](Full-Text-Search) (and why this module does not use it)
