# Starters & leavers - Developer Guide

**Building a module out of other modules.** Starters & leavers (4.6.0) is deliberately small: it owns four tables and one service class, and everything else - the work, the kit, the account, the documents, the automation, the person's page - belongs to a module that already existed. This page is the worked example: what it reuses, how, the rules that make it safe, and the list of every place a new module has to be registered.

User guide: [Starters & leavers](Starters-and-Leavers).

---

## 1. What it owns, and what it does not

It owns only what nothing else holds - **who, which kind, which date, which template**:

| Table | Holds |
|---|---|
| `jml_templates` | A template: kind (`starter` / `mover` / `leaver`), name, on/off. |
| `jml_template_steps` | Its steps: title, team, analyst, `due_offset_days`, `checklist_template_id`, order. |
| `jml_cases` | A case: kind, the person (`user_id`, or a name and email for a starter not in Users yet), `effective_date`, status, owner, template, **`parent_task_id`**, company. |
| `jml_audit` | The case's history. |

Everything else is borrowed:

| Need | Owned by | Reached through |
|---|---|---|
| The work, who does it, when it is due | Tasks | `TasksService::saveTask` - one parent task per case, a subtask per step |
| Progress | Tasks | **read** from the subtasks' statuses (`task_statuses.is_closed`), never stored |
| A checklist on a step | Checklists | `ChecklistsService::attachTemplateToTask` |
| Issuing and recovering kit | Assets | `AssetsService::assignUser` / `unassignUser` (custody, history, `asset.assigned` events) |
| Retiring recovered kit | Assets | `AssetsService::updateFields(['asset_status_id' => ...])` - a status ticked Retired retires it |
| What the person holds | Assets | `AssetsService::assetsForUser` |
| Finding a person | Assets | `AssetsService::people` (already scoped by company) |
| Finding an asset to issue | Assets | the asset list's own endpoint, `api/assets/get_assets.php?search=` |
| The handover form | Assets | `asset-management/handover.php?user_id=` |
| Switching a leaver off | Users | `userActiveSets(false)` in `includes/users.php` - extracted from the person screen so both make the identical change |
| Documents on a case | Documents | one entry in the `includes/documents.php` registry + `FreeITSMDocuments.mount()` |
| Automation | Workflows | `WorkflowEngine::dispatch('jml.case_created' / 'jml.case_completed')` |
| The person's page | People | `StartersService::casesForPerson()`, rendered by `pplSectionStarters()` |
| Links to anything | Deep links | `entityLink('task' / 'person' / 'asset' / 'jml_case', $id)` |
| An analyst leaving | Analyst lifecycle | `analystReferenceRegistry()` + a `starters` live group moved by `StartersService::setOwner()` |

The result: no task table, no custody table, no notification code, no file storage, no email sending. Each of those already has its rules - company scope, permissions, history, events - and they all still apply, because the module goes through the front door every time.

## 2. The service: `includes/starters/service.php`

`final class StartersService`, plus two enums (`JmlKind`, `JmlStatus`). Pages and endpoints are thin: they authorise and call it.

### Opening a case - `createCase()`

1. Validate the kind and date; resolve the person (`analystCanAccessUser` first - out of reach reads as "not found").
2. Insert the `jml_cases` row **first**.
3. `TasksService::saveTask` for the parent task (due on the date), then store its id as `parent_task_id`.
4. For each template step: `saveTask` a subtask (`parent_task_id`, team, analyst, due = date + offset), then `attachTemplateToTask` if it has a checklist.
5. `WorkflowEngine::dispatch('jml.case_created', ...)`.

> 🔑 **No outer transaction, on purpose.** `saveTask` and the checklist service fire their own workflow events as they go. Wrapping them in a transaction would let a workflow act on a task that is then rolled back. Writing the case row first means a failure part-way leaves a case that says what it has - never tasks that belong to nothing. A step that fails is written to the case's history and returned in `$warnings`; the rest still go in, and the case id is still returned so nobody opens it twice.

### Progress is read, not stored

`getCase()` lists the parent task's subtasks with their status; `listCases()` and `casesForPerson()` count them in the same query:

```sql
(SELECT COUNT(*) FROM tasks s WHERE s.parent_task_id = c.parent_task_id) AS steps_total,
(SELECT COUNT(*) FROM tasks s JOIN task_statuses ss ON ss.id = s.status_id
  WHERE s.parent_task_id = c.parent_task_id AND ss.is_closed = 1) AS steps_done
```

A step closed on the Tasks board is ticked on the case with no code in between - there is no second copy to fall out of step. A subtask added by hand in Tasks counts too.

### Done never closes anybody's work

`setStatus()` changes the case only. A step still open is someone's job; closing it silently would hide that. The UI says how many are open before **Done**.

### Kit and the account

`issueKit()` / `recoverKit()` check `analystCanAccessAsset` (the custody methods do not check scope themselves) and then call Assets. `markLeft()` refuses a directory-managed person (`users.is_managed`) - the next sync would undo it - and otherwise runs `UPDATE users SET ` + `userActiveSets(false)`.

## 3. Endpoints: `api/starters/*.php`

Every endpoint starts with `includes/starters/api_bootstrap.php` (signed in, `requireModuleAccessJson('starters')`, JSON, `$conn`/`$ctx`/`$analystId`, schema ready), then one call into the service inside `startersApiRun()`, which turns a `ServiceError` into `{success:false, error}`. Writes call `startersApiRequirePost()`. The bootstrap is listed in `tests/module-access-coverage.php`'s guard pattern.

| Endpoint | Does |
|---|---|
| `list.php` | GET - cases, with progress |
| `get.php` | GET `?id=` - one case, with links from `entityLink()` (only for modules the analyst can open) |
| `create.php` | POST - open a case; returns `id` and `warnings` |
| `status.php` | POST - done / cancelled / open (cancel and reopen: owner or `starters.manage`) |
| `link_user.php` | POST - link a starter's case to their Users record |
| `kit.php` | POST - `issue` / `recover` (needs Assets too) |
| `mark_left.php` | POST - switch a leaver off |
| `lookups.php` | GET - templates, teams, analysts, checklist templates, asset statuses; `?people=` searches people |
| `templates.php` | GET - templates with steps; POST save/delete (needs `starters.templates`) |

## 4. Every place a module is registered

The checklist for the next module. Each is one line or one entry.

| Where | What |
|---|---|
| `includes/functions.php` `getModuleRegistry()` | the module key `starters` |
| `includes/waffle-menu.php` | name, path, icon |
| `includes/module-colors.php` | header colours |
| `assets/css/theme.css` | `--jml-accent` tokens, light and dark |
| `assets/css/inbox.css` | `.starters-header` in the header-nav selectors |
| `lang/en/common.php` | `modules.starters` name and description |
| `lang/en/starters.php` | the module's own strings |
| `database/freeitsm.sql`, `includes/db_verify_schema.php`, FKs in `api/system/db_verify.php` | the tables (indexes regenerated with `scripts/gen_db_verify_indexes.php`) |
| `includes/db_verify_modules.php` | `'jml_' => 'starters'` so Database Verification groups the tables under the module |
| `includes/capabilities.php` + `starters/settings/manifest.php` | `starters.manage`, `starters.templates` |
| `includes/entity_links.php` | `jml_case` → `starters/view.php?id=` |
| `workflow/includes/engine.php` | the two triggers, their fields, `'jml' => 'starters'` in TRIGGER_MODULES |
| `includes/workflow_tenancy.php` | `'jml_case' => ['jml_cases', 'default']` - a workflow's company |
| `includes/documents.php` | the `jml_case` registry entry (module, table, URL, title, scope) |
| `includes/people.php` + `people/includes/render.php` | the People section |
| `includes/analyst_lifecycle.php` | every column that points at an analyst, and the `starters` live group |
| `includes/feature_bingo.php` + `includes/feature_bingo/cards/starters.php` | the module and its cards |
| `tests/module-access-coverage.php` | the API bootstrap in the guard pattern |

Two tests catch a missed one: `tests/analyst-lifecycle.php` fails for an analyst column not in the map, and `tests/module-access-coverage.php` fails for an endpoint without the module guard.

## 5. Front end

Plain JS, no build. `assets/js/starters.js` is shared (`Jml.api`, the renderers, a type-ahead `searchBox`, the New case dialog `JmlNew`); `starters-list.js`, `starters-view.js` and `starters-settings.js` are one per page. The dialogs are the shared `.modal` from inbox.css; the confirmations are `showConfirm()`; the documents panel is `FreeITSMDocuments.mount(el, {parentType: 'jml_case', ...})`. CSRF is added to every request by `csrf.js`, which the waffle menu injects.

## 6. Tests

`tests/starters.php` (32 checks) - writes, so it needs both `FREEITSM_TEST_DATABASE` and `FREEITSM_BASE_URL` pointing at a throwaway install, and removes everything it makes. It checks that steps become subtasks due on the right days, that progress follows a step closed in Tasks, that kit goes through Assets custody and a Retired status retires it, that Left switches the person off (and is refused for a directory-managed one), that the People page lists the cases, and that a GET cannot change a case.

## 7. Not built yet

- The REST API (`/api/v1`) - cases are not exposed there yet.
- A Watchtower card and Report Pack blocks.
- Opening a case from a portal form (an HR request form).
- de/es and the other locales - the strings arrive through the i18n pipeline before the release.
