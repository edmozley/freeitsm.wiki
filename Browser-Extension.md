# Browser Extension

*System help: System → Browser extension → Help.*

A Chrome/Edge browser extension that shows your [Watchtower](Watchtower) dashboard summary in a popup with a badge count for items needing attention.

The extension is checked into the main repo under `browser-extension/` and is built as a **Manifest V3** extension.

## Setup *(FreeITSM 6.1 and extension 1.2.0 on)*

Each person connects the extension to **their own** account - there is no key to hand round.

1. **An administrator decides who may connect** - **System → Browser extension**:
   - **Only the people ticked below** *(the default)* - tick each person who uses the extension;
   - **Anyone with Watchtower access**;
   - **Nobody** - the extension is off for the install.
2. **Install the extension** from the [Chrome Web Store](https://chromewebstore.google.com/detail/okhdbabgfimeikcmfcnkhdoncifpinjl) (Edge can install Chrome Web Store extensions too), or load the `browser-extension/` folder unpacked (`chrome://extensions` → Developer mode → Load unpacked).
3. **Connect.** Click the extension icon, then **Settings**. Type your FreeITSM address and click **Connect**. A FreeITSM tab opens: sign in if asked, read what the extension will be able to do, and click **Allow**. The tab hands the connection back and the summary appears.
4. **Show** - choose **Mine**, **My teams** or **Everything I can see** (the same choice as on the Watchtower page). New set-ups start on Mine.

The extension reads only what you see on the Watchtower page - your companies, your departments - and cannot change anything. It stops at its next refresh if you are deactivated, lose Watchtower, are no longer allowed, or the connection is removed.

**Connect does not work in this browser?** In FreeITSM go to **Preferences → Browser extension**, click **Key**, and paste the key into the extension's *Or paste a key* box, then **Save**. The key is shown once.

### Your connections

**Preferences → Browser extension** lists every browser connected to your account, when it was connected and last used, with **Remove**. Administrators see everyone's on **System → Browser extension** and can remove any.

### Moving from the old shared keys

Before 6.1 the extension used a key from **Software → Settings → API Keys** - the kind the inventory agents use - and often one key was shared by a team. After upgrading:

- **A Software key an inventory agent has used** no longer opens the extension. FreeITSM notices the first time an agent reports with it.
- **Any other Software key** keeps working with the extension for **30 days**. The popup shows a yellow line with the date it stops, and System → Browser extension shows how many are still in use.
- **Inventory is not affected** - the agents keep their keys.

So: tick the people who use the extension (or choose *Anyone with Watchtower access*), then ask them to click **Connect**.

## Features

- **Every Watchtower card** *(FreeITSM 6.1, extension 1.2.0)* - the same cards as the Watchtower page, in its order and your language: Morning Checks, Tickets, Changes, Calendar, Service Status, Contracts, Software, Domains, Knowledge, Assets, Tasks, Projects, Workflows - only those for modules you can open. FreeITSM describes the cards, so a card added in a later release appears without updating the extension.
- **Everything is clickable** - a card's title opens its module, a number opens that list already filtered (a ticket status, contracts expiring in 30 days, red projects), a line opens what it is about (an off-track project, failed workflow runs).
- **The icon bar** at the bottom: **Open Watchtower**, **Talk** (when [Talk](Talk) is on for you - it opens FreeITSM's Talk page in a small window beside your browser, signed in as usual, so a conversation or hands-free carries on after the popup closes), **Settings**, **Help** (this page) and **About** - the extension and FreeITSM versions, the server, who you are connected as, how, and what it shows. Useful when something looks wrong.
- **Your notification bell** - a bell in the popup's header with your unread count; click it for the same list as FreeITSM's bell, each item opening what it is about. Mark them read from the bell in FreeITSM. Shown only when you connected with **Connect** (a shared key would show its maker's bell).
- **Choose your cards** - Settings lists the cards your FreeITSM offers; untick any you do not want.
- **On an older FreeITSM** (before 6.1) the extension shows its own nine cards, as before.

- **Badge count** — number of items needing attention (high priority tickets, unassigned tickets, changes awaiting approval, active incidents, expiring contracts, overdue reviews, overdue tasks, and morning checks that need attention) displayed on the extension icon
- **Popup dashboard** — a compact summary matching the full Watchtower view
- **Follows your own statuses** — the badge and popup count whatever statuses you have, under your own names, exactly as the dashboard does
- **Configurable polling** — refresh every 1 to 30 minutes
- **Rate-limited API** — 60 requests per minute per connection (configurable in System Settings)
- **Works in Chrome and Edge** (Manifest V3)

> **Update to at least #1122.** Before that release the badge counted a morning-check status named *Fail*, which FreeITSM has never had — so a morning where every check failed added nothing to the badge and never turned it red. The popup's ticket figure also missed any ticket whose status was not one of the three it named. Both now read the same figures as the dashboard.

## Files

```
browser-extension/
├── manifest.json
├── background.js     # Service worker — polling + badge updates
├── popup.html / .js / .css   # Extension popup UI
├── options.html / .js        # Settings page - Connect, Show (Mine / My teams / Everything), or paste a key
├── connected.html / .js      # The end of Connect: receives your own key from FreeITSM
└── icons/            # Extension icons (16, 32, 48, 128px)
```

## API

The extension uses `api/watchtower/get_dashboard_ext.php` with the person's own key in the `Authorization` header. The single Watchtower aggregation endpoint returns counts and flags across all modules in one round trip, for that person - their companies and departments, and Mine / My teams / Everything as they chose.

## Related pages

- **[Browser extension - design](Browser-Extension-Design)** - personal keys, Connect, and the decisions behind them
- **[Browser extension — Developer Guide](Browser-Extension-Developer-Guide)** — the endpoint, the payload keys, and the trap of being the second consumer of shared data
- **[Watchtower](Watchtower)** — the dashboard this mirrors
- **[Watchtower settings](Watchtower-Settings)** — the settings that shape what both of them count
