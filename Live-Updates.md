# Live updates

**Your screen keeps up with everybody else's, without pressing refresh.** When a colleague changes a ticket or a task, your list, the record you have open and the bell catch up within about 15 seconds.

*Asked for in [#267](https://github.com/edmozley/freeitsm/issues/267), 5.0.0.*

---

## What keeps up

| On screen | Catches up when somebody... |
|---|---|
| **Ticket list** and folder counts | changes a ticket's status, priority, owner, team or anything else; raises a ticket; replies; adds a note; bins a ticket |
| **The open ticket** (reading pane or workspace) | changes it, replies to it or adds a note - a WhatsApp, Teams or other chat message appears in the conversation the same way |
| **Tasks board** | adds, moves, renames, finishes or deletes a task |
| **The open task** | changes it, comments on it, or adds a subtask |
| **The bell** | does something you are told about - within one check, not the next minute |

Your own changes in another tab show straight away: a save in one tab tells your other tabs.

---

## It never throws away what you are doing

A refresh waits while you are in the middle of something:

- writing a **reply** or a **note**, or typing in a chat reply box;
- typing in a **field**, or a save still on its way;
- an open **menu**, or a card you are **dragging** on the board;
- filling in a **form** on a task.

New messages and replies still appear in the conversation while you write, because they never touch what you are typing. Everything else waits behind a small prompt: **Updated by someone else just now · Refresh**. The list waits for a menu to close, then catches up. Your selection and where you have scrolled to are kept.

---

## How often

**Preferences → Live updates**: every **15 seconds** (the default), **30 seconds**, **every minute**, or **off**. It applies from the next page you open.

It checks while the tab is in front of you. A tab in the background checks in only once every 10 minutes - enough to keep your session alive, so a tab left open behind others is still signed in when you come back - and catches up the moment you return to it or to the window.

**Signed out anyway?** If the session has ended regardless - the browser restored the tab after a restart, or the server restarted - the page shows *"You have been signed out, so this page has stopped updating"* at the bottom with **Sign in**, which brings you back to the same page. Before 5.15.1 the page went quiet instead: it looked live but nothing arrived (GH #501). With **System → Security → Keep analysts signed in** switched on, the session is restored on that same check and the notice never shows.

With live updates off, the ticket list still refreshes when new mail arrives (once a minute), and a chat ticket's conversation still refreshes every 15 seconds - as before 5.0.0.

---

## Is it heavy on the server?

No. One request per open page per check, whatever the page shows, and each value it reads is one indexed query that stops at the newest row. A page in a background tab sends one request every 10 minutes. Two indexes were added for it (`tickets.updated_datetime`, `tasks.updated_datetime`); **System → Database Verify** adds them.

---

## For developers

How it works under the hood - the heartbeat, the signatures, the busy rules, "mine", the cost, the traps and how to add it to another screen: **[Live updates - Developer Guide](Live-Updates-Developer-Guide)** (two pages: the design and the server, then the browser side).

---

## Related

- [Live updates - Developer Guide](Live-Updates-Developer-Guide) · [Tickets](Tickets) · [Tasks](Tasks) · [Response to #262](Response-To-Issue-262)
