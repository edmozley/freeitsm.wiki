# SAML 2.0 and SCIM - design

**Status: PROPOSAL** (22 December 2026). Nothing is built. [Enterprise readiness roadmap](Enterprise-Readiness-Roadmap), phase 2. Questions at the end.

---

## The need

Two standards enterprises' identity teams ask for by name:

- **SAML 2.0** - sign-in. Many identity providers (ADFS, Okta, PingFederate, OneLogin, Shibboleth, older Entra setups) are configured around SAML, and some organisations only allow SAML for new applications.
- **SCIM 2.0** - provisioning. The identity provider **pushes** people to the application: created when they join, changed when they change, switched off the moment they leave - without the application having to ask.

## What exists today

- **Single sign-on with OpenID Connect** ([Single Sign-On](Single-Sign-On)): providers driven by discovery, Authorization Code with PKCE, ID tokens checked with the vendored `firebase/php-jwt` (never hand-rolled), sign-up on first sign-in, **groups mapped to teams and access**, break-glass local login, portal SSO, and routing by company for MSPs. Entra ID, Google, Okta and others already work this way.
- **LDAP / Active Directory sign-in**.
- **Directory sync** ([Directory Sync](Directory-Sync), [Entra directory sync](Entra-Directory-Sync-Developer-Guide)): FreeITSM **pulls** people from AD or Entra on a schedule - create, update, deactivate.

What is missing: SAML as a protocol, and a way for an identity provider to **push** changes.

## Part 1 - SAML 2.0 sign-in

### The shape

SAML becomes a second **protocol** for the existing SSO providers, not a second SSO system. A provider is *OpenID Connect* or *SAML 2.0*; everything after the identity is known - matching to an analyst or portal user, sign-up on first sign-in, group to team mappings, company routing, break-glass, the sign-in log - is shared and unchanged.

For a SAML provider the administrator gives **either** the provider's metadata URL **or** its metadata XML (entity id, sign-in URL, signing certificate). FreeITSM shows its own **metadata** to give back: entity id, the assertion consumer URL, and (optionally) its own signing certificate for signed requests.

| Setting | Choices | Default |
|---|---|---|
| Name ID / email attribute | from the provider's attributes | `NameID` if it is an email, else `email` |
| Display name, groups attributes | picked from the attributes seen on the last sign-in | common names (`displayName`, `groups`, `http://schemas.microsoft.com/ws/2008/06/identity/claims/groups`) |
| Sign the request | yes / no | no |
| Require encrypted assertions | yes / no | no |
| Single logout | yes / no | no |

### Safety

SAML has a history of serious flaws in home-made code (XML signature wrapping, comments in names, unsigned assertions accepted). So:

- **A maintained, vendored SAML library** does the XML and signature work, as php-jwt does for OIDC. Never hand-rolled.
- Signed **assertions or responses required**; unsigned refused. Audience, recipient, time window and `InResponseTo` (against the request FreeITSM sent) all checked; each assertion id used once.
- Tests with real-shaped bad responses (wrapped signature, wrong audience, replay, expired) that must all be refused.

## Part 2 - SCIM 2.0 provisioning

### The shape

A **SCIM connection** (System -> Directory or System -> SSO) gives the identity provider an endpoint and a token:

- `https://<freeitsm>/scim/v2/` - the standard `Users` and `Groups` resources, `ServiceProviderConfig`, `Schemas`, `ResourceTypes`, filtering by `userName eq "..."`, `PATCH` - what Entra, Okta and OneLogin send.
- A **bearer token** for that connection, shown once, stored hashed - the same handling as an API key (expiry, where it may be used from, its own log).

Each connection says **who it provisions**:

| Choice | Creates | Groups become |
|---|---|---|
| Analysts | analyst accounts | team memberships (through the provider's existing group to team mappings) |
| People (portal users) | people records | not used (department and location come from attributes) |

What a push does:

- **Create** - a new analyst or person, or a match to an existing one by email (never a second record).
- **Update** - name, email, job title, department, manager, location, phone, from the mapped attributes.
- **Deactivate** - `active: false` deactivates (an analyst through the existing leaving process; a person cannot sign in). **Never deletes**: a `DELETE` from the provider is treated as deactivate, so tickets and history keep their person.

### One source per person

A person can be owned by **one** source: SCIM, Directory sync, or by hand. A person already managed by Directory sync is not changed by SCIM (and the other way round); the connection's log says so. This stops two systems overwriting each other.

## What changes for existing installs

Nothing: no SAML provider and no SCIM connection exist until an administrator adds one.

## The build, in stages

1. SAML sign-in for analysts (provider type, metadata in and out, the checks, shared mapping), tests.
2. SAML on the portal and MSP routing (the existing portal SSO paths).
3. SCIM for analysts (Users, Groups to teams, deactivate).
4. SCIM for people.

## Not in this

- Being a SAML **identity provider** for other applications.
- WS-Federation.
- Provisioning out of FreeITSM into other systems (Access already does that for its own services).

## Questions

1. **Which first?** SAML (sign-in) or SCIM (provisioning)? My recommendation: SAML - it is asked for more often, and Directory sync already covers much of what SCIM does, only by pulling.
2. **A third-party library** (a maintained SAML library, vendored like php-jwt) is the safe way to do SAML. Is adding one acceptable?

## Decisions

| Date | Decision | Options | Chosen | Why | Who |
|---|---|---|---|---|---|
| 22 Dec 2026 | SAML's place | a second SSO system / **a protocol of the existing providers** | protocol | mapping, teams, routing and break-glass are already built and tested | me |
| 22 Dec 2026 | SAML's XML and signatures | hand-written / **a maintained library** | library | the classic SAML flaws are in home-made code | me |
| 22 Dec 2026 | SCIM delete | delete / **deactivate** | deactivate | records keep their person, as when an analyst leaves | me |
| 22 Dec 2026 | Two sources for one person | last write wins / **one source per person** | one source | two systems overwriting each other is worse than either alone | me |
