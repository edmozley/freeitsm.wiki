# Privacy requests - design

**Status: PROPOSAL** (22 December 2026). Nothing is built. [Enterprise readiness roadmap](Enterprise-Readiness-Roadmap), phase 1, item 8. Questions at the end.

---

## The need

Under GDPR (and similar laws) a person can ask an organisation **what it holds about them** (a subject access request, answered within a month) and, in some cases, to have it **erased**. A service desk holds a lot about people: every ticket they raised, their equipment, their access, their training. Organisations evaluating an ITSM tool ask how it helps them answer those requests. Today the answer in FreeITSM is "by hand, module by module".

## What exists today

- **Delete records** (System -> Maintenance, [#530](https://github.com/edmozley/freeitsm/issues/530)): removes a person with a preview of everything that names them, a bin and restore ([Delete records](Delete-Records)). The list of places comes from **`userReferences()`** (every foreign key to `users`, every `*user_id` column) plus the explicit lists - never a second list kept by hand.
- **Analysts** can already be deactivated or **anonymised** (`analystAnonymise()` in `includes/analyst_lifecycle.php`): the records stay, credited to *Former analyst #N*, the person behind them is removed ([Analysts leaving](Analysts-Leaving)).
- Requesters (`users`) have nothing equivalent: delete is all-or-nothing, and nothing exports what is held.

## The shape

One new page, **System -> Privacy requests**, administrators only (or a capability that can be granted to a data protection officer).

### 1. Find the person

Search by name or email - including a person who only ever **emailed** and has no account, matched by address in ticket messages. The page lists every place they appear, with counts: the same plan Delete records draws, from `userReferences()`, plus messages sent **from** their address.

### 2. Export (subject access)

**Export** builds one file to hand over:

- A readable **summary** (HTML, printable to PDF): who they are, then each area - tickets they raised and the messages in them, equipment assigned, access granted, starters and leavers cases, form submissions, training, approvals, satisfaction answers, sign-ins, portal activity.
- The **data** behind it as JSON, one file per area, so it is complete and machine-readable (GDPR's portability right).
- The **files** they sent - attachments on their messages.

Rules:

- **Internal notes and other people's personal data are left out by default**: an analyst's private note, or another requester's details in a merged ticket, are not the requester's to receive. The summary says what was left out and why. A setting can include internal notes.
- Analysts' names stay (they acted for the organisation) unless a setting says to show roles only.
- Built from the same reference list as Delete records, with a **test that fails when a new column points at a person and is in neither the export nor a deliberate exclusion** - so a new module cannot be forgotten.

### 3. Anonymise (erasure)

**Anonymise** keeps the records and removes the person, like the analyst version:

- The person becomes *Former requester #N*; their name, email addresses, phone, job title, manager, location and photo are cleared; they can no longer sign in.
- Copies of their name and address beside their id (ticket requester fields, approval names, submission answers that were *about them*) are replaced.
- **What is written about them inside messages** - see question 1.
- Tickets, assets and history stay, so the organisation's records, statistics and SLAs are intact.
- Irreversible, so: a preview first, a typed confirmation, and the action recorded (who, when, which request) - without recording the personal data it removed.

### 4. The request itself

Each request is logged: who asked, what for (export / erasure / both), the date received, the **due date** (a month, editable), what was done and when. A list of open requests with their due dates, so none is missed. The log holds the minimum to prove it was handled.

### Settings

| Setting | Choices | Default |
|---|---|---|
| Who may handle privacy requests | administrators / administrators and named people | administrators |
| Include internal notes in an export | yes / no | no |
| Days to answer | 30 / custom | 30 |

### What changes for existing installs

Nothing until somebody opens the page; no data changes on upgrade.

## The build, in stages

1. Find + the export (summary, JSON, files) + the coverage test.
2. Anonymise for requesters.
3. The request log with due dates.

## Not in this

- Deciding whether a request is valid or which exemptions apply - that is the organisation's legal judgement.
- Erasing from backups, email servers or anything outside FreeITSM.
- Automatic deletion after a period - that is [Retention policies](Retention-Policies-Design).

## Questions

1. **Text inside messages.** A requester's emails contain their name, signature, phone number and whatever they wrote. On anonymise:
   - a. **Replace their known name, email addresses and phone numbers wherever they appear in message text, and leave the rest** - *closest to GDPR practice for a business record*: the record of the work stays, the person is no longer identifiable from their own details. Free text that still identifies them (a home address in a message) would need a person to look. (My recommendation, with the preview listing the messages so someone can check.)
   - b. Delete the bodies of their messages, keeping subjects and dates.
   - c. Leave message text alone (anonymise the account only).
2. **Who handles them.** Is "administrators, or named people such as the DPO" right, or should it be a capability in Roles like other permissions?

## Decisions

| Date | Decision | Options | Chosen | Why | Who |
|---|---|---|---|---|---|
| 22 Dec 2026 | Where the list of places comes from | a new list / **`userReferences()`, as Delete records** | shared | one list, guarded by a test, so a new module cannot be missed | me |
| 22 Dec 2026 | Erasure | delete everything / **anonymise, records stay** | anonymise | keeps the organisation's records and statistics; follows the analyst pattern | me |
| 22 Dec 2026 | Internal notes in an export | always / **a setting, off** | setting | notes are the organisation's working record and may name others | me (house rule) |
