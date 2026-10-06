# 🛠️ Projects - Developer Guide

How the [Projects](Projects) module (3.2.0) is put together: the files, the one service every write goes through, why the schema is shaped the way it is, how a methodology works as a lens over one data model, how project tasks stay ordinary tasks, the link rules, and the traps found while building it. For the plain-language version see [Projects](Projects).

---

## 1. 📁 The files

Colour key: 🗄️ schema · ⚙️ rules · ✏️ write · 📖 read · 🔗 cross-module · 🖥️ UI

| 🎨 | File | What it does |
|---|---|---|
| 🗄️ | `database/freeitsm.sql`, `includes/db_verify_schema.php`, `includes/db_verify_indexes.php` | `projects`, `project_stages`, `project_audit`, the six link tables, and `tasks.project_id` / `tasks.project_stage_id` |
| 🗄️ | `api/system/db_verify.php` | the foreign keys (`$projectFks`) - names and rules match `database/freeitsm.sql` |
| ⚙️ | `includes/projects/methodologies.php` | the presets (`projectMethodologies()`), statuses, health values, palette, icon keys, and `projectsSchemaReady()` |
| ⚙️ | `includes/projects/links.php` | **every connection rule** (§8) |
| ✏️ | `includes/services/projects.php` | **`ProjectsService`** - every write: projects, stages, putting tasks in and out, creating a task in a project |
| 📖 | `includes/projects/read.php` | the portfolio and one project for the screens; progress and health (`projectAutoHealth()`) |
| 🖥️ | `includes/projects/api_bootstrap.php` | the start of every endpoint: session, module access, JSON, `$conn`, `$ctx`, helpers |
| 🖥️ | `api/projects/list.php`, `api/projects/get.php`, `api/projects/save.php`, `api/projects/delete.php`, `api/projects/lookups.php` | the portfolio, one project, create/update, delete, form lookups |
| 🖥️ | `api/projects/stage_save.php`, `api/projects/stage_delete.php`, `api/projects/stage_reorder.php` | time boxes |
| 🖥️ | `api/projects/task_create.php`, `api/projects/task_assign.php` | a new task straight into a project; put an existing task in, move it between stages, or take it out |
| 🖥️ | `api/projects/links.php` | Connections: load, search, add, remove |
| 🖥️ | `projects/index.php`, `projects/view.php`, `projects/help.php`, `projects/includes/header.php`, `projects/includes/project_form.php` | the portfolio, the project page, the help page, the module header, the create/edit dialog |
| 🖥️ | `assets/js/projects.js` | `window.Prj`: `api()`, lookups, the ring, pills, icons (the SVG lives here), the form, `celebrate()` |
| 🖥️ | `assets/js/projects-portfolio.js`, `assets/js/projects-view.js`, `assets/css/projects.css` | the two pages |
| 🖥️ | `lang/en/projects.php` | every string, including the help page under `help.*` |
| 🔗 | `api/tasks/list.php`, `api/tasks/get.php`, `assets/js/tasks.js`, `tasks/index.php`, `assets/css/tasks.css`, `lang/en/tasks.php` | the Tasks board side (§5) - search `Projects (3.2.0)` |
| 🔗 | `includes/entity_links.php`, `includes/recent_trail.php`, `api/system/global_search.php`, `assets/js/command-palette.js` | `entityLink('project')`, the recent trail, search and Cmd/Ctrl+K |
| 🔗 | `includes/module-colors.php`, `includes/waffle-menu.php`, `assets/css/theme.css` | coral to violet (`#f43f5e` to `#7c3aed`), the tile, the `--prj-*` tokens |
| 🔗 | `includes/feature_bingo/cards/projects.php` | three cards |
| 🔗 | `database/demo-data/tasks.json`, `system/demo-data/index.php` | demo data, inside the Tasks demo module (§10) |

**What you do not touch:** the Tasks code that creates, edits or deletes a task. Projects never owns a task row; it only sets `project_id` / `project_stage_id`.

---

## 2. One path in

```
projects/*.php + assets/js/projects*.js
        │  fetch, JSON (CSRF token added by assets/js/csrf.js)
        ▼
api/projects/*.php  ── includes/projects/api_bootstrap.php (session, requireModuleAccessJson('projects'), $ctx)
        │
        ├─ writes ─► ProjectsService ─► projects / project_stages / project_audit / tasks.project_id
        │                    └─ createTaskInProject() ─► TasksService::saveTask()
        ├─ reads ──► includes/projects/read.php
        └─ links ──► includes/projects/links.php ─► project_* join tables
```

- **Writes are unified, reads stay per surface** - the [Service Layer](Service-Layer-Architecture) rule. The service never emits HTTP; it returns ids or throws `ServiceError`, and `projectApiRun()` turns that into `{success:false, error}`.
- **Writes are POST only** (`projectApiRequirePost()`), so a link or an image tag can never change a project. CSRF is enforced centrally by `includes/request_guard.php` - nothing in the module opts in. See [CSRF protection](CSRF-Protection-Developer-Guide).
- The service is written so the REST API and an MCP server can call it later with an API-key `ActorContext`; `source()` already records `api` for those.

---

## 3. The schema, and why

| Table | Holds | Why this shape |
|---|---|---|
| `projects` | name, summary, goal, `methodology`, `status`, `health` + `health_note`, owner, dates, `colour`, `icon`, `tenant_id`, `is_demo` | scoped data like tickets: `tenant_id` NULL = the Default company |
| `project_stages` | `kind` (phase / stage / sprint), name, goal, dates, `position`, `status` (planned / active / closed) | **one table for phases, stages and sprints**, because they are the same thing seen through different methods. That is what makes switching method safe: nothing has to be converted |
| `project_audit` | `field_name`, old, new, `source`, who, when | the History tab. Ids are stored as names (`auditDisplay()`), so it reads as English later |
| `tasks.project_id`, `tasks.project_stage_id` | which project and stage a task is part of | **a project's work items are tasks** - there is no second task system |
| `project_assets`, `project_changes`, `project_tickets`, `project_contracts`, `project_cmdb_objects`, `project_knowledge_articles` | one link per row, unique pair, `created_by_analyst_id` | **one join table per kind** - the Domains pattern. Every link is a real FK that cascades with either side, and permission checks stay per module. No polymorphic link table |

🔑 **`tasks.project_id` and `project_stage_id` are `ON DELETE SET NULL`, never CASCADE.** Deleting a project must not delete the work people did. `ProjectsService::deleteProject()` also detaches tasks by hand, and deletes stages, history and links by hand, because an upgraded install whose foreign keys failed to add has no cascade to rely on. Each link table is deleted in its own `try` (`projectLinksDeleteAll()`), so a table not created yet never stops a delete.

🔑 **Progress and health are never stored** (§7). There is no `progress` column on purpose.

The **reference** `PRJ-0042` is not stored either: `projectCode()` pads the id. Global search parses `PRJ-0042`, `prj42` and `42` back to an id.

**Colour and icon are keys, never CSS or SVG.** `projectColours()` and `projectIcons()` are fixed lists the service validates against, and the SVG for each icon key lives in `assets/js/projects.js`. A stored value can never be markup.

---

## 4. Methodology is a lens

`projectMethodologies()` is defined **in code**, not in the database - the behaviour behind each key is code, so the key list must be (the same reason as the Warbot tool registry):

| Key | `timebox` | `single_active` |
|---|---|---|
| `simple` | `phase` | false |
| `staged` | `stage` | true |
| `agile` | `sprint` | true |

- A **new** time box takes the project's preset `timebox` as its `kind` (`saveStage()`).
- **`single_active`** is enforced in `saveStage()`: setting a stage to `active` while another is active throws *"X" is still active. Close it before starting another.*
- **Switching method** (`updateProject()` sees `methodology` change) calls `applyMethodology()` inside the same transaction as the update:
  1. every time box whose status is **not `closed`** gets the new `kind`. Closed ones keep the name they were run under - they are history;
  2. if the new preset is `single_active` and more than one box is active, the **earliest by `position`, then id** stays active and the rest go back to `planned`, so the switch never leaves the project in a state its new method forbids.
- The switch is audited as an ordinary `methodology` field change.

Nothing else behaves differently between methods today: health, progress and the screens are the same for all three. The UI only changes words (`timeboxKind()` in `assets/js/projects-view.js`, `P.timeboxWord()`).

> [!NOTE]
> PRINCE2® is a registered trademark. "Staged" is described in FreeITSM's own words as a PRINCE2-style approach (see the header of `includes/projects/methodologies.php`). Never copy text from the manual into this module, and never describe it as certified or official.

---

## 5. Project tasks are ordinary tasks

### Creating a task in a project

`ProjectsService::createTaskInProject()`:

1. loads the project through `loadForActor()` and checks the stage belongs to it;
2. strips `id`, `tenant_id`, `ticket_id` and `parent_task_id` from the input - a project task's company and links are the project's to decide;
3. **creates the task with `TasksService::saveTask()`** - the one create path - so the assigned email, the bell, `task.created` / `task.assigned` workflow events and everything else that happens for a new task happens here too;
4. only then sets `tenant_id`, `project_id` and `project_stage_id` with an `UPDATE`.

🔑 Do not insert task rows directly from Projects. A hand-written `INSERT` would silently skip notifications and workflows, and the next change to task creation would have to be made twice.

### Putting a task in, moving it, taking it out

`ProjectsService::assignTask()` (endpoint `api/projects/task_assign.php`, used by drag between lanes, the × on a task row, and the Project field in the task window):

- the task must be in the caller's company scope (not found otherwise);
- `project_id` null takes it out of the project **and** its stage;
- otherwise the project must be reachable and in **the same company as the task** (`sameTenant()`, NULL read as Default), and a stage must belong to that project.

The task window always sends `stage_id: null`, so choosing a project there files the task under "not in a phase yet".

### The Tasks board side

- `api/tasks/list.php` adds `project_id`, `project_name`, `project_colour` (resolved to a hex by `projectColourHex()`) and `project_stage_name` in a **separate query** after the main one, not a join in it.
- `api/tasks/get.php` does the same for one task.
- `assets/js/tasks.js`: the card chip, the sidebar **Project** filter (`refreshProjectFilter()` builds it from the loaded tasks - nothing to fetch, hidden when none belong to a project), and `projectFieldHtml()` / `setTaskProject()` in the task window.
- `tasks/index.php` sets `window.TASK_CAN_PROJECTS`. Only analysts who can open Projects get the picker (which reads `api/projects/list.php`, refused to everyone else); others see the project as plain text. The project name is shown to analysts without Projects on purpose: it is a fact about a task they can already see.
- The Project field is offered on **top-level tasks only**. Progress counts top-level tasks only; subtasks belong to their task and never carry `project_id`.

### `projectsSchemaReady()`, and why api/tasks needs it

🔑 An install that has pulled 3.2.0 but not yet run Database Verification has no `tasks.project_id`. A Tasks query naming that column would take **the whole Tasks board down** - a module the person never chose to upgrade. So every caller outside the Projects module asks `projectsSchemaReady()` first (`information_schema` check for the column and the `projects` table, cached per request) and simply leaves projects out. That is also why the project data is a second query in `api/tasks/list.php` rather than a join: the main query never names the new column.

The Projects pages themselves need the schema and do not guard; Connections has its own `projectLinksReady()` (§8).

---

## 6. Companies

A project is **scoped data**: exactly one company, `tenant_id` NULL = Default (`storeTenant()` writes the Default company as NULL, the way every scoped table does).

- **`loadForActor()`** starts every by-id method. A project in a company the caller cannot reach throws **not found**, never forbidden, so ids cannot be probed. `api/projects/get.php` relies on it; the page shows "does not exist, or it belongs to a company you cannot see".
- **Create:** `projectApiTenantForCreate()` takes `company_id` from the body (checked with `analystCanAccessTenant()`), else the active company; `createProject()` checks it against `companyScope` too.
- **No move.** `tenant_id` is not in `fieldMap()`, and the dialog only shows Company when creating.
- **The portfolio** filters in SQL with `activeTenantReadFilter()` - one company, or every company the analyst can see in the All companies view. Nothing in the JS decides who sees what.
- **Global search** uses `activeTenantFilter()` (the active company only), like the other modules in `api/system/global_search.php`. The recent trail gates a project's label by its company.
- Tasks created in a project take the project's company; `assignTask()` refuses a task from another company.

---

## 7. Progress and health - worked out, never stored

`projectTaskStats()` counts a project's **top-level** tasks in one grouped query: `total`, `done` (status `is_closed = 1`), `overdue` (not closed, `due_date < UTC_DATE()`). `projectDecorate()` adds:

- `progress` = round(done × 100 / total), 0 with no tasks;
- `auto_health` = `projectAutoHealth()`;
- `shown_health` = null for closed/cancelled, else the manual `health` if it is not `auto`, else `auto_health`.

`projectAutoHealth()`, in order (`open = total - done`):

| Returns | When |
|---|---|
| `null` | status is `closed` or `cancelled` |
| `red` | `target_end_date` < today and `open > 0` |
| `red` | `overdue > 0` and `overdue × 4 >= open` |
| `amber` | `overdue > 0` |
| `amber` | a target date, `open > 0`, the target 14 days away or less, and `done / total < 0.75` |
| `green` | otherwise |

Storing either value would let it go stale the moment somebody ticked a task on the Tasks board, which does not know projects exist.

⚠️ **The rules are written out twice**: in `projectAutoHealth()` and in the help page (`help.health.*` in `lang/en/projects.php`, rendered by `projects/help.php`, whose header says so). Change one, change the other - and the [user page](Projects#how-health-is-worked-out).

---

## 8. Connections - `includes/projects/links.php`

Modelled on `includes/domains/links.php` (see [Domains developer guide §11](Domains-Developer-Guide#11-connections-300)). `projectLinkKinds()`:

| Kind | Table / column | Module | Same company? |
|---|---|---|---|
| `asset` | `project_assets.asset_id` | assets - `analystCanAccessAsset()` | yes |
| `change` | `project_changes.change_id` | changes - `analystCanAccessChange()` | yes |
| `ticket` | `project_tickets.ticket_id` | tickets - `analystCanAccessTicket()`, not deleted | yes |
| `contract` | `project_contracts.contract_id` | contracts - exists | no (install-wide) |
| `cmdb` | `project_cmdb_objects.cmdb_object_id` | cmdb - `analystCanAccessCmdbObject()` | yes |
| `article` | `project_knowledge_articles.article_id` | knowledge - `knowledgeCanRead()` | no (own audience model) |

🔑 **The rule, for every kind:** a link is shown, made or removed only between two records the analyst can already open - **Projects and the other module** (`projectLinkKindAllowed()`) **and the record itself** (`projectLinkTargetOk()`).

- `projectLinks()` leaves out a kind the analyst cannot use entirely, and drops rows they cannot see, rather than marking them hidden.
- `projectLinkSearch()` narrows by company in SQL, then runs the **same per-record check as `projectLinkAdd()`**, so a picker never offers something the add would refuse. At most 20 results, already-linked rows excluded.
- `projectLinkRemove()` needs the same right as adding. A link you cannot see is not yours to delete.
- Add and remove write `link_added` / `link_removed` to `project_audit` as `kind: label`.
- `projectLinksReady()` probes all six tables once per request; before Verification the tab says so and nothing errors.

**One endpoint:** `api/projects/links.php` - GET `?project_id=` (links per kind, plus `ready`), GET `?project_id=&search=KIND&q=`, POST `{action: add|remove, project_id, kind, target_id}`.

**One side only, for now.** Unlike Domains, the other module's page does not list the project; there is no shared panel.

### Adding a link kind

1. A join table in `database/freeitsm.sql` and `includes/db_verify_schema.php` (copy `project_assets`: unique pair, target index, three FKs), the FKs in `$projectFks` in `api/system/db_verify.php`, and regenerate `includes/db_verify_indexes.php`.
2. A row in `projectLinkKinds()`. `scoped` names the target's table when it carries `tenant_id`, or `null` when it is not a company record.
3. A `case` in `projectLinkTargetOk()` (the access check), `projectLinkDescribe()` (label, sub-line, status, `entityLink()`) and `projectLinkSearch()`.
4. `links.kind.*` and `links.hint.*` in `lang/en/projects.php`, an icon in `LINK_ICONS` in `assets/js/projects-view.js`, a check in the `projects.connections` Bingo card, and a line in the help page.

`projectLinksDeleteAll()` and `projectLinksReady()` loop over `projectLinkKinds()`, so they pick a new kind up by themselves.

---

## 9. The screens

- **One call draws a page.** `assets/js/projects-view.js` loads `api/projects/get.php`, `api/projects/lookups.php` and `api/projects/links.php` together, and redraws every tab after each change, so the ring, the counts and the plan can never disagree.
- **The task window is the one place a task is edited.** Task rows link to `tasks/?task=N`; the project page never grows a second editor.
- **The portfolio loads once and filters in the browser.** Views and search are client side; `api/projects/list.php` accepts `q`, `status` and `mine` but the page does not use them. The chosen view is kept in `localStorage` (`freeitsm.projects.view`) as a convenience only.
- **Tabs** are `#overview`, `#plan`, `#connections`, `#history` (kept with `history.replaceState`); `?new=1` opens a new project on Plan with the add box open.
- **`celebrate()`** in `assets/js/projects.js` returns immediately under `prefers-reduced-motion: reduce`, leaving only the toast.
- `api/projects/stage_reorder.php` / `ProjectsService::reorderStages()` exist, but nothing in the UI calls them yet.

---

## 10. Demo data

The three demo projects live in **`database/demo-data/tasks.json`** - `projects` and `project_stages` ahead of `tasks` - not in a module of their own. A separate Projects module inserting tasks would clear the Tasks demo's tasks on re-import, because both write to `tasks`. The demo card is called **Tasks and Projects**.

---

## 11. Traps worth remembering

| Trap | What happened |
|---|---|
| A class that sets `display` beats `[hidden]` | `.prj-chip` (`display:inline-flex`) still showed when hidden. `assets/css/projects.css` carries a `TRAP:` rule re-asserting `[hidden]{display:none!important}` inside the module |
| `$icon` in `projects/help.php` | `includes/header.php` loops its nav as `[$href, $label, $icon]` and overwrote it. The help page's helper is `$prjHelpIcon` |
| Naming `tasks.project_id` in a Tasks query | breaks the whole board before Verification. Guard with `projectsSchemaReady()` and keep it a separate query (§5) |
| Seeding project tasks through `TasksService` | correct, but each one raises a "task assigned" bell notification. Test clean-up must delete those notifications as well as the tasks |
| Headless Chrome and modals | modal transitions never finish headless, so a dialog looked as if it had lost its icons and Cancel button. Inject `*{transition:none!important}` before screenshotting |
| FKs that never got added | an upgraded install may have no cascade. Every delete in `ProjectsService` removes children by hand (§3) |

---

## 12. Testing

There is no test under `tests/` for Projects yet. During the build two end-to-end scripts ran through the real endpoints with a forged session carrying a `csrf_token` (43 checks for the foundation; links including cross-company refusal), both passing. When writing a permanent one:

- go through `api/projects/*.php`, not the service, so module access and CSRF are exercised;
- include a **positive control** - a link that should succeed - next to each refusal (cross-company asset, a ticket in a company the analyst cannot see, an article they cannot read);
- check a task survives deleting its project and its stage, with `project_id` / `project_stage_id` NULL;
- check a method switch relabels open stages, leaves closed ones, and leaves at most one active;
- delete the bell notifications `TasksService` raises for any tasks the test creates.

---

## 13. Not built yet

Against `docs/design/projects.md` (pre-build intent): no tailoring, gates or tolerances; no RACI, MoSCoW or RAID; no budget, business case or reports; no project board, timeline or calendar source; no per-project visibility or separate manage capability (module access is the only gate); no project workflow events, Watchtower card or REST resource; and Connections has no Service Status kind and shows on the project side only.
