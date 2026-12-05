# Problem Management - Developer Guide

How the Problem Management module is built underneath. User side: [Problem Management](Problem-Management). This page starts with the newest piece - what happens to the linked tickets when a problem is resolved ([#513](https://github.com/edmozley/freeitsm/issues/513)) - and will grow as the module does.

---

## 1. 📁 The files

| File | Role |
|---|---|
| `includes/services/problems.php` | `ProblemsService` - create/update/delete, notes, incident and change links, and (#513) `openLinkedTickets()`, `tellLinkedTickets()`, `closeLinkedTickets()` |
| `api/problem-management/*.php` | Thin UI adapters over the service: `get`, `save`, `link_ticket`, `unlink_ticket`, `close_linked_tickets` (#513)... |
| `api/v1/resources/problems.php` | The REST API, over the same service |
| `assets/js/problem-management.js` | The list, the detail view and its dialogs (`pmStillOpenBand()`, `pmOpenCloseTickets()`, `pmCloseTicketsGo()` for #513) |
| `problem-management/index.php` | The page, its modals (`#pmCloseModal`) and styles |
| `includes/services/notifications.php` | The `problem.resolved` type |
| `includes/services/tickets.php` | `updateTicket()` - every ticket close goes through it; the `send_close_email` switch (#513) |
| Tables | `problems`, `problem_statuses` (`is_closed`), `problem_priorities`, `problem_tickets`, `problem_notes`, `problem_audit`; the change link is `change_relations` |

## 2. ✅ A resolved problem and its linked tickets (#513)

*(After 5.19.0, asked for in [#513](https://github.com/edmozley/freeitsm/issues/513) by @Dr4inder.)*

The tickets waiting for a permanent fix are the ones nobody looks at again. So two things now happen when a problem is resolved: **the people working its open tickets are told**, and the problem page **offers** to close those tickets.

### "Resolved" = the move from an open status into a closed one

There is no special *Resolved* status: `problem_statuses.is_closed` decides, as it decides `closed_datetime`. `updateProblem()` already knew the old and new `is_closed`; the hook sits right after the audit rows are written:

```php
// GH #513: resolved (open -> closed) - tell the people working its open
// linked tickets, and say so on each ticket. Never blocks the save.
if ($statusChangedTo !== null && $newIsClosed && !$oldIsClosed) {
    try {
        self::tellLinkedTickets($conn, $ctx, $problemId, $current);
    } catch (Throwable $e) {
        error_log('Problem ' . $problemId . ' resolved: telling linked tickets failed: ' . $e->getMessage());
    }
}
```

So *Resolved → Closed* tells nobody (both closed), a save that only changes the title tells nobody, and reopening then resolving again tells them again - each is a new open → closed move. The REST API goes through the same `updateProblem()`, so a problem resolved through the API tells them too.

### Which tickets: `openLinkedTickets()`

```sql
SELECT t.id, t.ticket_number, t.subject, ts.name AS status,
       t.assigned_analyst_id, a.full_name AS assignee
  FROM problem_tickets pt
  JOIN tickets t ON t.id = pt.ticket_id
  JOIN ticket_statuses ts ON ts.id = t.status_id
  LEFT JOIN analysts a ON a.id = t.assigned_analyst_id
 WHERE pt.problem_id = ? AND t.deleted_datetime IS NULL AND ts.is_closed = 0
 ORDER BY t.created_datetime
```

With an `$analystId` it adds `ticketDepartmentScopeSql()` - the departments rule - so a person only ever sees the tickets they may see. `tellLinkedTickets()` calls it **without** one: telling the assignees is FreeITSM's doing, and the assignee can see their own ticket.

### Telling them: one bell per person, a line on every ticket

`tellLinkedTickets()` writes `TicketsService::auditWriteBy($conn, $ticketId, $ctx, 'Problem', null, 'PRB-00003 resolved')` on each open ticket, then groups the tickets by assignee and sends **one** `problem.resolved` notification per person, about the **problem** (`entity_type = 'problem'`, so the bell opens the problem, not one of five tickets):

```php
$id = NotificationsService::notify($conn, [
    'analyst_id'  => $analystId,
    'event_type'  => 'problem.resolved',
    'entity_type' => 'problem',
    'entity_id'   => $problemId,
    'entity_ref'  => $ref,
    'title'       => (string)$problem['title'],
    'body'        => count($theirs) === 1
        ? "Resolved. Your open ticket $refs is linked to it."
        : 'Resolved. ' . count($theirs) . " of your open tickets are linked to it: $refs.",
    'actor_id'    => $ctx->actorId,
    'actor_name'  => $ctx->actorName,
    'reason'      => 'assignee',
]);
```

The bell's own rules do the rest: never tell you about your own action (the person who resolved it is not told about their own ticket), the type can be switched off in Preferences (`default => true`), and coalescing merges it with anything else unread about that problem.

### Closing them: `closeLinkedTickets()`

The problem page shows *N linked tickets are still open* with **Close** only when the problem is in a closed status (`pmStillOpenBand()`), counting the tickets the analyst sees in the table. The dialog posts to `api/problem-management/close_linked_tickets.php` (needs **Problems and Tickets**). The service then:

1. refuses while the problem is still open, and refuses a ticket status that does not close;
2. re-reads `openLinkedTickets()` and touches only ids that are **in it** - ids from the browser are a wish list, so a ticket not linked, already closed or made up is ignored;
3. closes each through `TicketsService::updateTicket()`, catching `ServiceError` **per ticket**, then adds the internal note;
4. writes one problem audit row, *Linked tickets closed: N*.

```php
try {
    // Closing rules first, so a ticket that cannot close gets no stray note.
    TicketsService::updateTicket($conn, $ctx, $id, ['status_id' => $statusId, 'send_close_email' => $emailRequesters], true);
    if (trim($note) !== '') {
        TicketsService::createNote($conn, $ctx, $id, ['text' => $note, 'is_internal' => true]);
    }
    $closed[] = $id;
} catch (ServiceError $e) {
    $failed[] = ['id' => $id, 'ticket_number' => $open[$id]['ticket_number'], 'error' => $e->getMessage()];
}
```

🔑 **Why through `updateTicket()` and not one `UPDATE`:** closing a ticket is not a column write - it stamps `closed_datetime`, checks the mandatory fields at closing (block mode throws), the department rule, fires workflows, CSAT and the closing email. A ticket its rules refuse stays open and comes back in `failed[]` with the reason, which the dialog lists while closing the rest - the same contract as `bulk_update_tickets.php`.

### Leaving the requester out: `send_close_email`

The requesters did not ask about the problem, so emailing them is **off** in the dialog. `updateTicket()` sends the `ticket_closed` template and the CSAT survey on every close; it now skips both when - and only when - the caller says so explicitly:

```php
// TRAP: only an explicit false skips it - every other caller (the UI, bulk,
// the REST API, workflows) never sends the key, and must keep emailing.
$emailRequester = !(array_key_exists('send_close_email', $in) && $in['send_close_email'] === false);
if ($newIsClosed && !$oldIsClosed && $emailRequester) {
```

`PATCH /tickets/{id}` passes its JSON body straight into `updateTicket()`, so `api/v1/resources/tickets.php` **unsets** `send_close_email` first - it is FreeITSM's own switch, not an API field.

### Tests

`FREEITSM_TEST_DATABASE=<throwaway db> php tests/problem-resolved-tickets.php` - 18 checks through the real services, rolled back: one bell per assignee, none for the resolver, a history line on open linked tickets only, no second telling without a status move, the refusals, ids that are not open-and-linked ignored, a ticket the closing rules refuse (priority mandatory, block mode) left open and reported with no stray note, the internal note, the problem's audit row, and the REST API stripping `send_close_email`. **Not covered by the test:** that no email is sent - `sendTemplateEmail()` only sends when an install has a closing template; the skip is the `if` above.

| File | Change |
|---|---|
| 🔴 `includes/services/problems.php` | `openLinkedTickets()`, `tellLinkedTickets()`, `closeLinkedTickets()`; the hook in `updateProblem()` |
| 🔴 `includes/services/tickets.php` | `send_close_email` (explicit false only) |
| 🟡 `api/problem-management/close_linked_tickets.php` | New endpoint |
| 🟡 `api/problem-management/get.php` | Linked incidents carry `is_closed` |
| 🟡 `api/v1/resources/tickets.php` | Strips `send_close_email` |
| 🟡 `assets/js/problem-management.js`, `problem-management/index.php` | The band, the dialog, styles (`problem-management.js?v=25`) |
| 🟢 `includes/services/notifications.php`, `lang/en/common.php` | `problem.resolved` and its two labels |
| 🟢 `tests/problem-resolved-tickets.php` | 18 checks |

### Design decisions (#513, 5 December 2026)

The requester proposed each of these; I kept their suggestion unless noted.

| Decision | Options | Chosen, and why | Who |
|---|---|---|---|
| Who is told | The ticket's assignee; also the requester; also the ticket's team | **The assignee of each open linked ticket.** Closest to ITIL: problem management hands back to incident management, whose owner of the incident decides what the requester hears | Requester (@Dr4inder) |
| How often | One per ticket; one per problem per person | **One per problem per person** - five tickets, one bell | Requester |
| When | On Resolved only; on any open → closed move | **Any open → closed move** - statuses are each install's own, `is_closed` is what they mean | Requester |
| Close the tickets automatically | Yes; offer | **Offer.** Closest to ITIL: an incident is closed when the user's service is confirmed restored, which only the person working it knows | Requester |
| Email the requesters on that close | On; off; a setting | **Off, with a tick in the dialog** - the requester did not ask about the problem; the tick is there for teams that want it | Requester |
| A ticket that cannot close | Skip silently; stop the run; close the rest and list it | **Close the rest and list it with the reason** - the bulk-update contract | Requester, house rule |
| A setting to turn the bell off | Module setting; per person | **Per person, in Preferences** - it is each person's own noise. No module setting: telling the people working the tickets is not something a team needs to stop for everyone | Me |
| Workflow trigger "problem closed" | Now; later | **Later**, as the requester suggested - `problem.status_changed` already fires and can be filtered on the status | Requester |
