# 📰 News - Developer Guide (1 of 2: the module)

How News is built: the tables, the one service every door goes through, the blocks, who a story is for, state without a scheduler, pictures, the editor and the portal. **[Page 2](News-Developer-Guide-2)** covers how it plugs into the rest of FreeITSM (REST, RSS, AI, Report Packs, search, workflows, notifications, Watchtower, the person page, demo data). The user's view is **[News](News)**; why it works this way is **[News - design and decisions](News-Design)**.

## 1. Files

| File | What |
|---|---|
| `includes/services/news.php` | `NewsService` - every rule; the only writer of `news_*` |
| `api/news/stories.php` | the analyst screens' endpoint: list, get, dashboard, options, readers, people; save, publish, withdraw, delete, save_template |
| `api/news/settings.php` | General, Topics, Templates - each under its tab's capability; the RSS key only to `Cap::NEWS_GENERAL` |
| `api/news/image.php` | a picture: GET by id after `canSee`, POST multipart to store one on a story |
| `news/index.php`, `dashboard.php`, `edit.php`, `help.php`, `settings/index.php`, `settings/manifest.php`, `includes/header.php`, `includes/new_dialog.php` | the module's pages; the manifest declares the tabs and permissions |
| `assets/js/news-story.js` | **the one renderer** - the editor, the Preview and the portal all draw a story with `NewsStory.render()` |
| `assets/js/news-editor.js`, `news.js`, `news-settings.js` | the editor, the list and dashboard, Settings |
| `assets/css/news.css`, `news-story.css`, `news-portal.css` | the screens, the story, the portal blocks |
| `self-service/news.php`, `news-image.php`, `news-ics.php`, `news-rss.php`, `api/self-service/news.php` | the portal: the list and the story, pictures, "Add to calendar", the RSS feed, "I've read this" |
| `includes/portal_designer.php`, `self-service/index.php`, `assets/js/portal-designer.js` | the Featured story and Latest news blocks |
| `lang/en/news.php` | strings |
| registration | `includes/functions.php` (module registry), `waffle-menu.php`, `module-colors.php` (`#6b21a8`), `module_accent.php`, `assets/css/theme.css` (`--news-*`), `capabilities.php` (`NEWS_*`), `db_verify_modules.php`, `file_stores.php` (`news-images`), Docker + `storage_*.php` |
| `tests/news.php` | 55 checks on the service, with a control |

## 2. Tables

| Table | What |
|---|---|
| `news_stories` | `title`, `summary`, `topic_id`, `status` (draft / published / withdrawn), `is_everyone`, `is_pinned`, `confirm_required`, `confirm_by`, `publish_at`, `expire_at` (UTC), `template_id`, who and when |
| `news_blocks` | `(story_id, block_type, display_order, content JSON)` - cascade with the story |
| `news_audiences` | `(story_id, audience_type company / group, audience_id)` - cascade |
| `news_reads` | `(story_id, user_id)` unique, `read_datetime`, `confirmed_datetime` - cascade |
| `news_topics` | `name`, `colour`, order, in use. IT and Announcements are seeded |
| `news_templates` | `name`, `description`, `builtin_key` (the seven that ship), `blocks` JSON, `options` JSON (pinned, confirm, expire = event) |
| `news_images` | `story_id`, `stored_name` (random), `original_name`, `mime`, size. **No foreign key** - see section 7 |

Every table has `is_demo` (the demo pack, page 2 section 11).

## 3. Who may do what

```php
public static function canWrite(PDO $conn, int|ActorContext $analystId): bool
{
    return analystHasCapability($conn, self::aid($analystId), Cap::NEWS_WRITE)
        || analystHasCapability($conn, self::aid($analystId), Cap::NEWS_PUBLISH);
}
```

- **See** stories: the News module. A story aimed at companies is seen by analysts who reach one of them (`analystScopeSql()`); `readerSql()` hands the same rule to code that writes its own query.
- **Write** drafts: `Cap::NEWS_WRITE` (or Publish). **Publish**, **withdraw** and **change a live story**: `Cap::NEWS_PUBLISH` - `canEdit()` refuses a non-draft without it.
- **Aim**: the TRAP the whole module is careful about. An analyst limited to some companies may aim a story only at those companies, and must name at least one - "everyone", or a group alone, would reach people in companies they cannot see:

```php
public static function canAim(PDO $conn, int|ActorContext $analystId, bool $everyone, array $companyIds): bool
{
    $scope = self::aimScope($conn, $analystId);
    if ($scope === null) return true;
    if ($everyone || !$companyIds) return false;
    return !array_diff($companyIds, $scope);
}
```

`aimScope()` takes an analyst id (the screens) **or an `ActorContext`** (REST, MCP). Given a non-ui context, the API key's own company list narrows the analyst's - `readerCompanyScope()` never widens:

```php
public static function aimScope(PDO $conn, int|ActorContext $analystId): ?array
{
    $narrow = $analystId instanceof ActorContext && $analystId->source !== 'ui' ? $analystId->companyScope : null;
    return readerCompanyScope($conn, self::aid($analystId), $narrow);
}
```

That is why every read and check method takes `int|ActorContext`: one rule, whoever is asking.

## 4. State without a scheduler

Only draft / published / withdrawn are stored. Scheduled and expired are worked out against UTC now, so nothing has to run for a story to go up or come down:

```php
public static function state(array $s, ?string $nowUtc = null): string
{
    $now = $nowUtc ?? gmdate('Y-m-d H:i:s');
    if ($s['status'] === 'withdrawn') return 'withdrawn';
    if ($s['status'] !== 'published') return 'draft';
    if (!empty($s['publish_at']) && $s['publish_at'] > $now) return 'scheduled';
    if (!empty($s['expire_at']) && $s['expire_at'] <= $now) return 'expired';
    return 'live';
}
```

`liveSql()` is the same rule in SQL, used wherever a query must only see live stories (the portal, the feed, Watchtower).

## 5. Blocks, never HTML

A story's body is a list of blocks. `cleanBlock()` reduces each to its type's exact shape: anything not in the shape is dropped, text is trimmed and capped, rich text goes through `sanitiseUserHtml()`, links must be http(s) or mailto, a call to action points at a URL, a form or an article, an event date must be a real date. Ten types: headline (picture or colour `palette`), text, facts, steps, quote, cta, event, people, gallery (at most 6), items. At most 40 blocks.

Why blocks: every story looks finished, nothing can put script on the portal, and AI (stage 3) can fill blocks without ever writing HTML.

The **palette** on the headline block colours a story's card and banner: `portal` (the portal's own), `topic` (the topic's colour), or one of seven pairs. `paletteStyle()` writes each colour as a `var()` fallback so a theme can still override it (the CSS colour guard).

## 6. Who a story is for

Worked out on the server for each person - a story nobody may see is never sent to their browser. One SQL rule, used by the portal, the counts and the "not yet confirmed" lists:

```php
public static function audienceSql(string $s = 's', string $u = 'u', int $defaultTenant = 1): string
{
    return "($s.is_everyone = 1 OR ("
         . "(NOT EXISTS (SELECT 1 FROM news_audiences ac WHERE ac.story_id = $s.id AND ac.audience_type = 'company')"
         . "  OR EXISTS (SELECT 1 FROM news_audiences ac WHERE ac.story_id = $s.id AND ac.audience_type = 'company' AND ac.audience_id = COALESCE($u.tenant_id, $defaultTenant)))"
         . " AND (NOT EXISTS (SELECT 1 FROM news_audiences ag WHERE ag.story_id = $s.id AND ag.audience_type = 'group')"
         . "  OR EXISTS (SELECT 1 FROM news_audiences ag JOIN directory_group_members gm ON gm.group_id = ag.audience_id"
         . "             WHERE ag.story_id = $s.id AND ag.audience_type = 'group' AND gm.user_id = $u.id))"
         . "))";
}
```

Companies and groups each narrow; with both, a person must match both. A person with no company counts as the Default company's (`COALESCE`), the rule every list uses.

## 7. Pictures

Stored by `uploadStoreFile()` under a random name in the `news-images` file store (`news/images/<storyId>/`, its own Docker volume), PNG / JPEG / GIF / WebP only - **never SVG** (it can carry script) - at most 5 MB. Served only by id, after a check that the reader may see the story (`api/news/image.php` for analysts, `self-service/news-image.php` for the portal, the REST route for keys). TRAP: never serve one by its stored name or path.

A picture **belongs to its story**. `save()` refuses blocks naming another story's picture - it might be one this story's readers may not see:

```php
// TRAP: a picture must belong to THIS story. An id typed into the JSON must never
// pull in another story's picture - which might be one its reader may not see.
$imgs = self::imageIds($blocks);
if ($imgs) {
    $q = $conn->prepare("SELECT id FROM news_images WHERE story_id = ? AND id IN (" . implode(',', array_fill(0, count($imgs), '?')) . ")");
    $q->execute(array_merge([$id], $imgs));
    if (count($q->fetchAll(PDO::FETCH_COLUMN)) !== count($imgs)) throw new ServiceError('validation', 'invalid_field', 'A picture in the story does not belong to it.');
}
```

`news_images` has **no foreign key** to its story, because the editor can upload into a story it has only just saved. So `delete()` removes a story's pictures, rows and files itself, and the demo clean-up does the same (page 2).

## 8. The editor and the portal - one renderer

`NewsStory.render(el, story, {mode: 'view' | 'edit', ...})` in `news-story.js` draws a story for the editor, the Preview and the portal, so what is written is what is read.

**TRAPs found while building:**

- The editor must update the story object **in place** (`apply()` in `news-editor.js`) - `news-story.js` holds a reference to it while a picture uploads, and a replaced object lost the new picture.
- The portal loads `i18n.js` in its **footer**, so the story is drawn after `DOMContentLoaded` - drawn earlier, it showed raw keys ("story.pinned").
- `font: inherit` on the editable headline shrank it to body size - the headline field has its own rules.
- `READS` is a reserved word in MySQL: a count is aliased `read_count`, never `reads`.

## 9. Settings

`settings()` returns General: `news_default_expire_days` (0 = never), `news_confirm_default`, `news_confirm_days`, `news_rss_enabled`, all in `system_settings`. **TRAP:** the RSS feed's key (`news_rss_key`) is never part of `settings()` - that array is sent to every writer (the editor's options) - it comes from `rssKey()`, and only to someone with `Cap::NEWS_GENERAL`.

## 10. Tests

| Test | Checks |
|---|---|
| `tests/news.php` | 55: the service - blocks cleaned, Write and Publish, aiming as a limited analyst, audiences, state, pictures, reads and confirmations; with a control |

The rest are on [page 2](News-Developer-Guide-2#tests).

## Related

- [News - Developer Guide, page 2](News-Developer-Guide-2) · [News](News) · [News - design and decisions](News-Design) · [REST API: News](REST-API-News)
