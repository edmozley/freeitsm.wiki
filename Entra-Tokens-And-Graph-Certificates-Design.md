# Entra tokens on the REST API, and certificates for Graph - design

**Status: PROPOSAL** (22 December 2026). Nothing is built. [Enterprise readiness roadmap](Enterprise-Readiness-Roadmap), phase 1, item 10. Questions at the end.

---

## The need

Microsoft-centred organisations have two security rules FreeITSM does not meet yet:

1. **No long-lived shared secrets between systems.** Their own automation (Logic Apps, Azure Functions, PowerShell runbooks) signs in as an **Entra app** and calls other systems with the token Entra issues - not with a key pasted into a script. Today the FreeITSM REST API only accepts its own API keys.
2. **Certificates, not client secrets, for app registrations.** Many tenants forbid client secrets (they leak, and they are often set to never expire). Today every FreeITSM connection to Microsoft Graph uses a client secret.

## What exists today

- **REST API** (`api/v1/`): `apiAuthenticate()` in `api/v1/lib/auth.php` takes `Authorization: Bearer <key>`, matches the key's SHA-256 in `api_keys`, and applies everything that hangs off the key - its permissions, the analyst it acts as, its companies, its expiry, where and when it may be used (#287), its rate limit. The MCP server separately supports OAuth sign-in for people.
- **Graph**: each integration gets its own app token with a client secret - **at least six copies of the same request**: calendar sync (`MicrosoftCalendarProvider`), Intune (`includes/intune.php`), Entra directory sync (`entra_sync.php`), Access (`access_entra.php`), Teams messaging (`TeamsProvider`), and mailboxes (`mailbox_graph.php`, `template_email.php`). Secrets are encrypted at rest.
- The [Microsoft Entra ID](Microsoft-Entra-ID) page notes these integrations have been tested against real tenants for some features; this work needs a real tenant to prove (see *Testing*).

## The shape

### Part 1 - one way to get a Microsoft app token

A single helper, `msAppToken($tenantId, $clientId, $credential, $scope)`, used by every Graph integration instead of its own copy. It caches tokens until shortly before they expire, logs failures through the existing channels, and accepts **either** credential:

- a **client secret** (today's behaviour), or
- a **certificate**: FreeITSM signs a short-lived assertion with the certificate's private key (RS256, with the certificate's thumbprint) and Entra exchanges it for a token. The secret never leaves the server and nothing long-lived is sent.

Each integration's settings gain **Credential: Client secret / Certificate**. For a certificate the administrator either **uploads** a PFX or PEM (stored encrypted, like secrets today), or FreeITSM **generates** a key pair and offers the public certificate to download and upload to the app registration - the private key never leaves the server. The settings show the certificate's thumbprint and **expiry date**, and an expiring certificate is reported like an expiring secret.

### Part 2 - Entra tokens on the REST API

An **API client** in System -> API can be backed by an Entra app instead of a key:

| Field | Example |
|---|---|
| Entra tenant | contoso.onmicrosoft.com (tenant id) |
| Application (client) id | the calling app's id |
| Everything else | as an API key today: permissions, the analyst it acts as, companies, expiry, where and when, rate limit |

FreeITSM is registered once in Entra as an API (an **Application ID URI** such as `api://freeitsm.contoso.com`, set in System -> API). The caller asks Entra for a token for that URI with client credentials and sends `Authorization: Bearer <token>`. FreeITSM then:

1. Tells a token from a key by its shape (a JWT has three dot-separated parts).
2. Checks the signature against Entra's published signing keys for that tenant (fetched from Microsoft and cached; the only outbound call, and only when this is configured).
3. Checks the issuer is the configured tenant, the audience is FreeITSM's Application ID URI, it has not expired, and the caller's app id (`azp` / `appid`) matches an active API client.
4. From there on, the request is handled exactly as if that client's key had been sent - same permissions, same company scope, same logging, same rate limits. Nothing downstream knows the difference.

Optionally (a setting per client) an **app role** in the token can be required as well, so the Entra administrator can revoke access from Entra alone.

### Settings

| Setting | Where | Default |
|---|---|---|
| Credential per Graph integration | each integration's settings | Client secret (as today) |
| Application ID URI for the REST API | System -> API | not set - tokens not accepted |
| API client backed by an Entra app | System -> API -> each client | key (as today) |
| Require an app role | per Entra-backed client | off |

### What changes for existing installs

Nothing. Secrets keep working; tokens are refused until an Application ID URI is set.

## Testing

Unit tests can cover the token checks with keys generated in the test (a fake issuer, a wrong audience, an expired token, a wrong app id, a bad signature) and the certificate assertion's format. **A real tenant is still needed** to prove each integration with a certificate and a real Entra-issued token. The build ships with a step-by-step test plan (register the app, add the certificate, call the API from PowerShell) for whoever has a tenant to run.

## The build, in stages

1. `msAppToken()` with client secrets; every integration moved onto it (no change in behaviour) - tests that each still builds the same request.
2. Certificates: upload or generate, the assertion, thumbprint and expiry shown, expiry warnings.
3. Entra-backed API clients and the token checks.

## Not in this

- Managed identities (they only exist for code running inside Azure).
- Signing people in to the REST API with Entra (people use the screens or the MCP server's OAuth).
- Other identity providers' tokens - the same pattern could follow once this one is proven.

## Questions

1. **Order.** Part 1 (certificates for Graph) removes secrets FreeITSM already holds; part 2 (tokens on the API) removes keys other systems hold. Which first? (My recommendation: part 1 - it tidies six copies of the same code as well.)
2. **A real tenant.** Is there a Microsoft 365 test tenant this can be proved against before release, or should it ship marked "not yet proved against a live tenant", as Azure OpenAI was?

## Decisions

| Date | Decision | Options | Chosen | Why | Who |
|---|---|---|---|---|---|
| 22 Dec 2026 | Token requests | each integration its own / **one shared helper** | shared | six copies today; a certificate would otherwise mean six changes | me |
| 22 Dec 2026 | What an Entra-backed client may do | its own rules / **exactly what an API key may do** | same | one permission model; nothing downstream changes | me |
| 22 Dec 2026 | Generated certificates | upload only / **upload or generate** | both | generating means the private key never leaves the server | me |
