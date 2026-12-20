# 🛠️ Mandatory fields - Developer Guide

How the mandatory-fields close gate is built, where it is enforced, and the traps that shaped it.

The user-facing page is [Mandatory fields](Mandatory-Fields). It is the third close gate, alongside unfinished tasks ([#83](https://github.com/edmozley/freeitsm/issues/83), warn only) and mandatory SOP steps ([Checklists & SOPs - Developer Guide](Checklists-and-SOPs-Developer-Guide) §5), and deliberately built the same way as the second.

---

## 1. 📁 The files involved

Colour key: ⚙️ shared · 🔌 API · 🖥️ page · 🌍 i18n · 🔐 permissions

| 🎨 | File | What it does |
|---|---|---|
| ⚙️ | `includes/services/mandatory_fields.php` | **The rule.** `MandatoryFieldsService`: the field registry, settings, `missing()`, `assertClosureAllowed()`, `afterClosure()` |
| ⚙️ | `includes/tenant_settings.php` | The four `SETTING_TICKET_MANDATORY_*` keys |
| ⚙️ | `includes/services/tickets.php` | The hook in `updateTicket()`, and `rowAfterUpdates()` |
| ⚙️ | `workflow/includes/engine.php` | The hook in `action_set_ticket_status()` - which does not use `updateTicket()` |
| ⚙️ | `includes/template_email.php` | `internalTicketEmail()` - shared with SLA alerts |
| ⚙️ | `includes/email_log.php` | The `closure_alert` route |
| 🔌 | `api/tickets/save_mandatory_fields_settings.php` | Saves the tab |
| 🔌 | `api/tickets/get_mandatory_fields_check.php` | "What would be empty if this closed now?" - for the inbox dialog |
| 🖥️ | `tickets/settings/index.php` | The tab |
| 🖥️ | `assets/js/inbox.js` | `assignStatus()` + `mandatoryFieldsCheck()` |
| 🔐 | `tickets/settings/manifest.php`, `includes/capabilities.php` | The tab, `Cap::TICKETS_MANDATORY_FIELDS` (sensitive), and the setting keys it owns |
| 🌍 | `lang/en/tickets.php` | `settings.mandatory.*`, `mandatory_close.*`, `help.settings.card_mandatory_*` |

No schema change: the settings live in `system_settings`.

---

## 2. ⚙️ The settings

| Key | Value | Default |
|---|---|---|
| `ticket_mandatory_fields` | comma-separated keys of `MandatoryFieldsService::FIELDS` | empty - nothing required |
| `ticket_mandatory_mode` | `warn` / `notify` / `block` | `warn` |
| `ticket_mandatory_notify` | comma-separated addresses, validated, de-duplicated, at most 10 | empty |
| `ticket_mandatory_record` | `1` / `0` | `1` |

All four are read through `tenantSetting()`, so a per-company override works on the reading side already. Only the tab is install-wide. Adding a company column means writing `tenant_settings` rows; nothing that reads them changes.

The save endpoint **refuses** an unknown field key or an invalid address rather than dropping it. A list that quietly saved as something other than what was typed is how an administrator comes to believe a rule is in force when it is not.

---

## 3. 🗂️ The field registry

```php
MandatoryFieldsService::FIELDS = [
    'priority'   => ['priority_id', 'Priority'],
    ...
    'owner'      => ['owner_id',    'Owner'],
    ...
];
```

Key → `tickets` column and the English label used in the note and the email. The tab and the inbox use `tickets.settings.mandatory.fields.<key>` instead.

> 🔴 **Owner, not analyst.** `tickets` stores the assigned person twice, as `assigned_analyst_id` and `owner_id`. `owner_id` is what the screen reads and calls **Owner**, and every writer sets both. Listing both would offer one field twice under two names. Do not add `assigned_analyst_id`.

"Empty" is `NULL` or `''`. For the two yes/no fields that means *unanswered*: `0` (No) is an answer and counts as filled in.

### Fields that cannot be filled are skipped

`fieldAvailable()`:

| Key | Skipped when |
|---|---|
| `category` / `closure_category` / `resolution_code` | the company's switch is off (`ticketCategoryOn()` and friends) |
| `team` | the install has no active teams - the inbox does not draw the picker |

Requiring a field the analyst has no way to fill would trap every ticket behind it. Add a row here if a new field ever gains its own switch.

---

## 4. 🚪 Where it is enforced

### `TicketsService::updateTicket()`

The inbox, bulk actions, assign/schedule and the v1 REST API all close tickets through it.

```php
// after every field has been resolved, BEFORE the UPDATE
$closing  = $newStatusId !== null && $newIsClosed && !$oldIsClosed;
$afterRow = self::rowAfterUpdates($current, $updates, $args);
...
if ($closing) {
    $emptyOnClose = MandatoryFieldsService::missing($conn, $closeTenant, $afterRow);
    MandatoryFieldsService::assertClosureAllowed($conn, $closeTenant, $emptyOnClose);   // may throw
}
// ... UPDATE ...
MandatoryFieldsService::afterClosure($conn, $ctx, $ticketId, $closeTenant, $emptyOnClose); // note + email
```

> 🔴 **Checked against the row AS IT WILL BE, not as it is.** Against the stored row, a request that sets the resolution code *and* closes the ticket would be refused over the field it is filling in. `rowAfterUpdates()` reads the values back out of the SET list, so it also sees what the service decides on its own: the category a type change clears, and `owner_id` written alongside the analyst. It skips values for fragments that are not plain `column = ?` while keeping the arguments aligned.

> 🔴 **Checked BEFORE the write**, as the checklist gate is. Checked after, a `block` install throws with the ticket already closed.

The company also comes from `$afterRow`, so a ticket moved to another company in the same save is judged by that company's rules.

`missing()` is computed once, before the write, and handed to `afterClosure()`. Recomputing afterwards would describe the ticket after the save, which for a close is the same thing today. It stops being the same the moment anything else is written in between.

### `WorkflowEngine::action_set_ticket_status()`

> 🔴 **This action writes `status_id` itself and never went through `updateTicket()`.** So until this change the SOP checklist gate did not apply to workflows either, although its help card said it did. Both gates are now called here, before and after the write, in the same order.

A workflow has no analyst, so it acts as `new ActorContext(0, null, 'workflow')`. `ticket_notes.analyst_id` is `NOT NULL` with a foreign key to `analysts`, so actor 0 cannot write there: both services write a **`Workflow Note`** entry to `ticket_audit` with a `NULL` analyst instead. That is where the engine's own *add note* action already writes.

Under `block` the action throws `ServiceError`. The engine records it as a failed run with the message.

### Not enforced

| Path | Why |
|---|---|
| `mergeTickets()` | closes the tickets merged away; refusing a merge over a ticket that is about to disappear helps nobody |
| `reopenTicketForCustomerReply()` | opens, never closes |
| Self-service | the portal cannot change a status |

---

## 5. 🖥️ The inbox dialog

**Every way of closing a ticket** calls `confirmCloseWithMandatoryFields(ticketIds)` first, which asks `get_mandatory_fields_check.php` and shows **Close with fields empty?** or **Fill these in first**:

| Path | Function |
|---|---|
| reading-pane status dropdown | `assignStatus()` |
| right-click → Status | `setStatusFromContext()` (a selection goes through `bulkSetField()`) |
| drag onto a closed status | `handleTicketDrop()` (several dragged go through `bulkSetField()`) |
| bulk action | `bulkSetField()`, whenever `fields.status` is a closed status |

> 🔴 **It first shipped wired to the dropdown alone** (#1715), and Ed closed a ticket from the right-click menu within minutes with no warning (#1721). The server still enforced the rule, so the close was recorded, but the analyst was never asked. **A new way of closing a ticket must call this helper**, and `isClosedStatusName()` is the test for whether a status change is a close.

The endpoint takes `ticket_id` or `ticket_ids` (up to 500; the inbox asks 100 at a time) and reports `mode` per ticket, because it resolves per company. For several tickets the dialog lists each with its empty fields. Where only some are refused it offers **Close the rest**: the server refuses the others and the bulk result names them. The inbox saves each field the moment it changes, so the stored ticket is what the close will be judged on.

> ⚠️ **If the question fails, the inbox says nothing and sends the close anyway.** The server enforces the rule again, so a failed check can never turn into a refusal nobody can clear. That is the same principle as the task warning: *"a warning that cannot be shown must not become a block that cannot be cleared."*

Any refused save now also puts the status dropdown back, so it never shows a status the ticket does not have.

---

## 5a. The Close button (#596)

A button that sets the status named in **Tickets → Settings → General** (`tickets_close_button_status_id`, read by `ticketCloseButton()` in `includes/ticket_close_button.php`, handed to the page as `window.TICKET_CLOSE_BUTTON`). It adds one thing to the close: the mandatory fields still empty are asked for first, in one window (`#quickCloseModal` in `tickets/index.php`). Nothing about the rule itself changes.

**Each field is a copy of its properties-panel control, saved through that control's own save function** - so a field filled in here is saved, audited and announced exactly as one changed in the panel:

```js
const QUICK_CLOSE_CONTROLS = {
    priority:         ['prioritySelect',        () => assignPriority()],
    ...
    resolution_code:  ['resolutionCodeSelect',  () => assignResolutionCode()],
    ...
};
```

A custom field required at close (`cf:<key>`) is found in the panel by `[data-tf-key]` and saved through `saveTicketCustomField(el)`. The requester and scheduled work are not a single box: they are listed with *Fill this in on the ticket*.

**Then the status is set through the dropdown's own path:**

```js
sel.value = cb.name;
await assignStatus();
```

`assignStatus()` runs `confirmCloseWithMandatoryFields()` (now satisfied), the checklist rules and the unfinished-task warning, and the server's `TicketsService::updateTicket()` checks again - so the button cannot skip any of them. A refused or cancelled close leaves the old status and the button stays.

**An open status** (Resolved) has no mandatory fields - they apply only on closing - so the button just sets it.

### Design decisions (2026-12-20, @bigtrodat's #596)

| Decision | Options | Chosen, and why | Who |
|---|---|---|---|
| Button on by default? | On / a setting, off | A setting, **off** - today's behaviour stays; a team that resolves before it closes (closest to ITIL: resolution and closure are separate steps) would not want a one-click Close | me (configurable where opinions differ) |
| Which status | Always "Closed" / any active status | Any active status - Resolved for the ITIL resolve-then-close teams, a closed status for the rest; the button takes that status's name when it is not a closed one | me |
| Where fields are filled | Send the analyst to the panel / the window | The window, with copies of the panel's own controls - Daniel's ask, and no second set of field rules | @bigtrodat |
| How the close is applied | A new endpoint / `assignStatus()` | `assignStatus()` - one path, so checklists, tasks and the server-side rule apply unchanged | me (reuse) |
| Confirm before closing when nothing is missing | Yes / no | No - one click was the ask, and a status change is undone from the same list | me |

## 6. 📧 The email

`internalTicketEmail($conn, $ticketId, $recipients, $subject, $html, $route)` in `includes/template_email.php` was lifted out of `sla_send_breach_email()`, which now calls it. It picks the ticket's mailbox (or the first active one), handles Graph, Gmail and SMTP, does not save to Sent Items, and logs every recipient under `$route`.

It tries **every** recipient and throws the first failure at the end. Previously the SLA sender stopped at the first failure, so one mistyped address hid the alert from everybody listed after it.

`afterClosure()` never throws: a failed note or email must not turn a close that happened into an error. Failures go to `error_log()` and, for email, the send log.

Tests can replace the transport with `MandatoryFieldsService::$mailer = fn($conn, $ticketId, $to, $subject, $html) => ...`.

---

## 7. 🔐 Permissions

`Cap::TICKETS_MANDATORY_FIELDS`, declared on the tab in `tickets/settings/manifest.php` with `'sensitive' => true`, because the tab sends ticket details to any address typed into it. The four keys are listed as that tab's `setting_keys`, so `settingKeyOwners()` derives their owner from the same declaration and `capSelfCheck()` would flag a mismatch.

The tab's JavaScript lives in its own IIFE with the checklist handler, **not** in the Categories block. That block returns early when the Categories tab is absent, which had left the checklist Save button dead for any role granted Checklists but not Categories.

---

## 8. 🔗 Related

- [Mandatory fields](Mandatory-Fields) - the user page
- [Checklists & SOPs - Developer Guide](Checklists-and-SOPs-Developer-Guide) - the other close gate
- [Ticket categories - Developer Guide](Ticket-Categories-Developer-Guide) - the per-company switches this respects
