# 🧪 Developer Tests: Change Management

Part of [Developer Tests](Developer-Tests).

---

## `tests/service-error-loaded.php`

### What it tests

That every PHP file that throws `ServiceError` loads `includes/service_context.php` itself ([#288](Issue-288-Change-Failed-To-Open-With-Enforce-Approvals)). It walks the codebase (not `vendor/`, `tests/`, `local/`), finds every file containing `new ServiceError`, and fails any that never mentions `service_context.php`. Not Change Management only - it covers the whole app - but #288 was a change that could not be opened.

```
php tests/service-error-loaded.php
```

No database. Control: the `approvals.php` from before #288 fails it.

---

## `tests/change-risk-policy.php`

### What it tests

Change risk policies ([#246](https://github.com/edmozley/freeitsm/issues/246)): that a change is always rated, validated and kept on the scale it was rated under, and that introducing a new scale never changes how an existing change reads. Internals: [Change risk policies - Developer Guide](Change-Risk-Policy-Developer-Guide).

### How it works

- **Part 1 - no database (23 checks).** The built-in 5 × 5 gives exactly the old bands in all 25 cells; a policy's result comes from its matrix, not from multiplying (on the test's 4 × 4, 1 × 4 = *hoch*); ratings out of range, fractional or blank; and every refusal `ChangeRiskPolicy::normalise()` makes, each paired with the valid policy being accepted.
- **Part 2 - a throwaway database (23 checks).** Through `ChangesService`: a change rated on the built-in, then a 4 × 4 policy saved; the old change keeps 5/5/25/Critical and its approval fingerprint; new changes are rated on the 4 × 4; an unchanged save leaves an old change alone; one rating is refused, two re-assess it with an audit row; `risk_reassess` with the same numbers changes the fingerprint; a template rated on the built-in is neither copied nor pre-authorised on the 4 × 4; a company's own policy wins; *Use built-in* leaves rated changes on their version.

Part 2 **changes the install's risk policy** while it runs, so it refuses any database but the one named in `FREEITSM_TEST_DATABASE`. Its `finally` deletes its `ZZ risk` changes, its template and the versions it made, and puts the policy row back as it was.

### Run it

```
php tests/change-risk-policy.php
FREEITSM_TEST_DATABASE=freeitsm_prtest php tests/change-risk-policy.php
```

Run Part 2 from the test install's directory, so `config.php` points at the throwaway database. It needs Database Verification run there first, or it skips.

```
  PASS  a policy result comes from its matrix: 1 x 4 = 4 is "hoch", not the low band a score of 4 would give
  ...
46 passed, 0 failed
```

### If it fails

- **"the built-in matrix gives exactly the old bands"** - somebody changed `ChangeRiskPolicy::builtin()`. Every change ever rated on the built-in would read differently; put it back.
- **"its approval fingerprint is unchanged"** - `changeApprovalMaterialValues()` is adding the policy version for built-in changes. Every existing approval would read as out of date. See the TRAP in `includes/changes/approvals.php`.
- **"saving an older change with its ratings unchanged leaves them on the built-in"** - the untouched-stays-put rule in `updateChange()` is broken, and every edit of an old change would re-read its numbers on the new scale.
- **SKIP** - set `FREEITSM_TEST_DATABASE`, or run Database Verification on that database.

## `tests/change-field-labels.php`

A change form field's own name ([#435](https://github.com/edmozley/freeitsm/issues/435), `includes/changes/field_labels.php`). With no names set every field shows its standard translated name; a name set replaces it, and is found by the other keys screens use for the same field (`priority_id`, `test_plan`...); a field without one keeps its standard name; only named fields go into `window.CM_FIELD_LABELS`; CAB and Attachments are not renamable; every renamable field is on the form catalogue and every alias points at one; the script the pages print defines `cmLabel()`. 10 checks.

Part of it commits (a second PHP process has to read the names, as the next page load would), so the test saves every name the database already has first and puts them all back, and checks it did.

```
FREEITSM_TEST_DATABASE=<throwaway db> php tests/change-field-labels.php
```

---

## `tests/change-announce-maintenance.php`

### What it tests

A change announcing its outage on Service Status as planned maintenance ([PR #511](https://github.com/edmozley/freeitsm/pull/511), by @Dr4inder) - `ChangesService::announce()`, `withdrawAnnouncement()` and `announcements()`. Internals: [Change Service Status announcements - Developer Guide](Change-Service-Status-Announcements-Developer-Guide).

### How it works

20 checks, in four groups, through the service (not the endpoint):

- **Announcing (5).** The row is `scheduled` with no incident yet; it names the change in `status_planned.change_id`; it has the window it was given; it carries the service; the change's `change_audit` has an `announcement` row with the title as `new_value`.
- **Where it shows (5).** The change's section lists it, with the services and impact levels for the dialog; another change's section does not; `statusPlannedList()` returns its `change_id` for the Service Status board; an edit through `statusPlannedSave()` (as Service Status makes it, with no `change_id`) keeps the link.
- **Withdrawing (4).** Another change cannot withdraw it ("not found"), and it is still upcoming; the right change withdraws it to `cancelled`; the audit row carries the title as `old_value` and a null `new_value`.
- **Refusals (6).** No start; no service; Read only access to Changes; no Service Status access - which also gets `null` (no section at all); and nothing refused was saved.

The window is tomorrow, so the maintenance stays upcoming - a start already passed would start it at once.

It **writes**: one `ZZ Announce phones` service, two `ZZ announce` changes, their planned maintenance and three `zz_ann_*` analysts. A fresh analyst per access case, because `analystModuleLevel()` caches per analyst and module. Its `finally` deletes all of them by the ids it got back (and the planned rows by `change_id` too, in case one failed to name its change). Run it on a test install only.

### Run it

```
cd C:/wamp64/www/freeitsm-prtest
php tests/change-announce-maintenance.php
```

It needs Database Verification run there first, or it skips.

```
  PASS  it is upcoming planned maintenance, not yet an incident
  ...
20 passed, 0 failed
```

### If it fails

- **"it names the change"** - the `UPDATE status_planned SET change_id` in `statusPlannedSave()` is gone or no longer runs for a new row. This is the test's control.
- **"an edit on Service Status keeps the change"** - the edit path of `statusPlannedSave()` is writing the link columns from the request. Every move on Service Status would unlink the row.
- **"another change cannot withdraw it"** - the ownership check in `withdrawAnnouncement()` is missing.
- **"...and gets no section at all"** - `announcements()` no longer returns `null` without Service Status, and analysts without it would see (and be offered) the section.
- **SKIP** - run Database Verification on that database: it adds `status_planned.change_id`.
