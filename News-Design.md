# News - design

**Status: PROPOSAL** (25 Dec 2026). Mock-ups below for a first look; nothing is built. Follows the [portal designer](Portal-Designer-Design), which gives News its home on the portal.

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
| 1 | The module: stories from blocks, topics, draft / scheduled / published / expired, audiences, pinned; the editor; the News page on the portal; the Featured story and Latest news blocks in the designer; read confirmation |
| 2 | Email and Teams / Slack; reminders for unread confirmations |
| 3 | AI drafting: describe the news, the AI fills the blocks in the portal's style; the writer edits before anything is published |
| 4 | Comments, reactions, an approval step before publishing |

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

## Not in this

- **An intranet**: no document libraries, site trees or page permissions. News competes on beautiful stories and getting them read, not on replacing SharePoint sites.
- **Free-form HTML**: blocks only - safety, consistency, and what makes AI drafting safe later.
- **Comments and reactions** in stage 1 (stage 4).

## Questions

Only what no setting can decide:

1. **Is News its own module** (its own tile, permissions and Dashboard), or part of Knowledge? *Recommended: its own module - news is pushed and dated, knowledge is looked up and kept; and departments beyond IT can be given News without Knowledge.*
2. **Should stage 1 include the read confirmation**, or leave it for stage 2? *Recommended: stage 1 - it is the feature that sets it apart, and it is small.*
3. **Email in stage 1 or stage 2?** *Recommended: stage 2 - stage 1 is the portal; sending to everyone is a step worth its own care (who receives it, how often, unsubscribing).*

ITIL has little to say about news; the nearest practice is **relationship management** - keeping the people a service is for informed. The read confirmation also supports **information security management** (a policy everyone has acknowledged).

## Decisions

| Date | Decision | Who | Why |
|---|---|---|---|
| 28 Oct 2026 | News on the portal, not an intranet; stories from polished blocks, not HTML; AI fills blocks | Ed's idea, my recommendation | the portal already has every employee; blocks keep it beautiful and safe |
| 25 Dec 2026 | Brought back with the portal designer: News blocks on the home page, and a News page | Ed | "it would be good to have a news widget for the portal" |
| 25 Dec 2026 | Mock-ups before building | me (October's note: the risk is the design, not the code) | Ed's eye on it early |

## Related

- [Portal designer - design](Portal-Designer-Design) · [Portal home page](Portal-Home-Page) · [New-Module-Checklist](New-Module-Checklist)
