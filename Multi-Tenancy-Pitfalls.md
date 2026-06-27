# Multi-tenancy: pitfalls & gotchas

> Part of the [Multi-tenancy](Multi-Tenancy) section. **Planned / in design.**

Multi-tenancy is powerful, but a few traps are worth knowing about. Most are handled *by design* — this page explains how.

## Replying in the wrong company's context
The single most dangerous mistake for staff: you're working "as" Acme, but you meant to reply to a Globex ticket. The defence is in the UI — the **active company is shown loudly at all times**, and cross-company search results are **badged** with their client. Always glance at the current-company indicator before replying.

## A ticket ended up under the wrong company
It happens — a shared mailbox mis-files something, or a client emails from a personal address. A misrouted ticket is **not** stuck: open it and use the **Company** picker in the reading-pane properties panel to move it to the right company. The move is access-gated (you must be able to access both the ticket and the destination company) and recorded in the ticket's audit trail. FreeITSM also shows a **soft warning** on a ticket when the requester's email domain points at a *different* company than the one it's filed under — *"Filed under X, but the requester looks like Y"* — with a one-click **Move to Y**. (All of this only appears once you have more than one company.)

## Mapping a free-email domain to a company
**Never** map `gmail.com`, `outlook.com`, `yahoo.com`, etc. to a company. Two different clients will both have users on those domains, so mapping one would wrongly pull *everyone* on Gmail into a single client. The app blocks this — public-email domains can't be registered. Instead, free-email senders go to **triage**, and if a particular person should always route to a company you map their **exact address** as a [specific sender](Multi-Tenancy-Email-Routing) (e.g. `jane@gmail.com` → Acme) — that one address, not the whole domain.

## Forgetting to set a client's domain up
If a client emails in before you've registered their domain, their message doesn't error or vanish — it lands in the **triage queue**, ready to be assigned (and the domain remembered for next time). See [Email Routing](Multi-Tenancy-Email-Routing).

## "Are settings shared or separate?" confusion
Some settings are **global** (mailbox connections, AI keys, the company list, staff), some are **per-company** (domains, SLAs, categories, branding). For config that could go either way — categories, SLAs, workflows — FreeITSM uses **global defaults with per-company overrides**, so you never have to flip a risky "global or per-company?" switch. See [Settings](Multi-Tenancy-Settings).

## Expecting separate databases per client
FreeITSM keeps all companies in **one database**, separated by a company tag on every record — *logical* isolation, not *physical*. This is deliberate and keeps the system lightweight. If a client contractually requires their data in a physically separate database, their own encryption keys, or a specific data-residency region, **FreeITSM is honestly not the right tool** — see [Scope](Multi-Tenancy-Scope).

## The same email address in two companies
Because a requester is a **single global person** (keyed by verified email), the same address is never split into two conflicting accounts — one person has one login, and their tickets are filed per company. See [Users & self-service](Multi-Tenancy-Users-and-Self-Service).

## For self-hosters: why the rollout is gradual
Multi-tenancy touches every module, and the biggest engineering risk is a single overlooked query leaking one client's data into another's view. That's why it's built **one module at a time, behind the scenes**, with every step kept backward-compatible and invisible until it's proven. You will never be asked to pull a half-finished state onto your live system — `main` stays stable throughout. See the [roadmap issue (#24)](https://github.com/edmozley/freeitsm/issues/24).
