# Notice deadlines and renewals - Developer Guide

> **What:** a contract's term and notice period, the worked-out last day to give notice, a time-based trigger before it, the renewal decision and notice sent, Watchtower, and roll-forward when a contract renews itself.
> **Asked for in:** [#570](https://github.com/edmozley/freeitsm/issues/570) by @Dr4inder (after 7.6.0). Design: [Contracts-Renewals-And-Costs-Design](Contracts-Renewals-And-Costs-Design) (Part A).
> **User page:** [Contracts - Notice deadlines and renewals](Contracts#notice-deadlines-and-renewals-after-760-570)

## Files

| File | What |
|---|---|
| `includes/contracts/notice.php` | Everything: the arithmetic (`contractNoticeCalc`), validation and saving, the decision, the lead times, the daily pass (roll-forward + refresh), earlier terms |
| `includes/services/contracts.php` | `saveContract()` calls `contractNoticeCheck()` before writing and `contractNoticeWrite()` after |
| `api/contracts/notice_preview.php` | GET - the edit form's live preview, through `contractNoticeCalc()` |
| `api/contracts/notice_decision.php` | POST - the decision and notice sent |
| `api/contracts/notice_settings.php` | GET / POST - the Watchtower switch (Contract statuses tab) |
| `api/contracts/get_contract.php` | `notice` = saved terms + calc + decision + `can_record` + `earlier_terms` |
| `api/contracts/get_contracts.php` | `&undecided=1` beside `?notice=N` |
| `assets/js/contract-notice.js` | The edit form: `ContractNotice.init / fill / read` |
| `contracts/edit.php`, `contracts/view.php` | The form block (old two boxes before Database Verification); term, period, working, decision panel, Earlier terms |
| `includes/workflow_scheduled.php` | `workflowEmitContractNoticeDue()`; parts `contract_terms` and `contract_notice` |
| `workflow/includes/engine.php` | Trigger `contract.notice_due`, its fields and field types; Create a task gains `due_date` and links the contract |
| `includes/watchtower_queries.php`, `watchtower/index.php` | `notice_undecided_30d` and its red line |
| `includes/job_registry.php` | `workflow_scheduled` is needed for `contract.notice_due` workflows and for renewing / worked-out contracts |
| `tests/contract-notice.php` | 59 checks |

## Schema

```sql
-- contracts (all three schema places)
`term_type`            VARCHAR(8) NULL,       -- fixed | auto | open (NULL = fixed)
`renewal_months`       INT NULL,
`notice_amount`        INT NULL,
`notice_unit`          VARCHAR(8) NULL,       -- days | weeks | months
`notice_end_of`        VARCHAR(8) NULL,       -- month | quarter | year (NULL = any day)
`notice_date_override` TINYINT(1) NOT NULL DEFAULT 1,
`notice_decision`      VARCHAR(12) NULL,      -- renew | renegotiate | terminate
`notice_decided_by` INT NULL, `notice_decided_datetime` DATETIME NULL,
`notice_sent_date` DATE NULL, `notice_sent_by` INT NULL,

-- contract_notice_cycles: one row per term that ended and rolled forward (FK cascade)
```

**Why the date stays in `notice_date`.** About fifteen places read `contracts.notice_date` - Watchtower's notice count, the list's `?notice=N`, the REST API's notice filter, MCP, people and asset pages, previews, a task's default due date. Storing the worked-out date there means all of them follow with no change. **Why `notice_date_override` defaults to 1**: every contract that existed before this has a typed date, and "set by hand" means it is never recomputed - nothing moves on upgrade. A caller that sends only `notice_date` (the REST API, an older client) gets `override = 1` too.

## The arithmetic

One function, `contractNoticeCalc($c, $today)`, used by the save, the preview, the trigger's payload and the daily pass - there is no JavaScript copy to drift.

**Months count back from the end of a month.** `DateTime::modify('-6 months')` on 31 December gives 1 July (it overflows 31 June). So:

```php
function contractNoticeShiftMonths(DateTimeImmutable $d, int $months): DateTimeImmutable
{
    $wasEnd = (int)$d->format('j') === (int)$d->format('t');
    $first = $d->modify('first day of this month')->modify(($months >= 0 ? '+' : '') . $months . ' months');
    $len = (int)$first->format('t');
    $day = $wasEnd ? $len : min((int)$d->format('j'), $len);
    return $first->setDate((int)$first->format('Y'), (int)$first->format('n'), $day);
}
```

A month-end stays a month-end (31 Mar - 1 = 28/29 Feb), any other day is clamped (30 May - 3 = 28 Feb).

**Renewing, and the day has gone:** the stored date is the next chance, a term later - the date someone can still act on:

```php
if ($term === 'auto' && $renew > 0 && $d < $now) {
    // Too late for this term: the next chance is at the end of a later one.
    for ($i = 0; $i < 400 && $d < $now; $i++) {
        $t = contractNoticeShiftMonths($t, $renew);
        if ($endOf !== null) $t = contractNoticePeriodEnd($t, $endOf);
        $d = contractNoticeShift($t, $amount, $unit, -1);
    }
    return $out($t, $d, true);
}
```

**Open-ended** walks the ends of months / quarters / years from today until one is still reachable. With no "ending at the end of", notice can be given any day: termination = today + notice and there is no deadline.

## The trigger: `contract.notice_due`

Copied from `ticket.waiting`: **the lead times are read from the workflows themselves** (`contractNoticeLeadTimes()` walks every active workflow's conditions for `notice.days_before`), on top of the same 90 / 30 / 7 / 1 as `contract.expiring`. Each (contract, lead time) fires once through `workflowEmitOnce()` with the **notice date as the fingerprint** - a moved deadline (a new end date, a roll-forward) is a new deadline and arms every lead time again. A contract that has passed several lead times at once fires only the latest; the earlier ones are recorded as done.

> **TRAP:** nothing at all - not even the catch-up rows - is recorded while no workflow listens. The defaults always exist, so without the early return the ledger would fill for every contract in its window, and switching a workflow on tomorrow would stay silent.

Never for a contract whose notice has been sent (`AND c.notice_sent_date IS NULL`): there is nothing left to remind anyone about.

**The decision task.** Create a task gained `due_date` (`{{notice.deadline}}`), and a task made from an event that carries `contract.id` is linked to it (`tasks.contract_id`, the column the contract page's own Task button uses) - so the task shows on the contract's Related Tasks.

## Roll-forward: `contractNoticeDailyPass()`

Part `contract_terms` of the `workflow_scheduled` job, run **before** `contract_notice` so the trigger sees the new cycle's deadline.

1. **Roll** every active `auto` contract past its end date, unless `terminate` + notice sent. The end date moves on by the renewal period (several at once if the job was off). One guarded UPDATE, so two overlapping runs roll once:
   ```php
   $u = $conn->prepare("UPDATE contracts SET $sets WHERE id = ? AND contract_end = ?");
   $u->execute([...$args, (int)$c['id'], $c['contract_end']]);
   if ($u->rowCount() !== 1) { $conn->rollBack(); continue; }   // another run rolled it
   ```
   The ended term goes to `contract_notice_cycles`; the decision and notice sent are cleared; a by-hand notice date moves on by the same months.
2. **Refresh** every worked-out notice date (open-ended contracts move on as days pass).

> **TRAP (found by the test):** the history row must store the ended term's **own** last day - not `notice_date`. Once that day has gone, the daily refresh already stored the *next* term's chance there, so the row showed next year's deadline against this year's term. It is worked out again "as from the start of time" (`contractNoticeCalc($c, '1970-01-01')`), which never jumps a term; a by-hand date is kept as typed.

## Design decisions

| Date | Decision | Options | Why | Who |
|---|---|---|---|---|
| 18 Dec 2026 | Roll-forward automatic, only for auto-renewing and not Terminate + sent | automatic / a button (closest to ITIL) | what the contract itself says will happen | @Dr4inder |
| 18 Dec 2026 | Anyone who can change contracts records the decision | owner only / anyone | the person on the case may not be the owner | @Dr4inder |
| 24 Dec 2026 | The worked-out date is stored in `notice_date`, override defaults to 1 | a new column | every reader follows; nothing moves on upgrade | me, house rule |
| 24 Dec 2026 | Lead times from the workflows' own conditions, plus 90/30/7/1 | a setting | nothing configured twice (the ticket.waiting pattern) | me |
| 24 Dec 2026 | Create a task gains a due date and links the contract | a new action | "a linked decision task" with the action people know | me |
| 24 Dec 2026 | Watchtower: a red line on the Contracts card, a switch on Contract statuses (on) | a new card | the card already counts notice dates; Contracts -> Settings has no general tab | me |
| 24 Dec 2026 | A renewing contract past its deadline stores the next chance | keep the passed date | it is the date someone can still act on; the passed one is in Earlier terms | me |
| 24 Dec 2026 | FreeITSM never sends a notice | an email action | a legal notice is a person's act; the request said so too | @Dr4inder, me |

## Tests

`tests/contract-notice.php` - see [Developer tests - Assets](Developer-Tests-Assets#testscontract-noticephp).
