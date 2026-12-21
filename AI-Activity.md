# AI activity

**System -> AI activity** records every call FreeITSM makes to an AI provider, whichever feature made it - so an administrator, an auditor or a data protection officer can see what was sent where, for whom, and what it cost. Added after 7.2.0 ([Enterprise readiness roadmap](Enterprise-Readiness-Roadmap), item 4).

![The AI activity log](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/ai-activity-log.png)

## What is recorded

One row per call, from every feature that uses AI: ticket summaries and briefings, reply clean-up, merge summaries, the Knowledge Assistant, search by meaning, the Projects, CMDB and purchase-order assistants, forms and workflow AI, problem analysis, Talk (typed and live voice), Warbot, the help assistant, Report Pack AI and the RFP Builder.

| Column | What it shows |
|---|---|
| When | The time of the call, in your own time zone |
| Feature | The feature that made it, and its kind: a request, a request with tools, a streamed request, embeddings, or a live voice session |
| For | The analyst, portal user or API key it was for - or *Background job* when nobody was signed in |
| Provider and model | Where it went: Anthropic, OpenAI, OpenRouter, Azure OpenAI or your own model server, and the model |
| Tokens in / out | What the provider charges for (embeddings show how many texts instead) |
| Time | How long it took |
| Outcome | Worked or Failed - with the reason when it failed |
| Record and page | The ticket or problem it was about, where the feature says so, and the page it came from |

**The prompt and the answer are not recorded** unless you switch on *Keep prompts and responses*.

Filter by feature, person, outcome, kind and dates; the totals (calls, failed, tokens sent and received) follow the filters. **Export** downloads the filtered rows as CSV.

## Settings

![AI activity settings](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/ai-activity-settings.png)

| Setting | Default | What it does |
|---|---|---|
| Keep the log for | 365 days | 30 days to 5 years, or for ever. Older rows are removed by the daily tidy-up. |
| Keep prompts and responses | **Off** | Or 7, 30, 90 or 365 days. Keeps what was sent to the AI and what came back. Switching it back off removes everything kept at the next tidy-up. |
| Who may read them | Nobody | Only the people ticked can open a stored prompt. **Being an administrator is not enough**, and every opening is written to the system log. |
| Also write each call to a log file for a SIEM | Off | One JSON line per call - never the prompt or the answer - in a new file each day in the install's protected `logs/ai-activity/` folder (or `FREEITSM_LOG_DIR`), for Microsoft Sentinel, Splunk, Wazuh or any agent that follows a file. |

Every change to these settings is written to the system log with who made it.

> **Personal data.** A ticket summary sends the ticket's text; a reply clean-up sends the analyst's draft and the customer's message. Keep prompts only as long as you need them and name as few readers as you can. Confidential tickets are never sent to AI at all unless Tickets -> Settings allows it.

## How long it is kept

The **AI activity log tidy-up** runs once a day by itself (Reporting -> Logs -> Background jobs). It removes rows older than *Keep the log for*, stored text older than its own days, and log files older than the log.

## Why it works this way

- **Metadata always, text only by choice** - see [AI governance in the design](Enterprise-Readiness-Roadmap#decisions). Some organisations want prompts kept so they can investigate what an AI said; others, under GDPR, want nothing kept. The default keeps nothing; the setting serves both.
- **A named list rather than a role** - administrators automatically hold every permission, so a role could not keep stored prompts away from them. A list ticked on this page can.

See also: [How AI fits together](How-AI-Fits-Together) · [AI providers](AI-Providers) · [AI tools](AI-Tools-Settings) · Developer guide: [AI activity log](AI-Activity-Developer-Guide)
