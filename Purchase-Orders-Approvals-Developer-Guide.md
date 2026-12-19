# 🛠️ Purchase orders approvals - Developer Guide

How approvals for purchase orders (stage 2 of [discussion #559](https://github.com/edmozley/freeitsm/discussions/559), shipped in **7.0.0**) are built: the generic approval engine, the rules it shares with catalogue requests, and everything a PO does when its approval moves. For what it does on screen, see [Purchase orders](Purchase-Orders#approvals); for the rest of the module, [Purchase orders - Developer Guide](Purchase-Orders-Developer-Guide); for the API contract, [REST API: Purchase orders](REST-API-Purchase-Orders#approvals).

The one idea to hold on to: **the rules are shared, the record is not.** Who may decide a step, "Only when", team votes, Stuck, owners and deputies live in one file that catalogue requests and POs both call. Where a PO's approval *stands* - its steps, round, votes, sign-offs and history - lives in four generic tables keyed by *what is being approved* (`subject_type`, `subject_id`), not by `purchase_order_id`. A later module plugs in with one line and a class; it never copies the engine.

---

## Why it is built this way

The decision, its alternatives and the eight rules against being boxed in are in the design page: [Stage 2 - how approvals are built (decided 19 Dec 2026)](Purchase-Orders-Design#stage-2---how-approvals-are-built-decided-19-dec-2026). Read it before changing anything here. In short:

- **Option A, "share the rules, own record"**, was picked over reworking the catalogue engine into a generic one. The catalogue engine (`includes/catalogue_approvals.php`, `catalogue_approval_steps.php`, `catalogue_approval_people.php`) keeps its state on the `form_submissions` row itself; making it generic would have touched every catalogue approval path on installs that use it every day.
- The danger of option A is drift (two engines that slowly disagree) and a PO-only design the next module has to copy. The eight rules answer that, and this guide points at the code that keeps each one:

| # | Rule | Where it is kept |
|---|---|---|
| 1 | The record is generic, keyed by subject | `approvals.subject_type` + `subject_id`; `APPROVAL_SUBJECTS` in `includes/approvals.php` |
| 2 | The rules live in one place | `includes/approval_rules.php`, called by both engines |
| 3 | "Only when" takes plain field => value | `approvalConditionApplies($when, $answers, $labels)`; a PO feeds it through `approvalFields()` |
| 4 | One Waiting for me list | `approvalWaitingFor()` - the PO dashboard tile, Forms -> Approvals, the portal, Watchtower and the AI all read it |
| 5 | Every sign-off records everything | `approval_signoffs`: who, when (UTC), IP, typed name, note, decision, round, step number and name |
| 6 | The chain is snapshotted when it starts | `approvals.steps` - editing or deleting a chain never touches a running approval |
| 7 | A condition on the total names its currency | `approvalNormaliseWhen()` keeps `currency`; `approvalConditionApplies()` makes a currency mismatch *run* the step |
| 8 | Votes are counted per round | `approvals.round`; returning ends the round, resubmitting starts a new one |

Smaller decisions made while building it (what is locked while a PO waits, who may approve their own, where Waiting for me shows, portal documents, the signed record and its PDF, after-approval lock or warn, a record on rejection) are rows in the design page's [Decisions](Purchase-Orders-Design#decisions) table, dated 19 Dec 2026.

---

## Files

| File | What |
|---|---|
| `includes/approval_rules.php` | 🔴 The shared RULES: `approvalNormaliseWhen`, `approvalConditionApplies`, `approvalNormalisePersonOrTeam`, `approvalAnalystIsUser`, `approvalTeamMembers`, `approvalTeamStuck`, `approvalOwnerPeople`, `approvalDeputyOptions`. Catalogue requests and POs both call them |
| `includes/approvals.php` | 🔴 The generic ENGINE: chains, `approvalStart` / `Decide` / `Resubmit` / `Withdraw` / `Reopen` / `Override`, `approvalView`, `approvalWaitingFor`, `approvalDeleteFor`, and the subject registry `APPROVAL_SUBJECTS` |
| `includes/services/purchase_orders.php` | 🔴 `PurchaseOrdersService` - the subject methods (`approvalContext`, `approvalFields`, `approvalCanSee`, `approvalChanged`), the actions (`sendForApproval`, `decideApproval`, `resubmitApproval`, `withdrawApproval`, `overrideApproval`, `reopenApproval`, `remindApproval`), `afterApprovalChange`, `tellApproval`, `writeApprovalRecord`, `approvalRecordHtml`, `saveApprovalPdf`, `portalApprovals`, `portalDocumentVersion`, `decideApprovalAsPerson`, `watchtowerSummary`, categories, and the locks in `save()` |
| `api/purchase-orders/po.php` | 🟡 The PO page's endpoint: `decide_approval`, `override_approval` (module only - the service checks who), then `send_approval`, `resubmit_approval`, `reopen_approval`, `save_approval_pdf`, `remind_approval`, `withdraw_approval` (Register) |
| `api/purchase-orders/settings.php` | 🟡 Settings -> Approvals (`chain_save`, `chain_delete`, `chain_move`, `save_approval_settings`) and Categories |
| `api/self-service/po_approvals.php` | 🟡 The portal: the POs waiting on a person, `decide`, and the documents door (`action=download`) |
| `api/v1/resources/purchase_orders.php` | 🟡 REST: `GET`/`POST /purchase-orders/{id}/approval`, `.../decision`, `.../withdraw`, `.../resubmit`, `.../reopen` |
| `includes/mcp/tools.php` | 🟡 `get_purchase_order` (with its approval, no IP addresses) and `purchase_orders_waiting_for_me` - read only |
| `workflow/includes/engine.php` | 🟡 Five `purchase_order.*` triggers, their fields, and the actions `set_po_status` and `link_po_to_ticket` |
| `assets/js/purchase-orders.js` | The Approval card (`approvalCard`, `wireApproval`) and the record's PDF (`recordPdf`, via `window.FitsmPdf`) |
| `assets/js/purchase-orders-settings.js` | The chain editor (steps, "Only when" with a currency, fallback, status per step) |
| `forms/approvals.php` | 🟢 POs waiting on me, above the catalogue's own grid |
| `self-service/approvals.php`, `self-service/includes/header.php`, `self-service/index.php` | 🟢 The portal's Approvals page, its tab and the home banner count |
| `includes/watchtower_queries.php`, `includes/watchtower_extension_cards.php` | 🟢 The Purchase orders card |
| `includes/po_delivery_calendar.php` | 🟢 Expected deliveries on the Calendar (a setting, off) |
| `includes/report_packs/blocks_purchase_orders.php` + `blocks.php` | 🟢 Four Report Pack blocks (`po.kpis`, `po.spend`, `po.approval_times`, `po.list`) |
| `includes/services/notifications.php` | 🟢 The event types `purchase_order.awaiting` and `purchase_order.decided` (both on by default) |
| `tests/purchase-order-approvals.php` | 111 checks, end to end through the service |
| `tests/purchase-orders-api.php` | 33 checks over HTTP, 9 of them the approval routes |

🔴 the rules and the engine · 🟡 adapters · 🟢 other places that show approvals

---

## The schema

Four generic tables and one PO table, all in `database/freeitsm.sql` and `includes/db_verify_schema.php`. `approvalsReady()` checks all four exist before anything uses them, so an install that has not run Database Verification yet gets "Run Database Verification to switch approvals on." instead of an SQL error.

### `approval_chains` - a module's named chains

```sql
CREATE TABLE IF NOT EXISTS `approval_chains` (
    `id`                INT NOT NULL AUTO_INCREMENT,
    `subject_type`      VARCHAR(40) NOT NULL,          -- purchase_order
    `name`              VARCHAR(100) NOT NULL,
    `steps`             MEDIUMTEXT NOT NULL,           -- JSON list, the catalogue's step shape plus status_id
    `applies_when`      TEXT NULL,                     -- JSON "Use this chain when"; NULL = any record
    `display_order`     INT NOT NULL DEFAULT 0,
    `is_active`         TINYINT(1) NOT NULL DEFAULT 1,
    `created_datetime`  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `updated_datetime`  DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    `is_demo`           TINYINT(1) NOT NULL DEFAULT 0,
    PRIMARY KEY (`id`),
    KEY `idx_approval_chains_subject` (`subject_type`, `is_active`, `display_order`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

No chain is seeded: a new install shows "No approval chain is set up yet" on the PO until an administrator adds one.

### `approvals` - one run of approval for one record

```sql
CREATE TABLE IF NOT EXISTS `approvals` (
    `id`                    INT NOT NULL AUTO_INCREMENT,
    `subject_type`          VARCHAR(40) NOT NULL,
    `subject_id`            INT NOT NULL,
    `chain_id`              INT NULL,
    `chain_name`            VARCHAR(100) NULL,
    `steps`                 MEDIUMTEXT NOT NULL,       -- the snapshot, with skipped / skip_detail per step
    `status`                VARCHAR(12) NOT NULL DEFAULT 'pending',   -- pending | returned | approved | rejected | withdrawn
    `step_no`               INT NULL,
    `round`                 INT NOT NULL DEFAULT 1,
    `approver_id`           INT NULL,                  -- the current step: a named analyst...
    `team_id`               INT NULL,                  -- ...or a team...
    `approvals_required`    INT NULL,
    `rejections_required`   INT NULL,
    `exclude_requester`     TINYINT(1) NOT NULL DEFAULT 1,
    `approver_kind`         VARCHAR(20) NULL,          -- ...or people: manager | cc_owner (decided in the portal)
    `cost_centre_id`        INT NULL,                  -- the cost centre an owner step goes to
    `requester_user_id`     INT NULL,                  -- the record's Requested by (users) - never decides
    `sent_by_analyst_id`    INT NULL,                  -- who sent it for approval - never decides (unless a step allows)
    `before_state`          VARCHAR(40) NULL,          -- the record's status before, for Withdraw
    `step_datetime`         DATETIME NULL,             -- when the current step was reached (UTC)
    `reminded_datetime`     DATETIME NULL,
    `started_datetime`      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `finished_datetime`     DATETIME NULL,
    -- The signed record (slice 6): ...
    `record_data`           MEDIUMTEXT NULL,
    `record_item_id`        INT NULL,
    `record_sha256`         CHAR(64) NULL,
    `pdf_item_id`           INT NULL,
    `subject_snapshot`      TEXT NULL,
    `is_demo`               TINYINT(1) NOT NULL DEFAULT 0,
    PRIMARY KEY (`id`),
    KEY `idx_approvals_subject` (`subject_type`, `subject_id`),
    KEY `idx_approvals_person` (`status`, `approver_id`),
    KEY `idx_approvals_team` (`status`, `team_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

- **The current step's policy is copied into the row** (`approver_id`, `team_id`, the two thresholds, `exclude_requester`, `approver_kind`, `cost_centre_id`). The indexes `idx_approvals_person` and `idx_approvals_team` are what make `approvalWaitingFor()` cheap: it finds candidates by column, then asks the rules.
- **`status` has one more value than the column comment lists**: `reopened`, set by `approvalReopen()`. A record has many `approvals` rows over its life (withdrawn, reopened, sent again); `approvalLatest()` always reads the newest.
- `record_data`, `record_item_id`, `record_sha256`, `pdf_item_id` and `subject_snapshot` are the [signed record](#the-signed-record).

### `approval_signoffs` - every decision

```sql
CREATE TABLE IF NOT EXISTS `approval_signoffs` (
    `id`                INT NOT NULL AUTO_INCREMENT,
    `approval_id`       INT NOT NULL,
    `round`             INT NOT NULL,
    `step_no`           INT NULL,
    `step_name`         VARCHAR(100) NULL,
    `analyst_id`        INT NULL,                      -- staff...
    `user_id`           INT NULL,                      -- ...or a person in the portal
    `decision`          VARCHAR(12) NOT NULL,          -- approved | rejected | returned
    `typed_name`        VARCHAR(150) NOT NULL,
    `comment`           TEXT NULL,
    `ip_address`        VARCHAR(45) NULL,
    `is_override`       TINYINT(1) NOT NULL DEFAULT 0, -- an administrator decided without the votes
    `decided_datetime`  DATETIME NOT NULL,
    `is_demo`           TINYINT(1) NOT NULL DEFAULT 0,
    PRIMARY KEY (`id`),
    UNIQUE KEY `uq_approval_signoffs_analyst` (`approval_id`, `round`, `analyst_id`),
    UNIQUE KEY `uq_approval_signoffs_user` (`approval_id`, `round`, `user_id`),
    CONSTRAINT `fk_approval_signoffs_approval` FOREIGN KEY (`approval_id`) REFERENCES `approvals` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

The two UNIQUE keys are the "one sign-off per person per round" rule, enforced by the database: a second vote is a `23000` error, which `approvalDecide()` turns into "You have already signed this step." Because MySQL allows many NULLs in a UNIQUE key, a staff sign-off (user_id NULL) and a portal one (analyst_id NULL) never collide - and nor do override rows, which carry neither (see [Override](#override)).

### `approval_events` - what happened

```sql
CREATE TABLE IF NOT EXISTS `approval_events` (
    `id`                INT NOT NULL AUTO_INCREMENT,
    `approval_id`       INT NOT NULL,
    `analyst_id`        INT NULL,
    `user_id`           INT NULL,
    `action`            VARCHAR(30) NOT NULL,
    `detail`            VARCHAR(1000) NULL,
    `reason`            TEXT NULL,
    `created_datetime`  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `is_demo`           TINYINT(1) NOT NULL DEFAULT 0,
    PRIMARY KEY (`id`),
    KEY `idx_approval_events_approval` (`approval_id`, `created_datetime`),
    CONSTRAINT `fk_approval_events_approval` FOREIGN KEY (`approval_id`) REFERENCES `approvals` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Actions written: `started`, `step_skipped`, `step_fallback`, `step_passed`, `returned`, `resubmitted`, `approved`, `rejected`, `withdrawn`, `reopened`, `override`, `reminded`. `afterApprovalChange()` reads the latest of these to know which workflow trigger to fire, and `approvalChanged()` reads the latest one that names somebody to know who to put on the PO's history.

Both child tables cascade, so `approvalDeleteFor()` (called when a PO is deleted for good) only deletes the `approvals` rows.

### `purchase_order_categories` and the new PO columns

```sql
CREATE TABLE IF NOT EXISTS `purchase_order_categories` (
    `id`                INT NOT NULL AUTO_INCREMENT,
    `name`              VARCHAR(80) NOT NULL,
    `display_order`     INT NOT NULL DEFAULT 0,
    `is_active`         TINYINT(1) NOT NULL DEFAULT 1,
    `is_demo`           TINYINT(1) NOT NULL DEFAULT 0,
    PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

```sql
    `requested_by_user_id`     INT NULL,   -- 7.0.0 stage 2: the person who asked for it; a manager step uses their manager
    `category_id`              INT NULL,   -- 7.0.0 stage 2: purchase_order_categories
    `expected_delivery_date`   DATE NULL,  -- 7.0.0 stage 2: on the Calendar when Settings -> General says so
```

Database Verification seeds four categories (Hardware, Software, Services, Other) when the table is empty. A category in use cannot be deleted (`deleteCategory()` refuses); it is retired by unticking **In use**. `stage2Ready()` and `deliveryReady()` guard the new columns, the same way `ready()` guards stage 1.

---

## The subject interface

A module plugs into the engine with one line in `APPROVAL_SUBJECTS` and a class with four static methods:

```php
const APPROVAL_SUBJECTS = [
    // subject_type => [the class, its file]. A new module adds one line here.
    'purchase_order' => ['PurchaseOrdersService', __DIR__ . '/services/purchase_orders.php'],
];

/** The subject's class name, its file loaded. */
function approvalSubject(string $type): string {
    if (!isset(APPROVAL_SUBJECTS[$type])) throw new InvalidArgumentException('Unknown approval subject');
    [$class, $file] = APPROVAL_SUBJECTS[$type];
    if (!class_exists($class)) require_once $file;
    return $class;
}
```

The registry is a fixed array, never a class name read from a request or the database: `subject_type` in a row can only ever resolve to a class in this list.

### `approvalContext()` - what the engine needs to know

```php
public static function approvalContext(PDO $conn, int $id): ?array
{
    $st = $conn->prepare("SELECT * FROM purchase_orders WHERE id = ?");
    $st->execute([$id]);
    $r = $st->fetch(PDO::FETCH_ASSOC);
    if (!$r) return null;
    return [
        'title'              => (string)$r['title'],
        'number'             => $r['number'] ?: ('PO #' . (int)$r['id']),
        'url'                => 'purchase-orders/view.php?id=' . (int)$r['id'],
        'tenant_id'          => $r['tenant_id'] !== null ? (int)$r['tenant_id'] : null,
        'requester_user_id'  => isset($r['requested_by_user_id']) ? (int)$r['requested_by_user_id'] : 0,
        'cost_centre_id'     => $r['cost_centre_id'] !== null ? (int)$r['cost_centre_id'] : null,
        // Whoever registered it does not approve it either (it is "their" PO).
        'sender_analyst_ids' => array_values(array_filter([(int)$r['registered_by_analyst_id']])),
        'state'              => $r['status_id'] !== null ? (string)(int)$r['status_id'] : null,
    ];
}
```

- `requester_user_id` is the PO's **Requested by** - who a manager step's manager is found for, and who never decides.
- `sender_analyst_ids` is everyone besides the sender who counts as "its own" - for a PO, whoever registered it. The engine adds `sent_by_analyst_id` itself.
- `state` is copied into `approvals.before_state` at start, so Withdraw and Reopen can put the PO back to the status it had.
- It reads **no reader's scope**: the engine is not a reader. Who may see what is checked by the service before it calls the engine.

### `approvalFields()` - the values "Only when" reads

```php
public static function approvalFields(PDO $conn, int $id): array
{
    $po = self::summaryRow($conn, $id);
    if (!$po) return [[], []];
    $answers = [
        'total'       => $po['total'] !== null ? (string)$po['total'] : '',
        'currency'    => (string)$po['currency'],
        'category'    => (string)($po['category'] ?? ''),
        'cost centre' => (string)($po['cost_centre'] ?? ''),
        'direction'   => (string)$po['direction'],
        'supplier'    => (string)$po['party'],
    ];
    $labels = [];
    foreach (array_merge(self::approvalFieldLabels(), ['Currency']) as $l) $labels[mb_strtolower($l)] = $l;
    return [$answers, $labels];
}
```

Keys are **lower-cased labels**, because that is what the catalogue's condition checker has always keyed form answers by; the chain editor offers exactly `approvalFieldLabels()` (`Total`, `Category`, `Cost centre`, `Direction`, `Supplier`). `currency` is always present so a rule with a currency can be checked. The same array, JSON-encoded, is the `subject_snapshot` kept when a PO is approved, which is how "changed since it was approved" compares field by field.

### `approvalCanSee()` and `approvalChanged()`

```php
public static function approvalCanSee(PDO $conn, int $analystId, int $id): bool
{
    return self::canSee($conn, $analystId, $id);
}
```

`approvalChanged()` keeps the PO's status in step with the approval and writes the PO's own history. The engine calls it **inside its transaction, holding the row lock**, every time the approval moves:

```php
public static function approvalChanged(PDO $conn, int $id, array $a, string $event): void
{
    $stage = ['started' => 'approval', 'step_passed' => 'approval', 'resubmitted' => 'approval',
              'returned' => 'returned', 'rejected' => 'rejected', 'approved' => 'approved'][$event] ?? null;
    $target = null;
    if ($event === 'withdrawn' || $event === 'reopened') {
        $target = (int)($a['before_state'] ?? 0) ?: self::defaultStatusId($conn);
    } elseif ($stage === 'approval') {
        $steps = json_decode((string)$a['steps'], true) ?: [];
        $want = (int)($steps[(int)$a['step_no'] - 1]['status_id'] ?? 0);
        if ($want) {
            $chk = $conn->prepare("SELECT id FROM purchase_order_statuses WHERE id = ? AND is_active = 1 AND stage = 'approval'");
            $chk->execute([$want]);
            $target = (int)$chk->fetchColumn() ?: null;
        }
    }
    if ($target === null && $stage !== null) {
        $st = $conn->prepare("SELECT id FROM purchase_order_statuses WHERE stage = ? AND is_active = 1 ORDER BY display_order, id LIMIT 1");
        $st->execute([$stage]);
        $target = (int)$st->fetchColumn() ?: null;
    }
```

- A step's own status (*Awaiting supervisor approval*) is only used if it is still active **and still means In approval**. A status renamed and re-meant after the chain was saved falls back to the first *In approval* status instead of putting a waiting PO under *Archived*.
- Everything is found by **stage**, never by name, as the rest of the module does.
- It must do only database work. Telling people, workflows and the signed record are [after the commit](#afterapprovalchange-side-effects-after-the-commit), because they cannot be rolled back.

---

## The shared rules (`includes/approval_rules.php`)

Every function here behaves exactly as the catalogue code it came from; the catalogue functions now call these. The file's own header holds the drift rule:

```php
 * 🔑 Decided by Ed on 19 Dec 2026 (wiki Purchase-Orders-Design, "Stage 2 - how approvals
 * are built"): "share the rules, own record". TRAP: a rule added to one module's
 * approvals and not here makes the two drift apart - the risk that decision was taken
 * to avoid. Add the rule here, and call it from both.
```

How the catalogue calls them (each a one-line delegation, so the catalogue's tests prove the move changed nothing):

```php
// includes/catalogue_approval_steps.php
const CATALOGUE_STEP_OPS = APPROVAL_CONDITION_OPS;   // 7.0.0: includes/approval_rules.php
    return approvalNormalisePersonOrTeam($conn, $s, $what, $fail);
    return approvalNormaliseWhen($when, $what, $fail);   // 7.0.0: shared, includes/approval_rules.php
    return approvalConditionApplies($when, $answers, $labels);   // 7.0.0: shared, includes/approval_rules.php

// includes/catalogue_approvals.php
        if (approvalAnalystIsUser($conn, $analystId, $userId)) return true;   // 7.0.0: shared rule
    $ids = approvalTeamMembers($conn, (int)($sub['approval_team_id'] ?? 0));   // 7.0.0: shared rule

// includes/catalogue_approval_people.php
    $r = approvalOwnerPeople($conn, [(int)($sub['submitted_by_user_id'] ?? 0), (int)($sub['access_recipient_user_id'] ?? 0)], $row, $since);
```

### "Only when": a condition that cannot be read means the step runs

```php
function approvalConditionApplies(?array $when, array $answers, array $labels = []): array {
    if (!$when || empty($when['rules'])) return [true, ''];
    $results = [];
    $seen = [];
    foreach ($when['rules'] as $r) {
        $key = mb_strtolower(trim((string)$r['question']));
        if (!array_key_exists($key, $answers)) {
            return [true, 'the question "' . $r['question'] . '" is not on the form'];
        }
        if (!empty($r['currency'])) {
            $cur = strtoupper(trim((string)($answers['currency'] ?? '')));
            if ($cur !== $r['currency']) {
                return [true, '"' . ($labels[$key] ?? $r['question']) . '" is in ' . ($cur !== '' ? $cur : 'no currency') . ', not ' . $r['currency']];
            }
        }
        $norm = formLogicNormaliseValue($answers[$key]);
        $scalar = $norm['scalar'];
        $op = (string)$r['op'];
        if (in_array($op, ['greater_than', 'less_than'], true) && !is_numeric($scalar)) {
            return [true, '"' . ($labels[$key] ?? $r['question']) . '" has no number to compare'];
        }
```

The TRAP above it explains why: `formLogicTestRule()` says "is more than 5000" is **false** for a blank answer, which would skip a threshold step exactly when the amount is missing. So a missing field, a blank number or date, or **an amount in another currency than the rule's** returns `true` at once - whatever the other rules say. "Over 5,000 GBP" on a EUR PO runs the step; it is never converted and never skipped. The second element of the return value is the reason, stored as `skip_detail` on a skipped step and shown on the PO's Approval card and the signed record.

The currency is only stored when sent, so catalogue conditions are stored byte for byte as before:

```php
        // An amount names its currency (decision 7): "over 5,000" means nothing without one.
        // Only kept when sent, so a catalogue condition is stored exactly as before.
        $cur = strtoupper(trim((string)($r['currency'] ?? '')));
        if (preg_match('/^[A-Z]{3}$/', $cur)) $rule['currency'] = $cur;
```

### Team votes and Stuck

```php
function approvalTeamStuck(int $approvals, int $rejections, int $left, int $approvalsNeeded, int $rejectionsNeeded, bool $anyVotes): ?string {
    if ($approvals + $left >= $approvalsNeeded || $rejections + $left >= $rejectionsNeeded) return null;
    return $left === 0 && !$anyVotes ? 'no_members' : 'not_enough_members';
}
```

Stuck means neither the approvals nor the rejections needed can be reached by the votes cast plus everyone still able to vote. Team membership is asked **at every vote** (`approvalTeamMembers()`), never stored: a leaver cannot vote and a joiner can. A Stuck approval is never waved through - an administrator overrides it.

### Owners and deputies

`approvalOwnerPeople()` gives the cost centre's owner (a person, or every current member of the owner people group), never anyone excluded (the requester), and the deputy - deciding as an equal, or only as cover when every owner is away or the step has waited N days. Both choices are read by `approvalDeputyOptions()` from **Forms -> Settings -> Approvals** (`forms_approval_deputy_mode`, `forms_approval_deputy_days`): one setting for every module's owner steps, so a PO and a catalogue request with the same cost centre go to the same people.

---

## The engine, step by step

### Chains: tidy, save, pick

`approvalNormaliseSteps()` takes the catalogue's step shape - name, `who` (`person` | `team` | `manager` | `cc_owner`), its people, `when`, `fallback` - plus an optional `status_id`. One line in it differs on purpose from the catalogue:

```php
            // TRAP: the catalogue's named-person step lets the requester decide unless its box
            // is ticked (an unticked box = 0). Here the default is the other way round - nobody
            // approves what they registered or asked for unless the chain says they may
            // (decided 19 Dec 2026). A step saved without the key gets 1, never 0.
            if (($s['who'] ?? '') === 'person' && !array_key_exists('exclude_requester', $s)) $s['exclude_requester'] = 1;
```

The chain editor sends the opposite box, **May approve a PO they registered or asked for** (`may_self`), and turns it into `exclude_requester = 0` only when ticked. A REST client or a test that saves a step without the key gets the safe default. The catalogue's opposite default was caught by the approval test's control run, before release.

A fallback can only be a person or a team (`approvalNormalisePersonOrTeam`), and loses its `exclude_requester` - a fallback is "whoever can, when nobody else can".

Which chain a PO follows:

```php
function approvalPickChain(PDO $conn, string $type, array $answers, array $labels): ?array {
    foreach (approvalChains($conn, $type, true) as $c) {
        if (!$c['steps']) continue;
        [$fits] = approvalConditionApplies($c['applies_when'], $answers, $labels);
        if ($fits) return $c;
    }
    return null;
}
```

The first active chain in `display_order` whose "Use this chain when" fits. A condition that cannot be read **fits** - the same direction as a step: better the stricter chain than a PO slipping past it. This is why the screen tells people to put the most specific chains at the top. `approvalSaveChain()` never touches a running approval; `approvalDeleteChain()` is always safe for the same reason.

### Start

```php
    $conn->beginTransaction();
    try {
        $open = $conn->prepare("SELECT id FROM approvals WHERE subject_type = ? AND subject_id = ? AND status IN ('pending', 'returned') FOR UPDATE");
        $open->execute([$type, $subjectId]);
        if ($open->fetchColumn()) throw new InvalidArgumentException('It is already in approval.');

        $steps = [];
        foreach ($chain['steps'] as $s) {
            [$applies, $why] = approvalConditionApplies($s['when'] ?? null, $answers, $labels);
            if (($s['who'] ?? '') === 'cc_owner') $s['cost_centre_id'] = $ctx['cost_centre_id'] ?: null;
            $s['skipped'] = !$applies;
            $s['skip_detail'] = $applies ? null : $why;
            $steps[] = $s;
        }
```

- "Only when" is decided **once, when the approval starts**, and the result is written into the snapshot (`skipped`, `skip_detail`). That is why the fields it reads are locked while the PO waits (see [Locks on the PO](#locks-on-the-po)): lowering the total after an "over 5,000" step was skipped would otherwise get round the chain.
- A cost centre owner step records **which** cost centre at start, so a later change to the PO's cost centre cannot move a running step to someone else.
- Every step skipped means approved at once, recorded as "No approval step applied" - never an approval stuck at step 0.
- The `FOR UPDATE` on the open-approval check stops two Send clicks starting two approvals.

### Reaching a step: its own policy, then fallbacks, never skipped

```php
function approvalReachStep(PDO $conn, array $a, array $step): array {
    $cc = isset($step['cost_centre_id']) ? (int)$step['cost_centre_id'] : null;
    $try = function (array $cols) use ($conn, $a): bool {
        $row = array_merge($a, $cols, ['status' => 'pending', 'step_datetime' => gmdate('Y-m-d H:i:s')]);
        return !approvalProgress($conn, $row)['stuck'];
    };
    $cols = approvalStepColumns($step, $cc);
    if ($try($cols)) return ['cols' => $cols, 'fallback' => null];
    require_once __DIR__ . '/catalogue_approval_steps.php';   // the install's default fallback lives with Forms
    foreach (['step' => $step['fallback'] ?? null, 'default' => catalogueDefaultFallback($conn)] as $kind => $fb) {
        if (!$fb) continue;
        $fbCols = approvalStepColumns($fb, null);
        if ($try($fbCols)) return ['cols' => $fbCols, 'fallback' => $kind];
    }
    return ['cols' => $cols, 'fallback' => null];
}
```

Each candidate is tried by asking `approvalProgress()` whether it would be Stuck - the same function that decides Stuck later, so "nobody can decide" means the same thing at both moments. Order: the step's own policy; the step's fallback; the install's default fallback (Forms -> Settings -> Approvals, shared with the catalogue). With none that works, the step's **own** policy stands and the approval shows Stuck. A used fallback is a `step_fallback` event with the reason.

What makes a step find nobody, by kind (`approvalProgress()` / `approvalStepPeople()`):

| Kind | Stuck reason |
|---|---|
| A named person | `no_approver`, `approver_inactive`, or `approver_is_requester` (they registered it or asked for it, and the step does not allow it) |
| A team | `no_members` or `not_enough_members` (`approvalTeamStuck()`) |
| The manager | `no_requester` (no Requested by) or `no_manager` (no active manager, or the manager is the requester) |
| The cost centre's owner | `no_cost_centre` or `no_owner` |

### Decide, under the row lock

```php
    $conn->beginTransaction();
    try {
        $a = approvalLock($conn, $approvalId);
        if ($a['status'] !== 'pending') throw new InvalidArgumentException('It is not waiting for a decision.');
        if (!approvalMayDecide($conn, $a, $analystId, $userId)) {
            throw new InvalidArgumentException(approvalAnalystIsRequester($conn, $analystId, $a)
                ? 'You cannot approve something you sent or asked for.' : 'It is not waiting on you.');
        }
```

`approvalLock()` is `SELECT * FROM approvals WHERE id = ? FOR UPDATE`. Everything after it - who may decide, the sign-off insert, the vote count, moving the step - happens while this request holds the row. The engine's header says why:

```php
 * TRAP: every write runs holding the approval's row lock (approvalLock()). Two final
 * votes landing together would otherwise both see "one short" and pass the step twice.
```

Who may decide is asked **now**, from the current step's copied policy (`approvalMayDecide()` -> `approvalProgress()`), never from anything the caller sent. Typed name always required; a reason required to return or reject.

### Team votes, counted per round

```php
        $final = $decision;
        if ($p['mode'] === 'team' && $decision !== 'returned') {
            $pr = approvalProgress($conn, $a);
            $final = $pr['approvals'] >= $p['approvals_required'] ? 'approved'
                   : ($pr['rejections'] >= $p['rejections_required'] ? 'rejected' : null);
        }
        if ($final === null) {
            $conn->commit();
            return ['result' => 'recorded', 'approval' => $a];
        }
```

A team member's sign-off is a vote; the step is decided when enough have approved or rejected. `approvalProgress()` counts only `WHERE s.approval_id = ? AND s.round = ? AND s.is_override = 0`, so votes from before a return never count again, and an override is never a vote. **Returning needs only one member** and ends the round at once. The result `recorded` tells the service that nothing moved, so it tells nobody (`if ($r['result'] !== 'recorded') self::afterApprovalChange(...)`).

`approvalGoToStep()` is called with `$newRound = true` when a step passes, so each step's votes live in their own round too - a member who voted on step 2 can vote again on a later team step.

### Applying a decision

```php
    $next = approvalNextStep($steps, $no);
    if ($next === null) {
        $a = approvalFinish($conn, $a, 'approved');
        approvalEvent($conn, (int)$a['id'], 'approved', $label, $comment, $analystId, $userId);
        $subject::approvalChanged($conn, (int)$a['subject_id'], $a, 'approved');
        return ['approved', $a];
    }
    $a = approvalGoToStep($conn, $a, $next, true);
```

`approvalApplyDecision()` is shared by a normal decision and an override, so both do exactly the same thing to the record: return (status `returned`), reject (finish), pass to the next step that applies, or finish approved.

### Return and resubmit

Returning sets `status = 'returned'` and stops there; the step number stays. Resubmitting starts a **new round** from that step, or from the first step that applies when the module's setting says so:

```php
        $a = approvalLock($conn, $approvalId);
        if ($a['status'] !== 'returned') throw new InvalidArgumentException('It has not been returned for corrections.');
        $steps = approvalSteps($a);
        $from = $restart ? approvalNextStep($steps, 0) : (int)$a['step_no'] - 1;
        if ($from === null) $from = (int)$a['step_no'] - 1;
        $a = approvalGoToStep($conn, $a, $from, true);
```

`$restart` is `PurchaseOrdersService::settings($conn)['approval_restart']` (`po_approval_restart`, default `'0'` - carry on). The new round is what makes both choices of the setting safe: carrying on never counts old votes, and starting again never finds step 1 "already signed" on the unique key. Note the skipped steps are **not** re-decided on resubmit: "Only when" was decided at start. To re-decide them, withdraw and send again.

### Withdraw

Needs a reason; works while `pending` or `returned`; finishes the approval as `withdrawn`, and `approvalChanged(..., 'withdrawn')` puts the PO back to `before_state`. The sign-offs so far stay. While it is `returned` the PO is **not** locked (only `pending` is), so a returned PO is corrected in place and resubmitted, or withdrawn.

### Reopen

```php
        $a = approvalLock($conn, $approvalId);
        if ($a['status'] !== 'approved') throw new InvalidArgumentException('Only an approved one can be reopened.');
        $conn->prepare("UPDATE approvals SET status = 'reopened' WHERE id = ?")->execute([(int)$a['id']]);
        $a['status'] = 'reopened';
        approvalEvent($conn, (int)$a['id'], 'reopened', null, $reason, $analystId);
        approvalSubject($a['subject_type'])::approvalChanged($conn, (int)$a['subject_id'], $a, 'reopened');   // back to its old status
```

Reopen is how an approved PO is changed when **After a PO is fully approved** is set to lock. The approval ends as `reopened` - it is not deleted, and its signed record stays as the record of what *was* approved. The PO goes back to the status it had before it was sent, can be changed, and is sent for approval again as a brand-new `approvals` row. `can_send` is false on an approved PO for this reason: Reopen first.

### Override

```php
        // TRAP: an override row would collide with the admin's own vote in this round on the
        // unique key - so the override is recorded against no analyst (analyst_id NULL), and
        // who did it is in approval_events.
        $conn->prepare('INSERT INTO approval_signoffs (approval_id, round, step_no, step_name, analyst_id, user_id, decision, typed_name,
                                                       comment, ip_address, is_override, decided_datetime)
                        VALUES (?, ?, ?, ?, NULL, NULL, ?, ?, ?, ?, 1, UTC_TIMESTAMP())')
```

An administrator decides the current step without the votes - for a Stuck or urgent step. Approve or reject only (never return), with a reason and a typed name. It is an override sign-off, never a vote, and then `approvalApplyDecision()` does exactly what the decision would. The service asks about **the actor**, not the web session:

```php
        // TRAP: never sessionIsAdmin() in a service - it reads the web login, so REST and the AI
        // tools would get a different answer for the same person. Ask about the actor.
        if (!analystIsAdmin($conn, $ctx->actorId)) throw new ServiceError('forbidden', 'forbidden', 'Only an administrator can override an approval.');
```

Override is **screen-only** by choice: there is no REST route and no AI tool for it.

---

## Locks on the PO

`PurchaseOrdersService::save()` refuses changes to what the approval was decided on:

```php
        // TRAP (7.0.0 stage 2): while a PO waits on an approver, what its approval was decided
        // on cannot change - lowering the total after an "over 5,000" step was skipped would
        // get round the chain - and nor can its status, which follows the approval. Return it
        // for corrections, or withdraw it, first. (wiki Purchase-Orders-Design, stage 2.)
        if ($before && self::stage2Ready($conn) && approvalsReady($conn)) {
            $open = approvalLatest($conn, 'purchase_order', $id);
            // 7.0.0 slice 6 (a setting, Ed): once fully approved, the same fields stay locked -
            // a changed approved purchase is a new decision - unless the team chose "allow
            // changes, with a warning". The status is not locked then: Archived still works.
            if ($open && $open['status'] === 'approved' && self::settings($conn)['after_approval'] === 'lock') {
                foreach (['total', 'currency', 'category_id', 'cost_centre_id', 'requested_by_user_id', 'direction', 'party_type', 'supplier_id', 'customer_tenant_id', 'party_name'] as $k) {
```

| Approval | Locked | Error code |
|---|---|---|
| `pending` | total, currency, category, cost centre, Requested by, direction, the other party, **and the status** | `in_approval` |
| `approved` with `po_after_approval = lock` (default) | the same, **not** the status (so it can be archived) | `approved_locked` |
| `approved` with `warn` | nothing; the Approval card lists `changedSinceApproval()` against `subject_snapshot` | - |
| `returned`, `withdrawn`, `reopened`, `rejected` | nothing | - |

Notes, documents and links are never locked. The lock is in the service, so the screens, REST, the AI and the workflow action `set_po_status` all meet it.

---

## `afterApprovalChange()`: side effects after the commit

Every service action that moved the approval calls this once the engine has committed (`sendForApproval`, `decideApproval` unless `recorded`, `resubmitApproval`, `overrideApproval`, `decideApprovalAsPerson`):

```php
    public static function afterApprovalChange(PDO $conn, int $id): void
    {
        self::tellApproval($conn, $id);
        self::syncCalendar($conn);   // a rejected PO's delivery leaves the calendar
        // Workflow triggers: what just happened, read from the approval's own latest event.
        try {
            $a = approvalLatest($conn, 'purchase_order', $id);
            if ($a) {
                $ev = $conn->prepare("SELECT action, reason FROM approval_events WHERE approval_id = ? AND action IN ('started', 'resubmitted', 'approved', 'returned', 'rejected') ORDER BY id DESC LIMIT 1");
```

Why these live in the service and not in `po.php`, the portal endpoint or the REST resource: an approval can finish on any of the four doors, and a side effect written in one adapter is silently missing from the others. That is [Service Layer - Watch out for #10](Service-Layer-Architecture#watch-out-for-10--side-effects-belong-in-the-service-not-the-adapter). Each part is best-effort: a failure is logged and never undoes the decision, which is already committed.

The workflow trigger is read from the approval's own latest event, and fired only if it agrees with the approval's status now (`$want`), so a repeated call never fires `approved` for a PO that has since been reopened.

`withdrawApproval()` and `reopenApproval()` do not call it: they tell nobody and fire no trigger (there is no `withdrawn` trigger).

---

## The signed record

Decided on 19 Dec 2026 ([Decisions](Purchase-Orders-Design#decisions), "How the signed approval page is made"). FreeITSM's only PDF writer runs in the browser on purpose ([PDF exports moved to PDFKit](PDF-Exports-Move-To-PDFKit), [PDF writer - Developer Guide](PDF-Writer-Developer-Guide)), but the record must exist the moment an approval finishes, even when it finishes on the portal, over REST or with no staff page open. So:

1. **The server writes the record** - a plain HTML page - in `afterApprovalChange()`, the moment the approval is approved (or rejected, when `po_record_on_reject` is on - the default).
2. The data it was made from is kept, never changed, in `approvals.record_data`; the page goes into the PO's Files folder; its SHA-256 goes in `record_sha256`.
3. **The PDF is made from that same data in the browser**, with the one PDF writer, so every language prints.

```php
        $html = self::approvalRecordHtml($data);
        $sha = hash('sha256', $html);
        $tmp = tempnam(sys_get_temp_dir(), 'porec');
        file_put_contents($tmp, $html);
        try {
            require_once __DIR__ . '/files_save.php';
            $ctx = new ActorContext($actor, null, 'app', 'en', '');
            $folder = self::ensureFolder($conn, $ctx, $id);
            $name = ($a['status'] === 'approved' ? 'Signed approval - ' : 'Rejected - ') . $po['number'] . '.html';
            $res = filesStoreLocalFile($conn, $actor, $folder, $tmp, $name, 'rename');
        } finally {
            @unlink($tmp);
        }
        if (empty($res['item_id'])) throw new RuntimeException('the record could not be stored');
        $snap = $a['status'] === 'approved' ? json_encode(self::approvalFields($conn, $id)[0], JSON_UNESCAPED_UNICODE) : null;
        // Only the first writer wins - two finishing requests can never record twice.
        $u = $conn->prepare("UPDATE approvals SET record_data = ?, record_item_id = ?, record_sha256 = ?, subject_snapshot = ? WHERE id = ? AND record_item_id IS NULL");
```

- `'rename'` makes it **a new file, never a version of another** (a second record for the same number, after a reopen, sits beside the first).
- The folder is module-managed, capped at Download in Files, so nobody can replace the page there.
- `WHERE record_item_id IS NULL` makes the write once-only without a lock.
- The SHA-256 is of the exact bytes stored, so it equals what Files holds for the file - the test checks both, and that `approvalRecordHtml($data)` re-made from `record_data` gives the same hash.

```php
     * TRAP: every value in the page is escaped and the page has no script. It is a stored
     * web page someone may open years later - it must never run anything.
```

`approvalRecordHtml()` escapes every value with `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')` and writes only inline CSS. Times are UTC and say so. The footer states these are recorded sign-offs, not legally qualified electronic signatures.

### The PDF, and why the copy is Register only

`recordPdf()` in `assets/js/purchase-orders.js` draws from `rec.data` - the record's own data, never the live PO - with `window.FitsmPdf.create(...)`, and prints the record's fingerprint in every page's footer. **Download PDF** makes it on demand. And the first person with Register to open the PO after it finished makes it quietly and sends it back:

```js
        // The folder gets a PDF copy without anyone lifting a finger: the first person with
        // Register to open the PO after it finished makes it, quietly (slice 6, agreed with Ed).
        if (ap.can_save_pdf && ap.record) (async () => {
            try {
                const doc = await recordPdf(ap.record);
                const buf = new Uint8Array(await doc.output('arraybuffer'));
                let bin = '';
                for (let i = 0; i < buf.length; i += 0x8000) bin += String.fromCharCode.apply(null, buf.subarray(i, i + 0x8000));
                await post({ action: 'save_approval_pdf', id: po.id, pdf_base64: btoa(bin) });
            } catch (e) { console.warn('signed approval PDF copy not saved', e); }
        })();
```

```php
        self::mustRegister($conn, $ctx, $id);
        $a = approvalLatest($conn, 'purchase_order', $id);
        if (!$a || empty($a['record_item_id'])) throw new ServiceError('validation', 'approval', 'There is no signed record yet.');
        if (!empty($a['pdf_item_id'])) return (int)$a['pdf_item_id'];
        if (strncmp($bytes, '%PDF-', 5) !== 0 || strlen($bytes) > 10 * 1024 * 1024) throw new ServiceError('validation', 'not_pdf', 'That is not a PDF.');
```

**Why Register only:** the server cannot read a PDF's text to check it matches the record. Accepting the copy is therefore no more trust than letting someone add any document to the PO - which is exactly what Register already allows. The HTML record, written by the server with its fingerprint, stays the authoritative copy; the PDF carries that fingerprint so anyone can compare. Once only (`pdf_item_id`), and the `%PDF-` check plus 10 MB cap keep it a PDF.

---

## Portal approvals and the documents door

A manager step and a cost centre owner step are decided by **people** (`users`), not staff, on the portal's Approvals page. `approvalWaitingFor($conn, 0, $userId)` reads only steps with an `approver_kind`, then asks the rules who may decide each one now.

```php
    /**
     * The portal's Approvals page (7.0.0 stage 2): the POs whose current step this PERSON
     * (users.id - a manager or a cost centre owner, not staff) may decide now, with what
     * they need to decide it. Asked of the engine every time; nothing here is stored.
     *
     * TRAP: a person sees only what their step needs - no IP addresses of earlier sign-offs,
     * no links to staff records, and the documents only when Settings -> Approvals says so
     * (po_portal_documents, off by default - Ed, 19 Dec 2026) and only while the PO waits
     * on them: portalDocumentVersion() is the one door, asked at every download.
     */
```

The documents door:

```php
    public static function portalDocumentVersion(PDO $conn, int $userId, int $poId, int $itemId): array
    {
        $no = new ServiceError('not_found', 'not_found', 'Document not found.');
        if ($userId <= 0 || !self::stage2Ready($conn) || !approvalsReady($conn) || !self::settings($conn)['portal_documents']) throw $no;
        $a = approvalLatest($conn, 'purchase_order', $poId);
        if (!$a || !approvalMayDecide($conn, $a, 0, $userId)) throw $no;
        $st = $conn->prepare("SELECT i.id AS item_id, i.name, i.folder_id, v.* FROM files_items i
                                JOIN purchase_orders po ON po.files_folder_id = i.folder_id
                                JOIN files_versions v ON v.id = i.current_version_id
                               WHERE po.id = ? AND i.id = ? AND i.deleted_datetime IS NULL");
```

Three gates, all asked at every download: the setting is on; the PO's **current** step waits on this person now; the file is in **that PO's** folder (the join, so another PO's item id gets nothing). Every refusal is the same "not found". `api/self-service/po_approvals.php` takes the person from the session only, records the download on the Files audit trail as `"<name> (portal)"` with `via => portal-po-approval`, and serves it as an attachment with `nosniff`. With the setting off, the portal shows how many documents there are and lists none.

`userIsApprover()` keeps the portal's Approvals tab visible for someone who has signed a PO before, so decided ones stay findable; the home banner adds `count(portalApprovals())` to the catalogue's count.

---

## Notifications

`tellApproval()` runs after the commit:

| Approval is | Who is told | Event type |
|---|---|---|
| waiting at a step | whoever may decide it now: staff in the bell, people on the portal bell, and email when Forms -> Settings -> Approvals names a mailbox | `purchase_order.awaiting` |
| approved, returned or rejected | who sent it and who registered it - never the person who just decided | `purchase_order.decided` (the body carries the reason) |

Both are on by default and each analyst can switch them off (`NotificationsService::typeEnabled()` is asked for staff); the portal notice to a person is sent without that check. Email uses the same approvals mailbox as catalogue requests (`catalogueApprovalOptions($conn)['mailbox_id']`), translated strings under `purchase-orders.approval_mail.*`, and links to the PO for staff or to `self-service/approvals.php` for people.

**Remind** (`remindApproval()`, Register) tells the current step's deciders again, worded as a reminder - at most once a day per PO (`approvals.reminded_datetime`), so a button pressed twice does not nag.

> [!IMPORTANT]
> **The bell coalesces.** `NotificationsService::notify()` folds a new notice into an **unread** row about the same record from the last 30 minutes (`COALESCE_WINDOW_MINUTES`) and adds one to `event_count` - see [Notifications - Developer Guide, Rule 3](Notifications-Developer-Guide#rule-3--coalesce). Send, Remind and a resubmit about one PO are often one row. A test that counts rows sees 1 where 3 notices were sent; count `SUM(event_count)`, as `tests/purchase-order-approvals.php` does.

---

## Workflows

Five triggers, registered in `workflow/includes/engine.php` with their fields:

| Trigger | Fired from | Extra fields |
|---|---|---|
| `purchase_order.registered` | `save()`, a new PO | - |
| `purchase_order.sent_for_approval` | `afterApprovalChange()` on `started` or `resubmitted` | `approval.chain`, `approval.step` |
| `purchase_order.approved` | `afterApprovalChange()` | `approval.chain`, `approval.comment` |
| `purchase_order.returned` | `afterApprovalChange()` | `approval.chain`, `approval.step`, `approval.comment` |
| `purchase_order.rejected` | `afterApprovalChange()` | `approval.chain`, `approval.step`, `approval.comment` |

Every trigger carries `purchase_order.*` (id, number, title, direction, party, their_reference, total, currency, status, category, cost_centre, requested_by.id/name/email, registered_by, url) and `tenant_id`, so company-scoped workflows work. `fireWorkflow()` is best-effort: a failed workflow is recorded by the engine (Workflows -> History, and Watchtower) and never undoes the PO change.

Two actions, both through the service so the same rules hold:

```php
    private static function action_set_po_status(array $args, array $payload): array
    {
        $conn = connectToDatabase();
        require_once dirname(__DIR__, 2) . '/includes/services/purchase_orders.php';
        $poId = self::poForAction($conn, $args, $payload);
        $statusId = self::argInt($args, 'status_id', $payload);
        if (!$statusId) throw new Exception('status_id is required');
```

`poForAction()` checks the PO exists and is in the run's company (`assertRecordInRunCompany`); `link_po_to_ticket` checks the ticket too. The service recognises the engine's context:

```php
     * TRAP: only the engine builds this context (WorkflowEngine::taskActionContext()) -
     * never a REST key or a session. Every other rule still applies to it: a PO waiting
     * for approval, or locked after approval, refuses a status change exactly as on screen.
     */
    private static function isWorkflow(ActorContext $ctx): bool
    {
        return $ctx->source === 'workflow' && $ctx->actorId === 0;
    }
```

A workflow has no analyst, so `isWorkflow()` lets the actions past the Register and module checks that a person would need - and nothing else. A `set_po_status` on a PO in approval fails with "It is waiting for approval..." and the workflow step fails saying so.

---

## Watchtower, Calendar, Report Packs, REST and the AI

### Watchtower

`watchtowerSummary()` gives the card: POs waiting on this analyst (`waitingOn()`), overdue, **stuck** approvals (each pending approval asked `approvalProgress()['stuck']`), and this month's spend - one figure per currency, rejected left out. Only POs the analyst may see (`list()`). The card is drawn by `wtExtPurchaseOrders()` and hidden when the analyst has no module access (`$poWt['allowed']`). Per the TRAP in `watchtower_extension_cards.php`, it mirrors `watchtower/index.php`'s renderer - change both together.

### Calendar (expected deliveries)

`includes/po_delivery_calendar.php`, the same shape as the licence and warranty generators: it owns `calendar_events.source = 'po_delivery'`, clears and rewrites only those, after a PO is saved, after its approval changes, and when the setting changes. **Off by default** (`po_calendar_deliveries`, Settings -> General):

```php
                // TRAP: number and other party only - the Calendar is open to people without
                // Purchase orders, so the title, lines and total stay in the module.
                $ins->execute([
                    'Delivery due: ' . $number . ($party ? ' (' . $party . ')' : ''),
```

Calendar entries have no company and no module gate. Live POs only (not rejected, not archived), under a "Purchase order deliveries" category made on first use.

### Report Packs

Four blocks in `includes/report_packs/blocks.php`, each with `'module' => 'purchase-orders'`: `po.kpis` (registered, approved, rejected, spend per currency, average working days to decide), `po.spend` (by supplier, cost centre, category or month, **one currency per chart** chosen on the block), `po.approval_times` (each approval that ended in the period, working days from sent to decided) and `po.list`. A PO belongs to a period by its PO date, or the day it was registered; rejected POs are never spend.

### REST

Six routes, all through the service as the key's analyst (`ActorContext::fromApiKey`) - see [REST API: Purchase orders - Approvals](REST-API-Purchase-Orders#approvals). `apiPoApprovalDo()` loads the PO first so a PO outside the key's companies is a 404 before anything else, runs the action, and answers with the approval as it now is. The sign-off's IP is the connection's own:

```php
        // The address on the sign-off is the connection's own, never a header the caller sets.
        PurchaseOrdersService::decideApproval($conn, $ctx, $id, (string)($body['decision'] ?? ''), (string)($body['typed_name'] ?? ''),
            (string)($body['comment'] ?? ''), substr((string)($_SERVER['REMOTE_ADDR'] ?? ''), 0, 45));
```

The same rule is in `po.php` and the portal endpoint: never `X-Forwarded-For` or any header the caller controls.

### The AI

Read only: deciding stays on the screens, the portal and REST ([How AI fits together](How-AI-Fits-Together)). `get_purchase_order` includes the approval - chain, steps, who it waits on, sign-offs - **without IP addresses**; `purchase_orders_waiting_for_me` reads `approvalWaitingFor()`. Both `company_safe`, both scoped by the service.

---

## Traps

Every `TRAP:` comment in the approval code, as written there. Read them before changing a file.

| File | Trap |
|---|---|
| `includes/approval_rules.php` | A rule added to one module's approvals and not here makes the two drift apart - the risk that decision was taken to avoid. Add the rule here, and call it from both. |
| `includes/approval_rules.php` | `formLogicTestRule()` says "is more than 5000" is FALSE for a blank answer, which would skip a threshold step exactly when the amount is missing. So a rule that cannot be read - its field is not there, a number or date comparison has nothing to compare, or an amount is in another currency than the rule's - makes the whole step apply, whatever the other rules say. Never skip a step on something we could not read. |
| `includes/approvals.php` | Every write runs holding the approval's row lock (`approvalLock()`). Two final votes landing together would otherwise both see "one short" and pass the step twice. |
| `includes/approvals.php` | The catalogue's named-person step lets the requester decide unless its box is ticked (an unticked box = 0). Here the default is the other way round - nobody approves what they registered or asked for unless the chain says they may (decided 19 Dec 2026). A step saved without the key gets 1, never 0. |
| `includes/approvals.php` | An override row would collide with the admin's own vote in this round on the unique key - so the override is recorded against no analyst (`analyst_id` NULL), and who did it is in `approval_events`. |
| `includes/services/purchase_orders.php` (`save()`) | While a PO waits on an approver, what its approval was decided on cannot change - lowering the total after an "over 5,000" step was skipped would get round the chain - and nor can its status, which follows the approval. Return it for corrections, or withdraw it, first. |
| `includes/services/purchase_orders.php` (`overrideApproval()`) | Never `sessionIsAdmin()` in a service - it reads the web login, so REST and the AI tools would get a different answer for the same person. Ask about the actor. |
| `includes/services/purchase_orders.php` (`portalApprovals()`) | A person sees only what their step needs - no IP addresses of earlier sign-offs, no links to staff records, and the documents only when Settings -> Approvals says so and only while the PO waits on them: `portalDocumentVersion()` is the one door, asked at every download. |
| `includes/services/purchase_orders.php` (`writeApprovalRecord()`) | Every value in the page is escaped and the page has no script. It is a stored web page someone may open years later - it must never run anything. |
| `includes/services/purchase_orders.php` (`isWorkflow()`) | Only the engine builds this context (`WorkflowEngine::taskActionContext()`) - never a REST key or a session. Every other rule still applies to it. |
| `includes/po_delivery_calendar.php` | Number and other party only - the Calendar is open to people without Purchase orders, so the title, lines and total stay in the module. |
| `assets/js/purchase-orders.js` | Every value from the server is escaped with `esc()`, which escapes quotes too - never build an attribute from an unescaped value. |

And four that are not comments, found while building it (each also in [Code traps](Code-Traps#a-trap-that-applies-everywhere)):

- **Notification tests count `event_count`, not rows** - the bell coalesces ([Notifications](#notifications)).
- **The PDF copy cannot be verified by the server** - so it is Register only, and the HTML record stays authoritative.
- **Calendar entries are open to everyone** - only the number and the other party.
- **A PHP string with `\'` written through a Python script loses its backslash** - Python reads `\'` in a normal string literal as an escape too, so the PHP string ends at the apostrophe and the whole file (or language file) stops parsing. Write PHP strings with apostrophes through an editor, or use a raw string.

---

## Tests

| Test | What it proves | Run |
|---|---|---|
| `tests/purchase-order-approvals.php` | 111 checks through the service, end to end: the chain picked by "Use this chain when"; the PO's status following each step (its own status, else the first In approval); "Only when over 5,000 GBP" skipped for 1,200 GBP and **run** for a EUR PO; sending twice refused; the fields and status locked while it waits, notes not; the registrar refused even as the named approver; return needs a reason, resubmit carries on in a new round (and goes to step 1 with the setting on); a team vote of 2 of 3, a member voting twice refused; a manager step for the Requested by person, decided on the portal; portal documents off by default and the three gates when on; the signed record written at once (fingerprint = Files' SHA-256 = the page re-made from `record_data`; no script whatever was typed); lock vs warn after approval, `changedSinceApproval()`, Reopen; the PDF copy once, `%PDF-` only; withdraw and reject; a fallback; an override; notifications (counted by `event_count`) and Remind once a day; the five workflow triggers and two actions; the calendar setting; Waiting for me, the AI tools (no IP), the dashboard tile; deleting a PO takes its approvals | `FREEITSM_TEST_DATABASE=freeitsm_prtest php tests/purchase-order-approvals.php` |
| `tests/purchase-orders-api.php` | 33 checks over HTTP; the approval part: `GET .../approval` before sending (`status` null), `POST .../approval` 201 on the chain that fits, the registrar's decision refused (422), a decision without a typed name refused (422), the approver approving with typed name and an IP, the server-written record's SHA-256 in the answer, Reopen refused without Register (403) and allowed with it, and the three new fields on a PO | `FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_TEST_URL=http://localhost/freeitsm-prtest php tests/purchase-orders-api.php` |

Run both from `C:/wamp64/www/freeitsm-prtest`, the test install. Everything they make is named ZZ and removed in `finally`; settings they change are put back. The approval test's chain is moved to the top of the order and only fits its own ZZ supplier, so real chains are never used or changed.

> [!WARNING]
> Both refuse to run unless `config.php` points at `FREEITSM_TEST_DATABASE`, and the API test skips itself unless `FREEITSM_TEST_URL` is set too. Point that at the **test** install, never a real one - the test makes and deletes API keys and POs there ([Developer tests - System](Developer-Tests-System)).

The catalogue side is proved unchanged by its own tests (`tests/catalogue-approval-steps.php`, `catalogue-approval-people.php`, `catalogue-approvals-grid.php`), run after the rules moved into `approval_rules.php`.

---

## Giving another module approvals

1. Add one line to `APPROVAL_SUBJECTS`: `'my_thing' => ['MyThingService', __DIR__ . '/services/my_thing.php']`.
2. Give the service the four static methods. `approvalContext()` must return `title`, `number`, `url`, `requester_user_id`, `cost_centre_id`, `sender_analyst_ids`, `tenant_id` and `state`; `approvalFields()` returns `[answers, labels]` keyed by lower-cased label; `approvalChanged()` keeps the record in step with **database work only**.
3. Do the side effects (telling people, workflows, any record) in the service after the engine returns, as `afterApprovalChange()` does - never in an endpoint.
4. A new rule about who may decide goes in `approval_rules.php`, called by every engine. Never in the new module.
5. Its "Waiting for me" comes free from `approvalWaitingFor()` - add the subject type where Forms -> Approvals, the portal and Watchtower filter for `purchase_order` today.

---

## Related

- [Purchase orders](Purchase-Orders) · [Purchase orders - Developer Guide](Purchase-Orders-Developer-Guide) · [Purchase orders - design](Purchase-Orders-Design) · [REST API: Purchase orders](REST-API-Purchase-Orders)
- [Catalogue request approvals - Developer Guide](Catalogue-Request-Approvals-Developer-Guide) · [Catalogue approval steps - Developer Guide](Catalogue-Approval-Steps-Developer-Guide) - the engine the rules came from
- [Service Layer architecture](Service-Layer-Architecture) · [Notifications - Developer Guide](Notifications-Developer-Guide) · [PDF writer - Developer Guide](PDF-Writer-Developer-Guide) · [Workflow engine - Developer Guide](Workflow-Engine-Developer-Guide)
- [Code traps](Code-Traps) · [Developer tests - System](Developer-Tests-System)
