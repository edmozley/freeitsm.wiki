# Saved table views — Developer Guide

How saved views are put together, and the decisions worth not re-litigating.

The user page is [Saved table views](Saved-Table-Views). Related: [Assets](Assets) · [Roles and Permissions](Roles-and-Permissions)

Built for [discussion #96](https://github.com/edmozley/freeitsm/discussions/96) (dschipfel), expanded by Ed.

---

## 1. 📁 The files involved

| File | What it does |
|---|---|
| `includes/table_views.php` | **The visibility rules.** Every read and write goes through it |
| `api/table-views/list.php` | Views on one table, plus the reader's teams and their default |
| `api/table-views/save.php` | Create or update |
| `api/table-views/delete.php` | Delete |
| `api/table-views/use.php` | Stamp last-used, and set or clear the personal default |
| `assets/js/data-table.js` | Capture, apply, the library and the editor |
| `includes/data-table-skeleton.php` | The **Views** and **Save view** toolbar buttons |
| `assets/css/data-table.css` | The library, the editor, the buttons |
| `tests/table-views.php` | 31 assertions, touches the database |

---

## 2. ⭐ It lives in the engine, not in a module

`asset-management/table.php` is a thin page over `assets/js/data-table.js`, and so are `tasks/table`, `calendar/table`, `change-management/table` and `domains/table` - and, since PR #213, the inbox's [ticket table](Ticket-Table-Developer-Guide). Views are built into the engine, so all six have them.

A module opts in with one line in its `createDataTable()` config:

```js
viewsKey: 'assets',   // must be in TABLE_VIEW_KEYS: assets, tasks, calendar, changes, domains, tickets
```

**A server-mode table** (`server: {...}`, the ticket table) saves the same shape plus a `context` - the state outside the table that decides which rows it shows (for tickets: the view, My tickets, Hide closed, content search). `applyViewConfig()` hands it to the module's `applyContext()` before the columns, sort and filters, so the folder pane is put back to match. The filters are still applied by the server, inside the reader's own scope, so the *no `tenant_id`* argument below holds for it too.

A table with no `viewsKey` **hides both buttons** rather than showing ones that do nothing.

> ⚠️ **`viewsApi` is derived from `prefApi`, not set again.** The four host pages sit at different depths (`../api/…` vs `../../api/…`), and a second copy of that path is a second chance to get it wrong — which would present as a Views button that silently does nothing.

---

## 3. Schema

```sql
table_views
  id, table_key, name, description
  owner_id      -- FK analysts, ON DELETE SET NULL
  visibility    -- 'private' | 'team' | 'public'
  team_id       -- FK teams, ON DELETE SET NULL
  config        -- MEDIUMTEXT, the engine's own state as JSON
  created_datetime, updated_datetime, last_used_datetime
```

`config` is **opaque to the database on purpose**: the engine owns that shape, and a column per setting would need a migration every time it gained one. It is validated as JSON on the way in — a malformed one would break the table for everybody it is shared with, and the moment to find that out is at save.

`owner_id` is **SET NULL rather than CASCADE**, so a team or public view survives the person who wrote it leaving. A private view with no owner then matches nobody: unreachable rather than exposed.

**No `tenant_id`**, and none is needed. A view is a way of *looking* at rows; its filters are applied to rows the reader was already allowed to load.

---

## 4. 🔴 Visibility: one clause, and why it is bracketed

Everything reads through:

```php
function tableViewVisibleClause(PDO $conn, int $analystId): array
```

Three answers — mine, my team's, everyone's — and a fourth that must never happen: somebody else's private view. Four endpoints each writing their own clause is four chances to get that wrong.

> ⚠️ **It returns a BRACKETED group.** Callers append it to a `WHERE` that already carries `table_key`, and an unbracketed set of alternatives would bind that condition to the last branch only — a tasks view would appear on the asset table. There is an assertion for exactly this, because it is a one-character mistake.

**Analysts belong to many teams.** `analyst_teams` is a join table; there is no `analysts.team_id`. So "their team" was ambiguous and Ed chose: sharing names a **specific** team, and `tableViewSave()` refuses a team the saver does not belong to — otherwise anybody could share into any team by posting its id.

An analyst in **no** teams is a real case: the clause is built from their teams, so with none it has to fall back to owner-or-public rather than producing broken SQL. Asserted.

**Write access is owner-only.** `can_edit` is computed server-side and returned with each row, so the browser shows the same answer the write path enforces rather than working it out from `owner_id` itself.

---

## 5. Two things that live on the reader, not the view

- **The default** is a row in `user_preferences` (`dtview_default_<table_key>`). It is a fact about the reader: two people can have different defaults pointing at the same shared view, and one changing theirs must not change the other's.
- **Last used** is one timestamp on the view, *not* one per reader. It answers "is anybody still using this?", which is what decides whether it can be deleted. "When did *I* last use it?" would need a row per person per view, and nobody has asked for that.

---

## 6. Capture and apply

`captureViewConfig()` reads `columnState`, `sort` and `filters`. Filters are held as a `Set` per column, so they are unpacked to arrays going out and repacked coming back.

> ⚠️ **`searchTerm` is deliberately excluded.** A filter is how you like to look at things; a search is a question you asked once.

`applyColumnConfig()` is **one function shared by preferences and views** — both restore the same thing, and two copies would drift the first time a column was added. Its merge is what makes a view survive a changing table: unknown keys dropped, columns the config never mentioned appended at their `defaultOrder`.

That merge is why a view naming six columns can render eight, which is correct and worth knowing before somebody "fixes" it.

`applyDefaultView()` runs **after** `loadPreferences()`, so a chosen view beats the loose column state — picking a view is the more deliberate act. A default pointing at a deleted or now-unreachable view silently falls back to the table's own defaults rather than erroring every morning.

---

## 6a. Reopening on the view last picked *(5.8.0, [GH #408](https://github.com/edmozley/freeitsm/issues/408))*

Contributed by @cloudcogsio. A table that has views (`config.viewsKey` set) remembers the view the person last picked and opens with it next time, on any browser - until they pick another, or press **Reset**, after which the default view (the star) is back in charge.

It is one more `user_preferences` row per person per table, keyed off the table's **column** preference key with `_view` on the end:

| Table | `prefKey` | remembered view |
|---|---|---|
| Assets | `asset_table_v1` | `asset_table_v1_view` |
| Calendar | `calendar_table_v1` | `calendar_table_v1_view` |
| Changes | `change_table_v1` | `change_table_v1_view` |
| Domains | `domains_table_v1` | `domains_table_v1_view` |
| Tasks | `tasks_table_v1` | `tasks_table_v1_view` |
| Tickets | `tickets_table` | `tickets_table_view` |

The value is the view's id, or nothing. It sits **beside** the column preference rather than inside it, because that one is rewritten on every column drag and a view is a separate, rarer choice:

```js
// assets/js/data-table.js
const lastViewPrefKey = viewsKey ? prefKey + '_view' : null;

/** The id of the view last picked on this table, or null. */
async function loadLastViewId() {
    if (!lastViewPrefKey) return null;
    const res = await fetch(`${prefApi}get_user_preference.php?key=${encodeURIComponent(lastViewPrefKey)}`);
    const data = await res.json();
    const id = data && data.success ? Number(data.value) : 0;
    return id > 0 ? id : null;
}

/** Remember the view now on (or, with null, that none is). Fire and forget. */
function rememberView(id) {
    if (!lastViewPrefKey) return;
    lastViewId = id || null;
    fetch(prefApi + 'set_user_preference.php', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ key: lastViewPrefKey, value: id ? String(id) : null }),
    }).catch(e => console.error('remember view:', e));
}
```

`applyDefaultView()` now tries the remembered view first and the default second, then the table's own defaults:

```js
[views, lastViewId] = await Promise.all([loadViews(''), loadLastViewId().catch(() => null)]);
// A page that opens the table already scoped (Tickets, from a folder:
// config.initialFilters) keeps that scope over a casual last pick. Only
// the default view - a deliberate "open with this" - replaces it, as before.
const scoped = Object.keys(config.initialFilters || {}).length > 0;
for (const id of [scoped ? null : lastViewId, viewDefaultId]) {
    if (!id) continue;
    const view = views.find(v => Number(v.id) === Number(id));
    if (!view) continue;                       // deleted, or no longer shared with them
    try { applyViewConfig(typeof view.config === 'string' ? JSON.parse(view.config) : view.config); }
    catch (e) { continue; }
    activeViewId = Number(view.id);
    activeViewName = view.name || '';
    return;
}
```

When the remembered id is written and cleared:

| Event | `rememberView(...)` |
|---|---|
| Picking a view from the library | its id |
| Saving a new view (it becomes the active one) | the new id |
| Starring a view as the default | that id - the star says "open with this", so it must not lose to an older pick |
| Un-starring the view that was also the remembered one | `null` |
| Deleting the active view | `null` |
| **Reset** | `null` - so the next visit opens with the default view, if any |
| The host moving the table elsewhere (`setQuery()` with new filters: a Tickets folder click) | `null` - the table no longer shows that view |

> **TRAP:** a read of the last pick that fails must not cost the default view too - hence `loadLastViewId().catch(() => null)` inside the `Promise.all`. And a remembered view that has since been deleted, or is no longer shared with the reader, is simply skipped: they get the default, then the table's own defaults, never an error every morning.

> **TRAP:** Tickets passes the folder as `initialFilters`. A table opened from a department, team, analyst, status or Unassigned folder is **scoped**, and the folder wins over a casual last pick; only a starred default replaces it. Without that rule, clicking a team folder would open on yesterday's "My P1s" view.

Help: one line in the Tickets, Changes, Assets, Domains, Calendar and Tasks help (`*.help.*table_views_remember`, `tb_remember`, `tip_views_desc`, `views_table`, `overview.p5`).

---

## 7. Traps hit while building it

- **`.dt-btn` is scoped `.dt-toolbar .dt-btn`.** The modal footer buttons shipped with no padding, border or radius, rendering as bare text on a coloured block. `.dt-modal .dt-btn` now defines them. Third time in one day a class was used outside the scope it is defined in.
- **The English fallback must interpolate.** `vt()` fell back to raw strings without substituting, so before the strings existed the library rendered `Created {d}` and `by {name}` literally. A safety net that produces visible nonsense is not a safety net.
- **`Save view` fetches the list before opening the editor.** The teams an analyst can share into arrive with the view list, so opening from a cold toolbar would show "A team" disabled the first time and working the second.

---

## 8. Testing

```
php tests/table-views.php     # 31 assertions
```

Everything it makes is named `ZZTV` and removed in a `finally`. It picks **real analysts with differing team membership** rather than creating them, because the whole feature turns on `analyst_teams` being what it says it is — and skips with a message if analyst 1 is not in two teams, rather than passing vacuously.

Every visibility answer is checked from the side that must be **refused** as well as the side that must work, with positive controls: somebody who can *see* a public view cannot update or delete it, and `can_edit` says so before they try.

Beyond the unit tests, the library was driven in a real browser on the asset table: applying a saved view took it from 10 columns and 597 rows to 4 columns and 14 rows, with the sort applied and the button marked active.
