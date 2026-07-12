# Roles & Permissions

How FreeITSM lets a **non-administrator manage one specific module's settings** — without handing them the whole System module. This is a second, finer layer of access control that sits *on top* of module access, so it's called **"Layer 2"**. Companion to **[Module Access Control](Module-Access-Control)** (Layer 1) and **[Admin Access Control](Admin-Access-Control)** (the `is_admin` System gate whose guard pattern this reuses).

Managed under **System → Roles** (administrators only). Developer guide for wiring a module in: **[Roles — Developer Guide](Roles-Developer-Guide)**.

---

## Two layers, composed

FreeITSM now answers two questions about a person and a module, not one:

| Question | Answered by | Page |
|---|---|---|
| **Can they use it?** | Module access — individual + team grants | [Module Access Control](Module-Access-Control) |
| **Can they administer it?** | A **Role** granting that module's settings capability | *this page* |

The two stack. Module access gets someone *into* the LMS to take their assigned courses; an **LMS Manager** role is what additionally lets them build and assign courses. One without the other is the normal case — most learners have the first and not the second.

> This is deliberately **not** an action-level permission system for everyday work. There is no tick-box for "reply to a ticket" or "take a course". Layer 2 governs the **settings / admin surface** of a module and nothing else — statuses, SLAs, workflow definitions, course management. The day-to-day job stays governed by module access.

## The model

A **capability** is an atomic permission, keyed `<module>.<action>` (e.g. `lms.manage`). A **role** is a named bundle of capabilities, assigned to **analysts and/or whole teams**. An analyst's effective capabilities are the **union** of the roles assigned to them directly and the roles assigned to any team they belong to — the same individual-plus-team, combined-at-one-choke-point shape as [module](Module-Access-Control) and company access.

| Table | Purpose |
|---|---|
| `rbac_roles` | A named role (`name`, `description`, `is_active`) |
| `rbac_role_capabilities` | The capability keys a role grants |
| `rbac_analyst_roles` | Roles assigned to an analyst |
| `rbac_team_roles` | Roles assigned to a team (every member inherits) |

The **valid capabilities live in code**, not the database — the registry `rbacCapabilities()` in `includes/rbac.php`. So the database can never hold a capability the app doesn't define, the System UI can render a labelled picker grouped by module, and retiring a capability in code retires it everywhere with no data migration.

## The two core rules

### Deny by default

With no role, a non-administrator has **no** access to any module's settings. This is the opposite of Layer 1's *"absence = everything"* default — and it's the right default *here*, because a settings screen is administration, not someone's job. Locking it down until you deliberately open it is the correct posture.

### System administrators bypass the whole layer

An analyst with `is_admin = 1` implicitly holds **every** capability. This is what makes deny-by-default **safe to switch on**:

- Every administrator — including the instance owner — keeps everything on upgrade. The tightening can never lock *you* out.
- The new control only ever *adds* reach for the **non-admins** you choose.

> [!NOTE]
> Because admins bypass Layer 2, you never assign roles to your administrators, and promoting an analyst to admin (on **System → Analysts**) gives them everything regardless of roles.

## Enforced server-side — page and API

Layer 1's original mistake was hiding launcher cards without enforcing, so a "restricted" analyst could type a URL and walk in. Layer 2 does not repeat it. Two guards mirror the admin gate:

| Guard | Use on | Denied non-admin gets |
|---|---|---|
| `requireCapability('<cap>')` | a settings **page** | `302` redirect to the launcher |
| `requireCapabilityJson('<cap>')` | a settings **write API** | `403 { success:false, … }` and `exit` |

Both are **authoritative** (they re-check the database, so a just-revoked analyst is stopped even on a stale session) and **fail closed**. A capability someone lacks can't be reached by URL or by direct API call.

## The management screen (System → Roles)

Administrators only. One page:

- **Add a role** — a name and description.
- **Edit a role** — tick its capabilities (grouped by module), and choose the analysts and teams that hold it, all saved as a unit. The list shows each role's capability count and how many analysts/teams it reaches.
- A role with **no capabilities** grants nothing; an **inactive** role grants nothing either, so you can switch one off without deleting it or un-assigning everyone.

## Safe upgrade

- **Nothing changes for administrators** — they bypass the layer, so the upgrade can't lock anyone out of administration.
- **Non-admins lose settings access they may incidentally have had.** Some module settings screens were, until a module is wired in, reachable by anyone with the module; once wired, a non-admin needs a role. That is the *intended* tightening, and it's called out in the changelog for each module. Operational access is untouched, so a non-admin can still do their actual job the moment the upgrade lands.

---

## The pilot: LMS

The **[LMS](LMS)** is the first module wired to a Layer 2 capability, **`lms.manage`**:

- Module access lets you *take* assigned courses (the **My Courses** page); the capability lets you *manage* — author, upload, run groups, assign, and see everyone's progress.
- A non-admin holding an `lms.manage` role is an **LMS Manager** — running the LMS without the run of System, which is exactly what the Roles system is for.

See **[LMS Authoring → The learner/manager split](LMS-Authoring#the-learnermanager-split)**.

Other modules' settings move behind their own `<module>.manage` capability over time — one module per change, lowest-risk first, with tickets and System last.

> On granularity: FreeITSM starts each module with a **single `manage` capability** and splits it finer (e.g. `lms.lesson.add`, `lms.assign`) only when a real role appears that should have one side but not the other. The key format is already hierarchical, so splitting later is additive — and holding the umbrella `manage` can be made to satisfy the finer checks (parent implies child). See the [Developer Guide](Roles-Developer-Guide#when-and-how-to-split-a-capability).

---

## Implementation phases

| Phase | Delivers | State |
|---|---|---|
| **1 — Foundation** | The four `rbac_*` tables, the capability registry, the resolver (`getAnalystCapabilities` / `analystHasCapability`), the `requireCapability` / `requireCapabilityJson` guards, and the **System → Roles** management area. No module wired yet. | **Done** |
| **2 — LMS pilot** | `lms.manage` declared and enforced end-to-end: the management dashboard/editor/APIs behind it, a **My Courses** learner surface, and playback gated to assigned-or-manager. First real proof. | **Done** |
| **3 — Roll-out** | Move other modules' settings behind their own `<module>.manage` capability, one module per change, tickets + System last. | *Ongoing* |

## Related pages

- **[Roles — Developer Guide](Roles-Developer-Guide)** — add / edit / remove a capability, and wire a module's settings into the layer (the contributor checklist)
- **[Module Access Control](Module-Access-Control)** — Layer 1, which modules an analyst can enter
- **[Admin Access Control](Admin-Access-Control)** — the `is_admin` System gate and the guard pattern this reuses
- **[LMS](LMS)** / **[LMS Authoring](LMS-Authoring)** — the pilot module
- **[Security](Security)**
