# FreeITSM Wiki

**FreeITSM** is an open-source, comprehensive web-based IT Service Management (ITSM) platform with 28 integrated modules covering everything a small-to-mid IT team needs to run a service desk. **Now multi-lingual** — native i18n with 21 starter locales spanning Europe (English, French, German, Spanish, Brazilian Portuguese, Dutch, Italian, Polish, Russian, Ukrainian), South Africa (Afrikaans), South Asia (Hindi, Bengali, Tamil, Telugu, Marathi, Kannada, Malayalam, Gujarati, Punjabi), and Indonesia. See [Architecture → i18n](Architecture#i18n).

🌐 Website: [freeitsm.co.uk](https://freeitsm.co.uk)
📦 Repository: [github.com/edmozley/freeitsm](https://github.com/edmozley/freeitsm)
📜 Licence: MIT

---

## Quick Links

- 🚀 **[Installation](Installation)** — Docker or manual setup, prerequisites, configuration files
- ⏰ **[Scheduled tasks (cron jobs)](Scheduled-Tasks)** — the four timed jobs FreeITSM needs; **nothing time-based works until these are set up, and they fail silently**
- 🏗️ **[Architecture](Architecture)** — Technology stack, directory layout, shared components, **i18n layer**
- 🔐 **[Security](Security)** — Encryption, MFA, password policies, brute-force protection
- 🧩 **[Browser Extension](Browser-Extension)** — Chrome/Edge Watchtower extension
- 🔌 **[REST API](REST-API)** — public key-authenticated API: [how it works](REST-API) + per-module guides ([Tickets](REST-API-Tickets), [Assets](REST-API-Assets), [Problems](REST-API-Problems), [Changes](REST-API-Changes), [Knowledge](REST-API-Knowledge), [Tasks](REST-API-Tasks), [CMDB](REST-API-CMDB), [Contracts](REST-API-Contracts), [Calendar](REST-API-Calendar), [Software](REST-API-Software), [Domains](REST-API-Domains), [Service Status](REST-API-Service-Status)); keys with granular permissions under System → API
- 🧩 **[API Reference](API-Reference)** — internal session-based AJAX endpoint summary
- 🌐 **i18n** — 26 languages (English and 25 translations); locale per analyst via System → Preferences; see [Architecture → i18n](Architecture#i18n)

## Modules

| Module | Purpose |
|--------|---------|
| [Watchtower](Watchtower) | Unified attention dashboard across all modules |
| [Tickets](Tickets) | Outlook-style ticket inbox with email integration |
| [Tasks](Tasks) | Kanban-style internal task management |
| [Projects](Projects) | Plan and run IT projects on top of ordinary tasks - phases, stages or sprints, health worked out from the plan, linked to equipment, changes, tickets, contracts, the CMDB and knowledge |
| [Assets](Assets) | IT asset register with vCenter and Intune sync, plus [who holds what and handover documents](Asset-Handover) |
| [Knowledge](Knowledge) | Rich-text articles with AI chat and vector search |
| [Change Management](Change-Management) | ITIL changes with CAB workflow and risk matrix |
| [Problem Management](Problem-Management) | Root causes behind recurring incidents, known errors, AI-assisted RCA |
| [Calendar](Calendar) | Event calendar with categories and scheduling |
| [Morning Checks](Morning-Checks) | Daily RAG health checks with trend charts, optional [groups and routing](Morning-Check-Groups-and-Routing) |
| [Reporting](Reporting) | Report packs (multi-page PDF reports), system logs, audit trails, and Intune analytics |
| [Software](Software) | Software inventory, dashboards, and licence management |
| [Forms](Forms) | Dynamic form builder with AI assist, plus [what happens when a form is used](Form-Submission-Actions-Developer-Guide) — raise a ticket, send an email, call a webhook |
| [Contracts](Contracts) | Supplier and contract lifecycle + RFP Builder |
| [People](People) | One page per person and per company, with everything FreeITSM knows about them from every module |
| [Starters & leavers](Starters-and-Leavers) | Everything that has to happen when someone joins, moves or leaves - on the right days, by the right teams - from one case |
| [Checklists & SOPs](Checklists-and-SOPs) | Write a procedure once, attach it to any ticket or task, and see which steps are done |
| [War Room](War-Room) | Chat on your own server, for when Teams, Slack or the internet are unavailable |
| [Domains](Domains) | Domain register with registry lookups, a security grade, change detection, look-alike and certificate watches, and renewal alerts |
| [Files](Files) | Secure file and folder sharing on a Windows-like desktop - private until shared, uploads of any size with versions, a viewer with view-only and watermarks, and every action audited |
| [Service Status](Service-Status) | Service health dashboard with incident tracking |
| [Self-Service Portal](Self-Service-Portal) | End-user portal for ticket submission — can be set as the [landing page](Landing-Page) |
| [LMS](LMS) | Author courses (with AI) or upload SCORM; assign, take and track them |
| [Process Mapper](Process-Mapper) | Flowchart builder with swimlanes, groups, and Mermaid export |
| [CMDB](CMDB) | Configuration Management Database with relationships and AI |
| [Network Mapper](Network-Mapper) | Visual architecture diagrams bound to the CMDB |
| [Workflows](Workflows) | Cross-module automation engine — visual canvas, conditions, action handlers that can [use what an earlier one produced](Workflows#chaining--what-an-earlier-action-produced), AI co-author |
| [Notifications](Notifications) | The bell on every screen — replies, assignments and SLA warnings on your tickets, built to stay switched on |
| [System](System) | Encryption, module access, demo data |

## Screenshots

A full screenshot tour is available on the project website: [freeitsm.co.uk/screenshots.html](https://freeitsm.co.uk/screenshots.html)

## Project Status

FreeITSM is actively developed by a single maintainer ([@edmozley](https://github.com/edmozley)). New features and fixes ship continuously — see the [CHANGELOG](https://github.com/edmozley/freeitsm/blob/main/CHANGELOG.local.md) on the main repository for the full history, and the [Updates page](https://freeitsm.co.uk/updates.php) on the website for published releases.

## Contributing & Support

- ⭐ **Star the repo** if you find it useful — it genuinely helps with discoverability
- 🐛 **Bug reports & feature requests** via [GitHub Issues](https://github.com/edmozley/freeitsm/issues)
- 💬 **Discussion** — mention it on Reddit, Hacker News, Spiceworks, LinkedIn wherever IT pros hang out
