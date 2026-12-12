# 🔐 Signing in to FreeITSM's MCP server with OAuth - design

**Status: AGREED** (12 December 2026) - all six questions answered (see [Decisions](#decisions)). **Stage 0 BUILT 12 December 2026, in 6.6.0**: the MCP server speaks 2026-07-28 alongside 2025-06-18 ([MCP Server](MCP-Server#the-2026-07-28-protocol-alongside-the-old-one-after-651---mcp-oauth-design-stage-0)). **Stages 1 and 2 BUILT 12 December 2026, in 6.6.0** - sign-in, consent, tokens, CIMD, Connected apps; see [Built, and where it differs](#built-and-where-it-differs) and [MCP Server - Signing in](MCP-Server#signing-in-instead-of-a-key---mcp-sign-in-after-651). Proposed 9 December 2026.

## The request

Ed, 9 December 2026: *"oauth2 for our mcp layer"* - so an AI app (Claude, ChatGPT, an agent platform) can be connected to FreeITSM by each person signing in with their own account, instead of somebody pasting an API key. Ed also brought a set of notes on how to do it; where this design agrees, disagrees or goes further, it says so below ("The notes").

## What exists today

| | Today |
|---|---|
| Endpoint | `api/mcp/` - MCP **Streamable HTTP**, stateless: one URL, the client POSTs JSON-RPC and gets JSON back. No STDIO server in FreeITSM itself. Protocol versions 2025-06-18, 2025-03-26, 2024-11-05. |
| Sign-in | An API key from System → API, sent as `Authorization: Bearer`, needing `mcp.read`. The key acts as one analyst; its company scope is narrowed to theirs. |
| What a key can see | Per tool: the analyst's module access and capabilities, the key's companies, and the key's own ticks under MCP (ticket text: none / subjects / messages; people details). Confidential tickets follow Tickets → Settings. Outsiders' text is fenced (`includes/ai_untrusted.php`). |
| Writes | **None, on purpose** - decided when the server shipped: ticket and email text comes from outsiders, and a read-only server means an injected instruction cannot change anything. |
| Who connects today | Clients you configure by hand (Claude Code, Claude Desktop config, cloudcogsio's MCP server). **Not** the "Add connector" screens in Claude.ai, ChatGPT and similar, which expect the server to sign the person in. |

## The shape

**FreeITSM signs the person in and issues the token itself (the notes' Option A). Entra, Okta, Google, Keycloak, LDAP or local accounts do the signing-in part - through the SSO FreeITSM already has.**

1. Someone adds FreeITSM in their AI app: they give it the MCP address and nothing else.
2. The app asks the MCP address, gets `401` and is pointed (by the standard documents, below) at FreeITSM's sign-in.
3. FreeITSM's normal login opens - which, on an Entra or Okta install, goes straight to Microsoft or Okta with the same MFA and conditional access as always.
4. FreeITSM shows a **consent screen**: which app, where it will send you back to (its address, shown plainly), what it will be able to read, and for which companies. **Allow** / **Deny**.
5. The app gets a short-lived token and a refresh token. Every MCP call carries the token; FreeITSM turns it back into "this person, these ticks" and runs the tool **exactly as it runs for an API key today**.
6. The person can see and revoke their connected apps under **Preferences → Connected apps**; an administrator can see and revoke everyone's under **System → API**.

A person disabled in Entra cannot renew: the refresh asks FreeITSM, and FreeITSM checks the account is still active and still allowed.

**API keys stay**, unchanged - for scripts, integrations, and MCP clients configured by hand (agreeing with the notes).

## What changes for existing installs

**Nothing until an administrator switches it on.** System → API gets an **MCP sign-in** section, off by default. Until it is on, the MCP endpoint behaves exactly as today (API keys only, no `401` discovery hints).

It refuses to switch on unless the install's address is **HTTPS** (the spec requires every sign-in endpoint over HTTPS); `localhost` is allowed for testing.

## Permissions and scopes

The notes are right on the principle - **reuse FreeITSM's permissions, never a second set for MCP, and a scope must never widen what the person may do.** Both checks pass or nothing is shown. That is already how the MCP server works for keys, and a token becomes the same thing a key is.

**Where I disagree with the notes: no write scopes, and no admin scope.** The notes suggest `itsm:incidents:write`, `itsm:assets:write`, `itsm:admin`. The MCP server is read-only by decision, for a reason OAuth does not change: an AI reading a ticket written by an outsider can be talked into acting on it. Signing in with OAuth makes it *more* likely an assistant runs unattended, not less. Writes, if ever, are their own design.

So the scopes are **the ticks an MCP key already has**, offered on the consent screen in plain words:

| Scope | Means | Same as the key tick |
|---|---|---|
| `mcp` | Use the MCP tools as yourself (the base) | `mcp.read` |
| `mcp.ticket_subjects` | Ticket subjects in answers | ticket text: subjects |
| `mcp.ticket_text` | Ticket messages and notes in answers (implies subjects - the spec requires scope hierarchies to be honoured) | ticket text: messages |
| `mcp.people` | People's contact details | people details |

An administrator chooses which of these may be granted at all (default: `mcp` and `mcp.ticket_subjects`, matching the cautious end of today's key ticks). A tool needing a scope the token lacks answers `403 insufficient_scope` naming every scope it needs in one challenge, as the spec says, so the app can ask the person for more.

## Which apps may connect

The 2026-07-28 MCP revision **deprecates dynamic client registration (DCR)** and makes **Client ID Metadata Documents (CIMD)** the way an app identifies itself: its `client_id` is an HTTPS address that serves a small JSON document with its name and return addresses. No registration call, nothing stored per app.

- **CIMD** - supported. FreeITSM fetches the document, checks the `client_id` matches the address exactly, and only ever sends the person back to a return address listed in it.
- **Pre-registered apps** - an administrator can add an app by hand (name, return addresses) for anything that does not use CIMD.
- **DCR** - **not built** (where I'd push back on the notes, which call it worth considering): deprecated by the spec, and the classic way an open sign-in server gets abused. Added only if a client we need cannot do either of the above.
- **Policy** (setting): *Any app that identifies itself* (default - the consent screen is the gate) or *Only apps I have approved* (a list, for organisations that want it).

**Fetching an app's document is a request from your server to an address someone else chose**, so it is fenced: HTTPS only, no redirects, public addresses only (no `localhost`, private or link-local ranges unless an administrator allows them), a 5-second timeout, 64 KB at most, cached as its headers say (at most a day). The spec leaves these to the implementer; these are the house rules for outbound fetches.

## Tokens

- **Opaque random tokens, stored hashed** - like API keys today, not JWTs. One server issues and checks them, so there is nothing to gain from self-contained tokens, and revoking is instant.
- Every token is bound to **this MCP address** as its audience (RFC 8707); a token for anything else is refused.
- **Access token: 1 hour. Refresh token: 30 days, replaced on every use** (rotation is a MUST for public clients). A refresh token used twice means it was copied: the whole chain is revoked and the person is told.
- PKCE with `S256` only; the `iss` parameter on every response (RFC 9207, a SHOULD now and expected to become a MUST); short authorization codes (60 seconds, single use).
- Lifetimes are settings, with these defaults.

## Audit and safety

- Every call is in **System → API → Activity** with the person **and the app**, as key calls are now; the existing threat protection (refusals counted, keys locked) applies to tokens too.
- Connecting, refreshing, revoking and refused sign-ins are in the system log.
- A new connection can notify the person by email ("Claude was connected to your FreeITSM account") - setting, on by default.
- The notes' caution on destructive operations stands, and is met by having none.

## Before any of this: the 2026-07-28 MCP protocol (stage 0)

Checking the current spec showed the **2026-07-28 revision changes the transport itself**, not just sign-in: the `initialize` handshake and `Mcp-Session-Id` are retired, every request carries its protocol version, client and capabilities in `_meta`, and Streamable HTTP requests carry new `Mcp-Method` / `Mcp-Name` headers. FreeITSM speaks 2025-06-18. Clients will move whether or not we add OAuth, so the server has to speak **both** - that comes first, and is worth doing even if OAuth waited.

## Stages

The notes' seven stages put "integration with existing permissions" fifth. It has to be there from the first line - a token that is not yet tied to the person's permissions is a token that can see too much. So, three stages, each releasable:

| Stage | What | Size |
|---|---|---|
| 0 | MCP protocol 2026-07-28 alongside 2025-06-18 | M |
| 1 | Sign-in: protected-resource and server metadata, the sign-in and consent screens (through the existing login and SSO), pre-registered apps, tokens with rotation and revoking, scopes as the key ticks, Connected apps, System → API settings, audit - all behind the switch, off | L |
| 2 | CIMD (apps identify themselves), with the fenced fetch and the *any app / only approved apps* policy | M |
| later | An outside authorization server (Entra, Okta, Keycloak issuing the tokens) - only if an organisation needs it. The token check is one function, so stage 1 leaves room for it. As far as I know Entra does not support the registration MCP clients expect, which is why this is not the default; to be confirmed against Microsoft's and Okta's documentation before it is designed. | - |

## Not included

- Write tools or an admin scope (see Permissions).
- DCR (see Which apps).
- A STDIO server - FreeITSM's is HTTP; STDIO clients keep using a key from their environment, as the notes say.
- OAuth for the REST API in general - MCP first; the same token server could serve REST later.

## Questions for Ed

1. **Switched off until an administrator turns it on** (recommended), or on by default where the install is HTTPS? *Closest to ITIL: off - information security management favours explicit enablement of a new access path.*
2. **Who may connect:** everyone who can sign in to FreeITSM as an analyst (recommended, since a token can never see more than the person can), or only people given a new permission *Connect AI apps to FreeITSM*? **Answered: the permission.**
3. **Which apps by default:** *any app that identifies itself*, with the consent screen as the gate (recommended), or *only apps I have approved*? *Closest to ITIL: only approved - but it makes every new app a request to the administrator.*
4. **Scopes:** agree there are no write scopes, and that the scopes are the existing key ticks?
5. **Stage 0 first** (the new protocol), even before sign-in?
6. **Email on a new connection** on by default?

## Built, and where it differs

Built 12 December 2026 for 6.6.0, stages 1 and 2 together. Where the build differs from the text above, and why:

| Above | Built | Why |
|---|---|---|
| Scopes `mcp`, `mcp.ticket_subjects`, `mcp.ticket_text`, `mcp.people`; default `mcp` + `mcp.ticket_subjects` | `mcp` -> `read`, `mcp.ticket_text` -> `ticket_text`, `mcp.ticket_messages` -> `ticket_messages`, `mcp.people` -> `people_details`; default **`mcp` only** | Q4 says the scopes *are* the key ticks. A key has no "subjects" tick - subjects come with `read` - and it has two ticket ticks (text, messages), so the scopes follow the real ticks. The cautious end of today's ticks is `read` alone. |
| A tool needing a missing scope answers `403 insufficient_scope` | The tool is **not offered** (`tools/list`), exactly as for a key without the tick | One gate for keys and tokens (`mcpToolAllowed()`); asking for more is a new sign-in with the scope ticked. |
| *Connect AI apps to FreeITSM* in System -> Roles | `reporting.mcp_connect`, listed under **Reporting** | MCP belongs to no one module and Reporting holds FreeITSM's AI (AI tools, Ask AI). Sensitive, given to nobody by default. |
| Stage 1 then stage 2 | One build | CIMD is how real AI apps identify themselves; stage 1 alone would have worked only with apps added by hand. |
| The sign-in screen | `oauth/authorize.php` - a page, not under `api/` | It needs the analyst's session and the normal login (with SSO) to send them back to it; `api/oauth/` holds only the cookie-less endpoints (token, revoke, metadata). |

Code: `includes/mcp_oauth.php` (everything), `api/oauth/*`, `oauth/authorize.php`, the token check in `api/mcp/index.php`. Tests: `tests/mcp-oauth.php` (31 checks over HTTP).

## Security review (12 December 2026)

Before 6.6.0 I had the build checked against independent advice built on RFC 9700 (OAuth 2.0 Security Best Current Practice) and the MCP authorization spec - 15 controls plus state, HTTPS and key management. Where it stood, and what changed the same evening:

| Control | Before the review | After |
|---|---|---|
| 1-2 Random, hashed, opaque tokens | 32 bytes from `random_bytes()`, SHA-256 hashes only, shown once | - |
| 3 Short-lived access tokens | 60 minutes by default | **15 minutes** by default (a setting) |
| 4 Refresh rotation, reuse ends the family | Built | - |
| 5 Audience bound to this install | Resource stored and checked on every request | Tested: another install's address is refused |
| 6-7 Strict PKCE S256, single-use 60 s codes, atomic claim | Built | Tested: expired code, missing verifier, two swaps at once |
| 8 Exact return-address match | Exact, but an app's own document was not held to the scheme rule | **One rule** for both (`mcpOAuthRedirectOk()`) |
| 9 Least privilege, never widened on refresh | Read-only, no write or admin scopes; refresh only narrows | Tested |
| 10 Immediate revocation | End, delete, RFC 7009, inactive or permission removed | **A password change or reset ends connections**; an administrator's reset ends all of them |
| 11 Client control | Approve under *only approved*; Delete undone by an app identifying itself again | **Block**, under every policy |
| 12 Rate limits, flooding | None; the token endpoint fetched and saved unknown apps without sign-in | **Never fetches there**; guesses count towards the **address ban API keys already had** (one ban for the API, MCP and sign-in) |
| 13 Storage | Prepared statements, unique hashes, UTC, no tokens in logs or the API | - |
| 14 Audit | Connections, reuse, revokes, apps, settings | **Failed requests logged**, and the **address** on every row |
| 15 Race conditions | Atomic claims for codes and refresh tokens | Tested with two requests at once |
| A `state` | Returned untouched (the app's own); the Allow form has its own CSRF token | - |
| B HTTPS | Cannot be switched on without it; a token over plain HTTP fails the audience check | - |
| C JWT key management | Not applicable - opaque tokens, as the advice prefers | - |

**Decided (Ed, 12 Dec 2026):** make all eight changes before 6.6.0, and reuse the existing IP ban rather than build a second one. **Counted towards the ban: guesses only** - an unknown code, token or app, a wrong verifier, a reused refresh token. An expired genuine token is not counted: apps meet those every 15 minutes, and many people's apps share one provider's addresses, so counting them would ban the provider. **Still advised:** an independent penetration test before calling sign-in production-ready; it ships off by default.

## Decisions

| Date | Decision | By |
|---|---|---|
| 9 Dec 2026 | FreeITSM issues the tokens; Entra / Okta / Keycloak / LDAP / local do the signing-in through the existing login and SSO. An outside authorization server only later, if needed | Ed (after discussing Entra and Okta) |
| 9 Dec 2026 | Design first; build after 6.4.0 ships | Ed |
| 12 Dec 2026 | Q1: **off until an administrator switches it on** (System -> API), on every install | Ed |
| 12 Dec 2026 | Q2: **only people given a new permission**, *Connect AI apps to FreeITSM* (System -> Roles) - least privilege, not every analyst | Ed |
| 12 Dec 2026 | Q3: **any app that identifies itself**, the consent screen as the gate; *only apps I have approved* stays a setting | Ed |
| 12 Dec 2026 | Q4: **read-only; the scopes are the existing MCP key ticks** - no write or admin scopes; writes, if ever, get their own design | Ed |
| 12 Dec 2026 | Q5: **stage 0 first** - the 2026-07-28 protocol alongside 2025-06-18 - before sign-in | Ed |
| 12 Dec 2026 | Q6: **an email on a new connection, on by default** (a setting) | Ed |
| 12 Dec 2026 | Stages 1 and 2 built together for 6.6.0, the same evening ("let's try and do mcp oauth all tonight") | Ed |
| 12 Dec 2026 | All eight fixes from the RFC 9700 review before 6.6.0, with the existing IP ban reused ([Security review](#security-review-12-december-2026)) | Ed |

## Sources

- [MCP specification 2026-07-28 - Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) and [Client registration](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration)
- [The 2026-07-28 specification - MCP blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- [MCP specification 2025-11-25 - Authorization](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) (where CIMD was first recommended)

## Related

- [MCP Server](MCP-Server) · [MCP expansion - design](MCP-Expansion-Design) · [How AI fits together](How-AI-Fits-Together) · [REST API](REST-API)
