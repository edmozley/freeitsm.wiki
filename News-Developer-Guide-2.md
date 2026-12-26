# 📰 News - Developer Guide (2 of 2: wired into FreeITSM)

How News plugs into the rest of FreeITSM - every row of the [New-Module-Checklist](New-Module-Checklist). **[Page 1](News-Developer-Guide)** is the module itself (tables, the service, blocks, audiences, pictures, the editor). Each door below goes through `NewsService`, so a rule is written once.

## 1. Files

| File | What | Section |
|---|---|---|
| `api/v1/resources/news.php`, `tests/api-news.php` | the REST API | 2 |
| `self-service/news-rss.php` | the RSS feed | 3 |
| `includes/mcp/tools.php` (News section), `lang/en/talk.php`, `tests/news-ai-tools.php` | MCP / Talk tools | 4 |
| `includes/report_packs/blocks_news.php`, `blocks.php`, `assets/js/report-packs/designer.js` (AREAS), `tests/report-packs-news.php` | Report Pack blocks | 5 |
| `api/system/global_search.php`, `assets/js/command-palette.js`, `includes/recent_trail.php`, `includes/record_preview.php`, `includes/entity_links.php`, `tests/news-links.php` | search, palette, recently viewed, hover preview, links | 6 |
| `workflow/includes/engine.php`, `includes/services/notifications.php`, `tests/news-wiring.php` | workflow triggers, notifications | 7, 8 |
| `includes/watchtower_queries.php`, `watchtower_settings.php`, `watchtower_extension_cards.php`, `watchtower/index.php` | the Watchtower card | 9 |
| `includes/people.php`, `people/includes/render.php` | the person page | 10 |
| `database/demo-data/news.json`, `database/demo-data/news/`, `includes/demo_data.php`, `system/demo-data/index.php`, `tests/demo-news.php` | demo data | 11 |
| `includes/feature_bingo/cards/news.php` | Feature Bingo | 12 |

## 2. The REST API

Thirteen routes ([REST API: News](REST-API-News)). Each handler hands `NewsService` the key's `ActorContext`, so the key's own company list narrows its analyst's (page 1, section 3). Publishing and withdrawing need `news.publish` - its own key permission, so a key made to draft can never put a story live; the service still checks the analyst's `Cap::NEWS_PUBLISH`.

A PATCH passes only what the body names - `NewsService::save()` keeps everything it is not given (`array_key_exists` on each field), so there is no "current values" merge to get wrong. A story outside the key's companies is a 404 before any permission or body check (`apiNewsLoad()`), so ids cannot be probed.

## 3. The RSS feed

A feed reader cannot sign in, so `self-service/news-rss.php` answers without a session. Hence the TRAPs in its header: off until switched on in Settings, the address carries a secret key compared in constant time, only stories for **everyone**, and never their blocks - title, summary and a link to the portal:

```php
public static function rssKeyOk(PDO $conn, string $key): bool
{
    $real = self::rssKey($conn);
    return self::settings($conn)['rss_enabled'] && $real !== '' && $key !== '' && hash_equals($real, $key);
}
```

`Cache-Control: private` - never a shared cache, or a changed key would keep working through a proxy. Item links carry no key, so they use the public address (`publicAbsoluteUrl()`).

## 4. MCP / Talk

`search_news`, `get_news_story` (the story block by block as plain text, who it is for, how many still have to confirm) and `news_attention` (the Dashboard counts, confirmations waiting - overdue first - and what is scheduled). Read only, through `NewsService` with a non-ui `ActorContext` built from the key (`mcpNewsReader()`), so a key limited to one company never finds, opens or counts a story aimed only at another. Story text is written by analysts, not outsiders, so it is not fenced as untrusted.

## 5. Report Packs

Four blocks: **News summary**, **News reads over time**, **News stories**, **Confirmations outstanding**. Counted one way (the file's header): a story is in a company's pack when it is for everyone or aimed at that company, and only if the reader may see it:

```php
function rpNewsScope(PDO $conn, int $analystId, $tenant): array
{
    [$sql, $p] = NewsService::readerSql($conn, $analystId, 's');
    if (!isMultiTenant($conn) || $tenant === 'all') return [$sql, $p];
    ...
    $sql .= " AND (s.is_everyone = 1"
          . " OR NOT EXISTS (SELECT 1 FROM news_audiences pa WHERE pa.story_id = s.id AND pa.audience_type = 'company')"
          . " OR EXISTS (SELECT 1 FROM news_audiences pa WHERE pa.story_id = s.id AND pa.audience_type = 'company' AND pa.audience_id = ?))";
```

"Published in the period" is `COALESCE(publish_at, published_datetime)` - when it went up, so a scheduled story counts when it went live. TRAP (from Logistics): the `news` area had to go into `AREAS` in `designer.js` too, or its blocks never show in the toolbox; the test checks it.

## 6. Search, the palette, recently viewed, the hover preview

A `news_story` record type: `entityLink('news_story', $id)` is the story's editor; Global Search and the palette (icon, label, a News group) use `NewsService::search()`; the editor records a visit; the preview shows state, topic, who it is for, reads and confirmations and the summary. Each gated by `NewsService::canSee()` - a story an analyst may not see is not named, previewed or found.

**TRAP found here (row 3770):** `api/system/global_search.php` never loaded `i18n.php`. The `t()` for a major incident's status was undefined, and that source's own `try/catch` swallowed the Error - so Major incidents had never appeared in search at all. News hit the same wall. The endpoint now loads it, with a TRAP comment; a sweep found no other entry point calling `t()` without it.

## 7. Workflows

`news_story.published` (or scheduled to go live) and `news_story.withdrawn`, fired by `NewsService::fireWorkflow()` after the change, with the story as it is (title, state, topic, who it is for **by name**, confirm-by, times, the analyst and portal links). They belong to the News module (`TRIGGER_MODULES`), so they stop while it is switched off.

A story belongs to no one company - it may reach several, or everyone - so `workflowEventTenantId()` finds no company for it and the run is filed under none: **shared** workflows run for it, and only someone who sees every company reads the run. `fireWorkflow()` never throws - a workflow problem must not undo the publish.

## 8. Notifications

`news_story.published` and `news_story.withdrawn`, on by default: the **writer** is told when someone else publishes or withdraws their story (Write and Publish are separate, so this is how a department hears its draft went out). Never to whoever did it:

```php
private static function tellWriter(PDO $conn, ActorContext $ctx, int $writer, string $type, array $s): void
{
    if ($writer <= 0 || $writer === $ctx->actorId) return;
```

The labels are in all 22 locales - `tests/notification-labels.php` checks every type has both.

## 9. Watchtower

A **News** card: confirmations overdue (red), still to confirm (amber), live; lines for scheduled stories and drafts. `NewsService::watchtowerSummary()` is the Dashboard's own counts, so the two never disagree. Mirrored for the browser extension by `wtExtNews()` (TRAP: change both). Impersonal (`wtImpersonalCards()`) - a story waiting for confirmations is the team's to chase, whoever wrote it.

## 10. The person page

A **News to confirm** card: the live stories that ask this person to confirm, the confirm-by date, and whether they have (when), are waiting, or are overdue - waiting first. Shown only when a story asks them something. `NewsService::confirmationsForPerson()` uses `audienceSql()` for the person and `readerSql()` for the analyst.

## 11. Demo data

`database/demo-data/news.json`: eight stories, built by `freeitsm-private/tools/news_demo/gen_demo.php` from the sample stories, every block run through `cleanBlock()` so the pack stores exactly what the editor would.

- **Dates** are relative. An event block's date is inside its JSON, where the importer's tokens do not reach, so the pack says `__IN_DAYS:13` and `demoAfterNews()` makes it a date.
- **Photos**: 14 Unsplash photos in `database/demo-data/news/` (CREDITS.md: photographer, Unsplash page, licence). A block names its photo (`_photo`, `_photos`); `demoAfterNews()` stores each the way an upload is (`uploadStoreLocalFile`, the `news-images` store, `is_demo`) and points the block at it. Every story with a photo ends with "Photo by ... on Unsplash", as Unsplash asks.
- **Topics**: a demo topic whose name the install already has is merged into the install's own.
- **Removal**: `news_images` has no foreign key, so `demoBeforeNews()` removes the pictures of demo stories - rows and files - and their notifications before the stories go.

## 12. Feature Bingo

Six cards: a story on the portal, news on the portal home page, stories people confirm, writers and publishers (a role with Write but not Publish), your own topics, the RSS feed. Every check counts real rows only (`is_demo = 0`).

## Tests

| Test | Checks |
|---|---|
| `tests/news.php` | 55: the service (page 1) |
| `tests/api-news.php` | 49, over HTTP: every route, the permissions, a key limited to one company, pictures, publish / withdraw / delete rules, the RSS feed - with a control (narrowing removed: 4 FAIL) |
| `tests/news-ai-tools.php` | 13: the MCP / Talk tools and the key's companies |
| `tests/report-packs-news.php` | 18: the four blocks over a fixed March 2001, the pack's company, the toolbox |
| `tests/news-links.php` | 16: links, the preview, recently viewed, the person page, search over HTTP |
| `tests/news-wiring.php` | 14: workflow triggers (a ZZ workflow runs), notifications, Watchtower |
| `tests/demo-news.php` | 18: import, every block clean, photos stored and credited, removal (files too), real rows untouched |

## Related

- [News - Developer Guide, page 1](News-Developer-Guide) · [News](News) · [News - design and decisions](News-Design) · [REST API: News](REST-API-News) · [New-Module-Checklist](New-Module-Checklist)
