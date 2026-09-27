# Feature Bingo — developer guide

**Added in 2.8.0 · User page: [Feature Bingo](Feature-Bingo)**

One card per feature, with a star that lights when the feature is set up. **A card is data, not code**, and every new feature should arrive with its card.

---

## Files

| File | |
|---|---|
| `includes/feature_bingo.php` | the format (documented at the top), modules, categories, tiers, the loader and validator (`featureBingoCards()`), the check runner (`featureBingoRunCheck()`), `featureBingoEvaluate()` |
| `includes/feature_bingo/cards/*.php` | the cards - one file per module or area, each `return [ ...cards ]` |
| `api/system/feature_bingo.php` | GET the cards with their state; POST `dismiss` / `restore` / `dismiss_module` / `restore_module` (admins only; only real card ids) |
| `system/feature-bingo/index.php` | the page |
| `scripts/feature_bingo_check.php` | runs every check against a database and reports errors and bad links |
| `feature_bingo_dismissed` | the only data: cards marked Not for us (`card_id` primary key - listed in `$primaryKeys` in `api/system/db_verify.php`, because it is not `id`) |

---

## A card

```php
[
    'id'       => 'tickets.sla_calendar',        // unique, stable - Not for us is stored against it
    'module'   => 'tickets',                      // featureBingoModules()
    'tier'     => 'recommended',                  // essential | recommended | extra
    'category' => 'governance',                   // featureBingoCategories()
    'title'    => 'Business hours for SLAs',
    'what'     => 'What it is, 1-2 sentences.',
    'why'      => 'Why it is worth it, 1-2 sentences.',
    'done'     => 'Exactly what the check counts, in plain words.',
    'link'     => 'tickets/settings/#sla',       // app-relative; Tickets settings opens #<tab>
    'check'    => ['rows', 'sla_business_calendars'],
]
```

### Checks - declarative and read-only

| Check | Lights when |
|---|---|
| `['rows', 'table']` / `['rows', 'table', 'where', min]` | at least `min` (1) matching rows |
| `['setting', 'key', 'eq'\|'neq'\|'in'\|'nonempty', value]` | a `system_settings` value; **a never-saved key is never configured** |
| `['sql', 'SELECT COUNT(*) ...', min]` | one number ≥ `min`. One statement, SELECT only |
| `['any', [...]]` / `['all', [...]]` | combinations |

`featureBingoAssertReadOnly()` refuses anything but a single SELECT - judging the SQL with **quoted strings blanked out**, so `WHERE x <> 'delete'` is allowed and `; DROP` is not. Cards are repository code, so this guards against mistakes, not attackers.

**A check that errors reads as not configured** and never breaks the page - which is exactly why `scripts/feature_bingo_check.php` exists: an unknown table or column would otherwise leave a star dark forever with nothing saying why.

---

## 🔴 Writing a check that tells the truth

- **Seeded rows.** `database/freeitsm.sql` and `api/system/db_verify.php` insert defaults (statuses, priorities, ticket types, origins, resolution codes, checklist roles, dashboard widgets...). Count only rows **outside the seed**, or a fresh install lights the card.
- **Demo data.** Exclude `is_demo = 1` wherever the column exists.
- **Settings pages that save everything at once** (Tickets → General, CSAT, Branding, Colours, System → Managers) - one Save writes every key. A "was saved" check then lights with its neighbours; compare against the default where "changed" is what matters, and say which in `done`.
- **Defaults that are ON.** A switch that is on unless turned off cannot be told apart from never-visited; those cards light once saved switched on. Say so in `done`.
- **JSON in columns** (workflow actions, form configs) - match the exact shape the editor writes (`"type":"send_email"`, no spaces), and check it against real rows.

---

## Built

2.8.0 shipped **572 cards** across 24 modules (Tickets 143, System 86, Workflows 41, Self-service portal 40...), written by module from each settings page, its manifest's `setting_keys`, the schema and the help. Duplicates were removed mechanically - **two cards with an identical check are the same feature** - keeping the one in the module where it is used or set up.

**Tested:** the validator on two databases (0 malformed, 0 errors, 0 bad links; a deliberately broken card was reported); the whole evaluation in ~0.33 s; Not for us on a card and a module, restored; a made-up card id and a non-admin refused; Tickets → Settings opening `#sla` / `#csat`, and an unknown tab falling back.

**Known gaps:** Docker HTTPS (leaves nothing in the database) and Topology (read-only) have no card; per-analyst preferences are deliberately not cards.

---

## See also

- [Feature Bingo](Feature-Bingo) · [System](System) · [Database Verification — Developer Guide](Database-Verification-Developer-Guide)
