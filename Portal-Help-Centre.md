# Portal Help Centre

> **Where:** the self-service portal → **Help Centre**
> **Publish with:** Knowledge → tick articles → *Set who can see them*
> **Starts empty on purpose** — every article begins as *analysts only*

Your customers can read your knowledge base in the self-service portal, and matching articles are offered while they're typing a new ticket — so the answer arrives before the ticket does.

## Getting the first articles in front of people

**Nothing appears until you publish something**, and that isn't a bug. Every article starts as **Analysts only**, so that adding the visibility feature could never quietly expose anything you hadn't chosen to share. A brand-new Help Centre is therefore an empty one.

To fill it:

1. Go to **Knowledge**.
2. **Tick** the articles you want customers to read (there's a **Select all** if you're publishing everything).
3. Choose **Analysts and signed-in customers** and click **Apply**.

Your selection survives searching and tag filtering, so you can work through *everything about VPN*, then *everything about printers*, and apply once at the end.

> 💡 Read a few of them as a customer would first. Articles written for analysts often assume access to systems the customer doesn't have, or contain internal hostnames. Publishing is one click; unpublishing after someone has read it is not.

## Who can see what

Three levels, each including the ones more open than it:

| Level | Analysts | Signed-in customers | Anonymous web chat |
|---|---|---|---|
| **Analysts only** *(default)* | ✅ | — | — |
| **Analysts and signed-in customers** | ✅ | ✅ | — |
| **Anyone, including website chat** | ✅ | ✅ | ✅ |

The Help Centre reads at the **middle** level, so it shows articles marked for customers *and* those marked public.

Never shown, whatever the level:

- **Unpublished** articles
- **Deleted** articles (in the recycle bin) — note that deleting an article does **not** unpublish it, so both are checked
- On a multi-company system, **another company's** articles. Customers see their own company's articles plus anything shared with all companies

## Ticket deflection

When someone starts typing the subject of a new ticket, matching articles appear underneath the box.

It's deliberately quiet:

- Nothing appears unless there's a genuine match
- It waits until they've typed at least three characters, and pauses while they're still typing
- It **never** blocks or interrupts submitting a ticket
- Nothing about what was typed is recorded anywhere

It searches exactly the same articles the Help Centre does, so it can't surface anything the Help Centre itself wouldn't show.

> **Why it's worth publishing more than you think.** Deflection only works on articles a customer is allowed to see. An excellent VPN guide marked *analysts only* deflects nothing.

## Worked example

**Sarah** works at Northwind, which is one of several companies on your system. She goes to raise a ticket and types *"vpn keeps dropping"*.

As she types, two articles appear beneath the subject box:

- **How to connect to the VPN** — shared with all companies, marked *customers*
- **Northwind VPN split-tunnel settings** — belongs to Northwind, marked *customers*

She does **not** see:

- **VPN troubleshooting runbook** — marked *analysts only*
- **Contoso VPN configuration** — belongs to a different company
- **Old VPN guide (superseded)** — in the recycle bin

She opens the first, follows it, and closes the tab without raising a ticket. Nothing is logged about her search.

## What customers can't do

- **They can't reach an article by guessing its address.** Visibility is decided in the database query, not by hiding links, so an article they're not allowed to see returns the same "not available" as one that doesn't exist — it never confirms the article is real.
- **They can't ask for a different visibility level.** The Help Centre always reads as "signed-in customer" — that isn't something the browser can ask to change.
- **They can't see which company an article belongs to**, only whether they can read it.

## Notes

- The portal's existing **Help** page (how to use the portal) is now called **Using the portal**, so it isn't confused with the Help Centre.
- Article content is written in the normal knowledge editor. Formatting, links, images and tables all carry through; anything active is stripped before display, since an article is being shown in a customer's session.
- Articles are **deep-linkable** — `help-centre.php?id=12` opens one directly, so you can paste a link into a ticket reply.

## Under the hood

Colour key: 🖥️ page/UI · 🔌 API · ⚙️ shared logic · 🎨 assets · 🗄️ storage

| 🎨 | File | Role |
|---|---|---|
| 🖥️ | `self-service/help-centre.php` | The page — search, list, article view, deep links |
| 🔌 | `api/self-service/get_knowledge_articles.php` | List + search, scoped. Also powers **ticket deflection** |
| 🔌 | `api/self-service/get_knowledge_article.php` | One article, scoped |
| 🖥️ | `self-service/new-ticket.php` | The deflection suggestions under the subject box |
| 🔌 | `api/knowledge/knowledge_bulk_audience.php` | The bulk "who can see them" action |
| 🖥️ | `knowledge/index.php` + `assets/js/knowledge.js` | Article ticks, the bulk bar, the audience picker |
| ⚙️ | `includes/knowledge/audience.php` | The three levels and the SQL filter |
| ⚙️ | `includes/tenancy.php` | `knowledgeTenantFilterForCompany()` — company scoping |
| ⚙️ | `includes/services/knowledge.php` | `saveArticle()` — the bulk action loops over it |
| 🎨 | `assets/js/safe-html.js` | Cleans article HTML before it reaches a customer's session |
| 🗄️ | `knowledge_articles.audience` | `internal` \| `customer` \| `public`, defaulting to `internal` |

Two details worth knowing if you're reading the code: the audience is **hard-coded** in the endpoints rather than accepted from the request, and knowledge uses a *different* company rule from tickets — a blank company on an article means **shared with everyone**, the opposite of a blank company on a ticket.

## See also

- [Knowledge](Knowledge) — writing and managing articles
- [Self-Service Portal](Self-Service-Portal) — the portal itself
- [Portal privacy](Portal-Privacy) — what customers see of their own tickets
