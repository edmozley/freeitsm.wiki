# Merging tickets

Two people report the same broken printer. A monitoring system opens forty tickets for one outage. A customer emails twice because they forgot they already had.

Merging folds those conversations into one place to answer from — **without breaking the ticket references your requesters are already holding**.

---

## Doing a merge

1. In the inbox, **select the tickets** that are the same thing — Ctrl+click or Shift+click, exactly as on the [Selecting several tickets](Bulk-Actions) page.
2. **Right-click** any of them and choose **Merge N tickets…**
3. Pick which ticket the others should be merged into, check what the dialog says will happen, and click **Merge**.

The dialog spells out, in plain words, what your install is configured to do — because "merge" means slightly different things depending on the settings below, and you shouldn't have to remember which.

> Merge is only offered when **two or more** tickets are selected.

## What happens to the reference

This is the part worth understanding, because it's what stops merging causing problems weeks later.

**A merged-away ticket is never deleted.** It keeps its own reference forever, stays searchable, and shows a banner at the top saying where its conversation went, with a button to jump there. So when someone asks *"whatever happened to ABC-452-98881?"*, the answer is always findable.

More importantly: **a customer replying to an old email about that ticket still reaches you.** Every notification FreeITSM sends carries the ticket reference in its subject line, and those emails sit in people's inboxes for years. FreeITSM follows the merge and lands their reply on the live ticket — not on a closed one nobody is watching.

## The AI briefing

If you have an AI provider configured (Tickets → Settings → Reply cleanup), FreeITSM reads the combined conversation after the merge and writes a short briefing in two parts:

- **What has been asked** — who reported what, with people grouped together when they reported the same thing
- **What has been done** — what the desk has already tried, asked for, or promised, and anything still outstanding

It appears as you watch, rather than making you wait on a spinner. You can **edit it** before saving — it's the model's reading of the conversation, not gospel — and it saves as an **internal note**, so the requester never sees it. Choose **No note** if you'd rather not keep it.

Merging works perfectly well with no AI configured; you simply don't get the briefing.

> The note is labelled as AI-written, both on screen and in the saved text, so nobody reading the ticket in six months mistakes it for a colleague's conclusion.

---

## Undoing a merge

Merged the wrong pair? A merged-away ticket's banner offers **Undo merge**.

Everything that ticket brought with it goes back — messages, notes, logged time, task and CMDB links — and it **reopens exactly as it was**, including its original status and closed date. A ticket that had already been resolved when somebody merged it does not come back mistakenly "Open". If the merge produced HTML snapshots they are removed, files and all, and if it created a brand-new ticket that ticket goes to the trash once the last ticket has been taken back out of it.

> ⚠️ **It does not rewind the other ticket.** Replies written on the surviving ticket *since* the merge stay there — they were written to that conversation, and moving them somewhere else would not be a reversal. The confirmation says so before you commit.

That is the one real difference from undoing a split. A split creates a brand-new ticket, so any activity on it is a sign somebody has started working the thing you are about to delete — and the undo refuses. A merge survivor is the **live** ticket that people are supposed to keep replying on, so refusing on that basis would make undo useless within the hour.

**A watcher, CMDB object, asset, problem, change or form that was on both tickets goes back too** — the merge kept one copy on the survivor, and undo gives the returning ticket its own again (merges made from 5.1.0 on; earlier ones did not record it). [Why](Small-Fixes-5-1-0#7-undo-merge-lost-a-watcher-that-was-on-both-tickets).

**Merges made before FreeITSM started recording which messages moved cannot be undone automatically.** On those the button is simply not shown, rather than offered and then refused.

## Settings: Tickets → Settings → Merge behaviour

These apply to **everyone**, not per analyst. A merge changes what the customer sees, so two people answering the same mailbox mustn't be able to disagree about it.

### What the reference becomes

| Option | What happens |
|---|---|
| **One of the existing tickets** *(default)* | The ticket you pick keeps its reference and stays open. The others close and point at it. Nothing a requester has been told becomes a dead reference, and the surviving ticket keeps its original age and SLA clock. |
| **A brand-new ticket** | Every selected ticket closes and a new reference is created holding all of them. A clean slate — but every reference your requesters already hold becomes a redirect, and the new ticket's clock starts today. |

In "brand-new" mode the ticket you pick in the dialog still matters: the new ticket takes its department, priority, type and owner from it.

### What happens to the original conversations

| Option | What happens |
|---|---|
| **Moved into the merged ticket** *(default)* | Every message becomes part of the merged ticket's conversation, labelled with where it came from. Readable inline, quotable in a reply, and **found by search**. |
| **Moved in, and also attached as HTML files** | As above, plus a self-contained HTML copy of each original ticket attached to the merged one — useful when you need to hand a complete record to someone outside FreeITSM. |
| **Attached as HTML files only** | The messages stay on their original tickets; the merged ticket gets only the attached copies. Tidiest merged ticket — but **search will no longer find the merged conversations**, because search reads messages, not attachments. |

> ⚠️ That search trade-off is the one to think about. "Which ticket mentioned the Sage licence?" quietly stops working for anything merged under the HTML-only option.

### Are those HTML attachments safe to open?

Yes, and deliberately so — they contain messages written by whoever emailed your service desk, so they're treated as untrusted:

- They are **downloaded, never displayed inside FreeITSM**, so nothing in them can act as you.
- Scripts, tracking images, embedded frames and clickable `javascript:` links are **stripped when the snapshot is made** — ordinary formatting, tables and links survive.
- They're served with the same permission check as every other attachment: you can only download one from a ticket you're allowed to open.

---

## What merging does not do

Being straight about the edges:

- **Up to 20 tickets** in one merge.
- **Same company only** on a [multi-company](Multi-Tenancy-Concepts) install — folding one client's conversation into another client's ticket is refused.
- **Splitting a ticket is not built yet.** Merging is one direction only for now.
- Tickets already merged, or in the Trash, can't be merged again.

## Where the history lives

| What | Where |
|---|---|
| Which ticket went where, when, and who did it | The merge log (`ticket_merges`), kept forever |
| "Merged into X" / "Merged in Y" | The audit trail on **both** tickets |
| The relationship | Also recorded as a **Duplicate of** link, so the [Links](Linking-Tickets) section agrees with the banner |

## See also

- [Selecting several tickets](Bulk-Actions) — how to gather the tickets to merge
- [Merging Tickets — Developer Guide](Merging-Tickets-Developer-Guide) — how it works under the hood
- [Linking tickets](Linking-Tickets) — for when tickets are *related* but shouldn't be combined
- [Tickets](Tickets) — the inbox this lives in
