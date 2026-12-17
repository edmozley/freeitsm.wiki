# Replying and waiting - Developer Guide

How [Replying and waiting](Replying-And-Waiting) works: statuses that snooze (#562), and what happens after an analyst replies (#560). The decisions are on [Replying and waiting - Design](Replying-And-Waiting-Design). It is built on the snooze columns described in [Snoozing tickets - Developer Guide](Snoozing-Tickets-Developer-Guide) - read that first.

---

## 1. Files

| | File | What it does |
|---|---|---|
| 🗄️ | `database/freeitsm.sql`, `includes/db_verify_schema.php` | `ticket_statuses.snooze_mode`, `snooze_max_days`, `wake_status_id`; `departments.default_team_id` |
| ⚙️ | `includes/ticket_status_snooze.php` | **new** - `statusSnoozeReady()`, `statusSnoozeRule()`, `ticketStatusSnoozeAfterChange()`, `ticketStatusSnoozeOnCustomerReply()` |
| ⚙️ | `includes/ticket_after_reply.php` | **new** - `ticketReplySettings()`, `ticketAfterAnalystReply()` |
| ⚙️ | `includes/ticket_snooze.php` | `wakeSnoozedTicketOnCustomerReply()` also applies the status's *move it to* |
| ⚙️ | `includes/services/tickets.php`, `includes/ticket_reply.php`, `workflow/includes/engine.php` | the three status-change paths call `ticketStatusSnoozeAfterChange()` |
| ⚙️ | `workflow/includes/engine.php` | trigger `ticket.analyst_replied`; actions `assign_ticket_replier`, `assign_ticket_department_team`, `snooze_ticket` |
| 🔌 | `api/tickets/send_email.php`, `api/messaging/send_message.php` | call `ticketAfterAnalystReply()`; accept `send_and_wait` |
| 🔌 | `api/tickets/save_ticket_status.php`, `get_ticket_statuses.php`, `save_department.php`, `get_departments.php` | the new columns, each guarded |
| 🖥️ | `tickets/settings/index.php`, `tickets/settings/manifest.php` | the status editor's snooze rows, the department's Default team, the two General settings |
| 🖥️ | `tickets/index.php`, `assets/js/inbox.js` | `window.SEND_AND_WAIT`, `syncSendAndWaitButton()`, the second button in the email and chat composers |
| 📖 | `tickets/help.php` | *Replying and waiting* |
| ✅ | `tests/replying-and-waiting.php` | 26 checks |

## 2. The schema

```sql
    -- GH #562: a ticket entering this status is snoozed. 'none' (default) | 'until_reply'.
    -- snooze_max_days: wake after this many days at most (NULL = only when the requester
    -- replies). wake_status_id: the status it moves to when the requester replies (NULL = leave it).
    `snooze_mode`       VARCHAR(20) NOT NULL DEFAULT 'none',
    `snooze_max_days`   INT NULL,
    `wake_status_id`    INT NULL,
```

`snooze_mode` is a word, not a tick, so a later mode (say *for N days whatever happens*) is a new value rather than a second column. Every read goes through `statusSnoozeReady()`, so the inbox and the settings work before Database Verification has added the columns.

Settings (`system_settings`): `tickets_reply_takes_ownership` (`'1'`, absent = off) and `tickets_send_and_wait_status_id` (a status id, empty = no second button). Both are in the General tab's `setting_keys` in `tickets/settings/manifest.php`, which is what lets the settings page save them.

## 3. One function for every status change

```php
function ticketStatusSnoozeAfterChange(PDO $conn, int $ticketId, ?int $oldStatusId, ?int $newStatusId, int $actorId): void {
    if ($ticketId <= 0 || $oldStatusId === $newStatusId || !statusSnoozeReady($conn) || !snoozeSchemaReady($conn)) return;
    try {
        $old = statusSnoozeRule($conn, $oldStatusId);
        $new = statusSnoozeRule($conn, $newStatusId);
        if ($old) {
            wakeTicket($conn, $ticketId, $actorId ?: null, 'Woken: status changed from ' . $old['name']);
        }
        if ($new) {
            $days  = $new['max_days'] ?? STATUS_SNOOZE_NO_LIMIT_DAYS;
            $until = gmdate('Y-m-d H:i:s', time() + $days * 86400);
            snoozeTicket($conn, $ticketId, $actorId, $until,
                'Waiting for the requester (' . $new['name'] . ')' . ($new['max_days'] ? ', at most ' . $new['max_days'] . ' days' : ''));
        }
    } catch (Throwable $e) {
        error_log("ticketStatusSnoozeAfterChange failed for ticket $ticketId: " . $e->getMessage());
    }
}
```

The snooze itself is `snoozeTicket()` - the right-click code - so the Snoozed folder, the banner and the audit line come for free. With no limit, the ticket sleeps until `SNOOZE_MAX_DAYS` (two years): "asleep" is only ever `snoozed_until > now`, and a requester's reply wakes any snooze.

> **TRAP:** three places change a ticket's status and **all three** call it. Miss one and the status "sometimes" snoozes.

`TicketsService::updateTicket()` - the inbox, bulk actions, REST, assign; before the workflow dispatch so a workflow sees the result:

```php
// GH #562: entering a status that snoozes puts the ticket to sleep;
// leaving one wakes it. Before the dispatch, so a workflow sees the result.
require_once __DIR__ . '/../ticket_status_snooze.php';
ticketStatusSnoozeAfterChange($conn, $ticketId, $oldStatusId, $newStatusId, (int)($ctx->actorId));
```

The workflow action *Set ticket status*, which writes the status itself:

```php
// GH #562: the status may snooze (or leaving it wake) - the same rule as on screen.
require_once dirname(__DIR__, 2) . '/includes/ticket_status_snooze.php';
ticketStatusSnoozeAfterChange($conn, $ticketId, isset($curRow['status_id']) ? (int)$curRow['status_id'] : null, (int)$statusId, 0);
```

`reopenTicketForCustomerReply()`, which moves a closed ticket back to the default open status:

```php
// GH #562: the status it reopens into may snooze - the same rule as any status change.
require_once __DIR__ . '/ticket_status_snooze.php';
ticketStatusSnoozeAfterChange($conn, $ticketId, (int)$row['status_id'], (int)$openId, 0);
```

## 4. The requester replies

Every inbound door (email import, portal, web chat, messaging) already calls `wakeSnoozedTicketOnCustomerReply()`, so the *move it to* status goes there too:

```php
$woke = wakeTicket($conn, $ticketId, null, 'Woken by customer reply');
// GH #562: a status that snoozes may name the status to move to now that the
// requester has answered (Awaiting Response -> Open). Here, so all four doors get it.
require_once __DIR__ . '/ticket_status_snooze.php';
ticketStatusSnoozeOnCustomerReply($conn, $ticketId);
return $woke;
```

`ticketStatusSnoozeOnCustomerReply()` moves the ticket only when its current status snoozes and names a `wake_status_id` that is still active - one `UPDATE`, an audit line with no analyst, never throws (a customer's message must never fail because of it). The workflow trigger *The requester replies to a ticket* is unchanged, so a workflow can still decide something more particular (answer 5 on the design page).

## 5. Saving a status - a lastInsertId trap

```php
// TRAP: read the new id NOW - any later UPDATE resets lastInsertId() to 0 on MySQL.
$savedId = $id ? (int)$id : (int)$conn->lastInsertId();
```

> **TRAP:** on MySQL, `lastInsertId()` answers for the **last statement**. The snooze `UPDATE` added after the `INSERT` made it return 0, so the workflow event for a new status (`wf_emit`) would have carried id 0. The id is read straight after the `INSERT` now. (The same lesson as `save_department.php`'s comment.)

A closed status never snoozes, and a status cannot wake into itself - both cleared on save.

## 6. After an analyst replies

Both send endpoints call the helper once the message has gone:

```php
// GH #560: after a reply or forward from a ticket - ownership, "Send and set to
// <status>", and the "An analyst replied" workflow trigger. Never fails the send.
$after = null;
if ($ticketId && ($type === 'reply' || $type === 'forward')) {
    require_once __DIR__ . '/../../includes/ticket_after_reply.php';
    $after = ticketAfterAnalystReply($conn, (int)$ticketId, (int)$_SESSION['analyst_id'], $type, 'email', !empty($input['send_and_wait']));
}
```

Ownership - a reply only, and only when nobody is assigned:

```php
// 1. Ownership - a reply only: forwarding to a supplier is not taking the ticket on.
if ($settings['takes_ownership'] && $kind === 'reply') {
    try {
        $s = $conn->prepare('SELECT assigned_analyst_id FROM tickets WHERE id = ?');
        $s->execute([$ticketId]);
        $owner = $s->fetchColumn();
        if ($owner === null) {
            TicketsService::updateTicket($conn, $ctx, $ticketId, ['assigned_analyst_id' => $analystId], true);
            $done['owner_set'] = true;
        }
    } catch (Throwable $e) {
        error_log("ticketAfterAnalystReply: ownership on ticket $ticketId: " . $e->getMessage());
    }
}
```

*Send and set to* - the status comes from the **setting**, never from the request, so the button cannot be used to set an arbitrary (say, closed) status:

```php
// 2. Send and set to <status>. The status comes from the setting, never the request,
//    so the button cannot be used to set an arbitrary (say, closed) status.
if ($sendAndWait && $settings['send_and_wait_status_id']) {
    try {
        TicketsService::updateTicket($conn, $ctx, $ticketId, ['status_id' => $settings['send_and_wait_status_id']], true);
        $done['status_set'] = true;
    } catch (Throwable $e) {
        error_log("ticketAfterAnalystReply: status on ticket $ticketId: " . $e->getMessage());
    }
}
```

Both go through `TicketsService::updateTicket()`, so they are audited, notify, fire their own workflow events and - for the status - snooze through §3. Then `ticket.analyst_replied` is dispatched with `analyst_id`, `kind` (`reply` | `forward`) and `channel`.

## 7. The workflow actions

```php
    private static function action_assign_ticket_replier(array $args, array $payload): array
    {
        $analystId = (int)($payload['analyst_id'] ?? 0);
        if ($analystId <= 0) throw new Exception('No analyst replied in this run - use this action with the trigger "An analyst replied to a ticket".');
        return self::action_assign_ticket(['ticket_id' => $args['ticket_id'] ?? '{{ticket.id}}', 'analyst_id' => (string)$analystId], $payload);
    }
```

```php
    private static function action_assign_ticket_department_team(array $args, array $payload): array
    {
        $ticketId = self::argInt($args, 'ticket_id', $payload);
        if (!$ticketId) throw new Exception('ticket_id is required');
        $conn = connectToDatabase();
        self::assertRecordInRunCompany($conn, 'tickets', $ticketId, 'ticket');
        try {
            $s = $conn->prepare('SELECT d.default_team_id FROM tickets t JOIN departments d ON d.id = t.department_id WHERE t.id = ?');
            $s->execute([$ticketId]);
            $teamId = (int)$s->fetchColumn();
        } catch (Throwable) {
            $teamId = 0;   // before Database Verification: no default teams yet
        }
        if ($teamId <= 0) return ['ticket_id' => $ticketId, 'skipped' => 'The ticket\'s department has no default team'];
        return self::action_ticket_field(['ticket_id' => (string)$ticketId, 'team_id' => (string)$teamId], $payload, 'team_id', 'assigned_team_id', 'team');
    }
```

`snooze_ticket` calls `snoozeTicket()` with actor 0; a blank number of days means the snooze ceiling.

## 8. Tests

`tests/replying-and-waiting.php` (run from the test install with `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`) - 26 checks: the status saved through the real endpoint, a closed status refused, a save without the field keeping it, sleeping for the limit, waking and moving on a reply, waking on leaving the status, no limit, the workflow *set status* action; ownership off / forward / reply; plain Send vs *Send and set to*; a closed status turning the button off; the trigger offered; the three actions, including the "nobody replied" refusal and a department with no default team. ZZ rows removed in `finally`, settings put back.

## See also

- [Replying and waiting](Replying-And-Waiting) - the user page
- [Replying and waiting - Design](Replying-And-Waiting-Design) - the decisions
- [Snoozing tickets - Developer Guide](Snoozing-Tickets-Developer-Guide)
- [Workflows](Workflows)
