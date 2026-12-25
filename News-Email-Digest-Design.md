# News - the email digest - design

**Status: PROPOSAL** (25 Dec 2026). Part of [News](News-Design), stage 2. Written now, Ed: *"for email digest do wiki design while it's fresh in our mind"*. Nothing is built.

---

## What it is

An email that gathers the news a person has not read yet - daily or weekly, as they choose - so a story reaches the people who do not open the portal every day. One email instead of one per story; and never an email with nothing in it.

## What FreeITSM already has

| Piece | Where | Used for |
|---|---|---|
| One way to send, logged | `mailboxSendSimple()` (`includes/mailbox_send.php`), every send in `email_send_log` | sending each digest; every success and failure on record |
| Signed links that need no sign-in | the CSAT survey tokens (`includes/csat.php`): HMAC with an install secret held encrypted | the one-click unsubscribe link |
| The background scheduler | `cron/run.php`, `includes/job_registry.php`, job health on Watchtower | sending the digests on time, and a failed run seen |
| A portal user's own settings | `portal_user_preferences`, the portal's **My account** | each person's digest choice |
| A portal user's language | `I18n` reads the portal user's own choice first | the digest in their language |
| The story's audience | News: companies, People groups (later CMDB, software, sites) | only stories that person may see |
| The portal's style | the portal designer's style (scheme, colours) and the portal logo | a digest that looks like the portal |

## The shape

### Off until the organisation switches it on

**News -> Settings -> Email digest** is **off** when News is installed, so an upgrade never starts emailing the whole organisation. Switched on, it says how often by default, when, and from which mailbox.

### Each person chooses

On the portal, **My account -> News by email**:

- **How often**: Off, Daily, or Weekly (the default is the organisation's setting).
- **Topics**: every topic ticked by default; untick the ones you do not want.

Every digest carries a one-click **Unsubscribe** link (below), and a link to these choices.

### What is in it

For each person, the stories that are **all** of:

- published since their last digest (or since they chose to receive it),
- for them - the story's audience, worked out on the server exactly as on the portal page,
- not read yet (opening the story on the portal counts),
- not expired, and in a topic they have kept.

Pinned stories first, then newest first, **at most ten** (a setting) with *"and 4 more on the portal"*. **Nothing to send, no email** - an empty digest is never sent.

Each story shows its topic, headline, its summary (the AI summary once stage 3 is built, otherwise the first lines of its text), who wrote it, and **Read the story**, which opens it on the portal. A story that asks people to confirm they have read it says so, with its date.

![Mock-up: a weekly digest](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/news-digest-mockup.png)

### In their language, in the portal's style

- **Language**: the person's portal language. Once stories can be translated (stage 3), each story in the person's language where a translation exists.
- **Style**: the portal's colours from the designer's style - the person's company's design, else the default - and the portal logo. Email-safe HTML (tables, inline styles), readable where pictures are blocked, with a plain-text part.
- **Subject**: *"5 new stories from [portal name]"*, translated - not typed, so it reads right in every language.

### When it goes

- **Daily** at a chosen hour; **weekly** on a chosen day and hour - in the install's time zone.
- A scheduler job, **News digest**, sends in batches (a setting per run, so a mailbox's sending limit is respected) and picks up where it stopped.
- **One digest per person per period**, enforced by a unique key - a job that runs twice, or is retried, never sends twice.

### Unsubscribing

- A **one-click link** in every digest turns that person's digest off without signing in. The link carries a signed token - an HMAC with an install secret, the way survey links already work - so it cannot be guessed or changed to another person.
- The **`List-Unsubscribe`** and **`List-Unsubscribe-Post`** headers (RFC 8058), so mail apps offer their own unsubscribe button - where the mail route can set headers (SMTP can; whether Microsoft Graph and Gmail sends can is checked when building, and said in the help if not).
- Unsubscribing is recorded; the person can turn it back on in My account.

### What is recorded - and what is not

- **Recorded**: each digest sent (who, when, which stories, delivered or failed), in its own table and in `email_send_log`; a click on **Read the story** (the link says it came from the digest), so reach can be reported.
- **Not recorded**: whether the email was opened. **No tracking pixels** - an internal service desk should not watch when people open their email.

### When something goes wrong

- A failed send is in `email_send_log` with the reason, like every other email.
- A failed or late job run shows on Watchtower through job health.
- A person whose address keeps failing is listed in News -> Settings -> Email digest, rather than retried for ever.

### For the people running it

- **Send me a test**: the digest as a chosen person would receive it - only stories that person may see - sent to yourself.
- A **Report Pack** block: digests sent per week, the stories in them, click-throughs.

## Settings

| Setting | Level | Default |
|---|---|---|
| Email digest on | News -> Settings -> Email digest | **off** |
| Default for people | same | weekly |
| Day and hour (weekly), hour (daily) | same | Monday, 08:00 |
| Mailbox it is sent from | same | the default mailbox |
| Most stories in one digest | same | 10 |
| Sends per scheduler run | same | 200 |
| Also send to analysts without a portal account | same | off |
| How often, topics | each person, portal **My account** | the organisation's default, every topic |

## Storage

| Table | What |
|---|---|
| `news_digest_sends` | user, period (for example `2027-W05`), sent at, story ids, status - UNIQUE (user, period) |
| `news_digest_clicks` | story, user, when - a click on Read the story from a digest |
| `portal_user_preferences` | `news_digest` (off / daily / weekly), `news_digest_topics` (the topics left out) |
| `system_settings` | `news_digest_*`, and the token secret (encrypted) |

## Tests (when built)

- a person sees in their digest exactly the stories they may see - never another company's, never a People group they are not in (positive and negative controls);
- nothing unread, no email;
- a second run in the same period sends nothing;
- the unsubscribe token turns off only its own person, and a changed token is refused;
- the digest in the person's language;
- an upgrade with the digest off sends nothing.

## Not in this

- **Tracking pixels** or open rates.
- **Marketing features** (A/B subject lines, send-time optimisation).
- **Replying** to a digest - a reply goes to the mailbox like any email; it is not a comment on a story.

## Decisions

| Date | Decision | Who | Why |
|---|---|---|---|
| 25 Dec 2026 | Read confirmation in stage 1; email (and so the digest) in stage 2 | Ed | the confirmation is small and sets News apart; sending to everyone deserves its own stage |
| 25 Dec 2026 | The digest is off until the organisation switches it on | me | an upgrade must never start emailing everyone |
| 25 Dec 2026 | Each person chooses how often and which topics; one-click unsubscribe without signing in | me | it is their inbox |
| 25 Dec 2026 | Only unread, visible, unexpired stories; never an empty digest; at most ten | me | a digest worth opening |
| 25 Dec 2026 | No tracking pixels; clicks counted only on the story link | me | an internal service desk should not watch when people open email |
| 25 Dec 2026 | One digest per person per period, by a unique key | me | a retried job must never send twice |
| 25 Dec 2026 | No open questions: every judgement call is a setting | me | the house rule - offer the setting |

## Related

- [News - design](News-Design) · [Portal designer - design](Portal-Designer-Design)
