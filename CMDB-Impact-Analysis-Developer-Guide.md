# CMDB impact analysis — Developer Guide

How the blast radius is computed, why most links are deliberately ignored, and the two traps that make a naive graph walk wrong rather than merely slow.

Shipped as **#971**.

The user-facing page is [CMDB](CMDB). The module's design doc is [`docs/cmdb.md`](https://github.com/edmozley/freeitsm/blob/main/docs/cmdb.md) in the main repo — its *UX principle 2* and *V2 §1* both describe this panel, and the "prose impact Q&A" item there now has the graph walk it was waiting for. The company rules in [Multi-tenancy](Multi-Tenancy-Developer-Guide) are load-bearing in §5.

---

## 1. 📁 The files involved

Colour key: 🗄️ schema · ⚙️ engine · 🔌 API · 🖥️ UI · 🎨 CSS · 🌍 i18n · 🧪 tests · 📄 docs

| 🎨 | File | What it does |
|---|---|---|
| ⚙️ | `includes/cmdb_impact.php` | **new — the source of truth.** `cmdbBlastRadius()` (the transitive walk), `cmdbImpactEdgesFrom()` (one hop, batched), `cmdbDirectImpact()` (the three legacy buckets), `cmdbImpactTenantScope()`, `cmdbHasImpactEdgesConfigured()`, and the `CMDB_IMPACT_*` direction constants |
| 🗄️ | `database/freeitsm.sql` | `cmdb_relationship_types.impact_direction`, `cmdb_class_properties.spreads_impact`, and the seed change so *depends on* ships as an impact edge |
| 🗄️ | `includes/db_verify_schema.php` | both columns, so an existing install gains them on verification |
| 🔌 | `api/cmdb/get_object_impact.php` | now ~10 lines — calls the engine and returns `impact` + `blast_radius`. Previously carried its own copy of the walk |
| 🔌 | `api/v1/resources/cmdb.php` | `GET /cmdb/objects/{id}/impact` — **had a second copy of the same walk**; now shares the engine. Its published keys are unchanged, `blast_radius` is additive |
| 🔌 | `api/cmdb/save_relationship_type.php` | validates `impact_direction` against the allowed set |
| 🔌 | `api/cmdb/get_relationship_types.php` | returns `impact_direction` |
| 🔌 | `api/cmdb/save_class_property.php` | persists `spreads_impact`, and **clears it when the type stops being `object_ref`** |
| 🔌 | `api/cmdb/get_class_properties.php` | returns `spreads_impact` |
| 🖥️ | `cmdb/object.js` | `blastHtml()` — the hop chain, the "reached via" line, the two empty states. `cmdbDirectImpact()`'s buckets are consumed by `connectionsHtml()`/`connectionTally()` rather than rendered as three panels |
| 🖥️ | `cmdb/object.php` | the `.blast-*` styles, and the **cog** property modal's dependency tick |
| 🖥️ | `cmdb/settings/index.php` | the *When something fails* control + the new list column |
| 🖥️ | `cmdb/settings/settings.js` | `syncRelTypeImpactOptions()`, `relTypeImpactCell()`, and the settings property modal's tick |
| 🌍 | `lang/en/cmdb.php` **+** `lang/pt-BR/cmdb.php` | `impact.blast_*`, `impact.via_*`, `impact.hops_away_*`, `settings.rel_type_impact_*`, `settings.prop_spreads_impact*`, `prop_def.spreads_impact*` — same commit, EN/pt-BR at parity |
| 📄 | `docs/cmdb.md`, this wiki | the design note under UX principle 2 |

⚠️ **Two schema columns, so this needs a Database Verification on an existing install.** Both default to "does not spread", so verifying changes no behaviour on its own.

---

## 2. 🔑 The whole feature is "which edges do you follow?"

Walking a CMDB graph is trivial. Walking the *right* edges is the feature.

Follow everything and a server failure "affects" the building it is located in, the person who manages it, and every device on the same switch. The output is technically a reachable set and practically noise — which is how impact panels earn the reputation of being ignored.

So an edge is only followed if someone has said it carries a failure. Three kinds, and they opt in differently:

| Edge | Opts in via | Direction |
|------|-------------|-----------|
| **Containment** (`parent_id`) | always on | parent → children |
| **Relationship** | `cmdb_relationship_types.impact_direction` | either way — see §3 |
| **object_ref property** | `cmdb_class_properties.spreads_impact` | referenced → holder |

Containment needs no switch because parent semantics in this module are *ontological dependency* — it is the same rule that makes delete cascade. If the parent is gone, the child is gone.

Object references need their own switch because plenty of estates record a dependency as a **field** rather than a relationship: a Database with a *Host Server* property is stating a dependency just as firmly as one with a *depends on* link. Ignoring those under-reports the blast radius exactly where a CMDB is best maintained.

---

## 3. ⚙️ Direction is not a boolean

The trap that makes a single "carries impact" checkbox wrong:

- **`to_from`** — *"A depends on B"*. The row is `from=A, to=B`. **B** failing affects **A**. Impact travels against the arrow.
- **`from_to`** — *"A hosts B"*. The row is `from=A, to=B`. **A** failing affects **B**. Impact travels with the arrow.

Both are ordinary verbs an analyst would write. A boolean would silently get one of them backwards and report the blast radius of a host as empty.

Hence `impact_direction VARCHAR(10)` holding `none` / `to_from` / `from_to`, defaulting to `none`.

🔑 **The UI never says "to_from".** The settings control rewrites its own options from the live verb fields via `syncRelTypeImpactOptions()`, so both impact options share one sentence frame and differ only in which verb reads correctly *from the affected object's side*:

| Stored | Reads as |
|--------|----------|
| `to_from` | "Everything that **depends on** it is affected" |
| `from_to` | "Everything that **is hosted by** it is affected" |

That is why `from_to` is labelled with the **inverse** verb. This follows the design doc's *human-readable vocabulary from day one* rule — the same strings feed the AI prompts.

⚠️ `save_relationship_type.php` coerces an unrecognised value to `none` rather than storing it. An unknown value would drop the edge from every blast radius with nothing on screen to explain why.

---

## 4. 🔑 Breadth-first, because the hop count is the point

The panel groups by distance, so "2 steps away" has to mean *shortest* path — not "wherever the traversal happened to reach it". A depth-first walk would label the same object 2 or 5 hops depending on edge ordering.

`cmdbBlastRadius()` therefore works level by level, and **the first path to reach an object claims it**. That single rule also terminates cycles: `A hosts B`, `B depends on A` is a loop, and the `seen` map means the second visit is dropped. `cmdbImpactEdgesFrom()` issues **four queries per level** (containment, `to_from`, `from_to`, properties) with the whole frontier in an `IN (…)`, so a wide estate costs a handful of queries rather than hundreds.

⚠️ **Caps surface, they do not hide.** `maxNodes` (1000) and `maxDepth` (20) bound pathological estates, and hitting either sets `truncated`, which the panel renders as *"the estate is larger than this list"*. A capped list presented as the complete answer is worse than no list.

---

## 5. 🔒 The company gate, and the guard that would have failed open

The CMDB forbids cross-company links entirely (see [CMDB](CMDB) → Multi-company). So in principle a walk starting from an authorised object can never leave that company, and no filter is needed.

The walk filters anyway. The caller authorises **the root only**; every other object in the result is reached by transitive inference. One malformed row predating the rule would turn the blast-radius panel into a way to enumerate another company's estate, one hop at a time.

`cmdbImpactTenantScope()` resolves the root's company (`NULL` means the default company's — resolve it, or a single-company estate where every row is `NULL` matches nothing) and every query carries `COALESCE(o.tenant_id, ?) = ?`.

⚠️ **This file `require`s `includes/tenancy.php` and does not guard with `function_exists()`.** The first draft did, and it is worth spelling out why that was wrong: had `tenancy.php` not been loaded, `function_exists('isMultiTenant')` would be `false`, the scope would resolve to `null`, and the walk would run **unfiltered across every company** — the guard degrades silently, and not toward safety. A missing require should be a fatal error, not a quietly disabled security rule.

---

## 6. ⚠️ There were already two copies of this walk

Before this change the descendants traversal existed **twice** — once in `api/cmdb/get_object_impact.php` and once, copy-pasted, in `apiCmdbObjectImpact()` in `api/v1/resources/cmdb.php`. Adding transitive logic to one and not the other would have made the UI and the REST API disagree about what "impact" means.

Both now call `includes/cmdb_impact.php`. If you extend the walk, extend it there and both surfaces move together.

🔑 **`cmdbDirectImpact()`'s return shape is frozen.** `GET /cmdb/objects/{id}/impact` is published, and the REST resource maps it to its own key names (`incoming_relationships`, `property`). Add keys; never rename or remove.

---

## 7. ⚠️ An empty blast radius is two different states

*"Nothing depends on this"* and *"nothing in this install is configured to spread impact yet"* produce an identical empty list and call for opposite responses — reassurance versus go and configure it.

Every install that upgrades into this feature starts entirely in the second state, because both columns default to "does not spread". Without the distinction the feature would look broken on the very first object anyone opened after upgrading.

`cmdbBlastRadius()` therefore returns `no_impact_edges_configured`, computed **only when the result is empty** (it is a second pair of counts; there is no reason to pay for it otherwise), and the panel picks the wording from it.

---

## 8. 🧪 Verifying a change here

The engine is pure graph logic over seeded rows, so it tests well without a browser. `tests/cmdb-impact-grades.php` is the committed test for the grades (§10b) and a good template - it builds a small estate, asserts, and removes it. The original walk was checked by a throwaway script in the shipping session (never committed) that built an estate shaped to catch the failure modes rather than to demonstrate success — reproduce that shape:

| Case | Why |
|------|-----|
| A 4-link chain `server → vm → app → service → customer` | the actual point — assert the customer lands at depth 4 |
| An `is located in` relationship on the root | must be **absent**; proves non-impact types are skipped |
| An `object_ref` property with `spreads_impact = 0` | must be **absent**; proves properties opt in |
| The root's **parent** | must be absent — impact goes down the tree, not up |
| The root itself | must never appear in its own blast radius |
| A relationship looping back to the root | must terminate, and must not list the root |
| A `from_to` type | walk from the *host*; the hosted object must appear |

⚠️ **A green suite is not a live run.** After the assertions, hit `api/cmdb/get_object_impact.php?id=…` against real data with a real session — the shipping run found the local estate had every relationship type at `none`, which is exactly what a customer sees after upgrading and which no fixture would have shown.

⚠️ **Rendered markup does not prove the JS parses.** `blastHtml()` is reached only after a fetch resolves, so a syntax error further down `object.js` shows up as a panel that never appears. Parse-check in headless Chrome (`new Function(src)` compiles without executing) **and include a deliberately broken file as a negative control** — the first attempt at this 404'd on the control and reported three cheerful PARSE-OKs that proved nothing.

---

## 9. ⚠️ Upgrading an existing install

1. Run **Database Verification** — it adds both columns.
2. Nothing changes yet. Every relationship type is `none`, so every blast radius is empty and the panel says *"No relationship type or property is set to carry impact yet"*.
3. In **CMDB → Settings → Relationship Types**, set the types that genuinely carry a failure. On a typical estate that is *depends on* and *hosted on*, both `to_from`.
4. Optionally tick *"This is a dependency"* on `object_ref` properties like *Host Server*.

The seed only fires on an install with **no** relationship types, so an existing install keeps its own rows untouched and opts in deliberately. That is the conservative choice: silently deciding that someone's *depends on* means what we assume it means would change what the product tells them about their estate without asking.

---

## 10. 🗺️ "Open as diagram" — the handoff, not a second graph

The obvious way to visualise a blast radius is to draw one on the object page. That would mean **a second node-graph renderer one module away from the one that already exists**, plus a charting dependency the codebase does not otherwise have — and the picture would evaporate the moment you navigated away.

[Network Mapper](Network-Mapper) already draws, saves, versions and exports diagrams of exactly these objects; its *"add related objects"* flow even walks the same three buckets. So the blast radius hands off to it instead.

`api/cmdb/create_impact_diagram.php` runs the walk, lays the result out, and creates the diagram **through `NetworkMapperService::createDiagram()`** so every existing write rule still applies.

🔑 **The two modules stay distinct in purpose.** Network Mapper authors a picture a human composes; the blast radius answers a question about right now. The handoff gives the authoring tool a good starting layout for a question that has just been answered — and the result is an artefact you can rearrange, annotate and attach to a change or an incident review.

**The layout.** Root at the centre, one ring per hop (`IMPACT_DIAGRAM_RING_GAP`), nodes spread evenly around their ring — so the *geometry* carries the same meaning the grouped list carries in words. Even-numbered rings are rotated by half a slot so rings don't line up radially and collide.

**The connectors.** One per node, from whatever it was reached through, so the drawing cannot claim a path the engine did not take. `line_style` is solid for relationships and dashed for containment and property links. `cmdb_relationship_id` is populated where the edge is a real relationship row — which is why `cmdbImpactEdgesFrom()` selects `via_rel_id` (NULL for the two edge kinds that are not rows in that table).

⚠️ **Both module gates are checked.** Reading a blast radius is a CMDB right; creating a diagram is a Network Mapper one. The endpoint calls `requireModuleAccessJson()` for **both**, and the button is rendered from a server-side `analystCanAccessModule(…, 'network-mapper')` so it never appears for someone the endpoint would refuse.

⚠️ **An empty blast radius returns `empty_blast_radius` rather than creating an empty diagram** the analyst then has to find and delete.

⚠️ **`?fit=1`** was added to `network-mapper/diagram.php` for this. A generated layout's extent depends on the size of the estate, so there is no sensible fixed zoom to arrive at. It is honoured once on load and never fights the user's own zooming.

---

## 10b. 🧮 Redundancy-aware grades (#199 Part C)

The walk answers *what is reachable*; `cmdbImpactGrade()` answers *how badly*. It runs at the end of `cmdbBlastRadius()`, so every caller - the CI page, the asset card ([#201](Asset-CI-Link)), `GET /cmdb/objects/{id}/impact`, the diagram, the AI summary - sees the same grades.

| Piece | Where |
|---|---|
| 🗄️ `cmdb_relationship_types.redundancy` | `none` / `membership` / `placement` - one column, so a type is never both |
| ⚙️ `cmdbImpactGrade()`, `cmdbMemberState()`, `CMDB_IMPACT_UNKNOWN_SETTING` | `includes/cmdb_impact.php` |
| 🔌 `api/cmdb/get_relationship_types.php`, `api/cmdb/save_relationship_type.php`, `api/cmdb/impact_settings.php` | the type's redundancy (refused without an impact direction); the Impact setting (`Cap::CMDB_IMPACT`) |
| 🖥️ `cmdb/object.js` | `gradeHtml()`, `gradeCountsHtml()`, `limitsHtml()`; the tile counts only *affected* |
| 🧪 `tests/cmdb-impact-grades.php` | the design's example, both settings, a whole-cluster loss, and "no type marked = exactly as before" |

**The algorithm.** Collect every impact edge inside the reached subgraph (one more `cmdbImpactEdgesFrom()` call over the reached ids) and label it by its type's `redundancy`. Build *members of* / *groups of* from **all** membership relationships, because a group's other members are exactly the ones the failure did not reach. Then iterate to a fixpoint. Per target, per incoming edge:

- ordinary: the source's grade
- placement, source **affected**: *may be interrupted* if another member of any of the source's groups is up (or assumed), *unknown* if only unknown ones remain, else *affected*
- membership, source **affected** or **may be interrupted**: *redundancy reduced* if another member remains, else the source's grade (or *unknown*); a source that is only *redundancy reduced* does not reduce its group

The target takes the most severe established grade (`cmdbImpactGradeRank()`); unknown paths go into `unknown_via`, and become the grade only when nothing else is established. Grades only rise as more members are lost, so the loop settles; it is capped at 50 rounds.

**Output (additive):** each node gains `grade`, `grade_via` and `unknown_via` (and `via_type_id`); the result gains `grades_used`, `grade_counts` and `limits` (`quorum`, `storage`, `capacity`, `placement_rules`, `{code: assumed_available, names}`, `truncated`).

- **TRAP: no marked type means no change.** `grades_used` is false, every node is `affected`, and `limits` is empty - an upgraded install reads exactly as before.
- **TRAP: placement is for highly available roles only.** Part B gives a clustered VM and a non-clustered one different *runs on* types for this reason.
- **`cmdbMemberState()` returns null today** (nothing records a CI's state). Part B will answer it from discovery for source-bound CIs: *up*, *down*, or *unknown* for a host the last report could not read. The setting decides what null counts as.

## 10c. 🔌 Redundant supply and several failed CIs (after 6.8.0, #523)

Design: [CMDB redundant supply - Design](CMDB-Redundant-Supply-Design) (agreed 14 Dec 2026).

| Piece | Where |
|---|---|
| 🗄️ `cmdb_relationship_types.redundancy = 'supply'` | the same column; `CmdbSchemaService::saveRelationshipType()` accepts it (and, like the others, refuses it without an impact direction) |
| ⚙️ `cmdbBlastRadiusMany($conn, array $rootIds, $tenantScope, ...)` | `includes/cmdb_impact.php` - `cmdbBlastRadius()` is now this with one root |
| ⚙️ the `supply` branch in `cmdbImpactGrade()` | same file; `$roots` may be an int or a list |
| 🔌 `api/cmdb/get_object_impact.php?id=&also=` | each extra CI must exist, be readable and be in the same company |
| 🔌 `GET /cmdb/impact?objects=` | `apiCmdbImpactMany()` in `api/v1/resources/cmdb.php` |
| ⚙️ `ChangesService::ciPicture()` | *could affect* = one combined walk per company over the linked CIs |
| 🖥️ `cmdb/object.js` | `alsoFailed`, `openAlsoFailed()`, `removeAlsoFailed()`, `setAlsoInUrl()` |
| 🧪 `tests/cmdb-redundant-supply.php`, `tests/cmdb-impact-scenario.php` | the requester's table and five cases; the page, REST and change over HTTP |

**Several roots.** The walk starts with every failed CI already *seen* and on the first frontier, so none of them is listed as affected and each reached node's `depth` is its distance from the nearest one. Grading starts with all of them `affected`:

```php
$rootIds   = array_values(array_unique(array_map('intval', $rootIds)));
$seen      = array_fill_keys($rootIds, true);
$frontier  = $rootIds;
...
$grade = array_fill_keys($roots, 'affected');
```

That is the whole point of #523: **the union of two single failures** gives SERVER-A *redundancy reduced* twice; one combined walk gives *affected*.

**The supply rule.** Like membership, a consumer's supplies are read from **all** supply relationships (the ones that still work are exactly the ones the walk did not reach). For a supply edge, the consumer is judged across all of its supplies at once:

```php
if ($e['kind'] === 'supply') {
    // lost = graded affected; shaky = may_be_interrupted; the rest are checked with
    // $alternatives() (up / assumed / unknown; a recorded "down" counts as lost)
    if ($alive) {
        if (!$lost && !$shaky && $downCount <= 0) { continue; }   // nothing of its supply was lost
        $got = 'redundancy_reduced';
    } elseif ($shaky) { $got = 'may_be_interrupted'; }
    elseif ($alt['unknown']) { $unknownVia[$e['from']] = true; continue; }
    else { $got = 'affected'; }
```

- It runs **before** the ordinary "a source graded unknown makes this path unknown" rule: one unknown UPS must be weighed against the other supplies, not decide on its own.
- A supply that is itself only *redundancy reduced* still counts as up.
- **Shared upstream** needs no special code: two PDUs on UPS-A are both graded *affected* by the ordinary walk before the server's supply rule looks at them.
- When a supply type was used, `limits` gains `supply_switching`.

**The supplier is the side whose failure reaches the other**, read from the type's direction (`to_from`: *SERVER-A is powered by UPS-A* - the `to` side supplies). Supplier rows are filtered to the walk's company and exclude retired CIs (`cmdbNotRetiredSql()`), like every other edge.

**TRAPs found while building**

- **`analystCanAccessCmdbObject()` lets an administrator through for any id - even one that does not exist.** `get_object_impact.php` checks each `also` id exists first, or a mistyped one would vanish from the scenario without a word (caught by `tests/cmdb-impact-scenario.php`).
- **`cmdb/object.js` has a top-level `let history`** (the CI's change history, #508), which hides the browser's own. The scenario's address is written with `window.history.replaceState()` - a bare `history.replaceState` throws and the panel never updates.

**Design decisions (#523)** - all five were answered *a* by the requester on 14 Dec 2026, which were my recommendations: any one supply is enough (no N-of-M yet); one generic kind, not power only (so its name and help never say "power"); started from a CI's page; the URL is the saved scenario; changes switch to the combined walk straight away.

## 11. ⬜ Not built yet

- **Prose summary of the blast radius.** `docs/cmdb.md` V2 §1 — the walk now returns hop counts and how each object was reached, so this is a prompt change, not a traversal.
- **An in-page graph visualisation.** The panel itself is a grouped list, and that is now a settled choice rather than a gap — **§10 above ships the picture** by handing off to [Network Mapper](Network-Mapper) instead of adding a second renderer and a charting dependency here. `docs/cmdb.md` V2 §4 records why.
- **Impact-weighted ticket priority.** iTop derives priority from impact × urgency fed by the CMDB. FreeITSM has no `urgency` concept at all — it would be a tickets-side change.
- ~~**Impact on the change record.**~~ *Built after 5.19.0 ([#509](https://github.com/edmozley/freeitsm/issues/509)): a change lists the CIs it touches and the union of their blast radius - see [Change Management - Developer Guide](Change-Management-Developer-Guide#configuration-items-after-5190-509). Since 6.8.0 its *could affect* is one combined walk over the linked CIs (§10c, #523).*
- **Status-page linkage.** `status_services` and `cmdb_objects` know nothing about each other, so a CI outage cannot propose the status update.
