# Service Layer — progress tracker

Rollout status of the [service-layer refactor](Service-Layer-Architecture): collapsing each
module's duplicated UI + REST API write logic into one shared service, module by module, behind a
before/after parity harness.

**Strategy:** prove the pattern on the smallest, lowest-risk module first; do **tickets last**
(biggest, most integrations). Each module is its own revertable commit; nothing ships unless the
harness proves the API is byte-identical.

## Per-module status

| Module | Status | Adapter lines removed | Parity | Notes |
|--------|--------|----------------------|--------|-------|
| **Service Status** | ✅ **Done** (#718) | 474 removed / 75 kept (9 files) | ✅ byte-identical | Pilot. Established the primitives + pattern. Display-UTC fix #719. |
| **Morning Checks** | ✅ **Done** (#720) | 424 removed / 94 kept (10 files) | ✅ byte-identical | Unified *documented* UI/API drift. Added `ActorContext.actorName` + shared `apiFailFromService()`. |
| Software | ⬜ Planned | — | — | Candidate next (small, low risk). |
| Forms | ⬜ Planned | — | — | |
| Calendar | ⬜ Planned | — | — | Naïve server-local datetimes — good UTC candidate. |
| Contracts | ⬜ Planned | — | — | |
| Knowledge | ⬜ Planned | — | — | |
| Tasks | ⬜ Planned | — | — | |
| CMDB | ⬜ Planned | — | — | |
| Network Mapper | ⬜ Planned | — | — | |
| Assets | ⬜ Planned | — | — | |
| Changes | ⬜ Planned | — | — | |
| Problems | ⬜ Planned | — | — | |
| Service Status settings | ✅ folded into pilot | — | n/a | Incident-statuses + impact-levels are UI-only; moved into the service. |
| **Tickets** | ⬜ **Last** | — | — | Biggest payoff, most integrations — deliberately last. |

## Line savings — the honest picture

The **first** module is roughly line-neutral: it pays a one-time cost (the shared
`ActorContext` + `ServiceError` primitives, ~105 lines) and its service includes UI-only logic
that was never duplicated. The **thousands of lines** of net removal arrive as the larger,
heavily-mirrored modules migrate — **tickets** above all.

| | Lines |
|---|---|
| One-time primitives (`includes/service_context.php` + `apiFailFromService`) | +122 (paid once, for all modules) |
| Service Status: adapter logic removed | −474 |
| Service Status: adapters kept (thin) | +75 |
| Service Status: service (incl. UI-only ops) | +390 |
| Morning Checks: adapter logic removed | −424 |
| Morning Checks: adapters kept (thin) | +94 |
| Morning Checks: service (incl. UI-only ops) | +310 |

## Convergence log

Where a module's UI and API already behaved differently, we **converge to the API's
behaviour** (the API is the external contract; it stays identical, the UI shifts to match).
Record each convergence here so nothing is a silent surprise.

**Service Status (#718):**
- Create timestamps: server-local → **UTC** (SLA-correct; same bug class as Forms #701).
- Empty `description`: `""` → **`null`**.
- Affected-service validation: silently-skip unknowns → **strict 422**.
- Incident status: name-only → **name or id**.
- UI deletes: idempotent → **404 on missing** (matches the API).

**Morning Checks (#720):**
- Result date: malformed silently-swapped-for-today → **strict 422**.
- Unknown check id on a result: raw FK 500 → **422 with a clear message**.
- Result `CreatedBy`: left **NULL** by the UI → **the recording analyst's name** (attribution; the API already did this).
- Check validation messages align with the API wording; updating/deleting a missing check → **404** (was a silent no-op).

## Deferred / follow-up work

- **Display-layer UTC parsing** — storage is now consistently UTC, but module JS parses
  `"Y-m-d H:i:s"` as *local* (`new Date(...)`), so UTC data can render an hour off. Fix is a
  small per-module `parseUtc()` helper (mark the naive string UTC before `toLocale*`). Done for
  **service-status** (#719); still to do on calendar, morning-checks and other timestamp-rendering
  modules. See [issue #2](Service-Layer-Architecture#knotty-issue-2--timestamps-and-the-20-offices-test).
- **Webhook events from the write path** — once a module is on its service, emitting lifecycle
  events (for outbound webhooks) is one line from the single write path, firing identically for
  UI, API and automation. This is the webhooks "wider event catalogue" phase.

## How each module is done

1. Read the complete surface — every UI endpoint **and** the API resource for the module.
2. Enumerate the UI-vs-API divergences; agree the convergence.
3. Build/adapt the parity harness; capture **golden-before** on untouched code.
4. Extract `<Module>Service`; repoint the API write handlers + the UI endpoints at it.
5. Run the harness **after**; require the API byte-identical, UI converged as designed.
6. Ship as one commit. Update this page.

See [Service Layer — architecture](Service-Layer-Architecture) for the conventions and the full
list of knotty issues.
