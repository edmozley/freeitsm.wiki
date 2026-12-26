# 🧪 Developer Tests — Forms

Part of [Developer Tests](Developer-Tests). Eight suites covering the Forms
module: how a question keeps its identity when a form is edited, how conditions
are evaluated in two languages at once, how a form is laid out, and the three
things a lookup field made newly possible.

| Test | Needs |
|---|---|
| [`forms-logic/run.php`](#testsforms-logicrunphp) | Database, optionally headless Chrome |
| [`form-layout.php`](#testsform-layoutphp) | Nothing |
| [`forms-duplicate.php`](#testsforms-duplicatephp) | Database (ZZDUP forms, removed) + HTTP |
| [`field-widths-agree.php`](#testsfield-widths-agreephp) | Nothing |
| [`form-class-collisions.php`](#testsform-class-collisionsphp) | Nothing |
| [`form-drafts.php`](#testsform-draftsphp) | Database |
| [`form-audiences.php`](#testsform-audiencesphp) | Database |
| [`forms-lookup/run.php`](#testsforms-lookuprunphp) | Database (read-only) |
| [`forms-lookup-portal-submit.php`](#testsforms-lookup-portal-submitphp) | A disposable database |
| [`catalogue-card.php`](#testscatalogue-cardphp) | A disposable database (+ HTTP) |
| [`catalogue-items.php`](#testscatalogue-itemsphp) | A disposable database + HTTP |

---

## `tests/forms-logic/run.php`

### What it tests

Two quite different things.

**Field identity.** Editing a form used to sync its fields *by position*. Drag a
question and the labels were rewritten while the stored answers stayed where they
were — so every historic submission silently began reading against the wrong
question, and removing a field hard-deleted the last one's answers. Fields are
now identified by id.

**The condition evaluator.** Conditional visibility exists **twice**:
`includes/form_logic.php` decides on submit, `assets/js/form-logic.js` shows and
hides as someone types. Two copies that disagree is the entire risk.

### How it works

For identity, it does the thing you cannot do by reading code: records a real
submission, edits the form *the way the builder does*, then reads the answers
back and checks they are still attached to the questions they were given to.

For the evaluator, it runs **the same table of cases through both copies** and
compares the answers. The JS half is driven through headless Chrome.

It does **not** use the single-transaction trick other suites use — `FormsService`
opens its own transactions and MySQL has no nested ones. Instead it creates
throwaway forms prefixed `ZZ_TEST_` and removes them in a `finally` block.

### Run it

```
php tests/forms-logic/run.php
```

### Reading the result

Ends with a pass/fail count. **Watch for `SKIPPED`**: without headless Chrome the
entire JavaScript half is skipped, and it says so rather than quietly passing.
A green run with that section skipped has proved only half of what you wanted —
it has not compared the two evaluators at all.

### If it fails

- **An identity assertion** — something in `FormsService::syncFields()` has gone
  back to matching on position or order. This is the serious one: it corrupts
  historic submissions silently, so treat a red here as blocking.
- **An evaluator mismatch** — the two copies have drifted. The failure names the
  case. Fix whichever side is wrong, and remember the change has to land in
  *both* `includes/form_logic.php` and `assets/js/form-logic.js`.

---

## `tests/forms-duplicate.php`

**After 7.1.0, [#597](https://github.com/edmozley/freeitsm/issues/597).** Duplicating a form ([Forms - Duplicating a form](Forms#duplicating-a-form-after-710-597)): a ZZDUP form with three questions (one conditional), a layout, an audience, a collection, published and with an approver is duplicated - the copy has the title asked for, version 1 and no parent, is not in the catalogue, in no collection, keeps the approval, has the same questions as new rows, its condition and layout pointing at its own questions, the audience, and no submissions; the original is untouched; no title gives *Copy of ...*. Then a new version of the original (the shared copy) is still version 4 of the chain, in the catalogue and in its collection. The endpoint duplicates too. 18 checks; every ZZDUP form removed in `finally`.

```
FREEITSM_TEST_DATABASE=<test db> FREEITSM_TEST_URL=<test install> php tests/forms-duplicate.php
```

## `tests/form-layout.php`

### What it tests

A form's **layout** as an object separate from its questions, so a form can be
re-laid-out without touching a question. Two things have to hold and neither
would fail loudly:

1. A form with **no stored layout** must derive exactly what it already draws.
   Every form predating the feature stores `NULL`, so a wrong derivation would
   silently re-lay-out every existing form on every install.
2. A stored layout must **never drop a question**. The case that matters is a
   field added or retired *after* the layout was saved — a field the layout does
   not mention would simply never render.

### How it works

Pure logic, no database. It builds synthetic field lists with a small `fld()`
helper, derives layouts from them and reconciles stored layouts against changed
field lists, asserting on the result.

### Run it

```
php tests/form-layout.php
```

43 assertions.

### Reading the result

All `ok`, ending `43 passed, 0 failed`.

### If it fails

A derivation failure means an existing form would be re-laid-out on upgrade —
compare what the derivation produced against what the pool order says it should.
A reconciliation failure means a question can vanish from a form; look at how
`FormsService` merges stored cells with the live field pool, particularly for
fields that are new or retired.

---

## `tests/field-widths-agree.php`

### What it tests

Field widths are expressed in **twelfths**, and the mechanism has two halves that
must both be right.

**The list of permitted widths** is written down in more than one place —
`FormsService::FIELD_WIDTHS` (what may be saved) and `WIDTHS` in
`assets/js/form-logic.js` (what the fillers render) — and they must agree. The
builder must *defer* to `FormLogic` rather than declare a third list.

**The grid container**, which is what makes a width mean anything. A field can
carry `data-width="6"` all it likes; unless its parent is the 12-column grid, it
spans the row. So for each of the three surfaces that draw a form — the analyst
filler, the portal and the builder preview — the test checks the container class
is really emitted, a stylesheet really defines it as `display: grid`, the page
really loads that stylesheet, and it has a rule for **every** width the service
will accept.

### How it works

Source reading and pattern matching. It also asserts structural rules about the
list itself: the default must be on it and must be the full row (so *absent*
means *unchanged*), and every width must have a **partner that completes the
row** — 9 with 3, 8 with 4, 6 with 6. Note that is not the same as "12 is
divisible by the width": 9 and 8 are on the list precisely because asymmetric
pairs are what a real document wants.

### Run it

```
php tests/field-widths-agree.php
```

44 assertions.

### Reading the result

All `ok`, ending `44 passed, 0 failed`. The two `CONTROL` lines at the end prove
the comparison itself works.

### If it fails

- **"form-logic agrees with the service"** — you added or removed a width in one
  place. The detail line prints both lists side by side. Neither half errors on
  its own: a width in the builder but not the service is offered and then refused
  on save; a width in the service but not `form-logic` saves and renders as full.
- **"…has a rule for width N"** — you added a width to the list but not to one of
  the three grid stylesheets. It will render full width on that one surface only.
- **"emits the container class"** — a container class was renamed in the markup
  but not the stylesheet, or vice versa. This is the check that exists because
  the portal shipped with `class="cat-form-table"`, a class defined in no
  stylesheet at all, while its real grid sat unreferenced in `self-service.css`.

---

## `tests/form-class-collisions.php`

### What it tests

That the Forms module's CSS class names do not collide with rules in the
stylesheets every page already loads.

It exists because a table question was given `class="form-grid"`, and `inbox.css`
had long defined `.form-grid { display: grid; grid-template-columns: 1fr 1fr; }`.
Every Forms page loads `inbox.css`, so the `<table>` became a two-column grid and
its `<thead>` and `<tbody>` were laid out **side by side**.

⚠️ **Every test passed at the time.** The markup was correct, the column ids were
correct — because the rendering harness did not load `inbox.css`. *A harness
missing a stylesheet the real page loads is not a rendering environment*, and it
will report a broken screen as perfect.

### How it works

It parses the class names each stylesheet *defines*, and the class names the
Forms pages *emit*, and looks for overlap. `form-grid` is additionally checked by
name so it cannot come back quietly, with a **control** asserting the parser
really does see `.form-grid` in `inbox.css` — if that control fails, every "no
collision" result above it is worthless.

Class attributes are split on whitespace and compared as **whole tokens**. An
earlier version matched with `\b`, which treats a hyphen as a word boundary, so
the innocent `class="cat-form-grid"` was reported as emitting `form-grid`.

### Run it

```
php tests/form-class-collisions.php
```

11 assertions.

### If it fails

A genuine collision means a rule from another module is styling Forms markup that
never asked for it. Rename the Forms class — it is the newcomer. Do not rename
the other one; something else depends on it.

---

## `tests/form-drafts.php`

### What it tests

Drafts — a form somebody started and did not finish. Four things, none of which
fails loudly on its own:

1. **A draft is never validated.** Not being finished is the point: a required
   field may be empty and a number box may hold "tbc".
2. **A draft cannot park arbitrary data.** Keys must be field ids belonging to
   that form; anything else is dropped rather than stored.
3. **A draft is pinned to the form version it was typed into**, and one whose
   version has been superseded is reported as **stale**. `createVersion()`
   renumbers every field, so loading old answers into a newer version would
   attach them to whatever now holds those ids — silently, and wrongly.
4. **Drafts stay out of `form_submissions`.** They live in their own table, so
   nothing that reads submissions — the list, collections, counts, exports, the
   approval inbox, workflow triggers, REST — had to be taught anything.

### How it works

Runs against the real database, creating a form and drafts against it, then
versioning the form to prove the stale path. Everything is deleted in a `finally`
block and **the cleanup is asserted, not assumed**.

### Run it

```
php tests/form-drafts.php
```

### Reading the result

If it prints a line about `draftsAvailable` and stops, the `form_drafts` table
does not exist — run **System → Database Verification** and try again. That is a
skip, not a pass.

### If it fails

- **Validation crept in** — something now rejects an incomplete draft. That
  breaks the only thing the feature is for.
- **The stale check** — a draft is being loaded into a version it was not typed
  into. Answers will land in the wrong boxes.
- **Cleanup assertions** — rows were left behind; look at the `finally`.

---

## `tests/form-audiences.php`

### What it tests

Restricting a form to a group of people. A restriction is only worth the name if
**every way in enforces it** — the catalogue hiding a card is not a check, since
someone who was in the group last week, or who has a colleague's link, arrives at
the other endpoints with a perfectly valid form id. So it checks all five:

- the catalogue list — the form is not in it
- opening it by id — 404, the same as a form that does not exist
- saving a draft of it — refused
- fetching its images — 404
- **submitting it** — refused in the service, not just the adapter

🔑 **No rows means everyone**, which is every form that predates the feature. The
first thing the test proves is that an unrestricted form is unaffected — a
restriction feature that quietly narrows existing forms is the worst possible
outcome.

**Directory groups ([#547](https://github.com/edmozley/freeitsm/issues/547), 12 more checks, 26 in all).** A ZZ group in `directory_groups` under the first sign-in provider: its member may use the form and somebody else may not; both kinds together let either in; saving only people groups (`$dirGroupIds = null`) leaves the directory groups alone; the catalogue's SQL fragment works with **one** `:audUser` binding; a group that left the import (`is_active = 0`) fails closed and cannot be chosen; an unknown id is refused; clearing both lists opens the form again. Skipped (and said so) without a provider. See [Who can request a form - Developer Guide](Form-Audiences-Developer-Guide).

> Run it **from the test install** (`cd ../freeitsm-prtest && php tests/form-audiences.php`): it reads `config.php`, so in the main folder it writes to that install's real database (and removes what it made).

### Run it

```
php tests/form-audiences.php
```

Needs the database. Everything it creates is removed in a `finally` block and the
cleanup is asserted.

### Reading the result

A message about `form_audiences` not existing means the table is missing — run
**System → Database Verification**. That is a skip.

### If it fails

The label names the door that let someone through. Fix it at the **service**
layer, not in the adapter that happened to be tested — the point of the test is
that there are five doors and they must all be locked by the same lock.

---

## `tests/forms-lookup/run.php`

### What it tests

Lookup fields, which answer *"which one?"* by searching records the app already
holds. That makes them the first field type whose possible answers are built at
answer time out of live, company-scoped data, so three things can go wrong that
no earlier field type could:

1. **Scoping.** The search must never return a record the person asking may not
   see. A form is a place where a *customer* types, so "the widget only shows
   their own kit" has to be true on the server, not in the UI.
2. **Tampering.** The posted answer is an id, and nothing stops a crafted request
   naming someone else's asset. If it were accepted, the submission would render
   that asset's name to an analyst who would reasonably believe it. This is the
   generalisation of the older rule that a dropdown must be answered with one of
   *its own* choices.
3. **Drift.** A field type has to be added in several places at once — the
   service whitelist, the AI generator's whitelist **and its prompt**, the shared
   JS evaluator, the builder. The prompt is prose, so nothing fails when it falls
   behind; it just quietly stops offering the type, or offers one that no longer
   exists. The suite reads all five and compares them.

### How it works

**Read-only** — it searches existing records and never writes. Every *"it
refused"* assertion is paired with a positive control that the same call
**accepts** something legitimate, because a function that refuses everything (a
wrong column name, say) would otherwise look like a clean pass.

### Run it

```
php tests/forms-lookup/run.php
```

### If it fails

- **A scoping failure is a live data leak.** Treat it as blocking.
- **A control failure** means the opposite: lookups are refusing everything and
  the feature is broken, even though the "it refused" assertions look green.
- **A drift failure** names the two sources that disagree. The AI prompt is the
  one that falls behind silently — check it first.

---

## `tests/forms-lookup-portal-submit.php`

**4.6.1.** `forms-lookup/run.php` proves `lookupValueAllowed()` is right when it is given the right companies. This proves `FormsService::submitForm()` gives it the right companies when a requester submits. A crafted portal post naming another company's record, a field not opened to customers or the staff directory is refused, and the stored label is the record's own. The controls: a requester's own record is accepted and a member of staff keeps every company they can reach. 15 checks. See [A lookup answer could name any record](A-Lookup-Answer-Could-Name-Any-Record).

⚠️ **Writes real rows through the real submit path**, named `zz-` and removed at the end, including a temporary company. It skips unless `FREEITSM_TEST_DATABASE` names the database `config.php` points at. Run it against a disposable install, never your live one.

```
FREEITSM_TEST_DATABASE=<a throwaway database> php tests/forms-lookup-portal-submit.php
```

---

## `tests/catalogue-card.php`

**5.4.0, [#348](https://github.com/edmozley/freeitsm/issues/348), [PR #349](Catalogue-Card-PR-Review) by vsc55.** The catalogue card and cancelling, in 71 checks: an item with no card is unchanged; every check on what is saved (summary, price, currency, period, picture path), and that a save which does not send the card leaves it alone; the card carried to a new version; the price kept on a request and its labels; the price in the approvals inbox and the ticket body; an item with no questions saved, requested, approved and ticketed; no approval, no ticket; cancelling - by the requester only, a reason required, only while awaiting approval, refused once decided or sent, out of the inbox and no longer decidable; `catalogue_request.cancelled` and its payload; *Create a ticket* refusing a cancelled request; the REST serializer (the card returned, never the stored path, `catalogue_image_path` ignored on writes). With `FREEITSM_TEST_URL` set, over HTTP: `card_image.php` serves the picture to a portal user in the audience and gives 404 to one outside it, to an analyst without Forms and to nobody signed in, and `get_catalogue` never carries the stored path.

⚠️ **Writes to the real tables** - forms, requests, portal users and tickets made for the run and removed at the end (*cleanup removed everything it made*). Run it against a disposable install, never your live one.

```
FREEITSM_TEST_DATABASE=<a throwaway database> FREEITSM_TEST_URL=http://localhost/<that install> php tests/catalogue-card.php
```

---

## `tests/catalogue-items.php`

**After 7.2.0, [#598](https://github.com/edmozley/freeitsm/issues/598).** Catalogue items that share one form, in 30 checks: a form is its own card until it has an item; saving needs *Design forms*, a name, a fill question that is a text question on the form, and real groups; an item is a card and its form stops being one, and *Show the form itself too* puts it back; an item narrowed to a group is offered to its members only; a switched-off item is not offered; opening by `?item=` gives the item's name, price, line and locked question, and is refused to someone outside it; the request records the item, its name and the item's price, and the locked answer is the item's name whatever was sent; someone outside the groups, and an item that does not exist, are refused; an item offers its form when the form is not offered on its own, but the form alone still is not; a switched-off form takes its items with it; a new form version is followed, the question found again by its label; the approvals lists, Submissions and the ticket name the request by its item. See [Catalogue items - Developer Guide](Catalogue-Items-Developer-Guide).

⚠️ **Writes to the real tables** - forms, items, a group, portal users, requests and tickets, all prefixed `ZZCI` and removed at the end (*nothing left behind*). Run it from a disposable install, never your live one - it connects through that install's `config.php` and refuses a database other than `FREEITSM_TEST_DATABASE`.

```
FREEITSM_TEST_DATABASE=<a throwaway database> FREEITSM_TEST_URL=http://localhost/<that install> php tests/catalogue-items.php
```

---

## `tests/catalogue-group-approvals.php`

**4.3.0, [#220](https://github.com/edmozley/freeitsm/issues/220).** Approval by a team. A named-person form behaves exactly as before, and its new *not your own request* switch is off by default. In team mode: the requester (a member of staff, matched by email in any case) cannot vote, a non-member cannot, an administrator's click is not a vote, and one person voting twice counts once. A rejection needs a reason; N approvals decide it and raise one ticket; *Rejections needed* declines it. A split vote with nobody left is stuck, never approved. Membership is read at vote time and the policy at submit time. Override and Move are administrator-only, need a reason and are recorded, and Move starts a new round. `createVersion()` carries the policy, and a pre-upgrade form row still gates on its named approver. **Two final votes from two processes at the same moment raise exactly one ticket.** 38 checks. See [Catalogue approvals — developer guide](Catalogue-Request-Approvals-Developer-Guide#8-approval-by-a-team-gh-220-430).

⚠️ **Writes to the real tables** - analysts, a team, a portal user, forms, requests and tickets, all prefixed `ZZGRP` and removed at the end. Run it against a disposable install, never your live one.

```
php tests/catalogue-group-approvals.php
```

## `tests/workflow-form-priority.php`

A form's *Raise a ticket* step taking its priority from an answer (#624). Needs `FREEITSM_TEST_DATABASE`. 10 checks. **No transaction** - the workflow engine writes through its own connection - so ZZ submissions of an existing form and ZZ tickets, deleted in `finally`, with the ticket number counters put back. Runs the step through `WorkflowEngine::runActionList()`. Covers: a mapped answer gives its priority (two answers, two priorities); an answer not mapped, or left blank, keeps the step's fixed Priority; with no fixed Priority, the default; a mapping to a priority that does not exist falls back to the default and the ticket is still raised (this check found the stale-mapping fault); a step with no mapping behaves as before; both settings are form-only; the editor's lookup and answer table are there.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/workflow-form-priority.php
```

## `tests/catalogue-categories.php`

Catalogue categories (#628): the portal request catalogue in sections. Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. 17 checks. Takes the install's own categories out of use for the run and puts them back; ZZ categories, forms (one with a new version) and a catalogue item, deleted in `finally`. Covers: a duplicate name (any case) refused; a new one goes last; Move up; an unknown category refused; `groupCatalogue()` - no grouping with nothing in a category in use, sections in their order, the empty one left out, by place then name, the uncategorised and a category not in use as Other; a form's category saved with its card and **carried to the new version**; an item's category saved and kept when not sent; `get_catalogue.php` over HTTP (a forged portal session) - sections once a category holds something, the flat list still sent, and none at all once no category is in use.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/catalogue-categories.php
```
