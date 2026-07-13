# Blue sky: what raising the PHP floor to 8.1 would buy us

**Status:** blue-sky / discussion · **Nothing here is committed to.** This page argues a case, teaches the language features it depends on, and prices the cost honestly. It is not a plan of record.

> ## The decision actually taken (July 2026)
>
> **We are staying on the PHP 7.4 floor, and building RBAC phase 3 on class constants instead of enums** — deliberately shaped so that swapping to enums later is a mechanical find-and-replace rather than a redesign. See [§7](#7-the-decision-and-the-bridge).
>
> This page still argues the case for 8.1, because the case is real and the decision is worth revisiting. But read §7 first if you want to know what we're doing *now*, and why the safety argument turned out to be weaker than the elegance argument.

---

## 1. Where we are today, and why 7.4 was the right call once

FreeITSM currently declares **PHP 7.4–8.4**:

| Where | What it says |
|---|---|
| `README.md` line 14 | badge: `PHP 7.4–8.4` |
| `README.md` line 119 | "**PHP**: 7.4 or higher (tested up to 8.4)" |
| `README.md` line 210 | tech-stack table: `Backend │ PHP 7.4–8.4` |
| `setup/index.php` lines 97–104 | the only *check* anywhere in the app |

That check is:

```php
// setup/index.php:97-104
$phpVersion = phpversion();
$phpMajorMinor = (float)$phpVersion;
if ($phpMajorMinor >= 7.4) {
    $checks[] = ['name' => t('setup.checks.php_version'), 'status' => 'pass', ...];
} else {
    $checks[] = ['name' => t('setup.checks.php_version'), 'status' => 'fail', ...];
}
```

Two things are worth noticing about it before we go any further.

**First, it does not enforce anything.** It renders a red row on the setup checklist. There is no `version_compare()` and no `PHP_VERSION_ID` anywhere else in the repo — I grepped. The "7.4 floor" is a *documented* floor, not an *enforced* one. FreeITSM will happily boot on 7.2 and fail in whatever way it fails.

**Second, it's a latent bug.** `(float)"8.10.0"` is `8.1`, not `8.10`. Casting a version string to a float is fine right up until PHP ships an 8.10 or a 7.10, at which point the comparison silently mis-orders. The idiomatic form is the integer constant PHP itself provides:

```php
if (PHP_VERSION_ID >= 80100) { ... }   // 8.1.0 → 80100, 8.4.3 → 80403
```

That's worth fixing whatever we decide about the floor.

### Why 7.4 was right

7.4 was the sensible floor when FreeITSM started, and the reasoning still holds up: this is self-hosted software aimed at people who already run a LAMP box. Shared hosting, an old Debian, a cPanel account someone's had for six years. The whole pitch is "drop it in a web root and go." A floor you can't meet is a user you never get. 7.4 was the version that was *everywhere*, and the project deliberately has **no Composer dependency tree** — `includes/vendor/firebase-jwt` is vendored by hand — so nothing external was ever pushing the floor up for us.

### But it is an *end-of-life* floor

To be precise about the dates, because this is where people get vague:

- **PHP 7.4** — active support ended 28 November 2021; **security support ended 28 November 2022.** It has had **no upstream security fixes for over three and a half years.**
- **PHP 8.0** — **security support ended 26 November 2023.** Also dead.
- **PHP 8.1** — security support ended **31 December 2025**. *(See the honesty note in §5: 8.1 is a floor, not a recommendation.)*
- PHP 8.2 → end of 2026, 8.3 → end of 2027, 8.4 → end of 2028, on the published three-year cycle.

Anyone running FreeITSM on 7.4 today is running an unpatched interpreter. That's true whether or not we raise the floor — and it's *their* interpreter, not ours, so it isn't really our security problem. Which brings us to the honest framing:

> **The 7.4 floor costs us nothing today except expressiveness.**

It doesn't make the app slower for anyone (a user on 8.3 already gets 8.3's performance — the floor is a *minimum*, not a *target*). It doesn't cost us a dependency we can't have (we have no dependencies). It doesn't cost us a security patch. What it costs is that **we cannot use any language feature invented after 2019**, and one of those features happens to be the exact right shape for a system we shipped last week. That's the whole argument. Everything below is elaboration.

---

## 2. The 101: what 8.0 and 8.1 actually added

This section assumes you've never written PHP 8 code. Each feature gets: what it *is*, what problem it solves, and a short before/after drawn from FreeITSM's real code where a real example exists. Where a feature genuinely wouldn't help us much, I say so rather than padding.

### 2.1 `match` expressions (PHP 8.0)

**What it is.** `switch`'s replacement. Three differences that matter:

1. It's an **expression** — it *returns a value*, so you can assign it. `switch` is a statement; it can only *do* things.
2. It compares with `===`, not `==`. No type juggling. `switch ("0")` matching `case 0` cannot happen.
3. **There is no fall-through and no implicit default.** If nothing matches and you wrote no `default`, PHP throws `\UnhandledMatchError`. A `switch` with a forgotten case silently does nothing; a `match` with a forgotten case *shouts*.

That third point is the real prize. Silent-nothing is how permission bugs and routing bugs live for months.

**Real example — `includes/messaging/messaging.php:32-42`:**

```php
// BEFORE (7.4)
function messagingProvider(array $channel): MessagingProvider
{
    switch ($channel['provider'] ?? 'twilio') {
        case 'twilio':
            return new TwilioProvider($channel);
        case 'meta':
            return new MetaCloudProvider($channel);
        default:
            throw new Exception('Unknown messaging provider: ' . ($channel['provider'] ?? '?'));
    }
}
```

```php
// AFTER (8.0)
function messagingProvider(array $channel): MessagingProvider
{
    return match ($channel['provider'] ?? 'twilio') {
        'twilio' => new TwilioProvider($channel),
        'meta'   => new MetaCloudProvider($channel),
        default  => throw new Exception('Unknown messaging provider: ' . ($channel['provider'] ?? '?')),
    };
}
```

Shorter, but more importantly: `break` can no longer be forgotten, and (see 8.7) `throw` is now an *expression* so it fits inside the match arm.

Other `switch` blocks that are pure value-mapping and would become `match`: `includes/ticket_links.php:208`, `workflow/includes/engine.php:855`, `:1396`, `:1450`, `includes/service_context.php:101`, `api/tickets/request_csat.php:46`.

### 2.2 Enums (PHP 8.1) — the big one

**What it is.** A type whose values are a **closed, named set**. Not a class of constants, not an array of strings — a genuine type the engine enforces.

```php
enum LinkRelation: string          // "string-backed": each case has a string value
{
    case Related   = 'related';
    case Duplicate = 'duplicate';
    case Parent    = 'parent';
}
```

Things you get, for free, that a `const` or an array of strings can never give you:

- **`LinkRelation::Duplicate`** is a *value of type `LinkRelation`*. A function typed `f(LinkRelation $r)` **cannot be called with `'dupllicate'`**. It's a `TypeError` — at the call site, immediately, loudly.
- **`LinkRelation::cases()`** returns every case, in declaration order. One place to add a case; every dropdown, validator and picker updates itself.
- **`LinkRelation::from('parent')`** returns the case, or throws `ValueError` for an unknown string. **`::tryFrom('parent')`** returns the case or `null`. This is your DB-boundary converter: rows in, typed values out, garbage rejected at the door.
- **Enums can have methods.** The value, its human label, its module, its icon and its danger flag can all live on one type instead of being scattered across four arrays in three files.
- **String-backed enums are JSON-serializable automatically** — `json_encode(LinkRelation::Parent)` gives `"parent"`. (Pure enums, without a `: string` backing, are not.)

The catch, and it's a small one: **PDO cannot bind an enum directly.** You pass `$relation->value`. That's a one-token cost at exactly one layer (the query), and it's the layer where the string belongs anyway.

Enums are the reason this page exists. §3 is the full argument.

### 2.3 Constructor property promotion (PHP 8.0)

**What it is.** Declaring a constructor parameter as a property, in one place, instead of three (declare, param, assign).

**Real example — `includes/messaging/MessagingProvider.php:24-31`:**

```php
// BEFORE (7.4) — three lines saying "channel" for one idea
abstract class MessagingProvider
{
    /** @var array decrypted messaging_channels row */
    protected $channel;

    public function __construct(array $channel)
    {
        $this->channel = $channel;
    }
}
```

```php
// AFTER (8.0)
abstract class MessagingProvider
{
    public function __construct(protected array $channel) {}
}
```

The visibility keyword in the parameter list is what promotes it. Note also that the promoted version is **typed** (`array`), where the 7.4 version could only say so in a docblock the engine ignores.

### 2.4 `readonly` properties (PHP 8.1)

**What it is.** A property that can be written exactly once, from inside the declaring class (in practice: in the constructor), and never again. Any later write is an `Error`. It's immutability enforced by the engine rather than by everyone remembering.

Combined with promotion:

```php
abstract class MessagingProvider
{
    public function __construct(protected readonly array $channel) {}
}
```

`$this->channel` now holds **decrypted Twilio credentials**. `readonly` makes it structurally impossible for a subclass, a trait or a careless method to mutate them mid-request. That's not a stylistic win — for a credentials bag it's a small, real safety property.

### 2.5 Union types (PHP 8.0)

**What it is.** `int|string` in a signature: "this parameter is one of these types, and the engine will check it." Before 8.0, if a parameter could legitimately be two types, your only option was to **type nothing at all** and describe it in a comment.

**Real example — `includes/messaging/messaging.php:49`:**

```php
function loadMessagingChannel(PDO $conn, $channelId): ?array   // 7.4: $channelId is a mystery
function loadMessagingChannel(PDO $conn, int|string $channelId): ?array   // 8.0
```

The `?array` return type there is 7.1+, so we already had *half* of this. Unions close the other half. 8.0 also adds `static` as a return type (for fluent APIs) and `mixed` as an explicit "yes, really, anything."

### 2.6 Named arguments (PHP 8.0)

**What it is.** Passing arguments by parameter name instead of by position:

```php
$stmt = someHelper(conn: $conn, ticketId: 42, includeDeleted: false);
```

Why it matters here specifically: FreeITSM is full of **options arrays**, which are a poor man's named arguments. `includes/ai_provider.php:45`:

```php
// BEFORE (7.4) — $opts is a bag; its keys are documented in a comment and validated nowhere
function aiProviderChat(array $cfg, array $opts): array
{
    $opts['max_tokens']  = $opts['max_tokens']  ?? 1024;
    $opts['temperature'] = $opts['temperature'] ?? 0.0;
    ...
}
aiProviderChat($cfg, ['system' => $sys, 'user' => $prompt, 'max_tokens' => 2048]);
```

```php
// AFTER (8.0) — real parameters, real types, real defaults, and you still get
// to skip the middle ones and label what you're passing
function aiProviderChat(
    AiConfig $cfg,
    string $system,
    string $user,
    int $maxTokens = 1024,
    float $temperature = 0.0,
    ?string $referer = null,
    ?string $title = null,
): AiResult { ... }

aiProviderChat($cfg, system: $sys, user: $prompt, maxTokens: 2048);
```

A typo'd `'max_token'` key in the old form is silently ignored and you quietly get 1024 tokens. A typo'd `maxToken:` argument is an immediate `Error: Unknown named parameter`. Same shape of bug as the RBAC one in §3; same fix.

### 2.7 `throw` as an expression (PHP 8.0)

**What it is.** In 7.4, `throw` is a *statement* — it can't go where a value is expected. In 8.0 it's an expression, so it slots into `??`, `?:`, arrow functions and `match` arms. This is what makes the "validate or die" one-liner possible, and it pairs directly with enums (§3):

```php
$cap = Capability::tryFrom($row['capability_key'])
    ?? throw new RuntimeException('Unknown capability: ' . $row['capability_key']);
```

### 2.8 The nullsafe operator `?->` (PHP 8.0)

**What it is.** `$a?->b()?->c` short-circuits to `null` the moment anything in the chain is null, instead of fatalling on "call to a member function on null."

**Honest assessment: this one earns us almost nothing.** FreeITSM is an array-heavy, procedural codebase — data comes out of PDO as associative arrays and stays that way. `?->` is for deep object graphs, which we don't have. `??` already covers the `$row['x'] ?? default` pattern we actually use, and that's been available since 7.0. Listing it for completeness; not selling it.

### 2.9 First-class callable syntax (PHP 8.1)

**What it is.** `strlen(...)` — with a literal `...` — creates a `Closure` from a function or method, replacing the stringly-typed `'strlen'` or `[$obj, 'method']` array form. The string form has no IDE support, no rename-refactor, and no error until it's invoked.

```php
$ids = array_map('intval', $raw);         // 7.4 — 'intval' is just a string
$ids = array_map(intval(...), $raw);      // 8.1 — a real callable; a typo is a fatal at creation
```

Genuinely useful, genuinely minor for us. We mostly use arrow functions (`fn($c) => ...`, e.g. `setup/index.php:123`) which have been fine since 7.4.

### 2.10 The `never` return type (PHP 8.1)

**What it is.** A return type meaning "**this function does not return.**" It either throws, `exit`s, or loops forever. It is not `void` — `void` means "returns nothing"; `never` means "control never reaches the line after the call."

This one is tailor-made for our guard helpers, which all end in `exit`. Today `requireCapabilityJson()` (`includes/rbac.php:150`) inlines its 401 and 403 bodies. Extracted:

```php
function denyJson(int $status, string $message): never
{
    http_response_code($status);
    header('Content-Type: application/json');
    echo json_encode(['success' => false, 'error' => $message]);
    exit;
}
```

Now both the engine and any static analyser know that code after `denyJson(...)` is unreachable, `if (!$ok) denyJson(403, '…');` needs no `else`, and a reviewer reading a guard cannot misread it as "logs a warning and carries on" — which is precisely the misreading that produces an auth bypass.

### 2.11 The small stuff you'd stop hand-rolling

- `str_contains()`, `str_starts_with()`, `str_ends_with()` (8.0) — the end of `strpos($h, $n) !== false`, whose `0`-is-falsy trap has bitten every PHP codebase ever written.
- `array_is_list()` (8.1) — one call for "is this a JSON array or a JSON object", which we currently answer by hand in a couple of API validators.
- Non-capturing `catch (Throwable)` (8.0) — for the `catch (Throwable $e) { return []; }` fail-closed blocks in `includes/rbac.php:103` where `$e` is never used.
- Attributes (8.0) — structured metadata on declarations. Interesting long-term (route/permission annotations), not something to reach for now.

---

## 3. The killer app: RBAC capabilities as a backed enum

This is the whole reason for the page. Everything in §2 is nice-to-have. This one is a **correctness** argument.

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

And the call sites — **14 of them today**, one per LMS endpoint plus the editor. That number is about to move a great deal. Phase 3's granularity decision (`docs/design/rbac.md` §5) is **one capability per settings tab, not per module**, because a single `tickets.manage` would hand whoever holds it both the ticket-type lookup list *and* the mailbox OAuth credentials. That means:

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
- and it fails **for the admin too**, because the fatal happens at the call site, *before* `analystHasCapability()` gets a chance to short-circuit on `is_admin`. That single fact undoes the invisible-to-the-maintainer asymmetry described in §3.2.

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
        Capability::tryFrom(...),                    // ← first-class callable syntax (§2.9)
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
    ?? throw new Exception('Unknown capability: ' . $cap);     // throw-as-expression (§2.7)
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

Honesty, since the rest of §3 is a sales pitch:

- It does not make the SQL type-safe. `rbac_role_capabilities.capability_key` is still a `VARCHAR(100)` and someone with a MySQL client can still put junk in it. The enum makes the code *ignore* the junk deterministically — which is what `array_intersect` already did. Equal, not better.
- It does not stop copy-paste errors (§3.4), only make them auditable.
- It does not remove the need to actually put a guard on an endpoint. A **missing** `requireCapabilityJson()` is still the single most likely RBAC bug, and no type system on earth catches a line you didn't write. That one needs a test or a lint (e.g. a CI grep asserting every file under `api/lms/` contains a capability guard), and it's arguably a better investment than any of this. Worth saying out loud.

---

## 4. What else in FreeITSM would visibly improve

Beyond RBAC, these are the concrete places I found where the 7.4 floor is currently costing us:

| Where | Today | With 8.1 |
|---|---|---|
| `includes/ai_provider.php:27,45-87` | `const AI_PROVIDER_VALID = ['anthropic','openai','openrouter'];` plus an `in_array()` validator, plus an `if ($provider === 'anthropic') … else { $base = $provider === 'openrouter' ? … : …; }` chain | `enum AiProvider: string` with `->baseUrl()`, `->wireFormat()`, `->extraHeaders()`. The `in_array` validator becomes `AiProvider::from()`. The provider fan-out becomes a `match`. Adding a fourth provider is one `case` + arms the compiler makes you fill in. |
| `includes/messaging/messaging.php:32-42` | `switch` on `$channel['provider']` returning `new TwilioProvider` / `new MetaCloudProvider` / `throw` | `enum MessagingProviderKind: string` + `match`; the `default: throw` becomes automatic via `UnhandledMatchError` |
| `includes/messaging/MessagingProvider.php:24-31` | `protected $channel;` (untyped) + a 3-line constructor holding **decrypted credentials** | `public function __construct(protected readonly array $channel) {}` — one line, typed, immutable |
| The mailbox provider triple — `'microsoft' \| 'google' \| 'imap'` — repeated as bare strings in `api/tickets/send_email.php:81,130`, `api/tickets/save_mailbox.php:28-35`, `includes/template_email.php:46-52`, `tickets/settings/index.php:3034-3040` | Four files independently know the same three magic strings, each with its own `?? 'microsoft'` default. There is no single place that says what a provider *is*. | `enum MailboxProvider: string { case Microsoft; case Google; case Imap; }` with `->usesOAuth(): bool`, `->label(): string`, `->badgeColour(): string`. The JS badge in `tickets/settings/index.php:3033-3040` gets fed from `json_encode(MailboxProvider::cases())` instead of a hand-written if/else in JavaScript that duplicates the PHP. |
| `includes/ticket_links.php:208-219` | `switch ($r['relation_type'])` with `'parent'` / `'duplicate'` / implicit-default-is-`related` | `enum LinkRelation: string` + `match`, and the "everything else is related" default becomes a deliberate `LinkRelation::Related =>` arm rather than a `default:` that also swallows typos |
| `includes/rbac.php:103`, and the other fail-closed `catch`es | `catch (Throwable $e) { return []; }` — `$e` unused, so the reader wonders if it should have been logged | `catch (Throwable)` — non-capturing; says "we are deliberately discarding this" |
| Every guard that ends in `exit` — `includes/rbac.php:129-169`, `includes/admin_api_guard.php` | `: void`, which is a lie: control does not return | `: never` on the extracted `denyJson()` / `denyPage()` helpers |
| `setup/index.php:99` | `(float)$phpVersion >= 7.4` | `PHP_VERSION_ID >= 80100` (fixes the 8.10 float bug *today*, floor or no floor) |
| Ticket statuses / priorities | **Correctly *not* an enum candidate** — these are user-editable rows in `ticket_statuses`, not a closed set the code knows. Enums are for sets the *code* owns. Calling this out because it's the obvious-looking candidate that would be wrong. |

The pattern across all of these is the same: **wherever the code owns a closed set of strings, we currently express it as an array plus a validator plus a switch plus a label lookup — four things that must agree, verified by nothing.** An enum is one thing.

---

## 5. The honest cost: who actually breaks

### The floor is a hard wall, not a warning

This is the part people underestimate. **The moment a single `.php` file in the repo contains 8.1 syntax, PHP 7.4 cannot even *parse* it.** Not "fails at runtime with a nice message" — a `PHP Parse error` on the file, before a single line runs. Which means:

> **We cannot show a friendly "please upgrade PHP" page from a file that uses the syntax that requires the upgrade.**

If we do this, we need a **version guard in a 7.4-parseable entry point** — `config.php` and/or `index.php`, using only PHP 5-compatible syntax — that checks `PHP_VERSION_ID` and dies with a clear, human message **before** `require`-ing anything that contains 8.1 code:

```php
// config.php — must remain parseable by PHP 5.6+. No 8.1 syntax in this file, ever.
if (PHP_VERSION_ID < 80100) {
    header('Content-Type: text/plain; charset=utf-8');
    http_response_code(500);
    exit(
        "FreeITSM requires PHP 8.1 or newer. This server is running " . PHP_VERSION . ".\n\n"
        . "See https://github.com/edmozley/freeitsm/wiki/Upgrading-PHP for how to upgrade.\n"
    );
}
```

Miss that, and a 7.4 user upgrading gets a white screen and a parse error in a log they may not be able to read. That is a genuinely bad first impression for self-hosted software, and it's the single most important implementation detail on this page.

### Who is still on 7.4 or 8.0 in 2026

Being as accurate as I can, and flagging where I'm not certain:

- **Ubuntu 20.04 LTS (focal)** ships **PHP 7.4** as its distro PHP. Standard support ended April 2025; it's in ESM (paid/`ubuntu-pro`) until 2030. There are certainly still boxes on it, but it is out of standard support, so anyone still there is already living with an unpatched-by-default stack. **This is the single biggest 7.4 population.**
- **Debian 11 (bullseye)** ships **PHP 7.4**. Debian 11 LTS runs to roughly mid-2026 — i.e. it is *about* to go out of support, if it hasn't already by the time you read this. **Debian 12 (bookworm)** ships **PHP 8.2**, and **Debian 13 (trixie)** ships **8.4**. So the Debian world has already crossed the line.
- **Ubuntu 22.04 LTS (jammy)** ships **PHP 8.1** — which is *exactly* the floor being proposed, and is not an accident: **8.1 is the widest still-supported LTS-distro default.** 24.04 ships 8.3.
- **RHEL / Rocky / Alma**: RHEL 8's default AppStream PHP is old (7.2), with module streams for later versions; RHEL 9's default is 8.0, with module streams up to 8.2/8.3. **I am not confident of the exact current stream list** — treat RHEL as "needs a module stream switch or Remi's repo, but the versions are available."
- **Shared / cPanel hosting**: cPanel's EasyApache 4 has offered a per-account PHP version selector for years and 8.1–8.3 are standard on any maintained host. The real risk isn't availability, it's the customer who set their account to 7.4 in 2020 and never touched it — for them, upgrading is **a dropdown**, not a migration. That's an important nuance: on shared hosting this is usually *trivially* fixable.
- Across essentially all of the above, **`ondrej/php` (Ubuntu/Debian PPA)** and **Remi's repo (RHEL family)** make 8.1–8.4 a package-install away. Nobody is genuinely *unable* to get 8.1. They're merely unwilling, or unaware.

**Verify all of the above before publishing.** Distro/EOL facts move, and I'd rather this page be checkably right than confidently wrong.

### The 8.1-is-also-EOL problem

The uncomfortable fact, stated plainly: **PHP 8.1's own security support ended 31 December 2025.** So "raise the floor to 8.1" does not mean "everyone is now on a supported PHP." It means the *floor* — the oldest thing we promise to run on — moves to a version that is itself out of upstream support but is still very widely deployed (Ubuntu 22.04 LTS, which is supported until 2027, backports its own security fixes to its 8.1).

That's a defensible position — **a floor is a compatibility contract, not a recommendation** — but the README must not blur it. It should say something like:

> **Requires PHP 8.1 or newer. PHP 8.3 or 8.4 recommended.**

Two numbers, two jobs. The floor is the oldest we'll *run* on; the recommendation is what you should actually *install*.

### What it asks of an existing self-hosted user

Realistically: `apt install php8.1` (or flip a dropdown in cPanel), enable `pdo`, `pdo_mysql`, `curl`, `openssl`, `mbstring` (the same list `setup/index.php:107` already checks), restart Apache, reload the setup page. There is **no data migration, no schema change, no config change.** The application code doesn't care which of 8.1–8.4 it lands on.

The one non-obvious extension trap: **`ext/imap` was unbundled from PHP core in 8.4** and moved to PECL. FreeITSM's basic IMAP mailbox provider (`includes/mailbox_imap.php`) needs it, and guards on `function_exists('imap_open')` — so without the PECL build it doesn't crash, it just silently collects no mail. This was a live issue *today*, independent of this whole discussion, since we already claim support up to 8.4.

**Fixed in #827**: `setup/index.php` now reports `imap` as an optional extension, warning when it's absent and explaining why, and the README carries an "Optional extensions" line. Noting it here because it's the kind of thing a version-floor change surfaces and then gets blamed for.

### Docker: a non-event

`Dockerfile` is already `FROM php:8.4-apache`. Docker users are **already on 8.4** and would notice nothing whatsoever. Same for anyone on a modern distro. The population that feels this at all is: *self-hosted users who chose, or inherited, a PHP that has been unpatched since 2022.*

### And the real cost, which isn't technical

We would be telling some number of people **"the thing you installed and are happily running no longer updates for you unless you do sysadmin work."** For a free, self-hosted ITSM tool whose entire competitive story is *low friction*, that is a real cost, and it isn't measured in engineering hours. It's measured in the users who don't upgrade, drift onto an old release, and eventually churn. I don't know how many of those there are, and — being honest — **neither of us has any telemetry that could tell us.** That's the actual uncertainty in this decision, and no amount of enum enthusiasm resolves it.

---

## 6. Recommendation

> **This section is the argument taken on its own terms — it is *not* what we decided.** [§7](#7-the-decision-and-the-bridge) explains what we're actually doing and where this reasoning turned out to have a hole in it. Read on for the case; read §7 for the verdict.

**Yes — raise the floor to 8.1. Phase it, and don't be precious about the timeline.**

The case is straightforward once the arguments are laid out side by side. The 7.4 floor **protects users who are running an interpreter that has had no security patches since November 2022**, which is a strange thing to be protecting. It costs us the one language feature — enums — that is *precisely* the right shape for a permission system we have just built and are about to roll out across sixteen modules. And the failure mode it leaves us exposed to (§3.2) is the worst kind: silent, admin-invisible, user-plausible, and permanent.

The clincher, for me, is timing. **RBAC phase 3 is the next big roll-out.** Every module we wire adds another handful of `'<module>.manage'` string literals to a system where a typo is a silent, permanent, invisible 403. **The cost of not doing this compounds with every module.** If the floor is ever going to move, moving it *before* phase 3 — rather than after, when we'd be retrofitting an enum across sixteen modules and ~50 call sites instead of one module and 14 — is worth an enormous amount.

### The phased path

**Phase 0 — ✅ done (#826, #827). Cost nothing, committed to nothing.**
- `setup/index.php` now uses `PHP_VERSION_ID`, because the float cast was wrong regardless.
- The setup check is **three-state**: `fail` below 7.4 (unchanged), **`warn` on 7.4/8.0** (end of life, no security updates), `pass` on 8.1+.
- The `ext/imap`-on-8.4 check went in at the same time.
- README keeps the 7.4 floor but now says **"PHP 8.3 or 8.4 recommended"**.

Note that phase 0 deliberately stops short of announcing a removal date. The `warn` state currently tells the truth ("your PHP is unpatched") without promising anything. If we ever commit to phase 1, the warn text gains *"FreeITSM will require PHP 8.1 from version X"* and people get **two releases' notice** — and it has to be *in the app*, not just the release notes, because self-hosted users read release notes at upgrade time, not before. That's what the warn state is for.

**Phase 1 — the flip.**
- Add the **7.4-parseable version guard in `config.php`** (§5). This is the part that must not be skipped, and it must be written and tested *first*, on an actual 7.4 install, before any 8.1 syntax enters the repo. If we can't test it on 7.4, we shouldn't ship the flip.
- Raise `setup/index.php` to `fail` below 8.1.
- README badge → `PHP 8.1-8.4`, floor line → "**PHP 8.1 or newer (8.3+ recommended, tested to 8.4)**", tech-stack table likewise.
- Write a short **Upgrading PHP** wiki page (apt / cPanel dropdown / Remi) and link it from the guard's error message. This page is the entire mitigation for the churn risk in §5, so it's worth writing properly.
- **Change no application code in this release.** The flip and the first use of 8.1 syntax should be two separate commits, ideally two separate releases, so that if the flip causes screaming we can back it out without unpicking a refactor.

**Phase 2 — cash it in, RBAC first.**
- `includes/Capability.php` + `Module` enum, guards retyped to `Capability`, `rbacAllCapabilityKeys()` / `rbacCapabilityExists()` / `rbacCapabilityLabel()` deleted, `system/roles/index.php` picker generated from `Capability::cases()`. **Fourteen call sites.** It is a genuinely small change today, and it is the change that gets more expensive every single month we defer it.
- **Then, and only then, start RBAC phase 3** — rolling `<module>.manage` out to the other modules, with each new capability arriving as a typed `case` that cannot be misspelled, cannot be half-registered, and cannot silently 403 anybody.
- Everything else in §4 — `AiProvider`, `MailboxProvider`, `MessagingProviderKind`, `LinkRelation`, `readonly`, `never` — is **opportunistic**. Do it when you're already in the file for another reason. None of it justifies a dedicated refactor, and pretending otherwise is how a language upgrade turns into a six-week yak-shave.

---

## 7. The decision, and the bridge

The recommendation above is what the argument supports on its own terms. **It is not what we decided**, and the honest reason is worth writing down, because it exposes a flaw in the case as I first made it.

### What changed my mind: the safety argument is weaker than it looks

§3 rests on one claim: *a bare string capability key means a typo becomes a silent, permanent, admin-invisible 403.* That claim is true, and it is the strongest thing on this page. But it quietly assumes the only alternatives are **bare strings** or **enums**. There is a third option, and it is available in PHP 7.4 today:

```php
// includes/capabilities.php — PHP 7.4
final class Cap
{
    const ASSETS_VCENTER = 'assets.vcenter';
    const ASSETS_INTUNE  = 'assets.intune';
    // …
}

requireCapabilityJson(Cap::ASSETS_VCENTER);   // typo → PHP Fatal error: Undefined constant
requireCapabilityJson('assets.vcentre');      // typo → silent 403, forever
```

**A class constant fatals on a typo, at the call site, on the first request that touches the line — exactly like an enum case does.** It fails for the admin too, because the fatal happens *before* `analystHasCapability()` gets a chance to short-circuit on `is_admin`. That is the entire asymmetry described in §3.2, and a `const` closes it just as completely as an `enum` does.

So the dangerous-failure argument — the one I led with, the one that sounded like a correctness emergency — **is fully answered without leaving 7.4.** I should have noticed that before writing three thousand words about it.

### What the enum still genuinely buys, once you're honest

Strip out what constants already give us, and the residue is real but it is **elegance, not safety**:

- **Metadata on the type.** `$cap->label()`, `$cap->module()`, `$cap->isSensitive()` instead of three parallel lookup arrays that must agree. This is the biggest one, and it's why the enum version can afford a feature like `isSensitive()` that the string version probably never would have grown.
- **`Capability::cases()`** as the registry, instead of reflection over class constants — which works, but is uglier.
- **`Capability::tryFrom()`** at the DB boundary, instead of an `in_array` against a derived key list.
- **A real parameter type.** `requireCapability(Capability $c)` cannot be handed a string at all. The `const` version still has a `string` parameter, so `requireCapabilityJson('anything')` remains *syntactically* legal — it just isn't how anyone would write it.

That last point is the one thing constants genuinely cannot do, and it's worth being precise: constants make the *right* thing easy and the *typo* loud, but they don't make the *wrong* thing impossible. An enum does. That's a real gap. It is not, on reflection, a **~200-call-site, break-every-7.4-user** gap.

### The bridge: build now, swap cheaply later

This is the part that makes the decision safe rather than merely defensible, so it's worth being concrete about.

The whole "cost compounds with every module" fear in §6 rests on one assumption: that every new module scatters more **string literals** across the codebase, and that converting to enums later means hunting all of them down. **That is only true if you write string literals.** So we don't.

`includes/capabilities.php` is deliberately built as an **enum wearing 7.4 clothing**. Every helper is named after the enum method it will one day become, and every call site names a *symbol*, never a string:

| 7.4 — what we build today | 8.1 — what it becomes | The swap |
|---|---|---|
| `Cap::ASSETS_VCENTER` | `Capability::AssetsVcenter` | find-and-replace the symbol |
| `capAll()` | `Capability::cases()` | one line, inside the helper |
| `capFromKey($s)` → `?string` | `Capability::tryFrom($s)` → `?Capability` | one line |
| `capLabel($c)` | `$c->label()` | mechanical |
| `capModule($c)` | `$c->module()` | mechanical |
| `capIsSensitive($c)` | `$c->isSensitive()` | mechanical |
| `capsForModule($m)` | `Capability::forModule($m)` | mechanical |
| `requireCapability(string $cap)` | `requireCapability(Capability $cap)` | the signature only |

#### What the migration actually looks like

The ~200 **call sites** — the guards scattered across every module's endpoints, which is where the volume is — change like this:

```php
// today (7.4)
requireCapabilityJson(Cap::ASSETS_VCENTER);

// after the swap (8.1)
requireCapabilityJson(Capability::AssetsVcenter);
```

That is a **rename of a symbol**, and it is the kind of thing an IDE does correctly across a whole repository in one action, or that `sed` does in a line. Crucially it is **verifiable**: if you miss one, or fat-finger one, the constant no longer exists and PHP **fatals**. You cannot silently half-finish it. Compare that with hunting `'assets.vcenter'` through 200 files, where a missed one keeps working and a mistyped one 403s in silence.

The *real* work is confined to **one file** — `includes/capabilities.php` — where `capRegistry()`'s parallel arrays collapse onto the enum as methods:

```php
// 7.4: the label lives in a side array, keyed by the constant
Cap::ASSETS_VCENTER => ['module' => 'assets', 'sensitive' => true, 'label' => 'Configure the vCenter connection…'],

// 8.1: the label lives on the type itself
enum Capability: string {
    case AssetsVcenter = 'assets.vcenter';

    public function label(): string {
        return match ($this) {
            Capability::AssetsVcenter => 'Configure the vCenter connection…',
            // …and if you forget an arm, match() THROWS. You cannot half-add a capability.
        };
    }
    public function isSensitive(): bool { … }
    public function module(): Module    { … }
}
```

The helpers' *bodies* change; their *names and call sites don't*. `capLabel($cap)` can even survive as a one-line shim (`return $cap->label();`) if you want the swap to touch nothing but `capabilities.php` on day one, and unwind the shims later at leisure.

#### So the honest summary

> **Choosing constants does not defer the enum migration's cost — it removes most of it.**
>
> The expensive part of retrofitting a type onto a string-keyed system is *finding every string*. By never writing the string, we've already done that work, permanently, and the compiler enforces it. What's left is a symbol rename the tooling can do, plus one file of real work.

That is the *real* answer to §6's "cost compounds with every module". **The cost only compounds if you write the string literals. Don't write the string literals.**

*(One caveat, so this isn't oversold: constants make the right thing easy and the typo loud, but they don't make the wrong thing **impossible**. `requireCapabilityJson('anything')` remains syntactically legal, because the parameter is still typed `string` — it just isn't how anyone would write it. An enum's signature would refuse it outright. That gap is real, and it is the one thing the swap genuinely buys beyond tidiness.)*

### When to revisit

The floor should move when the *elegance* argument is joined by something with teeth. Plausible triggers:

- **A second system wants the same treatment.** One enum is a nice-to-have; four or five (capabilities, AI providers, mailbox providers, link relations — see §4) start to add up.
- **Ubuntu 22.04 goes out of standard support (2027).** At that point 8.1 stops being "the widest supported LTS default" and the floor argument gets easier, because the population still on 7.4 has had another two years to shrink.
- **We ever adopt a dependency that requires 8.1+.** We have no Composer tree today, which is the main reason nothing external is pushing the floor for us. That could change.

Until one of those lands, the honest position is the one phase 0 already takes: **keep the 7.4 floor, tell people running it that their interpreter is unpatched, and recommend 8.3/8.4.** Not "we support 7.4 and think that's fine" — "we still run on 7.4, and you should not be on it."

---

## See also

- `docs/design/rbac.md` — the Layer 2 design, including the `Cap` constant bridge in §6.1
- `includes/rbac.php` — the current implementation
- [Upgrading PHP] — *to be written if and when phase 1 happens; the version guard's error message would link here*
