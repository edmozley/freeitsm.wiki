# Notifications — Developer Guide

Why the bell is a subscriber rather than a new instrumentation layer, where the four noise rules are enforced, and the four bugs the build surfaced — three of which would have presented as "notifications just never arrive". The plain-language version is [Notifications](Notifications).

Asked for in [discussion #55](https://github.com/edmozley/freeitsm/discussions/55). Shipped in `bbd49c50`, deep-link fix in `75803509`.

---

## 1. 📁 The files involved

### 🟢 The feature

| File | Role |
|---|---|
| `includes/services/notifications.php` | `NotificationsService` — the write path and **all four noise rules** |
| `includes/notifications_router.php` | Event → recipient → display text |

### 🟠 Where it hooks in

| File | Role |
|---|---|
| `workflow/includes/engine.php` | One hook at the top of `dispatch()` — the single funnel |
| `api/tickets/bulk_update_tickets.php` | Wraps its loop in `duringBulk()` |
| `api/tickets/bulk_delete_tickets.php` | Same |

### 🔵 New events

| File | Role |
|---|---|
| `includes/services/tickets.php` | `createNote()` now dispatches `ticket.note_added` |
| `api/self-service/reply_ticket.php` | `ticket.reply_received`, source `portal` |
| `api/tickets/check_mailbox_email.php` | `ticket.reply_received`, source `email`, non-initial only |
| `includes/services/tasks.php` | `assignedDispatch()` fires `task.assigned` from **both** `createTask` and `updateTask` (GH #110) |

### ⚪ UI and API

| File | Role |
|---|---|
| `includes/waffle-menu.php` | `renderNotificationBell()` — on every module header; now just the analyst URLs |
| `includes/notification_bell.php` | `notificationBellRender()` — the bell's markup, **shared with the self-service portal** |
| `assets/js/notification-bell.js` · `assets/css/notification-bell.css` | the bell's behaviour and look, moved out of `waffle-menu.php` (#62) so the portal uses the same code |
| `api/self-service/notifications.php` | the portal's endpoint — the same three shapes |
| `api/notifications/get_notifications.php` | List, plus `?count_only=1` for the badge poll |
| `api/notifications/mark_read.php` | `{ids:[…]}` or `{all:true}` |
| `system/preferences/index.php` | Per-type switches |
| `lang/en/common.php` | `notifications.event.*` and `notifications.pref.*` |

### 🔴 Schema

| Table | Role |
|---|---|
| `notifications` | One row per thing an analyst is told, with `event_count` for coalescing and `read_datetime` (NULL = unread) |
| `portal_notifications` | The same, for self-service portal users (`user_id`). A sibling table, not a column: `notifications.analyst_id` is NOT NULL with a foreign key to `analysts` |

**Two bells, one service.** Every `NotificationsService` method takes an analyst id as before, or `NotificationsService::portalUser($userId)`; `who()` picks the table. The portal bell is used by [portal managers](Portal-Managers-Developer-Guide) (new team tickets). Per-type preferences (rule 4) are analyst-only.

---

## 2. 🧠 The bell is a SUBSCRIBER, not instrumentation

This is the decision that made a large-sounding feature small.

`WorkflowEngine::dispatch()` was already a system-wide event bus: **~32 event types fired from 48 call sites** across tickets, tasks, changes, problems, knowledge, assets, SLA, forms, service status and suppliers. Four of the six things Daniel asked for were already being announced.

So the bell hooks that one funnel and answers two questions per event:

```php
public static function dispatch(string $event, array $payload): void
{
    // Its own try/catch, and BEFORE the workflow loop, so neither can stop the
    // other: a broken workflow must not cost somebody their notification.
    try {
        require_once __DIR__ . '/../../includes/notifications_router.php';
        notificationsHandleEvent($event, $payload);
    } catch (Throwable $nEx) { … }

    try { /* existing workflow dispatch */ }
}
```

⚠️ **Adding a notification type should never mean editing call sites.** If the event already dispatches, add it to `NotificationsService::types()` and give it a case in the router. If it does not dispatch yet, add the dispatch — workflows gain the trigger too, which is the right trade either way.

---

## 3. 🧠 The noise rules, and where they live

All four are enforced inside `NotificationsService::notify()`, not at the call sites, so nothing can bypass them by accident.

### Rule 1 — never notify you about your own action

The single biggest source of noise. It needed something that did not exist: **no dispatch payload carried an actor.** The ticket payload has `owner_id`, `created_by`, `assigned_analyst_id` — nothing saying who made *this* change.

Rather than threading an actor through 48 call sites, it is resolved centrally from the session:

```php
function notificationsCurrentActor(): array
{
    $id   = isset($_SESSION['analyst_id']) ? (int)$_SESSION['analyst_id'] : 0;
    $name = isset($_SESSION['analyst_name']) ? (string)$_SESSION['analyst_name'] : '';
    return [$id, $name !== '' ? $name : null];
}
```

Two properties fall out of that, both wanted:

- A **web request** is caused by whoever is signed in. Correct.
- A **cron run** has no session, so the actor is nobody — which is why a system-generated SLA breach still reaches the assignee even though they own the ticket. Correct, and it would have been fiddly to special-case.

Safe after `session_start(['read_and_close' => true])`: the array stays in memory for the rest of the request even though the lock is gone.

### Rule 2 — bulk

⚠️ **Both bulk endpoints loop the service one record at a time, deliberately** (see the long comment at the top of `bulk_update_tickets.php`) so every record gets the same validation, audit and dispatch a single edit would. That also means fifty tickets fire fifty events.

```php
NotificationsService::duringBulk(function () use (…) {
    foreach ($ids as $rawId) { TicketsService::updateTicket(…); }
});
```

`duringBulk()` restores the previous state in a `finally`, so an exception mid-loop cannot leave suppression stuck on for the rest of the request.

### Rule 3 — coalesce

Keyed on the **object**, not the event type:

```sql
WHERE analyst_id = ? AND entity_type = ? AND entity_id = ?
  AND read_datetime IS NULL
  AND updated_datetime >= DATE_SUB(UTC_TIMESTAMP(), INTERVAL ? MINUTE)
```

That is the point: "this ticket moved three times" is one piece of news. Keying on event type would give three rows that happen to be about one ticket, which is the thing being avoided.

The row keeps the **most recent** event type and body, so an assignment followed by a reply shows the reply.

### Rule 4 — per-type defaults

`NotificationsService::types()` is the single registry: the type list, its default, and its entity kind. The Preferences page renders from it, so adding a type there adds the switch. Overrides are one JSON row in `user_preferences`, because this is read on every event written and one row keeps that to a single lookup.

---

## 4. 🐛 Four bugs, three of which looked like "nothing happened"

This is the part worth reading. Every one of these failed **silently** — the feature appeared to work and simply produced no notification.

### `I18n::t()` splits keys on every dot

The lang file had:

```php
'event' => [ 'ticket.assigned' => 'Assigned to you by {actor}', … ]
```

`I18n::t()` does `explode('.', $path)` over the **whole** key, so `notifications.event.ticket.assigned` looks for `event → ticket → assigned`. A literal `'ticket.assigned'` key at that level is unreachable.

The bell fell back to showing a bare name — "Sarah Williams" with no indication of what she had done — and the reply notification, which has no actor, rendered a blank line. Only caught by looking at a screenshot.

⚠️ **Event types contain dots. Lang keys built from them must be NESTED**, never flat.

### `requester_email` is not a column on `tickets`

It lives on the user and reaches the payload through a join in `loadTicket()`. Both new dispatch sites selected it directly from `tickets`, which throws — and the throw landed in the dispatch's own `catch`, so the symptom was that replies never notified anyone. Both now `LEFT JOIN users`.

### The portal reply loaded only `id, subject`

So the payload had no `assigned_analyst_id`, the router found no recipient, and the single most-wanted notification in the whole feature reached nobody. The query is now widened, with a comment saying why those columns are there.

### The deep link used a parameter nothing reads

Three spellings exist in the codebase — `?ticket_id=`, `?id=` and `?ticket=` — and **`assets/js/inbox.js` reads exactly one of them**:

```js
const ticketId = urlParams.get('ticket_id');
if (ticketId) setTimeout(() => loadTicketById(ticketId), 500);
```

The wrong parameter still returns HTTP 200 with the inbox rendered. It looks like a working link right up until you notice the ticket never opened.

🔴 **Two other places in the codebase still use `tickets/?id=`** (`api/integrations/escalate_ticket.php`, `workflow/includes/engine.php`) and one uses `tickets/?ticket=` with a ticket *number* (`forms/approvals.php`). Those links do not open a ticket either. Not fixed here — noted so somebody can.

---

## 5. ⚠️ Verifying this feature

**Every failure mode looks identical to success.** A suppressed notification, a rejected one, a thrown-and-swallowed one and a correctly-quiet one all present as an empty table. So every rule needs a **positive control**, not just a negative one:

| Rule | Negative | Positive |
|---|---|---|
| Own action | Admin edits admin's ticket → 0 rows | Admin edits another analyst's ticket → 1 row |
| Bulk | Bulk of 3 → 0 rows | Same change made singly → 1 row |
| Coalesce | — | 3 changes → 1 row, `event_count = 3` |
| Type off | Type disabled → 0 rows | Type re-enabled → 1 row |

Forging a session to act as another analyst is the practical way to test rule 1. ⚠️ Include `analyst_name` — `ActorContext` and the router both read it, and its absence produces a notification with no actor rather than an obvious error.

---

## 6. Extending it

- **A new type on an existing event**: add to `types()`, add a case in the router's body/entity helpers, add the two lang keys (nested).
- **A new type on a new event**: add the `dispatch()` call, register the trigger in `availableTriggers()` and its payload fields — workflows benefit too — then `types()` and the two lang keys (nested — see the `I18n::t()` bug above). **Check the router before writing a case for it**: `notificationsRecipientFor()` and `notificationsEntityFor()` are written per *entity*, not per event, so a new verb on an entity that already has notifications usually needs **no router change at all**. `task.assigned` needed none.
- **A different recipient rule**: `notificationsRecipientFor()` is the only function that decides. A `ticket_watchers` table would change that one function and nothing else.

### ⚠️ A missing verb is invisible — check the whole set, not the registry

The registry can only be wrong about types that exist. It cannot tell you about an event **nobody ever dispatched**, and that is the failure mode that reached a user (GH #110): tasks announced `created`, `completed` and `deleted`, and assigning one announced nothing, for as long as tasks had existed. There was no broken code to find — the bell was subscribing correctly to a thing that was never published.

Before assuming an entity is covered, list what it actually dispatches and compare it against the equivalent entity:

```
grep -rn "dispatch('task\." --include=*.php .
grep -rn "dispatch('ticket\." --include=*.php .
```

**And check every write path for the verb, not just the obvious one.** `ticket.assigned` fires only on reassignment, because a ticket is normally raised unassigned and picked up afterwards. Copying that rule to tasks would have left the fix half-done: a task is usually handed out by *creating it with an assignee*, so the event has to fire from the create path too. The right question is not "where does the field change?" but **"which of these paths is how the thing actually happens?"** — and for tasks that is the one a ticket-shaped fix would skip.

### The quiet cases are part of the feature

A new notification type fails by being chatty, so decide up front what must **not** fire, and test those first — they are easier to get wrong and harder to notice. For `task.assigned`: re-saving with the same assignee, clearing the assignee, and editing any other field all stay silent, and self-assignment is filtered by **rule 1 in the router** rather than in the service. Keep that filtering in the router: a workflow may want the event even when the notification is suppressed, and a second copy of the rule in a service is how the two drift apart.

---

## 7. 🔴 Outstanding

- **War Room mentions are a separate widget.** `warroom_mentions` has no read/unread column, so folding it into the bell means giving it one. Daniel's "mentions of the user" bullet is really this.
- **No workflow action** to raise a notification from a rule — an admin cannot yet wire up an arbitrary one without code.
- **No browser notifications.** Requires a secure context; many installs are plain HTTP.
- **23 locales.** All new strings are English-only and fall back silently.
- Nothing prunes old read notifications. Worth a retention sweep before this has been running a year.

---

## Related pages

- [Notifications](Notifications) — the plain-language version
- [Workflows](Workflows) · [Workflow and Webhook Pitfalls](Workflow-and-Webhook-Pitfalls)
- [War Room — Developer Guide](War-Room-Developer-Guide)
