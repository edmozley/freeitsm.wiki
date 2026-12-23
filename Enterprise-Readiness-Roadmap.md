# Enterprise readiness roadmap

**Status: PROPOSAL** (21 Dec 2026). Strategic direction, not a commitment: nothing here has a date or a contract behind it until its own design is agreed and it ships in a release.

## Why this page exists

Large organisations choose an ITSM platform with a Request for Information (RFI): a long workbook asking, requirement by requirement, whether a product meets each need **fully** (generally available, no material limitation), **partially** (a limitation, a workaround, a third party or roadmap) or **not at all**.

In December 2026 I completed one for a global enterprise - informally, as the author of FreeITSM rather than as a bidder. Answered honestly against today's release (7.2.0), FreeITSM met about 85 of 143 product requirements fully, 55 partially and 3 not at all. The service questions (implementation teams, 24x7 support) do not apply to open-source software and are left aside here.

This page turns the partial answers into a plan. It is written in general terms: it describes what enterprise RFIs typically ask for, not any one organisation's document.

## Where FreeITSM already scores well

These areas met the enterprise bar today, and the roadmap should protect them:

- **Core ITSM** - incident, request, problem, change (enforced approvals, risk policies, evidence export), knowledge, self-service, workflows, assets and contracts.
- **AI under the customer's control** - a provider per feature (Azure OpenAI in the customer's tenant, or a local model), confidential tickets excluded by default, a person approves every change. See [How AI fits together](How-AI-Fits-Together).
- **Microsoft and API-first integration** - Entra ID in five ways, Microsoft 365 through Graph, Intune, Teams, Azure DevOps, a REST API with OpenAPI, signed webhooks and the [MCP server](MCP-Server) with OAuth.
- **Ownership and cost** - self-hosted anywhere, no telemetry, no subprocessors, no licence cost.

## Phase 1 - quick wins (partial to full)

*22 Dec 2026: every phase 1 item not yet built, and three phase 2 items, now have a design page (PROPOSAL) - linked as **design** below. Each page ends with its open questions.*

Small or medium pieces of work, mostly built on things that already exist. Together they would move about 20 typical requirements from partial to full.

| # | Proposal | Builds on | Effort | What an RFI asks that it answers |
|---|---|---|---|---|
| 1 | ✅ **Migration fields on the API** - **built** (after 7.3.0): with the new key permission tickets.import, POST /tickets takes the original created and closed dates, and POST /tickets/{id}/attachments takes files. See [REST API - Tickets](REST-API-Tickets), section *Migrating tickets in* | [REST API - Tickets](REST-API-Tickets), uploads | S-M | Migrating open and historical tickets and requests with their dates and attachments |
| 2 | **AI triage suggestion** ([design](AI-Triage-Design)) - on a new ticket, the AI suggests category, type, priority and team, with its reasons; one click to accept. A Tickets setting decides between "suggest only" (default) and "apply automatically" | The shared AI engine | M | AI classification, categorisation, routing and priority recommendations |
| 3 | ✅ **Translate a ticket message** - **built** (after 7.2.0): a Translate button on each message, into the reader's language, under the untouched original, stored once per language. See [Tickets - Translate a message](Tickets#translate-a-message) | [War Room](War-Room) translation | S | Automatic translation of ticket content |
| 4 | ✅ **One AI activity log** - **built** (after 7.2.0): every AI call recorded - feature, provider, model, tokens, person, record - on System -> AI activity, with export, an optional SIEM file, and prompts kept only if chosen. See [AI activity](AI-Activity) | `aiProviderChat()` | S | Auditability of AI; retention of prompts and outputs |
| 5 | ✅ **AI transparency** - **built**: stage 1 (7.4.0) [System -> Trust Center](Trust-Center), facts about AI and security read live from the settings, printable as a PDF; stage 2 (after 7.5.0) the "AI" tag and opening line on web chat answers (on by default), an optional **How AI is used** portal page, the general statement ([AI transparency](AI-Transparency)) and the website privacy page | [Web chat](Web-Chat), [AI activity](AI-Activity) | M | AI regulatory approach |
| 6 | ✅ **SLA compliance reporting** - **built** (after 7.3.0): a Report Pack block (by priority, team or month) and a ticket dashboard widget, counted exactly as each ticket's own SLA. See [SLA Management - Reporting SLA compliance](SLA-Management#reporting-sla-compliance) | [Report Packs](Report-Packs), [SLA Management](SLA-Management) | S-M | Service level reporting |
| 7 | **Retention policies** ([design](Retention-Policies-Design)) - per record type (closed tickets, login log, email send log, system log), "keep for N years", with a preview of what would go and a log of what went | Existing log-tidy jobs | M | Data retention and standard log retention |
| 8 | **Requester privacy requests** ([design](Privacy-Requests-Design)) - export everything held about a person (subject access), and anonymise a requester across all their tickets | [Delete records](Delete-Records), [Analysts leaving](Analysts-Leaving) | M | GDPR support and deletion |
| 9 | **AI change review** ([design](AI-Change-Review-Design)) - "Ask AI to assess this change": risks and gaps from the plan, the CIs' impact and similar past changes, as advice for the CAB | Change Management, CMDB impact | S-M | Change risk intelligence |
| 10 | **Entra-issued tokens on the REST API and certificate credentials for Graph** ([design](Entra-Tokens-And-Graph-Certificates-Design)) - an Entra app (client credentials) can call the API without an API key; Graph connections can use a certificate instead of a secret | [REST API](REST-API), [Microsoft Entra ID](Microsoft-Entra-ID) | M | Authentication: OAuth 2.0, certificates, service principals |
| 11 | **Power BI template** ([design](Power-BI-Template-Design)) - a published template file and guide reading the REST API | REST API | S | Power BI integration |

## Phase 2 - larger pieces

| Proposal | Notes |
|---|---|
| **Major incident mode** | Already designed: [Major incidents - design](Major-Incidents-Design) |
| **CMDB discovery beyond Hyper-V** ([design](CMDB-Discovery-All-Hypervisors-Design)) | Bring vCenter, Proxmox and Cloud Director onto the CMDB discovery model ([Hyper-V discovery](Hyper-V-Discovery)); source-precedence rules for when two sources disagree |
| **Knowledge translation** | Language versions of an article, drafted by AI and approved by a person |
| **Continual improvement register** | Improvement ideas with owner, benefit, status and link to problems, changes or projects |
| **SAML 2.0 and SCIM** ([design](SAML-And-SCIM-Design)) | For identity providers and provisioning tools that need them (Entra ID already works through OIDC and Graph import) |
| **Teams approvals and a Teams virtual agent** | Approve or reject from the Teams card; the web chat agent inside Teams |
| **Installable app (PWA)** | Add to home screen, notifications on phones |
| **Accessibility review** ([design](Accessibility-Design)) | A WCAG 2.2 review, a high-contrast theme and a published conformance report |
| **Ad-hoc report builder** | Choose fields, filters and grouping without SQL |

## What this does not change

- **FreeITSM stays software, not a service.** Enterprises also ask for implementation partners, 24x7 support and SLAs; those come from the customer's own IT team or a partner of their choosing, which the MIT licence and the documentation allow.
- **Today's behaviour stays the default.** Anything that changes how an install behaves (for example automatic AI triage) is a setting, off or "suggest only" to start with.
- **No certifications** (ISO 27001, SOC 2): these apply to service organisations; a self-hosted install sits inside the customer's own certified environment.

## Questions

1. **Order of phase 1** - start with the AI items (2, 4, 5, 9), which carry the most weight in a typical RFI, or with the quick fixes (1, 3, 6, 11)?
2. ~~**The transparency statement (5)** - on the wiki only, or also on freeitsm.co.uk?~~ Answered 22 Dec 2026: the website privacy page, the wiki, and an in-app Trust Center (see Decisions).
3. **Anything to drop or add** before each item gets its own design page or issue?

## Decisions

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 21 Dec 2026 | Write an enterprise roadmap from an RFI exercise | keep private / **public wiki page** | public, in general terms | shows direction to the next enterprise and to contributors; no organisation named and no RFI text reused | me |
| 21 Dec 2026 | Order of phase 1 (question 1) | AI items first / quick fixes first / **3, 4 and 5 first** | 3, 4, 5 first, the activity log before Translate (which writes to it) | the three smallest; two of them are what AI governance reviewers look for | me |
| 21 Dec 2026 | Activity log: where it lives | log files / **database, plus an optional JSON-lines file for a SIEM** | database + optional file | readable on screen by auditors without shell access; the file serves SIEMs | me |
| 21 Dec 2026 | Activity log: prompts and responses | never / always / **a setting, off by default, readable only by named people** | setting | RFIs ask for retention to be stated and controlled; organisations differ on keeping them | me |
| 21 Dec 2026 | Automatic AI triage is a setting | always apply / **suggest by default, apply as a setting** | setting | teams differ on how far they trust AI with routing; a person stays in charge by default | me |
| 22 Dec 2026 | Where the AI transparency statement lives (question 2) | wiki only / website / **website privacy page + wiki + in-app Trust Center** | all three | the wiki and website describe FreeITSM in general; only the install can say how it is set up | me |
| 22 Dec 2026 | Who may open the Trust Center | administrators only / **a setting** | administrators only (default), administrators and named people, or every analyst; administrators always | the page lists security gaps; a DPO or auditor should not have to be an administrator | me |
| 22 Dec 2026 | Trust Center: facts or claims | "compliant" badges / **facts** | facts only, each linked to its setting | the organisation running FreeITSM holds the obligations and makes the judgement | me |
