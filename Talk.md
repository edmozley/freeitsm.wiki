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

## Live voice - OpenAI *(after 5.19.0)*

A natural conversation, like a phone call: answers start in under a second, and you can interrupt (*"no, the other one"*). Same tools, same rules - read-only, only what you can see.

![Live voice on System - Talk](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/talk-live-settings.png)

**Switching it on** - System → Talk → **How Talk speaks** → **OpenAI live voice**. The AI under *The AI it uses* must be **OpenAI**, with a key. Then the **live model**:

| Live model | How it works | *The AI it uses* is... |
|---|---|---|
| **gpt-realtime-2.1** (or -mini) | One model listens, talks and looks things up itself. Choose its **voice** (marin or cedar recommended). | used only for typed questions |
| **gpt-live-1.1** (or gpt-live-1) | A voice that talks, handing the thinking to a backend model, which looks things up. | **the backend model** - an OpenAI model such as gpt-6-luna |

**Live minutes per person per day** (default 30): live voice is paid per minute; a call hangs up when the minutes run out, and typing still works. System → Talk shows each person's live minutes over 30 days.

**Using it** - the big button on the Talk page becomes a **phone**. Press it, allow the microphone, and just talk; the conversation appears as text as you go. Press it again to hang up.

![The call button](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/talk-live-page.png)

**What leaves your server**: while a call is open, the sound of the conversation goes to OpenAI. **Your OpenAI key never reaches the browser** - FreeITSM makes the call to OpenAI itself and hands the browser only the connection details, and every lookup the model asks for is run by FreeITSM, as the person talking.

## What leaves your server

Read this before switching it on:

- **To your AI provider**: each question, and what FreeITSM finds to answer it - ticket subjects and owners, and the text of a ticket someone asks about. **Confidential tickets are never sent** (unless Tickets → Settings allows confidential tickets to go to AI).
- **To Google or Microsoft** (only with the Speak button): Chrome and Edge turn speech into text on their servers. Switch *Offer the Speak button* off and Talk is typing only. Answers are read aloud by the browser itself - nothing is sent for that.
- **Which answers may go at all** is yours to choose on [System → AI tools](AI-Tools-Settings): untick a tool and Talk cannot use it. Tools that carry personal details or ticket text start unticked.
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

Everything the [MCP server](MCP-Server#what-it-can-answer) can - the same tools, so a question added for one works in both: your tickets, SLAs about to breach, one ticket, changes waiting for your approval, open incidents and ticket spikes, who is on call, service status, recent changes, assets, CMDB impact, known errors, suppliers, morning checks, Knowledge, projects (health, RAID, budget, tasks, dates), your tasks and what is due, software licences and who uses an application, requests waiting for your approval and where a request has got to - and, once allowed on [System → AI tools](AI-Tools-Settings), a person's details and starters and leavers.

**Added after 6.1.0 (MCP expansion Wave 2):** one change in full and what is scheduled this week; one problem with its workaround; contracts needing notice or renewal; Knowledge articles due for review; what is in the calendar; a ticket's or task's checklist progress; one asset, and warranties and leases running out; a configuration item and what it is connected to; morning check and service history over a period. Example questions for each are on the in-app help (System → Help → Talk → *What you can ask*), and on each module's page under *Asking AI about ...*. The "Looked at" line under an answer names each one in plain words, in every language.

## Coming next

A phone number to call from the car (no app, works with CarPlay and Siri), and later Alexa. See [the design](Voice-Assistant-Design#the-routes-in-stages).
