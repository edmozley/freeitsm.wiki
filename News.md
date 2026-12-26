# 📰 News

> **Where:** the waffle menu → **News** (analysts) · **News** in the self-service portal's menu (everyone else)
> **Who:** anyone with the module reads stories; **Write news stories** drafts them; **Publish news** puts them live (System → Roles)

News is how you tell the people you look after what is happening - a security change, an office move, planned maintenance, new starters, a policy everyone must read. Stories are published to the **self-service portal**, where people already go for help, and each one looks like a proper article rather than an email.

A story is built from **blocks**, never free HTML, so every story looks good, stays safe, and reads well on a phone.

![The portal's News page](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/news-portal-list.png)

## Writing a story

**News → Stories → New**, then pick a **template** or start blank. Seven templates ship:

| Template | What it starts with |
|---|---|
| Announcement | a headline picture, some text and a button |
| Planned maintenance | when and how long, what is affected, what to do - and it comes down the day after the work |
| Policy change | what changes and when - and everyone is asked to confirm they have read it |
| Welcome our new starters | a headline and the people joining, a line about each |
| Event | when and where, and a button - it comes down after the event |
| Newsletter | several short items, each a heading, a line and a link |
| Security alert | what is happening, what to do, how to report something - pinned to the top |

You write the story **where it sits**: the headline, the text and every block are edited in place, exactly as people will see them.

![The story editor](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/news-editor.png)

**The blocks** (press one on the left to add it to the end; its arrows move it up or down):

| Block | What it is |
|---|---|
| Headline image | the story's banner: a picture, or a colour - the portal's own, the topic's, or one of seven palettes (Ocean, Sunset, Forest, Berry, Violet, Slate, Gold) |
| Text | paragraphs, with bold, italic, sub-headings, links and lists |
| Key facts | two to four big numbers with a label under each |
| Steps | a numbered list of what to do |
| Quote | a quote and who said it |
| Call to action | a line and a button - a link, or one of your catalogue items or Knowledge articles |
| Event | the date, time and place, with **Add to calendar** for the reader |
| People spotlight | named people with a line about each (new starters, award winners) |
| Picture gallery | up to six pictures |
| Short items | newsletter entries, each a heading, a line and a link |

**Pictures** are uploaded into the story (PNG, JPEG, GIF or WebP, up to 5 MB). A picture belongs to its story, and a reader only ever sees it if they may see the story.

## Publishing

The panel on the right says how the story goes out:

- **Topic** - files it under one of your topics (each has a colour; people filter the News page by them).
- **Who sees it** - **Everyone**, or chosen **companies** and/or **People groups**. With both, a person must be in both. A story's **Reaches N people now** says how many that is.
- **Goes live** - as soon as it is published, or at a date and time (it is then **scheduled**).
- **Comes down** - never, at a date, or the default from Settings. A Planned maintenance or Event story comes down the day after its event unless you choose.
- **Pin to the top** - shown first, and as the portal's featured story.
- **Ask people to confirm they've read it** - each reader presses **I've read this**, by a confirm-by date. **Who has read it** lists who has read and confirmed it, and who still has not.

**Preview** shows the story as the portal will. **Publish** puts it live (or schedules it); **Withdraw** takes it down at once - it keeps its reads and can be published again. **Delete** is for drafts and withdrawn stories only, so a live story never vanishes by accident.

### Writers and publishers

**Write news stories** and **Publish news** are separate permissions. A department can be given Write - HR drafts its own news - and IT or Communications publishes it. Changing a story that is already live needs Publish. The writer is told (the bell, and email if they chose it) when someone else publishes or withdraws their story.

An analyst who looks after only some companies may aim a story only at those companies, and must choose at least one: "everyone" would reach people in companies they cannot see.

## The Dashboard

**News → Dashboard**: what is live, scheduled and in draft, how many confirmations are outstanding and overdue, the reads in the last seven days, and the stories waiting for "I've read this" with how far each has got.

![The News Dashboard](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/news-dashboard.png)

## On the portal

- **News** in the portal's menu shows the stories each person may see - pinned first, then newest - filtered by topic. The menu item appears only when there is a story for them.
- A story asking for confirmation shows **Needs your confirmation** until they press **I've read this**.
- **System → Portal designer** has two News blocks for the home page: **Featured story** (the pinned story, or the newest) and **Latest news** (the newest few). Each organisation's portal style changes how they look.

## Settings

**News → Settings**:

| Tab | What | Default |
|---|---|---|
| General | how long a story stays up when it does not choose (never, or 7 to 365 days); whether "Ask people to confirm" starts ticked; how long people have to confirm; the **RSS feed** | never; off; 14 days; off |
| Topics | the topics and their colours, in order | IT, Announcements |
| Templates | the templates: their name, description, what they set (pinned, asks for confirmation, comes down after the event) and whether they are offered. **Save as template** in the editor adds one from a story | the seven above |

**The RSS feed** lists the live stories that are for everyone - the title, the summary and a link to the portal, which asks the reader to sign in. Stories for chosen companies or groups are never in it. A feed reader cannot sign in, so the feed's address carries a secret key: share it only with the people it is for, and press **Change** if it gets out - the old address stops at once.

## Everywhere else

- **Global Search** and the **command palette** (Ctrl+K) find stories; hovering a story link shows a preview; it joins your **recently viewed**.
- **Talk** and the AI tools can find stories, read one out, and say what needs attention (who still has to confirm, what goes out this week).
- **Reporting → Report Packs** has four News blocks: a summary, reads over time, the stories that went live, and confirmations outstanding.
- **Watchtower** has a News card: confirmations overdue and outstanding, what is live, scheduled and in draft.
- **Workflows** can start when a story is published or withdrawn.
- A **person's page** shows the stories asking them to confirm, and whether they have.
- The **REST API** reads and writes stories: [REST API: News](REST-API-News).
- **System → Demo data** has a News pack: eight stories with photos and reads.

## Related

- [News - Developer Guide](News-Developer-Guide) · [News - design and decisions](News-Design) · [News - the email digest (stage 2)](News-Email-Digest-Design)
- [Portal home page (the designer)](Portal-Home-Page) · [Self-Service Portal](Self-Service-Portal)
