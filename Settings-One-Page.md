# 🗂️ Settings on one page - Tabs or One page

*[GitHub #399](https://github.com/edmozley/freeitsm/issues/399), asked for by @pappas81 · 5.8.0 · Internals: [Settings on one page - Developer Guide](Settings-One-Page-Developer-Guide)*

Some modules have a lot of settings - Tickets has 26 tabs, Assets 19 - and finding one meant opening tab after tab. Every module's **Settings** page now has a switch at the top: **Tabs** or **One page**.

- **Tabs** - the page exactly as it has always been. This is where everyone starts.
- **One page** - every section at once, one under the other, with:
  - an **index** down the left - click a section to jump to it, and the index shows where you are as you scroll;
  - a **Search settings** box - type, and the sections that do not contain it are hidden (the index dims them). It searches the labels, the text and what is filled in.

Your choice is **your own** and applies to **every module's** settings - switch once and Tickets, Assets, Changes and the rest all open the way you prefer. Somebody else on the team still gets the view they chose.

## Good to know

- **Nothing about the settings changes.** One page shows the same sections, with the same buttons, as the tabs did; each saves exactly as before.
- **A link to one tab still works.** A link such as `tickets/settings/?tab=mailboxes` opens One page scrolled to Mailboxes.
- **A tab that moved to another page** (Assets' Intune, now under System → Integrations) is a link in the index, marked ↗.
- **On a phone** the page stays as tabs - the switch is not shown - so the phone layout is unchanged.
- **Pages with a single section** (Starters) have nothing to switch, so no switch. The Checklists and Learning settings pages are built differently and are not covered yet.

Related: [Preferences](Preferences-Developer-Guide)
