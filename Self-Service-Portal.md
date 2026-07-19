# Self-Service Portal

**Folder**: `self-service/` · **API**: `api/self-service/` (21 endpoints)

The portal your customers see. They raise tickets, follow and **reply** to them, download what you've sent, read your **Help Centre**, and **order from a request catalogue** — without emailing anyone or phoning the desk.

Requesters are a **separate identity space** from analysts: they live in `users`, sign in against `$_SESSION['ss_user_id']`, and the two sessions coexist in one browser without colliding.

## Pages in this section

| Page | What it covers |
|---|---|
| [Portal Help Centre](Portal-Help-Centre) | Publishing knowledge articles to customers, the three visibility levels, ticket deflection |
| [Portal Request Catalogue](Portal-Request-Catalogue) | Offering forms as orderable requests, and what happens to a submission |
| [Portal privacy](Portal-Privacy) | What customers see of their own ticket — forwards, CCs and third-party replies |
| [Self-Service Developer Guide](Self-Service-Developer-Guide) | 📁 Every file, what it does, and the rules to follow when extending the portal |

---

## 📁 The files, at a glance

Colour key: 🖥️ page · 🔌 API · 🧩 shared chrome · ⚙️ shared logic · 🎨 assets · 🌍 i18n

### 🖥️ Pages (`self-service/`)

| 🎨 | File | Purpose |
|---|---|---|
| 🖥️ | `index.php` | Dashboard — ticket summary cards, recent tickets, live system status |
| 🖥️ | `new-ticket.php` | Raise a ticket: mailbox, subject, priority, description, attachments, screen recording, **article deflection** |
| 🖥️ | `ticket.php` | One ticket — conversation, attachments both ways, **reply box**, recordings |
| 🖥️ | `catalogue.php` | **Request Something** — the request catalogue |
| 🖥️ | `help-centre.php` | **Help Centre** — searchable knowledge articles |
| 🖥️ | `help.php` | *Using the portal* — the guide to the portal itself (not the knowledge base) |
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
| **Recordings** | `upload_recording.php`, `get_recording.php` |
| **Help Centre** | `get_knowledge_articles.php`, `get_knowledge_article.php` |
| **Catalogue** | `get_catalogue.php`, `get_catalogue_form.php`, `submit_catalogue_form.php` |
| **Account** | `get_profile.php`, `update_profile.php`, `change_password.php`, `save_theme.php` |

### ⚙️ Shared logic outside the portal folder

| 🎨 | File | Why the portal needs it |
|---|---|---|
| ⚙️ | `includes/portal_visibility.php` | Whether a message on the ticket was *for* the requester — see [Portal privacy](Portal-Privacy) |
| ⚙️ | `includes/ticket_reply.php` | Reopening a finished ticket when the customer comes back (shared with email/WhatsApp/web chat) |
| ⚙️ | `includes/knowledge/audience.php` | The internal / customer / public ladder the Help Centre reads at |
| ⚙️ | `includes/tenancy.php` | `resolveTenantForNewUser()`, `knowledgeTenantFilterForCompany()` |
| ⚙️ | `includes/theme.php` | `Theme::active()` — reads `users.theme_preference` for portal users |
| ⚙️ | `includes/services/forms.php` | `FormsService::submitForm()` — the catalogue submits through it |
| 🎨 | `assets/css/self-service.css` | All shared portal styling, fully theme-tokenised |
| 🎨 | `assets/js/safe-html.js` | Cleans untrusted HTML — email bodies and article bodies |
| 🌍 | `lang/en/self-service.php` + `lang/pt-BR/self-service.php` | Every string. **Both, in the same commit** |

---

## Authentication

- **Registration** is **off by default** and, when on, **confirmed by email**: submitting the form sets no password and signs nobody in — a one-time link is sent to the address, and the password is applied only when that link is opened. This closes an account-takeover hole: many `users` rows are auto-created *without a password* by inbound email, web chat or ticket creation, and the old "claim a passwordless account" flow let anyone who knew such an address take it over.
- **Separate session key** — `$_SESSION['ss_user_id']`, so a requester and an analyst can be signed in at once.
- **MFA (TOTP)** — same libraries as the analyst side, optional per user, secrets encrypted at rest.
- **Single sign-on** — the same identity providers as the analyst login, with an email-first router, provider buttons and a local break-glass. See [Single Sign-On](Single-Sign-On).

### Multi-company (MSP)

A provider can be **owned by a client company**, and on a multi-company install the login becomes **email-first only** (provider buttons up front would leak every client's IdP): email **domain → company → that company's IdP(s)**. Invisible at N=1.

**Requesters also belong to a company** (`users.tenant_id`), which decides where their portal tickets are filed and which knowledge articles they see. Set it in **Tickets → Users**; it's pre-filled from the email domain where that's unambiguous, and **freemail is never guessed**. Without it a portal ticket goes to triage — exactly as an email from an unrecognised domain does.

## Appearance

Each requester picks **Light** or **Dark** from **My Account → Appearance**. It applies immediately and is stored on their own account (`users.theme_preference`) — analysts' preferences live in a table keyed by analyst id, which portal users don't have, so the portal needed its own.

The sign-in, register and confirmation pages are **light only**, deliberately: the palette lives on the user record, so before sign-in there is nothing to read it from.

## Dashboard (`index.php`)

- **Ticket summary cards** — Open, In Progress, On Hold, Total
- **Recent tickets** — click through to the detail page
- **Live system status** — from [Service Status](Service-Status), so someone can see their issue is a known outage before raising anything

## New Ticket (`new-ticket.php`)

Mailbox, subject, priority, description, drag-and-drop attachments, and one-click screen recording.

**Article deflection**: as the subject is typed, matching Help Centre articles appear beneath it — the answer arrives before the ticket does. It only appears when there's a real match, never blocks Submit, and records nothing about what was typed. See [Portal Help Centre](Portal-Help-Centre#ticket-deflection).

The ticket is filed against the requester's company; if they have none it goes to triage.

## Ticket Detail (`ticket.php`)

- Conversation thread, with **internal notes always hidden**
- **Replying** — with attachments. The reply is filed on the ticket and appears in the analyst's inbox. No email is sent back to the requester for their own words, so this works even with no mailbox configured
- **Attachments both ways** — files an analyst sent are downloadable; images and PDFs preview inline
- **Replying can reopen a finished ticket** (Tickets → Settings → General)
- 🔒 A ticket can also hold correspondence that *isn't* the requester's — forwards to suppliers, copied-in colleagues, their replies. [Portal privacy](Portal-Privacy) decides how much of that they see, and defaults to hiding it

## Screen Recordings

End users record their screen straight from the new-ticket form — no plugin. Uses the browser's native `getDisplayMedia()` + `MediaRecorder`. **iOS Safari has no support at all**, so the button is hidden there rather than failing confusingly.

### User flow

1. **Record screen** — an inline capture panel expands
2. Tick **Include microphone audio** to narrate (off by default for privacy)
3. **Start** → pick a tab / window / screen
4. Demonstrate the issue (max 5 minutes, live countdown)
5. **Stop** (or the browser's own *Stop sharing* bar)
6. Preview inline, re-record if needed
7. **Use this** to upload — it appears as a 🎥 row in attachments
8. Submit

### Submit guard

Forgetting *Use this* used to silently drop the recording (it lived in JS memory and never reached the server). Submit now blocks, reopens the panel, scrolls to it and explains — no silent loss.

### Format negotiation

`MediaRecorder.isTypeSupported()` is probed in order: MP4/H.264 variants first, then WebM/VP9, VP8, plain WebM. Chrome/Edge 134+ produce real **MP4** in-browser; Firefox and older Chrome fall back to **WebM**. The analyst's `<video>` plays either, so no server-side transcode is needed.

### Storage and lifecycle

Files live on disk under `recordings/{ticket_id}/` — **never as DB blobs**; `ticket_recordings` holds metadata only. 50MB cap, MIME whitelist with a magic-byte sniff.

Recordings must be uploaded *before* the ticket exists (the user may re-record several times), so they are **pending → claimed**:

1. **Upload** → `recordings/pending/{uuid}.{ext}`, row with `ticket_id = NULL` and `recorded_by_user_id`
2. **Held in memory** by the form as a list of ids
3. **Claimed** on submit — each row is validated as `ticket_id IS NULL AND recorded_by_user_id = current user` (so nobody can claim someone else's pending upload), the file is moved, and `ticket_id` set

Orphaned pending rows sit there if a form is abandoned; a garbage-collect cron is a follow-up.

### Streaming + auth

`get_recording.php` does **dual auth** (an analyst, or the ticket's owner) and supports HTTP `Range`, so `<video>` can seek without downloading the whole file. Direct access to `recordings/` is blocked by `.htaccess`; everything goes through the PHP endpoint.

## Help Centre, catalogue and privacy

Each has its own page — see the table at the top.

## Using the portal (`help.php`)

The portal's own end-user guide — deliberately separate from the analyst-facing [Tickets help page](Tickets), and separate from the **Help Centre** (which is your knowledge base, not instructions for the portal). Renamed in the nav to *Using the portal* when the Help Centre arrived, so there aren't two things called Help. Seven sections:

1. **Welcome** — what the portal is for
2. **Signing in** — the three ways an account comes to exist (self-register, claiming an account created by an inbound email, IT pre-creating one), all now **confirmed by email**, plus the forgotten-password flow
3. **Raising a ticket** — mailbox, subject, priority, description, attachments
4. **Recording your screen** — the full walkthrough including the *Use this / Discard* guard and the iOS Safari gap
5. **Viewing & tracking your tickets** — dashboard cards, recent tickets, system status, the conversation thread
6. **Account & security** — preferred name, password, MFA, and a heads-up that a CSAT survey may arrive on close
7. **Tips for a fast resolution** — one issue per ticket, reproduction steps, what you've already tried

End-user tone throughout, no analyst concepts.

## User avatar menu and My Account

An initials circle in the header opens a dropdown: **My Account**, **MFA setup**, **password change**, **sign out**. My Account holds:

- **Preferred name** — *"Ed"* rather than *"Ed Mozley"*, used when the system greets them
- **Password change** — validates the current one, minimum 8 characters
- **MFA** — enable/disable TOTP
- **Appearance** — Light or Dark (see above)

## Key tables

| Table | Purpose |
|---|---|
| `users` | Requesters — shared with Tickets. `password_hash` NULL = auto-created by inbound email and not yet claimed. Also carries **`tenant_id`** (their company) and **`theme_preference`** (their palette) |
| `user_verification_tokens` | Pending email-confirmed registrations: hashed token, hashed password, 24-hour single use |
| `user_sso_identities` | Requester ↔ identity-provider links (the mirror of `analyst_sso_identities`) |
| `ticket_recordings` | Screen recording metadata; files on disk under `recordings/{ticket_id}/` |
| `tickets` / `emails` | The portal writes tickets and messages here like any other channel — a portal reply is an `emails` row with `direction = 'Portal'` |
| `form_submissions` | Catalogue submissions. **`submitted_by_user_id`** is the requester (separate from `submitted_by`, which is an analyst) |
| `knowledge_articles` | Help Centre reads these at the `customer` audience level |

## See also

- [Self-Service Developer Guide](Self-Service-Developer-Guide) — the rules and traps when extending the portal
- [Tickets](Tickets) · [Knowledge](Knowledge) · [Forms](Forms) · [Single Sign-On](Single-Sign-On) · [Service Status](Service-Status)
