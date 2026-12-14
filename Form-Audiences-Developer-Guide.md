# Who can request a form - Developer Guide

How a catalogue form is limited to groups of people: [#145](https://github.com/edmozley/freeitsm/issues/145) for people groups, and [#547](https://github.com/edmozley/freeitsm/issues/547) for groups imported from Microsoft Entra ID or Active Directory. User guide: [Forms - Who can request a form](Forms#who-can-request-a-form).

## The two kinds of group

| Kind | `principal_type` | Tables | Where it comes from |
|---|---|---|---|
| People group | `user_group` | `knowledge_user_groups` + `knowledge_user_group_members` | Made in **Tickets → Users → Groups**. Members can expire (`expires_at`). |
| Directory group *(#547)* | `dir_group` | `directory_groups` + `directory_group_members` | Brought in by the **Entra ID** or **Active Directory** people import (System → Authentication → the connection → Groups). Membership is replaced at every import run; Entra memberships are transitive (nested groups count). |

Both hold **portal users** (`users.id`), which is the question an audience answers: *which customers may request this form?* Teams are not offered: they hold analysts, and analysts do not use the catalogue (see [Groups of people](Groups-of-People-Developer-Guide)).

Somebody in **any** chosen group, of either kind, may request the form. **No rows at all means everyone** - every form that predates the feature.

## Files

| File | What it does |
|---|---|
| `includes/services/forms.php` | `AUDIENCE_TYPES`, `audiencesAvailable()`, `directoryGroupsAvailable()`, `formAudiences()`, `formDirectoryAudiences()`, `setFormAudiences()`, `portalAudienceSql()`, `portalCanUseForm()` |
| `api/forms/audience.php` | GET: both group lists and what is chosen. POST: replace the choice |
| `forms/index.php` | The *Who can request this form* dialog on the Forms list |
| `assets/css/forms.css` | `.aud-list`, `.aud-row`, `.aud-src`, `.aud-filter` |
| `forms/help/who-can-request.php` | In-app help |
| `tests/form-audiences.php` | 26 checks - see [Forms tests](Developer-Tests-Forms#testsform-audiencesphp) |

No new table: `form_audiences (form_id, principal_type, principal_id)` was polymorphic from the start, with no foreign key on `principal_id`, so a deleted group simply stops matching (fails closed).

## The one decision: `portalAudienceSql()`

Every portal way in asks this one SQL fragment: the catalogue list, opening a form by id, saving a draft, its images, its card picture, and `submitForm()` through `portalCanUseForm()`. A restriction checked in four places ends up checked in three.

```php
$dir = self::directoryGroupsAvailable($conn)
    ? "
         OR EXISTS (
             SELECT 1
               FROM form_audiences fa3
               JOIN directory_group_members dm
                 ON dm.group_id = fa3.principal_id
                AND dm.user_id = :audUser
               JOIN directory_groups dg ON dg.id = fa3.principal_id AND dg.is_active = 1
              WHERE fa3.form_id = {$formAlias}.id
                AND fa3.principal_type = 'dir_group'
         )"
    : '';
return "(NOT EXISTS (SELECT 1 FROM form_audiences fa WHERE fa.form_id = {$formAlias}.id)
         OR EXISTS (
             SELECT 1
               FROM form_audiences fa2
               JOIN knowledge_user_group_members gm
                 ON gm.group_id = fa2.principal_id
                AND gm.member_type = 'user'
                AND gm.member_id = :audUser
                AND (gm.expires_at IS NULL OR gm.expires_at > UTC_TIMESTAMP())
               JOIN knowledge_user_groups g ON g.id = fa2.principal_id AND g.is_active = 1
              WHERE fa2.form_id = {$formAlias}.id
                AND fa2.principal_type = 'user_group'
         ){$dir})";
```

Read it as: *nobody chosen*, **or** in a chosen, active people group (membership not expired), **or** in a chosen directory group that is still imported.

- **`dg.is_active = 1` makes a group that leaves the import fail closed.** The import never deletes a group: one that falls out of scope is marked inactive and **keeps its last known members** (the same rule people get). Without this join, a group removed from the import would keep opening the form to whoever was in it on that day, for ever.
- **`:audUser` appears twice** and every caller binds it once by name. That works because PDO's prepares are emulated (the MySQL driver's default, and `connectToDatabase()` leaves it on). `tests/form-audiences.php` runs the fragment exactly as the catalogue does, with one binding, so a change to that setting fails the test rather than every catalogue.
- **The directory clause is left out when the tables are missing** (`directoryGroupsAvailable()`), so an install that has not run Database Verification since the directory import arrived still works.

## Saving: `setFormAudiences()`

```php
public static function setFormAudiences(PDO $conn, int $formId, array $groupIds, ?array $dirGroupIds = null): void
```

- Ids are checked against real, **active** groups and refused otherwise (`unknown_group`). A stored id that matches nothing would restrict the form to nobody and look identical to a working restriction.
- **`$dirGroupIds = null` leaves the directory groups as they are.** The endpoint passes `null` when the POST has no `dir_group_ids` key, and the dialog leaves the key out if its directory list did not load - so a failed load can never wipe a restriction.
- Both kinds are replaced in one transaction.
- A new version of a form copies every `form_audiences` row whatever its type (`createVersion()`), so directory groups carry forward with no extra code.

## The dialog

`openAudienceModal()` fills two lists from `GET api/forms/audience.php?form_id=N`:

```json
{ "groups": [...], "selected": [3],
  "directory_groups": [{ "id": 5, "name": "SG-Finance", "provider_name": "Contoso Entra", "is_active": true, "member_count": 42 }],
  "selected_dir": [5] }
```

- *Groups from your directory* shows only when the restriction is ticked **and** an import has brought groups in, so installs without a directory import see no change.
- Each row shows the connection's name and how many **people FreeITSM matched** (`directory_group_members`, not Entra's own `member_count`, which also counts people FreeITSM does not hold). A group of nobody restricts the form to nobody, and the number makes that visible before saving.
- A filter box appears above more than 8 groups - a tenant can have hundreds.
- A chosen group that has since left the import is still listed, marked *"no longer imported, so it matches nobody"*, so it can be unticked rather than kept unseen.

> **TRAP:** the rows are `<label class="aud-row">` inside `.ca-field`, and `forms/index.php` has `.ca-field label { display: block }`. `forms.css` holds `.ca-field label.aud-row { display: flex }` to win; without it the tick, name and count stack (they did, for people groups, until #547).

## Design decisions

| Date | Decision | Options | Chosen, and why | Who |
|---|---|---|---|---|
| 2026-12-14 | How directory groups combine with people groups | Either kind may let somebody in · both must | **Either** - the same "any one of the groups you tick" rule the dialog already states; a form for two departments is the common case. Closest to ITIL (service request access by entitlement, any matching entitlement) | Me, following the existing rule |
| 2026-12-14 | Which directory groups to offer | Entra only · every directory group (Entra + AD) | **Every imported group** - both imports fill the same tables, and an AD shop asked the same question | Me |
| 2026-12-14 | A group that leaves the import | Keep matching its last members · match nobody | **Match nobody** (fails closed) - a restriction must never widen by accident | Me, house rule |
| 2026-12-14 | Where the setting lives | Per form · Forms → Settings | **Per form**, in the existing dialog - which groups may request a form differs per form | Me |
| 2026-12-14 | `principal_type` key | `directory_group` · `dir_group` | **`dir_group`** - the column is `VARCHAR(12)`; no schema change needed | Me |
