# AI transparency

How FreeITSM uses AI, what happens to your data when it does, and how the people you support are told. This page is the general statement. Your own install's facts, read live from its settings, are on **System -> Trust Center** ([Trust Center](Trust-Center)).

*Built in stages: the Trust Center shipped in 7.4.0; the web chat label, the portal page and this page are in the next release ([Enterprise readiness roadmap](Enterprise-Readiness-Roadmap), item 5).*

## The statement

**AI is off until you switch it on.** A fresh install sends nothing to any AI provider. Each AI feature - reply cleanup, Knowledge answers, CMDB, workflows, forms, the help assistant and the rest - is set up on its own, with its own provider, model and key, so you can switch on one and leave the others off.

**You choose where it goes.** Bring your own key for Anthropic, OpenAI, OpenRouter or Azure OpenAI, or keep it in-house on your own model server (Ollama, LM Studio, vLLM or any OpenAI-compatible endpoint) with no cloud fallback. A request goes straight from your FreeITSM server to the provider you chose - never through anyone else.

**No telemetry.** Nothing about your install, your records or your use of AI is sent to the FreeITSM project.

**Each feature sends only what it needs.** Tidying a reply sends that reply; answering a web chat visitor sends their question and the public Knowledge articles that match it.

**Confidential tickets are kept from AI by default.** A ticket marked confidential is never sent to an AI feature unless you change **Tickets -> Settings -> General**.

**Text from outside is treated as data, not instructions.** Messages written by customers and strangers are fenced off and cleaned of links and instruction-like sentences before an AI reads them. This makes a "prompt injection" harder and smaller; no software can promise to stop one ([How AI fits together](How-AI-Fits-Together)).

**Every call is recorded.** **System -> AI activity** records each call - feature, provider, model, who it was for, which record, tokens and outcome - kept for 365 days by default. What was sent and what came back is **not** kept unless you switch that on, and then only the people you name can read it, and every reading is logged ([AI activity](AI-Activity)).

**A person is in charge by default.** Most AI features draft or suggest and an analyst decides. Where AI acts on its own - answering web chat visitors, or an AI step you add to a workflow - it is because you switched that on.

**People are told when AI is involved.** Web chat marks every AI answer and says so as the chat opens (on by default). The self-service portal can show a **How AI is used** page. Both are below.

**Facts, not claims.** FreeITSM does not say your install "complies" with the EU AI Act, GDPR or anything else - that judgement belongs to the organisation running it. FreeITSM gives you the facts and the switches to make it.

## Web chat: telling visitors it is AI

Every web chat widget that answers with AI has a setting, **Tell visitors when an answer comes from AI** (Tickets -> Settings -> Web chat -> the widget -> AI answers). It is **on by default**, including for widgets made before it existed. When on:

- each AI answer carries a small **AI** tag beside the widget's name - never a reply from someone on your team;
- the chat opens with *"Answers here come from an AI assistant. You can ask for a person at any time."* (the second sentence only when the widget offers a person).

![A web chat answer with the AI tag, and the opening line](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/ai-transparency/webchat.png)

**Why on by default.** Many laws - the EU AI Act among them (article 50, in force from August 2026) - require people to be told when they are talking to an AI. A widget out of hours, or with AI switched off, says nothing about AI because no AI is answering.

You can switch it off for a widget, and the Trust Center will then show a **Look** line naming how many AI widgets do not tell visitors.

## The portal's How AI is used page

**System -> Self-service portal -> Show a "How AI is used" page** - off by default - adds a **How AI is used** tab to the portal. It tells the people you support, in plain words:

- which AI features are switched on, the provider and model each one uses, and the host it sends to;
- whether requests marked confidential are kept from AI;
- how long the record of AI use is kept, and whether what was sent and answered is kept;
- that nothing is sent to the makers of the software.

![The portal's How AI is used page](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/ai-transparency/portal-ai.png)

It is read from your settings as the page opens, so it is always up to date. It shows the **AI facts only** - the Trust Center's security facts (two-step sign-in, encryption, the ways in) are never on the portal: they help an auditor and an attacker alike.

![The setting under System -> Self-service portal](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/ai-transparency/ssp-setting.png)

## The Trust Center

Two lines join the Trust Center's **Artificial intelligence** section: whether every web chat widget that answers with AI tells visitors so (a **Look** line if any does not), and whether the portal page is on.

![The Trust Center's AI section](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/ai-transparency/trust-center.png)

## Settings

| Setting | Where | Default |
|---|---|---|
| Tell visitors when an answer comes from AI | Tickets -> Settings -> Web chat -> a widget | **On** |
| Show a "How AI is used" page | System -> Self-service portal | Off |

## Why it works this way

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 22 Dec 2026 | Where the statement lives | wiki only / website / **website privacy page + wiki + in-app** | all three | the wiki and website describe FreeITSM in general; only the install can say how it is set up | me |
| 23 Dec 2026 | The web chat label: a setting, and its default | always on / **a setting, on by default** / a setting, off | a setting, on by default, existing widgets included | telling people they are talking to an AI is a legal duty in many places (EU AI Act art. 50); a setting because an organisation may already say so in its own words on the page - an exception to "an upgrade keeps today's behaviour", made on purpose | me |
| 23 Dec 2026 | The portal page: default | **off** / on | off | nothing new appears on a portal by surprise; an MSP may want to word it itself | me |
| 23 Dec 2026 | What the portal page shows | the whole Trust Center / **AI facts only** | AI facts only | the security half lists gaps - useful to an auditor and to anyone looking for a way in, and a portal is open to everyone you support | me |
| 23 Dec 2026 | The tag's text | translated / **"AI", as the rest of the widget** | "AI" | the widget's own words are English everywhere; a translated widget is a separate piece of work | me |

## Related

- [Trust Center](Trust-Center) - your install's facts, for auditors
- [AI activity](AI-Activity) - the record of every AI call
- [How AI fits together](How-AI-Fits-Together) - the rules every AI feature follows
- [Web chat](Web-Chat) - [AI transparency - developer guide](AI-Transparency-Developer-Guide)
