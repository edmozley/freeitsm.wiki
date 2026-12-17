# Canned Responses — Developer Guide

How reply templates work under the hood, and why the permission model is shaped the way it is. Shipped as **#909**.

The user-facing page is [Canned responses](Canned-Responses).

---

## 1. 📁 The files involved

Colour key: 🗄️ schema · ⚙️ shared logic · 🔌 API · 🖥️ UI · 🎨 assets · 🔐 permissions · 🌍 i18n · 📄 docs

| 🎨 | File | What it does |
|---|---|---|
| 🗄️ | `database/freeitsm.sql` | `CREATE TABLE ticket_reply_templates` — the two indexes and both FKs |
| 🗄️ | `includes/db_verify_schema.php` | the same table in `$schema`, so a grown install gains it on verification |
| 🗄️ | `includes/db_verify_indexes.php` | **generated** — `php scripts/gen_db_verify_indexes.php`, never hand-edited |
| ⚙️ | `includes/reply_templates.php` | **the whole brain.** Merge-code list, the escaping renderer, the visibility rule, the write-scope lookup |
| ⚙️ | `includes/template_email.php` | *reused, not modified* — `buildTicketMergeData()` supplies the merge values |
| ⚙️ | `includes/tenancy.php` | *reused* — `getTenantConfigRows()` resolves shared templates per company |
| 🔐 | `includes/capabilities.php` | `Cap::TICKETS_REPLY_TEMPLATES` |
| 🔐 | `tickets/settings/manifest.php` | the `reply-templates` tab entry — which is what *creates* the capability and its tab |
| 🔌 | `api/tickets/get_reply_templates.php` | list what this analyst may insert (`?all=1` includes inactive) |
| 🔌 | `api/tickets/save_reply_template.php` | create/update — **holds the escalation rule** |
| 🔌 | `api/tickets/delete_reply_template.php` | delete, with the same scope split |
| 🔌 | `api/tickets/render_reply_template.php` | resolve merge codes against a ticket — **the only place substitution happens** |
| 🖥️ | `tickets/settings/index.php` | the Reply templates tab, its TinyMCE modal, and the tab's JS |
| 🖥️ | `tickets/index.php` | the **Templates** button on the reply modal + the small "save as template" modal |
| 🎨 | `assets/js/inbox.js` | the picker: load, render, insert, save-personal, delete-personal |
| 🎨 | `assets/css/inbox.css` | `.reply-tpl-*` — the menu, its hover-revealed mini buttons |
| 🌍 | `lang/en/tickets.php` **+** `lang/pt-BR/tickets.php` | 44 keys, added in the **same commit** |
| 📄 | `CHANGELOG.local.md`, `README.md`, this wiki | logged as #909 |

### Where the logic actually lives

```
              includes/reply_templates.php
                        │
        ┌───────────────┼────────────────┐
        │               │                │
  settings tab     reply picker     render endpoint
  (shared only)    (both lists)     (merge + escape)
```

Three callers need the same two answers — *which templates may this analyst see?* and *what does this one say for this ticket?* — so both answers live in one file. Two copies of the visibility rule is the dangerous kind of duplication: nothing breaks when they drift, one of them just quietly shows an analyst somebody else's private templates.

---

## 2. 🗄️ The table, and its two different NULLs

```sql
CREATE TABLE ticket_reply_templates (
    id            INT NOT NULL AUTO_INCREMENT,
    name          VARCHAR(100) NOT NULL,
    body          LONGTEXT NOT NULL,
    analyst_id    INT NULL,        -- NULL = SHARED team template
    tenant_id     INT NULL,        -- NULL = global default (the CONFIG meaning)
    is_active     TINYINT(1) NOT NULL DEFAULT 1,
    display_order INT NOT NULL DEFAULT 0,
    ...
)
```

> ⚠️ **The trap.** Two nullable columns, two *different* meanings of `NULL`, in one row.
>
> - `analyst_id IS NULL` → shared with the team.
> - `tenant_id IS NULL` → a global default shared by every **company** — the *config-list* meaning used by `ticket_types`, **not** the scoped-data meaning used by `tickets` (where `NULL` means "unrouted").
>
> A global shared template is therefore **both** columns `NULL`, and a private one is `analyst_id = me`. The pair is never a wildcard: reads filter on both axes. See the [Multi-Tenancy Developer Guide](Multi-Tenancy-Developer-Guide) for why this codebase has three meanings of `NULL` and why you must read a table's own comment before scoping it.

Shared templates resolve through `getTenantConfigRows()` — the same "global default + per-company override, minus what this company hid" primitive as ticket types. Private templates are deliberately **never** tenant-filtered: it's one person's text and it follows them between companies.

---

## 3. 🔐 The permission model — the part worth reading

A settings tab equals a capability, everywhere in this app. That rule alone would have produced a broken feature.

**The problem.** If the Reply templates tab owns *all* templates, then an analyst's **own private** templates sit behind a settings permission — and most analysts don't have one. Personal canned responses, the half of the feature people use most, would have required an administrator to grant settings access to everyone.

**The resolution.** Split by *scope*, not by table:

| Scope | Where it's managed | What it needs |
|---|---|---|
| `shared` | Tickets → Settings → Reply templates | `Cap::TICKETS_REPLY_TEMPLATES` |
| `mine` | the reply window's own picker | nothing beyond Tickets module access |

Both live in one table and are served by one pair of endpoints. `save_reply_template.php` therefore contains **two different permission rules**, and the seam between them is where every interesting bug would be.

### 🔑 Check the capability against the scope being SAVED

```php
// Publishing to the team — or keeping something published there — is the settings
// action. Checked on the TARGET scope, so promotion is covered by the same line.
if ($scope === 'shared') {
    requireCapabilityJson(Cap::TICKETS_REPLY_TEMPLATES);
}
```

Not the scope the row *had* — the scope it's *becoming*. Without that, every analyst could promote their own draft into the team list and the settings permission would mean nothing.

The mirror case matters just as much:

```php
if ($current === 'shared') {
    requireCapabilityJson(Cap::TICKETS_REPLY_TEMPLATES);
}
```

Editing something **already** shared is a settings action *even when the save is trying to demote it to private* — otherwise "make it mine" becomes a way to quietly delete a team template you had no permission to touch.

### Scope is read from the database, never from the request

`replyTemplateWriteScope()` returns `'shared'`, `'mine'`, or `null`, by looking the row up. A client that could name its own scope could delete anything. `null` covers both "no such template" and "somebody else's private one", and says the same thing for each — a different message would confirm the id exists.

There is deliberately **no branch that lets an administrator see other people's private templates**. Don't add one.

---

## 4. ⚙️ Merge codes: reuse the vocabulary, not the substitution

Templates use the **same `[merge_code]` placeholders as `ticket_email_templates`**, resolved from the same builder:

```php
$merge = buildTicketMergeData($conn, $ticketId);   // includes/template_email.php
```

An admin who has written one kind of template can write the other without relearning anything, and a merge code added there works here for free.

> 🔑 **But do not reuse `resolveMergeCodes()`.** It substitutes **raw**.

That's survivable for an outbound email whose only reader is the requester. It is **not** survivable here: a canned response is merged, dropped into the analyst's TinyMCE editor, and re-rendered in the inbox — and `requester_name` ultimately comes from the **From header of an email a stranger sent us**. A requester called `<img src=x onerror=…>` would be running script in the analyst's browser at the moment they try to answer them.

So `renderReplyTemplate()` escapes every **value** before merging:

```php
foreach ($merge as $code => $value) {
    // The template is trusted (an analyst authored it). The value is not.
    $safe = htmlspecialchars((string)$value, ENT_QUOTES, 'UTF-8');
    $body = str_replace("[$code]", $safe, $body);
}
```

**Template body = trusted. Substituted values = never.** That is the whole security model of this file, and it's the reason rendering happens server-side at all — the picker *could* have merged client-side from the ticket already loaded in the inbox, in fewer lines, but the escaping rule would then live in JavaScript where the next caller needs its own copy and eventually gets it wrong. See [safe-html](Email-Rendering-and-Images) for the same lesson learned the hard way on message bodies.

An unresolved code is left visible rather than blanked: a literal `[requester_first_name]` in a draft is obviously wrong to the analyst about to send it, whereas an empty gap reads as a finished sentence.

### On *not* sanitising the body

`sanitiseUserHtml()` is deliberately **not** applied to template bodies. It's the *customer* allow-list — it drops colours and styling, which is exactly the rich formatting a template exists for. And it would buy nothing: an analyst can already put arbitrary HTML in an outbound reply through `send_email.php`, so a template grants them no capability they lack. Revisit this the day template authoring reaches anyone who isn't staff.

---

## 5. 🔌 The endpoints

| Endpoint | Guard | Notes |
|---|---|---|
| `get_reply_templates.php` | module access | **No capability.** Inserting a canned response is the everyday job, like replying at all — gate it and you don't tighten anything, you just show most of the service desk an empty picker |
| `render_reply_template.php` | module access | Re-checks `analystCanAccessTicket()` **and** template visibility |
| `save_reply_template.php` | module access, **plus** the capability when `scope = shared` | See §3 |
| `delete_reply_template.php` | module access, **plus** the capability for shared rows | Scope from the DB |

> Capabilities guard **writes**, not reads — except a read returning credentials. Neither read here returns a secret, so both stop at [module access](Module-Access-Control). Both originally stopped at "is logged in", which **D005 caught**: these endpoints read a ticket's requester details through the merge codes, so an analyst whose only module is Calendar had no business calling them. Run `api/system/debug-tools/D005_endpoint_permissions.php` before any release.

`render_reply_template.php` re-resolves visibility through `replyTemplatesVisibleTo()` rather than a bare `SELECT … WHERE id = ?`:

```php
$visible = replyTemplatesVisibleTo($conn, $analystId, false);
foreach ($visible as $t) { if ((int)$t['id'] === $templateId) { $match = $t; break; } }
```

A by-id lookup here is exactly how somebody else's private template would leak, one guessed integer at a time.

---

## 6. 🖥️ The front end

Nothing clever, but two behaviours are deliberate.

**Insert at the cursor, never replace.** `emailEditor.insertContent(data.body)` — a canned response is usually the middle of a reply, and silently discarding something the analyst had already typed would be unforgivable.

**Re-fetch on every menu open.** The inbox stays open for a whole shift; a colleague may have added a shared template since page load.

| Function (`assets/js/inbox.js`) | Does |
|---|---|
| `loadReplyTemplatesForPicker(force)` | fetch + cache the two lists |
| `toggleReplyTemplateMenu(event)` | open/close; re-fetches on open |
| `renderReplyTemplateMenu()` | Team section, Mine section, then *Save draft as template* |
| `insertReplyTemplate(id)` | POSTs to the render endpoint, inserts the result |
| `openSaveReplyTemplateModal(mode, id)` | `'new'` or `'update'`; refuses an empty draft |
| `savePersonalReplyTemplate()` | always posts `scope: 'mine'` |
| `deleteMyReplyTemplate(id)` | confirm, delete, re-render |

The settings tab's own set (`loadReplyTemplates`, `renderReplyTemplates`, `openReplyTemplateModal`, `editReplyTemplate`, `deleteReplyTemplate`, `initReplyTemplateEditor`, `renderReplyTemplateMergeCodes`, `insertReplyTemplateMergeCode`) lives inline in `tickets/settings/index.php` and always posts `scope: 'shared'` — which the endpoint re-checks, because the client naming its own scope proves nothing.

Two front-end details that will bite if you copy this pattern:

- **The settings page had no TinyMCE.** Rich-text templates meant adding `assets/js/tinymce/tinymce.min.js` to `tickets/settings/index.php`; the email-template body next door is still a plain textarea with an edit/preview toggle.
- **Neither editor's content is visible to native form validation** — the real input is an iframe. Both forms validate the body in JS and skip `required`.

---

## 7. ✅ How this was verified

`php -l` proves nothing: a PHP fatal is served as **HTTP 200**, and a JS function can sit in a file that never parsed. What was actually done, and what to repeat:

1. **The upgrade path.** Ran `db_verify` on an install without the table and confirmed it reported *"Table created with 9 columns"* plus both restored indexes — not just that `freeitsm.sql` looked right.
2. **Every refusal paired with a positive control.** An analyst without the capability was refused on create-shared, promote-own-to-shared, edit-shared, and delete-shared — and then *succeeded* at editing their own. A refusal on its own can just mean the endpoint is broken.
3. **Cross-analyst blindness, both ways.** Confirmed the admin's picker does **not** list another analyst's private template, and vice versa.
4. **A real payload.** `users.display_name` was set to `<img src=x onerror=alert(1)>`, the template rendered, and the output checked for `&lt;img` — then the name was put back.
5. **Headless Chrome parse-check with a negative control.** Both pages were loaded in real Chrome and every new function's `typeof` reported, alongside a deliberately fake name that had to come back `undefined`. Grepping rendered HTML for function names would have proved nothing.
6. **D005** re-run, which found the Layer-1 gap in §5.

> One live-test gotcha worth knowing: sending an **em dash** through a Windows shell mangles the UTF-8, `json_decode()` correctly returns `null`, and the save fails with a confusing "Name is required". That was the harness, not the app — build such payloads with `json_encode()` into a file and `curl --data-binary @file`.

---

## 8. Extending it

- **Another channel.** The picker is on the email reply modal only. Portal, WhatsApp and web-chat replies would each need the button plus a call to the same render endpoint — the server side already works for any ticket.
- **New merge codes.** Add them to `buildTicketMergeData()` and they appear in both kinds of template; add the label to `replyTemplateMergeCodes()` to surface a chip in the editor.
- **Categories and usage counts** - unbuilt. Per-department templates shipped in 6.8.0 (section 9); categories would be a column plus a grouping in `renderReplyTemplateMenu()`, next to the department folding.
- **Seeded defaults on install** would mean rows in `freeitsm.sql`, and they'd need translating — the table stores one body per template, with no locale column.

---

## 9. 🏷️ Departments and suggestions (#565, #564 - 6.8.0)

Two requests from @bigtrodat, designed together on [Reply templates for departments - Design](Reply-Templates-For-Teams-Design) (the decisions table there says who chose what, and why). The user side is on [Canned responses](Canned-Responses#templates-for-a-department).

- **#565** - a shared template can be shown on *every ticket* (default) or on *tickets in chosen departments*. The picker puts the matching ones first and folds the rest under **Other departments**.
- **#564** - an analyst suggests one of their private templates for everyone; whoever holds `Cap::TICKETS_REPLY_TEMPLATES` accepts (editable) or declines (with a reason); both sides get a bell.

### Files

| 🎨 | File | What changed |
|---|---|---|
| 🗄️ | `database/freeitsm.sql`, `includes/db_verify_schema.php` | two new tables (below); indexes regenerated |
| 🗄️ | `api/system/db_verify.php` | composite primary key in `$primaryKeys` |
| ⚙️ | `includes/reply_templates.php` | `replyTemplateDeptLinksReady()`, `replyTemplateDepartmentMap()`, `replyTemplateCleanDepartmentIds()`, `replyTemplateSetDepartments()`, `replyTemplateTicketDepartment()`, `replyTemplateDepartmentList()`, `replyTemplateSharedTenantId()`; `replyTemplatesVisibleTo()` adds `department_ids` |
| ⚙️ | `includes/reply_template_suggestions.php` | **new** - suggest, list, accept, decline, the two bells |
| 🔌 | `api/tickets/reply_template_suggestions.php` | **new** - `GET ?view=pending\|decided`, `POST action=suggest\|accept\|decline` |
| 🔌 | `api/tickets/get_reply_templates.php` | `?ticket_id=`; answers `departments`, `ticket_department_id`, `departments_ready`, `suggestions_ready`, and `suggested` on Mine rows |
| 🔌 | `api/tickets/save_reply_template.php` | `department_ids`; the tenant rule moved to `replyTemplateSharedTenantId()` |
| 🔌 | `api/tickets/delete_reply_template.php` | removes the department links |
| 🔔 | `includes/services/notifications.php`, `includes/entity_links.php` | `reply_template.suggested` / `reply_template.decided`; links for `reply_template_suggestion` and `reply_template` |
| 🖥️ | `tickets/settings/index.php` | Shown on column + filter, the editor's Shown on field, Suggestions + Recently decided, the Decline window |
| 🖥️ | `tickets/index.php`, `assets/js/inbox.js`, `assets/css/inbox.css` | the folded group, the Suggest icon / Suggested label, the Suggest window |
| 🔐 | `includes/analyst_lifecycle.php` | `analyst_id` and `decided_by` on suggestions, kind `history` |
| 🌍 | `lang/en/tickets.php`, `lang/en/common.php` + 23 locales | 54 strings (kn, pa, te skipped - their Tickets file is partial) |
| ✅ | `tests/reply-template-departments.php` | 30 checks through the real endpoints |

### The tables

```sql
CREATE TABLE IF NOT EXISTS `ticket_reply_template_departments` (
    `template_id`       INT NOT NULL,
    `department_id`     INT NOT NULL,
    PRIMARY KEY (`template_id`, `department_id`),
    KEY `idx_reply_tpl_dept_department` (`department_id`),
    CONSTRAINT `fk_reply_tpl_dept_template` FOREIGN KEY (`template_id`) REFERENCES `ticket_reply_templates` (`id`) ON DELETE CASCADE,
    CONSTRAINT `fk_reply_tpl_dept_department` FOREIGN KEY (`department_id`) REFERENCES `departments` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE IF NOT EXISTS `ticket_reply_template_suggestions` (
    `id`                  INT NOT NULL AUTO_INCREMENT,
    `template_id`         INT NULL,
    `analyst_id`          INT NULL,
    `name`                VARCHAR(100) NOT NULL,
    `body`                LONGTEXT NOT NULL,
    `department_ids`      TEXT NULL,
    `note`                VARCHAR(500) NULL,
    `status`              VARCHAR(20) NOT NULL DEFAULT 'pending',
    `decided_by`          INT NULL,
    `decided_datetime`    DATETIME NULL,
    `decline_reason`      VARCHAR(500) NULL,
    `shared_template_id`  INT NULL,
    `created_datetime`    DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`id`),
    KEY `idx_reply_tpl_sugg_status` (`status`),
    KEY `idx_reply_tpl_sugg_template` (`template_id`),
    KEY `idx_reply_tpl_sugg_analyst` (`analyst_id`),
    CONSTRAINT `fk_reply_tpl_sugg_template` FOREIGN KEY (`template_id`) REFERENCES `ticket_reply_templates` (`id`) ON DELETE SET NULL,
    CONSTRAINT `fk_reply_tpl_sugg_analyst` FOREIGN KEY (`analyst_id`) REFERENCES `analysts` (`id`) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

A template with **no rows** in the link table is for every ticket - so on upgrade every existing template keeps doing exactly what it did. The composite key needs registering, or Database Verification builds `PRIMARY KEY (id)` and fails:

```php
    // GH #565: one row per shared reply template and department it is shown on.
    'ticket_reply_template_departments' => ['template_id', 'department_id'],
```

### Reading the departments - one extra query, not one per template

`replyTemplatesVisibleTo()` is still the single visibility rule; it now decorates each shared row:

```php
// GH #565: the departments each shared one is shown on ([] = every ticket).
$deptMap = replyTemplateDepartmentMap($conn, array_column($shared, 'id'));
foreach ($shared as &$row) {
    $row['scope'] = 'shared';
    $row['department_ids'] = $deptMap[(int)$row['id']] ?? [];
}
unset($row);
```

`replyTemplateDepartmentMap()` joins `departments`, so a link to a deleted department never counts:

```php
$stmt = $conn->prepare(
    "SELECT l.template_id, l.department_id
       FROM ticket_reply_template_departments l
       JOIN departments d ON d.id = l.department_id
      WHERE l.template_id IN ($in)
      ORDER BY l.template_id, l.department_id"
);
$stmt->execute($ids);
```

### The ticket's department - only for a ticket you may open

The picker sends `?ticket_id=`. The server answers the department only through `analystCanAccessTicket()`; anything else is `null`, which simply folds every department template away:

```php
function replyTemplateTicketDepartment(PDO $conn, int $analystId, int $ticketId): ?int {
    if ($ticketId <= 0) return null;
    try {
        if (!analystCanAccessTicket($conn, $analystId, $ticketId)) return null;
        $stmt = $conn->prepare('SELECT department_id FROM tickets WHERE id = ?');
        $stmt->execute([$ticketId]);
        $d = $stmt->fetchColumn();
        return ($d === false || $d === null) ? null : (int)$d;
    } catch (Throwable) {
        return null;
    }
}
```

### First or folded - in the picker, never on the server

```js
const ticketDept = replyTemplateMeta.ticket_department_id;
const forHere = tpl => !(tpl.department_ids || []).length || (ticketDept !== null && tpl.department_ids.includes(Number(ticketDept)));
const sharedHere  = shared.filter(forHere);
const sharedOther = shared.filter(tpl => !forHere(tpl));
```

> **TRAP:** this is about ORDER, not access. `render_reply_template.php` does not look at departments, and must not - a template under *Other departments* still has to insert. Hiding it server-side would quietly break the folded group (answer 3 on the design page: folded, never hidden).

### Saving - "left out" is not "every ticket"

```php
// GH #565: the departments it is shown on. Private templates have none (they
// follow their author), so making one private clears any it had.
if ($scope === 'mine') {
    replyTemplateSetDepartments($conn, $id, []);
} elseif (array_key_exists('department_ids', $data ?? [])) {
    replyTemplateSetDepartments($conn, $id, replyTemplateCleanDepartmentIds($conn, $data['department_ids']));
}
```

An older caller that never sends `department_ids` keeps the template's choice; `[]` means every ticket. A private template never has departments.

### Deleting - the foreign key is not there on upgraded installs

```php
// GH #565: its department links first - the foreign key that would cascade them
// exists on fresh installs only (Database Verification does not add it).
if (replyTemplateDeptLinksReady($conn)) {
    $conn->prepare("DELETE FROM ticket_reply_template_departments WHERE template_id = ?")->execute([$id]);
}
```

> **TRAP:** Database Verification creates tables and columns, **not foreign keys**. The `ON DELETE CASCADE` in `freeitsm.sql` only exists on fresh installs, so the delete endpoint removes the links itself.

### Suggestions

Who decides is the existing capability - no team lead (answer 2):

```php
function replyTplSuggestDeciders(PDO $conn): array {
    $who = [];
    foreach ($conn->query('SELECT id FROM analysts WHERE COALESCE(is_active, 1) = 1')->fetchAll(PDO::FETCH_COLUMN) as $aid) {
        if (analystHasCapability($conn, (int)$aid, Cap::TICKETS_REPLY_TEMPLATES)) $who[] = (int)$aid;
    }
    return $who;
}
```

Accept **claims** the row before it creates anything, inside a transaction, so two people pressing Accept at once make one template, not two:

```php
// Claim it first, so two deciders pressing Accept at once make ONE template.
$claim = $conn->prepare(
    "UPDATE ticket_reply_template_suggestions
        SET status = 'accepted', decided_by = ?, decided_datetime = UTC_TIMESTAMP()
      WHERE id = ? AND status = 'pending'"
);
$claim->execute([$deciderId, $id]);
if ($claim->rowCount() !== 1) throw new RuntimeException('already_decided');
```

The new shared template goes through the same company rule as a template typed in on the settings tab - now one function, called by both:

```php
function replyTemplateSharedTenantId(PDO $conn, int $analystId): ?int {
    $multi        = isMultiTenant($conn);
    $activeId     = getActiveTenantId($conn, $analystId);
    $isDefaultCtx = (!$multi || $activeId === getDefaultTenantId($conn));
    return $isDefaultCtx ? null : $activeId;
}
```

The suggestion keeps a **copy** of the name and wording, so the analyst can go on editing (or delete) their own; accepting never touches the private template (answer 4: kept).

### The two notification types

```php
'reply_template.suggested'   => ['default' => true,  'entity' => 'reply_template_suggestion'],
'reply_template.decided'     => ['default' => true,  'entity' => 'reply_template'],
```

`reply_template_suggestion` links to `tickets/settings/#reply-templates` (the deciders can open it); `reply_template` links to `tickets/` - the suggester may not be able to open the settings tab, but the new template is in their Templates menu. Both have `common.notifications.event.*` and `.pref.*` labels in every complete language (`tests/notification-labels.php`).

### Tests

`tests/reply-template-departments.php` (run from the test install, with `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`): saving with and without departments, an unknown id dropped, the ticket's department, suggest only your own and only once while pending, the permission on list/accept, accept making a new template with the edited wording and keeping the private copy, a second Accept refused, decline with a reason, both bells, the department links gone on delete, and nothing left behind. **30 checks.**

---

## See also

- [Canned responses](Canned-Responses) — the analyst-facing page
- [Roles — Developer Guide](Roles-Developer-Guide) — how a manifest tab becomes a capability
- [Reply templates for departments - Design](Reply-Templates-For-Teams-Design) — the agreed shape and its decisions
- [Multi-Tenancy — Developer Guide](Multi-Tenancy-Developer-Guide) — the config-list scoping primitive
- [Database Verification — Developer Guide](Database-Verification-Developer-Guide) — `$schema`, the drift guard, generated indexes
- [Internationalisation](Internationalisation) — why the pt-BR twin ships in the same commit
