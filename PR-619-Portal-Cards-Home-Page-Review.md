# PR #619 - The Cards home page for the self-service portal - review

[PR #619](https://github.com/edmozley/freeitsm/pull/619) by @azmix2000, merged 25 Dec 2026, for [GH #604](https://github.com/edmozley/freeitsm/issues/604). It is the first step towards the [portal designer](Portal-Designer-Design): the Cards layout becomes its first template.

## What the PR set out to do

An opt-in, refreshed home page for the portal, with Classic (today's page) staying the default:

- **System -> Self-service portal -> Appearance -> Home page layout**: *Classic (as today)* or *Cards*.
- On Cards, **Request a service** and **Get IT help** as large buttons beside the welcome, with your own labels and a choice of which one is highlighted.
- **Recent tickets** and **Your requests** in the main column, six of each with **Show more**.
- A **Ticket overview** beside them - a ring showing how many of your tickets are resolved, and the count per open status - then **System status** and **Popular articles**.
- It stacks into one column on a phone, and follows the portal's own colours.

![The settings](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/pr619-settings.png)

## The verdict: merge + fix

The design is exactly what [the issue](https://github.com/edmozley/freeitsm/issues/604) agreed, built where I asked for it, with Classic untouched as the default. The fixes on top were about keeping that promise and the house rules, not about the idea.

## What was good - copy this

- **Opt-in, with today's behaviour as the default.** `selfServicePortalSettings()` defaults `self_service_home_layout` to `classic` and turns any value it does not know back into `classic`, so a bad row can never break the page.
- **Every saved value is checked against a fixed list or a pattern** before it is stored, in the one settings endpoint the screen already used:

```php
if (array_key_exists('home_layout', $in)) {
    $v = trim((string)$in['home_layout']);
    if (!in_array($v, SELF_SERVICE_HOME_LAYOUTS, true)) {
        echo json_encode(['success' => false, 'error' => 'Unknown home page layout']);
        exit;
    }
    $clean['self_service_home_layout'] = $v;
}
```

- **The labels are typed, but an empty one falls back to the translated default**, so a German portal still says the German words unless an administrator chose otherwise. The placeholder in the box shows that default.
- **Everything shown is escaped**: `htmlspecialchars()` in PHP and `escapeHtml()` in the script, including the administrator's own labels.
- **The existing visibility rules were kept.** The **Request a service** button still hides when Forms is switched off (`portalModuleOn('forms')`), and the highlighted button falls back to **Get IT help** when it does.
- **Scoped by one body class.** Every Cards rule starts `body.ss-dashboard-cards`, set only on the dashboard and only when Cards is chosen, so no other portal page can change.
- **New strings were added as new keys**, leaving the Classic ones alone, as asked.
- **Before and after screenshots** in the PR, and the phone and dark mode tried.

## What had to be fixed

### 1. Classic changed after all

Three things in the PR reached the Classic page too:

| What | Why it reached Classic | The fix |
|---|---|---|
| Recent tickets went from 10 to 6 | the API's `LIMIT 10` became `LIMIT 6`, and both layouts read it | the API keeps `LIMIT 10`; Cards takes the first six in the browser |
| Fixed column widths on the ticket table | the `<colgroup>` was drawn for both | drawn only on Cards |
| The Request tile's icon became a clipboard | one icon for both | Classic keeps its cart |

The proof is a screenshot of Classic compared pixel by pixel with 7.8.0's: **0 pixels differ**.

```js
// TRAP: Cards (#619) shows six with fixed column widths; Classic keeps all ten
// and its own widths. Never shorten the API's list for Cards' sake - that
// would change Classic, which an install that never chose Cards must not see.
const cardsLayout = document.body.classList.contains('ss-dashboard-cards');
if (cardsLayout) tickets = tickets.slice(0, 6);
```

![Classic, unchanged](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/pr619-classic-unchanged.png)

### 2. The same blocks twice, so the same ids twice

To give the two layouts a different order, the PR wrote the Recent tickets, Your requests, System status and Popular articles markup **twice**, once per layout, inside `if / else`. Only one branch is ever drawn, but `tests/duplicate-element-ids.php` (in CI) reads the file and failed it on seven ids - and the two copies had already drifted: the Classic copy had lost the comments explaining why the incident and planned-maintenance boxes are there, and why the articles link into the Help Centre rather than showing the article.

Each block is now written **once**, as a small PHP function, and each layout calls the ones it wants in its own order:

```php
<?php if ($ssCardsLayout): ?>
<div class="ss-dashboard-content">
    <div class="dashboard-main-column">
        <?php $ssBlockRecentTickets(true); $ssBlockRequests(true); ?>
    </div>
    <div class="dashboard-sidebar">
        <?php $ssBlockOverview(); $ssBlockStatus('dashboard-system-status'); $ssBlockArticles('dashboard-popular'); ?>
    </div>
</div>
<?php else: ?>
<?php $ssBlockRequests(false); ?>
<div class="portal-grid">
    <?php $ssBlockRecentTickets(false); $ssBlockStatus(''); ?>
</div>
<?php $ssBlockArticles(''); ?>
<?php endif; ?>
```

These functions are, in all but name, the first widgets of the [portal designer](Portal-Designer-Design).

### 3. Full width

The Cards page was capped at 1500 pixels and centred, so a wide screen showed empty margins either side. The [UI style guide](UI-Style-Guide#3-full-width) says pages use the whole width of the screen; the cap is gone, measured in the browser at 1874 of 1882 pixels. Whether to have margins at all becomes a choice in the portal designer (a maximum page width, full width by default).

![Cards, full width](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/pr619-cards-full-width.png)

### 4. Theme tokens

`tests/css-colour-guard.php` and `tests/corner-spacing-guard.php` (both in CI) failed: the stylesheet gained 11 colours and 7 spacing values that were not theme tokens, and the settings page 2. The nine shadows became `var(--shadow-2)` (and `var(--shadow)` on hover), which also deepen properly in dark mode; the ring takes the portal's accent instead of a fixed teal; the spacing moved to the nearest `--space-*` step.

### 5. White text on a light button in dark mode

In dark mode the portal's accent is a light green, and the filled **Request a service** button kept white text on it - hard to read. This is a trap the stylesheet already documents: inside the portal the text colour on an accent is `--on-accent`, which turns dark in dark mode; `--ss-on-accent` stays white for the header bar. The button now uses `--on-accent`.

![The buttons in dark mode, after](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/pr619-dark-button-after.png)

### 6. Two small ones

- **Show more** on Your requests added another click handler each time the list was drawn again (it is, after a request is cancelled); it now sets one.
- The help button's default label was *Submit ticket*; the issue agreed *Get IT help*, which is also what its key is called (`cards_get_it_help`).

## How it was tested

On the test install, never a real one:

- **`tests/portal-home-layout.php`** - 17 checks: the default and an unknown stored value are Classic; the settings endpoint, over HTTP as an administrator, refuses an unknown layout, a label over 60 characters and an unknown highlighted button and stores good ones; the dashboard API returns all seven of a ZZ requester's tickets (not six) and how many are resolved; each layout draws its blocks with every id once. **Control:** with the PR's own `get_dashboard.php` the ten-tickets check fails (6 come back).
- The portal suites with the test install switched to Cards: `service-status-portal`, `portal-language`, `portal-starters`, `portal-org-chart`, `catalogue-card`, `login-return-target`, `module-access-coverage`, `security-report-2026-10-part2`, `portal-registration` - all passed.
- Every guard, including the three that had failed.
- The screen: Classic compared with 7.8.0 pixel by pixel; Cards at 1900 pixels, in dark mode and at 390 pixels in a phone-sized frame (no sideways scrolling).

![Cards in dark mode](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/pr619-cards-dark.png)

![Cards on a phone](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/pr619-cards-phone.png)

## Files

| File | What changed |
|---|---|
| 🟡 `self-service/index.php` | the Cards layout and buttons; each block written once as a function (my fix); the ticket overview |
| 🟡 `assets/css/self-service.css` | the Cards styles, scoped to `body.ss-dashboard-cards`; tokens, full width, dark ink (my fixes) |
| 🟡 `api/self-service/get_dashboard.php` | `ticket_summary.resolved`; `LIMIT 10` kept (my fix) |
| 🟡 `includes/self_service_settings.php` | the four settings and their defaults |
| 🟡 `api/system/self_service_portal.php` | checks and stores them |
| 🟡 `system/self-service/index.php` | the Home page layout box and the Cards button settings |
| 🟡 `self-service/includes/header.php` | the body class; the stylesheet version |
| 🟢 `lang/en/self-service.php`, `lang/en/system.php` | 16 new strings, translated into all 22 languages |
| 🟢 `tests/portal-home-layout.php` | new, 17 checks |
| 🟢 `includes/feature_bingo/cards/self-service.php` | the card *Portal home page in Cards* |

## What this means for users

Nothing changes until an administrator picks **Cards** in **System -> Self-service portal -> Appearance**. Then the portal's home page puts the two things people come to do at the top, and everything else a glance away. See [Branding the portal](Branding-the-Self-Service-Portal#home-page-layout).

## Related

- [Portal designer - design](Portal-Designer-Design) - where this goes next
- [Branding the portal](Branding-the-Self-Service-Portal) · [Developer guide](Branding-the-Self-Service-Portal-Developer-Guide#home-page-layout)
- [Pull requests](Pull-Requests)
