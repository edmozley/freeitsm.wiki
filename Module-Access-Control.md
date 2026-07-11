# Module Access Control

How FreeITSM decides which **modules** an analyst may use — granted to **individual analysts and to teams**, resolved together under a configurable most/least-permissive policy, and **enforced server-side** (not merely hidden in the launcher). Companion to **[Admin Access Control](Admin-Access-Control)**, which governs the one special case (the System module, gated separately by `is_admin`).

Requested in **[issue #30](https://github.com/edmozley/freeitsm/issues/30)**. Rolled out in phases — the data model and resolver first, then the management UI, then the per-module enforcement sweep (the security payoff).

---

## The idea in one line

Module access works **exactly like company access** ([multi-tenancy](Multi-Tenancy)): individual grants + team grants + an "all" flag, combined at a single choke-point. If you understand how an analyst gets access to a *company*, you already understand how they get access to a *module* — same shape, same union logic, one extra twist (the most/least toggle).

## The model

Each analyst's access is computed from a few sources, each of which contributes a **set of module keys**:

| Source | Contributes |
|---|---|
| The analyst | `can_access_all_modules = 1` → **all modules**; else the rows in `analyst_modules` |
| Each team they belong to | `can_access_all_modules = 1` → **all modules**; else the rows in `team_modules` |

The tables mirror company access precisely:

| Company access | Module access |
|---|---|
| `analysts.can_access_all_tenants` | `analysts.can_access_all_modules` (default 1) |
| `analyst_tenant_access` | `analyst_modules` |
| `teams.can_access_all_tenants` | `teams.can_access_all_modules` (default 1) |
| `team_tenant_access` | `team_modules` |

The two **`can_access_all_modules` flags** replace the old fragile rule where *"an analyst with no rows means full access"*. Access is now explicit — an **all** flag, or a specific set — which is what makes multi-source resolution and the strict mode below well-defined. Defaults of `1` mean *"unrestricted until someone restricts you"*.

> The **System** module is **not** part of this — it's governed by the administrator flag (`is_admin`), see [Admin Access Control](Admin-Access-Control). The resolver excludes it entirely.

## Combining the sources — the most/least policy

A single site-wide setting, **`module_permission_mode`** (default **`most`**), decides how the sources combine.

### `most` — permissive (union) · the default

An analyst can use a module if **any** source grants it — their own access, or **any** team they're in. This equals the historical behaviour and the company-access model.

### `least` — strict (intersection)

An analyst can use a module **only if their own access _and every team they belong to_ grant it.**

Worked examples — analyst in teams **A** and **B**:

| Own grant | Team A | Team B | `most` result | `least` result |
|---|---|---|---|---|
| Tickets | Tickets, Assets | Tickets | Tickets, Assets | **Tickets** |
| all | Tickets | Tickets, Assets | all | **Tickets** |
| Tickets, Assets | all | all | all | Tickets, Assets |
| Tickets | *(none)* | all | Tickets | **nothing** |

> [!WARNING]
> **The strict-mode foot-gun.** Under `least`, a team with **no modules granted** removes **all** access from its members — even modules they were granted individually (the last row above). Granting a module to a person will *not* give them access if any of their teams lacks it. This is intentional and powerful, but surprising — so the management screen shows a **prominent, persistent explainer** whenever strict mode is on, and the [effective-access tool](#effective-access-the-why) is the way to see what anyone can actually reach. (Teams default to granting **no** modules — the same conservative default as team *company* access — because under the default `most` mode a team defaulting to *all* would instead silently hand every member every module. Under `least`, that same "empty team" is the lock-out case, which is why the strict-mode explainer and a save-time "this would leave someone with zero modules" warning matter.)

## Resolution is one choke-point

All of the above lives in a single function, `getAnalystAllowedModules($conn, $analystId)`, which returns the effective module list (or `null` for "all"). It caches per request. Every place that needs "can this analyst use module X?" goes through it — the launcher, the landing page, and (the important part) the server-side guards below. One place to reason about, one place to get right.

## Enforcement is server-side

Historically, module access only decided which cards appeared in the launcher and on the landing page — which meant a "restricted" analyst could simply type the module's URL and walk in. That is **not** access control. So enforcement is real:

- A helper `analystCanAccessModule()` and page/JSON guards (`requireModuleAccess()` / `requireModuleAccessJson()`) mirror the admin gate from [Admin Access Control](Admin-Access-Control).
- **Every module's pages and write-APIs** carry the guard — a denied analyst gets redirected (pages) or a `403` (APIs), not the module.
- As with the admin sweep, **shared read endpoints that other modules or the login page depend on are deliberately not gated** — guarding those would break normal flows. Each module gets the same "guard the mutations, not the shared reads" judgement.

This per-module sweep is the largest part of the work and is rolled out (and verified) module by module.

## The management screen

Under **System → Modules** (admins only):

- **Modules as rows** (a small, fixed axis), with two columns — **Teams with access** and **Analysts with access** — shown as pills, with a **"+N more"** chip that opens a modal to view and edit the full set (add/remove teams and analysts, or flip a module to all-access).
- **The mode toggle** (`most` / `least`) with the persistent strict-mode explainer described above, and a confirm-with-impact prompt when switching.

## Effective access — the "why"

Pick an analyst and get a table of **every module** with a ✅/❌ and a **reason chain**:

- ✅ *Granted directly*
- ✅ *Granted via team "Service Desk"*
- ❌ *Not granted — no individual or team access*
- ❌ *Granted individually, but overridden — you're in "Contractors", which lacks it, and mode is strict (least-permissive)*

Once access can come from several places and be cancelled by a strict-mode conflict, "why can/can't X see module Y?" is genuinely hard to eyeball — so this tool is essential, not a nicety. It's the same *show-your-working* philosophy as the email-routing test, and it doubles as the verification harness for the whole feature.

## Safe upgrade

- On the upgrade that adds `can_access_all_modules`, existing analysts are **grandfathered**: everyone keeps exactly what they had. Analysts who were *unrestricted* stay all-access (the column defaults to `1`); analysts who were *restricted* (had `analyst_modules` rows) get `can_access_all_modules = 0` and keep those rows. Teams start with **no** module grants (default `0`) — which, under the default `most` mode, changes nothing (a team grants access, it never removes it), so members keep exactly the access they had until an admin deliberately grants modules to a team.
- The mode defaults to **`most`**, so an upgrade never silently tightens anyone.
- Because System is gated separately by `is_admin`, an administrator can always reach **System → Modules** to fix a misconfiguration — the built-in safety net against locking people (or yourself) out.

---

## Related pages

- **[Admin Access Control](Admin-Access-Control)** — the `is_admin` System gate + the guard pattern this reuses
- **[Multi-Tenancy](Multi-Tenancy)** — the company-access model this mirrors
- **[Security](Security)**
- **[Issue #30](https://github.com/edmozley/freeitsm/issues/30)**
