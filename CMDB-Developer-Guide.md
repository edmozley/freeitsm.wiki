# CMDB — Developer Guide

The foundations: how a configuration item is modelled, why there are two entirely separate kinds of link, where the write rules actually live, and the rules you cannot break without breaking something else.

Read this before the feature guides. The siblings are [Impact analysis](CMDB-Impact-Analysis-Developer-Guide) (the blast radius) [Multi-tenancy](Multi-Tenancy-Developer-Guide) (§7 here is a summary of it) and the [CMDB assistant](CMDB-Assistant-Developer-Guide). The user-facing page is [CMDB](CMDB); the design doc and roadmap is [`docs/cmdb.md`](https://github.com/edmozley/freeitsm/blob/main/docs/cmdb.md).

---

## 1. 📁 The files involved

Colour key: 🗄️ schema · ⚙️ engine · 🔌 API · 🖥️ UI · 🎨 CSS · 🌍 i18n · 🧪 tests · 📄 docs

| 🎨 | File | What it does |
|---|---|---|
| ⚙️ | `includes/services/cmdb.php` | **`CmdbService` — the shared write rules.** Object create/update/delete and relationship create/delete. Both the UI endpoints and the REST API call it; it validates and writes, never emits HTTP |
| ⚙️ | `includes/cmdb_impact.php` | the blast radius + the three direct-impact buckets — see the [impact guide](CMDB-Impact-Analysis-Developer-Guide) |
| ⚙️ | `includes/cmdb_audit.php` | the data-quality checks |
| 🗄️ | `database/freeitsm.sql` | the 8 `cmdb_*` tables, their FKs, and the seeded relationship verbs |
| 🗄️ | `includes/db_verify_schema.php` | the same columns for the upgrade path. ⚠️ **columns + PK only** — UNIQUE keys and FKs are not generated from here |
| 🔌 | `api/cmdb/save_object.php` · `delete_object.php` | thin wrappers over `CmdbService` |
| 🔌 | `api/cmdb/save_class.php` · `save_class_property.php` · `save_relationship_type.php` (+ their `delete_`/`get_` twins) | the admin surface. **Not** in the service layer — UI-only, see §4 |
| 🔌 | `api/cmdb/get_object.php` · `get_objects.php` · `search_objects.php` | reads for the detail page, browse table and pickers |
| 🔌 | `api/cmdb/get_object_impact.php` · `get_object_tickets.php` · `get_audit.php` | the synthesis panels |
| 🔌 | `api/cmdb/create_impact_diagram.php` | **the handoff to [Network Mapper](Network-Mapper)** — turns a blast radius into a real diagram. Checks *both* module gates, see the [impact guide](CMDB-Impact-Analysis-Developer-Guide) §10 |
| 🔌 | `api/cmdb/generate_object_summary.php` (its message from `includes/cmdb_summary_prompt.php`) · `ai_suggest_properties.php` · `ai_suggest_questions.php` · `_ai_helpers.php` | the AI surface |
| ⚙️ | `includes/cmdb/assistant.php` · `assistant_proposals.php` · `api/cmdb/assistant.php` | the CMDB assistant (5.3.0) - see [CMDB assistant - Developer Guide](CMDB-Assistant-Developer-Guide) |
| 🔌 | `api/cmdb/get_ai_settings.php` · `save_ai_settings.php` · `test_ai_key.php` | provider / key / model, stored in `system_settings` under `cmdb_ai_*` |
| 🔌 | `api/v1/resources/cmdb.php` | REST v1. Mirrors the UI through the same service |
| 🖥️ | `cmdb/index.php` + `browse.js` | class sidebar + object table |
| 🖥️ | `cmdb/object.php` + `object.js` + `options-editor.js` | the detail page — hero, the four headline numbers, blast-radius chain, the merged **Connections** panel, Details, activity, and every editor incl. the property-definition modal. `object.php`'s header comment carries the layout rationale |
| 🖥️ | `cmdb/settings/index.php` + `settings.js` + `manifest.php` | classes, properties, relationship types, AI |
| 🖥️ | `cmdb/audit.php` + `audit.js` | data quality |
| 🖥️ | `cmdb/includes/header.php` | the module nav — `$current_page` drives the active state |
| 🖥️ | `cmdb/help.php` | the in-module help guide — **14 sections** with sticky scroll-spy nav |
| 🌍 | `lang/en/cmdb.php` **+** `lang/pt-BR/cmdb.php` | 667 keys each, same commit. ⚠️ Some object-page keys are built by **concatenation** (`'cmdb.conn.tally_' + kind + '_one'`), so a grep for literal `'cmdb.x.y'` will not find them — see §9 |

---

## 2. 🔑 Two kinds of link, and they are not interchangeable

This is the single most important thing to understand, and getting it wrong produces a model that looks fine and behaves badly.

**Containment — `cmdb_objects.parent_id`.** Ontological dependency: the child *is part of* the parent and cannot outlive it. A NIC in a server, a database on an instance. One parent, forming a strict tree.

**Relationships — `cmdb_object_relationships`.** A user-defined verb between two objects, both of which exist independently. *depends on*, *connects to*, *hosted on*. Many-to-many, no ownership implied.

The consequences are load-bearing:

- **Deleting an object deletes its whole descendant subtree.** That is correct precisely because parenthood means ontological dependency. Relationships are only unlinked, never followed into a delete.
- **Impact travels down containment automatically**, but along a relationship only if its type is configured to carry impact. A parent failing takes the children by definition; "A is managed by B" implies nothing.
- **Parent assignment is cycle-checked** (`validateParent()`, walking up to 100 hops); relationships are not, because a cycle of relationships is legitimate.

🔑 **When in doubt, ask "if I deleted the parent, should this vanish?"** Yes → containment. No → relationship.

⚠️ **A relationship row is directional, and the UI can write it either way.** `cmdb_object_relationships` stores `from_object_id` / `to_object_id`, and the detail page's add-relationship modal offers a direction switch — picking *"the other one does it"* simply swaps which end is `from`. There is **no `direction` column and no second row**; the inverse reading comes from `cmdb_relationship_types.inverse_verb` at render time (the add-relationship preview). The Connections panel names both ends with the **forward** verb on both sides - `cmdb.conn.relationship_statement`, *"{source} {verb} {target}"* - because a configured verb cannot be inflected round a translated "this" ([PR #297](CMDB-Relationship-Wording-PR-Review)). Anything that creates a relationship must therefore decide which end is the subject rather than assuming the current object is.

There is a third, quieter kind: an **`object_ref` property**, which is a typed pointer at another object. It is a *field*, not a link — but the module treats it as a real connection for impact and for the audit, because in practice that is how a lot of estates record dependencies.

---

## 3. 🗄️ The data model

Eight tables. `class_key` and `property_key` are **immutable once created**; display labels are freely editable, so renaming never breaks a reference.

| Table | Notes |
|-------|-------|
| `cmdb_classes` | a type of thing. `class_key` immutable, `name` editable |
| `cmdb_class_properties` | property definitions. `property_type` ∈ text / number / date / boolean / dropdown / object_ref; `target_class_id` only for `object_ref`; `is_required`; `spreads_impact` |
| `cmdb_class_property_options` | dropdown values with optional colour |
| `cmdb_objects` | instances. `parent_id`, `is_planned`, `ai_summary`, **`tenant_id`** |
| `cmdb_object_properties` | **values, strongly typed** — `value_text` / `value_number` / `value_date` / `value_boolean` / `value_object_id`, one populated per row |
| `cmdb_relationship_types` | the verb library. `verb` + `inverse_verb` + `impact_direction` |
| `cmdb_object_relationships` | edges. Unique on (from, to, type) |
| `cmdb_icons` | curated icon lookup |

A ninth table, **`ticket_cmdb_objects`**, carries the ticket ↔ CI links. It is not `cmdb_`-prefixed because it belongs to neither module outright, and both ends are company-checked on write.

⚠️ **Values are stored in typed columns, not a single stringly-typed one.** A "blank" value therefore means *all five columns are NULL* — which is exactly what the audit's required-field check has to test for, and why `op.id IS NULL OR (…all five IS NULL)` is the correct emptiness test rather than `= ''`.

⚠️ **Only `cmdb_objects` carries `tenant_id`.** Classes, properties, options and relationship types are install-wide admin config; the child tables inherit their company through their object.

---

## 4. ⚙️ Where the write rules live, and what deliberately isn't there

`CmdbService` owns **objects and relationships** — the parts that genuinely have two callers (the UI endpoints and REST v1). It takes an `ActorContext` plus canonical input, validates, writes, and throws `ServiceError`. It never emits HTTP.

**Classes, property definitions and relationship types** have their own service since 5.3.0 ([#313](https://github.com/edmozley/freeitsm/issues/313)): `CmdbSchemaService` in `includes/services/cmdb_schema.php` (`createClass`, `saveClass`, `saveProperty`, `saveRelationshipType`, plus `cmdbPropertyTypes()` - the one list of property types - and `cmdbPropertyValueHome()`). Until then they lived inside the three settings endpoints with one writer; the **Starter classes** button and the CMDB assistant made them three, so they moved. The endpoints are thin calls with byte-identical responses (`tests/cmdb-schema-service.php` compares them). The service does not check capabilities - the endpoints check the session, the plan engine checks each line - and `$opts['emit'] = false` hands back the `wf_emit` events for a bulk caller to send after its commit.

**Plans** (`includes/cmdb/schema_plan.php`): `cmdbPlanResolve()` marks every class, property and relationship type in a proposed schema *create / exists / conflict / invalid* with a reason (classes match by key or by name with plural folding, properties by key or label, relationship types by verb or inverse verb; a class named like a record type is refused in favour of the property type; add-only - nothing existing is changed); `cmdbPlanApply()` resolves again, checks each line's capability, and creates the ticked lines in **one transaction** (relationship types, then classes, then properties, so an Object Reference finds its new target), idempotently. The Starter classes plan is `includes/cmdb/starter_classes.php`; the preview is `assets/js/cmdb-schema-preview.js` (`CmdbSchemaPreview.open()`); the endpoint `api/cmdb/schema_plan.php`. Test: `tests/cmdb-starter-classes.php`.

Still **outside** a service: **CMDB ↔ ticket links** - API-only, with no UI twin. 🔑 **The rule is "share what has two callers", not "share everything".**

The service accepts **two property input shapes** and normalises both: `properties` as a `{property_key: value}` map (REST's canonical form) and `property_values` as an id-addressed list (what the UI's inline editors send). Entries whose `property_id` isn't in the class are dropped rather than rejected, matching the UI's original behaviour.

Canonical behaviour, wherever the write came from: class is **immutable after creation**; parents are cycle-checked; required properties are enforced on create but only on *touched* properties on update (so inline editing one field doesn't fail on an unrelated blank); and every value is validated per type — numbers numeric, dropdowns against the option list, dates parsed, `object_ref` checked for existence, target class, and no self-reference.

---

## 5. ⚠️ Delete is explicit, not a foreign-key cascade

`deleteObject()` removes the descendant tree by hand: nulls inbound `object_ref` values, deletes properties, cleans Network Mapper nodes and connectors, deletes relationships both directions, removes ticket links, then deletes the objects.

🔑 **It does not rely on FK cascades, because they may not exist.** Installs grown through Database Verification have no CMDB foreign keys at all — `db_verify_schema.php` generates columns and primary keys, not FKs. Any cleanup that trusts a cascade works on a fresh `freeitsm.sql` install and silently leaves orphans on an upgraded one.

That asymmetry is worth holding onto generally: **a fresh install and a Verify-grown install are not the same database.** It is why the audit's broken-reference check can never fire on a fresh install and matters on an upgraded one.

---

## 6. 🔒 Capabilities

Four, in `includes/capabilities.php`:

| Capability | Gates |
|---|---|
| `cmdb.manage` | umbrella |
| `cmdb.classes` | the CI schema itself — classes and property definitions |
| `cmdb.relationship_types` | the verb library |
| `cmdb.ai` | AI provider + API key |

Every endpoint additionally calls `requireModuleAccessJson('cmdb')`. Settings tabs are filtered through `settingsManifestFor('cmdb')`, so a tab an analyst may not see is never rendered rather than merely hidden.

---

## 7. 🔒 One company per CI, and no shared CIs

Configuration items are company-scoped and — unlike knowledge articles — **there is no "shared with everyone" CI**. That one decision drives the rest:

- a CI's **parent**, its **relationships** and every **`object_ref` property** must point within the same company;
- **the rule binds staff who can access every company too.** A permission check alone would not stop them — they can legitimately reach both sides — and a cross-company link is a side channel even when the far CI is unreadable, because you can still confirm it exists;
- a CI outside scope is reported as **not found**, never forbidden, so the app never confirms it exists.

⚠️ `NULL tenant_id` means **the default company's**, not "shared". On a single-company install every row is NULL, so any comparison must resolve NULL to the default company id first or it matches nothing.

⚠️ **Moving a CI between companies is deliberately not possible.** Tickets and changes have it; a CI sits in a tree with links hanging off it, so a move must decide the fate of its parent, children and every relationship — and either default is wrong. A misfiled CI is deleted and recreated.

---

## 8. 🤖 The AI surface

**Three** features, all using the module's own provider/key (separate from Knowledge, Forms, Workflows — deliberately, for per-feature billing visibility). Configured through `get_ai_settings.php` / `save_ai_settings.php` / `test_ai_key.php` and the shared [AI Providers](AI-Providers) panel:

- **Object summary** (`generate_object_summary.php`) — 2–3 sentences, cached on `ai_summary` + `ai_summary_generated_at` so page views cost nothing. The prompt is locked down to factual prose: no speculation, no markdown, no bullets. The user message is built by `cmdbObjectSummaryMessage()` in `includes/cmdb_summary_prompt.php` (5.1.0), so a test can read it without calling an AI. 🔴 **TRAP:** every relationship goes in as a sentence naming both ends with the **forward** verb, source first (*VM-A runs on HOST-A*), and the system prompt says never to reverse one - the inverse verb with the other object as subject told the AI a VM hosts its host ([write-up](CMDB-Relationships-Read-Backwards)).
- **Suggest properties** (`ai_suggest_questions.php` → `ai_suggest_properties.php`) — a two-stage wizard that asks clarifying questions first, then proposes properties. Auto-creates a missing target class when it suggests an `object_ref`.
- **The CMDB assistant** *(5.3.0, [#313](https://github.com/edmozley/freeitsm/issues/313))* (`includes/cmdb/assistant.php`, `assistant_proposals.php`, `api/cmdb/assistant.php`, `assets/js/cmdb-assistant.js`) - a conversation about one company's CMDB in a slide-in panel on every CMDB page. It interviews the analyst, remembers facts per company (`cmdb_ai_facts`, shared; the conversation itself is private per analyst), and proposes classes, properties and relationship types (through the plan engine in §4, add-only) and configuration items (through `CmdbService`, in the analyst's active company), each applied after a preview. Gated by module access + `cmdb.classes`; the button shows only when `aiFeatureReady($conn, 'cmdb_ai')`. Everything else is in its own page: **[CMDB assistant - Developer Guide](CMDB-Assistant-Developer-Guide)**.

⚠️ **`docs/cmdb.md` lists a third, *suggest a relationship*, that was never built** — there is no endpoint for it. If you are working from the design doc, check `api/cmdb/` before assuming a feature exists.

🔑 **The AI reads your vocabulary directly.** Class names, property labels and relationship verbs go straight into the prompts, which is why the design doc insists on plain English (`depends on`, not `DEP`). Obscure abbreviations would force a glossary layer later.

---

## 9. 🧪 Verifying a change here

- **Test the service, not the endpoint.** `CmdbService` is where the rules are; a fixture-driven test against it in a rolled-back transaction covers both callers at once.
- ⚠️ **A fresh install and a Verify-grown install differ in their foreign keys.** If your change relies on referential integrity, decide which one you are relying on, and reproduce the other shape in a fixture (`SET FOREIGN_KEY_CHECKS = 0`) rather than assuming.
- ⚠️ **Pair every "cannot do X across companies" test with a positive control** — a same-company case that must succeed. A blanket failure passes the negative half perfectly.
- ⚠️ **Check EN/pt-BR key parity in the same commit.** An EN-only key falls back silently; nothing errors.
- ⚠️ **Parity is not enough — audit the PLACEHOLDERS too.** A key can exist in both files and still be broken: promoting the object page added `{depth}` to `impact.blast_headline_other` in EN only, and parity passed that perfectly because the key was present on both sides. A pt-BR reader would simply never have been told how far the failure reached. Compare the `{token}` set of every shared key, both directions.
- ⚠️ **Keys assembled by concatenation are invisible to a grep.** `'cmdb.conn.tally_' + kind + (n === 1 ? '_one' : '_other')` produces six real keys that no scan for literal `'cmdb.…'` will list. Assert those by name.
- 🔑 **Prove there are no unresolved keys by reading the RENDERED page**, not the source: a missing key falls back to its own name, so scraping `document.body.innerText` for `/cmdb\.[a-z_.]+/` catches exactly the failure that is invisible in code review.
- ⚠️ **Rendered markup does not prove the JS parses.** Parse-check in headless Chrome with a deliberately broken file as a negative control.

---

## 10. ⬜ Known gaps

⚠️ **`docs/cmdb.md` is a design doc, not a status report.** It was written before the build and describes intent; divergences are tagged there but this list is the reliable one.

- **No tree view.** `docs/cmdb.md` UX principle 7 promises two browse modes; only the flat per-class list exists. Hierarchy navigation happens on the detail page instead (breadcrumb, and the parent/descendants column of the Connections panel), which has covered the need so far.
- **No "suggest a relationship" AI feature** — designed in the doc, never built. See §8.
- **No class inheritance.** Classes are flat by design in v1; `docs/cmdb.md` V2 §2 sketches an optional `parent_class_id`.
- **No versioning** of property values — there is no history of what a CI used to say.
- **No discovery/sync** into the CMDB. vCenter, Intune and the asset scripts feed *Assets*, not this module.
- **No CSV import.** Only the demo-data importer exists. Probably the single biggest adoption blocker.
- **Foreign keys are unguarded** on Verify-grown installs — see §5.

---

## 11. 🔗 Links in a text value, and the breadcrumb's class link

*PR [#522](https://github.com/edmozley/freeitsm/pull/522) and PR [#532](https://github.com/edmozley/freeitsm/pull/532), both by @Dr4inder. The user's view: [CMDB](CMDB) - § Details.*

### A web address in a text property is a link

`propValueHtml()` in `cmdb/object.js` draws a property's value on the detail page. A `text` value goes through `linkifiedText()`, and a value that came back with a link in it gets an edit button of its own:

```js
if (p.property_type === 'text') {
    const html = linkifiedText(p.value);
    // A click on the link follows it, so a value with a link gets an edit button of its
    // own. It needs no handler: wireProps() opens the editor for any click not on a link.
    if (!html.includes('<a ')) return html;
    const label = esc(window.t('cmdb.details.edit_value', { label: p.label }));
    return html + '<button type="button" class="o2-edit" title="' + label + '" aria-label="' + label + '">' +
        '<svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M17 3a2.85 2.83 0 1 1 4 4L7.5 20.5 2 22l1.5-5.5Z"/></svg>' +
        '</button>';
}
```

`linkifiedText()` escapes everything, the addresses included, and only ever builds its own `<a>`:

```js
function linkifiedText(text) {
    const s = String(text ?? '');
    let html = '', last = 0;
    for (const m of s.matchAll(/https?:\/\/[^\s<>"']+/gi)) {
        let url = m[0].replace(/[.,;:!?]+$/, '');
        if (url.endsWith(')') && !url.includes('(')) url = url.slice(0, -1);
        html += esc(s.slice(last, m.index)) +
            '<a class="o2-url" href="' + esc(url) + '" target="_blank" rel="noopener noreferrer">' + esc(url) + '</a>';
        last = m.index + url.length;
    }
    return html + esc(s.slice(last));
}
```

The rules, each one a check in `tests/cmdb-text-links.php`:

- **Only `http://` and `https://`.** The pattern starts with the scheme, so `javascript:` and `data:` addresses never match and stay text. Do not widen it to "anything with a colon".
- **Trailing sentence punctuation stays outside** (`.,;:!?`), so *see https://vendor.example/portal.* links the address without the full stop.
- **A closing bracket the address did not open stays outside**, so *(https://help.example/x)* does not swallow the `)`, but `https://en.wikipedia.org/wiki/Foo_(bar)` keeps its own.
- **New tab, `rel="noopener noreferrer"`**, so the opened page gets neither `window.opener` nor the CI's address as a referrer.
- **The browse table is untouched.** `cmdb/browse.js` still shows text values as plain text; only the detail page links them.

### Editing a value that holds a link

`wireProps()` already ignored clicks on links, because record and object references were links before this:

```js
function wireProps() {
    document.querySelectorAll('.o2-prop-val').forEach(cell => {
        cell.addEventListener('click', e => {
            if (e.target.closest('a')) return;          // following a reference, not editing
            if (cell.querySelector('input, select')) return;
            beginEdit(cell);
        });
    });
}
```

So the pencil needs no handler of its own: it is a `<button>`, not an `<a>`, so its click reaches `beginEdit()` like a click on any other part of the field. `beginEdit()` fills the input from `p.value`, the stored text, never from the rendered HTML - so the editor shows the address exactly as typed. A text value with no address gets no pencil and edits on a click, as before. The label is `cmdb.details.edit_value` (`'Edit {label}'`) in `lang/en/cmdb.php`; the styles `.o2-url` and `.o2-edit` sit in the inline `<style>` of `cmdb/object.php`, with font sizes as `--font-size-*` tokens and colours as theme tokens.

### The breadcrumb's class link

`breadcrumbHtml()` linked the class to `./#class-20`. The Browse page reads its state from the query string, not the hash, so that opened Browse on no class at all. It now builds the same parameter the list writes:

```js
// The list reads its class from ?class= (browse.js readUrlState); a #class- link opened it on no class.
'<a href="./?class=' + encodeURIComponent(obj.class_id) + '">' + esc(obj.class_name) + '</a>' +
```

The reader it has to agree with, `readUrlState()` in `cmdb/browse.js`:

```js
function readUrlState() {
    const q = new URLSearchParams(window.location.search);
    return {
        classId: parseInt(q.get('class') || '', 10) || null,
        search: q.get('search') || '',
```

and the writer, `stateQuery()`, which uses `class` for the page address and `class_id` for the API call:

```js
q.set(forApi ? 'class_id' : 'class', activeClass.id);
```

If you ever rename the page parameter, change `stateQuery()`, `readUrlState()` and `breadcrumbHtml()` together. `tests/cmdb-breadcrumb-class.php` runs the shipped `breadcrumbHtml()` and `readUrlState()` against each other, so it fails if they drift apart.

`object.js` is `?v=22` in `cmdb/object.php` after both PRs.
