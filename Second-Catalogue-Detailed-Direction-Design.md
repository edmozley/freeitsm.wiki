# 🗂️ A second catalogue more detailed than the chart of accounts - Design *([#593](https://github.com/edmozley/freeitsm/issues/593))*

**Status: PROPOSAL** (20 Dec 2026) - waiting for answers to the questions at the end. Nothing is built yet.

## The request

From a supporter of the project, raised as [#593](https://github.com/edmozley/freeitsm/issues/593): the [second account catalogue](Second-Account-Catalogue-Developer-Guide) (6.4.0) assumes the catalogue is **broader** than your chart of accounts - several of your accounts map to one catalogue account, such as a public budget code. Some organisations have it the other way round: their **own** chart is the broad one, and the second catalogue is a **detailed** classification - product codes, say - where many codes belong to one of their accounts:

| Catalogue code | Description | Your account |
|---|---|---|
| 43211501 | Computer servers | 6100 IT equipment |
| 43211503 | Notebook computers | 6100 IT equipment |
| 43211507 | Desktop computers | 6100 IT equipment |

When they record a cost they pick the detailed code (a laptop), and the account follows from it.

## What exists today

- `catalogue_accounts` (code, name, active, per company) and a mapping **on your accounts**: `accounts.catalogue_account_id` - many of yours to one of theirs.
- A cost only ever records **your** account: budget lines (`project_budget_line_accounts`), task cost splits (`task_account_shares`) and income lines (`project_income_lines.account_id`).
- The catalogue view **only regroups**: `projectBreakdownByCatalogue()` moves each account row to the catalogue account it maps to. Nothing is stored twice, so the two views can never disagree.

## Why this is not a small change

In the detailed direction the catalogue code carries information your account does not: a laptop and a server are both *6100 IT equipment*. So the code has to be **stored on the cost** - it cannot be worked out afterwards from the account, the way the broad direction works today. That touches every place a cost gets an account, plus the breakdowns, Report Packs and CSV.

## The proposed shape

**One setting, in System -> Chart of accounts -> Second catalogue - "The second catalogue is..."**

| Choice | Means | Default |
|---|---|---|
| **Broader than your chart of accounts** | Today: many of your accounts map to one catalogue account | ✅ today's behaviour |
| **More detailed than your chart of accounts** | Each catalogue code belongs to one of your accounts; costs are recorded against a code and the account follows | |

It can only be changed **while nothing is mapped** (no account mapped to a catalogue account, and no catalogue code given an account), so a working mapping can never be turned round by a setting. The two mappings are stored separately - `accounts.catalogue_account_id` for broader, a new `catalogue_accounts.account_id` for detailed - and nothing is ever converted.

**In the detailed direction:**

1. **The catalogue page** gains a **Your account** column: each code picks one of your accounts (many to one). A code with no account is shown, not hidden, so the gap gets fixed.
2. **Where a cost gets an account** (see question 1), the picker offers the **catalogue codes** - *43211503 Notebook computers (6100 IT equipment)* - and the account is filled in from the code. Each cost row stores both: `catalogue_account_id` (new column) and the account, as today, so everything that reads the account keeps working unchanged.
3. **The breakdowns** (project and portfolio, Report Packs, CSV) show your accounts exactly as today; the catalogue view groups by the **stored** code, with a *no code* row for costs recorded before the direction was chosen or without one - shown, never hidden.
4. **REST and the AI tools** return the code beside the account wherever they return the account.

**A setting, not a question - "A catalogue code is required on each cost"** (detailed direction only): **off** by default (a cost can still be given just an account, and lands on the *no code* row), on for organisations that must report every cost by code.

## The build, in stages

| Stage | What | Size |
|---|---|---|
| 1 | The direction setting and its lock; `catalogue_accounts.account_id` and the Your account column on the catalogue page; Database Verification | M |
| 2 | `catalogue_account_id` on the cost rows; the code picker where costs are recorded (question 1), the account filled from it; the "required" setting | L |
| 3 | The catalogue view grouping by the stored code; Report Packs, CSV, REST and AI tools | M |
| 4 | Help, wiki, Feature Bingo, tests, translations | M |

## Not in this

- Converting an existing mapping from one direction to the other - the lock stops it on purpose.
- More than one second catalogue.
- Catalogue codes on purchase orders or contracts - they use your accounts only, as today (a later step if asked for).

## Questions

1. **Where is the detailed code picked?** Costs get an account in three places today: **(a)** project budget lines, **(b)** task cost splits, **(c)** project income lines.
   - Every place an account is picked today (a, b and c). **Recommended** - one rule everywhere, and the catalogue view then covers every cost and income figure.
   - Budget lines and task cost splits only (costs, not income).
   - Budget lines only.
   *(ITIL has nothing to say about this - it is a financial-reporting choice.)*
2. **Does a detailed code ever need its own amount split?** Today a budget line can be split across several of your accounts. In the detailed direction, should a split be across **codes** (each code bringing its account), or should a line carry **one** code?
   - Split across codes, exactly as splits across accounts work today. **Recommended** - nothing new to learn, and a mixed purchase (laptops and docks) stays one line.
   - One code per line; split by adding lines.

Everything else that could differ between teams is a setting above, with today's behaviour as the default.

## Decisions

| Date | Decision | By |
|---|---|---|
| 2026-12-20 | Design first rather than build: the code must be stored on every cost, which reaches the budget, task cost and income screens, the breakdowns, Report Packs, CSV, REST and AI tools - too much to build on a guess about where it is picked | Me, following the build routine's "design first when complex" rule |
| 2026-12-20 | Direction is a setting, locked while anything is mapped; the two mappings stored separately, nothing converted (as the issue planned) | The issue |
| 2026-12-20 | "Code required on every cost" is a setting (default off), not a question | Me, "if teams could answer it differently it is a setting" |

## Related

- [Second account catalogue - Developer Guide](Second-Account-Catalogue-Developer-Guide)
- [Chart of accounts - Developer Guide](Chart-of-Accounts-Developer-Guide)
- [Project numbering, nesting and accounts - Design](Project-Numbering-Nesting-Accounts-Design)
