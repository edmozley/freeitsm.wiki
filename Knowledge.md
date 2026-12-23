# Knowledge

**Folder**: `knowledge/`

> 📚 **Articles can be published to customers.** The self-service **[Help Centre](Portal-Help-Centre)** shows articles marked *Analysts and signed-in customers*. Every article starts as analysts-only.

**Colour**: Purple `#8764b8`

Rich-text knowledge base with AI chat and vector search. Articles are written in TinyMCE, organised by tags, and searchable both with traditional full-text search and semantic similarity via embeddings.

## Who can see an article

Two settings in the editor, next to Owner. They answer different questions, and you need both.

**Who can see this** — the audience:

| Setting | Who reads it |
|---|---|
| **Analysts only** | Your team. **The default for every article**, including ones written before this setting existed. |
| **Analysts and signed-in customers** | Shown in the [self-service portal's Knowledge section](Portal-Help-Centre) — signed-in requesters can search, browse and read these articles; they also appear as popular articles on the portal dashboard and power ticket-deflection suggestions. Their documents can be downloaded there too, unless a document is set to Hidden (3.7.0 - see [Documents on an article](Portal-Help-Centre#documents-on-an-article)). |
| **Anyone, including website chat** | The [web chat](Web-Chat) widget's AI can answer visitors from it. Only choose this for things you would happily show a stranger. |

**Company** *(only appears if you have more than one)* — leave it **shared with all companies** for anything generic ("how to reset your password"), or pick one company and only that company sees it.

The two are independent on purpose: scoping an article to a company still hands it to *that company's* anonymous website visitors unless the audience says otherwise.

> **Why has my chat widget gone quiet?** Because every article defaults to *Analysts only*, so after upgrading, the widget's AI has nothing it is allowed to use. Mark a few customer-facing articles public and it starts working again. The default is deliberate — an upgrade must never start showing internal runbooks to the public.

Articles in the recycle bin are never used by the chat AI either, nor is anything unpublished. The [LMS](LMS) can only build lessons from **shared** articles, because a course has no company and is shown to every learner.

## Folders

Articles are organised into folders, one folder per document, so there is always a single honest answer to *"where is it?"*. Drag a document onto a folder to file it; **Ctrl**-drag to leave a shortcut instead. Folders can be nested, and dragging a folder takes everything inside it.

**Home** shows what is filed at the top level, plus the folders — not every article you own, any more than opening a disk lists every file on it. Searching and tag filters still look everywhere, and say which folder each result came from.

The main pane offers **four views** — **List**, **Cards**, **Tree** and **Details** — remembered per analyst. Documents sort alphabetically with folders above them. Switching away from Tree shows the same thing as opening that view fresh (the top level, not every article flattened out).

**A folder's count includes everything beneath it** - the articles in it and in all its subfolders, so a folder that only holds subfolders no longer reads 0. Only folders you can open are counted. In **Details** the count sits beside the folder's name.

**The folder panel can be resized.** Drag the edge between the panel and the articles to make it wider (for long folder names) or narrower, or click the edge and use the **Left** / **Right** arrow keys (**Home** / **End** for narrowest / widest). It stays between 200px and half the window, and the width is remembered in this browser. If the panel is set to open on hover, it stays open while you are typing or tabbing inside it.

In **Tree**, choosing a folder in the left panel keeps the tree where it is and scrolls the folder into view if it is off screen; **Up a level** and the breadcrumb do the same.

### Folding the tree (5.15.0)

In **Tree**, every folder with something inside it has an arrow beside it ([#464](https://github.com/edmozley/freeitsm/issues/464), raised by @Dr4inder). Click it to fold the folder away - its subfolders and articles disappear and the folder row stays - and click again to open it. **Collapse all** and **Expand all** sit above the tree: Collapse all leaves only the top-level folders (and the unfiled articles), Expand all opens everything. Folding never selects a folder, opens an article or ticks a box.

- **Remembered in this browser**, so the tree comes back the way you left it.
- **Filters stay on.** With a search or a tag filter, Expand all opens only what the filter found.
- **Choosing a folder inside a folded branch** - from the left panel or the breadcrumb - unfolds the folders above it, so it is on screen and highlighted.
- **A folded article cannot be selected by accident.** Shift-click ranges and Ctrl+A take only the rows you can see.
- **Keyboard:** the arrows and both buttons are ordinary buttons - Tab reaches them, Enter or Space works them, and a screen reader hears "Collapse Networking" or "Expand Networking".

Several articles can be **ticked** and then moved into a folder or given a new audience in one go. A plain click always opens a document, so the tick box is the selection mechanism; **Shift** and a tick takes a range, and the arrow keys, **Space**, **Ctrl+A** and **Escape** all work. The tick always matches the selection, in every view and with a tag filter on.

**Delete from the right-click menu.** Right-click an article, in any view, and choose **Delete** to send it to the **Recycle Bin** without opening it first. It is the same action as **Archive** on an open article (the confirmation, the Recycle Bin, Restore), only quicker. A shortcut still has **Remove shortcut**, which takes away the pointer and leaves the article alone.

**Deleting a folder.** Right-click → **Delete**. A folder still has to be empty of articles and subfolders, but **articles in the Recycle Bin do not count**: once everything in a folder has been deleted, the folder can go too. Those articles stay in the Recycle Bin, and **restoring one brings its folder back** - and any parent folders that were deleted with it - in the same place, with the same permissions.

**Esc closes the open Knowledge dialog** (History, Permissions, Move, Tags, Share by email, name prompts, Archived article, Exceptions), exactly as its Close or Cancel button would. And typing a search while an article is open now takes you to the results, as choosing a folder does; an unsaved edit is never hidden.

### Badges, folder paths and owners in the list (5.15.0)

Cards and list rows say more about each article ([#481](https://github.com/edmozley/freeitsm/issues/481), raised by @Dr4inder):

| Beside the title | When |
|---|---|
| **Review overdue** (red) | its next review date has passed |
| **Review due soon** (amber) | its review is due within 30 days - the same window as Knowledge → Review |
| **Customers** / **Public** (blue) | customers, or anyone on the internet, can read it |

An internal article with nothing due carries no badge. **Details** shows the same badges, and the Draft badge, after the name.

**The folder path.** Whenever a list holds articles from more than one folder - a search, a tag filter, a folder with shortcuts in it - each article shows its folder as a path, *Service Desk › Runbooks*, so two articles with the same title in different folders can be told apart. A long path loses its middle (*Product › … › Client › Install*), and the whole path is in the tooltip. Browsing a single folder, every article is in that folder, so nothing is shown.

**Author or owner.** After an import every article has the same author - whoever ran the import - while the owner is the person to ask. **Knowledge → Settings → Display** chooses what cards and rows name, for everyone:

| Name on each card and row | Shows |
|---|---|
| **The author** (the default) | *By ...* - as before |
| **The owner** | *Owner: ...*, or the author when an article has no owner |
| **The author and the owner** | both, and the name once when they are the same person |

*Decided with Ed, 1 December 2026: an install setting rather than a personal one, defaulting to the author so nothing changes until someone chooses; "due soon" is 30 days so a badge never disagrees with the Review page.*

→ **[Knowledge — folders and security](Knowledge-Folders-and-Security)**

## Permissions

Beyond the audience above, a folder or an individual document can be restricted to **named** analysts, teams or portal users.

Every folder and every document is either **Open** — the list is who is *shut out* — or **Restricted to chosen people**, where the list is who is *let in*. The list means the opposite thing in each, which is the one thing to understand before using it. Because an object is only ever one or the other, an access list **cannot contradict itself**: there is no allow/deny precedence to learn.

By default a document inherits **the same permissions as the folder above**. **Permission exceptions** in the left panel lists everything that does not, because an exception you cannot see is one nobody will ever audit.

Whether restricting a folder protects what is inside it is an install-wide setting — *folders are containers* (the default) or *folders are filing* — under **Knowledge › Settings › Permissions**, with a preview of how many document readings the change would gain or lose.

The same rules apply to analysts, the self-service portal, the AI assistant, the website chat and the REST API. **An administrator can always read anything**, and every use of that floor is recorded separately from ordinary reads.

→ **[Knowledge — folders and security](Knowledge-Folders-and-Security)** · **[Developer Guide](Knowledge-Folders-and-Security-Developer-Guide)**

## Network diagrams

An article can be linked from a [Network Mapper](Network-Mapper#knowledge-articles) diagram - from one node or shape on it, or from the diagram as a whole. When it is, the article shows a **Network diagrams** panel listing them, so a reader can jump from the runbook to the picture. The panel only lists the current version of each diagram, and only shows when the reader has Network Mapper access. The link respects this article's own visibility: someone who cannot read the article sees it on the diagram as *an article you don't have access to*, never its title.

## Attached documents

Files and links can be attached to an article — the manuals, procedures and PDFs an article refers to. The article **lists** them; adding and removing lives in the **editor**, because reading an article is not editing it.

## Editing

- TinyMCE editor with the full toolbar (formatting, lists, tables, links)
- **Full screen** (button beside Save, desktop only) - just the editor, filling the whole window with nothing else on screen. Press **Esc** to come back, or use the full-screen button at the end of the toolbar
- **Link to another article** - select the words, click **Link**, then the folder icon beside **URL**. A list of the articles you can see opens, each with its folder; type to search, click one, and the address (`?article=N`) is filled in. Whatever you typed in *Text to display* is kept. The link opens the article in its own folder, and in the self-service **Help Centre** it opens for requesters who may read it (an article they may not read says so, as any link would). *(PR #253)*
- Tag-based organisation — assign multiple tags per article
- Article versioning — save as a new version to archive the previous content with full version history
- Article archiving with a recycle bin (soft delete, restore, configurable auto-purge after N days); each article in the bin shows its tags after its title, so you can see which archived article is keeping a tag in use

## Pictures in an article (5.15.0)

Click a picture in an article and it opens enlarged in the same viewer Files uses ([#474](https://github.com/edmozley/freeitsm/issues/474)): zoom in and out, Fit, full screen, **Download**, and - when the article has more than one picture - previous / next (or the **Left** and **Right** arrow keys) and a **Slideshow**. **Esc** closes it and you are back where you were in the article. The pointer turns into a magnifier over a picture, so it is obvious it can be clicked.

Articles brought across from another knowledge base often wrap every picture in a link to the picture itself. Before 5.15.0 clicking one left the article for the bare image, and **Back** was the only way home. A link that holds nothing but a picture, and points at a picture, now opens in the viewer instead - at the link's address, which is often the full-size version. **Every other link stays a link**, and Ctrl-click or middle-click still opens a new tab.

On a phone the picture you tapped opens full screen, as a file in Files does - one picture, without previous / next.

**In the Help Centre too (5.17.0).** Customers reading an article in the self-service portal get the same: a picture opens enlarged in the same viewer, with the article's other pictures to step through, and a picture wrapped in a link to itself opens there instead of leaving the article. The code is shared - `assets/js/article-pictures.js` (`ArticlePictures.init(body, nameFor)`), loaded by the Knowledge page and, through `$needsPictureViewer` in `self-service/includes/footer.php`, by `self-service/help-centre.php`. The viewer is handed only the article's own picture addresses, so the portal needs no Files access for it. Full detail: [Pictures in an article - Developer Guide](Article-Pictures-Viewer-Developer-Guide).

## More actions above an article (5.15.0)

Above an article, **Share** and **Edit** are always there - and **Publish** while it is a draft. The actions used less often are in the **...** menu ([#479](https://github.com/edmozley/freeitsm/issues/479)):

| In the ... menu | |
|---|---|
| **Move** | file it in another folder |
| **History** | who read and changed it (only for someone who may change its access) |
| **Permissions** | who may read it (only for someone who may change its access) |
| **Archive** | last, apart from the rest and in red - sends it to the Recycle Bin |

Archive used to be a large red button right beside Edit; now the button that removes an article is never the one beside the one you use every day. The menu works from the keyboard: the first item takes the focus, the **Up** and **Down** arrows move between items, and **Esc** closes it and puts the focus back on **...**. On a phone the bar at the bottom of the screen has three buttons - Share, Edit and ... - and the menu opens as a sheet from the bottom, like Share.

## Reading an article (5.15.0)

An open article now says where it lives, who looks after it and whether it is current ([#478](https://github.com/edmozley/freeitsm/issues/478), raised by @Dr4inder).

- **Where it is filed.** Above the title: *Home › Service Desk › Runbooks*. Each part opens that folder. The left panel highlights the article's own folder while you read it - not wherever you came from - and goes back to your list's folder when you return to the list.
- **Owner, review date and audience** join the line under the title: *Owner: ...*, *Review by 12 Jan 2027* (red - *Review overdue since ...* - once the date has passed, amber when it is within 30 days) and *Audience: Analysts only / Customers / Public*. All three are set in the editor; an article with no owner or no review date simply leaves that part out. On a phone they wait behind the tap that opens the rest of the details, except an overdue review, which stays in view beside *Modified*.
- **A table of contents.** An article with **three or more** H2 and H3 headings gets a list of them. On a wide screen it sits in a column beside the text and **stays in view as you scroll**; in a narrower window or on a phone it is a folded **Contents** block above the text. Click an entry to jump to that heading (the heading takes the keyboard focus too). Each person can switch it off in **Knowledge → Settings → Left panel → Table of contents** - *Hide* gives the text the full width back.

*Decided with Ed, 1 December 2026: the table of contents is a personal choice, on unless switched off - some people read top to bottom and want the width back.*

Developer view: [Knowledge - reading and lists: Developer Guide](Knowledge-Reading-and-Lists-Developer-Guide).

## Versions (5.17.0)

*From [#465](https://github.com/edmozley/freeitsm/issues/465), by @Dr4inder.* Saving with **Save as new version** has always kept the text as it was before, but until 5.17.0 only the REST API could read it. Now **Versions**, in an article's **⋯** menu, lists them - the current text first, then each saved one with who saved it and when.

- **Open** a version to read it as it was.
- **Compare with** any other version - the current one is chosen for you - to see what changed: added words in green, removed ones struck through in red. It compares the words, so a change of formatting alone does not show.
- **Restore** puts back the version's **title and text** - the owner, folder, tags, audience and access stay as they are now. The current text is kept as a version **first**, so a restore never loses anything and can itself be undone. It is recorded in the article's History as *Earlier version restored*, with the version number.
- **Who:** anyone who can open and save the article - the same people. An old version can hold text that was taken out on purpose, so it is never shown more widely than the article itself.
- **Every save, or only when asked:** **Knowledge → Settings → Versions → Keep a version** - *Only when Save as new version is ticked* (the default, as before) or *Every time the title or text changes*. With every time on, a bad edit can always be undone; a save that changes neither (a review date, say) keeps nothing.

**For developers:** `KnowledgeService::listVersions()`, `getVersion()`, `restoreVersion()` and `autoVersionOn()` (`includes/services/knowledge.php`), served by `api/knowledge/versions.php`. A row in `knowledge_article_versions` holds the text **as it was before** the save that kept it, under the number it had then; the article row is always the current version. A restore is an ordinary `saveArticle()` with `save_as_version`, so it takes the same locks, size checks and events, plus the `version_restore` audit action. The comparison is in `assets/js/knowledge.js` - `kbVersionText()` turns each version into plain text, `kbDiff()` is Myers' algorithm on words. Tested by `tests/knowledge-versions.php`. Full detail: [Knowledge versions - Developer Guide](Knowledge-Versions-Developer-Guide).

### Policies

An article can be a **policy** in the LMS - something people must read and accept ([LMS - Policies](LMS#policies)). It then shows a **Policy** note under its title, with a link to who has accepted it for LMS managers:

![The Policy note under an article's title](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/policy-knowledge-note.png)

After **Save as new version** of a policy article you are asked whether it is a **Minor change** (everyone's acceptance stands - also what happens if you close the question) or whether everyone must **Accept again**. With **Keep a version** set to *every time*, an ordinary save makes a new version without asking - it counts as a minor change. Only an LMS manager or the article's owner can ask everyone again.

## Drafts and Publish (5.7.0)

Some articles start as **drafts**: anything the AI writes for you (the [Assistant](#assistant), **Write up** on a ticket, a project's document) and anything a migration script imports with `is_published: false`. A draft shows a **Draft** badge in the article list and under its title - *"Only analysts can see this article until it is published"* - and requesters, the Help Centre, web chat and AI answers ignore it.

Read it, click **Edit** to change what needs changing, then click **Publish** above the article. Publishing asks first, then makes the article visible to everyone its audience and permissions allow, and runs any workflow set to start when an article is published.

Anyone who can edit an article can publish it - the same people who can already create a published one. *Decided with Ed, 19 November 2026.*

> Before 5.7.0, drafts looked exactly like published articles to analysts and nothing could publish them. It was found while reviewing [PR #378](PR-378-Knowledge-Migration-API); the write-up is there.

## Migrating from another knowledge base (5.7.0)

A script can recreate your old knowledge base through the REST API - folders, articles, access lists and the pictures inside articles - and can be stopped and run again without making duplicates. Restricted articles are restricted from the moment they arrive. See [REST API: Knowledge - Migrating a knowledge base in](REST-API-Knowledge#-migrating-a-knowledge-base-in).

Pictures you paste into the editor are still kept inside the article itself; pictures a migration uploads are stored as protected files and checked against the article on every view. **Nobody who is not signed in can see either.**

## Deleting unused tags (5.15.0)

A tag stays in the sidebar after the last article using it has dropped it, showing **(0)**. A **Knowledge administrator** sees **Delete unused tags** under the tag list whenever a tag shows 0 ([#463](https://github.com/edmozley/freeitsm/issues/463)). It lists the tags no article uses **at all**, names them in the confirmation, and deletes those.

**What counts as used:** any article that has the tag - **archived articles and drafts included**. The sidebar count leaves out archived articles and articles you cannot see, so a tag showing (0) may still be in use; it is kept, and if nothing is really unused you are told so. Deleting a tag never changes an article. A tag that was an active filter stops filtering.

**Finding the article that keeps a tag.** Since PR #517 (by @Dr4inder) each article in the **Recycle Bin** shows its tags after its title, as the same small pills the article list uses. So when a tag shows **(0)** and **Delete unused tags** still keeps it, open the Recycle Bin and look for the tag: the archived article carrying it is the reason. Restore that article and the tag counts again; delete it permanently and the tag becomes truly unused, so the next **Delete unused tags** removes it. The Recycle Bin lists only the archived articles you could see when they were live - a tag held by an archived article you cannot see is still kept, and you will not find it there.

## Start *(after 5.19.0, [#480](https://github.com/edmozley/freeitsm/issues/480))*

**Start**, above Home in the folder list, is a page for what you usually want first:

- a **search box** in the middle (Enter shows the ranked results);
- **Pinned** - articles you pinned from an article's **More** menu (*Pin* / *Unpin*). Pins are yours alone;
- **My articles** - the ones you own, overdue and soon-due reviews first;
- **Recently changed**, **Most read in the last 30 days** and **My drafts**.

Every list shows only articles you may read. Tick **Open Knowledge here** at the bottom to open Knowledge on Start every time; unticked (the default), it opens at Home as before. A link to an article or a folder still opens that article or folder.

![The Start view: a search box, Pinned, My articles, Recently changed, Most read, My drafts](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/480-start.png)

Why it works this way, and how: [Knowledge reading and lists - Developer Guide](Knowledge-Reading-and-Lists-Developer-Guide#-the-start-view-and-pinned-articles-480).

## Feedback *(after 5.19.0, [#468](https://github.com/edmozley/freeitsm/issues/468))*

- **Was this helpful?** Every article ends with **Yes** / **No**, here and in the portal's [Help Centre](Portal-Help-Centre). Each signed-in reader has one vote and can change it; a **No** can say what was missing. There are no anonymous votes.
- **Report as outdated** (analysts) asks what is wrong, makes the article due for review today, and tells its owner in the bell.
- **The comments** - every No that said something, and every outdated report - show **to analysts only**, under the article, newest open first. The article's owner (or a Knowledge manager) can **Resolve** each one once it is fixed. The portal never shows them.
- The owner is told through the bell (*Feedback on an article you own*), which each person can switch off in Preferences.
- The **Review** page has a **Feedback** tab: every article with open feedback.

![Under an article: Was this helpful? Yes / No, the counts, Report as outdated, and the readers' comments with Resolve](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/468-analyst.png)

How it works and why: [Knowledge feedback - Developer Guide](Knowledge-Feedback-Developer-Guide).

## Used in tickets *(after 5.19.0, [#467](https://github.com/edmozley/freeitsm/issues/467))*

Under an article, **Used in N tickets** opens to list them: every ticket where a reply or a note linked the article, or an analyst linked it by hand. The number counts every ticket; the list shows only the ones **you** may open (company and department, as everywhere), with *N more in tickets you cannot open* for the rest. Nothing shows until a ticket has used it.

![Under an article: Used in 1 ticket, with the ticket, its status and how it was linked](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/467-used-in.png)

Sending an article from a ticket - the reply's article picker and the note's **Article** button - is on the [Tickets](Tickets#knowledge-articles-in-replies-and-notes-after-5190-467) page. How it works: [Knowledge in tickets - Developer Guide](Knowledge-In-Tickets-Developer-Guide).

## Search

- **Full-text search** on title + body across all active articles
- **Results as one ranked list** *(after 5.19.0, [#477](https://github.com/edmozley/freeitsm/issues/477))*: while a search or a tag filter is on, every layout - Tree included - shows one list instead of folders: best matches first (a word in the title above a passing mention), each with its folder path, tags, date and the text around the hit with the words highlighted. Words can be in any order, and only the text counts - not the page's formatting or image names. The tags you picked are chips above the list; × removes one, and tags and words combine. Open a result and the words are highlighted in the article too, with **Hide highlights** above the text. ([How](Knowledge-Reading-and-Lists-Developer-Guide#-search-and-tag-results-as-one-ranked-list-477))

![Search results: one ranked list with the folder path, the excerpt and the words highlighted, a tag chip above](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/477-results.png)
- **Tag filtering** in the sidebar
- **Vector / semantic search** — articles are embedded on save with the embedding model you choose (below); queries find conceptually related articles even when the words don't match

### Embeddings *(5.12.0, [#449](https://github.com/edmozley/freeitsm/issues/449))*

Two models are involved in Ask AI, and they are set in two places:

| Step | What it does | Set on |
|---|---|---|
| **Finding** the articles | Turns each article, and the question, into numbers (an *embedding*), so the closest articles are found by meaning | **Knowledge → Settings → Embeddings** |
| **Writing** the answer | Reads those articles and answers | **Knowledge → Settings → AI** |

The embedding model can be **OpenAI**, **Azure OpenAI** or **your own server** (anything OpenAI-compatible: Ollama with `nomic-embed-text`, LM Studio, vLLM), whatever writes the answers. OpenRouter and Anthropic cannot make embeddings. Choose your own server and no article text leaves your network.

- **Provider, address or key, model** (listed by the server), **Save**, **Test** - Test embeds one sentence and says how long it took.
- **Changing the model** means the articles need embedding again: vectors from different models cannot be compared, so the old ones stop counting and **Generate** redoes them. Until it has, Ask AI and the web chat use every article instead of the closest few.
- **Generate** is greyed out, with the reason, until an embedding model can work. A run that meets an error that would stop every article (no key, a key refused, no connection, an unknown model, a quota) stops at once and says why on the page; articles already done are kept.
- **Upgrading**: an install that had an OpenAI key keeps OpenAI `text-embedding-3-small` and every vector it has. Nothing to do.
- The Knowledge **assistant**'s gap analysis uses the same model for tickets, and starts its ticket cache again when the model changes.

Developers: [Knowledge embeddings - developer guide](Knowledge-Embeddings-Developer-Guide).


## A picture from Files *([#424](https://github.com/edmozley/freeitsm/issues/424))*

The article editor's **Insert picture from Files** button (under **...** on a narrow window) opens the Files picker, showing only pictures. The chosen picture goes into the article **as a copy**:
- it's fetched through Files with your own rights, so you need **Download** on the folder;
- it's scaled and capped like a picture from your computer;
- its name becomes the alt text.

**Why a copy, not a link:** most readers of an article can't open the Files folder it came from, whether they're other analysts or portal users. A linked picture would be blank for them. A document you want kept in one place belongs in the article's **Documents**, attached **From Files** as a link. The code is `kbInsertPictureFromFiles()` in `assets/js/knowledge.js`, and the picker's `accept: 'image'` is in `assets/js/files-picker.js`.
## Ask AI

AI chat panel powered by your chosen provider — **Anthropic Claude, OpenAI, or any model via OpenRouter** (see [AI Providers](AI-Providers)). The user asks a question; the model searches the knowledge base via vector similarity, picks relevant articles, and answers grounded in those articles' content. Sources are cited so the user can verify and read deeper.

Also accessible from the [Tickets](Tickets) reading pane via the *Ask AI* button — useful when triaging an unfamiliar incident.

### Rules the assistant must follow *(after 5.19.0, [#525](https://github.com/edmozley/freeitsm/issues/525))*

**Settings -> AI -> Rules the assistant must follow**: your own rules, one per line - *"Never suggest installing or uninstalling software - offer to put the person through to the service desk instead"*, *"Do not ask for passwords"*. They are added to **every** Knowledge AI answer, here and in the [web chat](Web-Chat), last and marked as overriding anything else the AI is told. Empty by default (nothing changes until you write some); up to 4,000 characters.

Rules **ask** the AI; a model can still slip. What must never happen is enforced in code instead - for the web chat, the limit on answers and the AI going quiet once a person is involved ([Web chat](Web-Chat#handing-over-to-a-person-after-5190-525)).

![Knowledge -> Settings -> AI: Rules the assistant must follow](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/525-ai-rules.png)

### Picture descriptions *(next release, [#605](https://github.com/edmozley/freeitsm/issues/605))*

Optional, in **Knowledge -> Settings -> AI**: a separate model that can see pictures describes each picture in your **public** articles once, so the website chat can choose the right picture to show by what it shows, not only by its caption. Without it the chat still shows pictures. Details and settings: [Web Chat - picture descriptions](Web-Chat#picture-descriptions---optional-next-release-605).

## Assistant

Reads your closed tickets and reports what the knowledge base is missing — *"I read 340 closed tickets from the last 90 days. Your knowledge base is missing six things."* Each finding is a question the desk has answered repeatedly with no article covering it (*"Cannot open shared mailbox in Outlook — asked 14 times"*), with the tickets attached as evidence.

**Draft** writes the article, streaming as it goes — and it is allowed to say **no**. A ticket recording only *"reset password, asked user to log in again"* is refused rather than padded out, because a knowledge base full of padding teaches people to stop searching it. When it refuses it asks two to four specific questions about that ticket; answer them and it writes the article from your answers.

Drafts always land **unpublished** — nothing AI-written reaches the portal, the web chat or the AI answers until a human publishes it. See [Drafts and Publish](#drafts-and-publish-570).

The same judgement is available from a solved ticket via the **Write up** button in the [Tickets](Tickets) reading pane.

Finding the gaps works with **no AI spend at all** (it matches on wording rather than meaning); only drafting needs a model, and it reuses the Ask AI provider above.

→ [Knowledge Assistant](Knowledge-Assistant) · [Knowledge Assistant — Developer Guide](Knowledge-Assistant-Developer-Guide)

## Reviews and reminders (5.15.0)

An article is either a **draft** (only analysts can see it) or **published**. Anyone who may edit an article may publish it - **there is no separate approval step**. Before 5.15.0 the in-app help described one (Pending Review, Approved, Changes Requested); it never existed, and the help now describes what Knowledge does ([#466](https://github.com/edmozley/freeitsm/issues/466)).

What keeps articles current is their **owner** (who to ask) and their **next review date** (when someone should look again), both set in the editor. **Knowledge → Review** lists every article by its review date, with tabs for overdue, due in the next 30 days and no review date, and the Watchtower attention card counts the overdue ones.

**Review reminders** ([#469](https://github.com/edmozley/freeitsm/issues/469)) tell owners, so nobody has to remember to look. They are **off** until a Knowledge administrator turns them on in **Knowledge → Settings → Reviews**:

| Setting | Choices |
|---|---|
| **Remind owners** | Off (the default), Weekly (the first run of each week), Daily |
| **Include reviews coming up** | No - only due today or overdue; or due within 7 (the default), 14 or 30 days |
| **Articles with no owner go to** | Nobody, or one analyst. Also used when an owner has left (is no longer active) |

Each person gets **one** bell notification per day or week - *"3 Knowledge articles are due for review"*, with *"1 overdue, 2 due within 7 days"* - linked to Knowledge → Review. It gives **counts, never titles**: the Review page then shows each person only the articles they may read. Archived articles and articles with no review date never count. Each analyst can switch these notifications off in **Preferences → Notifications** (*Knowledge articles are due for review*). They are sent by the **Knowledge review reminders** background job, which shows in **Reporting → System logs → Background jobs** while reminders are on. Developer view: [Knowledge review reminders - Developer Guide](Knowledge-Review-Reminders-Developer-Guide).

## Email Sharing

Articles can be emailed externally via the configured mail provider — handy for sharing a how-to with a user when closing a ticket.

## PDF

**Share → PDF** downloads the article as a searchable PDF, and an emailed article can carry one. It prints every language FreeITSM ships — Polish, Hindi, Tamil and the rest — wraps within the margins, prints the article's tables as tables, and carries your organisation's logo (**System → Branding**), or none if you have not set one. Chinese, Japanese and Korean are not covered yet. Since [#254](Issue-254-PDFs-Could-Not-Print-Polish); how PDFs are made: [PDF exports moved to PDFKit](PDF-Exports-Move-To-PDFKit).

### The Branding header and footer (5.15.0)

Every page of an article PDF - downloaded, or attached to an email - carries the **header and footer set in System → Branding** ([#493](https://github.com/edmozley/freeitsm/issues/493), raised by @Dr4inder): the same left, centre and right boxes Network Mapper diagrams use, so there is one place to brand output. The tokens are filled in for the article - `{{logo}}`, `{{title}}`, `{{author}}`, `{{version}}` (*Version 4*) and `{{modified}}` - and an empty box stays empty.

- **Page numbers.** Every page says **Page 1 of 3** in the reader's language (*Seite 1 von 3* in German), always with the final total. It goes in the first empty footer box, right first; when all three are in use, on a second line under the right one. To put it somewhere else, use the new `{{page}}` and `{{pages}}` tokens in any box - `{{page}} / {{pages}}` prints *1 / 3* - and then no second counter is added.
- **The article never runs into the header or footer**, on any page: paragraphs, pictures and tables that cross a page all stop above the footer and start below the header.
- **A clear gap between the logo and the title**, even with a logo that carries a tagline or a title that wraps.
- **No logo uploaded, or empty boxes:** nothing is printed in their place - no placeholder text and no broken picture. If the Branding settings cannot be read, the PDF still prints, with its page numbers.

*Decided with Ed, 1 December 2026: the page counter places itself unless a box asks for it with `{{page}}`, so it appears without anyone editing Branding.*

## Settings

- **Email settings**: SMTP / Graph configuration for outbound article emails
- **AI settings**: provider / model / key for Ask AI (Anthropic, OpenAI or OpenRouter — see [AI Providers](AI-Providers))
- **Embeddings**: the embedding model that finds the articles - OpenAI, Azure OpenAI or your own server - and Generate ([above](#embeddings-5120-449)). Before 5.12.0 this was an OpenAI key on the AI tab.

- **Reviews** (5.15.0, [#469](https://github.com/edmozley/freeitsm/issues/469)): review reminders to article owners - [above](#reviews-and-reminders-5150).
- **Display** (5.15.0, [#481](https://github.com/edmozley/freeitsm/issues/481)): whether cards and rows name the author, the owner or both - [above](#badges-folder-paths-and-owners-in-the-list-5150).
- **Left panel** (personal): the sidebar's behaviour, where you browse folders, and - since 5.15.0 - the **table of contents** beside long articles ([above](#reading-an-article-5150)). *5.15.0 fix: someone without Knowledge settings rights lands straight on this tab, and its choices used to show nothing ticked; they now load with the page.*
- **Images** (5.9.0, [#417](https://github.com/edmozley/freeitsm/issues/417)): the largest picture an integration may upload through the REST API - 5, 10 (the default), 20, 25 or 50 MB. For each size it shows whether this server's PHP can take it, and what to raise if not; FreeITSM never changes server settings itself. Pictures added in the article editor are not affected. See [REST API - Knowledge](REST-API-Knowledge).

API keys are encrypted at rest and masked in API responses.

## Help

Interactive guide at `knowledge/help.php` covering article creation, publishing and reviews, Ask AI, search and navigation, sharing and export. Scroll-spy sidebar. *(5.15.0: the "Review workflow" section described an approval step that does not exist and was rewritten - [#466](https://github.com/edmozley/freeitsm/issues/466).)*

## Key Tables

| Table | Purpose |
|-------|---------|
| `knowledge_articles` | Core article record — including `tenant_id` (owning company; **NULL = shared with all**) and `audience` (`internal` / `customer` / `public`) |
| `knowledge_article_versions` | Earlier versions - the text before each versioned save ([Versions](#versions-5170)) |
| `knowledge_article_tags` | Many-to-many tags |
| `ticket_knowledge_articles` | The tickets that used each article (after 5.19.0, #467) - [Knowledge in tickets](Knowledge-In-Tickets-Developer-Guide) |
| `knowledge_tags` | Tag definitions |
| `knowledge_articles.embedding` / `embedding_model` | The article's vector (JSON) and which model made it (`openai:text-embedding-3-small`, `compatible:nomic-embed-text`). *Corrected 28 Nov 2026: this row used to name a `knowledge_embeddings` table, which has never existed.* |
| `knowledge_images` | Pictures uploaded to an article through the REST API (5.7.0); files in `uploads/knowledge/` |
| `knowledge_api_references` | A migration script's `client_reference` for each create, so a retry finds the original (5.7.0) |

## For developers

⚠️ **`knowledge_articles.tenant_id IS NULL` means "shared with EVERY company"** — the opposite of what NULL means for tickets, assets and changes, where it means "belongs to the Default company". Consequently Knowledge must **never** use the shared scoping helpers:

| Don't use | Use instead | Why |
|---|---|---|
| `activeTenantFilter()` | `knowledgeTenantFilter()` | The generic one only shows NULL rows while *Default* is the active company — every shared article would vanish for every other company. |
| `apiKeyTenantFilter()` | `apiKeyKnowledgeFilter()` | Same trap on the REST side. Its docblock even says "for tickets, problems, and any future tenant-scoped module" — Knowledge is the exception. |

The SQL looks nearly identical, the meaning does not, and getting it wrong fails **silently**: no error, tests green, an MSP's generic articles just quietly disappear for most clients. Both correct helpers carry loud docblocks.

Other notes:

- `audience` is an ordered ladder (`internal` → `customer` → `public`), not a flag per channel. A reader declares its own rung and sees everything at or above it. Values are `Audience::` constants (`includes/knowledge/audience.php`) for the same reason as `Cap::` — a typo that silently matches nothing is a disclosure, not a bug.
- Why a ladder and not a flag per channel: the readers aren't peers — they're **degrees of trust**, and a web chat visitor is *anonymous* (they typed a name and an email; neither is verified). Per-channel flags would allow eight combinations, most of them nonsense ("visible to web chat but not analysts"), and each new channel would mean another column plus a retroactive decision about every existing article. "Self-service yes, web chat no" is simply `customer`.
- Migration was free and fails safe: `tenant_id` NULL = shared is exactly the pre-multi-tenancy behaviour, so nothing needed backfilling; `audience` defaults to `internal`, so running Database Verify can never *start* disclosing existing articles — authors opt in per article. Both filters are no-ops at N=1 and on installs that haven't migrated yet.
- Reads are filtered in **SQL before scoring** (`includes/knowledge/kb_ai.php`) — the security boundary, and cheaper than decoding vectors you'd discard. `kbRetrieveArticles()` defaults to the *most restrictive* rung so a careless caller gets too little, never too much.
- Embeddings encode `title + body` only, so ownership isn't baked in — changing either column needs **no regeneration**.
- `fk_knowledge_articles_tenant` is deliberately **not** `ON DELETE SET NULL` (unlike `fk_assets_tenant`): NULL means shared here, so SET NULL would promote a deleted company's private articles into everyone's.
- The service layer unified **writes**, not reads — one place to write these columns, ~20 hand-rolled SELECTs to filter. Adding a new reader? Add the filter, and a case to `tests/knowledge-visibility/`.
- `php tests/knowledge-visibility/run.php` — 88 integration checks (dev installs only).
- **The article picker** (PR #253) is TinyMCE's own file picker, not a custom dialog. `file_picker_types: 'file'` puts a browse button only on the Link dialog's URL (the image and media dialogs keep their own flow), and `file_picker_callback` opens `kbOpenArticleLinkPicker()` - a TinyMCE `windowManager` dialog with a search box and a `tree` of results, so keyboard focus stays inside TinyMCE's focus trap. It searches the same permission-filtered list as the browser, `api/knowledge/knowledge_articles.php?limit=40&search=...` (`limit` is validated to 1-50, anything else is a 400), and returns `?article=N` with `{ text }` so display text the author already typed survives. TinyMCE stores the link as written (`href="?article=21"`). **TRAP:** that relative link resolves against wherever the article is read - the analyst page (`knowledge/?article=N`, opened by the link handler in `knowledge.js`) and the portal (`self-service/help-centre.php`, which takes `?article=N` as an alias of `?id=N` for exactly this reason). A new place that renders article bodies must handle `?article=N` too, or such links lead nowhere. `tests/knowledge-link-picker-editor.php` drives the real TinyMCE dialog in Chrome (12 checks).
- Reading an article and the lists (5.15.0) - the folding tree, the breadcrumb, owner / review / audience, the table of contents, card badges and owners, and the branded PDF: **[Knowledge - reading and lists: Developer Guide](Knowledge-Reading-and-Lists-Developer-Guide)**.
- Folders and the access model have their own page: **[Knowledge — folders and security: Developer Guide](Knowledge-Folders-and-Security-Developer-Guide)**. The short version: `includes/knowledge/visibility.php` is the one choke point, `knowledgeCanRead()` is built on the same clause the list uses so the two cannot drift, and `knowledge_acl` has **no allow/deny column** — polarity lives on the object, which is what makes a contradictory list unstorable.

## Asking AI about Knowledge

Through [Talk](Talk) or an AI assistant connected through MCP:

- **"Do we have an article about the VPN?"** - `search_knowledge`, then `read_article` to walk you through it.
- **"Which of my articles need reviewing?"**, **"What knowledge is out of date?"** *(after 6.1.0)* - `reviews_due`: published articles overdue for review or due in the next 30 days, yours by default or every article you can read with its owner, and how many have no review date. It follows the Review tab, so access lists and companies apply.

The tools only read, and answer as the person asking: only what they could open on screen, in their companies. See [Talk](Talk) and [MCP server](MCP-Server); which tools Talk and Warbot may use is chosen on [System → AI tools](AI-Tools-Settings).

## On a phone

The knowledge base is one of the modules built to work properly on a phone. Search sits in a bar across the top of the article list rather than behind a menu, the tag filters move into a panel of their own, and an article's content — wide screenshots, tables, code blocks — is contained so it can be read without the page falling apart. An article's own actions sit in a bar pinned to the bottom of the screen, where a thumb is - Share, Edit and, since 5.15.0, a **...** button whose Move, History, Permissions and Archive open as a sheet from the bottom. Nothing changes on the desktop. See **[Mobile: Knowledge](Mobile-Friendly-Knowledge)**.

## Domains (3.0.0)

An article can be a **runbook** for one or more domains - how to move a domain's DNS, how it is renewed, who to call. Link them in the article's **editor** (with its documents); readers see the linked domains listed under the article, and nothing when there are none. The domain's own Connections tab lists its runbooks too. Shown only to analysts who can open Domains. See **[Domains → Connections](Domains#connections-300)**.
