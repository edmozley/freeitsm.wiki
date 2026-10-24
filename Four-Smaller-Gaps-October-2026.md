# Security: four smaller gaps from the same report

**Fixed in 3.15.1 · Reported privately by a security researcher, who asked not to be named · Present in every release up to and including 3.15.0**

---

The same report as [A link could change data](A-Link-Could-Change-Data) listed four smaller findings. Each needs somebody who already has some access, and each lets them reach a little further than they should. They are written up together because they share a shape: **a check that existed in one place and was missing from the place next to it.**

| | What | Who could do it | Modules |
|---|---|---|---|
| 1 | [Software API keys could be listed by any Software analyst](#1-software-api-keys-could-be-listed-by-any-software-analyst) | an analyst with the Software module | Software |
| 2 | [A company-limited API key could create a requester in another company](#2-a-company-limited-api-key-could-create-a-requester-in-another-company) | holder of a REST API key | REST API |
| 3 | [The portal list showed a preview of mail the privacy setting hides](#3-the-portal-list-showed-a-preview-of-mail-the-privacy-setting-hides) | a requester | Self-service |
| 4 | [WhatsApp messages could thread into another company's ticket](#4-whatsapp-messages-could-thread-into-another-companys-ticket) | anyone who messages two companies | Messaging |

**Upgrading is the fix** for all four.

---

## 1. Software API keys could be listed by any Software analyst

**What was wrong.** **Software → Settings → API keys** holds the keys inventory agents use to send in their software lists. Generating and deleting a key needed the **API keys** permission. Listing them — which returns the keys themselves — and switching one on or off needed only the Software module:

```php
requireModuleAccessJson('software');                 // get_apikeys.php: all it checked
requireCapabilityJson(Cap::SOFTWARE_API_KEYS);       // generate_apikey.php: what it should match
```

So any analyst with Software could copy a key and submit inventory as if they were an agent. (The keys are stored readable, which is an older choice and a separate matter; the missing check is what was reported.)

**The fix.** `get_apikeys.php` and `toggle_apikey.php` require the same permission as their siblings. The toggle was not in the report — it was found by reading the other three files in the same folder.

## 2. A company-limited API key could create a requester in another company

**What was wrong.** A REST API key can be limited to some companies. `POST /api/v1/users` checked that limit when you **named** a company:

```php
if (array_key_exists('tenant_id', $body) && ...) {
    if (!apiKeyCanAccessTenant($conn, $apiKey, $tenantId)) apiError(403, ...);
} else {
    $tenantId = resolveTenantForNewUser($conn, $email);   // from the address's domain - no check
}
```

Leave `tenant_id` out and the company came from the email address's domain — with no check at all. A key limited to company A could create a requester in company B by using an address on B's domain.

**The fix.** The inferred company gets the same check as a named one. A key that cannot reach it gets a `403` saying how to go on: pass a company it can reach, or `null` to put the requester in triage.

## 3. The portal list showed a preview of mail the privacy setting hides

**What was wrong.** **Tickets → Settings → Privacy** decides whether a requester sees correspondence on their ticket that did not involve them — a supplier's reply, a colleague who was copied in. With it on **hide**, the ticket page left those messages out. But the portal's ticket **lists** — **My Tickets** and a manager's **Team tickets** — show a line of the newest message under each subject, and that line came straight from SQL:

```sql
(SELECT LEFT(e.body_preview, 160) FROM emails e
  WHERE e.ticket_id = t.id ORDER BY e.received_datetime DESC LIMIT 1) AS preview
```

— the newest message, whoever it was from. So the first 160 characters of a supplier's reply showed in the list, under a ticket whose page hid it.

**The fix.** New `portalVisiblePreviews()` in `includes/portal_visibility.php`, beside the rule the ticket page uses. It reads the candidate messages for a page of tickets in one query and keeps, for each ticket, the newest one **the ticket's requester** is allowed to see — the requester's, not the viewer's, so a manager's team list shows exactly what the requester would. A ticket with nothing visible shows no preview at all.

## 4. WhatsApp messages could thread into another company's ticket

**What was wrong.** When a message arrives on a chat channel, FreeITSM looks for the person's open ticket so the conversation stays in one place. Telegram, Mattermost and Teams had each been taught, one at a time, to look **only on the channel the message came in on** — a Telegram chat id is the same on every bot, so without it a message to company B's bot could land on company A's ticket. WhatsApp was left matching by phone number across every channel. A phone number is just as much the same on every company's WhatsApp number, so someone who contacted two companies through one FreeITSM could have a message filed on the other company's open ticket.

The code even said so, honestly:

> WhatsApp is left exactly as it was: its sender rule predates this and is not part of the Telegram change.

**The fix.** Every channel type now matches within its own channel. Rather than adding WhatsApp to the list of exceptions, the list is gone — the next channel type does not have to remember to join it. Every channel message has recorded its channel since the first channel shipped, so conversations already open keep threading; that was checked on a real install before the change, and no channel message was missing it.

---

## 📁 Files changed

| | File | Change |
|---|---|---|
| 🟦 | `api/software/get_apikeys.php`, `api/software/toggle_apikey.php` | require the API keys permission |
| 🟩 | `api/v1/resources/users.php` | check the inferred company |
| 🟨 | `includes/portal_visibility.php` | `portalVisiblePreviews()` |
| 🟨 | `api/self-service/get_tickets.php`, `api/self-service/get_team_tickets.php` | use it |
| 🟧 | `includes/messaging/ingest.php` | `findOpenChannelTicket()` scopes every channel type |

## Tested

`tests/security-report-2026-10.php`, sections 4 to 7, against the real database and web server, with temporary data it removes afterwards:

- **API keys:** an analyst with Software but not the API keys permission is refused by both endpoints.
- **REST API:** with two temporary company domains and a temporary key limited to one company, an address on the other company's domain is refused with `403` and no requester is created; naming that company is refused as before; an address on the key's own company still creates the requester (201), in the right company.
- **Portal preview:** with **hide** on, a ticket where a supplier replied last shows the requester's message; a ticket where the requester replied last shows theirs (the positive control); a ticket with only supplier mail shows nothing; no marked supplier text appears anywhere in the result.
- **WhatsApp:** the open ticket is found from the same channel and not from another; Telegram's existing rule still holds.

## Do I need to do anything?

**Upgrade.** If you keep software inventory API keys and want to be sure, generate new ones and switch the old ones off — the permission now decides who can see them.

**Related:** [A link could change data](A-Link-Could-Change-Data) · [Admin rights outlived a demotion](Admin-Rights-Outlived-Demotion) · [Bugs resolved](Bugs-Resolved)
