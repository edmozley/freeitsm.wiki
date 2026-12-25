# Self-Service Portal

**Folder**: `self-service/` · **API**: `api/self-service/` (21 endpoints)

The portal your customers see. They raise tickets, follow and **reply** to them, download what you've sent, read your **Knowledge** base, and **order from a request catalogue** — without emailing anyone or phoning the desk.

The portal deliberately looks and behaves like the rest of FreeITSM: the same nav buttons (`inbox.css` primitives), the same theme tokens, the same toast. Someone moving between the portal and the analyst side should not feel they've changed product.

**Four places to go** — `Dashboard`, `My Tickets`, `Knowledge`, `Help`. Raising a ticket and requesting something are **not** in the nav: they're things you *do*, so they're buttons on the dashboard.

Requesters are a **separate identity space** from analysts: they live in `users`, sign in against `$_SESSION['ss_user_id']`, and the two sessions coexist in one browser without colliding.

**The portal can be the front door.** By default opening FreeITSM goes to the analyst login, but **System → Branding → Landing page** can point it here instead — with a per-analyst override so analysts do not pay an extra click. See [Landing page](Landing-Page).

The dashboard's status panel can also show the **incidents** behind an outage under *What is happening*, each with the services it affects and a collapsed timeline of updates. Only updates staff have marked **external** are ever shown, and it is off until an administrator turns it on — see [Service Status](Service-Status).

## Pages in this section

| Page | What it covers |
|---|---|
| [Portal Help Centre](Portal-Help-Centre) | Publishing knowledge articles to customers, the three visibility levels, ticket deflection, popular articles |
| [Portal Request Catalogue](Portal-Request-Catalogue) | Offering forms as orderable requests, and what happens to a submission |
| [Portal privacy](Portal-Privacy) | What customers see of their own ticket — forwards, CCs and third-party replies |
| [Self-Service Developer Guide](Self-Service-Developer-Guide) | 📁 Every file, what it does, and the rules to follow when extending the portal |

---

## 📁 The files, at a glance

Colour key: 🖥️ page · 🔌 API · 🧩 shared chrome · ⚙️ shared logic · 🎨 assets · 🌍 i18n

### 🖥️ Pages (`self-service/`)

| 🎨 | File | Purpose |
|---|---|---|
| 🖥️ | `index.php` | Dashboard — action buttons, status cards, recent tickets, system status, **popular articles** |
| 🖥️ | `tickets.php` | **My Tickets** — the two-pane view: list left, conversation right, reply docked at the bottom |
| 🖥️ | `new-ticket.php` | The **compose screen** — full-height rich-text editor with a settings panel down the right |
| 🖥️ | `ticket.php` | ⚠️ **Redirect only.** Superseded by `tickets.php`; kept because `?id=` links are already out in the wild |
| 🖥️ | `catalogue.php` | **Request Something** — the request catalogue (reached from the dashboard, not the nav) |
| 🖥️ | `help-centre.php` | **Knowledge** — searchable articles; also the single article reader (`?id=`) |
| 🖥️ | `help.php` | **Help** — the guide to the portal itself (not the knowledge base) |
| 🖥️ | `login.php` | Sign in — email-first SSO router, provider buttons, local break-glass, MFA challenge |
| 🖥️ | `register.php` | Sign up — email-confirmed; can be switched off entirely |
| 🖥️ | `verify-email.php` | The confirmation-link landing page that actually sets the password |
| 🖥️ | `logout.php` | Ends the portal session (and the IdP session, for SSO) |

### 🧩 Shared chrome (`self-service/includes/`)

| 🎨 | File | Purpose |
|---|---|---|
| 🧩 | `header.php` | `<head>`, theme, brand bar and **the nav — one array**. Adding a page is one entry here |
| 🧩 | `footer.php` | Closes the layout, ships i18n to JS, emits `window.PAGE` and the page's own script |
| 🧩 | `auth.php` | The guard — every signed-in page includes it |
| 🧩 | `user-menu.php` | Avatar, dropdown, My Account / MFA / password modals |

> ⚠️ **`$pageScripts` is a nowdoc.** PHP tags inside it are *not* executed and reach the browser verbatim, killing the whole script block. Page-specific values go through **`$pageData` → `window.PAGE`**. See the [developer guide](Self-Service-Developer-Guide#the-nowdoc-trap).

### 🔌 API (`api/self-service/`)

| Area | Files |
|---|---|
| **Auth** | `login.php`, `verify_login_otp.php`, `register.php` |
| **Tickets** | `create_ticket.php`, `get_tickets.php`, `get_ticket_detail.php`, `reply_ticket.php`, `get_attachment.php` |
| **Dashboard** | `get_dashboard.php`, `get_mailboxes.php` |
| **Recordings** | `upload_recording.php` (pending upload), `get_recording.php` (range-aware streaming) |
| **Knowledge** | `get_knowledge_articles.php` (list, search, `sort=popular`), `get_knowledge_article.php` (one article) |
| **Catalogue** | `get_catalogue.php`, `get_catalogue_form.php`, `submit_catalogue_form.php` |
| **Account** | `get_profile.php`, `update_profile.php`, `change_password.php`, `save_theme.php` |

### ⚙️ Shared logic outside the portal folder

| 🎨 | File | Why the portal needs it |
|---|---|---|
| ⚙️ | `includes/portal_visibility.php` | Whether a message on the ticket was *for* the requester — see [Portal privacy](Portal-Privacy) |
| ⚙️ | `includes/ticket_reply.php` | Reopening a finished ticket when the customer comes back (shared with email/WhatsApp/web chat) |
| ⚙️ | `includes/knowledge/portal_reader.php` | 🔑 **The one definition of what a requester may read** — `portalKnowledgeScope()`, `portalUserTenantId()`, `portalArticlePreview()`. Every portal surface that lists or opens an article goes through it |
| ⚙️ | `includes/knowledge/audience.php` | The internal / customer / public ladder that scope reads at |
| ⚙️ | `includes/tenancy.php` | `resolveTenantForNewUser()`, `knowledgeTenantFilterForCompany()` |
| ⚙️ | `includes/self_service_mailboxes.php` | 🔑 `selfServiceMailboxes()` — **the one definition of which mailboxes a requester may raise a ticket through**. The compose picker lists it and `create_ticket.php` re-checks the posted id against it ([#172](https://github.com/edmozley/freeitsm/issues/172)) |
| ⚙️ | `includes/html_sanitise.php` | Server-side allow-list for what a customer *writes* (the compose editor's HTML) |
| ⚙️ | `includes/ticket_recordings.php` | 🔑 `claimPendingRecordings()` — moving a pending screen recording onto a ticket, **and the ownership guard**. Shared by create + reply |
| 🎨 | `assets/js/screen-recorder.js` | The screen recorder itself, shared by the compose screen and the reply composer |
| 🧩 | `self-service/includes/record-modal.php` | The recording dialog's markup (the script binds to its ids) |
| ⚙️ | `includes/theme.php` | `Theme::active()` — reads `users.theme_preference` for portal users |
| ⚙️ | `includes/services/forms.php` | `FormsService::submitForm()` — the catalogue submits through it |
| 🎨 | `assets/css/self-service.css` | All shared portal styling, fully theme-tokenised |
| 🎨 | `assets/js/safe-html.js` | Cleans untrusted HTML — email bodies and article bodies |
| 🌍 | `lang/en/self-service.php` + `lang/pt-BR/self-service.php` | Every string. **Both, in the same commit** |

---

## Authentication

- **Registration** is **off by default** and, when on, **confirmed by email**: submitting the form sets no password and signs nobody in — a one-time link is sent to the address, and the password is applied only when that link is opened. This closes an account-takeover hole: many `users` rows are auto-created *without a password* by inbound email, web chat or ticket creation, and the old "claim a passwordless account" flow let anyone who knew such an address take it over. The switch lives in **System → Security** (`self_service_registration_enabled`); while off, the register page redirects to login and the *create an account* link is hidden. That does **not** mean only accounts an admin creates can use the portal: anybody with an account - including the passwordless ones made when someone emails the desk - can set a first password with *Forgot your password?* ([#134](https://github.com/edmozley/freeitsm/issues/134), deliberately). [Who may sign up](#who-may-sign-up-5120) below decides what happens to people you do not know. Sending the confirmation email requires a configured mailbox — registration fails closed with a clear message if none is set — and a genuinely new account is likewise only created when the link is opened, never on form submit.
- **Separate session key** — `$_SESSION['ss_user_id']`, so a requester and an analyst can be signed in at once.
- **MFA (TOTP)** — same libraries as the analyst side, optional per user, secrets encrypted at rest.
- **Single sign-on** — the same identity providers as the analyst login, with an email-first router, provider buttons and a local break-glass. See [Single Sign-On](Single-Sign-On).

### Who may sign up *(5.12.0)*

Until 5.12.0, with registration on, **anybody** could create an account and see the portal's knowledge and forms. Now only addresses you approve are let straight in:

| Setting (System → Security) | What it does |
|---|---|
| **Approved domains** | Let in as soon as they confirm the email link |
| **Also approve companies' own domains** *(on)* | A company's registered domains count, and the person is filed under that company. Freemail never counts this way |
| **Anyone else** | *Waits for approval* (default) - the account is made but cannot sign in until an administrator approves it - or *Is refused*: told no account can be made, and sent nothing |

- **Already known = never held.** An existing account with a company is let in whatever its domain. On a single-company install that is every existing account, so the rule only meets new addresses.
- **Forgot password follows the rule.** A *first* password on an account with **no company** is held (or refused) the same way, so the reset link is not a way round it. An account with a company, or one that already has a password, is unchanged.
- **System → Security → Portal sign-ups** lists who is waiting (**Approve** / **Decline**; on a multi-company install, choose the company as you approve) and a record of every attempt: who, which address, IP address, browser, and what happened. Administrators get a bell when somebody starts waiting.
- **Limits:** 10 tries an hour per IP address, 3 per email address, then an hour's wait - for sign-up and for reset requests (which answer the same either way).
- A held or declined account cannot sign in by any route - password, two-factor, single sign-on - and a declined one is signed out of an open portal session on its next page.

The rules and where each is enforced: [Self-Service Developer Guide § Who may sign up](Self-Service-Developer-Guide#who-may-sign-up). The counting: [Rate guard](Rate-Guard-Developer-Guide).

### Multi-company (MSP)

A provider can be **owned by a client company**, and on a multi-company install the login becomes **email-first only** (provider buttons up front would leak every client's IdP): email **domain → company → that company's IdP(s)**. Invisible at N=1.

**Requesters also belong to a company** (`users.tenant_id`), which decides where their portal tickets are filed and which knowledge articles they see. Set it in **Tickets → Users**; it's pre-filled from the email domain where that's unambiguous, and **freemail is never guessed**. Without it a portal ticket goes to triage — exactly as an email from an unrecognised domain does.

New accounts are pre-filled by `resolveTenantForNewUser()` wherever a requester comes into being — registration, SSO JIT provisioning, admin create and REST `POST /users`. An SSO provider pinned to a company **outranks** the email domain, since the provider vouches for whoever it signs in. The company picker in **Tickets → Users** is hidden at N=1 and only offers companies the analyst can reach — and `save_user.php` re-checks server-side, so the dropdown is a convenience, not the guard. The company is deliberately **not** re-derived at ticket time, so editing a company's registered domains can never silently re-file people who already exist. The Database Verify run that first adds `users.tenant_id` also performs a **one-time back-fill** from each existing requester's email domain — only on that run, so a later deliberate choice is never overwritten.

## Your own contact details

**My Account** also lets a requester maintain their own **job title, office, phone and
mobile**, alongside their preferred name. Department, employee ID and manager are
deliberately withheld — nobody chooses their own approver, a payroll number is an
identity claim, and department is the service desk's to maintain. Where a directory owns
the record the four are shown but read-only, with a note saying to ask the IT team.

**System → Portal profile** decides which of the four the portal offers (all of them until
somebody changes it). Its second setting, off by default, lets people who came from a
**CardDAV address book** change theirs too: their change is sent to the address book first
and saved in FreeITSM only once it is accepted, and the form tells them it goes there.

People imported from an address book can sign in to the portal with a password like anyone
else - an address book is where their details come from, not a way to sign in. (Before
2.1.0 they were wrongly told to use single sign-on.)

Signing out asks first, in the same dialog the rest of FreeITSM uses.

Full treatment, including the endpoint's guards: **[Contact details](Contact-Details)**
and [its developer guide](Contact-Details-Developer-Guide).

## Your email addresses *(5.2.0)*

Under **My account → Your email addresses** a person sees their main address (*you sign in with this*) and can **add other addresses** - a personal one they write from when they cannot get into work ([#308](https://github.com/edmozley/freeitsm/issues/308)). A link is emailed to the address (`self-service/confirm-address.php`, single use, 24 hours, stored hashed); the address is linked only when it is opened. From then on, mail from it is filed under them and shows in **My Tickets**. They still sign in with the main address - a linked one never signs anybody in. **Remove** takes it off again.

Privacy: adding somebody else's address gives exactly the same answer as a free one, and it is listed as *waiting* the same way - but no email is sent to it, and it can never be confirmed. Only the owner of a mailbox, opening a link, ever learns that an address could not be added. See [People → Email addresses](People#email-addresses-and-history-520).

## Appearance

Each requester picks **Light** or **Dark** from **My Account → Appearance**. It applies immediately and is stored on their own account (`users.theme_preference`) — analysts' preferences live in a table keyed by analyst id, which portal users don't have, so the portal needed its own.

The sign-in, register and confirmation pages are **light only**, deliberately: the palette lives on the user record, so before sign-in there is nothing to read it from.

## Language *(5.5.0, [#368](https://github.com/edmozley/freeitsm/issues/368))*

Each requester can choose their language under **My Account → Language**: every language FreeITSM ships, or **Your browser's language** - the default, and what the portal always did. The page reloads in the new language straight away.

It is stored as the `interface_language` portal preference (`portal_user_preferences`, through `api/self-service/preference.php`, which only accepts a supported language or `''`). `I18n::initFromSession()` reads it **first** on a portal page, and wherever no analyst is signed in (the portal's own API calls). Someone who is both an analyst and a portal user carries both ids in one session: they get their portal choice in the portal and their analyst choice in the app - the same rule as the palette above. The portal header therefore sets its portal flag (`FREEITSM_SELF_SERVICE`) **before** it starts the locale.

Emails to portal users still follow the existing rules; this is the portal's screens. Test: `tests/portal-language.php` (test install).

## Dashboard (`index.php`)

Four bands, top to bottom:

1. **Action buttons** — *New ticket* and *Request*. Moved out of the nav because they're actions, not destinations. The explanatory line is a **tooltip**, not body text: it was the only thing forcing these wider than a status card.
2. **Status cards** — one per active non-closed ticket status, plus a Total. **Generated from your configured statuses**, so the count varies per install; the grid is `auto-fill` so however many you have, they fit on one row at a readable size.
3. **Recent tickets** and **live system status**, side by side. Status comes from [Service Status](Service-Status), so someone can see their issue is a known outage before raising anything.
4. **Popular articles** — the six most-read articles published to customers, ordered by `view_count`. Clicking one opens it in `help-centre.php?id=`; there is deliberately **no second article viewer**.

> The article fetch is **not awaited** with the rest of the dashboard. Knowledge is a nice extra — a slow knowledge base must not hold up the tickets the page exists for.

All three grids (`.portal-actions`, `.summary-cards`, `.article-grid`) use `auto-fill` tracks so they **line up down the page** rather than each choosing its own column width.

## Compose (`new-ticket.php`)

Laid out like writing an email, not like filling in a form:

- **Subject** across the top
- A **full-height TinyMCE editor** filling the page — bold, italics, lists and links. The toolbar is deliberately short: what people need to describe a problem, not fonts and colours
- A **settings panel** down the right for everything you merely *set* — mailbox, priority, attachments, screen recording

**Full height** is a flex chain, **not** a `calc(100vh - …)` magic number — that was the first attempt and it was wrong at every window size. Every ancestor in the chain needs `min-height: 0`, or a flex child refuses to shrink below its content.

> ⚠️ The layout rule is `body.portal-app .portal-layout`, not bare `.portal-layout`. The bare selector loses on specificity to the base rule and the padding silently comes back.

**Article deflection**: as the subject is typed, matching articles appear beneath it — the answer arrives before the ticket does. It only appears on a real match, never blocks Submit, and records nothing about what was typed. See [Portal Help Centre](Portal-Help-Centre#ticket-deflection).

Editor HTML is passed through **`sanitiseUserHtml()`** (`includes/html_sanitise.php`) server-side. `<img>` is deliberately **not** on the allow-list: a remote image in a customer-authored body would beacon the reading analyst's IP address and read time.

The ticket is filed against the requester's company; if they have none it goes to triage.

**Raise with** ([#228](https://github.com/edmozley/freeitsm/issues/228)). When another company supports the requester's company from the portal (System → Companies → *Supports other companies*), a **Raise with** picker heads the settings panel: their own company first, then each supporter. The choice decides the ticket's company - and so its mailboxes, categories, types and questions, which reload on change. It is re-checked on submit through `selfServiceTicketTenant()`; a company not offered becomes their own. Nobody else sees a picker. **This request is for** ([#398](https://github.com/edmozley/freeitsm/issues/398), after 5.19.0): a person given other companies under *May also raise requests for* chooses which company each request is for, in the same place - their own first, then those on their list (and any supporters under Raise with). See [One company supporting another](One-Company-Supporting-Another#one-person-raising-requests-for-several-companies-after-5190-398) and the [developer guide](Company-Support-Links-Developer-Guide).

**Which mailboxes the picker offers** ([#172](https://github.com/edmozley/freeitsm/issues/172)). On a multi-company install: the mailboxes **pinned to the requester's company, then shared intake** (a mailbox with no company) — the same rule as the analyst side's *Send replies from* picker (`api/tickets/get_sendable_mailboxes.php`). A requester with **no company** sees **only shared intake**, matching where their ticket goes. On a single-company install every active mailbox is offered, as before.

- **Re-checked on submit.** `create_ticket.php` drops a `mailbox_id` the picker would not have offered (the ticket is still raised, with no mailbox), so a hand-posted id cannot put one client's ticket on another client's support address — which is where the analyst's replies would then have come from.
- **Nothing to offer → no field.** When the list is empty the field is hidden and stops being required; before, a required picker with no options would have blocked the form outright. Such a ticket has no mailbox, so analysts answer it in the portal rather than by email — the same as on an install with no mailboxes at all.
- Before 3.5.0 the portal listed **every** active mailbox to every requester.

**This is confidential** — a switch in the settings panel for personal tickets (health, a complaint). A confidential ticket is kept from managers; the service desk still sees it. See [Confidential tickets](Confidential-Tickets).

## My Tickets (`tickets.php`)

Two panes, close to an email client: the list stays on screen on the left, the conversation loads on the right, and the reply box is **docked at the bottom** of the conversation.

- A **status filter dropdown** built from the statuses actually present in that person's tickets — not a fixed Open/Closed pair
- The thread shows who said what, with the requester's own messages picked out. **Internal notes are always hidden**
- **Replying** — with attachments **and screen recordings** (the same recorder the compose screen uses; see [Screen Recordings](#screen-recordings)). A recording is enough on its own: *"here, look at what happens"* is a complete answer, so no covering sentence is required. The reply is filed on the ticket and appears in the analyst's inbox. No email goes back to the requester for their own words, so this works with no mailbox configured at all. A portal reply is stored with `is_initial = 0` and inherits the thread's `mailbox_id`, so the analyst's next outbound reply still goes out from the address the requester has been talking to — and because outbound replies quote the whole thread, a portal reply is carried into the analyst's next email automatically. A reply to a ticket the requester doesn't own — or a deleted one — gets the same flat *not found* as any other portal endpoint
- **Attach**'s explanatory line is the button's **tooltip**, not standing text — same treatment as the dashboard action buttons
- **Attachments both ways** — files an analyst sent are downloadable; images and PDFs preview inline. Reply uploads use the same base64 payload shape and `tickets/attachments/{floor(id/1000)}/{email_id}/` convention as inbound mail, so the analyst's existing `get_attachment.php` serves them unchanged. Downloads come from the portal's own `get_attachment.php` — the analyst endpoint's twin, differing only in the authorisation question (*did this requester raise this ticket*, resolved through the attachment's email rather than trusting the URL). It serves `nosniff` — images, audio, video and PDFs inline, everything else as a download — with a `realpath()` containment check before reading, and inline attachments (embedded signature logos, pasted screenshots) are left out of the list so a *spacer.gif* doesn't appear under every message
- **Replying can reopen a finished ticket** (Tickets → Settings → General)
- 👁 **Who has seen this ticket** — a panel under the heading, shown by default: anyone other than the requester who has opened it in the portal (a manager, say), with when and how often. The service desk is never listed. `seen_by` from `get_ticket_detail.php`; see [Who has seen a ticket](Who-Has-Seen-A-Ticket)
- 🔒 **Mark confidential** at the top of a ticket makes it confidential; a padlock marks confidential tickets in the list. **One way only** — `api/self-service/mark_confidential.php` can raise but never lower, because a requester could otherwise be talked into un-marking a grievance by the manager it is about. See [Confidential tickets](Confidential-Tickets)
- 👥 **Team tickets** — a tab shown only to [portal managers](Portal-Managers): the tickets of the people they manage, each with a banner saying whose it is and whether they may reply or close. Every ticket endpoint answers through `portalTicketAccess()`, so a team ticket's attachments, documents and recordings follow the same rule, and a confidential one is hidden or a stub. `?view=team`, `api/self-service/get_team_tickets.php`
- Confirmations use the **app-wide toast** (`assets/js/toast.js`), the same one the analyst side uses
- 🔒 A ticket can also hold correspondence that *isn't* the requester's — forwards to suppliers, copied-in colleagues, their replies. [Portal privacy](Portal-Privacy) decides how much of that they see, and defaults to hiding it

> 🪤 **Two traps live in this file.**
> **Selection precedence.** `loadTickets()` used to auto-select the first ticket *un-awaited*, racing the select that `sendReply()` does — so sending a reply threw you back to your first ticket. Order is now `ssSelected || window.PAGE.ticketId || first`, and it is awaited.
> **Class prefix.** These classes are `tk-`, **not `ss-`**. `user-menu.php` emits its `<style>` block *after* the page's and owns the `ss-` prefix — an `.ss-msg` there won the cascade and rendered the whole thread blank.

## Screen Recordings

End users record their screen with no plugin, using the browser's native `getDisplayMedia()` + `MediaRecorder`. Offered in **two places**:

- **Raising a ticket** (`new-ticket.php`) — in the settings panel
- **Replying to one** (`tickets.php`) — beside Send and Attach

**iOS Safari has no `getDisplayMedia` at all**, so the button is hidden there rather than failing confusingly (`ScreenRecorder.isSupported()`).

### 📁 One component, two screens

Recording on reply needed the same ~250 lines as recording on create. Rather than copy them:

| 🎨 | File | Role |
|---|---|---|
| 🎨 | `assets/js/screen-recorder.js` | **The behaviour** — capture, MIME negotiation, countdown, preview, upload. Exposes `ScreenRecorder.{init,open,close,isSupported,hasUnclaimed,formatDuration}` |
| 🧩 | `self-service/includes/record-modal.php` | **The markup.** The script binds to its element ids, so include it **once** per page |
| 🎨 | `assets/css/self-service.css` | `.rec-modal` and friends, plus `.tk-recording` for playback in a thread |
| ⚙️ | `includes/ticket_recordings.php` | **Claiming** a pending upload — see below |
| 🧩 | `self-service/includes/footer.php` | Loads the script when the page sets **`$needsRecorder = true`** |

> The seam between module and page is a single **`onClaimed`** callback: the module owns the modal and the capture, the page owns what a claimed recording attaches to (a new ticket, or a reply). Everything else is identical, so it lives in one place.

⚠️ `ScreenRecorder.init()` is called at **parse time** by the page block, so the script must load **before** it — which is why `footer.php` emits it above `$pageScripts` rather than the page loading it itself.

### User flow

1. **Record screen** — a **modal** opens (`.rec-modal`). It was an inline panel; expanding it shoved the rest of the form around and left the video preview no room. The modal has its own **Cancel**
2. Tick **Include microphone audio** to narrate (off by default for privacy). The mic is a *separate* browser permission — denying it falls back to no-mic rather than aborting a recording they already picked a screen for
3. **Start** → pick a tab / window / screen
4. Demonstrate the issue (max 5 minutes, live countdown)
5. **Stop** (or the browser's own *Stop sharing* bar)
6. Preview inline, re-record if needed
7. **Use this** to upload — it appears as a 🎥 chip alongside any attached files
8. Send

### The two opposite behaviours, both deliberate

| Action | What happens to an unclaimed recording | Why |
|---|---|---|
| **Cancel / close the modal** | **Discarded** | They explicitly said no; leaving something attached would be a surprise |
| **Send / Submit** | **Blocked**, modal reopens | They were heading onward and would have lost it silently |

Forgetting *Use this* used to drop the recording without a word (it lived in JS memory and never reached the server). Both screens now share the guard via `ScreenRecorder.hasUnclaimed()`.

### Format negotiation

`MediaRecorder.isTypeSupported()` is probed in order: MP4/H.264 variants first, then WebM/VP9, VP8, plain WebM. Chrome/Edge 134+ produce real **MP4** in-browser; Firefox and older Chrome fall back to **WebM**. The analyst's `<video>` plays either, so no server-side transcode is needed.

### Storage and lifecycle

Files live on disk under `recordings/{ticket_id}/` — **never as DB blobs**; `ticket_recordings` holds metadata only. 50MB cap, MIME whitelist with a magic-byte sniff. The web server and PHP must let a 50 MB upload through: the shipped Docker image and the nginx / PHP-FPM config do since 7.9.0 ([PR #620](PR-620-623-Upload-Limits-PO-Lists-Contract-Rounding-Review)); on Apache with mod_php raise `upload_max_filesize` / `post_max_size` in php.ini, and on IIS `maxAllowedContentLength` (30 MB by default), or larger recordings are refused before FreeITSM sees them.

A recording must be uploaded *before* the thing it belongs to exists — people record, watch it back, and re-record until happy, and every attempt has to leave the browser. So uploads are **pending → claimed**:

1. **Upload** → `recordings/pending/{uuid}.{ext}`, row with `ticket_id = NULL` and `recorded_by_user_id`
2. **Held** by the page as a list of ids
3. **Claimed** when the ticket or the reply is written — `claimPendingRecordings()` in `includes/ticket_recordings.php`, shared by `create_ticket.php` and `reply_ticket.php`

> 🔑 **THE GUARD, and why it lives in exactly one function.** A row is claimable only while `ticket_id IS NULL` **AND** `recorded_by_user_id` is the same user. The first half stops a recording being lifted off an existing ticket; the second stops one user claiming another's pending upload. Recording ids are sequential and trivially guessable, so this is the only thing standing between them — and it is applied **in the query**, so someone else's id simply selects nothing.

Claiming runs **after** the commit in both callers: file moves are not transactional, and a recording that fails to move must never cost someone the reply they just wrote. A move that fails still claims the row — a broken recording attached to its ticket is visible and recoverable, whereas one orphaned in `pending/` is never found again.

Orphaned pending rows sit there if a form is abandoned; a garbage-collect cron is a follow-up.

### Which message a recording belongs to

**`ticket_recordings.email_id`** — the message it was recorded with. **NULL means the ticket's opening message**, which is how every recording behaved before replies could carry one, so existing rows are already correct and there is **no backfill**.

The portal buckets recordings by `email_id` and renders each against its own message, so a video attached to reply #7 appears there rather than floating at the top of the thread as though it arrived with the original report.

The FK is **`ON DELETE SET NULL`**, not CASCADE: if a message is ever removed the video should fall back to the ticket, not be destroyed with it.

> ⚠️ The **analyst** reading pane (`api/tickets/get_email_detail.php` → `buildRecordingsStrip()` in `inbox.js`) still returns **every** recording on the ticket for every message, ignoring `email_id`. Nothing is hidden from analysts — the safe direction — but a reply's video shows on the original message too. Making it precise is a small follow-up.

### Streaming + auth

`get_recording.php` does **dual auth** (an analyst, or the ticket's owner) and supports HTTP `Range`, so `<video>` can seek without downloading the whole file. Direct access to `recordings/` is blocked by `.htaccess`; everything goes through the PHP endpoint.

## Knowledge, catalogue and privacy

Each has its own page — see the table at the top.

## Training (`training.php`, `course.php`)

Portal users can be given LMS courses and take them here, with the same player and the same marking the analyst side uses. Outstanding training also appears on the dashboard, above the ticket counts.

The **Training** nav item is shown only to somebody who actually has a course — the first use of the nav's `cap` mechanism. Full detail in **[Training for Portal Users](Training-for-Portal-Users)**.

> 🔴 The analyst app and the portal share one PHP session, so anybody signed into both has two identities at once. Every LMS call from the portal carries `?as=portal` for exactly that reason. See the [developer guide](Training-for-Portal-Users-Developer-Guide#-two-identities-in-one-session).

## Help (`help.php`)

The portal's own end-user guide — deliberately separate from the analyst-facing [Tickets help page](Tickets), and separate from **Knowledge** (which is your knowledge base, not instructions for the portal).

Laid out like **every other help page in FreeITSM**: full width, an *On this page* contents list down the side, and the main panel using the full width of its column. Nine sections:

1. **Welcome** — what the portal is for
2. **Signing in** — the three ways an account comes to exist (self-register, claiming an account created by an inbound email, IT pre-creating one), all **confirmed by email**, plus the forgotten-password flow
3. **Finding an answer yourself** — searching Knowledge, and the articles offered while you type a subject
4. **Requesting something** — the request catalogue
5. **Raising a ticket** — mailbox, subject, priority, description, formatting, attachments
6. **Recording your screen** — the walkthrough including the *Use this / Discard* guard and the iOS Safari gap
7. **Viewing your tickets** — the two-pane view, the status filter, replying
8. **Account & security** — preferred name, password, MFA, and a heads-up that a CSAT survey may arrive on close
9. **Tips for a fast resolution** — one issue per ticket, reproduction steps, what you've already tried

End-user tone throughout, no analyst concepts.

> ⚠️ `help.php` builds its section list **before** `header.php` boots i18n. Store translation **keys** in that array and resolve them with `t()` inside the render loop — calling `t()` while building the array is a fatal.

## User avatar menu and My Account

An initials circle in the header opens a dropdown: **My Account**, **MFA setup**, **password change**, **sign out** — plus **Analyst console** for a requester whose email also belongs to an active analyst. That opens `auth/login.php` in a new tab, which goes straight on to the console when they are already signed in as an analyst. It used to open `/`, which honours the install's front-door setting and so reopened the portal on an install whose front door is the portal ([#169](https://github.com/edmozley/freeitsm/issues/169)). My Account holds:

- **Preferred name** — *"Ed"* rather than *"Ed Mozley"*, used when the system greets them
- **Password change** — validates the current one, minimum 8 characters
- **MFA** — enable/disable TOTP
- **Appearance** — Light or Dark (see above)

## Key tables

| Table | Purpose |
|---|---|
| `users` | Requesters — shared with Tickets. `password_hash` NULL = auto-created by inbound email and not yet claimed. Also carries **`tenant_id`** (their company) and **`theme_preference`** (their palette) |
| `user_verification_tokens` | Pending email-confirmed registrations: hashed token (SHA-256), hashed password, 24-hour single use |
| `users.portal_approval` *(5.12.0)* | NULL = nothing held; `pending` = waiting for an administrator; `declined`; `approved` |
| `portal_registration_attempts` *(5.12.0)* | Every sign-up, and every first password on an account with no company: email, name, domain, IP, browser, outcome (`approved` / `pending` / `refused` / `throttled`), and the administrator's decision |
| `rate_guard` *(5.12.0)* | Attempt counts for the sign-up and reset limits (and the analyst sign-in's IP ban) - see [Rate guard](Rate-Guard-Developer-Guide) |
| `user_sso_identities` | Requester ↔ identity-provider links (the mirror of `analyst_sso_identities`) |
| `ticket_recordings` | Screen recording metadata; files on disk under `recordings/{ticket_id}/`. **`email_id`** says which message it came with (NULL = the opening one); `ticket_id IS NULL` means still pending |
| `tickets` / `emails` | The portal writes tickets and messages here like any other channel — a portal reply is an `emails` row with `direction = 'Portal'` |
| `form_submissions` | Catalogue submissions. **`submitted_by_user_id`** is the requester (separate from `submitted_by`, which is an analyst) |
| `knowledge_articles` | Knowledge reads these at the `customer` audience level; `view_count` orders the dashboard's popular list |

## See also

- [Self-Service Developer Guide](Self-Service-Developer-Guide) — the rules and traps when extending the portal
- [Tickets](Tickets) · [Knowledge](Knowledge) · [Forms](Forms) · [Single Sign-On](Single-Sign-On) · [Service Status](Service-Status)
