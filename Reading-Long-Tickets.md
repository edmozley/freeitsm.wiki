# Reading Long Tickets

Everything FreeITSM does to keep a ticket readable once the email chain has got
away from it. All of it comes from [discussion #104](https://github.com/edmozley/freeitsm/discussions/104),
and all of it is configured in one place: **Tickets → Settings → General**.

## The one rule

**Nothing here ever deletes, hides or replaces anything.** Every message is in
the page, in full, the whole time — the most a control can do is fold something
away behind one tap. That is not politeness, it is the design constraint. The
question "where does the quoted history end?" is genuinely hard — [Mailgun's
talon](https://github.com/mailgun/talon), the best-known solver, quotes 98% of
ordinary replies right and names forwarded HTML as its weak spot — so **a wrong
judgement about what is noise has to cost a click, never a fact**.

## The five things

| | What it does | Default |
|---|---|---|
| **Shorten long messages** | A message taller than a limit you set is clipped with **Show more**. The newest is always shown in full; what you expand stays expanded on that device. | On, ~12 lines |
| **Fold older messages** | Beyond N recent messages, the rest go behind one **"{n} older messages"** line. | On, 6 shown |
| **Flag repeats** | A message that has arrived before is folded away with a line naming which earlier one it matches. | On |
| **AI summary** | A maintained few lines at the top: where things stand, what was asked, what has been done, who owes the next move. Versioned. | **Off** |
| **Read it for me** | A briefing on a ticket you have never seen. Saved and versioned, so reopening it is instant and free. | **Off** |

The last two are off because, unlike the first three, they **spend money** with
your own AI provider's key. A feature that starts billing on upgrade is not a
good surprise.

---

## Shortening long messages

### 🔑 It measures HEIGHT, not lines

The request asked for a line threshold. Measuring real inbound mail says that is
the wrong unit. On a live install: **122 inbound emails averaging 8,337
characters of which only ~1,800 are visible text** — 38 laid out with `<table>`
and 26 carrying their own `<style>`. A vendor notification like *"Your Microsoft
invoice is ready"* is 57,750 characters, a handful of source lines, and renders
about a metre tall.

So the trigger is **rendered height**, measured in the browser after layout,
which is the only number corresponding to what somebody has to scroll past. The
*setting* is still expressed in lines, because "collapse after about 12 lines"
is a sentence an administrator can reason about and "collapse after 264 pixels"
is not. The conversion lives in one constant, `TICKET_COLLAPSE_LINE_PX`, in
`includes/ticket_display.php`.

## Folding the older part

Collapsing a long *message* and reading a long *ticket* are different problems.
**Eighty short messages defeat a per-message limit completely** — every one is
under it and the ticket is still unreadable.

`tgGroupOlder()` runs on the same hook as `hydrateEmailBodies()` and moves each
older message **whole**: its separator, its meta block, any duplicate note and
its body. Moving the meta alone leaves orphans behind.

## Flagging repeats

A long ticket is more often the same message five times than one long message: a
resend, a distribution list delivering twice, a bounce carrying the original
back, an auto-reply quoting the lot.

Each message is fingerprinted on its **visible text** — tags stripped,
whitespace collapsed, lower-cased:

- identical fingerprint → **identical**
- same opening 300 characters, length within 3% → **near** (catches the resend
  that differs by one appended line, which an exact hash misses)
- under 120 characters → skipped. *"Thanks"* is not a duplicate of *"Thanks"* in
  any sense worth acting on.

Done server-side in `api/tickets/get_ticket_thread.php`: it is O(n²) on the
message count and the thread is already in hand there. It only ever **flags** —
the duplicate comes back in full and starts collapsed.

---

## The AI summary

`includes/ticket_ai.php` · `api/tickets/ai_summary.php` · table
`ticket_ai_summaries`

### 🔑 A refresh never overwrites

It writes **version n+1** and leaves n alone. A summary is a machine's reading of
somebody's conversation, and **a later reading can be worse than an earlier
one** — a model changes underneath you, a prompt gets tightened, a growing thread
pushes the beginning out of the window. If the newest version were the only one,
that loss would be silent and unrecoverable. **History** in the panel shows them
all and nothing deletes them.

### It always says how far behind it is

`last_email_id` records the newest message the summary actually read. That makes
"this summary is out of date" a **fact** rather than a guess about timestamps —
and the panel says *"4 messages have arrived since this was written"* out loud.
A summary that quietly describes a ticket as it was five messages ago is worse
than no summary, because it reads exactly like one that is current.

### Automatic refresh cannot run away with the bill

Set **Refresh automatically after N new messages** and a summary is rewritten
once the conversation has moved that far. Two guards:

- It only ever happens when somebody **opens the ticket**. There is no
  background job, deliberately — a nightly sweep over an open queue would bill
  for summaries of tickets nobody looked at, and the bill would arrive before
  the feature had been any use to anyone.
- **The server decides, not the browser.** The page asks; `ai_summary.php` checks
  the setting and the actual message gap for itself, so two tabs on one ticket
  cannot bill twice.

`0` means never, and the Refresh button is then the only way anything is spent.

### What it is told not to do

The two rules carrying the weight are both about what *not* to do. **Never infer
a cause, a fix or a resolution nobody wrote down** — a summary that invents a fix
is worse than no summary, because it reads exactly like one that did not. And
**say when something is unclear**, because a summary that hides its own
uncertainty removes the only signal telling somebody to go and read the thread.

## Read it for me

`api/tickets/ai_read.php`

A different question from the summary. The summary is a standing description of
the state; this is what you want the moment you open a ticket cold — what
happened, and what should I do next.

It is **allowed to suggest**, and therefore **required to label a suggestion as
one**: its last section opens with *"These are suggestions, not conclusions."*
and it is told to separate what the ticket says from what it is inferring, every
time. The failure mode here is somebody acting on a confident guess.

### It is kept, and versioned

The first build stored nothing, reasoning that a stored suggestion becomes a fact
the next person reads without knowing a machine wrote it. The lived experience of
that was **waiting 62 seconds for a briefing you had already read** — so it is
now saved, in the same table with `kind = 'read'`, and inherits every rule the
summary has: a datestamp, what it read, how many messages have arrived since, an
AI label, and a version history that nothing overwrites.

Reopening it is **0.16s and free** — the GET answers from the table and never
touches the provider. Only **Read again** spends anything.

⚠️ **The busy guard is not cosmetic.** Before it existed, a click during the
minute-long wait fired a second **paid** call whose answer overwrote the first —
and a motionless "Reading the ticket…" is exactly what makes somebody click
again. The wait now counts seconds, so a slow model looks slow rather than
broken, and both endpoints raise PHP's execution limit so a request cannot be
killed *after* the provider has been paid and *before* the answer is saved.

## The provider

Both share the Tickets AI namespace, `tickets_reply_cleanup` — the same one the
reply cleanup and the merge summary already use. One API key for the module
rather than a third panel to paste one into. Configure it at
**Tickets → Settings → Reply cleanup**.

⚠️ **Choose the model with care.** A reasoning model can spend the entire budget
thinking and return an empty answer — see
[AI Providers](AI-Providers#-reasoning-models-can-return-nothing-at-all). Where
that happens FreeITSM names it rather than reporting a generic failure, and a
summary that was **cut off before it finished** says so on the panel instead of
being served as if it were whole.

## Settings reference

`Tickets → Settings → General`

| Setting | Key | Default |
|---|---|---|
| Shorten long messages | `ticket_collapse_enabled` | on |
| Shorten after about N lines | `ticket_collapse_lines` | 12 |
| Always show the newest in full | `ticket_collapse_expand_newest` | on |
| Shorten quoted history | `ticket_collapse_quoted` | on |
| Remember what you opened | `ticket_collapse_remember` | on |
| Fold older messages | `ticket_group_older` | on |
| Recent messages to keep open | `ticket_group_show` | 6 |
| Flag messages that arrived before | `ticket_flag_duplicates` | on |
| Keep an AI summary | `ticket_ai_summary_enabled` | **off** |
| Refresh it after N new messages | `ticket_ai_summary_auto_after` | 0 (never) |
| Messages a summary reads | `ticket_ai_summary_max_messages` | 60 |
| Let it read internal notes | `ticket_ai_summary_include_notes` | on |
| Offer "Read it for me" | `ticket_ai_read_enabled` | **off** |

## Testing it

A clean database is the worst place to test any of this. `scripts/insert_messy_thread.sh`
builds the chain a real service desk gets: Outlook top-posts with no
`<blockquote>`, an EXTERNAL EMAIL banner, a four-paragraph disclaimer, a mobile
signature, an out-of-office, a bounce with raw headers, plus an exact duplicate
and a near-duplicate resend. Everything it writes carries a `[MESSY-TEST]`
subject prefix and `--clean` removes it.

## Related pages

- [AI Providers](AI-Providers) — provider, model and key configuration
- [Merging Tickets](Merging-Tickets) — the other place a thread gets long
- [Tickets](Tickets)
