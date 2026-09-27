# Portal managers — developer guide

**Discussion [#62](https://github.com/edmozley/freeitsm/discussions/62), step 3 of 3 · Ships in 2.8.0 · User page: [Portal managers](Portal-Managers)**

Lets a self-service portal user read the tickets of the people they manage. Steps 1 and 2 ([confidential tickets](Confidential-Tickets-Developer-Guide), [ticket views](Ticket-Views-Developer-Guide)) exist so this one could ship safely. This page covers the one rule, where it's asked, and the screens that set it up.

---

## 🔴 The one rule

**Every portal endpoint that shows or changes a ticket asks `portalTicketAccess()` and nothing else.**

```php
$access = portalTicketAccess($conn, $userId, $ticketId);
if (!$access) { /* answer "not found" - never "forbidden" */ }
// $access['role']      'requester' | 'manager'
// $access['stub']      true = confidential, show that it exists and nothing more
// $access['can_reply'] / ['can_close']
```

An attachment, a document or a recording is a way into a ticket too. If one of them checked the requester on its own, a manager could read the ticket page but not its files, or - the dangerous way round - fetch the files of a confidential ticket they were only allowed a stub of. So they all ask the same function:

| Endpoint | Uses |
|---|---|
| `api/self-service/get_ticket_detail.php` | role, stub; records a manager's view; `seen_by` only for the requester |
| `api/self-service/get_attachment.php` · `api/self-service/get_document.php` · `api/self-service/get_recording.php` | refused for a stub. A document linked to several tickets is served if **any** of them is visible |
| `api/self-service/reply_ticket.php` | `can_reply` (a stub is never repliable) |
| `api/self-service/close_ticket.php` | `can_close`; audit says *Closed by manager* |
| `api/self-service/get_team_tickets.php` | the Team tickets list - **each row** goes through `portalTicketAccess()`, not a hand-written join |
| `api/self-service/mark_confidential.php` | **requester only**, deliberately. A manager must not be able to hide a ticket from other managers - or not - on the requester's behalf |

`api/self-service/upload_recording.php` stores a recording with no ticket; it's claimed by `api/self-service/reply_ticket.php`, which does the check.

**Privacy is measured against the ticket's requester**, not the viewer. A manager sees no more than the requester would: shared notes yes, internal notes no.

---

## The engine: `includes/managers.php`

| Function | What it's for |
|---|---|
| `managersSettings()` | the `managers_*` rows in `system_settings`, with defaults |
| `managersActive()` | switched on **and** every table present. **Fails closed** before Database Verification |
| `managerTeamUserIds($conn, $id)` | the people a manager can see. Memoised per request |
| `managerGrantMembers()` | the people one line refers to - used for grants **and** exclusions |
| `managerReachSql($conn, $m)` | 🔑 **the one definition of who a line can reach**: same company, not the manager, leavers per the setting. Returns `[$sql, $args]` on `users u` |
| `managerCompany()` | NULL company = the **Default** company |
| `portalTicketAccess()` | the rule above |
| `managerTeamPreviewIds()` | the team **as if managers were on**, for the admin screens. Puts the memo back afterwards |
| `managerLinesEditable()` | admin, or `edit_by = people_editors` |
| `managersResetMemo()` | clears the memo - tests and settings saves need it |

⚠️ **The memo lives in `$GLOBALS['managers_memo']`, not `static`.** A test that changes a setting halfway through, or a screen that saves settings and reads the result back, has to be able to clear it.

### How a team is worked out

1. Nothing if managers are off, not ready, or the manager has left.
2. Each **grant** adds its people, within `managerReachSql()`.
3. The **Manager field** adds direct reports, or the whole chain, when `managers_directory` is on. The chain walk is bounded (25 levels) with a visited set, because the database can't express "no cycles".
4. **Exclusions** remove their people last, over everything - the Manager field included.

### Companies

"Same company" means the manager's company, where **NULL means Default**, and for the Default company people with no company count as its own. That's the convention for every company-owned row ([Multi-Tenancy Isolation](Multi-Tenancy-Isolation)), and it's what lets an install that never set up companies use managers with nothing extra to do (Ed: *"if you don't have companies set up you should NOT have to do something extra to make managers work"*). A manager in a real client company still never reaches unfiled people.

`portalTicketAccess()` checks the **ticket's** company as well, because a ticket can be moved.

---

## Schema

`manager_grants` - one row per line or exclusion:

| Column | |
|---|---|
| `manager_user_id` | the manager (`users.id`) |
| `grant_type` | `everyone` · `user` · `group` · `department` · `reports` |
| `target_id` | the user or group id; 0 otherwise |
| `target_value` | the department name; `''` or `'all'` for `reports` |
| `is_exclusion` | 1 = exclusion. Only `user`, `group`, `department` can be exclusions |
| `created_by_analyst_id`, `created_datetime` | shown on the Manager access page. Written as `UTC_TIMESTAMP()` |

Settings: `managers_enabled`, `managers_directory`, `managers_directory_depth` (`direct`/`all`), `managers_leavers`, `managers_confidential` (`none`/`stub`/`all`), `managers_can_reply`, `managers_can_close`, `managers_edit_by` (`admins`/`people_editors`).

Groups are `knowledge_user_groups` - the shared people groups - with the same membership rule Knowledge and Training use (group active, membership not expired).

---

## The screens

### System → Managers

`system/managers/index.php` + `api/system/managers.php` (admins only).

- `?action=settings`, `save` (unknown values are **refused**, not coerced), `overview`.
- The overview is **paged (25) and searched on the server**. "Every manager" on a large directory is every line manager, and each row's count is several queries.
- `can_see` uses `managerTeamPreviewIds()`, so it's right before the switch is on.
- Warnings: `left`, and `empty_department` - judged through `managerReachSql()`, so a department with people only in *another* company still warns.
- ⚠️ `lines` is a **reserved word in MySQL 8**. The columns are `line_count` / `exclusion_count`.

### Manager access (full screen)

Ed: *"some people will work with large organisations … this should be full screen not in a modal."*

- `includes/manager_access_page.php` - one body, `managerAccessRender($managerId, $backUrl)`.
- `tickets/manager-access.php` and `asset-management/manager-access.php` - thin wrappers, each with its own module header. `?user_id=N`; `&from=system` sends Back to System → Managers.
- `api/tickets/manager_access.php`:
  - `get` - lines with head counts, the Manager-field count, the team (first 200 names) and its total.
  - `search` - `kind=user|group|department`, paged 25, **always inside `managerReachSql()`**, so the picker can only offer somebody the line could reach, and a department's count is what the manager would really get. Departments are grouped by `LOWER(TRIM())`, the way the engine matches.
  - `add` / `remove` - need `managerLinesEditable()`. A picked person is **re-checked against the same reach**; a scoped list is not a check. Adding a line twice is a no-op. Only one `reports` line at a time.
- Guard: Tickets **or** Assets, then `analystCanAccessUser()` on the manager. A refusal reads like a missing id.
- Strings are resolved server-side into the page (`tickets.manager_access.*`), because Assets pages don't export the tickets namespace.

### The person editor's Manager field

`includes/person_editor.php`. It used to be a `<select>` filled from `api/tickets/get_users.php` with **everybody** - a full download on every open, and thousands of options on a large organisation. It's now a type-ahead on `api/tickets/get_users.php?search=&limit=20` (already scoped to the analyst's companies).

🔴 **A manager the analyst can't see is still kept.** `api/tickets/get_person.php` returns `manager_name` **only** when `analystCanAccessUser()` allows it. No name means "somebody you can't see": the id is parked on `dataset.unresolved`, the box says so, and the key is **left out** of the save. The only way to change it is to choose somebody else. See [Contact details — Developer Guide](Contact-Details-Developer-Guide) §4.

### The portal

- `self-service/includes/header.php`: nav cap `is_manager` shows **Team tickets** only when `managerHasTeam()`.
- `self-service/tickets.php?view=team`: the list, a banner on each team ticket saying whose it is and what the manager may do, and stub rendering.
- `self-service/help.php`: a Team tickets section, drawn only for managers (same test as the tab).

---

## How it was tested

On `docker/proxy-test` (throwaway data), through the real endpoints:

- **Engine:** `tests/managers-engine.php` - 25 checks, all rolled back: grants, exclusions over the Manager field, chains, leavers both ways, the company rules (NULL = Default; a client-company manager never reaches unfiled people), fail-closed before Verification.
- **Portal:** a manager opened a team ticket, attachments, documents and recordings; a confidential ticket appeared as a stub and its files were refused; reply and close followed the settings; somebody outside the team got *not found* on every endpoint.
- **System → Managers:** save/load, bad values refused, search, paging, `can_see` with managers off, the department warning with a person in the other company (still warns) and in the same company (clears), `needs_verify` with the table hidden, non-admin refused.
- **Manager access:** search scoped (other company and the manager themselves never offered); adding a person from another company and the manager themselves refused; dedupe; one `reports` line; `edit_by` read-only vs editable for a non-admin; a company-restricted analyst refused a manager in another company. Remove and Add driven by clicking in headless Chrome.
- **Person editor:** type-ahead pick and save from both screens. The unresolved-manager guard on a **non-directory** person (Emma): kept with the guard; **wiped with the guard deliberately removed** - the negative control. ⚠️ A directory-owned person proves nothing here: their Manager field is never sent at all.

---

## Ideas noted, not built

- Confidential tickets and AI features; webhooks and Slack posts carrying the subject; a warning before linking a confidential ticket to an external tracker; telling a requester when a mailbox made their ticket confidential.
- An audit log of management-line changes beyond *who added it* (a removed line leaves no trace).

---

## See also

- [Portal managers](Portal-Managers) — the user-facing page
- [Confidential tickets — Developer Guide](Confidential-Tickets-Developer-Guide)
- [Ticket views — Developer Guide](Ticket-Views-Developer-Guide)
- [Contact details — Developer Guide](Contact-Details-Developer-Guide)
- [Multi-Tenancy Isolation](Multi-Tenancy-Isolation)
