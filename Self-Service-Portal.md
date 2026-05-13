# Self-Service Portal

**Folder**: `self-service/`

End-user portal allowing ticket requesters to register, log in, and interact with the service desk directly. Separate authentication from the analyst login — analysts and end users use the same browser without conflict.

## Authentication

- **Registration** with email, name, and password
- **Account claiming** — if a user already exists in the system (e.g. created automatically via email-to-ticket processing) but has no password, they can claim their account by registering with their email
- **Separate session key** — `$_SESSION['ss_user_id']` (analysts use `$_SESSION['analyst_id']`) so the two don't collide
- **MFA (TOTP)** — same TOTP library as the analyst system, optional per-user

## Dashboard (`index.php`)

Personalised overview showing:
- **Ticket summary cards**: Open, In Progress, On Hold, Total
- **Recent tickets table** — quick links into each ticket's detail page
- **Live system status panel** — pulled from the [Service Status](Service-Status) module so users can see at a glance whether their issue might be a known outage

## New Ticket (`new-ticket.php`)

Submit a new support ticket with:
- Mailbox selection (which queue the ticket lands in)
- Subject
- Priority
- Description (rich text)
- Drag-and-drop file attachments

Creates a ticket in the [Tickets](Tickets) module with the portal user recorded as the requester.

## Ticket Detail (`ticket.php`)

- Full conversation thread (incoming + outgoing emails)
- Non-internal notes from analysts
- **Internal analyst notes are hidden** from the portal — only notes flagged as visible to the requester show through

## User Avatar Menu

Initials circle in the header with a dropdown for:
- Account management
- MFA setup / disable
- Password change
- Logout

## My Account

Users can:
- Set a **preferred name** (e.g. *"Ed"* instead of *"Ed Mozley"*) used in greetings
- Change their password (validates current, min 8 chars)
- Enable / disable MFA (TOTP — same flow as analyst MFA)

## Multi-Factor Authentication

TOTP-based MFA using the same core libraries as the analyst system (`includes/totp.php`, `includes/encryption.php`). Users can enable / disable MFA from their account menu. Secrets are encrypted at rest with AES-256-GCM.

## Key Tables

| Table | Purpose |
|-------|---------|
| `ss_users` | Self-service portal users (separate from `analysts`) |
| `ss_user_sessions` | Active portal sessions |
| `requesters` | Linked to `tickets.requester_email` — populated either by the portal or by inbound email processing |
