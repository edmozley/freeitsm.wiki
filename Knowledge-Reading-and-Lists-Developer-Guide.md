# Knowledge - reading and lists: developer guide

*5.15.0. Four issues raised by @Dr4inder: [#464](https://github.com/edmozley/freeitsm/issues/464) (folding tree), [#478](https://github.com/edmozley/freeitsm/issues/478) (article path, owner, review, audience, table of contents), [#481](https://github.com/edmozley/freeitsm/issues/481) (card badges, folder path, owner) and [#493](https://github.com/edmozley/freeitsm/issues/493) (branded PDFs). The user's view: [Knowledge](Knowledge) - § Folding the tree, § Reading an article, § Badges, folder paths and owners in the list, § The Branding header and footer.*

Almost all of this is in the browser: the lists and the article are drawn by `assets/js/knowledge.js` from data the page already has. The server adds three things - the owner's name and a review state on each list row, and two values printed into the page.

## 📁 Files

| File | What |
|---|---|
| `includes/knowledge/review_state.php` | **New.** `KB_REVIEW_SOON_DAYS` and `knowledgeReviewStateSql()` - one rule for "overdue" and "due soon" |
| `api/knowledge/knowledge_articles.php` | The list now returns `owner_name` and `review_state` |
| `api/knowledge/knowledge_article.php` | One article now returns `review_state` (it already had `owner_name`) |
| `knowledge/index.php` | Prints `window.KB_SHOW_TOC` and `window.KB_LIST_PERSON` |
| `knowledge/settings/manifest.php` | New tab `display` (`KNOWLEDGE_MANAGE`, setting key `knowledge_list_person`) |
| `knowledge/settings/index.php` | The Display tab; the Table of contents choice on the personal Left panel tab; the personal-tab load fix |
| `assets/js/knowledge.js` (v88) | Tree folding, breadcrumb, meta line, table of contents, badges, folder path, owner, the PDF bands |
| `assets/css/knowledge.css` (v36) | Tree toggles, crumbs, badges, the table of contents and its container query |
| `assets/css/mobile.css` | Owner and audience fold behind the meta tap on a phone; an overdue review stays visible |
| `assets/js/network-mapper.js` (v25) | `{{page}}` / `{{pages}}` print `1` on a diagram |
| `system/branding/index.php`, `lang/en/system.php` | The two new tokens listed under the header / footer boxes |

No schema change: `knowledge_list_person` is a `system_settings` row and `knowledge_article_toc` a `user_preferences` row, both read with a default when absent.

## 📅 Review state - decided on the server

```php
const KB_REVIEW_SOON_DAYS = 30;

function knowledgeReviewStateSql(string $alias = 'a'): string
{
    $col = $alias . '.next_review_date';
    return "CASE WHEN $col IS NULL THEN NULL"
         . " WHEN $col < DATE(UTC_TIMESTAMP()) THEN 'overdue'"
         . " WHEN $col <= DATE_ADD(DATE(UTC_TIMESTAMP()), INTERVAL " . KB_REVIEW_SOON_DAYS . " DAY) THEN 'soon'"
         . " ELSE NULL END";
}
```

Both article endpoints select it as `review_state`:

```php
" . knowledgeReviewStateSql('a') . " AS review_state
```

- **30 days** because Knowledge → Review (`api/knowledge/get_review_list.php`) calls the same window "upcoming". A badge on a card and the Review page must never disagree.
- **TRAP: never in the browser.** The browser's clock is in the reader's time zone; the Review page and the reminders (`includes/knowledge/review_reminders.php`) use the server's UTC date. Worked out in JavaScript, an article would turn overdue a day early or late for some readers.
- The date itself has no time of day, so the article view shows it with `fmtNaiveDate()` - never `fmtDate()`, which would shift it through the reader's zone.

## 🌳 Folding the tree (#464)

`renderTreeLayout()` skips a folded folder's children; the folded set is a `Set` of folder ids kept in `localStorage`:

```js
const KB_TREE_COLLAPSED_KEY = 'knowledge_tree_collapsed';
const kbTreeCollapsed = new Set((() => {
    try { const v = JSON.parse(localStorage.getItem(KB_TREE_COLLAPSED_KEY) || '[]'); return Array.isArray(v) ? v.map(String) : []; }
    catch (e) { return []; }
})());
```

| Function | Does |
|---|---|
| `kbToggleTreeFolder(id)` | folds or unfolds one folder |
| `kbTreeCollapseAll()` / `kbTreeExpandAll()` | the two buttons above the tree |
| `kbTreeExpandTo(id)` | unfolds the folders **above** a folder; returns true when anything changed |
| `kbRedrawTree(focusSelector)` | redraws in place - same filters, selection and scroll - and puts the focus back on the control used, which the redraw replaced |

The toggle is a `<button>` of its own with `aria-expanded` and `event.stopPropagation()`, so folding never selects the folder (the row's own click). The arrow is drawn with CSS borders and rotated by `[aria-expanded="true"]` - a `▸` glyph was a faint speck in the app's fonts.

`selectFolder()` calls `kbTreeExpandTo()` first, so a folder chosen from the left panel inside a folded branch gets a row to highlight:

```js
const unfolded = kbLayout === 'tree' && kbTreeExpandTo(activeFolder);
...
if (unfolded) kbRedrawTree();
```

**TRAP: a folded folder's articles are left OUT of the page, not hidden.** The selection - Shift-click ranges, Ctrl+A - reads the rows on screen through `kbVisibleArticleIds()` (`#articleList [data-article]`). Rows hidden with CSS would still be in that list, and a range could sweep an article nobody could see into a bulk move.

## 📖 The article view (#478)

`renderArticleDetail()` adds three helpers:

| Function | Draws |
|---|---|
| `kbArticleBreadcrumb(article)` | *Home › A › B* from `folderPath(article.folder_id)`; each part calls `selectFolder(id, true)`. A folder not in `kbFolders` (not visible to this analyst) is not named - the crumb is the start alone |
| `kbArticleStewardMeta(article)` | `.kb-meta-owner`, `.kb-meta-review` (`is-overdue` / `is-soon`) and `.kb-meta-audience` on the meta line |
| `kbHighlightSidebarFolder(folderId)` | moves the sidebar's `active` class to the article's folder **without** changing `activeFolder`, so Back still returns to the list you left. `showView('list')` calls it with `activeFolder` to put it back |

A deep link (`?article=N`) can draw the article before `loadFolders()` returns. `loadFolders()` therefore redraws the crumbs and the highlight when the article view is open.

### The table of contents

`kbBuildToc(container)` runs after the body is drawn. It does nothing when `window.KB_SHOW_TOC === false` or the body has fewer than three non-empty H2 / H3 headings. Otherwise it inserts the list twice - a `<details class="kb-toc-top">` above the text and a `<nav class="kb-toc-side">` beside it - and CSS shows one:

```css
.kb-toc-host { container-type: inline-size; container-name: kbtoc; }
.kb-toc-side { display: none; }
@container kbtoc (min-width: 860px) {
    .has-toc > .kb-toc-top { display: none; }
    .has-toc > .kb-article-grid { display: grid; grid-template-columns: minmax(0, 1fr) 220px; gap: 32px; align-items: start; }
    .has-toc .kb-toc-side { display: block; position: sticky; top: var(--kb-head-h, 0px); ... }
}
```

A **container query**, not a media query: what matters is how wide the article is, which depends on the sidebar as much as the window - so a narrow desktop window gets the folded block too, and no breakpoint is duplicated in mobile.css. The container is a wrapper of its own (`.kb-toc-host`) round the body only, because `container-type` brings layout containment and nothing else in the article (documents panel, diagrams) should be inside it.

Clicking an entry scrolls the heading into view and gives it the focus (`tabindex="-1"`), so a keyboard or screen-reader user is where the eye is.

**TRAP: the header above the article is sticky,** so a heading scrolled "to the top" would sit under it, and so would a sticky column with `top: 0`. `--kb-head-h` carries the header's height into the column's `top` and the headings' `scroll-margin-top`. **And the header measures 0 when the list is built** - `renderArticleDetail()` runs while the view is still `display: none`. The first cut set the height once and the column stuck behind the header. It is watched instead:

```js
if (header && window.ResizeObserver) {
    container._kbTocObserver = new ResizeObserver(setHead);
    container._kbTocObserver.observe(header);
}
```

The observer reports the real height once the view is shown, and again whenever the header wraps differently. It is disconnected at the start of every `kbBuildToc()`, so an article with no contents list never leaves one watching a detached header.

## 🃏 Cards and rows (#481)

| Function | Does |
|---|---|
| `kbListIsMixed()` | true when `articles` come from more than one folder (unfiled counts as one) - computed once per `renderArticleList()` |
| `kbFolderLabel(article, mixed)` | the folder path; more than three parts lose the middle (`[first, '…', last two]`), the whole path in `title`; a folder this analyst cannot see shows nothing rather than a guess |
| `kbStateBadges(article)` | *Review overdue* / *Review due soon* from `review_state`; *Customers* / *Public* from `audience` |
| `kbCardPerson(article)` | author, owner or both, by `window.KB_LIST_PERSON` |

```js
function kbCardPerson(article) {
    const by = `<span>${escapeHtml(window.t('knowledge.list.by', { name: article.author_name }))}</span>`;
    const owner = article.owner_name
        ? `<span>${escapeHtml(window.t('knowledge.list.owner', { name: article.owner_name }))}</span>` : '';
    const mode = window.KB_LIST_PERSON || 'author';
    if (mode === 'owner') return owner || by;
    if (mode === 'both') return by + (owner && article.owner_name !== article.author_name ? owner : '');
    return by;
}
```

`kbFolderLabel()` used to show only the last folder's name, and only at the top level while searching. "Mixed" covers that case and any other list that spans folders, including a folder with shortcuts in it.

In the Cards layout the info line used to be one unwrapped line; with an owner and a path everything was cut to *By ... Own...*. It now wraps (`.kb-layout-cards .article-card-info { flex-wrap: wrap; }`), the path takes a line of its own, and the date has a class (`kb-card-date`) so no rule depends on its position. Cards in a row stay the same height because the grid stretches them.

### Two values printed into the page

```php
$kbTocStmt = $kbPrefConn->prepare("SELECT preference_value FROM user_preferences WHERE analyst_id = ? AND preference_key = 'knowledge_article_toc' LIMIT 1");
$kbShowToc = $kbTocStmt->fetchColumn() !== 'hide';
...
if (in_array($kbPersonVal, ['author', 'owner', 'both'], true)) $kbListPerson = $kbPersonVal;
```

```html
<script>window.KB_SHOW_TOC = true; window.KB_LIST_PERSON = "author";</script>
```

Server-side rather than fetched, for the same reason as the sidebar mode: an article opened from a link would otherwise draw before the answer came back, and the contents list or the names would change under the reader.

### The personal-tab fix

`knowledge/settings/index.php` loaded the Left panel tab's choices only in `switchTab()`. An analyst with no Knowledge settings rights sees only that tab, so it opens first and `switchTab()` never runs - every choice showed nothing ticked. `DOMContentLoaded` now loads them when that tab is the active one.

## 🖨️ The branded PDF (#493)

`buildArticlePdf()` fetches the Branding slots once per page (`kbPdfBranding()`, `../api/system/get_branding.php`; a failure is not cached and the PDF prints without the branded text) and lays out two bands.

- **Tokens:** `resolveSlot(raw, page, pages)` removes `{{logo}}` (it is drawn, not printed), fills `{{title}} {{author}} {{version}} {{modified}} {{page}} {{pages}}`, and leaves an unknown token as typed.
- **The page counter:** when no slot names `{{page}}` / `{{pages}}`, the first empty footer slot - right, centre, left - gets an internal `{{pagelabel}}` (*Page X of Y*, `knowledge.share.pdf_page_of`); when all three are full it is a second line under the right one.
- **The fonts:** the header and footer text is passed to `FitsmPdf.create()` with the article, so the writer fetches every script they need.

```js
// Measured with three-digit page numbers, so a long PDF never outgrows its band.
const headerH = Math.max(0, ...header.map(s => layoutSlot(s, 'header', 999, 999).h));
const footerH = Math.max(0, ...footer.map(s => layoutSlot(s, 'footer', 999, 999).h));
const headerRule = headerH ? TOP + headerH + 2 : 0;
const footerRule = footerH ? pageH - BOTTOM - footerH - 2 : 0;
const topLimit = headerH ? headerRule + 5 : margin;
const bottomLimit = footerH ? footerRule - 4 : pageH - margin;
```

`layoutSlot()` sizes a slot (logo at most 12mm high in the header, 6mm in the footer, never wider than a third of the page; up to three lines of text), and `drawBand()` draws one. **Every page break uses `topLimit` and `bottomLimit`** - `ensureSpace()`, `drawPicture()` and the `autoTable()` margins - so nothing enters a band. `y` is a baseline, so the first line on a new page starts at `topLimit + 4`, leaving its capitals clear of the header rule. The title starts 7mm below the header's limit: before 5.15.0 its capitals sat on the logo's bottom edge.

**The bands are drawn LAST.** Only once the article is laid out is the number of pages known, so *Page 2 of 3* is right whatever the tables and pictures did. The writer buffers its pages (`bufferPages: true`), so it can go back:

```js
const pages = doc.getNumberOfPages();
for (let p = 1; p <= pages; p++) {
    doc.setPage(p);
    if (headerH) { drawBand(header, 'header', TOP, p, pages); doc.line(margin, headerRule, pageW - margin, headerRule); }
    if (footerH) { doc.line(margin, footerRule, pageW - margin, footerRule); drawBand(footer, 'footer', footerRule + 2, p, pages); }
}
```

The download (`shareArticlePdf()`) and the email attachment (`sendShareEmail()`) both call `buildArticlePdf()`, so they are the same PDF.

**Network Mapper** resolves its slots with its own `renderSlotHtml()`. It now knows `{{page}}` and `{{pages}}` and prints `1` - otherwise a box set up for PDFs would have shown the token on every diagram.

## 🏷️ Tags for a page of articles (PR #517)

*PR [#517](https://github.com/edmozley/freeitsm/pull/517) by @Dr4inder, with a follow-up of mine (`4a929ee0d`). The user's view: [Knowledge](Knowledge) - § Deleting unused tags.*

The sidebar's tag counts leave out archived articles, but **Delete unused tags** counts every article that has the tag, archived ones included. So a tag can show **(0)** and still be kept, and until this PR nothing on screen said which archived article was keeping it. The Recycle Bin now shows each article's tags after its title.

### One function, two callers

The tags come from `KnowledgeService::tagsForArticles()` in `includes/services/knowledge.php`:

```php
public static function tagsForArticles(PDO $conn, array $articleIds): array
{
    $ids = array_values(array_unique(array_filter(array_map('intval', $articleIds))));
    if (!$ids) return [];
    $st = $conn->prepare("SELECT kat.article_id, t.id, t.name
                            FROM knowledge_article_tags kat
                            JOIN knowledge_tags t ON t.id = kat.tag_id
                           WHERE kat.article_id IN (" . implode(',', array_fill(0, count($ids), '?')) . ")
                           ORDER BY t.name, t.id");
    $st->execute($ids);
    $out = [];
    while ($r = $st->fetch(PDO::FETCH_ASSOC)) {
        $out[(int)$r['article_id']][] = ['id' => (int)$r['id'], 'name' => $r['name']];
    }
    return $out;
}
```

It returns `[articleId => [['id' => .., 'name' => ..], ..]]`, each list in name order. An article with no tags is **absent**, so every caller defaults it to `[]`. It reads **only the ids it is given** and applies no visibility of its own: the caller has already run its visibility filter, so a hidden article's tags never come back. Keep it that way - do not pass it ids the caller has not already allowed.

The Recycle Bin, `handleList()` in `api/knowledge/knowledge_archive.php`, runs it after `knowledgeVisibilitySql(..., ["lifecycle" => "archived"])`:

```php
// Tags explain why an archived article still keeps a sidebar tag in use. Only the
// rows the visibility filter above already allowed, in one query (PR #517).
$tagsByArticle = KnowledgeService::tagsForArticles($conn, array_column($articles, 'id'));
foreach ($articles as &$article) {
    $article['tags'] = $tagsByArticle[(int)$article['id']] ?? [];
}
unset($article);
```

The article list, `api/knowledge/knowledge_articles.php`, does the same. It used to prepare and run one tag query **per article** inside its loop - a list of 200 articles meant 200 tag queries. Now the tags are one query, however long the list:

```php
// Tags for the whole page in one query, not one per article (PR #517 follow-up).
$tagsByArticle = KnowledgeService::tagsForArticles($conn, array_column($articles, 'id'));
foreach ($articles as &$article) {
    $article['tags'] = $tagsByArticle[(int)$article['id']] ?? [];
```

The `(int)` on the lookup matters: PDO hands back `id` as a string, and the function keys its result by integer.

### The bin's card

`loadRecycleBin()` in `assets/js/knowledge.js` puts the title in a span of its own and the tags after it, with the same `.article-tag` pill the list uses. Every name goes through `escapeHtml()`:

```js
<div class="article-card-title recycle-bin-title">
    <span>${escapeHtml(item.title)}</span>
    ${(item.tags || []).map(tag => `<span class="article-tag">${escapeHtml(tag.name)}</span>`).join('')}
</div>
```

`.recycle-bin-title` in `assets/css/knowledge.css` makes the title row wrap, so a long title or many tags never push the card wider than a phone:

```css
.recycle-bin-title {
    display: flex;
    flex-wrap: wrap;
    align-items: baseline;
    gap: 6px;
}

.recycle-bin-title > span {
    min-width: 0;
    max-width: 100%;
    overflow-wrap: anywhere;
}
```

### TRAP: testing an endpoint by eval()-ing it

The PR's first database test cut `handleList()` out of `knowledge_archive.php` with a regular expression and `eval()`-ed it. That breaks on any reformatting of the endpoint, and it skips the endpoint's own bootstrap (session, tenancy, the `require`s), so it can pass while the real page fails. The follow-up moved the query into the service, and the test now checks the service function directly and calls the real endpoint over HTTP as a ZZ analyst. The rule sits at the top of `tests/knowledge-recycle-tags.php`:

```php
 * TRAP: never eval() a function out of an endpoint file to test it. The first version
 * of this test did, and it broke on any reformatting of the file and skipped the
 * endpoint's own bootstrap. Test the service function, and the endpoint over HTTP.
```

## 🔎 Search and tag results as one ranked list (#477)

*(After 5.19.0, asked for in [#477](https://github.com/edmozley/freeitsm/issues/477) by @Dr4inder.)*

**What was wrong.** Knowledge's own search box ran `a.title LIKE ? OR a.body LIKE ?` with the whole input as one string, newest first. So two words matched only side by side and in that order, a title hit sat below a passing mention, and a word that only appeared in the article's **HTML** (an image's file name, a class) matched too. And in the Tree layout the answer was the whole folder tree with the hits scattered through it.

**The ranking comes from the corpus.** Articles are already in `search_documents` as text (`searchIndexArticle()`, see [Full-text search](Full-Text-Search)). `includes/search/search.php` - the one file allowed to write a search query - gains `searchKnowledgeRankJoin()`, which hands back a **JOIN** rather than a list of ids:

```php
$join = " JOIN (SELECT sd.source_id AS kb_id,
                       MATCH(sd.title) AGAINST (? IN BOOLEAN MODE) AS title_score,
                       MATCH(sd.title, sd.body) AGAINST (? IN BOOLEAN MODE) AS score,
                       sd.body AS kb_text
                  FROM search_documents sd
                 WHERE sd.source_type = ?
                   AND MATCH(sd.title, sd.body) AGAINST (? IN BOOLEAN MODE)) kr ON kr.kb_id = $alias.id";
```

🔑 **Why a JOIN:** `knowledge_articles.php` keeps its own visibility clause (`knowledgeVisibilitySql()` - company, audience, folder permissions, lifecycle) in the **same** query. Ranked ids filtered afterwards would starve the results for the least-privileged reader - rule 1 at the top of `search.php`. The endpoint inserts the join before `WHERE`, puts its placeholders first, and orders `kr.title_score DESC, kr.score DESC, a.modified_datetime DESC`. Each row gets `excerpt` = `searchSnippet()` over the indexed text (never markup) and `title_hit`; the response carries `ranked` and `terms` (the parsed words and phrases to highlight).

**Never blank.** `searchKnowledgeRankJoin()` returns `null` when the corpus is not ready (Database Verification) or nothing searchable is left of the input (a one-letter word) - the endpoint then runs the old `LIKE` search, so a search never answers "nothing" about articles that exist.

**The list.** In `knowledge.js`, `loadArticles()` sets `kbQueryActive` (a search or a tag filter) and `kbSearchTerms`; `renderArticleList()` then draws `kbRenderResults()` in **every** layout, before the tree/details/cards branches: tag chips (× calls `toggleTagFilter()`), and one row per article in the server's order with `kbFolderLabel(article, true)` (#481's path), date, excerpt and tags. Highlighting splits the **raw** text and escapes each piece:

```js
return text.split(re).map((part, i) => i % 2 ? '<mark class="kb-hit">' + escapeHtml(part) + '</mark>' : escapeHtml(part)).join('');
```

Marking already-escaped HTML would cut through an entity (`&amp;`) when a search word is `amp`. In an opened article, `kbHighlightArticle()` walks the body's **text nodes** only (no markup touched) after Prism has run, and puts *Hide highlights* / *Show highlights* above the text. TRAP (in the code): a `/g` regex keeps `lastIndex` between `test()` calls - reset it per node or matches are skipped.

> ⚠️ **TRAP:** the button goes **above the table-of-contents host**, never just before the body. The body sits in `.kb-article-grid`, which on a long article is a two-column grid (text | contents); a button inserted there became the first grid cell, took the text's column and squeezed the article into the 220px contents column (fixed December 2026, [Bugs resolved](Bugs-Resolved)). `knowledge.css` also makes `.kb-article-grid > .kb-hit-toggle` span the grid, in case a later edit puts it back.

```js
(body.closest('.kb-toc-host') || body).before(btn);
```

| File | Change |
|---|---|
| 🔴 `includes/search/search.php` | `searchKnowledgeRankJoin()` |
| 🔴 `api/knowledge/knowledge_articles.php` | Ranked join, excerpts, `terms`; `LIKE` only as the fallback |
| 🟡 `assets/js/knowledge.js` (`?v=97`) | `kbRenderResults()`, `kbMark()`, `kbHighlightArticle()` |
| 🟡 `assets/css/knowledge.css` (`?v=39`) | `.kb-layout-results`, chips, `mark.kb-hit`, the toggle |
| 🟢 `tests/knowledge-search-ranked.php` | 9 checks through the real endpoint; control: the old endpoint fails 6 |

**Decided (5 December 2026):** results replace the tree in **every** layout, including Tree (the request offered "only folders with a hit" as a fallback; one list is simpler and is what Global Search already does); highlights are **on** in an opened article with a toggle there, not a setting - it only appears when you came from a search. Closest to ITIL (knowledge management): find the right article first time - ranking and context are the point.

## ⭐ The Start view and pinned articles (#480)

*(After 5.19.0, asked for in [#480](https://github.com/edmozley/freeitsm/issues/480) by @Dr4inder.)*

Opening Knowledge showed the folders - the whole tree, or every article - and nothing for what an analyst usually wants first. **Start** sits above Home in the folder list and shows six things, each from `api/knowledge/knowledge_start.php`:

| Section | Where it comes from |
|---|---|
| Search box | Enter copies the words into the sidebar search and runs it (`debounceSearch({key:'Enter'})`), so the results are #477's ranked list |
| Pinned | `knowledge_pins` for this analyst, newest pin first |
| My articles | `owner_id = me`, overdue then soon-due reviews first (`knowledgeReviewStateSql()`), then by title |
| Recently changed | the 15 latest `modified_datetime` |
| Most read in the last 30 days | `knowledge_audit` `view` rows (each reader once a day), counted per article |
| My drafts | `is_published = 0 AND author_id = me` |

🔑 **Every list goes through the same visibility clause**, inside its own query, with one small helper:

```php
[$vis, $visParams] = knowledgeVisibilitySql($conn, $viewer, 'a', ['lifecycle' => 'unarchived']);
$list = function (string $where, array $params, string $order, int $limit, string $extraCols = '', string $join = '') use (...): array {
    $st = $conn->prepare("SELECT $cols$extraCols FROM knowledge_articles a$join WHERE 1=1$vis$where ORDER BY $order LIMIT $limit");
    $st->execute(array_merge($visParams, $params));
    return $st->fetchAll(PDO::FETCH_ASSOC);
};
```

So the start page never shows a title the analyst could not open, and *Most read* counts reads of articles they can see without naming the ones they cannot. Archived articles are left out; drafts stay (`'unarchived'`). ⚠️ The count's alias is `read_count`, not `reads` - `READS` is a MySQL reserved word.

**Pins** (`knowledge_pins`: `analyst_id`, `article_id`, unique together) are each analyst's own. `api/knowledge/knowledge_pin.php` pins or unpins (`POST {article_id, pinned}`) and answers whether one is pinned (`GET`); it needs an article the analyst can read now (`knowledgeCanRead()`). One they later lose access to simply drops out of the list - the start page reads pins through the visibility clause. Pins are **personal** in the analyst lifecycle map, so they go with the analyst. Before Database Verification the table is missing: the page says so (`pins_ready: false`) and lists nothing.

**In `knowledge.js`.** `kbShowStart()` sets `kbStartActive`, draws the sections into `#articleList` (class `kb-start`) and highlights the Start row in the folder list. Three guards keep it on screen until you leave:

- `renderArticleList()` returns early while `kbStartActive` - the tree's second fetch at start-up, or a reload after a save, would otherwise paint the folder list over it;
- `loadArticles()` skips its spinner while Start is showing, and leaves Start only for a **search or a tag filter**;
- `selectFolder()` leaves Start and sets `kbListNeedsReload`, because the Tree layout's "just highlight the folder" shortcut would keep Start on screen.

**"Open Knowledge here"** is each analyst's own preference (`knowledge_open_at` in `user_preferences`, `'start'` or empty). Unset - every analyst after the upgrade - Knowledge opens at Home as before. It is not applied when the address names an article, a folder or `askai`.

**Pin in the article.** *Pin* / *Unpin* is an item in the article's **More** menu (`kbArticlePinBtn`); `kbRefreshPinItem()` runs after every article render and hides the item if the pin cannot be read.

| File | Change |
|---|---|
| 🔴 `api/knowledge/knowledge_start.php` | New - the six lists |
| 🔴 `api/knowledge/knowledge_pin.php` | New - pin, unpin, ask |
| 🟡 `assets/js/knowledge.js` (`?v=94`) | `kbShowStart()`, `kbGetOpenAt()` / `kbSetOpenAt()`, `kbRefreshPinItem()` / `kbTogglePin()`, the three guards |
| 🟡 `knowledge/index.php`, `assets/css/knowledge.css` (`?v=40`) | The More menu item; the Start view's look |
| 🟢 `database/freeitsm.sql`, `includes/db_verify_schema.php`, `includes/db_verify_indexes.php` (generated) | `knowledge_pins` |
| 🟢 `includes/analyst_lifecycle.php` | `knowledge_pins.analyst_id` - personal |
| 🟢 `tests/knowledge-start-page.php` | 10 checks |

**Decided (5 December 2026):** Start is always there, as a row above Home, and opening on it is a per-analyst preference defaulting to today's Home - the request asked for "a setting or a toggle that keeps today's view", and where Knowledge opens is each person's taste, not the team's. Pins are personal (no shared pins - that is what folders and tags are for). Closest to ITIL (knowledge management): make the knowledge people need findable in the moment - their own and the most used articles first.

## 🧭 Decided

*1 December 2026, with Ed:*

- The table of contents is a **per-analyst preference, on by default** (`knowledge_article_toc`, Settings → Left panel).
- Who cards and rows name is an **install setting**, `knowledge_list_person`, **defaulting to the author** - nothing changes until someone chooses.
- **"Due soon" is 30 days**, to match the Review page.
- The page counter is **placed automatically** in the first empty footer slot (right first) **unless a slot uses `{{page}}`**.

## 🧪 Tests

| Test | Checks |
|---|---|
| `tests/knowledge-tree-collapse.php` | 17 - the shipped tree code in Chrome with real CSS: folding hides children and never selects; aria and focus; remembered; Collapse all / Expand all; a folder in a folded branch unfolds and highlights; folded articles are out of `kbVisibleArticleIds()`; Expand all keeps a search |
| `tests/knowledge-article-reading.php` | 5 against the database (the review-state SQL from a derived table: yesterday, today, +30, +31, none - nothing written) + 33 in Chrome: breadcrumb, meta line, sidebar highlight, table of contents beside / folded / absent / off, a click lands on the heading; folder path, badges and all three person modes |
| `tests/knowledge-recycle-tags.php` | 10 against a TEST database (needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`): `tagsForArticles()` - exact ids and names in name order, an untagged article absent, ids it was not given not read, no ids no query; then the real `knowledge_archive.php?action=list` over HTTP as a ZZ non-admin analyst - tagged and untagged archived articles, a restricted archived article and its tag hidden, a live article not in the bin. ZZ rows removed in a `finally` |
| `tests/knowledge-recycle-tags-browser.php` | 7 in Chrome, no database: the shipped `loadRecycleBin()` with real CSS - tags beside their article (punctuation and Unicode), tag text cannot make HTML, an untagged card has no pills, tags between title and metadata, the three buttons still there, long tags fit and wrap on a 320px card |
| `tests/knowledge-start-page.php` | 10 through the real endpoints as two analysts, ZZ480 articles made and removed: My articles (overdue first), My drafts, Most read (30 days, an older read not counted), an archived article nowhere, pins own-only, a pin on a missing article refused, unpin |
| `tests/knowledge-search-ranked.php` | 9 through the real endpoint as a signed-in analyst, three ZZ477 articles indexed then removed: ranked by the corpus, two words in either order, title hit first, a word only in the HTML does not match, excerpt from text, the highlight words, a tag filter alone, the LIKE fallback. Control: the old endpoint fails 6 |
| `tests/knowledge-pdf-branding.php` | 13 - the shipped `buildArticlePdf()` against a recording stand-in for the writer: bands on every page with tokens filled, *Page X of Y* with the final total, no text within 2mm of either rule, table margins inside the bands, at least 6mm between logo and title, `{{page}} / {{pages}}` placement, no logo and empty boxes, Branding unreadable; plus the German string |

Seven existing Knowledge tests build sandboxes from `knowledge.js` and needed the new helpers stubbed (`kbHighlightSidebarFolder`, `kbListIsMixed`, `kbStateBadges`, `kbCardPerson`, `kbTreeCollapsed`). TRAP, as before: a test that extracts functions by name fails with *"X is not defined"* when a function it runs starts calling a new helper.

## Related pages

- [Knowledge](Knowledge) - the user's view
- [Knowledge review reminders - Developer Guide](Knowledge-Review-Reminders-Developer-Guide) - the other half of review dates
- [Knowledge - folders and security: Developer Guide](Knowledge-Folders-and-Security-Developer-Guide)
- [System → Branding - Developer Guide](System-Branding-Developer-Guide)
- [PDF exports moved to PDFKit](PDF-Exports-Move-To-PDFKit) - the shared writer
