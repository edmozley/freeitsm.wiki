# Roles — Developer Guide

How to **add a permission**, **convert a module's settings** to per-tab permissions, and **not introduce a silent security hole while doing it**. This is the Layer-2 twin of the **[Module Access — Developer Guide](Module-Access-Developer-Guide)**.

Background and the user-facing model: **[Roles & Permissions](Roles-and-Permissions)**.

> ### The two rules to remember
>
> 1. **Guard writes, never reads — *except a read that returns credentials*.** A settings page or a settings *write* endpoint gets a capability guard. Operational work and shared reads stay on plain [module access](Module-Access-Control): gate a read the everyday module depends on and you break the module for everyone. **But ask what the response *contains*, not just what the endpoint *does*** — `get_mailboxes.php` was a "read", and it was shipping the plaintext OAuth client secret to every logged-in analyst.
> 2. **Never write a capability as a string.** Hand a guard a `Cap::` case - `requireCapabilityJson(Cap::TICKETS_SLA)` - and everywhere else write `capKey(Cap::TICKETS_SLA)`. The reason is below, and it is the single most important thing on this page.

---

## Six rules the roll-out taught us

Every one of these was learned the hard way, converting sixteen modules. They are worth more than the mechanics.

1. **A read that returns credentials is not an operational read.** As above. The mask-then-forget-to-drop-the-original bug is easy to write and invisible in the UI.

2. **A configuration change offered as a shortcut from an operational screen still needs the configuration permission.** Dragging a Kanban column reorders the statuses *for everybody*. Adding a property option from the CMDB object page changes the schema. Same act, different route — same permission.

3. **Creating is not always administering.** The Kanban board lets you type a new tag straight onto a task, so *creating* a tag is everyday work while *deleting* one is administration. Let the capability describe what it actually controls, and say so in its `grant` text.

4. **An endpoint that serves several tabs cannot have one guard.** It must authorise **per setting key**. This turned out to be a recurring shape, not a one-off: the shared settings writer, the AI panel shared by seven modules, Tasks' three-tab settings endpoint, Knowledge's Email/Recycle-bin endpoint. Reuse `analystCanWriteSettingKey()`; don't invent a second mechanism.

5. **A feature reachable from several modules needs `requireAnyModuleAccessJson()`.** The knowledge-base chat is offered in Knowledge *and* in the ticket reading pane. Gating it on one breaks the other; gating it on nothing lets anyone with a login spend your AI budget.

6. **Converting a module is an audit of it.** Every single conversion found something — unguarded endpoints, dead endpoints, a settings page with no module check at all, and bugs with nothing to do with permissions (saving the Knowledge recycle-bin retention silently wiped the email settings). **Expect to find, not merely to move.**

---

## Why capabilities are an enum, not strings

Misspell a capability in a guard:

```php
requireCapabilityJson('lms.mange');     // 'mange', not 'manage'
```

This does **not** error. It fails **closed**, exactly as designed — a permanent, polite `403: You do not have permission…`, which reads exactly like a deliberate policy decision.

Now the part that makes it dangerous:

- **`analystHasCapability()` short-circuits to `true` for `is_admin` *before* it ever compares the string.** You are an admin. **Every test you run passes.** The `is_admin` bypass — the thing that makes deny-by-default safe — is also the thing that hides this bug from the only person who could fix it.
- **The user can't tell it's a bug.** They see a well-worded "you do not have permission". They don't file a bug report; they ask to be made an admin. If someone obliges, the typo has just become a **privilege escalation**.
- **It never self-corrects.** Nothing logs it. Nothing alerts. It can sit in a release for a year.

So:

```php
requireCapabilityJson(Cap::LMS_MANGE);
//  Error: Undefined constant Cap::LMS_MANGE

requireCapabilityJson('lms.manage');
//  TypeError: requireCapabilityJson(): Argument #1 must be of type Cap, string given
```

Same typo. **Loud, immediate, at the call site, on the first request that touches the line — and it fires for the admin too**, because the error happens *before* the bypass can hide it. Your editor red-underlines it before you save.

Since **4.0** (PHP 8.1 floor) `Cap` is an **enum**, so the second line fails too: every guard is typed `Cap` and refuses a string outright. Until then `Cap` was a class of constants, which made the typo loud but could not stop someone handing a guard a string.

That is the whole reason `includes/capabilities.php` exists. **Always `Cap::`.**

### The rule that comes with the enum

An enum is not a string. Echoed, or used as an array key, it errors loudly - fine. But **compared with a string** (`===`, `in_array()`, a `switch`) it is **silently false**: a check quietly denies, or a safeguard is quietly skipped. So the rule is mechanical:

| Where | Write |
|---|---|
| A guard's argument | `requireCapabilityJson(Cap::TICKETS_SLA)` - the bare case |
| Anywhere else - a manifest, `settings_keys.php`, `data-capability="..."`, an array | `capKey(Cap::TICKETS_SLA)` - the stored string |
| A string (a manifest value, a DB row) going into a guard | `requireCapabilityJson(Cap::from($tab['cap']))` - throws on an unknown key |
| A key a person or the database supplied | `Cap::fromKey($key)` - the trust boundary, through `capAliases()`; `null` if unknown |

⚠️ **`capKey(Cap::X)`, never `Cap::X->value`.** They mean the same on PHP 8.1, but reading a property straight off a class constant is PHP 8 *syntax*: a settings page holding it would not even parse on an old PHP, so `includes/php_version_guard.php` could never say "this needs PHP 8.1". The 4.0 work did exactly this on 46 pages before CI caught it.

**`tests/cap-enum-usage.php`** checks every `Cap::` in the codebase against this table with PHP's tokenizer, and that every guard is typed `Cap`. The enum's own methods - `label()`, `module()`, `isSensitive()`, `isUmbrella()`, `isEveryday()`, `Cap::forModule()`, `Cap::fromKey()` - read the same registry as the string helpers (`capLabel()` and the rest), which stay for keys that arrive as strings.

---

## You write two things. Everything else is generated.

This is the single most important thing on the page, so here it is up front.

To add a permission, you write it down **twice — and only twice**:

```php
// ── 1. THE NAME ──  includes/capabilities.php, inside enum Cap
case ASSETS_VCENTER = 'assets.vcenter';
```

```php
// ── 2. THE DETAILS ──  asset-management/settings/manifest.php
[
    'id'           => 'vcenter',
    'cap'          => capKey(Cap::ASSETS_VCENTER),               // a string: manifests are data
    'label_key'    => 'asset-management.settings.tab_vcenter',   // the TAB's name
    'grant'        => 'Configure the vCenter connection, including its credentials',
    'sensitive'    => true,                                       // reaches credentials → badged
    'setting_keys' => ['vcenter_server', 'vcenter_user', 'vcenter_password'],
]
```

### Every field a tab can carry

| Field | Required | What it is |
|---|---|---|
| `id` | ✔ | The tab's DOM id. Its panel is `<id>-tab` (but check — see the note below). |
| `cap` | ✔ | The capability to see and use it, as `capKey(Cap::X)`. **`null` = a personal preference, not administration**: always visible, never gated, contributes no capability. |
| `label_key` | one of these two | i18n key for the tab's **name** on the tab bar. |
| `label` | | A **plain string**, for a module that isn't translated. Problem Management's tab bar is hardcoded English; half-translating it in the manifest would be worse than being honest. Use `label_key` wherever the module *is* translated. |
| `grant` | ✔ (unless `cap` is null) | Plain-English description of the **permission**, shown in System → Roles. Not the tab's name — what holding it lets you do. |
| `sensitive` | | `true` if it reaches **credentials, email, money or the audit trail**. Badges the tick-box. |
| `setting_keys` | | The `system_settings` keys this tab writes through a shared endpoint. This is what makes per-key authorisation work — see [step 5](#5-move-the-setting-keys-into-the-manifest). |

> [!NOTE]
> **Not every module follows the same conventions**, and the renderer accommodates that rather than pretending otherwise:
> - **The tab switcher isn't always called `switchTab()`.** Problem Management's is `pmsTab()`. Pass it: `renderSettingsTabBar($visibleTabs, $activeTabId, 'pmsTab')`.
> - **The panel id isn't always `<id>-tab`.** Problem Management uses `id="tab-statuses"`, not `statuses-tab`. Check the markup before you wrap the panels — a converter that assumes the convention will silently render a tab bar whose tabs open nothing.

**That's the whole job.** From those two, the code generates:

```
       THE NAME              THE DETAILS
   (capabilities.php)   (the module's manifest)
          │                        │
          └───────────┬────────────┘
                      ▼
   ┌──────────────────────────────────────────────┐
   │  the tick-box on System → Roles              │   ← capRegistry()
   │  its description and its "sensitive" badge   │   ← capRegistry()
   │  the module heading it sits under            │   ← capModules()
   │  the tab, rendered only for those who hold it│   ← the manifest renderer
   │  which stored settings that tab may write    │   ← settingKeyOwners()
   └──────────────────────────────────────────────┘
```

No migration, no schema change, nothing to register anywhere. Manifests are found by a glob.

### Why two and not one?

Because **the name has to be a real enum case**, and a case has to exist in the code before it runs. You cannot conjure one out of a data file without a build step, and FreeITSM deliberately has none — you drop it in a web root and it runs.

And that case is not ceremony: it is *the entire safety property*. `Cap::ASSETS_VCENTER` misspelled is an **immediate fatal error**. `'assets.vcentre'` misspelled is a **silent, permanent 403 that you, as an administrator, will never see** (below). So the second "list" is the one thing worth having.

**Two is therefore the floor.** If you ever find yourself writing a capability's details in a *third* place, stop — derive it instead.

> **It used to be four**: the name, its description, the tab layout, and the setting-key map, each written out separately, with an automatic check to catch them drifting apart. Needing that check *was* the bug. Don't reintroduce it.

### The one way they can still drift

A `Cap::` case that **no manifest claims**. Derivation can't catch that, because the case is the hand-written half — so it's checked instead.

It matters. An unclaimed case is a capability nobody can be granted, so any guard using it **403s everyone except administrators, permanently** — and *invisibly to the administrator*, who bypasses the check. It's the same silent-denial failure as a typo, arriving through a different door.

`capSelfCheck()` catches exactly this (plus a manifest inventing a capability with no case behind it, a missing description, two umbrellas in one module, and a dangling alias). It runs inside **[D005](#the-audit-d005)**.

---

## The moving parts

Reference; you rarely touch most of these.

| Piece | Where | Job |
|---|---|---|
| **The name** | `Cap` class in `includes/capabilities.php` | ✍️ **Hand-written.** The type. Every guard names one of these. |
| **The details** | `<module>/settings/manifest.php` | ✍️ **Hand-written.** Tabs, their capabilities, descriptions, sensitivity, and the settings they write. |
| **Registry** | `capRegistry()`, `capModules()` | ⚙️ *Derived.* Generates the Roles picker. |
| **Setting keys** | `settingKeyOwners()` in `includes/settings_keys.php` | ⚙️ *Derived* from the manifests — plus a short **permanent list** for the **System** module's keys (the security policy, SSO, module colours). System is deliberately not split into capabilities, so those resolve to `is_admin`. Not a to-do; not a duplicate. |
| **Renderer** | `includes/settings_manifest.php` | ⚙️ Renders the tab bar from the manifest. |
| **Resolver** | `getAnalystCapabilities()` / `analystHasCapability()` | What an analyst holds: their roles + their teams' roles, umbrellas expanded. `is_admin` → all. Cached per request. |
| **Guards** | `requireCapability()` / `requireCapabilityJson()` | Enforce on a page / API. Authoritative, fail closed. |
| **Aliases** | `capAliases()` | Retired name → current name, so a rename doesn't strip existing grants. |
| **Self-check** | `capSelfCheck()` | Catches the one drift derivation can't (above). |
| **Audit** | **D005** (System → Debug tools) | Finds the guard nobody wrote. See [the audit](#the-audit-d005). |

Mark `'sensitive' => true` for anything reaching **credentials, email, money, or the audit trail** — it badges the tick-box.

### How a guard refuses (4.0)

`requireCapabilityJson()` and `requireActionJson()` refuse through **`rbacRefuseJson($status, $error, $code = null)`** - HTTP 401 or 403, `Content-Type: application/json`, `{"success": false, "error": ...}` - and `requireCapability()` through **`rbacRefusePage($location)`**, a redirect. Both are declared `never`: PHP holds them to not returning, so code after a refusal cannot run by accident. Use them rather than writing `http_response_code(403); echo ...; exit;` again. Domains and Files have their own `domainApiFail()` / `filesApiFail()`, also `never`.

### Everyday work: a manifest's `actions` (3.8.0)

A permission that is **not a settings tab** - designing a form, choosing a change's approvers, approving a template - goes in the manifest's `actions` list beside `tabs`, still with its own `Cap::` case. `capRegistry()` reads both, `capSelfCheck()` counts an action as a claim, the Roles screen shows actions under **Everyday work**, and the module umbrella covers them as it covers tabs.

```php
'actions' => [
    [
        'cap'      => capKey(Cap::FORMS_DESIGN),
        'grant'    => 'Create, edit, publish and delete forms, including who approves them and what happens next',
        'restrict' => ['setting' => 'forms_design_restricted', 'value' => '1'],   // null = always applies
    ],
],
```

Guard an action with **`analystMayAct($conn, $analystId, Cap::X)`** / **`requireActionJson(Cap::X)`**, never `analystHasCapability()`. `analystMayAct()` is true for everyone until the action's `restrict` setting holds its value - because a deny-by-default permission added to an existing install would take the ability from everybody who has it today. An action with `'restrict' => null` (approving a template) always applies.

> 🔑 **TRAP: actions are for POWERS.** Separation of duties - not approving your own change - is not a power, must not go through `analystMayAct()`, and must not let `is_admin` past. It lives in `changeApprovalIsIndependent()`.

### A tab others may see: `also_visible_to` (3.8.0)

A tab can list capabilities that may **see** it without holding its own: `'also_visible_to' => [capKey(Cap::CHANGES_TEMPLATES_APPROVE)]` lets a template approver read the versions they approve. Saving is still the tab's capability, checked by its endpoints.

## Renaming a capability

The key exists in exactly one place (its case), so change the value and add an alias:

```php
case ASSETS_VCENTER = 'assets.vcenter';             // was 'assets.vcentre'

function capAliases(): array {
    return ['assets.vcentre' => capKey(Cap::ASSETS_VCENTER)];
}
```

Grants already in `rbac_role_capabilities` keep working — `capFromKey()` maps the old key on read. **Without the alias they are silently dropped** (safe, but the role quietly loses access and nobody is told).

## Removing a capability

Delete the case and its registry entry, and **delete every guard that referenced it** — the case no longer exists, so those call sites now error, which is exactly what you want: they can't be missed. Any leftover DB rows are ignored (`capFromKey()` returns `null` for an unknown key), so tidying `rbac_role_capabilities` is cosmetic.

---

## Converting a module to per-tab permissions

The worked example is **Asset Management** (#830) — 8 tabs, 7 capabilities, 16 endpoints. Follow this order.

### 1. Declare the capabilities

One per settings tab, plus a `<module>.manage` umbrella. Umbrella = `'umbrella' => true`; holding it satisfies every capability in that module, so the ordinary "administrator of this module" role stays one tick.

### 2. Write the manifest

```php
// asset-management/settings/manifest.php
require_once __DIR__ . '/../../includes/capabilities.php';

return [
    'module' => 'assets',
    'tabs'   => [
        ['id' => 'asset-types', 'cap' => capKey(Cap::ASSETS_TYPES),   'label_key' => 'asset-management.settings.tab_asset_types'],
        ['id' => 'vcenter',     'cap' => capKey(Cap::ASSETS_VCENTER), 'label_key' => 'asset-management.settings.tab_vcenter',
         'sensitive' => true,
         'setting_keys' => ['vcenter_server', 'vcenter_user', 'vcenter_password']],

        // A per-analyst display preference, not administration. Never gated.
        ['id' => 'left-panel',  'cap' => null,                'label_key' => 'common.left_panel.tab'],
    ],
];
```

`'cap' => null` is how a tab says *"I am a personal preference, not administration"*. Only the left-panel tab qualifies today. Making that an explicit declaration — rather than a judgement call buried in a page — is the point.

`setting_keys` documents which `system_settings` keys the tab writes. **The enforcement for those lives in `settings_keys.php`** (step 5) — declaring them here does not guard them.

### 3. Render the page from the manifest

```php
require_once '../../includes/settings_manifest.php';
requireModuleAccess('assets');

$settingsManifest = require __DIR__ . '/manifest.php';
$visibleTabs      = settingsVisibleTabs(connectToDatabase(), (int) $_SESSION['analyst_id'], $settingsManifest);
$activeTabId      = settingsFirstTabId($visibleTabs);
```

```php
<?php renderSettingsTabBar($visibleTabs, $activeTabId); ?>

<?php if (settingsTabVisible($visibleTabs, 'vcenter')): ?>
<div class="tab-content<?php echo $activeTabId === 'vcenter' ? ' active' : ''; ?>"
     id="vcenter-tab" data-capability="<?php echo capKey(Cap::ASSETS_VCENTER); ?>">
    …
</div>
<?php endif; ?>
```

A panel the analyst lacks is **not emitted at all** — not hidden. There is no DOM to un-hide.

> [!WARNING]
> **Make the `active` class conditional on `$activeTabId`.** Settings pages hard-code `class="tab-content active"` on their *first* tab. If that tab isn't visible to this analyst, they get a settings page with **no panel showing at all**. `settingsFirstTabId()` gives you the first *visible* tab; use it on both the tab bar and the panels.

The `data-capability` attribute is a **label, not a lock**. It exists so the page is machine-readable (for the coverage report). Tabs with no capability get `data-capability="none"` rather than being left bare, so "personal preference" is distinguishable from "someone forgot to declare one".

### 4. Guard the write endpoints

```php
session_start(['read_and_close' => true]);
require_once '../../config.php';                 // MUST precede any guard that connects
require_once '../../includes/functions.php';
require_once '../../includes/rbac.php';
header('Content-Type: application/json');

if (!isset($_SESSION['analyst_id'])) { /* 401 */ }

requireModuleAccessJson('assets');               // Layer 1
requireCapabilityJson(Cap::ASSETS_VCENTER);      // Layer 2 — before any write
```

> [!WARNING]
> **`config.php` before the guard.** The guards connect to the database, which needs the `DB_*` constants. Require the guard before `config.php` and you get `Undefined constant "DB_SERVER"`.

> [!WARNING]
> **The "list before the guard" trap.** A GET that returns early — a catalogue list, say — placed *above* the guard line is effectively ungated. When an endpoint is management-only, put the guard **before** any early-returning branch. This bit the LMS's `courses.php`: its list sat above the guard, so any logged-in analyst could enumerate every course.

### 5. Move the setting keys into the manifest

If the module's tabs save through a **shared** endpoint, list those keys under `'setting_keys'` on the tab that owns them. The ownership map derives the rest, and that is what makes per-key authorisation work.

**Shared endpoints turned out to be a recurring shape, not a one-off** — expect one:

| Shared endpoint | Serves |
|---|---|
| `api/settings/save_system_settings.php` | Assets (warranty/vCenter/Intune), the System areas |
| `api/system/ai/*` | the AI settings panel, shared by **seven** modules (authorised per *namespace*) |
| `api/tasks/save_settings.php` | Tasks' Calendar, Card and Tags tabs |
| `api/knowledge/save_email_settings.php` | Knowledge's Email and Recycle-bin tabs (and, by a legacy path, its AI keys) |

A key that **no module claims is refused outright**, which is what keeps a generic writer out of the other ~70 keys in `system_settings` that have their own dedicated endpoints (branding, cron tokens, `local_login_enabled`, `module_permission_mode`). If you add a new setting to a tab and forget to declare it, **saving that tab fails loudly** — which is the intended direction. Loud beats open.

> The short list that remains hard-coded in `settings_keys.php` is the **System** module's keys (security policy, SSO, module colours). That is permanent, not a to-do: System is deliberately administrator-only.

### 6. Run the audit

**D005** (System → Debug tools) runs `capSelfCheck()` and re-scans every endpoint. It will tell you if you left a capability nobody enforces, a guard nobody wrote, or a case no manifest claims.

---

## The traps (all of these are real; all of them bit)

### A `get_*` endpoint that isn't a read

`api/assets/get_vcenter.php` **performs the vCenter sync** despite its name, and is called by the operational **Servers** page. Gating it on `assets.vcenter` would have broken Servers for every non-manager.

**Check callers, not names.** `grep -rl "<endpoint>" --include=*.php --include=*.js .` before you guard anything.

### Endpoints with no guard at all

Converting a module is an **audit** of it. Expect to *find* holes, not merely move them. Asset Management turned up:

- **six Intune endpoints** — including `sync.php` — that checked only "are you logged in", so any analyst could trigger a **full sync of the Intune tenant**;
- **`debug_vcenter.php`**, which had no module guard whatsoever and dumps every raw field vCenter returns.

Before you start, list the module's endpoints and classify every one: capability-guarded / module-access-only / **nothing**. The last column is the interesting one.

### Reads the everyday module depends on

`get_asset_types.php` is called by the settings page **and** by the asset list, which needs type names for its filters. Guard it and the module breaks for everyone. This is the single easiest thing to get wrong.

### A guard whose code was never loaded — and PHP calls it a 200

**The nastiest one, because your test will tell you it passed.**

Add `requireCapabilityJson(Cap::X)` to an endpoint but forget to `require` `includes/rbac.php`, and the endpoint doesn't refuse anybody — it **dies**:

```
Fatal error: Uncaught Error: Call to undefined function requireCapabilityJson()
```

That is worse than no guard at all. The endpoint *looks* protected, and instead it is broken **for everyone, administrators included**. And here is the sting:

> **PHP serves a fatal error as HTTP 200.**

So a verification that checks status codes — which is the obvious thing to write — reports a cheerful **PASS** on a completely broken endpoint. That is exactly how it slipped through on Change Management: `save_field_layout.php` happens to require its includes with `__DIR__ . '/../../…'` rather than a relative path, so an automated insertion of the `rbac.php` require missed it, and the test said 200.

**Two defences, use both:**

1. **[D005](#the-audit-d005) checks for it statically** and reports it as **BROKEN**, above every other finding. Run it after adding guards.
2. **Never verify a guard by status code alone.** Read the response body and treat a fatal as a failure:

```bash
body=$(curl -s -X POST -b "PHPSESSID=$s" "$url" -d '{}')
echo "$body" | grep -qiE "Fatal error|Uncaught" && echo "💥 BROKEN"
```

### A script that edits files — and CRLF

Automating a guard insertion across many endpoints is sensible. Just know that **line endings are not uniform in this repo**: `api/messaging/*` is CRLF, most of `api/tickets/*` is LF.

A script that searched for `"}\n"` therefore found nothing in the CRLF files, `strpos()` returned `false`, `false + 2` evaluated to `2`, and the guard was spliced **into the middle of `<?php`** in ten files.

And here is why that was nearly fatal: **they still passed `php -l`.** Short open tags made the mangled `<?` valid, so the syntax check was green on ten thoroughly broken files. It was the three-actor HTTP test that caught it — an endpoint returned `200` to someone who should have been refused.

If you script an edit: match `\r?\n`, and afterwards assert every file still begins with `<?php`.

### The audit can hide a hole as well as find one

D005 once reported `db_verify.php` — the endpoint that **creates and alters every table in the database** — as *"signature-authenticated"*, because it scanned for the word `relay_secret` anywhere in the file and `db_verify` declares a `relay_secret` **column** in its schema definitions. It had no permission check at all.

Two lessons, both now fixed in the tool:

- **Match the call, not the word.** `hash_equals(`, not `hash_equals`.
- **Check your write-detection covers what you think it does.** The same tool classed `db_verify` as a *read*, because its SQL patterns included `ALTER TABLE` and `DROP TABLE` but not `CREATE TABLE`.

A scanner that mistakes a column name for a guard is worse than no scanner: it hides the very hole it exists to find. **When you extend D005, test it by deliberately breaking something and confirming it complains.**

### A side-effecting endpoint in a happy-path test

When testing "does the admin still get a 200", **pick a read**. Calling `api/intune/sync.php` as an admin runs a *real sync against the live tenant*. (Ask me how I know.)

---

## The audit (D005)

**System → Debug tools → Endpoint permission coverage.** Run it after adding endpoints, after converting a module, and before a release.

Here is the thing worth internalising: **making capabilities type-safe catches a *misspelled* permission. Nothing catches one somebody simply forgot to write.** No language feature saves you from a line that isn't there. And that omission is not hypothetical — it is how, in this codebase:

- any logged-in analyst could rewrite the vCenter credentials and switch off brute-force lockout (`save_system_settings.php`, #829);
- any analyst could trigger a full sync of the Intune tenant (#830);
- **all 49** of the RFP Builder's endpoints were reachable by anyone logged in, while its *pages* were correctly gated (#833);
- an unauthenticated caller could forge audit-log entries attributed to any analyst (#834);
- an LMS *learner* could open the course-authoring settings (#836).

Every one of those was found **by hand, by accident, while looking for something else.** D005 is the systematic version: it reads ~590 endpoints in about two seconds and reports what actually guards each — a capability, administrator-only, module access, an API key, a webhook signature, a URL token, "logged in and nothing more", or **nothing at all** — ranked by how much damage the gap allows.

**If you add an auth mechanism, teach D005 about it.** Its first run produced five criticals of which *four were false alarms* — endpoints that were perfectly well guarded by a method it didn't recognise. A scanner that cries wolf is ignored within a week, and then it protects nothing. The same goes for `d005ByDesign()`: an endpoint that legitimately only needs "is a human logged in" (your own password, your own MFA) is declared there **with a reason**, so the finding list stays short enough to act on. Add to it only when the endpoint genuinely acts on the *caller's own account* — if you're adding something because "it's probably fine", it isn't; guard it instead.

---

## Testing a conversion

Three actors, over real HTTP. A forged session is enough:

```bash
# write a session file, then curl with its id
printf 'analyst_id|i:39;analyst_name|s:6:"jsmith";' > c:/wamp64/tmp/sess_js
curl -b "PHPSESSID=js" http://localhost/freeitsm-app/asset-management/settings/
```

| Actor | Must see | Must be refused |
|---|---|---|
| **Admin** | every tab; every endpoint works | nothing |
| **Granted one capability** (e.g. `assets.locations`) | exactly that tab + any preference tabs; its endpoint works | every other endpoint, **including the setting keys** of tabs they lack |
| **Module access, zero capabilities** | only the preference tabs — **and their entire everyday job, untouched** | every settings write |

> [!WARNING]
> **Check the response BODY, not the status code.** A PHP fatal — including the "guard not loaded" bug above — is served as **HTTP 200**, so a status-only check reports a broken endpoint as a pass. The admin row of that table is the one that catches it: if an admin gets anything other than the endpoint's normal response, the guard is broken, not working.

Then check the **umbrella**: a role with only `<module>.manage` ticked must expand to every tab and every endpoint.

And confirm the panels are **absent from the HTML**, not hidden:

```bash
curl -s -b "PHPSESSID=js" .../settings/ | grep -o 'data-tab="[a-z-]*"'
```

---

## Database notes

The four `rbac_*` tables are created by **[Database Verify](System)** and mirrored in `database/freeitsm.sql`. Per the house rule, the `$schema` array in `api/system/db_verify.php` builds **columns + primary key only** — **unique indexes and foreign keys are added separately** (in `$uniqueIndexes` and the FK loop) and in `freeitsm.sql`. The join tables cascade on delete, so removing a role, analyst or team cleans up its assignments.

Adding a capability needs **no database change at all** — the registry is code.

## Checklist — converting a module

- [ ] One `Cap::` case per settings tab, plus a `<module>.manage` umbrella.
- [ ] `php tests/cap-enum-usage.php` - every `Cap::` is a guard's argument or inside `capKey()`.
- [ ] `<module>/settings/manifest.php` written: every tab has a `cap`, a `label_key` and a `grant`; `sensitive` set on anything touching credentials/email/money; personal-preference tabs declared `'cap' => null`.
- [ ] Settings page renders the tab bar from the manifest; each panel wrapped in `settingsTabVisible()`; **`active` class conditional on `$activeTabId`**.
- [ ] Every settings **write** endpoint guarded — **above** any early return.
- [ ] Every module endpoint classified in D005; anything unguarded is fixed, not ignored.
- [ ] Operational **reads** left on module access. Callers checked, not names.
- [ ] Setting keys listed on their tab; the module's block removed from the residual list in `settings_keys.php`.
- [ ] **D005 clean** (registry self-check passes; no new findings).
- [ ] Verified over HTTP with three actors + the umbrella.
- [ ] Changelog the tightening, and any hole you closed on the way.

## Related pages

- **[Roles & Permissions](Roles-and-Permissions)** — the model and how it's enforced
- **[Module Access — Developer Guide](Module-Access-Developer-Guide)** — the Layer-1 twin
- **[Admin Access Control](Admin-Access-Control)** — the `is_admin` gate
- **[Raising the PHP floor to 8.1](Raising-the-PHP-Floor)** — why it was constants until 4.0, and what the enum bought
- **[Security](Security)** — the whole picture
