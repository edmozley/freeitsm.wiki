# Retention policies - design

**Status: PROPOSAL** (22 December 2026). Nothing is built. [Enterprise readiness roadmap](Enterprise-Readiness-Roadmap), phase 1, item 7. Questions at the end.

---

## The need

Organisations must say how long they keep each kind of record and log, and keep to it: GDPR's storage limitation ("no longer than necessary"), their own records policy, and security standards that set **minimum** log retention. Evaluations of an ITSM tool ask: can retention be set per record type, can you see what would be removed before it is, and is there proof of what was removed?

## What exists today

Some things already tidy themselves, each with its own setting in its own place:

| What | Setting | Default | Where |
|---|---|---|---|
| AI activity | `ai_activity_keep_days` (and prompts `ai_activity_text_days`) | 365 days (prompts not kept) | System -> AI activity |
| REST API request log | `api_log_keep_days` | 30 days | System -> API |
| Background job runs | `job_runs_retention_months` | 13 months | Reporting -> Logs |
| SLA check log | `sla_cron_log_retention_days` | 30 days | |
| Webhook deliveries | `webhook_delivery_retention_days` | 30 days | |
| Deleted records (the bin) | `record_bin_days` | | System -> Maintenance |
| Files recycle bin, file versions, report downloads | their own jobs | | Files, Reporting |

**Nothing removes, ever:** the system log (`system_logs` - sign-ins, settings changes, security events), the email send log, the mailbox activity log, the document access log, import logs - and no closed ticket, change, problem or task is ever removed, however old.

## The shape

One page, **System -> Retention**, listing **every** kind of record and log FreeITSM keeps, in one table:

| Column | Example |
|---|---|
| What | Closed tickets |
| Kept for | 7 years after closing |
| What happens then | Deleted / Anonymised (personal details removed, record kept) |
| Rows now / rows that would go today | 48,210 / 1,034 |
| Last run | 22 Dec 2026, 1,029 removed |

- The settings that exist today **appear here as they are** - the same keys, the same defaults - so there is one place to read the whole policy, and the module pages link to it. Nothing about them changes.
- Logs with no limit today get one, **defaulting to "keep for ever"** - so an upgrade removes nothing. An administrator chooses a period.
- Business records (closed tickets, changes, problems, tasks, form submissions, closed starters and leavers cases, retired assets) get a period too, default **keep for ever**, measured from when they **closed** - never from when they were created.

### Preview before anything goes

For any row, **Preview** lists what would be removed if it ran now (with a link to each record), so the first run is never a surprise. A newly shortened period does not take effect until the next day's run, and the page says what that run will remove.

### Legal hold

A record can be put **on hold** (a tick on tickets, changes, problems, and on a person - which holds everything about them), and a hold always wins: nothing on hold is removed, whatever its age. Holds are listed on the Retention page with who placed them and why.

### Proof of what went

Every run writes a **retention log**: when, which policy, how many records, and their ids - not their content. The log itself is kept for a period of its own (default 7 years), so it outlives what it describes.

### How removal happens

One daily job, **Retention**, applies the policies in turn. Removing a record uses the same code as deleting it by hand (Delete records' plan for people and assets, each module's own delete for its records), so attachments, links and history go with it and nothing is left pointing at a record that no longer exists. "Anonymise" uses [Privacy requests](Privacy-Requests-Design)' anonymise, for records that must stay as statistics.

### Minimums

Security logs (sign-ins, the system log, the AI activity log) cannot be set below a minimum (90 days), because standards ask for at least that - the page says so beside the choice.

### What changes for existing installs

Nothing. Every new period defaults to "keep for ever", and the existing ones keep their values. Retention starts removing anything new only when an administrator chooses a period.

## The build, in stages

1. The page: every kind of record and log, the existing settings gathered (read and write in their existing keys), counts.
2. Periods for the logs that have none, the daily Retention job, the preview, the retention log.
3. Business records (closed tickets and the rest), legal hold, anonymise as an outcome.

## Not in this

- Backups and email servers outside FreeITSM.
- Archiving to cold storage (export then delete) - could follow; a CSV or PDF export of a record before removal can already be done by hand.

## Questions

1. **Closed tickets: delete or anonymise?** When a closed ticket reaches its age:
   - a. **Anonymise by default, delete as a choice** - *closest to ITIL and GDPR together*: incident records feed problem management and trend reporting (ITIL), while the personal data is what storage limitation is about (GDPR). (My recommendation.)
   - b. Delete by default.
2. **Who may change retention periods?** Administrators only, or a separate permission so a records manager can set them?

## Decisions

| Date | Decision | Options | Chosen | Why | Who |
|---|---|---|---|---|---|
| 22 Dec 2026 | Existing retention settings | move to new keys / **gather on one page, same keys** | same keys | nothing changes for an install that set them | me |
| 22 Dec 2026 | Default for new periods | a sensible period / **keep for ever** | keep for ever | an upgrade must never delete anything | me |
| 22 Dec 2026 | Measured from | creation / **closing** | closing | a ticket open for two years is not two years old in the sense that matters | me |
| 22 Dec 2026 | How records are removed | a retention-only delete / **the same delete people use** | same | one path that already handles attachments, links and history | me |
