# Web chat channel

Put a **chat window on any website** and every conversation becomes a normal FreeITSM ticket. A visitor drops a few lines of `<script>` onto their site, a floating chat launcher appears, and their messages land in the inbox in the right company — answered by analysts from the same reading pane they use for email and WhatsApp. It's a third inbound channel that reuses the whole ticket pipeline.

> **Status.** **Live:** the embeddable widget, the pre-chat name+email prompt, visitor → ticket, analyst replies delivered back to the visitor, per-company routing, the full security model (public key + origin allowlist + per-conversation token + rate limiting), and — as of part three — **office hours**, **AI answers** (assist/deflect) and **escalation** (talk to a person / email me back). **The one piece still to wire:** *sending* the offline reply out from the company's service-desk mailbox (`email-when-away`); the toggle saves but delivery isn't built yet. This page documents the whole design, marking what is live versus planned.

---

## What it is, in one line

A web chat widget is the **self-hosted twin of a WhatsApp number**: it drives one messaging channel (`channel_type = 'webchat'`, `provider = 'freeitsm'`, no external provider or credentials), so once a message arrives it flows through the same ticket, inbox, thread and reply machinery as every other channel. There is nothing new on the analyst's side — a web chat ticket looks and behaves like a WhatsApp ticket.

## How a chat becomes a ticket

1. The visitor opens the widget and (if the widget asks for it) enters their **name and email** — the pre-chat gate, so every ticket has a real requester.
2. They type a message. It's ingested onto the ticket membrane as a **Web chat**-origin ticket, pinned to the widget's company.
3. It appears in the inbox exactly like any other ticket. The analyst replies from the normal reading-pane composer.
4. The reply is delivered back into the visitor's chat window (the widget polls for new messages every few seconds).
5. One conversation is one ticket; further messages thread into it.

## Setting it up: from zero to a live widget

Two sides: create the widget **inside FreeITSM**, then paste one snippet onto **the website**.

### 1. (Once per install) Set the Public base URL
The embed snippet points browsers at *your* FreeITSM host to load `widget.js`. FreeITSM builds that URL from the **Public base URL** — the same setting the WhatsApp channel uses, at the top of **Tickets → Settings → Messaging**. Set it to the address the outside world reaches this install on (e.g. `https://itsm.yourcompany.com`). If it's blank, FreeITSM falls back to whatever address you're browsing from, which is fine for local testing but not for a real embed. The host must be reachable over **HTTPS** from the customer's site, and served over HTTPS itself (browsers block a chat widget loaded over plain HTTP on a secure page).

### 2. Create the widget
**Tickets → Settings → Web chat → Add.** Fill in:
- **Name** (e.g. "Acme website"), and on a multi-company install the **Company** these conversations belong to.
- **Greeting**, **accent colour**, **launcher text** — the look of the widget.
- **Allowed website(s)** — one origin per line, e.g. `https://www.acme.com` (and `https://acme.com` if both are used). *Only* these sites may show the widget. Leave blank only while testing.
- Leave **Ask for name + email first** on unless you have a reason not to.
- Optionally set office hours, email-when-away and AI answers (see [Settings](#settingsevery-control)).

Click **Save**. FreeITSM mints the widget's **public key** and shows the **embed snippet** right there in the modal — ready to copy.

### 3. Paste the snippet onto the website
The snippet looks like this (your real key replaces the placeholder):

```html
<script>
  (function(d){
    var s=d.createElement('script');
    s.src="https://itsm.yourcompany.com/api/webchat/widget.js";
    s.async=true;
    s.setAttribute('data-freeitsm-widget',"wc_XXXXXXXX");   // your public widget key
    d.head.appendChild(s);
  })(document);
</script>
```

Paste it **just before the closing `</body>` tag** on every page that should show the chat window (in most CMSes this is a "custom code / footer scripts" box, so it applies site-wide). The widget renders itself inside a **Shadow DOM**, so the host site's CSS can't touch it and vice-versa — it looks the same on any site.

### 4. Check it's wired in
Reload the site — the launcher appears in the corner. Send a test message; it should arrive in **Tickets** as a *Web chat*-origin ticket in the chosen company. Reply from the reading pane; the reply appears back in the widget within a few seconds.

> **If the launcher doesn't appear**, it's almost always the **Allowed website(s)** list not matching the site's real origin (scheme + host, no path, no trailing slash), or the **Public base URL** pointing somewhere the browser can't reach. Both are deliberate: a widget that isn't on an allowed origin is refused.

> **Never regenerate the key casually** — it's baked into every page carrying the snippet. There's no "rotate key" button today; deleting and recreating a widget mints a new key and means re-pasting the snippet everywhere.

## Settings — every control

Managed under **Tickets → Settings → Web chat** (its own `tickets.webchat` permission, separate from the WhatsApp credentials tab — the widget key is public, so there are no secrets to protect here).

### Identity & appearance
| Control | What it does |
|---|---|
| **Name** | Internal label; also the title shown on the chat panel. |
| **Company** | Pins every conversation from this widget to one company (multi-company installs). |
| **Greeting** | The opening line shown when the chat opens. |
| **Accent colour** | Hex colour for the launcher, header and the visitor's message bubbles. |
| **Launcher text** | The label on the floating button (e.g. "Chat to us"). |
| **Allowed website(s)** | The site origins permitted to embed this widget (one per line). Empty = any site (testing only). |
| **Ask for name + email first** | The pre-chat identity gate. On by default, so every ticket has a real requester. |

### Availability — office hours *(live)*
| Control | What it does |
|---|---|
| **Office hours** | Pick an existing SLA business-hours calendar, or "Always open". Outside those hours the widget shows your **offline message** and still takes the enquiry as a ticket to answer later. |

### Email delivery *(configured; sending still pending)*
| Control | What it does |
|---|---|
| **Email replies to the visitor if they've left the chat** | If an analyst replies while the visitor is no longer watching the chat, send that reply to the email they gave, so the conversation continues by email. Requires a mailbox for that company (see [Email direction](#email-who-it-comes-from)). |

### AI answers *(live)*
| Control | What it does |
|---|---|
| **Answer from the Knowledge base with AI** | When a visitor asks a question, AI drafts an answer before a person is involved — from this widget's company's articles plus shared ones, and only those marked **public** ([Knowledge](Knowledge)). |
| **When AI answers** | *Assist* — always raise a ticket as well. *Deflect* — only raise a ticket if the visitor escalates. |
| **Offer a live agent** | The AI always lets the visitor ask to speak to a person. |
| **Offer a ticket by email** | The AI lets the visitor raise a support ticket — created with an AI **summary** in the body and the **full chat log attached as a `.txt`** file. |
| **AI answers before offering a person** *(after 5.19.0, [#525](https://github.com/edmozley/freeitsm/issues/525))* | After this many answers the AI stops and offers a person instead; whatever the visitor writes next hands them over. **0 = no limit** (the default, as before). 3 suits most teams. |
| **An analyst's reply shows** *(#525)* | Whose name an analyst's reply carries in the chat: **their first name** (the default), **their full name**, or **the widget's name** (as before). |

![The widget's AI settings: AI answers before offering a person, and whose name an analyst's reply shows](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/525-widget-settings.png)

### Formatted answers and clickable links *(7.4.0, [#605](https://github.com/edmozley/freeitsm/issues/605))*

The AI's answers are shown **formatted**: headings, bold and italic, numbered and bulleted lists (nested steps too) and code. **Web addresses are clickable** in every message - the AI's and a person's - and open in a **new tab**, so the visitor's chat stays open. A person's reply is shown exactly as typed, with only its links made clickable. Nothing to switch on.

| Before | After |
|---|---|
| ![The AI's answer showing raw Markdown characters](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/605-before.png) | ![The same answer as a formatted list with a clickable link](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/605-after.png) |

Only plain web links are made clickable (http and https) - never anything that could run a script - and anything that looks like HTML in an answer is shown as text.

### Pictures from the articles *(7.4.0, [#605](https://github.com/edmozley/freeitsm/issues/605))*

| Control | What it does | Default |
|---|---|---|
| **Show pictures from the articles in answers** (in the widget's AI section) | The AI may show up to **three pictures** from the **public** articles its answer is built from - a screenshot of the right button, the router's lights - and the visitor can **click a picture to enlarge it**, and click again to zoom in (Esc or the x closes it). | Off |

![An AI answer with a picture from the article](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/605-picture.png)

![The picture enlarged](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/605-lightbox.png)

📘 **Guide with screenshots:** [Pictures in web chat answers - switching it on, writing articles that get the right picture, and picture descriptions step by step (PDF)](https://github.com/edmozley/freeitsm/wiki/guides/Web-Chat-Pictures-Guide.pdf)

How it stays safe - the visitor is not signed in to FreeITSM:
- A picture is shown **only in the chat it was chosen for**, using that chat's private key - nobody else can fetch it, not even another chat on the same widget, and no picture can be reached by guessing its number.
- Only pictures from articles marked **public** (the same rule as the AI's answers), and only while they stay public: make an article internal and its pictures stop showing.
- Switch the setting off and pictures stop at once, in old chats too (each shows its description instead).
- The ticket the analyst reads says *[picture: description]* where the visitor saw the picture.
- Everywhere else, Knowledge pictures are still only for people who are signed in.

#### Picture descriptions - optional *(next release, [#605](https://github.com/edmozley/freeitsm/issues/605))*

On its own the chat chooses a picture by its **caption** (its alt text) - and a pasted screenshot usually has none. In **Knowledge -> Settings -> AI -> Picture descriptions** you can set up a separate AI model **that can see pictures**. It describes each picture in your public articles **once** - the screen, the buttons and menus by name, anything highlighted - and the chat then chooses by that, so *"where is the Rota menu?"* finds the screenshot of the menu bar even though nobody captioned it. It reads any screen, your own in-house systems included: it describes what is visible, so it needs no prior knowledge of the system.

| Control | What it does | Default |
|---|---|---|
| **Provider / Model / API key** (the usual AI panel) | The model that describes pictures. Choose one that can see pictures - Claude Haiku, GPT-4o mini, Gemini Flash, Llama 4 and many more on OpenRouter. Its own key, so its cost shows on its own line. | Not set up - nothing is described, and the chat works exactly as before |
| **Pictures in public articles** | How many are described, waiting, or could not be described (with the reason - for example a model that cannot see pictures). | - |
| **Describe** | Describes the waiting pictures now (and tries again any that failed). | - |

- New and changed pictures are described in the background every 30 minutes - the **Knowledge picture descriptions** job on **Reporting -> System logs -> Background jobs**, where a failing run shows like any other job.
- **Only pictures in public articles** are sent to the model - the only ones the chat can show. Internal articles' pictures never leave your install for this.
- The chat **never waits** for a description: a picture not described yet is chosen by its caption.
- Each picture is described once; a changed picture is described again. Every call appears in the AI activity log.

![The Picture descriptions section after Describe](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/605-desc-settings.png)

![The chat finding the menu bar screenshot - which has no caption - from its description](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/605-desc-chat.png)

Which pictures: PNG, JPEG, GIF or WebP pictures **in the article's text** - uploaded, pasted, dragged in or inserted from Files in the editor. Files attached to the article as documents (a PDF, for example) are not shown. *(Before the release after 7.5.0, only pictures added through the REST API worked - [write-up](Issue-605-Web-Chat-Editor-Pictures).)*

### Ending the chat *(7.4.0, [#605](https://github.com/edmozley/freeitsm/issues/605))*

| Control | What it does | Default |
|---|---|---|
| **Let the visitor end the chat** | An **End chat** button beside *Talk to a person*. The AI also offers to end the chat - a button under its answer - once the problem is solved or the visitor says thanks or goodbye. | Off |
| **When the visitor ends the chat, set the ticket to** | *Leave it as it is*, or a status of your choice (for example *Closed*). Applied **only while nobody from the team has been asked for or has joined** - a ticket a person is working on is never changed. | Leave it as it is |

When the visitor ends the chat:
- it takes **no more messages**, and the visitor sees *You ended the chat.* and **Start a new chat**;
- the ticket's **history** says the visitor ended the chat (whatever the status setting);
- **Start a new chat** begins a new conversation - and so a **new ticket**, in the usual way.

The same *Start a new chat* appears when the service desk closes the chat's ticket.

| The AI offers to end the chat | Ended |
|---|---|
| ![After "thanks", an End chat button under the AI's answer](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/605-end-offer.png) | ![You ended the chat, and Start a new chat](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/605-ended.png) |

![The widget's Ending the chat settings](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/605-settings.png)

### Telling visitors it is AI *(next release, [AI transparency](AI-Transparency))*

| Control | What it does | Default |
|---|---|---|
| **Tell visitors when an answer comes from AI** (in the widget's AI section) | Each AI answer carries a small **AI** tag beside the widget's name - never a reply from someone on your team - and the chat opens with *"Answers here come from an AI assistant. You can ask for a person at any time."* | **On**, existing widgets included |

On by default because many laws, the EU AI Act among them, require people to be told when they are talking to an AI. Switch it off only if your own page already says so - the [Trust Center](Trust-Center) then shows a **Look** line for each widget that does not tell visitors.

![A web chat answer with the AI tag, and the opening line](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/ai-transparency/webchat.png)

### Handing over to a person *(after 5.19.0, [#525](https://github.com/edmozley/freeitsm/issues/525))*

- **When a person is asked for** - **Talk to a person**, the visitor saying so (the AI recognises "can I speak to someone?" and "yes" to its offer), or writing again after the AI's last allowed answer - the chat becomes a ticket (deflect mode) and **the AI says nothing more**, in assist mode too. The visitor is told *"I'm asking someone from our team to take over. Please stay on this chat - they'll reply here, and you'll see when they join."* - not that they are already through.
- **When the analyst replies**, the chat shows *"Sam has joined the chat."* and the reply carries the analyst's name (see the setting above), not the widget's.
- These are rules in the code, not requests to the AI: it is not asked again once a person is involved.
- **Rules for what the AI may say** - for example *"Never suggest installing or uninstalling software"* - are set once for all Knowledge AI under **Knowledge -> Settings -> AI -> Rules the assistant must follow** ([Knowledge](Knowledge#rules-the-assistant-must-follow-after-5190-525)).
  - The AI sees the last 20 messages of the chat and is told how many times it has answered, so a rule like *"after three troubleshooting steps, offer a technician"* can be followed (after 6.7.0, [#580](https://github.com/edmozley/freeitsm/issues/580)). A rule is still a request to the AI, not a guarantee - for a hard stop, set **AI answers before offering a person** on the widget: after that many answers it offers a person, in code, whatever the AI would have said.
- Once a person has been asked for or has joined, the visitor no longer sees the AI's typing dots when they write (after 6.7.0, [#580](https://github.com/edmozley/freeitsm/issues/580)).
- A web chat ticket now fires **A ticket is created** for [workflows](Workflows), with its **Origin** - see [Issue 525](Issue-525-Web-Chat-Hand-Off-And-Workflow-Origin).
- The visitor-facing sentences are English, like the rest of the widget's own messages.

## Security & authentication

This is the part worth understanding, because a chat widget is the only bit of FreeITSM a random member of the public can reach.

**The widget key is public, not a secret.** It ships in the customer's page source — anyone can View Source and read it. So it is treated as a *public address label*, never a password. It grants exactly one thing: the ability to **start** a conversation, and only from an allowed origin. It cannot read tickets, cannot read anyone's chat, and grants no admin.

**A per-conversation token is the real capability.** When a visitor starts a chat, they get a private token stored only in their browser. Every send and every poll must present it. Reading or posting to an existing conversation needs that token — so even though the widget key is visible to everyone, one visitor can never read another visitor's chat.

**Origin allowlist.** Each widget lists the website addresses allowed to embed it. Requests are checked against it using the browser's `Origin` header, falling back to the `Referer` origin for same-origin embeds (a page served from the same host as FreeITSM sends no `Origin`). If someone copies your key onto `evil-site.com`, the origin won't match and it's refused. This is a strong deterrent against key-copying — not a cryptographic guarantee, since `Origin`/`Referer` can be absent outside a real browser, which is exactly why the per-conversation token, not the origin, is what protects a conversation's contents.

**Rate limiting.** New conversations are capped per IP per minute, and messages per conversation per minute, to blunt abuse of the public endpoints.

## Email: who it comes from

A common worry: if we email the customer (`someone@gmail.com`), aren't we spoofing gmail? **No.** The customer's email is only ever a *recipient*, never a sender. Any outbound email goes **from your own company service-desk mailbox** (the same authenticated Microsoft/Google/SMTP mailbox that handles that company's email tickets), **to** the customer — an ordinary reply from your domain, identical to answering an email ticket.

The practical consequence: **offline-email only works if that company has a mailbox configured**, because a web chat ticket arrives through the widget, not through a mailbox, so FreeITSM has to pick the company's service-desk mailbox to send from. No mailbox → nothing to send from → the toggle can't act.

The AI "raise a ticket by email" route doesn't send anything at the moment it's raised — it just **creates a ticket** (customer as requester, AI summary as body, chat log attached). Outbound only happens later if an analyst replies, again from your mailbox.

## Multi-company

A widget is pinned to a company, so its conversations are isolated to that company exactly like WhatsApp numbers and mailboxes. On a single-company install none of this is visible — it behaves as you'd expect.

> **Knowledge base scoping.** The AI answers only from the widget's own company's articles plus ones shared with every company, and only from articles an author has marked **public**. See [Knowledge](Knowledge).
>
> **Every article defaults to "Analysts only"** — including ones written before that setting existed. So after upgrading, the widget's AI stays quiet until you mark some articles public. That is deliberate: nothing written for internal eyes reaches a stranger unless someone chooses it.

## Status: what's live

| Area | State |
|---|---|
| Embed widget (launcher + Shadow-DOM panel), pre-chat name/email, polling delivery | ✅ Live |
| Public endpoints (`config` / `start` / `send` / `poll`) + full security model | ✅ Live |
| Visitor → ticket in the right company, analyst replies back to the visitor | ✅ Live |
| Settings: appearance, origins, availability, email, AI toggles (save/read) | ✅ Live |
| **AI answers** (assist/deflect), **office-hours** gating, **escalation** (agent / email) | ✅ Live |
| Formatted AI answers, clickable links, **End chat** ([#605](https://github.com/edmozley/freeitsm/issues/605)) | ✅ Next release |
| **Email-when-away** — actually *sending* the reply out from the company mailbox | 🚧 Next build — toggle present, delivery not yet wired |

For the engineering detail — tables, endpoints, the channel reuse, and the resume plan — see the **[Web Chat: Developer Guide](Web-Chat-Developer-Guide)**.

## Roadmap — still to build

AI answers, office-hours gating and escalation shipped in part three. What's left, in rough priority order:

1. **Email-when-away delivery** — the only remaining part-three piece. When an analyst replies and the visitor has left (or on an "email me back" escalation), email the reply from the **company's service-desk mailbox** to the visitor (requires that company to have a mailbox; see [Email direction](#email-who-it-comes-from)). The ticket and AI summary are already created — this is purely the *sending* step.
2. ~~**Per-company Knowledge scoping**~~ — **done.** AI answers are scoped to the widget's company + shared articles, and to articles marked public. See [Knowledge](Knowledge).
3. **Live delivery upgrade** — replace polling with SSE for instant replies without the 3-second poll.
4. **Nice-to-haves** — a proper "rotate key" action; letting the analyst's name (rather than the channel name) label agent replies in the widget; typing indicators / unread badges; file uploads from the visitor.

See also the `project_webchat_channel` memory note and the **[Developer Guide → Resume plan](Web-Chat-Developer-Guide#resume-plan-whats-left-to-wire)**.

## Related pages

- [WhatsApp channel](WhatsApp) — the sibling channel this reuses
- [Web Chat: Developer Guide](Web-Chat-Developer-Guide)
- [Tickets](Tickets) · [Multi-Tenancy](Multi-Tenancy) · [AI Providers](AI-Providers) · [Knowledge](Knowledge) · [SLA Management](SLA-Management)
