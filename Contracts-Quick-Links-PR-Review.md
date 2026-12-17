# Contracts: the Quick links that repeated the header - PR review (#575)

**Pull request:** [#575](https://github.com/edmozley/freeitsm/pull/575) by @Dr4inder

---

## What it set out to do

Contracts was the only module with a **Quick links** section in its sidebar, and on the dashboard, a contract's page and the contract form it listed exactly the destinations the header already offers (Suppliers, Contacts, RFP Builder, Settings, back to Contracts). On phones they were already hidden for that reason. The PR takes them off the pages themselves, on every screen.

## The verdict: Merge

Small, safe and right. It kept the one link that isn't a duplicate: the RFP Builder's **Help & user guide** opens `rfp-builder/help.php`, the RFP Builder's own guide, while the header's Help opens `contracts/help.php` - a different document.

| | |
| --- | --- |
| ![Dashboard sidebar, before and after](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/pr575-dashboard-sidebar.png) | ![RFP Builder sidebar, before and after](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/pr575-rfp-sidebar.png) |
| The dashboard: before (left), after (right) | The RFP Builder: only the guide link stays |

## What was good - copy these

- **It checked the hrefs**, not the labels, to decide what's a duplicate - which is how the RFP guide link survived.
- **The phone rules went with the markup**, so `mobile.css` doesn't carry rules for elements that no longer exist, and the comment says what's left and why.
- **It said what it didn't do:** the unused string `contracts.rfp.list.back_to_contracts` is left in the language files; `mobile.css?v=` not bumped (a cached copy only has rules for elements that are gone); a contract's own page not looked at on screen (same markup change as the form).

## How it was tested

Before and after on the test install - the dashboard, the contract form and the RFP Builder (above); the guards; GitHub Actions green.

## Files

| File | What |
|---|---|
| `contracts/index.php`, `view.php`, `edit.php` | 🟡 the Quick links section removed |
| `contracts/rfp-builder/index.php` | 🟡 *Back to contracts* removed, the guide link kept |
| `assets/css/mobile.css` | 🟡 the rules that hid the duplicates on phones removed |

Related: [Contracts](Contracts) · [Mobile: Contracts](Mobile-Friendly-Contracts) · [Pull requests](Pull-Requests)
