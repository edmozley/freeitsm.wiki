# 🛠️ Ticket categories — Developer Guide

How categories, the closure category and resolution codes are modelled, and the four rules the schema cannot enforce on its own. Shipped as **#1540–#1548** in **1.5.0**.

The user-facing page is [Ticket categories](Ticket-Categories).

---

## 1. 📁 The files involved

Colour key: 🗄️ schema · ⚙️ shared · 🔌 API · 🖥️ page · 🎨 CSS · 🌍 i18n · 📄 docs

| 🎨 | File | What it does |
|---|---|---|
| 🗄️ | `database/freeitsm.sql` | `ticket_categories`, `ticket_resolution_codes`, three columns on `tickets` |
| 🗄️ | `includes/db_verify_schema.php` | The same columns for an existing install. **Must agree with the SQL** — `dbVerifyColumnSelfCheck()` red-cards drift |
| 🗄️ | `api/system/db_verify.php` | The FK group, and the resolution-code seed (empty table only) |
| ⚙️ | `includes/ticket_categories.php` | **THE shared reader.** Paths, depth, roll-up, cycle detection, subtree depth |
| ⚙️ | `includes/tenant_settings.php` | The three on/off switches, per company over an install default |
| ⚙️ | `includes/services/tickets.php` | Create + update, the audit trail, and the type-change auto-clear |
| 🔌 | `api/tickets/get_ticket_classification.php` | Everything the feature needs in **one** call |
| 🔌 | `api/tickets/save_ticket_category.php` / `delete_ticket_category.php` | The category rules live here |
| 🔌 | `api/tickets/save_ticket_resolution_code.php` / `delete_ticket_resolution_code.php` | Flat list CRUD |
| 🔌 | `api/tickets/save_ticket_classification_settings.php` | The three switches |
| 🔌 | `api/tickets/get_ticket_widget_data.php` | Three new dashboard dimensions |
| 🔌 | `api/self-service/get_ticket_categories.php` | The portal's narrower list |
| 🖥️ | `tickets/settings/index.php` | The Categories tab + two dialogs |
| 🖥️ | `assets/js/inbox.js` | The three reading-pane fields |
| 🖥️ | `self-service/new-ticket.php` | The portal picker |
| 🎨 | `assets/css/inbox.css` | `.tc-*`, `.settings-table-select` |
| 🌍 | `lang/en/tickets.php`, `lang/en/self-service.php` | in the same commit |

---

## 2. 🌳 The one rule this exists to enforce

**A ticket stores the LEAF category id and nothing else.**

There is no `parent_category_id` on `tickets` and there must never be one. Every ancestor — the path on screen, the root used for roll-up, the ticket type a category belongs to — is **derived** from `parent_id` in `includes/ticket_categories.php`.

That is not tidiness. `tickets` already stores the assignee twice, in `assigned_analyst_id` and `owner_id`, and on a real installation **93 of 110 rows disagree with themselves**. Two columns holding one fact end up holding two different facts.

```sql
`category_id`         INT NULL,   -- what it was REPORTED as
`closure_category_id` INT NULL,   -- what it TURNED OUT to be (same tree)
`resolution_code_id`  INT NULL,   -- HOW it ended
```

All three are NULL on every existing ticket and **nothing is backfilled**. NULL means "never categorised", which readers render as *Not categorised* rather than guessing.

---

## 3. ⚠️ The four rules the schema cannot enforce

### 3.1 Depth, capped at 3

`TICKET_CATEGORY_MAX_DEPTH`. In code, not in the schema — an unbounded tree is unreportable, because nobody reads a chart with two hundred leaves and the roll-up has no level to stop at.

`ticketCategoryDepthUnder()` answers "what level would a new child of X sit at". On a re-parent, `ticketCategorySubtreeDepth()` is also needed: the category itself may fit under its new parent while its own children fall off the end.

### 3.2 The type link lives on the ROOT

`ticket_type_id` is only meaningful where `parent_id IS NULL`. A child inherits its root's, and `save_ticket_category.php` refuses one on a child. If a sub-category could name its own type, "Hardware → Printer" could be an Incident while "Hardware" was a Service request and neither answer would be wrong.

`categoryEffectiveTypeId()` in `includes/services/tickets.php` climbs to the root to answer it.

### 3.3 No cycles — and check for them FIRST

```php
// ⚠️ THE CYCLE CHECK COMES FIRST, before depth.
if ($id && ticketCategoryWouldCycle($conn, $id, $parentId)) { … }
$depth = ticketCategoryDepthUnder($conn, $parentId);
```

Dropping a category under its own descendant is **also** too deep, so a depth check placed first catches it — and then reports *"Categories can go 3 levels deep"* for what is actually a loop. Right refusal, wrong reason, and it sends whoever hits it to fix the wrong thing. Caught in testing; the order is load-bearing.

### 3.4 Sibling-name uniqueness

The unique key is `(tenant_id, parent_id, name)`, but **MySQL allows unlimited NULLs in a unique key** — two global roots with the same name both slip straight through it. The real rule is enforced in the save endpoint's clash query. The same split `ticket_types` has always lived with.

---

## 4. 📊 ONE category, and the evidence

Every ticket dashboard widget is a `COUNT(*)` over a **single** LEFT JOIN (`api/tickets/get_ticket_widget_data.php`). Join a many-to-many map in and a ticket with three categories counts three times: the slices stop summing to the ticket count and every *"X% of tickets were printing"* on the page is wrong.

Cross-cutting labels are what tags are for (`task_tags` / `task_tag_map` is the existing pattern). **Hard rule: tags filter and search, tags never reach the count-by charts.**

### The roll-up

```sql
COALESCE(croot.name, cmid.name, cleaf.name, 'Not categorised') AS label
  LEFT JOIN ticket_categories cleaf ON cleaf.id = t.category_id
  LEFT JOIN ticket_categories cmid  ON cmid.id  = cleaf.parent_id
  LEFT JOIN ticket_categories croot ON croot.id = cmid.parent_id
```

Two self-joins, and `COALESCE` picks the highest one that exists — so a level-1, level-2 and level-3 category all roll up to their top-level ancestor in one expression. Verified: three tickets at three different depths under one root all counted against that root, and the slices summed exactly to the ticket count.

> ⚠️ The empty label is **"Not categorised"**, not "Unknown". Unknown suggests the value is unreadable; these tickets simply predate the field. See the house rule on naming the case.

---

## 5. 🔁 The type-change auto-clear

Changing a ticket's type can orphan its category. `TicketsService::updateTicket()` clears it rather than leaving *"Incident / User onboarding"* sitting on the ticket, wrong and invisible until a report is read.

Three details matter:

1. An **explicit** category in the same request always wins — the cleanup only runs for fields the caller did not set itself.
2. A category with `effective_type_id === null` is offered whatever the type is, so it **survives**.
3. 🔴 **The audit entry is forced through even when `$writeAudit` is false.**

```php
foreach ($audits as $entry) {
    [$field, $old, $new] = $entry;
    if ($writeAudit || !empty($entry[3])) { … }   // [3] = forced
}
```

The ticket UI audits client-side, so the service normally stays quiet for it. That works because the UI knows what it asked for — but this clear is a change the **server** makes on its own. The client cannot log what it does not know happened, so without the force the field would empty itself with nothing in the trail to say why.

---

## 6. 🎚️ The three switches

Reuses `includes/tenant_settings.php` — per company, falling back to an install-wide default, falling back to the caller's. **Three new keys, not a new mechanism.** That file's own header says it was "built for ONE setting and expected to serve many".

Two deliberate differences from the time-tracking pair beside it:

- **One switch each, not the UI/API pair.** These are plain columns rather than a panel with its own endpoints, so a hidden field simply never gets set and the REST API returns null on its own. There is no endpoint to quietly empty out from under an integration.
- 🔴 **All three default to OFF**, where time tracking defaults to ON. An upgrade must not grow three empty dropdowns on everybody's ticket page before a single category exists.

The keys are declared as `setting_keys` on the Categories tab in `tickets/settings/manifest.php` and derived by `settingKeyOwners()` — **not** listed in the explicit block in `includes/settings_keys.php`, which is documented as System-only. That way the tab showing a setting and the capability guarding it are one declaration that cannot disagree.

---

## 6a. 🪜 A dropdown for each level (after 6.8.0, #549)

`ticket_category_picker` in `system_settings` - `list` (default, never saved) or `levels` - read by `ticketCategoryPickerMode()` in `includes/ticket_categories.php`, owned by the Categories tab (`setting_keys` in `tickets/settings/manifest.php`), saved on change like `workflow_category_match`. `get_ticket_classification.php` returns it as `category_picker`, the portal's `get_ticket_categories.php` as `picker`.

**The original `<select>` stays the one source of truth.** In `levels` mode the pages only *mark* their category selects - `data-cat-cascade` - and give every option its depth; `assets/js/category-cascade.js` does the rest:

```js
// inbox.js - categoryOptionsFor()
return `<option value="${c.id}" data-depth="${Number(c.depth || 1)}" ...>`;
// the reading pane's selects
<select ... id="categorySelect" onchange="assignCategory()"${ticketCategoryPicker === 'levels' ? ' data-cat-cascade' : ''}>
```

The helper hides the original, reads the tree from its options (they are already in tree order, so an option's parent is the nearest one above it a level up), and draws a dropdown per level beside it. A choice sets the original's value and fires **its** `change`:

```js
const value = s.value || (i > 0 ? (path[i - 1] ? path[i - 1].id : '') : '');
select.value = value;
select.dispatchEvent(new Event('change', { bubbles: true }));
```

so `assignCategory()` and the portal's submit save exactly as before. **"-"** on a lower level keeps the level above - the same as choosing that level in the long list.

TRAP: `refilterCategoriesForType()` rebuilds a select's options with `innerHTML` when the ticket type changes. The helper therefore watches the page with a `MutationObserver` and rebuilds the dropdowns whenever a marked select appears or its options change - attaching once would leave them stale.

Tests: `tests/ticket-category-picker.php` (12 checks: the setting, both endpoints over HTTP, the marking and the helper's write-back). The dropdowns were checked in a browser on prtest: three levels drawn, a choice moves the original's value, and the ticket saved the leaf.

### Design decisions (#549)

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 17 Dec 2026 | A setting, default one list | always cascade / setting | setting | opinions differ - a short list reads best as one; nothing changes on upgrade | me, house rule |
| 17 Dec 2026 | Install-wide, not per company | per company / install | install | it is how the field is drawn, not what it holds; one Categories-tab choice like the workflow match | me |
| 17 Dec 2026 | Keep the original select, enhance it | new field / enhance | enhance | one value, one save path; the ticket still stores the leaf only (§2) | me, house rule |

## 7. 🎨 Two UI notes worth keeping

**The real toggle classes are `toggle-switch` / `toggle-slider`.** There is no `.switch` / `.slider` rule anywhere in FreeITSM — the Time tracking tab had been shipping bare checkboxes because of it (fixed as #1547). Grep before assuming a class exists.

**Delegated handlers on icon buttons need `closest()`, not `classList`.** Swapping text buttons for inline `<svg>` broke every row action silently, because a click lands on the `<svg>` or its `<path>` and never on the button:

```js
if (e.target.closest('.tc-edit-cat')) openCategory(cat);   // not e.target.classList.contains
```

---

## 8. 🙋 The portal side

`api/self-service/get_ticket_categories.php` is deliberately narrower than the analyst endpoint in three ways: portal-visible only, active only (and a child whose *ancestor* is hidden goes with it), and **untied categories only** — the portal form has no ticket type field, so a category tied to one has no context there.

🔴 The posted id is **re-validated server-side** in `api/self-service/create_ticket.php` against that same list. A narrowed dropdown has never been a check; without it a hand-posted id would let a requester file against an internal-only category.

⚠️ The portal session key is **`ss_user_id`**, not `analyst_id` — and the portal and the analyst app share one session, which is how an earlier feature leaked an admin's own data into the portal.

---

## 9. ✅ How it was verified

- 30 unit-style assertions over `includes/ticket_categories.php`: paths, depth, inherited type, cycles, and that `activeOnly`/`portalOnly` drop a **child whose ancestor is filtered out** (otherwise it surfaces at the top level wearing a path that no longer resolves).
- Every guard exercised through the real endpoints: depth cap, type-on-child, cycle ordering, duplicate names, delete-with-children, and delete-when-used-**only**-as-a-closure-category.
- The roll-up proved to sum exactly to the ticket count.
- The reading pane driven in a real browser, confirming the fields stay hidden while the switches are off — the shipped default.

---

## See also

- [Ticket categories](Ticket-Categories) — the user-facing page
- [All companies ticket view — Developer Guide](All-Companies-Ticket-View-Developer-Guide) — why these lists become per-ticket on a consolidated board
- [Multi-Tenancy — Settings](Multi-Tenancy-Settings)
