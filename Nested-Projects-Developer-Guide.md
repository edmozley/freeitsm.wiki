# Nested projects - Developer Guide *(6.4.0)*

How a project sits inside another - up to four levels - and, above all, **who may see and change what** once it does. The user's view is [Projects → Projects inside projects](Projects#projects-inside-projects-640); the design and every decision behind it, dated, are on [Numbering, nested projects, second catalogue - design](Project-Numbering-Nesting-Accounts-Design) - this is its **stage 2**. Requested by a supporter of the project who runs a public-sector organisation's projects as plan → directorate → department → team.

---

## 1. The rules, and why

| Rule | Why |
|---|---|
| **Seeing is inherited downwards** - the team of a parent, grandparent or great-grandparent may see a members-only project | A director on the directorate's project sees every department project without being added to each (decision 6, 30 Nov 2026). |
| **Changing is not inherited** - `projectCanChange()` / `projectIsTeam()` are untouched | "A director can view the projects, but they can only modify them if they have the appropriate role assigned for that specific project" - the requester, decision 6. |
| **Nothing is inherited upwards or sideways** | A department's team never sees the directorate's project, or a sibling department's, unless they are on it. |
| **At most 4 levels** (`PROJECT_MAX_DEPTH`), counting what already sits beneath a project being moved | Decision 4. A subtree moved under a level-3 project would otherwise make a level 5. |
| **Never a loop** - not itself, not anything beneath it | A loop would make every walk up or down endless. Every walk is **bounded** as well, so a loop written by hand in the database cannot hang a page. |
| **One company** - a sub-project is in its parent's company; a project in a tree cannot move company | A project is one company's work (GH #210); nesting must never carry anyone across companies. |
| **To use a parent you must see AND change it** | Putting a project inside another adds to that project's tree and gives its team sight of yours - that project's team's call. |
| **A parent with sub-projects cannot be deleted** - and there is **no foreign key** | Sub-projects are other people's work: never deleted or silently orphaned with it. Without an FK, a parent row can never take children with it by cascade either. |
| **Roll-ups count only what the viewer may open**, and say how many were left out | Otherwise a public parent's totals would give away a members-only sub-project's budget ("not found, never hidden", the module's 3.3.0 rule). |
| **Money adds up only in the parent's currency** | Other currencies are counted in `other_currency`, never mixed (the Budget tab's rule). |

## 2. Files

| File | What it holds |
|---|---|
| `includes/projects/hierarchy.php` *(new)* | `PROJECT_MAX_DEPTH`, `projectHierarchyReady()`, walks up and down (`projectParentId`, `projectAncestorIds`, `projectLevel`, `projectChildIds`, `projectDescendantIds`, `projectHeightBelow`), the tree check `projectParentProblem()`, the page/API detail `projectNestDetail()`, the form list `projectParentOptions()`, and the SQL `projectAncestorTeamSql()` |
| `includes/projects/visibility.php` | The ONE place that decides who sees a project: `projectVisibleSql()` and `projectVisibleTo()` gain the ancestor rule; new `projectAncestorTeamHas()` |
| `includes/services/projects.php` | `parent_project_id` in `fieldMap()`; `projectParent()` (see + change + tree rules); delete refused with sub-projects; move-to-company refused for a project in a tree; history shows the parent by code and name |
| `includes/projects/read.php` | `projectListRows()` selects `parent_project_id` and adds `parent_ref` (named only when visible) for the portfolio card |
| `includes/projects/assistant.php` | `projectAssistOverview()` - the shared AI overview (Talk, Warbot, MCP, Ask AI) - says where it sits, what is beneath it and the roll-up |
| `api/projects/get.php` | `nest`: `projectNestDetail()` + `parent_id` + `parent_options` (only when the person may change the project) |
| `api/projects/lookups.php` | `parent_options` for a **new** project |
| `api/v1/resources/projects.php` | `parent` in every project (`apiProjectParentRef()`, null when not visible), `?parent_id=`; writes go through the service |
| `assets/js/projects-nest.js` *(new)* | `PrjNest.render()`: the banner breadcrumb and the Sub-projects tab |
| `assets/js/projects.js` | `openProjectForm(project, onSaved, opts)` - the **Inside project** dropdown, `opts.parentId` for Sub-projects → Add |
| `assets/js/projects-view.js` | calls `PrjNest.render()` before choosing the open tab; passes `data.nest` to the form as `project._nest` |
| `assets/js/projects-portfolio.js` | **Inside …** on the card |
| `projects/view.php`, `projects/includes/project_form.php` | the breadcrumb `nav`, the tab and panel, the form field |
| `database/freeitsm.sql`, `includes/db_verify_schema.php`, `includes/db_verify_indexes.php` (generated) | `projects.parent_project_id INT NULL` + `idx_projects_parent` |
| `tests/project-nesting.php` *(new)* | 35 checks - see [Developer Tests - System](Developer-Tests-System) |

## 3. Schema

One column and an index - no table, no foreign key:

```sql
-- database/freeitsm.sql, projects
`parent_project_id` INT NULL,
KEY `idx_projects_parent` (`parent_project_id`),
```

Everything reads it through `projectHierarchyReady()`, so before Database Verification has added it nothing nests, the form hides the field and the page works as before.

## 4. Seeing: the one rule, in the one place

`projectVisibleSql()` is what every list asks (the portfolio, search, Documents, REST, AI tools). The ancestor rule is one more `OR`:

```php
// Nested projects: the team of a project above may see it (seeing only - see the header).
[$ancSql, $ancArgs] = projectHierarchyReady($conn) ? projectAncestorTeamSql($alias, $analystId) : ['FALSE', []];
return [" AND ($alias.visibility <> 'members' OR $alias.owner_analyst_id = ? OR $alias.created_by_id = ?
             OR EXISTS (SELECT 1 FROM project_members vm
                        LEFT JOIN analyst_teams vat ON vat.team_id = vm.team_id AND vat.analyst_id = ?
                              AND vat.team_id IN (SELECT id FROM teams WHERE COALESCE(is_active, 1) = 1)
                            WHERE vm.project_id = $alias.id AND (vm.analyst_id = ? OR vat.analyst_id IS NOT NULL))
             OR $ancSql)",
        array_merge([$analystId, $analystId, $analystId, $analystId], $ancArgs)];
```

`projectAncestorTeamSql()` spells the three levels above out rather than using a recursive query - it runs on every MySQL/MariaDB FreeITSM supports and cannot loop. `a1` is the parent, `a2` its parent, `a3` its parent; then the same team test `projectIsTeam()` uses (manager, creator, member directly or through an **active** team):

```php
/**
 * SQL for "this analyst is on the team of a project ABOVE $alias" - its parent,
 * grandparent or great-grandparent - for projectVisibleSql(). The levels are
 * spelled out (PROJECT_MAX_DEPTH - 1 of them) rather than recursive, so it runs
 * on every MySQL/MariaDB FreeITSM supports and can never loop.
 *
 * @return array [sql, args] - sql is a boolean expression
 */
function projectAncestorTeamSql(string $alias, int $analystId): array
{
    // The ancestors' ids: a1 = parent, a2 = its parent, a3 = its parent.
    $a1 = "$alias.parent_project_id";
    $a2 = "(SELECT h1.parent_project_id FROM projects h1 WHERE h1.id = $alias.parent_project_id)";
    $a3 = "(SELECT h2.parent_project_id FROM projects h1 JOIN projects h2 ON h2.id = h1.parent_project_id WHERE h1.id = $alias.parent_project_id)";
    $sql = "($alias.parent_project_id IS NOT NULL AND EXISTS (
                SELECT 1 FROM projects anc
                 WHERE anc.id IN ($a1, $a2, $a3)
                   AND (anc.owner_analyst_id = ? OR anc.created_by_id = ?
                        OR EXISTS (SELECT 1 FROM project_members am
                                    LEFT JOIN analyst_teams aat ON aat.team_id = am.team_id AND aat.analyst_id = ?
                                          AND aat.team_id IN (SELECT id FROM teams WHERE COALESCE(is_active, 1) = 1)
                                   WHERE am.project_id = anc.id AND (am.analyst_id = ? OR aat.analyst_id IS NOT NULL)))))";
    return [$sql, [$analystId, $analystId, $analystId, $analystId]];
}
```

`projectVisibleTo()` - what opening one project asks - does the same in PHP, walking the bounded ancestor list:

```php
/**
 * Is this analyst on the team of a project above this one (nested projects)?
 * The same rule as projectAncestorTeamSql(), for one project - for SEEING only.
 *
 * TRAP: never call this from projectCanChange() or projectIsTeam(). Membership of
 *   a parent lets somebody see what is beneath it, never change it (decided with
 *   the requester, 30 Nov 2026) - and projectCanChange() is how changing is decided.
 */
function projectAncestorTeamHas(PDO $conn, int $analystId, int $projectId): bool
{
    if ($analystId <= 0 || $projectId <= 0 || !projectHierarchyReady($conn)) return false;
    foreach (projectAncestorIds($conn, $projectId) as $aid) {
        $st = $conn->prepare("SELECT id, owner_analyst_id, created_by_id FROM projects WHERE id = ?");
        $st->execute([$aid]);
        $anc = $st->fetch(PDO::FETCH_ASSOC);
        if ($anc && projectIsTeam($conn, $analystId, $anc)) return true;
    }
    return false;
}
```

## 5. Changing: deliberately untouched

```php
/**
 * True when the analyst may change the project - anyone, if the change policy says so,
 * else its team and project managers.
 *
 * @param array $project  the projects row - id, owner_analyst_id and created_by_id are read
 */
function projectCanChange(PDO $conn, int $analystId, array $project): bool
{
    if (projectSetting($conn, 'project_change_policy') === 'anyone') return true;
    return projectIsTeam($conn, $analystId, $project) || projectIsManager($conn, $analystId);
}
```

`projectIsTeam()` checks membership of **this** project only. That is the whole of the "view only" rule - and why the TRAP comment on `projectAncestorTeamHas()` says never to call it from here. A test proves the director can see `DEPT` and cannot change it, both through `projectCanChange()` and through `ProjectsService::updateProject()`.

## 6. Saving a parent: the service

`parent_project_id` is in `fieldMap()` with type `parent`, so the screens, REST and anything else that saves a project all pass through this:

```php
/**
 * The parent to store for a project (6.4.0 nested projects), or null to take it out of
 * its tree. The caller must be able to SEE the parent (loadForActor: not found otherwise)
 * and CHANGE it - putting a project inside another adds to that project's tree, so it is
 * that project's team's call. Then the tree rules: no loop, at most PROJECT_MAX_DEPTH
 * levels, the same company.
 *
 * @param int $projectId  0 when creating
 * @param ?int $tenantId  the project's company (NULL = the Default company)
 */
private static function projectParent(PDO $conn, ActorContext $ctx, int $projectId, ?int $tenantId, $v): ?int
{
    if ($v === null || $v === '' || (int)$v === 0) return null;
    $parentId = (int)$v;
    try {
        $parent = self::loadForActor($conn, $ctx, $parentId);
    } catch (ServiceError $e) {
        throw new ServiceError('validation', 'invalid_field', 'That parent project was not found.');
    }
    if ($ctx->actorId > 0 && !projectCanChange($conn, $ctx->actorId, $parent)) {
        throw new ServiceError('validation', 'invalid_field', 'You can only put a project inside one you can change.');
    }
    $why = projectParentProblem($conn, $projectId, $parentId, $tenantId);
    if ($why !== null) {
        throw new ServiceError('validation', 'invalid_field', match ($why) {
            'self'      => 'A project cannot sit inside itself.',
            'loop'      => 'That project is beneath this one, so this one cannot sit inside it.',
            'company'   => 'A project can only sit inside a project in the same company.',
            'too_deep'  => 'Projects can be nested at most ' . PROJECT_MAX_DEPTH . ' levels deep, counting the sub-projects beneath this one.',
            default     => 'That parent project was not found.',
        });
    }
    return $parentId;
}
```

`loadForActor()` makes a parent you cannot see **not found** - the same answer as one that does not exist, so the refusal never confirms a hidden project. The tree check:

```php
/**
 * Why this parent cannot be given to this project, or null when it can.
 * Checks the tree only (loop, depth, company); whether the person may use that
 * parent is the service's question (they must be able to see and change it).
 *
 * @param int $projectId  0 for a project not yet created
 * @param mixed $projectTenant  the project's tenant_id as stored (NULL = the Default company)
 * @return ?string  'self' | 'loop' | 'not_found' | 'company' | 'too_deep'
 */
function projectParentProblem(PDO $conn, int $projectId, int $parentId, $projectTenant): ?string
{
    if ($projectId > 0 && $parentId === $projectId) return 'self';
    $st = $conn->prepare("SELECT id, tenant_id FROM projects WHERE id = ?");
    $st->execute([$parentId]);
    $parent = $st->fetch(PDO::FETCH_ASSOC);
    if (!$parent) return 'not_found';
    if ($projectId > 0 && in_array($parentId, projectDescendantIds($conn, $projectId), true)) return 'loop';
    // One company: NULL is the Default company, so compare what they resolve to.
    $norm = function ($t) use ($conn) {
        if ($t !== null) return (int)$t;
        try { return (int)getDefaultTenantId($conn); } catch (Throwable) { return 0; }
    };
    if ($norm($parent['tenant_id']) !== $norm($projectTenant)) return 'company';
    $below = $projectId > 0 ? projectHeightBelow($conn, $projectId) : 0;
    if (projectLevel($conn, $parentId) + 1 + $below > PROJECT_MAX_DEPTH) return 'too_deep';
    return null;
}
```

`'too_deep'` counts `projectHeightBelow()` of the project being moved: a project with a sub-project cannot go under a level-3 parent.

Deleting a parent is refused - counted whether or not the person can see the sub-projects, because they still exist:

```php
// 6.4.0 nested projects: never orphan or take sub-projects with it - they are other
// people's work. Counted whether or not this person can see them.
if (self::hierarchyReady($conn) && ($n = count(projectChildIds($conn, $id))) > 0) {
    throw new ServiceError('validation', 'has_children', "This project has $n sub-project(s). Move them to another project, or take them out of this one, before deleting it.");
}
```

## 7. The roll-up: only what you may open

`projectNestDetail()` loads every project beneath, keeps the visible ones, and adds up three sets - own, beneath, together - using the module's own batch functions (`projectTaskStats()`, `projectBudgetTotals()`):

```php
// Beneath: every level, then keep the ones this person may open.
$descIds = projectDescendantIds($conn, $id);
$descRows = $load($descIds);
$seen = array_filter($descRows, $visible);
$hidden = count($descRows) - count($seen);
$all = [$id => $row] + $seen;
$stats = projectTaskStats($conn, array_keys($all));
$money = projectBudgetTotals($conn, $all);
$cur = projectCurrencyOf($conn, $row);

// The roll-up: own, beneath (visible), total.
$sum = function (array $ids) use ($all, $stats, $money, $cur) {
    $o = ['tasks' => 0, 'done' => 0, 'overdue' => 0, 'planned' => 0.0, 'actual' => 0.0, 'start' => null, 'end' => null, 'other_currency' => 0];
    foreach ($ids as $pid) {
        $s = $stats[$pid] ?? [];
        $o['tasks'] += (int)($s['total'] ?? 0); $o['done'] += (int)($s['done'] ?? 0); $o['overdue'] += (int)($s['overdue'] ?? 0);
        $p = $all[$pid];
        if (!empty($p['start_date']) && ($o['start'] === null || $p['start_date'] < $o['start'])) $o['start'] = $p['start_date'];
        if (!empty($p['target_end_date']) && ($o['end'] === null || $p['target_end_date'] > $o['end'])) $o['end'] = $p['target_end_date'];
        if (isset($money[$pid])) {
            if ($money[$pid]['currency'] !== $cur) { $o['other_currency']++; continue; }
            $o['planned'] += (float)$money[$pid]['planned']; $o['actual'] += (float)$money[$pid]['actual'];
        }
    }
    $o['progress'] = $o['tasks'] > 0 ? (int)round($o['done'] * 100 / $o['tasks']) : 0;
    $o['planned'] = round($o['planned'], 2); $o['actual'] = round($o['actual'], 2);
    return $o;
};
$rollup = null;
if ($seen) {
    $own = $sum([$id]);
    $beneath = $sum(array_keys($seen));
    $total = $sum(array_keys($all));
    $rollup = ['currency' => $cur, 'own' => $own, 'beneath' => $beneath, 'total' => $total,
               // The top holds the overall budget: say so when what sits beneath plans to spend more.
               'over_budget' => $own['planned'] > 0 && $beneath['planned'] > $own['planned']];
}
```

`hidden` is `count($descRows) - count($seen)`: the page says *"Projects beneath this one that you cannot open: N. They are not shown and not added up."* With a public parent and members-only children, an outsider gets `children: []`, `rollup: null`, `hidden: 3` - tested.

## 8. The screens

- **Breadcrumb** - `nest.ancestors`, top first, only the visible ones (a gap is simply not shown).
- **Sub-projects tab** - shown only when there are children or hidden ones (`renderPanel()`); **Add** opens `openProjectForm(null, cb, {parentId})`. The tab's visibility is set **before** `renderAll()` picks the open tab, so a deep link to `#subprojects` on a project without any falls back to Overview.
- **Roadmap** - `roadmapTree()` in `assets/js/projects-portfolio.js` reorders the rows already in view (parent, then its children, the view's sort kept within a level, a loop guarded) and indents each label by depth with a ↳ (`.prj-rm-nest`, `--d`). It uses the card's `parent_ref`, so a parent the viewer may not open is never used to group.
- **Edit form** - the options come from `get.php` (`nest.parent_options`) or the lookups for a new project; filtered to the project's company; listed in **tree order** (sorted by the path of codes from the top, `\x1f`-joined). The current parent stays listed even when it no longer qualifies, and the value is **sent only when changed**:

```js
// 6.4.0: the parent, only when it was changed - see fillParent().
if (!$('pfParentWrap').hidden && $('pfParent').value !== (formState.parentStart || '')) body.parent_project_id = $('pfParent').value ? Number($('pfParent').value) : null;
```

So an unrelated edit (a new target date) can never move a project, even when the person could not choose its current parent today.

## 9. Traps

- **TRAP: never let `projectCanChange()` / `projectIsTeam()` look upwards.** Seeing is inherited, changing is not. The comment sits on `projectAncestorTeamHas()`.
- **The ancestor SQL covers 3 levels above because `PROJECT_MAX_DEPTH` is 4.** Raise the depth and `projectAncestorTeamSql()` needs another level - the walks in PHP are bounded by the constant, the SQL is spelled out.
- **`projectListRows()` names its columns.** A new column on `projects` is not on the portfolio until it is added to that SELECT - `parent_project_id` was missed at first and the card said nothing.
- **Roll-ups must stay filtered.** Adding a sub-project's figures without `projectVisibleTo()` would leak a members-only budget through a public parent.

## 10. Tests

`tests/project-nesting.php` (35): the tree (ancestors, levels, descendants); **seeing** through both `projectVisibleTo()` and `projectVisibleSql()` - director sees the tree, not a sibling (control), staff see down not up, an outsider nothing (control), the service's `loadForActor()` agrees; **changing** - the director changes TOP but not DEPT or TEAM, and the service refuses the edit; the tree rules - itself, a loop, a 5th level, moving a subtree too deep, a parent you cannot see, a parent you can see but not change; moving in and out (history rows); the roll-up (own / beneath / together, dates, over-budget, the outsider's `hidden: 3` with nothing listed or counted), the breadcrumb for staff, the parent lists; deleting a parent refused and nothing deleted. Run: `FREEITSM_TEST_DATABASE=freeitsm_prtest php tests/project-nesting.php`.
