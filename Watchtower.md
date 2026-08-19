# Watchtower

**Folder**: `watchtower/`
**Colour**: Slate `#1e293b`

Unified attention dashboard — a single pane of glass showing actionable items across all modules. Designed for the *start-your-day* view: open Watchtower, scan the cards, click into whatever needs you.

<img width="600" height="350" alt="watchtower_1" src="https://github.com/user-attachments/assets/8931ecad-5ea0-4f8d-adf8-6c09e4c12313" />

## Attention Cards

Ten module-themed cards. Each opens with a figure per status — under **your own names, in your own colours** — followed by the things that actually need attention.

| Card | What it surfaces |
|------|------------------|
| **Morning Checks** | Whether today's round has been done, and a figure per status |
| **Tickets** | Open tickets by status with a true total, high priority, unassigned, paused too long |
| **Changes** | Open changes by status, awaiting approval, in progress now, scheduled in 7 days, and **past their scheduled window** |
| **Calendar** | Today's events, weekly event count |
| **Service Status** | Degraded services with their impact level, active incidents |
| **Contracts** | Expiring contracts (30/90 day), upcoming notice periods |
| **Knowledge** | Recently published articles, overdue reviews |
| **Assets** | Total count, assets not seen in 7+ days — and, when enabled in Asset Settings → Warranty alerts, a red card for assets whose warranty has expired or is expiring soon |
| **Tasks** | Open tasks by status with a total, overdue and due today |
| **Workflows** | Failed or aborted runs, and webhooks that have stopped delivering. Hidden entirely when Workflows is not in use |

Which cards appear, and what each figure counts, is set under **[Watchtower → Settings](Watchtower-Settings)**. Nothing needs configuring — the defaults count everything you have.

## Features

- **Colour-coded status dots** (green / amber / red) so the eye is drawn to the right cards
- **Counts every status you have** — rename one, add one, translate one, and the dashboard follows without being told. See [why that took some doing](Configurable-Lookups-Developer-Guide)
- **Says only what it knows** — Morning Checks reports that checks are *completed*, never that they *passed*, because nothing in FreeITSM records which of your statuses is a pass. Name them under [Settings](Watchtower-Settings) and it will say more
- **Auto-refresh every 5 minutes** without losing scroll position
- **Click-through** from any card straight into the relevant module pre-filtered to the items it surfaced
- **Single API call** — `api/watchtower/` returns the cross-module aggregation in one round trip so the dashboard loads fast

## Settings

**[Watchtower → Settings](Watchtower-Settings)** — which cards appear, which statuses and priorities each count includes, and the *paused too long* threshold.

## Browser Extension

A Chrome/Edge browser extension shows the same summary in a popup with a badge count for items needing attention. See [Browser Extension](Browser-Extension) for setup, or the [Developer Guide](Browser-Extension-Developer-Guide) for the endpoint it uses.
