# Portal designer - design ([#604](https://github.com/edmozley/freeitsm/issues/604))

**Status: AGREED** (25 Dec 2026 - the three questions answered the same day; see Decisions). Stages 0 (the Cards layout, [PR #619](PR-619-Portal-Cards-Home-Page-Review)) and 1 (the page model - [developer guide](Portal-Designer-Developer-Guide)) are built; stage 2, the designer screen, and stage 3 - the style and the menu - are built too; stage 4's widgets are next, and a News module is being designed.

---

## The request

[#604](https://github.com/edmozley/freeitsm/issues/604) (@azmix2000) proposed a refreshed portal home page: the two things people come to do - **Request a service** and **Get IT help** - as large buttons at the top, the counts and lists below, the service status and help beside them. @acelr22 added that the count cards should filter what they count when clicked. The design was agreed as an opt-in layout, and @azmix2000 built it ([PR #619](https://github.com/edmozley/freeitsm/pull/619), merged 25 Dec 2026 as **Cards**).

Looking at it, the real question was never "this layout or that one". **How a home page should look is a matter of taste, and no single layout will please every organisation.** One wants the catalogue front and centre, another wants the knowledge base first, a third wants service status at the top because their users only ever come to check it. So the answer is a designer: an administrator arranges the portal's home page from building blocks and chooses its style, and the layouts that ship - Classic and Cards - become templates you can start from.

The Cards look, its two action buttons, the ticket overview ring and the two-column arrangement are all kept: they become the **Cards template** and its first widgets.

## What exists today

- **System -> Self-service portal -> Appearance**: the portal logo and where it sits, the header colour, the table header colour, a background pattern, and (from #619) the home page layout - Classic or Cards - with the Cards button labels and which one is highlighted. Install-wide.
- **The home page** (`self-service/index.php`): eight blocks - the action buttons, an approvals banner (only when something waits for you), outstanding training (only when there is some), the count cards, Your requests, Recent tickets, System status, Popular articles. Since #619 each is a PHP function that a layout calls, which is the start of a widget.
- **Rules each block already follows**: a block for a module that is switched off for the portal is not drawn (`portalModuleOn()`), and everything a person sees is theirs (their tickets, their requests, their approvals).
- **Elsewhere in FreeITSM**: Report Packs lay blocks out on slides in a designer, and the ticket dashboard has its own widget editor. The portal designer borrows the ideas, not the code - a slide and a web page are different things.

## The shape

### A page is rows; a row has a column layout

The home page is a list of **sections** (rows), top to bottom. Each section picks one **column layout** from a fixed set, as SharePoint does:

| Layout | Columns |
|---|---|
| One column | full width |
| Two halves | 1/2 + 1/2 |
| Two thirds and one third | 2/3 + 1/3 |
| One third and two thirds | 1/3 + 2/3 |
| Three thirds | 1/3 + 1/3 + 1/3 |

Widgets are **dragged into a column**, and stack top to bottom inside it. There is no free placement: fixed layouts are what keep a page tidy on any screen, easy to rearrange, and possible to fold onto a phone.

**On a phone every section becomes one column**, its columns stacked in order.

### Widgets know their width

Every widget declares the widths it supports - **full, two thirds, one third** - and draws itself differently at each. The designer only offers the columns a widget fits: Recent tickets works full width or at two thirds, but a five-column table at one third is not offered.

The first widgets are today's blocks:

| Widget | Widths | Shown when |
|---|---|---|
| Welcome (the greeting) | full, 2/3 | always |
| Action buttons (Request a service, Get IT help; your own labels, which one is highlighted) | full, 1/3 | Request a service only with Forms on |
| Approvals waiting | full, 2/3 | something waits for this person |
| Outstanding training | full, 2/3 | there is some (LMS on) |
| Ticket counts (one card per open status; click to filter - @acelr22's idea) | full, 2/3 | always |
| Ticket overview (the resolved ring) | 1/3, 2/3 | always |
| Recent tickets | full, 2/3 | always |
| Your requests | full, 2/3 | Forms on, and there are some |
| System status | full, 1/3, 2/3 | Service Status on |
| Popular articles | full, 1/3, 2/3 | Knowledge on |

Later widgets (not stage 1): a text or announcement block, quick links (which [#599](https://github.com/edmozley/freeitsm/discussions/599) - shared links - would feed), My equipment, the catalogue's most-used items, open changes that affect me.

**A widget that has nothing to show, or belongs to a module the person cannot use, is simply not drawn** - the same rules each block follows today. The designer still shows it, marked *hidden for people who cannot use X*, so an administrator understands why it does not appear.

### Style: for the whole portal, not just the home page

The style choices apply to **every portal page** - Tickets, Knowledge, forms, My account - so the home page can never look like a different product from the page you click into next:

| Setting | Choices | Default |
|---|---|---|
| Page width | Full width, or a maximum width (for example 1200, 1500 pixels), centred | **Full width** (the UI style guide's rule) - Ed, 25 Dec |
| Corners | Sharp, Soft, Rounded | Soft (today's) |
| Shadows | None, Soft, Raised | Soft (today's) |
| Spacing | Compact, Comfortable | Comfortable (today's) |
| Colours | the header colour, the accent and the table header colour (as today), plus a **colour scheme** picked from a small set that each work in light and dark | today's |
| Background | the existing patterns | none |

Each style is a set of theme tokens (`--radius-*`, `--shadow-*`, `--space-*`, the `--ss-*` colours) switched by a class on the portal's `<body>`, so every existing page follows without being rewritten, and dark mode keeps working. No colour is typed in a widget.

### Templates

- **Classic** - today's page, exactly (the default; an install that never opens the designer sees no change).
- **Cards** - @azmix2000's layout from #619.

Choosing a template fills the page, which can then be changed. A **Reset to template** puts it back.

### Your own words

Different organisations use different words - one says *tickets*, another *requests*, *cases* or *calls*; one has a *Help Centre*, another a *Knowledge base*. So the designer lets you **rename what people see**:

- **The menu across the top** (Dashboard, My tickets, Knowledge, Help...) - rename an item, or hide it. A module switched off for the portal still hides its item whatever you call it.
- **Each widget's heading** (Recent tickets, Your requests, System status...), and its button words where it has them (Show more, Request a service, Get IT help).

Every name is **empty by default, which means the translated default** in each person's own language - the rule #619 already uses for the two button labels. Type a name and everyone sees your words. Names are plain text, at most 60 characters, shown escaped.

Renaming changes what the **portal** shows. It does not rename the module on the analyst side, in emails or in the REST API.

### A design per company

On a multi-company install each company can have **its own design** - its own page, its own style and its own names - because two companies served from one install are often two different brands.

- There is always one **default design**, used by everyone whose company has none of its own, and by people whose company is not known.
- A company's design starts as a copy of the default (or of a template), and can be **removed** to fall back to the default again.
- Which design a person sees comes from **their** company (`users.tenant_id`), worked out on the server for every page. A person never chooses it, and never sees another company's.
- An install with one company sees none of this: there is only the default design.

### Where

**System -> Self-service portal -> Home page** (a new tab beside Appearance), with a live preview beside the page being designed, as Appearance already has. On a multi-company install a company picker at the top chooses which design you are editing - the default, or a company's. Who can use it is the same as who can change the portal's appearance today.

## Settings

| Setting | Level | Default | Why it is a setting |
|---|---|---|---|
| The home page (sections, layouts, widgets, each widget's own options) | System -> Self-service portal -> Home page | the Classic template | a matter of taste |
| Page width, corners, shadows, spacing, colour scheme | per design (Appearance for the default) | today's look | a matter of taste |
| Names of the menu items, widget headings and buttons; hiding a menu item | per design | empty = the translated default | organisations use different terminology |
| A company's own design | per company | none - the default design applies | two companies on one install are often two brands |
| Each widget's options (for example how many recent tickets, a label) | per widget | today's numbers | differs by organisation |

## Stages

| Stage | What | |
|---|---|---|
| 0 | The Cards layout (#619) | **Done** - merged 25 Dec 2026 |
| 1 | The page model (designs, sections, layouts, widgets) stored as rows, a design per company with the default for everyone else; the home page drawn from it; Classic and Cards as templates; today's blocks as widgets with their widths | **Done** - 25 Dec 2026 ([developer guide](Portal-Designer-Developer-Guide)) |
| 2 | The designer: drag widgets in and between columns, add / move / remove sections, live preview, reset to template; the company picker; widget headings and button names | **Done** - 25 Dec 2026 ([Portal home page](Portal-Home-Page)) |
| 3 | Style for the whole portal: page width, corners, shadows, spacing, colour scheme; renaming and hiding the menu items | **Done** - 25 Dec 2026 ([Style](Portal-Home-Page#style), [Menu](Portal-Home-Page#menu)) |
| 4 | More widgets (text, quick links, my equipment, most-used catalogue items); count cards that filter when clicked | |

## Widget ideas (Ed, 25 Dec 2026) - the stage 4 list

Twenty ideas, sorted by what FreeITSM already has. Suggested order: 10, 3, 11, then 14 and 15.

| # | Idea | Verdict | Why |
|---|---|---|---|
| 1 | IT service health | Strong | Service Status - already a widget; add a compact traffic-light version for a one-third column |
| 2 | Upcoming maintenance | Strong | Service Status planned maintenance as its own widget, with a countdown |
| 3 | My outstanding actions | Strong | tickets waiting on the person, approvals, Starters & leavers steps - one list |
| 6 | My equipment | Strong | the My equipment page exists; a widget, with "report a problem" raising a ticket about the asset |
| 8 | IT calendar | Strong | the Calendar module and portal training sessions, filtered to the person |
| 10 | Quick request buttons | Strong | catalogue forms chosen as buttons - probably the single most useful widget |
| 11 | Where's my ticket? | Strong | a visual tracker of open tickets: stage, who has it, the last update |
| 17 | New starter progress | Strong | Starters & leavers already shows managers their cases on the portal |
| 18 | IT at a glance | Strong | simple sums from their own tickets; the ticket overview is half of it |
| 19 | IT news | Strong | the News module, being designed |
| 4 | Ask IT | Good | Knowledge search; an AI answer with sources could reuse Web Chat's AI, which already follows the portal AI rules |
| 5 | My applications | Good | Access knows what each person has; each service needs a "sign in at" address |
| 13 | Satisfaction pulse | Good | FreeITSM already has satisfaction surveys after tickets (CSAT, `includes/csat.php`, with reports) - a weekly pulse question can sit beside them *(corrected 25 Dec: I first said there was no survey store)* |
| 14 | Report something suspicious | Good | one prominent button raising a security ticket; forwarding the email works through an existing mailbox |
| 15 | Tip of the day | Good | knowledge articles tagged as tips, one a day |
| 7 | Software updates | Parked | needs device management data (Intune and the like) FreeITSM does not have |
| 9 | Security score | Parked | MFA and device compliance need the same data; training completion is the only part available |
| 12 | Connection tester | Drop | a browser can only measure the link to the FreeITSM server, not the internet - it would mislead |
| 16 | Office availability | Out of scope | room and desk booking is a module of its own |
| 20 | IT achievements | Leave | a leaderboard of who reported phishing or read articles can feel like surveillance |
| 21 | Web chat (Ed, 25 Dec) | Strong | Web Chat exists; a tall chat block on the home page - the reason for block heights |

## Not in this

- **Free placement** (dragging to any x and y). Fixed layouts only - see above.
- **Other portal pages arranged by the designer.** Only the home page is designed; the other pages take the style.
- **Custom HTML or CSS typed by an administrator.** No typed config; and typed HTML on the portal would be the easiest way to put script in front of every user.

## Questions

All answered on 25 Dec 2026 (see Decisions):

1. ~~Should the designer let an administrator rename or hide the menu items?~~ **Yes** - and widget headings and buttons too: different organisations use different terminology.
2. ~~A design per company in the first version?~~ **Yes.**
3. ~~Should Classic stay available for ever as a template?~~ **Yes.**

ITIL has nothing to say about how a portal home page is arranged; the closest practice is **service request management**, which asks that the common requests be easy to find - which both templates already do by putting the two actions first.

## Decisions

| Date | Decision | Who | Why |
|---|---|---|---|
| 24 Dec 2026 | Cards as an opt-in setting, Classic the default | Ed (on #604) | an install that never chooses must see no change |
| 25 Dec 2026 | Merge #619 now; the designer grows out of it, Cards becoming its first template | Ed | credits the contributor's work and ships it; nothing is thrown away |
| 25 Dec 2026 | A designer rather than more fixed layouts - "something which is purely a matter of taste, and you will never please everyone" | Ed | configurable where opinions differ |
| 25 Dec 2026 | Fixed column layouts per section, not free placement | Ed agreed my proposal | tidy on any screen, foldable onto a phone, simple to build |
| 25 Dec 2026 | Widgets declare the widths they support and draw differently at each | Ed | a table at one third is unreadable |
| 25 Dec 2026 | Style settings apply to the whole portal, not just the home page | Ed agreed my proposal | the home page must not look like a different product from the next page |
| 25 Dec 2026 | A maximum page width is a style setting, full width the default | Ed | some prefer margins; the style guide's full width stays the default |
| 25 Dec 2026 | The Cards page uses the full width (the 1500px cap removed in the merge) | me, following the UI style guide | pages use the whole width of the screen |
| 25 Dec 2026 | The designer can rename the menu items, widget headings and buttons, and hide menu items; an empty name means the translated default | Ed (question 1 - my recommendation was no) | "different organisations will use different terminology" |
| 25 Dec 2026 | A design per company in the first version, with one default design for everyone else | Ed (question 2 - my recommendation was later) | two companies on one install are often two brands |
| 25 Dec 2026 | Classic stays a template for ever | Ed (question 3) | it is what every existing install shows; Reset to Classic must always bring it back |
| 25 Dec 2026 | Which design a person sees comes from their company (`users.tenant_id`), on the server, never chosen by them | me, following the house rule that departments and companies are access | a person must never see another company's design |
| 25 Dec 2026 | A renamed item changes the portal only - not the analyst side, emails or the REST API | me | the portal is what the organisation's own people meet; everything else keeps one vocabulary |
| 25 Dec 2026 | The designer is its own System page, System -> Portal home page, beside Self-service portal (not a tab on it), linked from Appearance | me | that page is one long form of settings; a drag-and-drop canvas needs the whole width |
| 25 Dec 2026 | Two views: Arrange (the structure) and Preview (the page in the chosen look), both drag-and-drop and always in step | Ed | "this interface you have made and then also something with drag and drop with live preview" |
| 25 Dec 2026 | The preview shows sample content, never real records | me | the designer is an analyst, not a portal user; a preview must not show someone's real tickets |
| 25 Dec 2026 | The style (stage 3) gets a wide set of options - colour schemes, header, background, cards, corners, shadows, spacing, fonts, buttons, page width - all live in the preview | Ed ("get super creative") | a matter of taste, so as much choice as can stay readable in light and dark |
| 25 Dec 2026 | No downloaded web fonts - the font choices are families already on people's computers | me | a font fetched from another site would make every portal visitor's browser contact it |
| 25 Dec 2026 | Styling options for buttons, the background and a sticky footer as well - plus tables, badges, header height and menu buttons | Ed ("styling options for other things like buttons, background, sticky footer etc") | the same reason: a matter of taste |
| 25 Dec 2026 | Every style option starts at "as the look draws it", and a design with no choices loads no style sheet | me | nothing changes for an install until someone chooses |
| 25 Dec 2026 | The colour schemes are checked for readability in light and dark; your own colour gets dark or white text by its luminance | me | a style option must never make the portal unreadable |
| 25 Dec 2026 | No footer on the full-height app pages (a ticket's conversation, a course) | me | they size themselves to the window and have no room below |
| 25 Dec 2026 | The menu: your own names (empty = the translated default) and hidden items, per design; hiding is not a permission and the home page cannot be hidden | Ed (question 1) and me | different organisations use different words; a hidden tab must never become a way round a permission |
| 25 Dec 2026 | The 20 widget ideas sorted Strong / Good / Parked / Drop (table above) | me, for Ed | build what the data already supports first |
| 25 Dec 2026 | Block heights: Automatic (default), Small, Medium, Tall, Extra tall, set in a block's options or by dragging its edge in the preview; content scrolls inside | Ed ("some things are more useful if they are taller eg web chat") | fixed sizes, not typed pixels: no typed config, and a page of consistent heights lines up |

## Related

- [PR #619 - review](PR-619-Portal-Cards-Home-Page-Review)
- [Branding the portal](Branding-the-Self-Service-Portal) · [Developer guide](Branding-the-Self-Service-Portal-Developer-Guide)
- [UI style guide](UI-Style-Guide) · [Theming and dark mode](Theming-and-Dark-Mode)
