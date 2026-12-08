# 🔎 Global Search

*After 6.1.0 · built by [@cloudcogsio](https://github.com/cloudcogsio) ([#536](https://github.com/edmozley/freeitsm/issues/536), [discussion #459](https://github.com/edmozley/freeitsm/discussions/459)) · Developer guide: [Global Search - Developer Guide](Global-Search-Developer-Guide) · Design: [Global Search - design](Global-Search-Design) · In the app: the **Help** button on the search page.*

📘 **[Global Search - how to use it (PDF guide, with screenshots)](guides/Global-Search-Guide.pdf)**

One search across **tickets, tasks, changes, problems, contracts, projects, knowledge and documents**, in every company you can access. Type a few words - *vpn token*, *printer on floor 3* - and see everything that mentions them, grouped by module, with only what you are allowed to open.

## Switching it on - System → Search

It is **off until an administrator switches it on**, so nothing changes on an upgrade.

1. Go to **System → Search**.
2. Tick **Switch on Global Search for every analyst** and click **Save**.
3. Optional: tick **Show a search box on the home page** - a search bar above the modules. It can only be ticked while Global Search is on.

If the page says the index needs a rebuild first, click **Rebuild index** at the top and wait for it to finish. Analysts with none of the modules Global Search covers simply do not see it.

## Searching

There are three ways in:

- **Ctrl-K** (on any page): type as usual. While Global Search is on, the last row reads **See all results for "…"** - press it to open the full results.
- **The home page box**, when ticked in System → Search.
- **The results page** itself, `search/` - its box stays at the top for the next search.

### The results page

The page comes in **two layouts**. The two buttons to the right of the search box switch between them, and your choice is remembered **for you only** (a personal preference - nobody else's page changes). *(6.3.0)*

**List** - the first button, and the default:

![The results page in the List layout](images/global-search-list.png)

- A **tab** for each module with its count (*All 6 · Tickets 3 · Tasks 2 · Knowledge 1*); a tab shows just that module.
- On the right, a **date** dropdown - *Any date*, *Last 30 days*, *Last 12 months*, *Custom range…* (opens the date picker) - and, on a multi-company install, **All companies** or one company.
- Results are **grouped by module**, the strongest first, the best three of each shown. **See all** on a group gives a ranked list of 20 with **More** for the next. When many modules match, the two strongest are shown and one button - *Show 13 more results in Changes, Documents and Tasks* - shows the rest.

**Filters and preview** - the second button:

![The results page in the Filters and preview layout](images/global-search-split.png)

- On the left, **ticks** for each module (with its count), the same date choices, and the company.
- In the middle, the results, one line of text each.
- On the right, the result you picked: its kind, title, status, the text found, its details (who it is with, priority, and so on), **Open**, and **Copy** (a link to it). **↑** / **↓** move through the results and **Enter** opens one.
- It needs a wide window (about 1100 pixels). On a narrower window, and on a phone, the page shows the List layout instead - your choice is kept for when the window is wide again.

In both:

- Each result has an **icon for its kind** in its module's colour, its reference, title and the words found highlighted; under it its kind, **status** (in the status's own colour), a ticket's **department**, the company and when it was created. Click the title to open the record.
- **Sort**, above the results: **Best match** or **Newest first** (by the day each record was created). The search finds the same records either way; only the order changes.
- **Refine with** `in:` `after:` `before:` `company:` under the box: click one to type it into the box and open its picker.
- The tabs, ticks and dropdowns only write words into the box (`in:tasks`, `after:2026-11-08`, …), so what you picked can be read, changed and bookmarked.
- The small **ⓘ** beside a result (List layout) opens a **preview** - status, owner, dates and so on - without leaving the page, with an **Open** link. See [Record previews](Record-Previews).

### Search words

| Type | Finds |
|---|---|
| `vpn token` | records containing both words |
| `"exact phrase"` | those words together |
| `printer -toner` | *printer*, but not if *toner* is there too |
| `in:tickets vpn` | only tickets (`in:tasks`, `in:changes`, `in:problems`, `in:contracts`, `in:projects`, `in:knowledge`, `in:documents`; use more than one to combine) |
| `after:2026-11-01` / `before:2026-12-01` | created on or after / before a date |
| `company:Acme` or `company:"Acme Ltd"` | one company (multi-company installs) |

The tabs, ticks and dropdowns write these words for you. Very short words are ignored, and the page says so.

## What you can see

Exactly what you could open yourself, judged on each record **at the moment you search**:

- only modules you have access to, only companies you can access, and the **department** rule for tickets;
- members-only projects only if you are a member; Knowledge articles only if their access list includes you;
- a document only if you could open one of the records it is attached to.

Moving a record to another company takes it out of the results straight away.

## For other systems and AI

While Global Search is on:

- **REST API**: `GET /api/v1/search?q=…` - see [REST API: Search](REST-API-Search). It needs no permission of its own: each kind of record is included only if the API key can read it.
- **MCP and Talk**: the tool `global_search` - see [MCP server](MCP-Server). It answers with references, titles, companies and links, never the record's text. Under the default *Confidential tickets and AI: block* setting (Tickets → Settings → General), **confidential tickets are left out of an AI's search entirely**. It **starts off for Talk and Warbot** - searching everything is a visual job, done on the results page - until an administrator ticks it on **System → AI tools**. MCP keys can use it as normal.

## Settings

| Setting | Where | Default |
|---|---|---|
| Switch on Global Search for every analyst | System → Search | Off |
| Show a search box on the home page | System → Search | Off (only while Global Search is on) |
| Whether Talk may use `global_search` | System → AI tools | Off (it is marked *sensitive*) |

## See also

- [Searching inside tickets](Searching-Inside-Tickets) and [Full-text search](Full-Text-Search) - the search index this builds on
- [Record previews](Record-Previews)
- [Global Search - Developer Guide](Global-Search-Developer-Guide)
