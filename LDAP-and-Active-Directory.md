# LDAP & Active Directory

FreeITSM can check people's passwords against your existing directory — Active Directory, OpenLDAP, FreeIPA, 389 Directory Server, or anything else that speaks LDAP. Staff sign in with the username and password they already use everywhere else, and you stop hand-creating an account for every new starter.

Requested in [issue #47](https://github.com/edmozley/freeitsm/issues/47).

> **This is not single sign-on.** With [SSO](Single-Sign-On) the browser bounces to your identity provider and back, and you get one shared session across applications. With LDAP, people type their directory password into FreeITSM's *own* login form and we check it with the directory. Both are configured in the same place — **System → Authentication** — because both answer "how do people sign in", but they behave differently. If your directory is already fronted by Entra ID or Keycloak, prefer SSO.

---

## Why you'd want it

| Without a directory | With a directory |
|---|---|
| You create a FreeITSM account for every new starter | They appear automatically on first sign-in |
| Another password for people to forget | The password they already use |
| A leaver keeps working until someone remembers to disable them here | Disabled in the directory = locked out here, immediately |
| Access is whatever you set by hand | Access follows your existing groups |

---

## How it works

Someone types `r.patel`, not their full directory path, so FreeITSM does this on every sign-in:

1. **Connect** to your directory and bind as a **read-only service account**, so it's allowed to look people up.
2. **Search** for the person to find their full DN (their entry's path in the tree).
3. **Bind as that person** with the password they typed. If the directory accepts the bind, the password was right.
4. **Read their groups** to decide what — if anything — they're allowed to be.

That's why the setup form asks for a server, a service account and a base DN: they're the ingredients for those steps.

FreeITSM never reads, compares or stores anyone's directory password. It never needs write access to your directory.

---

## Setting one up

**System → Authentication → + Add**, then set **Type** to *LDAP / Active Directory*.

Pick the **Active Directory** or **OpenLDAP** preset first — it fills in the search filter and attribute names for that flavour of directory, leaving you four things to supply:

- **Server** — a domain controller's hostname or IP, e.g. `dc1.example.local`.
- **Service account** — a read-only lookup account. AD accepts `svc-freeitsm@example.local`; OpenLDAP wants a full DN like `cn=svc-freeitsm,dc=example,dc=com`.
- **Base DN** — where to search from, e.g. `DC=example,DC=local`, or narrow it to `OU=Staff,DC=example,DC=local`.
- **Encryption** — see below.

Then use **Test** before saving. Leave the test user blank to check the service account can connect and read; fill one in to run a real sign-in and see exactly which name, email and groups come back. It's the fastest way to catch a wrong attribute name or a too-narrow base DN.

### Encryption

> ⚠️ With encryption set to **None**, people's passwords cross your network in the clear on every sign-in. Use **STARTTLS** or **LDAPS** in production.
>
> Many Active Directory servers refuse password binds over unencrypted LDAP anyway. If plain LDAP fails with an error mentioning *strong authentication*, that's why — switch to LDAPS.

### Requirements

The PHP `ldap` extension must be enabled (`extension=ldap` in `php.ini`, then restart the web server). Some setups have two php.ini files — one for the web server, one for the CLI — and both need it. The Authentication page tells you plainly if it's missing.

---

## Controlling access by group

Auto-create is the point of connecting a directory — but on its own it means **everyone your directory recognises becomes an analyst**. Point that at a 500-person company and you get 500 analysts. Groups are what stop that.

| Setting | Effect |
|---|---|
| **Analyst group** | Members get an analyst account and can use the main FreeITSM login |
| **Self-service user group** | Members get a self-service account — they can raise and track their own tickets, but cannot sign in as an analyst |
| In **neither** group | Cannot sign in at all, even with a correct password |
| **Both blank** | No gate — anyone the directory recognises becomes an analyst. Fine for a small single-team install; risky anywhere else |

Type either the group's plain name (`ITSM-Analysts`) or its full DN. Case doesn't matter.

**Nested groups work on Active Directory.** If your analyst group contains other groups rather than people directly, members of those inner groups still get in — the AD preset uses AD's chain-matching rule to walk the nesting. OpenLDAP has no equivalent, so there you must name a group that directly contains the people.

**It fails safely.** If FreeITSM can't read your groups, nobody is let in by accident: an unreadable group list denies access rather than granting it. So if *everyone* is suddenly refused, suspect the group settings rather than people's passwords.

---

## What happens on first sign-in

With **Auto-create users on first login (JIT)** on, someone in the analyst group who has never signed in before gets an analyst account built from their directory entry:

- **Username** from their directory username (deduplicated if it's taken).
- **Full name** and **email** from their directory entry.
- **No usable local password** — they sign in via the directory, so a random unusable hash is stored.
- **Module access** from *Default module access for auto-created users*. Leave it blank and they get every module; set it (e.g. `tickets, knowledge`) so auto-created people aren't handed the keys.

The account is linked to the person's **immutable directory ID** (`objectGUID` on AD, `entryUUID` on OpenLDAP), not their name or DN — so renaming them, or moving them between OUs, doesn't orphan or duplicate their account.

### Staff with no email address

Plenty of businesses never give warehouse, shop-floor or shift staff a mailbox. **They can use FreeITSM anyway** — as analysts (#872) and, since #902, **in the self-service portal**.

They sign in with the **username their directory knows them by** rather than an address. Everything else follows:

| | What happens |
|---|---|
| **Signing in** | The same box takes an email *or* a username. Nothing to configure |
| **Their company** | Comes from **the directory they signed in against**. With no address there is no domain to derive it from, so a company-owned directory vouches for its people |
| **Raising tickets** | Works normally. The message simply carries no sender address |
| **How analysts see them** | By **name** — and they are searchable by their sign-in name |
| **Replying to them** | FreeITSM says there is no mailbox and suggests **sharing a note**, which they read in the portal |
| **Notifications** | Not sent — there is nowhere to send them. They check the portal |

> ⚠️ **On a MULTI-COMPANY install**, someone signing in with a bare username can only be matched against a directory shared by all companies — a username on its own doesn't say which company they belong to. A company-owned directory needs its people to have addresses. Single-company installs are unaffected.

There is no need to invent a fake address like `w.noemail@example.local`. That was considered and rejected: a fake address is indistinguishable from a real one, so an analyst would reply to it and the reply would bounce into nowhere. FreeITSM records that there is no address, and says so.

---

## Interaction with local accounts and SSO

- **Local accounts keep working.** Existing username/password analysts are unaffected.
- **Local password expiry never applies** to directory-backed accounts — there's no local password to expire.
- **MFA still works.** Unlike SSO (where your IdP handles it), a directory-backed analyst can still have FreeITSM's TOTP on top. The directory checks the password, FreeITSM checks the second factor.
- **Once assigned to a provider, the local password door closes.** An analyst assigned to a directory can only get in via that directory; assigned to an SSO provider, they must use the SSO button. Their old password hash stops being accepted.
- **Break-glass is unchanged** — see [SSO § break-glass](Single-Sign-On). Keep one local admin.

---

## Troubleshooting

**"No such object", but the user definitely exists.**
Nearly always the service account's *permissions*, not a missing user — most directories report a subtree they aren't allowed to read as though it doesn't exist. Check the base DN, then check the service account can read it. OpenLDAP denies reads by default until you grant them.

**Everyone is refused, even with the right password.**
Check *Access by group*. If a group is named and nobody matches it, everyone is denied by design. Test shows the groups it found and the access it worked out.

**One person is refused, everyone else is fine.**
Are they in the right group? An Active Directory *admins* group is not automatically your analyst group — name whichever group actually holds your service desk staff.

**"The account is disabled."**
They're disabled in the directory. That's the directory refusing the bind, and it's working as intended.

**Signs in, but the account has no name or email.**
The attribute names don't match your directory. Run Test with that person and compare what comes back.

**Anything mentioning strong authentication.**
Your directory requires an encrypted connection. Switch Encryption to LDAPS or STARTTLS.

---

## See also

- [Setting up OpenLDAP & Samba AD in Docker](Setting-up-LDAP-with-Docker) — try this without touching your real directory
- [LDAP — Developer Guide](LDAP-Developer-Guide) — how it's built, the schema, the guards, and the Docker test rigs
- [Single Sign-On (SSO)](Single-Sign-On) — the OIDC half of System → Authentication
- [Admin Access Control](Admin-Access-Control) — who can reach System at all
