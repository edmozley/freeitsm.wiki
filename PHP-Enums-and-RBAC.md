# PHP enums and the RBAC capability system

**The one feature the whole PHP-floor argument turns on.** Everything else 8.1 offers is a nice-to-have; this is a *correctness* argument — and understanding it explains why the permission system is built the way it is even on 7.4.

Read this if you want to know **why a capability is a `Cap::` constant and never a string**. The short version is on the [Developer Guide](Roles-Developer-Guide#why-capabilities-are-constants-not-strings); this is the long version, and the reasoning behind it.

Companion pages: **[Raising the PHP floor to 8.1](Raising-the-PHP-Floor)** (the decision) and **[PHP 8: the language features we can't use](PHP-8-Language-Features)** (the wider tour).

> [!IMPORTANT]
> **We did NOT move to enums.** We stayed on 7.4 and used **class constants**, because a constant closes the dangerous failure just as completely — a typo fatals at the call site, *before* the `is_admin` bypass can hide it from you. What the enum adds on top is elegance, not safety. That reasoning, and the exact find-and-replace that a future swap would be, is on the [decision page](Raising-the-PHP-Floor#5-the-decision-and-the-bridge).

---

## The problem: a capability keyed by a bare string

This is the whole reason for the page. Everything on the [language-features page](PHP-8-Language-Features) is nice-to-have. This one is a **correctness** argument.

### 3.1 What we built last week

> [!NOTE]
> **Since this section was written, the code moved on** — but the argument didn't. The registry is no longer the hand-written `rbacCapabilities()` shown below; capabilities are now `Cap::` class constants, and the registry, the module list and the setting-key map are all *derived* from each module's settings manifest. The code samples here are kept as the "before" they were written as, because they show the string-keyed shape the enum argument is about — and **that shape is exactly what the constants replaced.** See [Roles — Developer Guide](Roles-Developer-Guide) for what the code looks like today.

`includes/rbac.php` is deliberately good design. It has a registry, a resolver, a page guard, an API guard, deny-by-default, an `is_admin` bypass, and it fails closed. The design doc (`docs/design/rbac.md`) is explicit that **the code registry is the source of truth and the DB merely references it.**

But the *type* of a capability is `string`. That is the one soft spot, and it's structural.

```php
// includes/rbac.php:38-49 — the registry: a nested array of strings
function rbacCapabilities(): array {
    return [
        'lms' => [
            'label' => 'LMS',
            'capabilities' => [
                'lms.manage' => 'Manage courses, learning groups and assignments, and view everyone\'s progress',
            ],
        ],
    ];
}

// :52  flattened by hand, because nothing else knows the shape
function rbacAllCapabilityKeys(): array {
    $keys = [];
    foreach (rbacCapabilities() as $group) {
        foreach ($group['capabilities'] as $key => $_label) $keys[] = $key;
    }
    return $keys;
}

// :61  a validator that exists ONLY because the type doesn't validate itself
function rbacCapabilityExists(string $key): bool {
    return in_array($key, rbacAllCapabilityKeys(), true);
}

// :66  a label lookup that exists ONLY because the label lives elsewhere than the key
function rbacCapabilityLabel(string $key): string {
    foreach (rbacCapabilities() as $group) {
        if (isset($group['capabilities'][$key])) return $group['capabilities'][$key];
    }
    return $key;   // ← silently returns the raw key for anything unknown
}

// :116, :129, :150 — the guards. Every one takes a bare string.
function analystHasCapability(PDO $conn, int $analystId, string $capability): bool
function requireCapability(string $capability, ?PDO $conn = null): void
function requireCapabilityJson(string $capability, ?PDO $conn = null): void
```

And the call sites — **14 of them today**, one per LMS endpoint plus the editor. That number is about to move a great deal. Phase 3's granularity decision (`docs/design/rbac.md` the phase-3 design) is **one capability per settings tab, not per module**, because a single `tickets.manage` would hand whoever holds it both the ticket-type lookup list *and* the mailbox OAuth credentials. That means:

| | Capabilities | Guard call sites |
|---|---|---|
| Today (LMS only) | 1 | 14 |
| If phase 3 were per-module | ~16 | ~50 |
| **Phase 3 as actually designed (per-tab)** | **~70** | **150–250** |

So the string-literal surface this section is about is not going to grow by a factor of three. It is going to grow by a factor of **ten to twenty**.

```php
// api/lms/course.php:28, api/lms/lessons.php:21, api/lms/groups.php:38, … ×13
requireCapabilityJson('lms.manage');

// lms/editor.php:21
requireCapability('lms.manage');

// lms/index.php:21 — the learner/manager fork
if (!analystHasCapability(connectToDatabase(), (int)$_SESSION['analyst_id'], 'lms.manage')) {
    header('Location: my-courses.php');
    exit;
}

// api/system/role.php:64 — the write-side guard
if (!rbacCapabilityExists($cap)) throw new Exception('Unknown capability: ' . $cap);
```

Thirty-plus places today, and **on the order of two hundred once phase 3 lands**, where the correctness of the permission system rests on a **string literal being spelled identically**, verified by nothing but grep.

### 3.2 Why a typo here is the dangerous kind of bug

Consider a single transposed letter in a guard:

```php
requireCapabilityJson('lms.mange');   // ← 'mange', not 'manage'
```

Trace what happens.

1. `analystHasCapability()` looks up the analyst's effective capabilities. For a non-admin, that's `['lms.manage']` — real, granted, correct.
2. `in_array('lms.mange', ['lms.manage'], true)` → **`false`**.
3. `requireCapabilityJson()` does exactly what it was designed to do: **fails closed.** HTTP 403, `"You do not have permission to manage these settings"`.

Now the three properties that make this the *dangerous* failure mode rather than an ordinary bug:

**It is invisible to you.** `analystHasCapability()` short-circuits `true` for `is_admin` before it ever looks at the string (`includes/rbac.php:118`). You are an admin. **Every single test you run passes.** The `is_admin` bypass — the thing that makes deny-by-default safe on upgrade — is also the thing that hides this class of bug from the only person who could fix it. That's an ugly asymmetry, and it's inherent to the design, not a mistake in it.

**It is unfalsifiable from the outside.** The affected user sees a polite, well-worded 403 that says *"you do not have permission."* That is indistinguishable from the system working correctly. They don't file a bug — they file a *support question*, or more likely they shrug and ask the admin to make them an admin. Which, if the admin obliges, quietly converts a typo into a **privilege escalation**. The failure mode of a silent 403 is that someone routes around it with more permission than they needed.

**It never self-corrects.** A crash gets fixed. A wrong number gets noticed. A permanent, silent, correct-looking denial can sit in a release for a year. Nothing logs it. Nothing alerts. `rbacCapabilityLabel()` (line 66) will even **render the typo'd key back to the UI as its own label**, because its fallback is `return $key;` — so a stale capability looks like a real one with an ugly name.

And the inverse typo is worse. Copy-paste a guard from the LMS into a new module and forget to change the string:

```php
// api/tickets/save_sla.php  — oops
requireCapabilityJson('lms.manage');
```

Now anyone holding **LMS Manager** can rewrite the ticket SLAs. It works. Nobody gets a 403. Nothing is logged. There is no test that fails. This is the same string-typing bug pointing the other way, and it's an over-grant.

Grep is not a type system. The registry validates what goes *into the database* (`rbacCapabilityExists`, `api/system/role.php:64`) — that's good, and it's why the DB can never hold a bogus key. But **nothing validates what goes into a guard call**, because the guard's parameter type is `string`, and every string is a valid string.

### 3.3 What it becomes as an enum

```php
<?php
// includes/Capability.php  (8.1)

enum Module: string
{
    case Lms      = 'lms';
    case Tickets  = 'tickets';
    case Assets   = 'assets';
    case Workflow = 'workflow';
    // …one case per module as phase 3 rolls out

    public function label(): string
    {
        return match ($this) {
            Module::Lms      => 'LMS',
            Module::Tickets  => 'Tickets',
            Module::Assets   => 'Asset management',
            Module::Workflow => 'Workflow',
        };
    }
}

enum Capability: string
{
    case LmsManage             = 'lms.manage';
    case TicketsManageSettings = 'tickets.manage_settings';
    case AssetsManage          = 'assets.manage';
    case WorkflowManage        = 'workflow.manage';

    /** The module this capability administers — drives the grouped picker. */
    public function module(): Module
    {
        return match ($this) {
            Capability::LmsManage             => Module::Lms,
            Capability::TicketsManageSettings => Module::Tickets,
            Capability::AssetsManage          => Module::Assets,
            Capability::WorkflowManage        => Module::Workflow,
        };
    }

    /** The human description shown in System → Roles. */
    public function label(): string
    {
        return match ($this) {
            Capability::LmsManage =>
                'Manage courses, learning groups and assignments, and view everyone\'s progress',
            Capability::TicketsManageSettings =>
                'Change ticket statuses, priorities, SLAs, departments and mailboxes',
            Capability::AssetsManage =>
                'Change asset types, fields and lifecycle settings',
            Capability::WorkflowManage =>
                'Create and edit workflow definitions and triggers',
        };
    }

    /**
     * Does granting this need a second thought? Sensitive capabilities reach
     * credentials, money, or the audit trail — the Roles UI badges them, and we
     * could later require a confirm-step to grant one.
     */
    public function isSensitive(): bool
    {
        return match ($this) {
            Capability::TicketsManageSettings => true,   // mailbox credentials live here
            Capability::WorkflowManage        => true,   // workflows can send mail / call webhooks
            default                           => false,
        };
    }

    /** @return Capability[] */
    public static function forModule(Module $m): array
    {
        return array_values(array_filter(
            self::cases(),
            fn(Capability $c) => $c->module() === $m,
        ));
    }
}
```

**The capability, its key, its label, its module and its danger flag now live on one type.** Today those are spread across a nested array in `rbac.php`, a `label` string in that same array, and nothing at all for sensitivity. Adding a capability is one `case` line and one arm in each `match` — and if you forget an arm, `match` throws `UnhandledMatchError` the first time it's hit. You cannot half-add a capability.

### 3.4 The guards become unfoolable

```php
// includes/rbac.php (8.1)

function analystHasCapability(PDO $conn, int $analystId, Capability $capability): bool
{
    if ($analystId <= 0) return false;
    if (analystIsAdmin($conn, $analystId)) return true;
    return in_array($capability, getAnalystCapabilities($conn, $analystId), true);
}

function requireCapabilityJson(Capability $capability, ?PDO $conn = null): void
{
    if (!isset($_SESSION['analyst_id'])) {
        denyJson(401, 'Not authenticated');
    }
    try {
        $conn ??= connectToDatabase();
        $ok = analystHasCapability($conn, (int) $_SESSION['analyst_id'], $capability);
    } catch (Throwable) {
        $ok = false;              // fail closed, unchanged
    }
    if (!$ok) {
        denyJson(403, 'You do not have permission to manage these settings');
    }
}
```

Call sites:

```php
requireCapabilityJson(Capability::LmsManage);      // api/lms/*.php
requireCapability(Capability::LmsManage);          // lms/editor.php
```

And the typo:

```php
requireCapabilityJson(Capability::LmsMange);
//  PHP Fatal error: Undefined constant Capability::LmsMange
```

**The bug is now loud, immediate and impossible to ship past a single manual click of the page.** Your editor red-underlines it before you save. It is not a 403; it is not a policy decision; it is not something a user might reasonably interpret as "I suppose I'm not allowed." It is a crash on the first request that touches the line.

One precision point, because I don't want to oversell this: **PHP does not catch an undefined enum case at parse time.** `php -l` will not flag it. It's a constant fetch, resolved when the line executes — so it's a *runtime* fatal, on that line, the first time it runs. What that buys you over the string is:

- your IDE/`phpstan` flags it statically, with zero configuration (a string literal is invisible to both);
- when it does hit, it **fails loud and obviously** instead of failing *plausibly*;
- and it fails **for the admin too**, because the fatal happens at the call site, *before* `analystHasCapability()` gets a chance to short-circuit on `is_admin`. That single fact undoes the invisible-to-the-maintainer asymmetry described above.

The over-grant typo dies too. `requireCapabilityJson(Capability::LmsManage)` pasted into a tickets endpoint is still wrong — no type system fixes copy-paste — but now it's a **named, greppable, IDE-navigable symbol** whose declaration says `Module::Lms` out loud, sitting in a file under `api/tickets/`. "Find usages of `Capability::LmsManage`" returns a list you can actually audit. "Grep for `'lms.manage'`" returns a list you *hope* is complete.

### 3.5 The registry and the picker come for free

Two of the four helper functions in `rbac.php` **stop existing**:

```php
// GONE: rbacAllCapabilityKeys()   → Capability::cases()
// GONE: rbacCapabilityExists()    → Capability::tryFrom($key) !== null
// GONE: rbacCapabilityLabel()     → $capability->label()
// GONE: rbacCapabilities()        → derived, see below
```

The DB boundary — currently `array_intersect($granted, $valid)` at `rbac.php:108-109`, whose whole job is "throw away rows for capabilities the code no longer defines" — becomes the enum's own job:

```php
/** @return Capability[] */
function getAnalystCapabilities(PDO $conn, int $analystId): array
{
    if ($analystId <= 0) return [];
    if (analystIsAdmin($conn, $analystId)) return Capability::cases();   // ← "all of them", literally

    // …same single query, unchanged…
    $granted = $stmt->fetchAll(PDO::FETCH_COLUMN);   // ['lms.manage', 'tickets.manage_settings', 'retired.thing']

    // tryFrom() returns null for a retired/unknown key, so filter() drops it.
    // This IS the intersect-with-the-registry rule — but now it's the type doing it.
    return array_values(array_filter(array_map(
        Capability::tryFrom(...),                    // ← first-class callable syntax (first-class callable syntax, PHP 8.1)
        $granted,
    )));
}
```

`is_admin` implicitly holding every capability is now spelled `Capability::cases()`. That's not a clever trick — it is *exactly* what the design doc says the rule is (`docs/design/rbac.md` §3.2: *"an analyst with `is_admin = 1` implicitly holds every settings capability"*), expressed as one call that cannot drift from the registry, because it **is** the registry.

The write guard at `api/system/role.php:64`:

```php
// BEFORE
if (!rbacCapabilityExists($cap)) throw new Exception('Unknown capability: ' . $cap);
$insCap->execute([$roleId, $cap]);

// AFTER
$capability = Capability::tryFrom($cap)
    ?? throw new Exception('Unknown capability: ' . $cap);     // throw-as-expression (throw-as-expression, PHP 8.0)
$insCap->execute([$roleId, $capability->value]);               // ->value at the PDO boundary
```

And the System → Roles picker. Today `system/roles/index.php:36` calls `rbacCapabilities()` and line 186 ships the nested array to the browser as `window.RBAC_CAPS`. With the enum, **the grouped, labelled picker generates itself from the type** — add a `case`, and the checkbox appears:

```php
// system/roles/index.php
$capabilityGroups = [];
foreach (Capability::cases() as $cap) {
    $capabilityGroups[$cap->module()->value] ??= [
        'label'        => $cap->module()->label(),
        'capabilities' => [],
    ];
    $capabilityGroups[$cap->module()->value]['capabilities'][] = [
        'key'       => $cap->value,        // backed enums serialise to their value in JSON anyway
        'label'     => $cap->label(),
        'sensitive' => $cap->isSensitive(),   // ← new, and it cost us one method
    ];
}
// …unchanged from here: json_encode() into window.RBAC_CAPS, system-roles.js renders it
```

Note what that got us almost incidentally: `isSensitive()` is a **new product feature** (badge the dangerous grants in the Roles UI; later, make granting one require a confirm-step) that in the string world would have meant a *fourth* parallel array to keep in sync with the other three, and would therefore probably never have been built.

### 3.6 What this does *not* fix

Honesty, since the rest of this page is a sales pitch:

- It does not make the SQL type-safe. `rbac_role_capabilities.capability_key` is still a `VARCHAR(100)` and someone with a MySQL client can still put junk in it. The enum makes the code *ignore* the junk deterministically — which is what `array_intersect` already did. Equal, not better.
- It does not stop copy-paste errors (see "The guards become unfoolable" above), only make them auditable.
- It does not remove the need to actually put a guard on an endpoint. A **missing** `requireCapabilityJson()` is still the single most likely RBAC bug, and no type system on earth catches a line you didn't write. That one needs a test or a lint (e.g. a CI grep asserting every file under `api/lms/` contains a capability guard), and it's arguably a better investment than any of this. Worth saying out loud.

---


---

## See also

- **[Raising the PHP floor to 8.1](Raising-the-PHP-Floor)** — the decision, and the constants-to-enums bridge
- **[Roles & Permissions](Roles-and-Permissions)** — how the permission system works
- **[Roles — Developer Guide](Roles-Developer-Guide)** — the rules you actually follow when adding one
