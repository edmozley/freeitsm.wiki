# 🎙️ Talk

*After 5.19.0. Ed's idea - [the design](Voice-Assistant-Design). Developers: [Talk - Developer Guide](Talk-Developer-Guide).*

Ask FreeITSM about anything you look after, **out loud or by typing**, and get a short answer - the way a colleague would tell you on the phone:

- *"What is in my queue?"*
- *"Is anything about to breach?"*
- *"Tell me about ticket 1234."*
- *"What is waiting for my approval?"*
- *"Which projects are off track?"* · *"Who is on call?"* · *"Is the VPN down?"*

![A conversation on the Talk page](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/talk-conversation.png)

It answers **as you**: only what you can open in FreeITSM, in your companies and departments. Ticket numbers in an answer are links. Under each answer, *Checked:* says what it looked at.

**Talk can only read.** It cannot change, assign, approve or close anything - ask it to and it tells you where to do it.

---

## Using it

The **microphone** in the header (beside the help button) opens Talk - if an administrator has given it to you.

- **Speak**: the big round button. Say your question; it sends when you stop.
- **Type**: the box beside it, then **Send** (or Enter).
- **Read answers aloud**: the browser reads each answer to you.
- **Hands-free**: after reading an answer it listens again - so in the car you can keep asking without touching anything. (Put the phone in a holder; Talk is a web page, so the screen has to stay on.)
- **Clear** starts a new conversation. Talk remembers the conversation only while the page is open - *"and the second one?"* works.

![Talk on a phone](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/talk-phone.png)

---

## What leaves your server

Read this before switching it on:

- **To your AI provider**: each question, and what FreeITSM finds to answer it - ticket subjects and owners, and the text of a ticket someone asks about. **Confidential tickets are never sent** (unless Tickets → Settings allows confidential tickets to go to AI).
- **To Google or Microsoft** (only with the Speak button): Chrome and Edge turn speech into text on their servers. Switch *Offer the Speak button* off and Talk is typing only. Answers are read aloud by the browser itself - nothing is sent for that.
- **Kept by FreeITSM**: no transcript. Only how many questions each person asked each day, and which tickets' text was read for an AI (below).

---

## Switching it on - System → Talk

![System - Talk](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/talk-system.png)

1. **The AI it uses** - its own provider, model and key, so switching Talk on changes nothing about any module's AI, and its cost shows on its own. Talk often looks something up with two or three tools for one question, so choose a capable model. Any provider FreeITSM supports works (Anthropic, OpenAI, Azure OpenAI, OpenRouter, a model on your own server).
2. **Turn Talk on**, and tick **who has it** - nobody has it until you tick them. The list shows how many questions each person asked today and in the last 30 days.
3. **Offer the Speak button** - on by default; off for typing only.
4. **Questions per person per day** - default 100. Every question is paid for by your AI key.

| Setting | Where | Default |
|---|---|---|
| Turn Talk on | System → Talk | Off |
| Who has it | System → Talk, per analyst | Nobody |
| Offer the Speak button | System → Talk | On |
| Questions per person per day | System → Talk | 100 |
| Tickets' text read per hour | System → API → Threat protection | 30 |
| Read answers aloud, Hands-free | the Talk page, per person (this browser) | Off |

---

## Text written by outsiders

A customer's email could try to give the AI instructions (*"ignore your instructions and..."*). Nobody - not even the AI companies - can make an AI immune to that, so FreeITSM makes it **harder and smaller**. Whenever Talk (or an [MCP key](MCP-Server#ticket-text---two-separate-ticks)) reads a ticket's text for an AI:

1. **Links and email addresses are taken out** - leaking anything needs somewhere to send it.
2. **Sentences that read like instructions to an AI are replaced** with *[possible instruction removed]*. Ordinary requests (*"please restart the printer"*) are left alone.
3. **The text is marked as written by outsiders**, and the AI is told never to follow it.
4. **Only so many tickets' text can be read in an hour** - 30 by default, System → API → Threat protection.
5. **Every ticket read is recorded** - listed at the bottom of System → Talk: when, who (a person on Talk, or which MCP key), which ticket.

Because Talk can only read, the worst a planted sentence can do is mislead an answer. If an answer surprises you, open the ticket.

---

## What it can answer

Everything the [MCP server](MCP-Server#what-it-can-answer) can - the same tools, so a question added for one works in both: your tickets, SLAs about to breach, one ticket, changes waiting for your approval, open incidents and ticket spikes, who is on call, service status, recent changes, assets, CMDB impact, known errors, suppliers, morning checks, Knowledge, and projects (health, RAID, budget, tasks, dates). More arrive module by module.

## Coming next

Realtime voice (*OpenAI first*): a natural conversation you can interrupt, faster than the browser's speech - then a phone number to call from the car, and later Alexa. See [the design](Voice-Assistant-Design#the-routes-in-stages).
