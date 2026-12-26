# News - design

**Status: STAGE 1 BUILT** (26 Dec 2026, in the next release). Agreed 25 Dec 2026. How to use it: **[News](News)**; how it is built: **[News - Developer Guide](News-Developer-Guide)** and **[page 2](News-Developer-Guide-2)**; the API: **[REST API: News](REST-API-News)**. Stages 2-5 below are still to build. Follows the [portal designer](Portal-Designer-Design), which gives News its home on the portal.

> **The bar (Ed, 25 Dec 2026):** *"we need to be careful it's not a very lightweight module that feels like we are adding modules for its own sake. It should be extensive, integrated with other modules, have an API, maybe offer email digest, AI features, templates and maybe even integrated external news feeds."* Everything below is measured against that.

---

## The request

Ed's idea from 28 October 2026, put on hold then and brought back on 25 December: a News module good enough that every department - not only IT - wants to publish its news on it. *"Existing news templates are dull as dishwasher."* Beautiful, glossy articles; and, later, AI that drafts an article from a description and keeps to the organisation's style.

Brought back alongside the portal designer: *"Do you think it would be good to have a news widget for the portal - if so we will need to make an interface for making news articles and publishing them."*

## What exists today

- **The audience is already signed in.** Everyone in the organisation uses the self-service portal, often through single sign-on - and today the portal has nothing to tell them except Service Status maintenance.
- **The portal designer** (built 25 Dec): blocks placed in sections, a style for the whole portal, a design per company. News becomes blocks there.
- **Pieces to reuse:** the HTML sanitiser (`includes/html_sanitise.php`) for text, safe uploads for pictures, People groups and companies for audiences, the notification and email sending, the AI providers and the portal AI rules, and Feature Bingo.
- **Nothing like it today.** Knowledge holds answers to look up; News is what is happening now, pushed to people.

## The shape

### Stories built from blocks

A story is a list of **blocks**, never free-form HTML, so every story looks good, stays safe, and can later be filled in by AI without it writing HTML:

| Block | What it holds |
|---|---|
| Headline image | the title, a short summary, a picture or the style's gradient, a topic |
| Text | paragraphs with bold, italic, links and lists (sanitised) |
| Key facts | two to four big numbers or words, each with a line under it |
| Steps | a numbered list of what to do |
| Quote | a quote and who said it |
| Call to action | a line and one button (a link, a catalogue form, a knowledge article) |
| Event | a date, a time, a place, "add to calendar" |
| People spotlight | a name and picture from People, a line about them |
| Picture gallery | up to six pictures |

The story is drawn in the portal's own style ([portal designer, stage 3](Portal-Home-Page#style)) - the same colours, corners and fonts as the rest of the portal.

![Mock-up 2: a story](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/news-mockup-2.png)

### Publishing

- **Draft, scheduled, published, expired**: a story goes live now or at a chosen time, and comes down on a chosen date (or never).
- **Who sees it**: everyone, chosen companies, chosen People groups - worked out on the server for each person, like every other portal page. A story nobody may see is never sent to their browser.
- **Pinned**: shown first, and as the featured story.
- **Topics**: a short list you set (IT, Facilities, People, Security...), each with a colour, shown on the story and used to filter.
- **"Please confirm you've read this"**, optional per story, with a date: the person presses *I've read this*; the writer sees who has and who has not, and can remind the rest. This is the one thing SharePoint is weak at, and it has audit value - a policy change everybody has acknowledged.

### Where it appears

![Mock-up 1: the News blocks on the portal home page](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/news-mockup-1.png)

- **On the portal home page**, as designer blocks: **Featured story** (full width or two thirds) and **Latest news** (a list for any width - with pictures at full width, headlines at one third). Both take the designer's heights.
- **A News page on the portal** - every story the person may see, newest and pinned first, filtered by topic - added to the portal menu (so the designer can rename or hide it like any other item).
- **By email** (stage 2): send a story to the people who can see it.
- **Teams and Slack** (stage 2): through the existing workflow actions.

### Writing a story

![Mock-up 3: writing a story](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/news-mockup-3.png)

A **News** module in the main app (its own tile and colour): a list of stories with their state and read counts, and the editor - blocks on the left, the story in the middle, edited where it sits, and its publishing settings on the right, with **Preview**, **Save** and **Publish**.

Who may write: a **News** permission (Cap), with **Publish** separate from **Write** so a department can draft and IT approve - both through roles, like every other module.

### Templates

A template is a starting arrangement of blocks, with its publishing settings: you pick one, then change anything. Shipped, and editable in News -> Settings -> Templates (add your own):

| Template | Blocks | Settings it sets |
|---|---|---|
| Announcement | headline image, text, call to action | - |
| Planned maintenance | headline, key facts (when, how long, what is affected), steps, call to action | comes down when the work ends |
| Policy change | headline, text, key facts, call to action | **read confirmation on**, with a date |
| Welcome our new starters | headline, people spotlight (several) | - |
| Event | headline image, event, text, call to action | comes down after the event |
| Newsletter | several short items, each a heading, a line and a link | - |
| Security alert | headline, text, steps, call to action (report something suspicious) | pinned |

### Wired into the other modules

What makes News more than a list of posts - it draws on what FreeITSM already knows:

| Module | What News does with it |
|---|---|
| **Service Status** | planned maintenance **drafts a story** from its own details, with a countdown; a resolved major outage drafts a "what happened" story |
| **Changes** | an approved change that affects people drafts an announcement for **exactly those people** |
| **Major incidents** | the post-incident review becomes a plain-English summary story |
| **CMDB, Software, Assets** | **targeted audiences**: everyone who uses the VPN, everyone with a given application installed, everyone at a site - reaching people more precisely than any intranet can |
| **People** | audiences by group, department, site or manager; the people spotlight block |
| **Knowledge, request catalogue, LMS** | blocks that link straight to an article, a request form or a course |
| **Calendar** | an event block puts itself in the IT calendar |
| **Workflows** | an action "Publish a news story"; triggers when a story is published and when a confirmation is overdue |
| **Teams and Slack** | post a story to a channel, through the existing workflow actions |
| **Report Packs, Watchtower** | reach and read rates; confirmations overdue |
| **MCP and Talk** | the AI can search and read stories, and draft one |

A draft made by another module always waits for a person to publish it: nothing announces itself.

### Email: a story, and a digest

- **Send a story by email** to the people it is for, at publishing or later.
- **A digest**: daily or weekly, only the stories that person has not yet read, each with its summary. Each person chooses in the portal's preferences (off, daily, weekly); the default is a setting; every email has an unsubscribe link. The full design: [News - the email digest](News-Email-Digest-Design).

### AI

Always a draft: the AI fills or changes blocks and a person publishes. It follows the portal AI rules already in FreeITSM (which provider, what it may see).

- **Draft a story** from a description, filling the blocks of a template in the portal's style.
- **Rewrite** in a tone (plain, friendly, formal), or shorter.
- **Summarise**: the line used in the digest, the headline lists and the featured story.
- **Suggest headlines.**
- **Describe images** for screen readers.
- **Translate a story** into the portal's other languages, so each person reads it in their own - FreeITSM already speaks 22. A translated version can be checked and edited before it goes out.

### The API

- **REST API v1**: stories, topics, templates, audiences and read receipts - list, read, create, update, publish, withdraw - so other systems can publish into News.
- **An RSS feed** of the stories that are for everyone, for people who follow news in a feed reader.

### External feeds

- **Microsoft 365**: FreeITSM already connects to Microsoft through Entra and Graph. The **Message Center** (upcoming changes to Microsoft 365) and **Service health** arrive as a **review queue** for IT: pick an item, rewrite it in plain English with the AI, choose who it is for, publish. Turning vendor notices into something staff understand is work IT teams do by hand today.
- **Any RSS or Atom feed**: vendor status pages, security advisories, the organisation's own blog - into the same review queue, or (a setting per feed) straight into a "From elsewhere" list.
- **Safely**: only feeds an administrator adds; http and https only, never an internal address (no reaching inside the network through a feed address); fetched by the background scheduler with a time limit; the text cleaned by the HTML sanitiser and shown as "from X" with a link back; a failed fetch logged and shown on Watchtower, never silent.

## Settings

| Setting | Level | Default |
|---|---|---|
| Topics (name, colour) | News -> Settings | IT, Announcements |
| Who may write / publish | roles (System -> Roles) | administrators |
| How long a story stays up by default | News -> Settings | never comes down |
| Read confirmation on by default | News -> Settings | off |
| News page in the portal menu | the portal designer's Menu | shown when there is a story |

## Stages

| Stage | What |
|---|---|
| 1 | **The module**: stories from blocks, templates, topics, draft / scheduled / published / expired, audiences (companies, People groups), pinned, read confirmation; the editor; the News page on the portal; the Featured story and Latest news blocks in the designer; the REST API and RSS; every row of the New-Module-Checklist |
| 2 | **Email**: send a story, the digest (daily / weekly, per person, unsubscribe); Teams and Slack; workflow action and triggers; reminders for unread confirmations |
| 3 | **AI**: draft, rewrite, summarise, headlines, image descriptions, translation |
| 4 | **From the other modules**: drafts from Service Status, Changes and Major incidents; audiences from the CMDB, Software, Assets and People; the knowledge, catalogue, course and calendar blocks |
| 5 | **External feeds**: Microsoft 365 Message Center and Service health, RSS / Atom, the review queue |
| later | comments, reactions, an approval step before publishing |

## The New-Module-Checklist

Every row, at stage 1 unless said:

| Row | How News meets it |
|---|---|
| 1-3 | tables `news_stories`, `news_blocks`, `news_topics`, `news_audiences`, `news_reads`; `includes/services/news.php`; `Cap::NEWS_WRITE`, `NEWS_PUBLISH`, settings manifest |
| 4-10 | its own tile, colour and accent; a Dashboard (live, scheduled, drafts, unread confirmations); Settings (topics); the story editor; help; phone and dark mode; every tab clicked |
| 11 | MCP / Talk: search and read published stories (as visible as on the portal) |
| 12 | Report Pack block: stories published, reads, confirmations outstanding |
| 13-16 | Global Search, the REST API, the command palette, recently viewed and the hover preview |
| 17 | linkable from tickets, changes and projects ("announced in...") |
| 18-19 | workflow triggers (published, confirmation overdue); notifications (a story you must confirm) |
| 20 | Watchtower: confirmations overdue |
| 21 | the person page: stories they have not confirmed |
| 22-25 | demo data, Feature Bingo cards, translations, the wiki |

**How stage 1 met it (26 Dec 2026):**

| Row | State |
|---|---|
| 1-8 | done: seven tables, `NewsService`, `Cap::NEWS_*` + manifest, tile / colour / accent, Dashboard, Settings (General, Topics, Templates; full width in the house layout), the editor, Help |
| 9-10 | phone (no sideways scroll at 390 px on every page) and dark mode (theme tokens); every tab and dialog clicked |
| 11 | MCP / Talk: `search_news`, `get_news_story`, `news_attention` |
| 12 | Report Packs: News summary, reads over time, stories, confirmations outstanding |
| 13-16 | Global Search, the REST API (13 routes), the command palette, recently viewed and the hover preview |
| 17 | `entityLink('news_story')` - a story can be linked to and previewed anywhere. Linking a story **from** a ticket, change or project ("announced in...") is stage 4, with the drafts from those modules |
| 18-19 | workflow triggers published / withdrawn; notifications to the writer. "Confirmation overdue" is on Watchtower and the Dashboard rather than a workflow trigger - there is no scheduler event for a date passing yet, and stage 2's reminders are where it belongs |
| 20 | Watchtower: a News card |
| 21 | the person page: News to confirm |
| 22-25 | demo data (with credited photos), six Bingo cards, all 22 locales, the wiki |

## Not in this

- **An intranet**: no document libraries, site trees or page permissions. News competes on beautiful stories and getting them read, not on replacing SharePoint sites.
- **Free-form HTML**: blocks only - safety, consistency, and what makes AI drafting safe later.
- **Comments and reactions** in stage 1 (stage 4).

## Questions

Only what no setting can decide:

1. ~~Its own module?~~ **Yes** - Ed, 25 Dec 2026 ("News module sounds good"), on condition it is extensive and integrated (above).
2. ~~Read confirmation in stage 1?~~ **Yes** - Ed, 25 Dec 2026.
3. ~~Email in stage 1 or stage 2?~~ **Stage 2** - Ed, 25 Dec 2026. The digest is designed already: [News - the email digest](News-Email-Digest-Design).

All questions answered: the design is **AGREED**; building waits for the go-ahead.

ITIL has little to say about news; the nearest practice is **relationship management** - keeping the people a service is for informed. The read confirmation also supports **information security management** (a policy everyone has acknowledged).

## Decisions

| Date | Decision | Who | Why |
|---|---|---|---|
| 28 Oct 2026 | News on the portal, not an intranet; stories from polished blocks, not HTML; AI fills blocks | Ed's idea, my recommendation | the portal already has every employee; blocks keep it beautiful and safe |
| 25 Dec 2026 | Brought back with the portal designer: News blocks on the home page, and a News page | Ed | "it would be good to have a news widget for the portal" |
| 25 Dec 2026 | Mock-ups before building | me (October's note: the risk is the design, not the code) | Ed's eye on it early |
| 25 Dec 2026 | Its own module - and extensive: integrated with the other modules, an API, an email digest, AI features, templates, external feeds | Ed | "not a very lightweight module that feels like we are adding modules for its own sake" |
| 25 Dec 2026 | Drafts from other modules and from feeds always wait for a person to publish | me | nothing should announce itself to the whole organisation |
| 25 Dec 2026 | External feeds only from addresses an administrator adds, http(s) only, never internal addresses, cleaned, attributed | me | a feed address must not become a way into the network or a way to put script on the portal |
| 25 Dec 2026 | Five stages, each a release: the module, email, AI, the other modules, external feeds | me | every stage useful on its own; the biggest wins (the module, then email) first |
| 25 Dec 2026 | The read confirmation in stage 1; email in stage 2; the digest designed now | Ed | "Yes and yes. But for email digest do wiki design while it's fresh in our mind" |
| 26 Dec 2026 | Who a story is for: everyone, or companies and/or People groups; with both, a person must match both; no company = the Default company's | me | the two ways organisations already divide people; "both" lets a story reach one team in one company |
| 26 Dec 2026 | An analyst limited to some companies may aim only at them, must name one, never "everyone" or a group alone | me (security) | everyone or a group would reach people in companies they cannot see |
| 26 Dec 2026 | Changing a live story needs Publish, not only Write | me | otherwise Write could change what is already in front of everyone, around the publisher |
| 26 Dec 2026 | State worked out from UTC times, nothing stored for scheduled or expired | me | no job has to run for a story to go up or come down, so it cannot be late |
| 26 Dec 2026 | A tenth block, Short items, for the Newsletter template; a colour palette on the headline (portal, topic, seven palettes) | Ed asked for distinct looks per organisation | a newsletter is several short items; organisations want their own look |
| 26 Dec 2026 | A picture belongs to its story and is served only by id after a check | me (security) | a picture must never reach someone its story is not for |
| 26 Dec 2026 | REST: publishing is its own key permission (`news.publish`) | me | a key made to draft stories must never put one live |
| 26 Dec 2026 | The RSS feed off by default; its address carries a secret key with Change; only stories for everyone; never their blocks; the key never sent to writers | me (security) | a feed reader cannot sign in, so the feed is open to anyone with its address |
| 26 Dec 2026 | Settings full width in the Purchase orders house layout | Ed | "please make news->settings use full width of screen" |
| 26 Dec 2026 | Workflow runs for a story filed under no company: shared workflows run for it | me | a story can reach several companies or everyone; picking one would be wrong |
| 26 Dec 2026 | The writer is told when SOMEONE ELSE publishes or withdraws their story - never about their own | me | the Write / Publish split's missing step: the department hears its draft went out |
| 26 Dec 2026 | "Confirmation overdue" on Watchtower and the Dashboard, not a workflow trigger, in stage 1 | me | no scheduler event for a date passing yet; stage 2's reminders are its home |
| 26 Dec 2026 | Report Packs: a story is in a company's pack when it is for everyone or aimed at that company; reads counted across all its readers | me | one rule, so two blocks in one pack never disagree |
| 26 Dec 2026 | The person page's card only when a story asks them to confirm | me | an empty card on every person would be noise |
| 26 Dec 2026 | The demo pack with stock photos, credited | Ed: "I think yes... make sure we meet licensing" | Unsplash License: free to redistribute; credit appreciated, so every story credits its photographers and CREDITS.md lists them |
| 26 Dec 2026 | Demo topics merge into an install's own of the same name | me | two "Security" topics in the filter would be wrong |

## Related

- [Portal designer - design](Portal-Designer-Design) · [Portal home page](Portal-Home-Page) · [New-Module-Checklist](New-Module-Checklist)
