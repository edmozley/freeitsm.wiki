# Contracts: notice deadlines, renewals and costs - Design

**Status: Part A BUILT** (24 Dec 2026, after 7.6.0 - all three stages, see [Notice deadlines - Developer Guide](Contracts-Notice-Developer-Guide)); **Part B AGREED**, next. Was **AGREED** (18 Dec 2026 - @Dr4inder answered every question; build next, Part A first). Was **PROPOSAL** (17 Dec 2026) - for [#570](https://github.com/edmozley/freeitsm/issues/570) and [#576](https://github.com/edmozley/freeitsm/issues/576), both raised by @Dr4inder. #576 builds on #570's renewal dates, so they share one page in two parts. Nothing is built yet.

## The requests

- **#570 - act before the notice deadline.** A broadband contract ends 31 Dec 2027 but notice must reach the supplier by 30 Jun 2027; the 90-day reminder from the end date arrives in October, too late. Asked for: terms (fixed, auto-renewing for a period, open-ended), notice in days / weeks / months, ending at the end of a month / quarter / year; the computed **last day to give notice** with a preview and a manual override; a workflow trigger relative to the **notice deadline**; a recorded **decision** (renew / renegotiate / terminate) separate from **notice sent**; automatic roll-forward of an auto-renewing contract. Opt-in; FreeITSM never sends a legal notice. Worked example given (one task on 31 May 2027 with a 30-day lead; no duplicates; rollover gives 30 Jun 2028).
- **#576 - recurring costs and the budget.** Several **cost items** per contract (quantity, unit price, frequency one-off / monthly / quarterly / twice yearly / annually, first billing date, end date, net/gross with a tax rate, price changes with an effective date); a **forecast by month** across contracts for a financial year, committed vs optional renewals, grouped by supplier / cost centre / type, drill-down, CSV; currencies kept apart; supplier spend apart from customer revenue. Worked example given (EUR 198 then 99 a month; year one 1,287; a rise on 1 July of year two gives 2,505 for the term).

## What exists today

`contracts.contract_start`, `contract_end`, `notice_period_days`, `notice_date` (stored, typed or worked out), `contract_value`, `currency`, `payment_schedule_id`, `cost_centre_id`. Watchtower shows upcoming notice dates; a task from a contract can use the notice date; the time-based workflow trigger `contract.expiring` counts from the **end date**.

## Part A - notice deadlines (#570)

1. **Term** on a contract: *Fixed term* (today), *Renews automatically for N months*, *Open-ended*.
2. **Notice period** as a number + unit (days / weeks / months) + an optional **ends at the end of** (month / quarter / year). Stored alongside `notice_period_days`, which stays for old readers.
3. **Last day to give notice** worked out from those and shown with its working (*"31 Dec 2027 - 6 months = 30 Jun 2027"*), with **Override** for unusual clauses. A date already typed into `notice_date` on an existing contract is kept as an override - nothing moves on upgrade.
4. **Workflow trigger** *A contract's notice deadline is approaching* with a lead time in days, fired once per contract per deadline (the existing time-based trigger machinery records what it has fired, so repeated runs never duplicate).
5. **Decision** on the contract: *Not decided / Renew / Renegotiate / Terminate*, with who and when; separately **Notice sent on** (a date, and a document link). Undecided contracts with a deadline inside the lead time show on Watchtower.
6. **Roll-forward**: when an auto-renewing contract passes its end date with no *Terminate* + *Notice sent*, the end date moves on by the renewal period, the previous dates and decision go to the contract's history, and the next cycle starts (decision back to *Not decided*). *Terminate* + *Notice sent* stops it.

## Part B - cost items and the budget (#576)

1. **Cost items** tab on a contract: name, quantity, unit price, frequency, first billing date, optional end date, tax rate (net is stored; gross shown), and **price changes** as dated rows (each from an effective date, earlier periods untouched).
2. The contract shows **this year, next year and the full term** from its items. With items, the headline **Value** becomes *worked out from the items* (read only) so the two are never counted twice; without items, today's value and payment schedule are used as now.
3. **Contracts -> Budget**: payments by month for a financial year (start month from System settings) or a date range; **committed** (inside the current term) vs **if renewed** (after the end date of an auto-renewing / undecided contract, using Part A); group by supplier, cost centre, contract type; drill into contracts and items; CSV and Excel; one table per currency; supplier spending and customer income separate (the existing party type).
4. Contracts **without enough billing information** are listed under the forecast, so gaps in the budget are visible.

## What changes for existing installs

Nothing until used: no contract has a term, cost items or a decision; `notice_date` values are kept as overrides; `contract.expiring` keeps working.

## Settings

| Setting | Level | Default |
|---|---|---|
| Term, notice unit, end-of-period rule | Per contract | Fixed term, days (today) |
| Lead time for the notice trigger | Per workflow | - |
| Financial year start month | Contracts -> Settings | January |
| Show undecided deadlines on Watchtower | Contracts -> Settings | On |

## Stages

1. A1-A3 (term, notice unit, worked-out deadline, override).
2. A4-A5 (trigger, decision, notice sent, Watchtower).
3. A6 (roll-forward).
4. B1-B2 (cost items, price changes, totals).
5. B3-B4 (Budget view, exports).

## Not in this

- Sending a notice to the supplier (never).
- Contract types (#571) beyond grouping by one if it exists.
- Converting currencies in the forecast.

## Questions

1. **Roll-forward** - automatic (as asked), or a one-click *Roll forward* button on the contract? *Closest to ITIL (supplier management: contract renewal is a reviewed decision): the button. My recommendation: automatic only when the contract is set to renew automatically AND nobody chose Terminate - which is what the contract itself says will happen.*
2. **Who records the decision** - anyone who can edit the contract, or its owner only? *My recommendation: anyone who can edit it; who and when are recorded.*
3. **Cost items and the headline value** - make the value read-only once there are items (my proposal), or keep both editable and warn when they differ?
4. **Tax** - one rate per item (as asked), or a list of named rates in Contracts -> Settings to pick from? *My recommendation: named rates, so a rate change is made once.*
5. **Order of work** - Part A first (it is smaller, and Part B uses its renewal dates)? *My recommendation: yes.*

## Decisions

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 17 Dec 2026 | One page for #570 and #576 | two / one | one | the forecast's "if renewed" needs #570's renewal terms | me |
| 17 Dec 2026 | Typed notice dates kept as overrides | recompute / keep | keep | no dates move on upgrade | me, house rule |
| 18 Dec 2026 | A Q1: roll-forward | automatic / a *Roll forward* button | **automatic, only when the contract renews automatically and nobody chose Terminate** - what the contract itself says will happen | a reviewed step is closest to ITIL supplier management, but an auto-renewing contract renews whether anyone clicks or not | @Dr4inder |
| 18 Dec 2026 | A Q2: who records the decision | the owner only / **anyone who can edit the contract** | anyone who can edit it, with who and when recorded | the person on the case may not be the owner | @Dr4inder |
| 18 Dec 2026 | A Q3: order | together / **Part A, then #576** | Part A first | the "if renewed" forecast needs Part A's terms | @Dr4inder |
| 18 Dec 2026 | B Q1: the headline value once a contract has cost items | editable with a warning / **read-only, worked out from the items** | read-only | nothing counted twice, one source of truth | @Dr4inder |
| 18 Dec 2026 | B Q2: tax | a rate per item / **named rates in Contracts -> Settings** | named rates - **with effective dates**, like the price changes, so earlier periods keep the rate they were billed at | @Dr4inder's example: Germany's VAT cut from 19 % to 16 % in 2020 lasted six months | @Dr4inder |
| 18 Dec 2026 | B Q3: financial year | **a start month in Contracts -> Settings** (January by default) | a start month is enough | | @Dr4inder |
| 24 Dec 2026 | Where the worked-out date lives | a new column / **the existing notice_date** | notice_date, with notice_date_override (default 1) | every reader of notice_date (Watchtower, REST, MCP, people pages, task defaults) follows with no change, and every existing date is "set by hand" - nothing moves on upgrade | me, house rule |
| 24 Dec 2026 | The lead times | a setting / **the workflow's own condition** | 90 / 30 / 7 / 1 plus any Notice · Days before a workflow names | the ticket.waiting pattern: nothing configured twice, and the request's "configurable lead times" is a condition | me |
| 24 Dec 2026 | The decision task | a new action / **Create a task, linked** | Create a task gains a due date and links the contract the event is about | "create a linked decision task" with the action people already know | me |
| 24 Dec 2026 | Watchtower | a new card / **a red line on the Contracts card** | undecided, within 30 days, opening that list; a switch on Contract statuses (on) | the card already counts notice dates; Contracts -> Settings has no general tab | me |
| 24 Dec 2026 | A renewing contract past its deadline | keep the passed date / **the next chance** | the next term's last day | the date someone can still act on; the passed one is in Earlier terms after the roll | me |
