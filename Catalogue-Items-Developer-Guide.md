# Catalogue items - Developer Guide

How **Forms → Catalogue items** works: several items ("27-inch monitor", "Notebook", "Docking station") that each open one shared form. Built for [#598](https://github.com/edmozley/freeitsm/issues/598), stage 1 of the [design](Catalogue-Items-Design). For the people who run the catalogue: [Forms → Catalogue items](Forms#catalogue-items-many-items-one-form) and [Portal Request Catalogue](Portal-Request-Catalogue#catalogue-items-many-items-one-form).

## The idea in one paragraph

Before this, a catalogue item **was** a form: the card, the audience, the approval chain and the routing all lived on the form row. Three monitors meant three copies of one hardware form. Now an item is its own row in `catalogue_items` that **points at a form**. The item owns what makes it an item (name, card, who may request it, an optional field it fills with its name); the form keeps everything about handling the request (questions, approvals, ticket routing). Nothing changes for an install until somebody adds an item.

## Files

| File | What it does |
|---|---|
| `includes/services/catalogue_items.php` | `CatalogueItemsService` - every rule: who may see an item, which form version it opens, which field it fills, saving and deleting |
| `api/forms/catalogue_items.php` | The admin endpoint: list, fields of a form, save, delete, the per-form "show the form itself too" |
| `forms/catalogue-items.php` | The admin page (page shell): the list, the add/edit dialog, *Forms your items use* |
| `api/self-service/get_catalogue.php` | The portal list: forms minus those hidden by their items, plus the items |
| `api/self-service/get_catalogue_form.php` | `?item=` opens the item's form under the item's name, price and picture, with `locked` fields |
| `api/self-service/submit_catalogue_form.php` | Passes `item_id` to `FormsService::submitForm()` |
| `includes/services/forms.php` | `submitForm()` checks the item and records it; `copyForm()` copies the per-form setting |
| `api/forms/card_image.php` | `?item=` serves an item's picture to those who may see it |
| `includes/catalogue_approvals.php` | The ticket subject prefers the item's name; the analyst approvals list names requests by item |
| `includes/catalogue_approval_people.php`, `api/self-service/get_dashboard.php`, `includes/people.php` | Portal approvals, *Your requests* and a person's requests name requests by item |
| `api/forms/get_submissions.php`, `forms/submissions.php` | The **Item** column on Submissions (only for forms that items use) |
| `self-service/catalogue.php` | Item cards, `openItem()`, `applyLocked()`, the `?item=` deep link |
| `forms/help/catalogue.php` | In-app help, section *Many items, one form* |
| `tests/catalogue-items.php` | 30 checks against a disposable database ([Developer Tests - Forms](Developer-Tests-Forms#testscatalogue-itemsphp)) |

## Schema

```sql
-- #598: catalogue items - several items ("27-inch monitor", "Notebook") sharing one form.
-- includes/services/catalogue_items.php. form_id may name any version: the current one is used.
CREATE TABLE IF NOT EXISTS `catalogue_items` (
    `id`               INT NOT NULL AUTO_INCREMENT,
    `name`             VARCHAR(150) NOT NULL,
    `form_id`          INT NOT NULL,
    `summary`          VARCHAR(255) NULL,
    `price`            DECIMAL(18,2) NULL,
    `currency`         VARCHAR(3) NULL,
    `price_period`     VARCHAR(10) NULL,
    `image_path`       VARCHAR(100) NULL,
    `fill_field_label` VARCHAR(255) NULL,   -- the form field filled with the item's name, read-only (matched by label: ids change per version)
    `is_active`        TINYINT(1) NOT NULL DEFAULT 1,
    `sort_order`       INT NOT NULL DEFAULT 0,
    `created_by`       INT NULL,
    `created_datetime` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `updated_datetime` DATETIME NULL,
    PRIMARY KEY (`id`),
    KEY `idx_catalogue_items_form` (`form_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- #598: who may request an item - none = whoever may use its form; groups narrow it.
CREATE TABLE IF NOT EXISTS `catalogue_item_audiences` (
    `item_id`        INT NOT NULL,
    `principal_type` VARCHAR(12) NOT NULL,   -- user_group | dir_group
    `principal_id`   INT NOT NULL,
    PRIMARY KEY (`item_id`, `principal_type`, `principal_id`),
    CONSTRAINT `fk_catalogue_item_aud_item` FOREIGN KEY (`item_id`) REFERENCES `catalogue_items` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Plus three columns: `forms.catalogue_show_with_items TINYINT(1) DEFAULT 0` (the per-form setting), and `form_submissions.catalogue_item_id INT NULL` / `catalogue_item_name VARCHAR(150) NULL` - a **snapshot** of the item a request was made through, so renaming or deleting the item later never rewrites history. `catalogue_items.form_id` has no foreign key on purpose: it may name an old version, and a deleted form must leave the item showing *Its form has been deleted* on the admin page (incomplete records are shown, never hidden).

`CatalogueItemsService::ready()` checks all of it, and every caller asks it first - before Database Verification the portal shows forms exactly as before and the admin page says to run verification.

## 1. Forms are versioned - so an item resolves the leaf, and remembers a field by label

A form's design can be saved as a new row chained by `parent_form_id`; the row with no children is the current one. An item stores whichever version it was saved against and always opens the leaf:

```php
    /** The current version of a form: follow parent_form_id children to the leaf. Null when the form is gone. */
    public static function leafFormId(PDO $conn, int $formId): ?int
```

Field ids change with every version too, so the field an item fills is stored by its **label** and looked up on the leaf each time:

```php
    /** The id of the field an item fills on a form version, matched by label (case-insensitive); null when there is none. */
    public static function fillFieldId(PDO $conn, int $formId, ?string $label): ?int
    {
        $label = trim((string)$label);
        if ($label === '') return null;
        $in = "'" . implode("','", self::FILL_TYPES) . "'";
        $q = $conn->prepare("SELECT id FROM form_fields WHERE form_id = ? AND is_deleted = 0 AND field_type IN ($in) AND LOWER(TRIM(label)) = LOWER(?) ORDER BY sort_order, id LIMIT 1");
        $q->execute([$formId, $label]);
        $id = $q->fetchColumn();
        return $id === false ? null : (int)$id;
    }
```

`FILL_TYPES` is `['text', 'textarea']` - only a free-text answer can sensibly hold a name. If the question is renamed or removed, `fillFieldId()` returns null: the admin list says *"What do you need?" is no longer on the form* and the item still works, filling nothing. Storing an id would have broken silently at the next form save.

## 2. One rule decides who may see an item

`visibleItem()` is the single answer to "may this portal user request this item?". The catalogue list, opening an item, its picture and the submit all call it - a list hiding a card has never been a check.

```php
    public static function visibleItem(PDO $conn, int $itemId, int $userId): ?array
    {
        if (!self::ready($conn) || $itemId <= 0) return null;
        $q = $conn->prepare('SELECT ci.* FROM catalogue_items ci WHERE ci.id = :id AND ci.is_active = 1 AND ' . self::audienceSql($conn, 'ci'));
        $q->execute([':id' => $itemId, ':itemUser' => $userId]);
        $item = $q->fetch(PDO::FETCH_ASSOC);
        if (!$item) return null;
        $leaf = self::leafFormId($conn, (int)$item['form_id']);
        if ($leaf === null || !self::formOpenToUser($conn, $leaf, $userId)) return null;
        return $item + ['leaf_form_id' => $leaf];
    }
```

It is two gates, and both must pass:

1. **The item's own audience** - `audienceSql()`: no rows in `catalogue_item_audiences` means everyone who may use the form; otherwise a member of one of its people groups (expired memberships ignored) or imported directory groups (only while the directory-groups tables exist). It mirrors `FormsService::portalAudienceSql()` and binds `:itemUser`.
2. **The form is open to them** - `formOpenToUser()`: active, the leaf, its collection open (`portalCatalogueFilter`) and the **form's** audience (`portalAudienceSql`). An item can narrow who sees a form, never widen it.

```php
        $sql = "SELECT 1 FROM forms f WHERE f.id = :fid AND f.is_active = 1
                  AND NOT EXISTS (SELECT 1 FROM forms ch WHERE ch.parent_form_id = f.id)"
             . FormsService::portalCatalogueFilter($conn, 'f')
             . ' AND ' . FormsService::portalAudienceSql($conn, 'f');
```

Note what is **not** there: `is_portal_visible`. The item offers the form, so the form does not need its own globe. That is the one gate an item replaces.

"Not for you" and "does not exist" return the same null, so an item's id tells nobody whether it exists.

## 3. The portal list: items in, their forms out

```php
    $hidden = array_flip(CatalogueItemsService::formsHiddenByItems($conn));
    $forms = array_values(array_filter($forms, fn($f) => !isset($hidden[(int)$f['id']])));
    ...
    foreach (CatalogueItemsService::portalItems($conn, (int)$_SESSION['ss_user_id']) as $it) {
        $out[] = ['id' => (int)$it['leaf_form_id'], 'item_id' => (int)$it['id'], 'title' => $it['name'], 'description' => '',
                  'category_id' => $catReady && ($it['category_id'] ?? null) !== null ? (int)$it['category_id'] : null,   // #628
                  'sort_order' => (int)($it['sort_order'] ?? 0)]
               + CatalogueItemsService::cardForPortal($it);
    }
    // One list, alphabetical, items and forms together - the person sees things to ask for, not how they are stored.
    usort($out, fn($a, $b) => strcasecmp((string)$a['title'], (string)$b['title']));
```

`formsHiddenByItems()` takes every form with at least one **active** item, resolves each to its leaf, and keeps those whose `catalogue_show_with_items` is 0. So switching off the last item of a form brings the form's own card back by itself - nobody has to remember to re-tick anything. The card's `id` stays the form's id (the existing JS opens forms by id); `item_id` tells the page it is an item.

## 4. Submitting through an item - checked in the service

The portal adapter passes the item id through; the **service** checks it, so the rule holds however `submitForm()` is reached:

```php
        $catalogueItem = null;
        if ($portalUserId !== null && !empty($link['catalogue_item_id'])) {
            require_once __DIR__ . '/catalogue_items.php';
            $catalogueItem = CatalogueItemsService::visibleItem($conn, (int)$link['catalogue_item_id'], $portalUserId);
            if ($catalogueItem === null || (int)$catalogueItem['leaf_form_id'] !== $formId) {
                throw new ServiceError('not_found', 'not_found', 'Form not found.');
            }
            // The field the item fills is its name, whatever was sent (it is shown read-only).
            $fillId = CatalogueItemsService::fillFieldId($conn, $formId, $catalogueItem['fill_field_label'] ?? null);
            if ($fillId !== null) $data[$fillId] = (string)$catalogueItem['name'];
        }

        // A requester may only submit a form actually offered in the catalogue.
        if ($portalUserId !== null && $catalogueItem === null && !(int)($form['is_portal_visible'] ?? 0)) {
            throw new ServiceError('not_found', 'not_found', 'Form not found.');
        }
```

Three things to notice:

- **The item must point at this form's current version.** Sending item 4 (a monitor, Hardware request) with the id of another form is refused - otherwise an item could be used as a key to any form.
- **The locked answer is overwritten server-side.** `readOnly` in the browser is a convenience; a request sent by hand with "A Ferrari" in that field still stores "27-inch monitor". The test proves it.
- **`is_portal_visible` is skipped only when an item was accepted.** The form on its own stays as closed as it was.

Then the item's price (not the form's) and the item itself are kept on the request as snapshots:

```php
            if ($catalogueItem !== null) {
                // #598: the ITEM's price and the item itself, as asked for (snapshots).
                $price = catalogueCardAvailable($conn) ? CatalogueItemsService::requestPrice($catalogueItem) : null;
                $cols .= ', catalogue_item_id, catalogue_item_name';
                $vals .= ', ?, ?';
                array_push($args, (int)$catalogueItem['id'], (string)$catalogueItem['name']);
            }
```

Approvals and routing need no change at all: they read the **form**, which is the design decision ([Q2](Catalogue-Items-Design#decisions)).

## 5. Naming a request by its item

The lists people read show "27-inch monitor", not "Hardware request":

```php
    public static function requestTitleSql(PDO $conn, string $s = 's', string $f = 'f'): string
    {
        return self::ready($conn) ? "COALESCE(NULLIF($s.catalogue_item_name, ''), $f.title)" : "$f.title";
    }
```

It replaces `f.title AS form_title` in four queries: the analyst approvals list (`catalogueApprovalsList()`), the portal Approvals page (`catalogueUserApprovalsList()`), *Your requests* on the portal dashboard, and a person's requests in People. The alias stays `form_title`, so none of the screens' JavaScript changed.

**TRAP:** it is deliberately **not** used in `catalogueLockSubmission()` / `catalogueAfterDecision()`. Those build workflow payloads whose `form.name` a workflow may compare against; turning a form's name into an item's name there would quietly stop such a workflow matching. The ticket subject reads `catalogue_item_name` directly instead:

```php
    if ($subject === '') $subject = trim((string)($sub['catalogue_item_name'] ?? '')) ?: (trim((string)($sub['form_title'] ?? '')) ?: 'Service request');
```

On **Forms → Submissions**, `get_submissions.php` returns `catalogue_item_name` (NULL before verification) and the page adds an **Item** column only when some submission has one - other forms' lists look exactly as before.

## 6. The portal page

`openItem(id)` loads `get_catalogue_form.php?item=ID` and pushes `?item=ID` into the address, so a link straight to an item works (the page reads it on load). The response carries `locked` - `{fieldId: value}` - which `applyLocked()` applies after the form is drawn:

```js
        function applyLocked(form) {
            Object.keys(form.locked || {}).forEach(function (fid) {
                const el = document.getElementById('f' + fid);
                if (!el) return;
                el.value = form.locked[fid];
                el.readOnly = true;
                el.classList.add('cat-locked');
            });
        }
```

An item has no *Save draft*: a draft is stored against a form, and restoring one would lose which item it was for. That is a stage-2 question (the basket) rather than a gap to patch now.

## 7. The admin side

`api/forms/catalogue_items.php` is a thin adapter: GET is read access to Forms; POST needs CSRF (`csrfRequireWriteMethod()`), write access to the module (`requireModuleWriteJson('forms')`) and `Cap::FORMS_DESIGN`. The service checks the same again in `guard()`, so a read-only analyst is refused however the call arrives.

`save()` validates the name (150 characters), resolves the form to its leaf (a form that does not exist is refused; a switched-off form is allowed, and the list marks it *form switched off*), builds the card with the same `catalogueCardFromInput()` a form's Catalogue tab uses (so the picture must have been uploaded for that form or a version of it - `catalogueImageBelongs()`), checks the fill label is one of that form's text questions, refuses any group that is not a real, active group (`checkedGroups()` - an unknown id is an error, never silently dropped), and rewrites the audience rows in one transaction.

`copyForm()` - behind both `createVersion()` and `duplicateForm()` - carries `catalogue_show_with_items` to the new row via `copyFormSetting()`, so saving a new version of the form keeps the setting. Items are **not** copied: they follow a new version by themselves (they resolve the leaf), and a duplicate is a new form for new items.

## 8. Sections and order (#628)

The portal catalogue in sections - [#628](https://github.com/edmozley/freeitsm/issues/628). `includes/services/catalogue_categories.php` (`CatalogueCategoriesService`), one table and three columns:

| Where | What |
|---|---|
| `catalogue_categories` | `name` (unique), `sort_order`, `is_active`. Nothing is deleted - untick In use |
| `forms.catalogue_category_id`, `forms.catalogue_sort_order` | a form's card: its section and place. Saved by `catalogueCategoryFromInput()` beside the card in `catalogueCardSave()`, and **carried to a new version by `catalogueCardCopy()`** - the trap every per-form setting has (one left out of the copy is one Save deletes; the test proves it through `createVersion()`) |
| `catalogue_items.category_id` | an item's section; its existing `sort_order` is its place. Saved only when the key is sent, so a caller that predates it keeps the item's |

`get_catalogue.php` sends the flat alphabetical list as before **and** `groups` - null until a category in use holds something offered:

```php
$groups = $catReady ? CatalogueCategoriesService::groupCatalogue($conn, $out) : null;
echo json_encode(['success' => true, 'forms' => $out, 'groups' => $groups]);
```

`groupCatalogue()` puts each card in its category (in use), drops categories holding nothing, sorts each by `sort_order` then title, and puts the uncategorised - and a category not in use - last as Other (`name` null). It runs **after** every gate, so it only ever arranges what the person may already see; `catalogue.php` draws a `<section>` per group, or the one grid when `groups` is null. The tab (`forms/settings/index.php`, `api/forms/catalogue_categories.php`) needs `Cap::FORMS_CATALOGUE`; reading the list needs only the module, because the form editor and the item dialog offer it. Tested by `tests/catalogue-categories.php` (17 checks).

**Design decisions (26 Dec 2026):** a table of categories rather than a free-text group per form, so a section is named once and ordered once; the default is today's (alphabetical until a category in use holds something); arrows and a number for order, no drag and drop, as in every Settings list; a category is not deleted but taken out of use, so its forms keep it; its own permission because it changes what every portal user sees, though never who may see a form.

## Settings

| Setting | Where | Stored | Default | Read by |
|---|---|---|---|---|
| Show the form itself too | Forms → Catalogue items → *Forms your items use* (per form) | `forms.catalogue_show_with_items` | Off | `formsHiddenByItems()` |
| Who may request it | The item's dialog | `catalogue_item_audiences` | None ticked = whoever may use the form | `audienceSql()` |
| Fill a question with the item's name | The item's dialog | `catalogue_items.fill_field_label` | None | `fillFieldId()` |
| Offered in the catalogue | The item's dialog | `catalogue_items.is_active` | On | every portal query |

## Traps

- **Forms are versioned.** Store the label, resolve the leaf; never store a field id or assume `form_id` is current.
- **One rule, `visibleItem()`.** Any new place that shows or accepts an item calls it; never re-derive the audience in a page.
- **The service checks the item, not the adapter.** `submitForm()` refuses an item that does not point at the form, and overwrites the locked answer.
- **Workflow payloads keep the form's name** - `requestTitleSql()` is for screens only.
- **`principal_id` has no FK** (polymorphic, as on `form_audiences`): a deleted group just stops matching, which narrows rather than opens.

## Tests

`tests/catalogue-items.php` - 30 checks on a disposable database plus HTTP: saving and its refusals, an analyst without *Design forms* refused, the portal list (items in, the form out, the setting bringing it back), groups narrowing, opening by `?item=`, the submit (item and price recorded, the locked answer forced, an outsider and a made-up item refused, the form not offered on its own still closed), a switched-off form taking its items with it, a new form version (the item follows it, and finds its question by label), the request and its ticket named by the item, and the Submissions column. Run it from the test install:

```bash
FREEITSM_TEST_DATABASE=<a throwaway database> FREEITSM_TEST_URL=http://localhost/<that install> php tests/catalogue-items.php
```

## Design decisions

The decisions and why are on the design page: [Catalogue items - Design → Decisions](Catalogue-Items-Design#decisions).
