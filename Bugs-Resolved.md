# Bugs resolved

Bugs that have been reported, understood and fixed — each one written up so you can see what was actually wrong rather than just that something changed.

Every write-up covers the same ground: what you saw, what was broken underneath, how it was fixed, which files changed, and how the fix was proved. They are written to be read by somebody who has hit the same symptom, so the plain-English half comes first and the code comes after.

**Found something?** Please [open an issue](https://github.com/edmozley/freeitsm/issues/new). A report with the steps to reproduce it is worth a great deal — several of the entries below were diagnosed correctly by the person who reported them.

---

## Resolved

| Reported | What was wrong | Module(s) | Issue | Resolution |
|---|---|---|---|---|
| Aug 2026 | Clicking a row on the asset table took you to the asset screen **with the right asset id in the address bar and nothing selected** &mdash; the details panel stayed empty until you found the same asset in the list and clicked it again. The two screens had drifted onto different spellings of the same thing: the table wrote `?asset=`, the asset screen reads `?asset_id=`, which is what FreeITSM's own record-address list and the ticket inbox already use. **An unrecognised parameter is not an error**, so the page opened perfectly happily and simply never selected anything &mdash; which reads as the asset failing to load rather than as a bad link | Assets | [#84](https://github.com/edmozley/freeitsm/issues/84) | **[Opening an asset from the asset table showed nothing](Issue-84-Asset-Deep-Link-Selected-Nothing)** |
| Aug 2026 | Editing an email or reply template, pressing **&lt;&gt;** opened the **Source Code box underneath the template window** &mdash; legible through the dimmed overlay, impossible to click or type into. The rich-text editor appends its dialogs to the end of the page in a container of its own at a fixed depth of 1300, and FreeITSM's pop-up windows sit at 2000, so **any** editor inside a pop-up had **all** of its dialogs trapped: not just Source code but Insert link, Insert table and Special character, on both editors on that page. Two components had each picked a sensible number in isolation | Tickets | [#101](https://github.com/edmozley/freeitsm/issues/101) | **[The Source code editor opened behind the window that asked for it](Issue-101-Source-Code-Editor-Opened-Behind-The-Modal)** |
| Aug 2026 | On the self-service portal, the **dashboard and the ticket list disagreed about the same ticket** — the dashboard read the stored UTC timestamp as if it were the reader's own local time, so it was an hour early in British summer, four hours late in New York, and **exactly right all winter in the UK**, which is why it lasted. Both screens formatted the very same field; one marked the value as UTC and the other did not, because the portal had no shared date helpers at all and each page had rolled its own | Portal | *found while building* [#105](https://github.com/edmozley/freeitsm/issues/105) | **[The portal dashboard showed the wrong time](Portal-Dashboard-Showed-The-Wrong-Time)** |
| Aug 2026 | The **Verify** button beside a mail folder was offered on all three provider types and written for one. On a **Basic IMAP** mailbox it answered *"Mailbox is not authenticated"* for every mailbox on every installation, whatever the credentials, without making a single network call — and on a **Google** mailbox it did something worse, sending the Google token to Microsoft Graph and refreshing an expired one against `login.microsoftonline.com`, so the answer was a Microsoft error about a mailbox with nothing to do with Microsoft | Tickets · Mailboxes | *reported on* [#45](https://github.com/edmozley/freeitsm/issues/45#issuecomment-5400892767) | **[The Verify button only ever worked for Microsoft](Issue-45-Verify-Button-Only-Worked-For-Microsoft)** |
| Aug 2026 | A company's routing panel reported a **working IMAP mailbox as "not authenticated"** and warned that no mail would flow until it was reconnected — while the mailbox list called the same mailbox Connected and it went on collecting mail normally. Four screens each carried their own copy of a rule written before IMAP mailboxes existed, and only one of the four was ever updated | System · Mailboxes | *reported on* [#45](https://github.com/edmozley/freeitsm/issues/45#issuecomment-5400892767) | **[IMAP mailboxes reported as not authenticated](Issue-45-IMAP-Mailboxes-Reported-As-Not-Authenticated)** |
| Aug 2026 | A folder in the ticket inbox showed a count that **the list underneath did not match** — All Tickets read 99 and listed 96 — and the missing tickets could not be reached by any route at all, not even by ticket number. Two unrelated causes: tickets that had been **merged away** were still counted, and the list was built starting from email messages rather than from tickets, so a ticket with no email against it was counted everywhere, listed nowhere, and impossible to open | Tickets | *found while building* [#73](https://github.com/edmozley/freeitsm/discussions/73) | **[The folder said 99 and the list showed 96](Folder-Counts-Did-Not-Match-The-List)** |
| Aug 2026 | A **brand-new installation could not get past its own first screen**: FreeITSM insists the seeded password is replaced before anything else, and on that page the button did nothing while the console filled with `404`. The page asked for its endpoint without naming the application root, so the address only resolved at one of the two addresses the page answers on — and the fix to #68 had just changed the application to send people to the other one. Four pages had it, including the one-time-code step of sign-in, which meant **nobody with two-factor authentication could sign in at all** | System · Authentication | [#74](https://github.com/edmozley/freeitsm/issues/74) | **[The default password could not be changed](Issue-74-Cannot-Change-Default-Password)** |
| Aug 2026 | A ticket created from the mail inbox had **no status at all** — blank in the list, empty in the dropdown — on an installation that had renamed *Open*. Seven creation paths asked for the status by name, and the reading pane went on displaying *Open* anyway, so the header and the list disagreed and neither looked wrong | Tickets · Portal · Web chat · Workflows | [#79](https://github.com/edmozley/freeitsm/issues/79) | **[A new ticket arrived with no status](Issue-79-Ticket-Status-Not-Set)** |
| Aug 2026 | Tickets collected from email did not record that they **came from email** — the Source field was blank on every one, so no report could tell them from any other kind | Tickets · Mailboxes | [#79](https://github.com/edmozley/freeitsm/issues/79) | **[A ticket from email did not say it came from email](Issue-79-Ticket-Source-Not-Set)** |
| Aug 2026 | Watchtower counted by typed-in words, and **three of them were already wrong in English on a stock installation** — the open-ticket headline read 88 against a true 100, Morning Checks reported *"all checks completed and passing"* on a morning when every check was red, and completed changes were counted as upcoming work | Watchtower · Browser extension | *found while fixing* [#79](https://github.com/edmozley/freeitsm/issues/79) | **[Never identify a lookup row by its name](Configurable-Lookups-Developer-Guide)** |
| Aug 2026 | A Microsoft 365 mailbox could only ever collect mail from **Inbox** — any folder of your own gave `400 ErrorInvalidIdMalformed` and collected nothing, while the Verify button beside the field below happily confirmed the very same folder | Tickets · Mailboxes | [#77](https://github.com/edmozley/freeitsm/issues/77) | **[Mail could only ever be collected from Inbox](Issue-77-Reading-Mail-From-Another-Folder)** |
| Aug 2026 | The notification bell showed a correct red count and opened to an **empty panel** on the home page, while working everywhere else — it was never sending the request, and the error handler sat one line below the failure so nothing was reported | Notifications · System · Problem Management | [#78](https://github.com/edmozley/freeitsm/issues/78) | **[The notification bell opened to nothing](Issue-78-Notification-Bell-Empty)** |
| Aug 2026 | Renaming the **Operational** impact level split the status board in two — services in an incident showed the new name, healthy ones kept the old one and lost their badge colour | Service Status · Self-Service Portal · Watchtower · REST API | [#70](https://github.com/edmozley/freeitsm/issues/70) | **[Renaming an impact level](Issue-70-Renaming-an-Impact-Level)** |
| Aug 2026 | `login.php` was missing — a rewrite rule had been hiding around ninety wrong paths, so installations without one (nginx, or Apache with `AllowOverride None`) could not sign in | Core · Installation | [#68](https://github.com/edmozley/freeitsm/issues/68) | **[Root folder tidy](Root-Folder-Tidy)** · **[Running on nginx](Running-on-nginx)** |
| Aug 2026 | Mailboxes set to **app-only** authentication could receive email but never send any — every outgoing route addressed the message to "the signed-in user's mailbox", which does not exist in app-only mode | Tickets · Workflows · Self-Service Portal | [#67](https://github.com/edmozley/freeitsm/issues/67) | **[Why app-only mailboxes could not send email](Issue-67-App-Only-Email-Sending)** |

---

## Closed, but not yet written up

These were reported and fixed before this page existed, and deserve the same treatment. Listed here so the gap is visible rather than quietly forgotten.

| What was wrong | Issue |
|---|---|
| API keys generated in the interface were not stored in the `apikeys` table | [#65](https://github.com/edmozley/freeitsm/issues/65) |
| Priorities were missing on ticket creation | [#40](https://github.com/edmozley/freeitsm/issues/40) |

---

## What counts as a bug here

This page is for **things that were broken**, not for things that were missing. Suggestions, feature requests and new modules are tracked separately:

- Features and improvements as they ship — **[freeitsm.co.uk/updates.php](https://freeitsm.co.uk/updates.php)**
- Ideas being considered — **[Blue sky thinking](Blue-Sky-Thinking)**
- Everything else — the **[GitHub issues list](https://github.com/edmozley/freeitsm/issues)**

A few recurring themes are worth knowing about in their own right, because they are the sort of thing that bites more than once:

- **[Workflow & webhook pitfalls](Workflow-and-Webhook-Pitfalls)** — the failures that look like nothing happening
- **[Database integrity](Database-Integrity)** — foreign keys and constraints, and what happens without them
- **[Mailbox authentication](Mailbox-Authentication)** — the troubleshooting table for email that will not send or collect
