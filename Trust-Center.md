# Trust Center

**System -> Trust Center** is one page of facts about your install for the people who have to vouch for it: an auditor, a data protection officer, a security lead. It answers the questions a DPIA, a supplier questionnaire or an EU AI Act review asks every time - which AI features are on, where each one sends, what is kept, who can read it - straight from your settings. *Since 7.4.0 ([Enterprise readiness roadmap](Enterprise-Readiness-Roadmap), item 5); how FreeITSM approaches AI in general is on [AI transparency](AI-Transparency).*

![The Trust Center](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/trust-center.png)

## What it shows

Every line is read from the settings at the moment the page opens, so it can never disagree with them. Each one is marked **Good**, **Note** or **Look**, and **Open** takes you to the setting behind it.

**Artificial intelligence**
- That FreeITSM has **no telemetry**: nothing about your install or its records is sent to the FreeITSM project.
- How many AI features are set up, and a table of **every AI feature** - whether it is set up, its provider and model, and the host it **sends to** (for example `api.anthropic.com`, or your own server for a custom endpoint).
- Whether **confidential tickets** are kept from AI (Tickets -> Settings -> General).
- *(next release)* Whether every **web chat** widget that answers with AI tells visitors so - a **Look** line counts any that do not ([AI transparency](AI-Transparency#web-chat-telling-visitors-it-is-ai)).
- *(next release)* Whether the self-service portal shows its **How AI is used** page ([AI transparency](AI-Transparency#the-portals-how-ai-is-used-page)).
- What the **[AI activity](AI-Activity)** log keeps: how long calls are recorded, whether prompts and responses are kept and by how many named readers, and whether a SIEM file is written.

**Security**
- How many analysts use **two-step sign-in**, and how many administrators do not.
- Whether stored secrets (mailbox passwords, API keys, integration credentials) are **encrypted** (AES-256-GCM).
- Whether the page was opened over **HTTPS**.
- How many **ways in** from outside are switched on, and how many have something worth a second look - summarised from [System -> Security overview](Security-Overview), which has the detail.
- That every **sign-in** is recorded.

## Facts, not claims

The page never says the install "complies" with anything. Whether it meets a law or standard is a judgement for the organisation running it; the page gives them the facts to make it.

## Giving it to someone without an account

Press **Print**. The print shows the facts only - no menus, no settings - and your browser's print dialog can save it as a PDF.

## Who can open it

At the bottom of the page, administrators choose **Who can open this page**:

| Choice | Who | Default |
|---|---|---|
| Administrators only | Administrators | **Yes** |
| Administrators and the people I choose | Administrators, plus the analysts ticked in the list - a data protection officer, a security lead or an internal auditor who is not an administrator | |
| Every analyst | Every active analyst | |

- **Administrators can always open it**, whatever is chosen.
- People who are not administrators open it from their **account menu** (the initials at the top right):

![Trust Center in the account menu](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/trust-center-menu.png)

- Only administrators can change who may open it, and every change is recorded in the system log.
- **Why administrators only by default:** the page lists security gaps as well as strengths. That is what an auditor needs, and also what someone looking for a way in would want.

## Related

- [AI activity](AI-Activity) - every AI call, with export and the optional SIEM file
- [Security overview](Security-Overview) - every way in, in detail
- [Trust Center - developer guide](Trust-Center-Developer-Guide)
- [Enterprise readiness roadmap](Enterprise-Readiness-Roadmap) - item 5, and why it works this way (Decisions)
