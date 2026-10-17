# Module Access — Developer Guide

How to wire a **new module, page, or endpoint** into the module-access enforcement built in [Module Access Control](Module-Access-Control) Phase 3, so it respects who's allowed where *for free*. If you skip this, your new code is an open door — a restricted analyst can reach it by typing the URL.

This is the module-access twin of the "Adding a new System feature" checklist on [Admin Access Control](Admin-Access-Control); the two guards behave the same way and follow the same discipline.

> **The one rule to remember:** **every page and every endpoint** gets a guard - reads included. A read used by several modules gets `requireAnyModuleAccessJson([...])` naming all of them; only an endpoint that genuinely has no module (sign-in, your own account, a token feed, the bell on every page) stays open, and it goes on the allow-list in `tests/module-access-coverage.php` **with the reason**. That test fails on anything else.
>
> ⚠️ **Changed in 2.10.2.** Until then the rule was "guard writes, leave reads open", and it left 188 reads - ticket threads, contracts, asset lists, software API keys, decrypted settings - readable by any signed-in analyst whose team was never given the module. See [Restricted analysts could read other modules' data](Module-Access-Reads-Were-Open).

---

## The two guards

Both live in `includes/functions.php`, take only the module **key**, open their own DB connection, and **fail closed**. `'system'` is not a module key here — it defers to `is_admin` (see [Admin Access Control](Admin-Access-Control)); any unknown key is denied.

| Guard | Use on | Effect on a denied analyst |
|---|---|---|
| `requireModuleAccess('<key>')` | A module **page** | `302` redirect to the launcher (`?denied=<key>`) |
| `requireModuleAccessJson('<key>')` | A module **write API** | `403 { success:false, error:… }` and `exit` |

Both need `includes/functions.php` loaded first, and must run **before** any output (pages) or any DB write (APIs).

### Page — `requireModuleAccess()`

```php
session_start();
require_once '../config.php';
require_once '../includes/functions.php';   // <-- must be loaded
require_once '../includes/i18n.php';
// ... theme / timezone init ...

requireModuleAccess('assets');              // <-- before any HTML

$current_page = 'assets';
?>
<!DOCTYPE html> ...
```

### Write API — `requireModuleAccessJson()`

```php
session_start(['read_and_close' => true]);
require_once '../../config.php';
require_once '../../includes/functions.php'; // <-- must be loaded

if (!isset($_SESSION['analyst_id'])) { /* existing 401 auth check */ }
requireModuleAccessJson('assets');           // <-- right after auth, before writes
```

Note the include depth: pages are one level deep (`../includes/…`), API endpoints two (`../../includes/…`).

### Write guard for Read only — `requireModuleWriteJson()` (3.8.0)

A module in `MODULES_WITH_READ_ONLY` (`changes`, `forms`) can be granted **Read only** ([user guide](Module-Access-Control#read-only-380)). Every endpoint that **writes** in such a module adds a second guard, beside the access one, never instead of it:

```php
requireModuleAccessJson('changes');
requireModuleWriteJson('changes');   // 403, code read_only
```

The service behind it checks again (`assertCanWrite()` in `ChangesService` and `FormsService`), which also covers an API key acting as a read-only analyst. Read the level with `analystModuleLevel()` (`'full'` / `'read'`) or `analystCanWriteModule()`.

> 🔑 **TRAP: approving is not writing.** Voting on a change, deciding as its approver and deciding a form approval are decided by **identity** (a CAB row, `approver_id`), so a read-only approver can still approve. Those endpoints must **not** call `requireModuleWriteJson()`.

Before a module joins `MODULES_WITH_READ_ONLY`, every one of its write endpoints needs the guard - `tests/module-access-coverage.php` (section 4) fails otherwise.

---

## Module keys (and the key ≠ directory gotcha)

The **canonical list of module keys** is `getModuleRegistry()` in `includes/functions.php`. The guards, the summary screen, and the effective-access tool all iterate it. The key you pass to a guard **must** be one of these.

Several keys **don't match their directory** — pass the *key*, not the folder name:

| Key (pass this) | Page directory | API directory |
|---|---|---|
| `assets` | `asset-management/` | `api/assets/` |
| `changes` | `change-management/` | `api/change-management/` |
| `problems` | `problem-management/` | `api/problem-management/` |
| `wiki` | `system-wiki/` | `api/wiki/` |
| *(all others)* | same as key | `api/<key>/` |

---

## Adding a brand-new module

A module isn't "known" to access control until its key is in the registry. Wire these, in this order:

1. **Register the key** — add it to the `$keys` array in `getModuleRegistry()` (`includes/functions.php`). This is what makes it appear on **System → Modules**, in the effective-access tool, and gate correctly.
2. **Launcher entry** — add a `'<key>' => ['name' => t('common.modules.<key>.name'), 'path' => '<dir>/', 'icon' => '…']` row to `$modules` in `includes/waffle-menu.php`, **in the place it should appear by default**. That one row puts it in all four launchers - the waffle, the home page, Ctrl+K and the Files start menu - with the visibility check applied, and in every analyst's saved module order ([Display Order](Display-Order-Developer-Guide)).
3. **Landing-page card** — nothing to do since [#187](https://github.com/edmozley/freeitsm/issues/187): the root `index.php` draws its cards from `$modules` through `analystVisibleModules()`.
4. **Display name** — add `'<key>' => ['name' => '…', 'description' => '…']` under `modules` in every `lang/<locale>/common.php` (at least `en`).
5. **Page gate** — put `requireModuleAccess('<key>')` on **every** user-facing page in the module's directory (index + any sub-pages / help pages).
6. **API gate** — put `requireModuleAccessJson('<key>')` on **every endpoint** in `api/<dir>/`, reads included; a read other modules also call gets `requireAnyModuleAccessJson([...])` (see below).

Steps 1–4 make the module *visible and configurable*; steps 5–6 make it *enforced*. Do all six — visibility without enforcement is the exact hole Phase 3 closed.

---

## Adding a page to an existing module

One line: `requireModuleAccess('<moduleKey>')`, after `config.php` + `functions.php` load and before any HTML. If the page didn't already `require_once` `functions.php`, add it. That's it — the rest is inherited.

## Adding an endpoint to an existing module

Every endpoint gets a guard, right after its existing `analyst_id` auth check (add the `functions.php` require if missing). The only question is **which modules**, and the callers answer it:

| Who calls it | Guard |
|---|---|
| Only this module's pages | `requireModuleAccessJson('<moduleKey>')` |
| This module **and** others (an owner picker, a lookup used in three modules, a read the System screens use too) | `requireAnyModuleAccessJson(['<key>', '<other>', 'system'])` - every module whose pages call it |
| Only System (administrator) screens | `requireModuleAccessJson('system')` or `require_once admin_api_guard.php` - the same check (`'system'` resolves to `analystIsAdmin()`) |
| Everybody, from every page - the notification bell, global search, your own preferences, the company switcher | No module guard. Add it to `$EXEMPT` in `tests/module-access-coverage.php` with the reason, and make sure it does its **own** filtering (global search checks each result's module) |
| Something with no session at all - a token feed, a webhook, an API-key agent | No session guard is possible. It authenticates another way; exempt it with that reason |

> **Finding the callers:** most front-end code calls an endpoint by its bare name (`API_BASE + 'get_x.php'`), so grep the **file name**, then check which `API_BASE` each hit uses - `get.php`, `list.php` and `get_attachment.php` exist in a dozen folders. For a shared `assets/js/*.js` file, find which pages load it. In the 2.10.2 audit the module had to be worked out from the callers for every one of 188 reads; guessing from the folder name would have broken the Teams screen (it calls `api/tickets/`).

Endpoints that are **analyst-triggered UI actions but run through an engine/webhook/cron** (e.g. the workflow "test fire") still get the guard as long as they carry their own `analyst_id` session check — they're reached from the UI, not by the headless worker (the worker calls the engine PHP directly, not the HTTP endpoint).

---

## Gotchas

- **`functions.php` must be loaded**, or the guard is an undefined-function fatal. Most endpoints already require it; add it if not.
- **Order matters** — the page guard must run before any byte is sent (it uses `header()`), and the API guard before any write.
- **Fail closed** — both guards deny on any DB/exception. Don't wrap them in a `try` that swallows the exit.
- **Restricted analysts don't auto-inherit new modules.** A restricted analyst's access is a fixed list; when you ship a new module, all-access analysts get it immediately (their access is "all"), but restricted ones won't until an admin grants it on System → Modules. That's correct — new surface area shouldn't silently open to someone who was deliberately restricted.
- **`system` means administrator** — `'system'` is not a module an analyst is given; passing it resolves to `analystIsAdmin()`. Use it inside `requireAnyModuleAccessJson([...])` when the System screens share a read with a module, and for a System-only endpoint either it or `includes/admin_api_guard.php` - they are the same check. See [Admin Access Control](Admin-Access-Control).
- **Key, not directory** — pass `'assets'`, not `'asset-management'` (see the table above).

---

## Verifying your wiring

1. **Lint** everything you touched: `php -l <file>` — must be clean.
2. **Coverage test** — `php tests/module-access-coverage.php` fails on any endpoint with neither a guard nor a listed reason. Then confirm the module's pages carry one too:
   ```
   grep -rl "requireModuleAccess" <dir>/ api/<dir>/
   ```
3. **Live test with the effective-access tool** — on **System → Modules**, use the *Access level* panel to restrict a test analyst, then the *effective-access checker* to confirm your module shows ❌, and try to open its page/POST its write endpoint as that analyst — you should be bounced (`302`) / `403`. Then grant it and confirm access returns. This tool doubles as the verification harness for the whole feature.

---

## Related pages

- **[Module Access Control](Module-Access-Control)** — the model, resolver, most/least policy, and management screen this guide plugs into
- **[Admin Access Control](Admin-Access-Control)** — the `is_admin` System gate + the "guard the mutations, not the shared reads" discipline this mirrors
- **[Architecture](Architecture)**
