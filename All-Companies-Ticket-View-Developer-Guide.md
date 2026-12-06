# 🛠️ All companies ticket view — Developer Guide

The under-the-hood work behind the consolidated ticket board, and the one shortcut that would have turned it into a data leak. Shipped as **#1554–#1558** in **1.5.0**.

The user-facing page is [One board across every company](All-Companies-Ticket-View).

---

## 1. ⭐ The reframing that made this tractable

FreeITSM already had **two separate company concepts**, and they were already correctly separated. That is the whole reason this was a contained change rather than a rewrite.

| | Answers | Type | Where |
|---|---|---|---|
| `ActorContext::companyScope` | What am I **allowed** to see? | `?array<int>` — `null` = all | `includes/service_context.php` |
| `getActiveTenantId()` | Which **one** am I looking at? | `int` | `includes/tenancy.php` |

The permission side was already multi-company, already enforced in the service layer, and already exercised by the REST API — which has always been able to return tickets across companies.

So this was never *"build cross-company tickets"*. It was **"let the VIEW say all, where the PERMISSION already can."**

---

## 2. 🔴 The shortcut that would have been a leak

The tempting implementation is to put a reserved value — `0`, or `-1` — in `$_SESSION['active_tenant_id']` to mean "all". **Do not.**

`getActiveTenantId()` is declared `: int`, and it is read by:

- **28** `ticketTenantFilter()` call sites
- **~61** files through `activeTenantFilter()`

Every one of them would have silently changed meaning at once — and the direction they would have failed in is **showing more than they should**.

So "all" is its **own session flag**:

```php
function isActiveTenantAll(PDO $conn): bool {
    if (!isMultiTenant($conn)) return false;
    return !empty($_SESSION['active_tenant_all']);
}
```

`getActiveTenantId()` is completely unchanged. It still answers "which one company am I working in" — which is what a **write** resolves against, and it has to keep naming a real company while the view is widened. Only readers that opt in widen. At first that was exactly one function; see §10 for the readers that have opted in since.

`setActiveTenantId()` clears the flag, so picking a company always leaves the combined view. Without that, choosing a school from the switcher would appear to do nothing.

---

## 3. 🔴 "All" is an explicit id list, never an absent filter

```php
if (!$forceSingle && isActiveTenantAll($conn)) {
    $ids = array_values(array_unique(array_map('intval',
        getAccessibleTenantIds($conn, $analystId))));

    // 🔴 FAIL CLOSED. An empty scope is an analyst with no companies —
    // not "everything" — and `IN ()` is not even valid SQL.
    if (!$ids) return [" AND 1 = 0", []];

    $placeholders = implode(',', array_fill(0, count($ids), '?'));
    if (in_array(getDefaultTenantId($conn), $ids, true)) {
        return [" AND ($col IN ($placeholders) OR $col IS NULL)", $ids];
    }
    return [" AND $col IN ($placeholders)", $ids];
}
```

Returning `['', []]` here would have been the one-line disaster: that is the value the function returns when **multi-tenancy is dormant**, so every caller would read it as "no filtering needed" and hand every company's tickets to everybody.

That is the same shape as an earlier live leak in the requester picker, where the *count* was scoped and the *list* was not.

**The NULL rule is preserved, not relaxed.** An unrouted ticket (`tenant_id IS NULL`) belongs to Default by convention, so it is included only when Default is actually in scope — exactly as the single-company branch has always done.

---

## 4. 🗑️ `$forceSingle`, and why deleting is different

`api/tickets/empty_trash.php` shares `ticketTenantFilter()` with every ticket **list**. Widening that filter for the consolidated view would have turned one button into a permanent deletion across every company at once.

```php
list($ttSql, $ttParams) = ticketTenantFilter($conn, $analystId, 't', true);  // true = one company only
```

An explicit parameter, not a session toggle around the call. The first attempt flipped `setActiveTenantAll(false)` before the call and back afterwards — which happens to work, because these endpoints use `read_and_close` sessions so nothing persists, but relying on that is far too clever for a destructive path.

> **Reading wider is the point of a combined board. Deleting wider is not, and it cannot be undone.**

---

## 5. 🧩 The lookup lists stop being a property of the page

This was the largest single piece of work, and the one the requester's own list of worries correctly predicted.

Ticket types, origins, categories and resolution codes are per-company — the *"global default + the company's own + the company may hide a global"* model. Loaded **once for the active company**, as they always were, they are correct in every view **except** a combined board, where the page holds several companies' tickets at once.

The failure was not a leak. It was worse in a subtler way: the reading pane would have offered **School A's type list on School B's ticket, and let you save it**.

### The fix

In the combined view the three endpoints also return a map keyed by company id, and every picker resolves against the **ticket's** company:

```js
function listForTicket(byCompany, fallback, email) {
    if (!allCompaniesView || !byCompany) return fallback;
    const id = ticketCompanyId(email);
    if (id == null) return fallback;
    return byCompany[id] || byCompany[String(id)] || fallback;
}
```

### ⚠️ Resolved per company, never flattened

`getTenantConfigRowsByCompany()` calls `getTenantConfigRows()` once per company rather than building one union. That is not laziness — **a company can HIDE a global default**, so the same row belongs in one company's list and not another's. A flattened union would quietly re-offer what somebody deliberately hid.

### The switches travel too

Whether the category field appears at all is a per-company answer, so a board holding three schools' tickets can legitimately show it on one and not the next one down the list. `settings_by_company` carries that.

### What needed nothing

**Statuses, priorities and departments are install-wide** — no `tenant_id`, no `getTenantConfigRows()`. Checking that first cut the problem from five lookups to three.

---

## 6. ➕ Creating a ticket

The form asks which company, and `api/tickets/create_ticket.php` re-checks the answer:

```php
if (isActiveTenantAll($conn) && !empty($input['tenant_id'])) {
    $wanted = (int) $input['tenant_id'];
    if (!analystCanAccessTenant($conn, $analystId, $wanted)) {
        echo json_encode(['success' => false, 'error' => 'You do not have access to that company']);
        exit;
    }
    $tenantId = $wanted;
}
```

🔴 **A dropdown is not a check.** `tenant_id` arrives in a JSON body and can be any integer. Without this an analyst scoped to one school could file a ticket into another's queue — and it would look entirely legitimate once it landed. The same reasoning as the requester guard directly above it in that file.

### 6.1 No company sent - refused, or the only one (4.9.0, #218)

Shipped as changelog #2722 and #2723 (GitHub [#218](https://github.com/edmozley/freeitsm/issues/218) Part A slice 2). The spec is [Form fields design](Form-Fields-Design) section 2: *ask for the ticket Company only when the answer is not obvious*.

Before 4.9.0, a create from the all-companies view with **no** `tenant_id` kept `$tenantId = getActiveTenantId($conn, $analystId)` - the session's last company, or the first reachable one. The browser refused to send the form without a company, but that was the only thing in the way: any other caller of the endpoint got a ticket filed into whichever company the session happened to name. A guess, made silently, on a value that decides the ticket number, the mailbox and the SLA.

Now the branch after the `tenant_id` check handles the empty case:

```php
    } elseif (isActiveTenantAll($conn)) {
        // GH #218: none chosen in the all-companies view. Before, this fell back to
        // the active or first company - a guess the form alone was preventing. One
        // reachable company is not ambiguous and is used, said in so many words;
        // with several, the server refuses rather than guess.
        $reachable = array_map('intval', getAccessibleTenantIds($conn, $analystId));
        if (count($reachable) !== 1) {
            echo json_encode(['success' => false, 'error' => 'Choose which company this ticket is for.']);
            exit;
        }
        $tenantId = $reachable[0];
    }
```

| View | `tenant_id` in the body | Result |
|---|---|---|
| One company (not "All") | ignored | the active company, as always |
| All companies | a company the analyst can reach | that company |
| All companies | a company they cannot reach | *"You do not have access to that company"* |
| All companies | none, and they can reach exactly one | that one |
| All companies | none, and they can reach several (or none) | *"Choose which company this ticket is for."* |

`isActiveTenantAll()` is `false` on a single-company install, so none of this runs there. `count($reachable) !== 1` also covers an analyst who can reach **no** company - refused rather than given index `0` of an empty array.

The browser matches it. `openNewTicketModal()` only shows the company row when there is something to choose:

```js
        if (allCompaniesView && moveCompanies.length > 1) {
```

`moveCompanies` is the reachable list (`get_tenants.php?accessible=1`, loaded by `loadMoveCompanies()`). With one reachable company the row stays hidden, no `tenant_id` is sent, and the server uses that company. `createNewTicket()` still refuses to send when the row is shown and empty - but that only saves a round trip now; the server is the check.

### 6.2 The mailbox list follows the chosen company

The *Send replies from* picker used to list the **active** company's mailboxes whatever the form said, so a ticket filed for School B could be paired with School A's mailbox. `get_sendable_mailboxes.php` now takes the chosen company:

```php
    $tenantId  = getActiveTenantId($conn, $analystId);
    // GH #218: ?tenant_id= - the company chosen on New ticket in the all-companies
    // view, so the list follows the ticket's company, not the board's. Only a company
    // this analyst can reach; anything else keeps the active one.
    if (!empty($_GET['tenant_id']) && analystCanAccessTenant($conn, $analystId, (int)$_GET['tenant_id'])) {
        $tenantId = (int)$_GET['tenant_id'];
    }
```

An unreachable id is not an error - it falls back to the active company, so the parameter can never widen what the list shows. The query itself is unchanged: active, able to send, and either pinned to that company or shared intake (`tenant_id IS NULL`), pinned first.

```php
        $sql = "SELECT id, name, tenant_id
                  FROM target_mailboxes
                 WHERE is_active = 1 AND $canSend
                   AND (tenant_id = ? OR tenant_id IS NULL)
                 ORDER BY (tenant_id IS NULL), name";
```

In `inbox.js`, `loadNewTicketMailboxes()` sends the company only while the company row is shown, and drops a reply that has been overtaken:

```js
    const coRow = document.getElementById('newTicketCompanyRow');
    const coId = coRow && !coRow.hidden ? (document.getElementById('newTicketCompany').value || '') : '';
```

```js
        const r = await fetch(API_BASE + 'get_sendable_mailboxes.php' + (coId ? '?tenant_id=' + encodeURIComponent(coId) : ''), { credentials: 'same-origin' });
        if (coRow && !coRow.hidden && (document.getElementById('newTicketCompany').value || '') !== coId) return;   // the choice moved on meanwhile
```

The stale-reply check matters because the modal fires `loadNewTicketMailboxes()` as it opens and again when a company is chosen (including the pre-selection below, a moment later). Without it, a slow first reply could overwrite the second one's list.

`onNewTicketCompanyChange()` now refreshes everything that depends on the company - the types, the custom fields, the mailboxes and whether Department is asked:

```js
    loadNewTicketCustomFields();
    loadNewTicketMailboxes();   // GH #218: the mailboxes follow the chosen company too
    syncNewTicketDepartment();   // ...and whether Department is asked
```

The picker is not the check. `TicketsService::createTicket` refuses a mailbox that is pinned to another company, against the company the ticket is being created in:

```php
        if ($mailboxId !== null) {
            $mbStmt = $conn->prepare("SELECT tenant_id FROM target_mailboxes WHERE id = ? AND is_active = 1");
            $mbStmt->execute([$mailboxId]);
            $mb = $mbStmt->fetch(PDO::FETCH_ASSOC);
            $mbOk = (bool)$mb;
            if ($mb && isMultiTenant($conn)) {
                $mbOk = ($mb['tenant_id'] === null) || ((int)$mb['tenant_id'] === $tenantId);
            }
            if (!$mbOk) {
                throw new ServiceError('validation', 'invalid_field', 'The selected mailbox is not available for this company.');
            }
        }
```

So before this change, choosing School B with School A's mailbox still selected was refused at Create - correct, but the analyst had no way to pick a right one. Now the list offers only mailboxes that pass.

### 6.3 "My company for new tickets"

A per-analyst preference, `tickets_new_ticket_company`: a tenant id, or `''` for none. Default in `system/preferences/index.php`:

```php
    'tickets_new_ticket_company' => '',
```

The Preferences page only offers it to someone who can reach more than one company - nobody else would ever see the company row:

```php
                if (isset($_SESSION['analyst_id']) && isMultiTenant($conn)) {
                    $__reach = array_map('intval', getAccessibleTenantIds($conn, (int)$_SESSION['analyst_id']));
                    if (count($__reach) > 1) {
                        foreach (getAllTenants($conn, true) as $__t) if (in_array((int)$__t['id'], $__reach, true)) $ntCompanies[] = $__t;
                    }
                }
```

It saves on change through the page's `savePref()`, which posts to `api/system/set_user_preference.php`.

On New ticket, `openNewTicketModal()` calls `preselectNewTicketCompany(coSel)` after drawing the company row:

```js
async function preselectNewTicketCompany(coSel) {
    try {
        const d = await (await fetch(sharedApiBase() + 'system/get_user_preference.php?key=tickets_new_ticket_company')).json();
        const id = d && d.success ? String(d.value || '') : '';
        if (!id || coSel.value || !moveCompanies.some(c => String(c.id) === id)) return;
        coSel.value = id;
        onNewTicketCompanyChange();
    } catch (e) { /* nothing pre-selected - the analyst chooses */ }
}
```

- **A convenience, never an authority.** It pre-selects only a company still in `moveCompanies`, the analyst's reachable list. An analyst who has lost access to their saved company gets nothing chosen and picks - the stored value is not cleared, and if access comes back so does the pre-selection. Whatever ends up chosen, `create_ticket.php` checks it with `analystCanAccessTenant()`.
- **`coSel.value` already set wins.** The fetch is async; if the analyst picked a company before it returned, their choice stands.
- **Read on every opening**, not once at page load, so a change made in Preferences in another tab applies without a reload.
- The row stays on show either way, so the analyst can always change it.
- It goes through `onNewTicketCompanyChange()`, so the types, custom fields, mailboxes and Department box all follow, exactly as for a choice by hand.

### 6.4 Checking it

There are no automated tests for this slice; `tests/` has nothing that calls `create_ticket.php` without a company, `get_sendable_mailboxes.php?tenant_id=` or the preference. By hand, on a multi-company test install:

1. As an analyst who can reach several companies, in the all-companies view, POST to `api/tickets/create_ticket.php` with no `tenant_id`: *"Choose which company this ticket is for."*
2. Give an analyst exactly one company, switch them to the all-companies view, open New ticket: no company row, and the ticket lands in that company.
3. On New ticket, choose a company: the mailbox list and the company name beside *Send replies from* change to that company's. Call `get_sendable_mailboxes.php?tenant_id=` with a company the analyst cannot reach: the active company's list comes back.
4. Set *My company for new tickets* in System -> Preferences, open New ticket: it is chosen, with that company's types and mailboxes. Remove the analyst's access to it and reopen: nothing is chosen.

---

## 7. 📚 Knowledge and Ask AI

`KnowledgeViewer::forAnalyst()` resolved the active company and wrapped it in `scopeForOneCompany()`. On a combined board that would have answered a question about one school's ticket out of another school's articles, **silently**.

It now passes the full accessible list, reusing the array shape `forApiKey()` has always had — so it is not a new privilege, just the same set the switcher would have given one company at a time.

> 🔑 In Knowledge, `tenant_id IS NULL` means **shared with every company** — unlike tickets, where NULL means Default's. `includes/tenancy.php` carries a "READ THIS BEFORE SIMPLIFYING IT" warning about exactly that difference. An installation that keeps all its knowledge global is unaffected either way.

⚠️ `api/knowledge/ai_chat.php` still carries its **own copy** of the embedding and cosine code; only the visibility half was ever consolidated. Two retrieval paths, one shared scope.

---

## 8. 📬 What needed nothing (and why that was surprising)

The obvious worry is mail: *if you are viewing all companies, do all mailboxes need polling?*

**No — the poller was already company-blind.** `api/tickets/get_mailboxes.php` has no tenant filter at all, so the browser poll in `tickets/index.php` has always fetched every company's mailbox regardless of the active company.

That does surface a genuine, separate problem, which is **not** about multi-company at all:

- Mail only arrives while somebody has a browser open. Nobody in on a Sunday, no tickets.
- Every open browser runs the whole loop independently — five analysts is five times the IMAP/Graph traffic per minute against the same mailboxes.
- There is **no mail cron**. `cron/` has eight jobs and none of them touch mail.

Parked for a later release as its own feature. The framework to copy is `cron/sla_breach_check.php` — shared-secret `?token=` with per-IP lockout — plus `scripts/cron_token.php`.

**Outbound mail needed nothing either.** `getMailboxForTicket()` resolves from the ticket's own initial email (`ORDER BY is_initial DESC, received_datetime ASC`), never from session state, so a reply already follows the ticket.

---

## 9. ✅ How it was verified

A feature like this cannot be signed off on "it didn't error". Every *"cannot see X"* was paired with a **positive control** proving the thing still works.

| Check | Result |
|---|---|
| Restricted analyst (1 company of 4), combined view | **3 tickets of 117** |
| …and a positive control | They **do** see their own three |
| NULL rows for that analyst | Excluded — Default is not in their scope |
| Single-company views sum to the combined one | 105 + 2 + 3 + 2 = **112** exactly |
| Create into a company out of scope | Refused |
| Create into their own company | **Accepted** |
| `$forceSingle` on the destructive path | Binds exactly one id |
| `getActiveTenantId()` in combined view | Still returns a real company id |

The lookup-list fix was proved by giving **one** company a ticket type of its own, then opening two tickets from different companies **on the same screen**: the type appears on one and not the other.

⚠️ Note for future testing: `inbox.js` state lives in top-level `let`s, which are **not** properties of `window`. A harness reading `w.ticketTypesByCompany` gets `undefined` while the data is perfectly fine. Verify through the API or the DOM.

---

## 10. 📋 Deliberately out of scope

- `ticketTenantFilter()` widens, and since 2.6.0 so does **`activeTenantReadFilter()`** - the opt-in for other LIST READS. It shares one copy of the "All" predicate with the ticket filter (`allAccessibleTenantsFilter()`: an explicit id list, fail closed, NULL only when Default is in scope; since PR #537 it is `tenantIdsFilter()` over `getAccessibleTenantIds()`, the same predicate for any explicit company list). Opted in: `api/tickets/get_users.php` (Tickets → Users) and `api/tasks/list.php` (the Tasks board), the two a customer reported; since 5.4.0 ([#356](Issue-356-Assets-People-All-Companies)) also `AssetsService::people()`, `usersHoldingAssets()` and `assetsForUser()`. 🔴 **Reads only**: `activeTenantFilter()` is also used by updates, deletes and the task board reorder, which must keep acting on one company, so it is **not** widened. Board reorder under All companies therefore saves positions only for the last-selected company's tasks. The other ~70 calls have not been reviewed for opt-in; do them one at a time.
- The **asset list** does not widen yet: an existing asset's lookups come from the selected company. The rule that will let it widen, and the audit of every edit path, are on [Assets and All companies - design](Assets-and-All-Companies-Design).
- Bulk actions across companies are not specifically hardened beyond the per-ticket service rules that already apply.
- The mailbox cron (§8).

---

## See also

- [One board across every company](All-Companies-Ticket-View) — the user-facing page
- [Multi-Tenancy — Scope](Multi-Tenancy-Scope) · [Isolation](Multi-Tenancy-Isolation) · [Pitfalls](Multi-Tenancy-Pitfalls)
- [Ticket categories — Developer Guide](Ticket-Categories-Developer-Guide)
- [Department field settings - Developer Guide](Department-Field-Settings-Developer-Guide) - the per-company Department switch, which travels in `settings_by_company`
