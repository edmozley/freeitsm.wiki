# Watchtower

**Folder**: `watchtower/`
**Colour**: Slate `#1e293b`

Unified attention dashboard — a single pane of glass showing actionable items across all modules. Designed for the *start-your-day* view: open Watchtower, scan the cards, click into whatever needs you.

<img width="600" height="350" alt="watchtower_1" src="https://github.com/user-attachments/assets/8931ecad-5ea0-4f8d-adf8-6c09e4c12313" />

## Attention Cards

Eight module-themed cards, each showing **only items that need attention** (not totals):

| Card | What it surfaces |
|------|------------------|
| **Morning Checks** | Today's completion status, failed and warning checks |
| **Tickets** | Open count, urgent/high priority, unassigned tickets |
| **Changes** | Upcoming changes, pending approvals, in-progress changes |
| **Calendar** | Today's events, weekly event count |
| **Service Status** | Active incidents, degraded services |
| **Contracts** | Expiring contracts (30/90 day), upcoming notice periods |
| **Knowledge** | Recently published articles, overdue reviews |
| **Assets** | Total count, assets not seen in 7+ days — and, when enabled in Asset Settings → Warranty alerts, a red card for assets whose warranty has expired or is expiring soon |

## Features

- **Colour-coded status dots** (green / amber / red) so the eye is drawn to the right cards
- **Auto-refresh every 5 minutes** without losing scroll position
- **Click-through** from any card straight into the relevant module pre-filtered to the items it surfaced
- **Single API call** — `api/watchtower/` returns the cross-module aggregation in one round trip so the dashboard loads fast

## Browser Extension

A Chrome/Edge browser extension shows the same summary in a popup with a badge count for items needing attention. See [Browser Extension](Browser-Extension) for setup.
