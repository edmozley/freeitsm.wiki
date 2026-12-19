# 🛠️ Purchase orders stage 4 - Developer Guide

The PO assistant (7.0.0, [discussion #559](https://github.com/edmozley/freeitsm/discussions/559)): **Fill from a document** on the form, **Ask AI** on a PO, and **Draft** in the Send dialog. For people: [Purchase orders - The PO assistant](Purchase-Orders#the-po-assistant). Why it is shaped this way: [the design, stage 4](Purchase-Orders-Design#stage-4---the-po-assistant-agreed-19-dec-2026-after-stage-3). The earlier stages: [developer guide](Purchase-Orders-Developer-Guide), [approvals](Purchase-Orders-Approvals-Developer-Guide), [stage 3](Purchase-Orders-Stage-3-Developer-Guide).

**The one rule, everywhere: it proposes, it never changes.** The AI's answer is never trusted - every value is re-checked in PHP - and nothing is written until a person presses Apply or Save, through the same service the form uses.

## Files

| File | What it does |
|---|---|
| `includes/services/purchase_order_assistant.php` | `PurchaseOrderAssistant` - all three jobs: `fillFromText()` / `interpret()` / `matchSupplier()`; `turn()` / `open()` / `apply()` / `checks()` / `facts()`; `draftEmail()` |
| `api/purchase-orders/assistant.php` | The screens' endpoint: `fill`, the conversation (GET state, `open`, `send`, `apply`, `dismiss`, `clear`) and `draft_email`. Translates only |
| `assets/js/purchase-orders.js` | `pdfText()` (pdf.js in the browser), the Fill dialog, `applyProposal()`, the Ask AI button and the Draft button |
| `assets/js/purchase-orders-assistant.js` | The Ask AI panel (`PoAssistant.open()` / `bind()`) |
| `purchase-orders/view.php` | The panel's markup (`#paPanel`, the shared `.ai-chat-*` look) |
| `assets/css/purchase-orders.css` | `.po-assist-bar`, `.po-fill-table`, `.po-pa-*`, `.po-send-msg-h` |
| `purchase-orders/settings/index.php`, `manifest.php` | The **AI** tab: `renderAiSettingsPanel('purchase_orders_ai')` and the two assistant settings |
| `includes/ai_settings.php`, `includes/encryption.php`, `includes/capabilities.php` | The `purchase_orders_ai` namespace, its encrypted key, `Cap::PURCHASE_ORDERS_AI` |
| `includes/ai_conversation.php` | Shared with the Projects and CMDB assistants: history, open/resume, the memory fold, the reply language |
| `includes/mcp/tools.php` | `get_purchase_order` now returns `PurchaseOrderAssistant::facts()` |
| `tests/purchase-order-assistant.php` | Fill from a document (32) |
| `tests/purchase-order-assistant-chat.php` | Ask AI and Draft (47), against `tests/ai-compatible/mock.php` |

## Tables

Two, the same shape as `project_ai_threads` / `project_ai_messages` so `includes/ai_conversation.php` serves all three assistants. `analyst_id` NULL on a thread = the PO's shared conversation.

```sql
CREATE TABLE IF NOT EXISTS `purchase_order_ai_threads` (
    `id`                 INT NOT NULL AUTO_INCREMENT,
    `purchase_order_id`  INT NOT NULL,
    `analyst_id`         INT NULL,                                  -- NULL = the PO's shared conversation
    `summary`            MEDIUMTEXT NULL,                           -- what earlier turns established
    `summary_upto_id`    INT NULL,                                  -- the last message folded into it
    `created_datetime`   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `updated_datetime`   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `is_demo`            TINYINT(1) NOT NULL DEFAULT 0,
    PRIMARY KEY (`id`),
    UNIQUE KEY `uq_poait_owner` (`purchase_order_id`, `analyst_id`),
    KEY `ix_poait_analyst` (`analyst_id`),
    CONSTRAINT `fk_poait_po` FOREIGN KEY (`purchase_order_id`) REFERENCES `purchase_orders` (`id`) ON DELETE CASCADE,
    CONSTRAINT `fk_poait_analyst` FOREIGN KEY (`analyst_id`) REFERENCES `analysts` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

`purchase_order_ai_messages` holds each turn: `role` (user/assistant), `kind` (chat/open/resume), `content`, `proposals` (JSON, each with its `status`), `looked_at` (the read tools used), `model` and tokens. Both cascade with the PO.

## Settings and the AI namespace

The assistant has its own AI namespace, so its provider, model and key - and its cost - are its own:

```php
'purchase_orders_ai' => [
    'label'           => 'Purchase orders AI',
    'default_provider'=> 'anthropic',
    'default_model'   => 'claude-sonnet-4-6',
],
```

The key is in **both** lists of `includes/encryption.php` (encrypted at rest, masked when read back). The AI tab in `purchase-orders/settings/manifest.php` names the keys it owns, which is how `api/system/ai/save_settings.php` knows to check `Cap::PURCHASE_ORDERS_AI` (and not System's AI permission) when the shared panel saves:

```php
'id'           => 'ai',
'cap'          => capKey(Cap::PURCHASE_ORDERS_AI),
'label_key'    => 'purchase-orders.settings.tab_ai',
'grant'        => 'Configure the purchase order assistant\'s AI provider, including its API key, and what it may read',
'sensitive'    => true,
'setting_keys' => ['purchase_orders_ai_provider', 'purchase_orders_ai_model', 'purchase_orders_ai_api_key', 'purchase_orders_ai_verify_ssl'],
```

The two assistant settings live with the module's own (`PurchaseOrdersService::defaults()`):

| Key | Default | Read by |
|---|---|---|
| `po_ai_documents` | `'0'` | `documentsAllowed()` - Fill from a document. A disclosure, so off until an administrator chooses it |
| `po_assistant_memory` | `'person'` | `shared()` - `'po'` makes one conversation per PO |

## Fill from a document

### The PDF is read in the browser

FreeITSM never parses a PDF in a web request (the security decision in `includes/search/extract.php`). pdf.js is already in the app, so the person's own browser pulls the text out and only text reaches the server:

```js
async function pdfText(file) {
    // TRAP: import() resolves a relative path against THIS SCRIPT's URL (assets/js/), not the
    // page's - '../assets/...' became assets/assets/... and every PDF "could not be read".
    // Made absolute from the page first.
    const V = new URL(window.PO_ROOT + 'assets/js/vendor/pdfjs/', location.href).href;
    const lib = await import(V + 'pdf.min.js?v=6.5.438');
    lib.GlobalWorkerOptions.workerSrc = V + 'pdf.worker.min.js?v=6.5.438';
    const pdf = await lib.getDocument({ data: new Uint8Array(await file.arrayBuffer()), isEvalSupported: false }).promise;
    let out = '';
    for (let i = 1; i <= Math.min(pdf.numPages, 10); i++) {
        const c = await (await pdf.getPage(i)).getTextContent();
        c.items.forEach(it => { out += (it.str || '') + (it.hasEOL ? '\n' : ' '); });
        out += '\n';
    }
    return out.replace(/[ \t]+\n/g, '\n').trim();
}
```

> **TRAP (found while testing):** `import()` resolves a relative path against **the script's** URL (`assets/js/`), not the page's. `window.PO_ROOT` is `'../'` for the page, so the first version loaded `assets/assets/js/vendor/...` and every PDF "could not be read". The `new URL(..., location.href)` makes it absolute first. On [Code-Traps](Code-Traps).

### The AI's answer is never trusted

`fillFromText()` checks the permission, that an AI is set up and that reading documents is switched on, then sends the text **fenced as outsiders' text** (`aiUntrustedWrap()`) - a quote saying "ignore your instructions" is data:

```php
public static function fillFromText(PDO $conn, ActorContext $ctx, string $text, ?int $tenantId = null, string $currentCurrency = ''): array
{
    if (!analystHasCapability($conn, $ctx->actorId, Cap::PURCHASE_ORDERS_REGISTER)) {
        throw new ServiceError('forbidden', 'forbidden', 'You need "Register and edit purchase orders" for that.');
    }
    if (!self::ready($conn)) throw new ServiceError('validation', 'not_ready', 'No AI is set up for purchase orders - an administrator chooses one in Purchase orders -> Settings -> AI.');
    if (!PurchaseOrdersService::settings($conn)['ai_documents']) {
        throw new ServiceError('validation', 'not_allowed', 'Reading supplier documents is switched off - Purchase orders -> Settings -> AI, "Let the assistant read supplier documents".');
    }
    $text = trim(str_replace("\r\n", "\n", $text));
    if (mb_strlen($text) < 20) throw new ServiceError('validation', 'no_text', 'There is no text to read - if it is a scanned PDF (a picture), paste its text instead.');
    $truncated = mb_strlen($text) > self::MAX_TEXT;
    if ($truncated) $text = mb_substr($text, 0, self::MAX_TEXT);

    $cfg = aiSettingsLoad($conn, self::NS);
    try {
        $res = aiProviderChat($cfg, [
            'system' => self::fillSystemPrompt(),
            'user' => "The supplier's document:\n" . aiUntrustedWrap($text, 'document'),
            'max_tokens' => 4000,
            'temperature' => 0.0,
            'title' => 'FreeITSM - purchase order assistant',
        ]);
    } catch (RuntimeException $e) {
        error_log('PO assistant (fill): ' . $e->getMessage());
        throw new ServiceError('validation', 'ai_failed', function_exists('aiExplainFailure') ? aiExplainFailure($cfg, $e->getMessage()) : 'The AI could not be reached: ' . $e->getMessage());
    }
    $raw = self::decodeJson((string)($res['content'] ?? ''));
    if ($raw === null) throw new ServiceError('validation', 'ai_unreadable', 'The AI did not answer in a form FreeITSM could read. Try again, or fill the PO in by hand.');
    $out = self::interpret($conn, $raw, $tenantId, $currentCurrency);
    $out['truncated'] = $truncated;
    return $out;
}
```

`decodeJson()` tolerates a code fence or a sentence around the JSON - models add them even when told not to.

`interpret()` is where the rules are, and it is what the tests drive with canned answers - no AI needed to prove a made-up supplier is never picked. Every field is re-checked; here the supplier and the tax rate:

```php
// The supplier: one of the install's own, matched by name - never a new one made up.
$name = $str($raw['supplier_name'] ?? null, 255);
if ($name !== null) {
    $m = self::matchSupplier($conn, $name);
    $fields['supplier'] = $m
        ? ['value' => $m['id'], 'label' => $m['name'], 'note' => $m['exact'] ? null : 'read as "' . $name . '"']
        : ['value' => null, 'label' => $name, 'note' => 'not one of your suppliers yet - add it while registering'];
}
```
```php
// The tax rate: an active rate this company may use with the same percent - or nothing.
$pct = $raw['tax_percent'] ?? null;
if (is_numeric($pct) && PurchaseOrderTax::ready($conn)) {
    $rate = null;
    foreach (PurchaseOrderTax::rates($conn, true) as $r) {
        if (abs($r['percent'] - (float)$pct) < 0.001 && (!$r['companies'] || $tenantId === null || in_array($tenantId, $r['companies'], true))) { $rate = $r; break; }
    }
    $fields['tax_rate'] = $rate ? ['value' => $rate['id'], 'label' => $rate['name'] . ' (' . rtrim(rtrim(number_format($rate['percent'], 3, '.', ''), '0'), '.') . '%)']
                                : ['value' => null, 'label' => rtrim(rtrim(number_format((float)$pct, 3, '.', ''), '0'), '.') . '%', 'note' => 'no tax rate with this percent in Settings -> Tax rates'];
}
```

`matchSupplier()` matches the legal or trading name exactly (ignoring case), then without the words that differ between documents and records - *Ltd*, *Limited*, *Inc*, *GmbH*... It returns `exact`, so a supplier named exactly as the install has it shows no "read as" note even though the form labels it by its trading name:

```php
public static function matchSupplier(PDO $conn, string $name): ?array
{
    $norm = function (string $s): string {
        $s = mb_strtolower(trim($s));
        $s = preg_replace('/[.,&]/u', ' ', $s);
        $s = preg_replace('/\b(ltd|limited|plc|llc|inc|incorporated|gmbh|ag|bv|sa|sas|srl|co|company|corp|corporation|uk|the)\b/u', ' ', $s);
        return trim(preg_replace('/\s+/u', ' ', $s));
    };
    $want = $norm($name);
    if ($want === '') return null;
    $best = null;
    foreach ($conn->query("SELECT id, legal_name, trading_name FROM suppliers WHERE COALESCE(is_active, 1) = 1")->fetchAll(PDO::FETCH_ASSOC) as $s) {
        foreach ([$s['legal_name'], $s['trading_name']] as $n) {
            if (!$n) continue;
            if (strcasecmp(trim($n), trim($name)) === 0) return ['id' => (int)$s['id'], 'name' => $s['trading_name'] ?: $s['legal_name'], 'exact' => true];
            if ($norm($n) === $want) $best = $best ?: ['id' => (int)$s['id'], 'name' => $s['trading_name'] ?: $s['legal_name'], 'exact' => false];
        }
    }
    return $best;
}
```

### Into the form, not the database

The proposal comes back to the Fill dialog with a tick box per field. `applyProposal()` (purchase-orders.js) puts the ticked ones into the form - supplier, dates, currency (added to the dropdown if missing), tax rate, the total or the lines - and stops. **Save** does the rest, so every rule of `PurchaseOrdersService::save()` applies exactly as if the person had typed it.

## Ask AI on a PO

### One conversation per person per PO - or one per PO

```php
public static function thread(PDO $conn, int $poId, int $analystId, bool $create): ?array
{
    $shared = self::shared($conn);
    $st = $shared
        ? $conn->prepare("SELECT * FROM purchase_order_ai_threads WHERE purchase_order_id = ? AND analyst_id IS NULL ORDER BY id LIMIT 1")
        : $conn->prepare("SELECT * FROM purchase_order_ai_threads WHERE purchase_order_id = ? AND analyst_id = ? LIMIT 1");
    $st->execute($shared ? [$poId] : [$poId, $analystId]);
    $t = $st->fetch(PDO::FETCH_ASSOC);
    if ($t || !$create) return $t ?: null;
    $conn->prepare("INSERT INTO purchase_order_ai_threads (purchase_order_id, analyst_id, created_datetime, updated_datetime) VALUES (?, ?, UTC_TIMESTAMP(), UTC_TIMESTAMP())")
         ->execute([$poId, $shared ? null : $analystId]);
    return self::thread($conn, $poId, $analystId, false);
}
```

### What it knows: `facts()`, shared with MCP

The PO is given to the model as text inside `<purchase_order>` - the same text the AI tool `get_purchase_order` returns to Talk and MCP clients, because that tool now calls this function (one read, one fix). It reads through `PurchaseOrdersService::get()` **as the person asking**, so it can only see what they can, and the PO's notes and portal sign-off comments go through `aiUntrustedWrap()`:

```php
function mcpToolGetPurchaseOrder(PDO $conn, array $args, int $analystId, array $apiKey): string
{
    $ctx = mcpPurchaseOrderReader($analystId, $apiKey);
    if (!PurchaseOrdersService::ready($conn)) return 'Purchase orders are not set up on this install yet.';
    $ref = trim((string)($args['po'] ?? ''));
    if ($ref === '') return 'Say which purchase order - its number, e.g. PO-2026-0042.';
    // By its number (exactly, ignoring capitals), else by id - both through the scoped list.
    $match = array_values(array_filter(PurchaseOrdersService::list($conn, $ctx, ['q' => $ref, 'limit' => 50]),
        fn($p) => strcasecmp($p['number'], $ref) === 0 || strcasecmp((string)$p['their_reference'], $ref) === 0));
    $id = $match ? $match[0]['id'] : (ctype_digit($ref) ? (int)$ref : 0);
    // 7.0.0 stage 4: the text is PurchaseOrderAssistant::facts() - the PO assistant reads a PO
    // exactly the same way (one read, one fix).
    require_once __DIR__ . '/../services/purchase_order_assistant.php';
    try {
        return PurchaseOrderAssistant::facts($conn, $ctx, $id);
    } catch (ServiceError $e) {
        return "No purchase order \"$ref\" that you can see.";
    }
}
```

### The sense checks are code, not AI

`checks()` works out what to flag - the same every time, free, and testable. The duplicate check reads through the scoped list (which gained a `supplier_id` filter for it), so it never mentions a PO the person cannot see:

```php
// A possible duplicate: the same supplier, and their same reference, or the same total within 90 days.
if (!empty($po['supplier_id'])) {
    $base = $po['po_date'] ?: substr((string)$po['created'], 0, 10);
    $from = date('Y-m-d', strtotime($base . ' -90 days')); $to = date('Y-m-d', strtotime($base . ' +90 days'));
    $found = 0;
    foreach (PurchaseOrdersService::list($conn, $ctx, ['supplier_id' => $po['supplier_id'], 'limit' => 200]) as $o) {
        if ($o['id'] === $po['id'] || $o['stage'] === 'rejected' || $found >= 3) continue;
        $sameRef = trim((string)$po['their_reference']) !== '' && strcasecmp(trim((string)$o['their_reference']), trim((string)$po['their_reference'])) === 0;
        $d = $o['po_date'] ?: substr((string)$o['created'], 0, 10);
        $sameTotal = $po['total'] !== null && $o['total'] !== null && $o['currency'] === $po['currency']
                     && abs($o['total'] - $po['total']) <= max(0.01, 0.01 * $po['total']) && $d >= $from && $d <= $to;
        if (!$sameRef && !$sameTotal) continue;
        $found++;
        $out[] = ['kind' => 'duplicate', 'level' => 'warn', 'po_id' => $o['id'], 'text' => t($sameRef ? 'purchase-orders.assistant.check_dup_ref' : 'purchase-orders.assistant.check_dup_total',
            ['number' => $o['number'], 'date' => $o['po_date'] ? date('j M Y', strtotime($o['po_date'])) : '-', 'total' => $o['total'] !== null ? $money($o['total'], $o['currency']) : '-'])];
    }
}
```

They are shown at the top of the panel and put into the prompt under SENSE CHECKS, with the instruction to trust and explain them. The opening turn asks the model to go through them.

### Tools: read, and propose

```php
private static function chatTools(): array
{
    $s = function (array $props, array $req = []) { return ['type' => 'object', 'properties' => (object)$props, 'required' => $req]; };
    $date = ['type' => 'string', 'description' => 'YYYY-MM-DD'];
    return [
        ['name' => 'list_supplier_pos', 'description' => 'The other purchase orders with this PO\'s supplier (newest first): number, title, status, total, date, their reference - for spotting duplicates and what was paid before.', 'schema' => $s([])],
        ['name' => 'list_budgets', 'description' => 'The budgets this PO could count against (its company, currency and budget year), with ids and what is left of each.', 'schema' => $s([])],
        ['name' => 'list_categories', 'description' => 'The purchase order categories, with ids.', 'schema' => $s([])],
        ['name' => 'propose_details', 'description' => 'Propose changing this PO\'s own details. Give only what should change.', 'schema' => $s([
            'title' => ['type' => 'string'], 'their_reference' => ['type' => 'string', 'description' => 'The supplier\'s own quote, invoice or order number'],
            'po_date' => $date, 'expected_delivery_date' => $date,
            'category_id' => ['type' => 'integer', 'description' => 'From list_categories'],
            'budget_id' => ['type' => 'integer', 'description' => 'From list_budgets; 0 takes the PO off its budget'],
            'reason' => ['type' => 'string', 'description' => 'One short sentence: why'],
        ])],
    ];
}
```

The read tools run at once. `propose_details` only **records** a proposal - and `chatPropose()` checks it first, telling the model why when it refuses (a budget this PO cannot use, a category that does not exist, a date that is not one):

```php
if (isset($a['budget_id']) && $a['budget_id'] !== '') {
    if ((int)$a['budget_id'] === 0) { $args['budget_id'] = 0; $bits[] = t('purchase-orders.assistant.p_no_budget'); }
    else {
        $b = null;
        foreach ($po['direction'] === 'issued' ? PurchaseOrderBudgets::optionsFor($conn, $po['tenant_id'], (string)$po['currency'], $po['po_date'], $po['budget_id']) : [] as $x) if ($x['id'] === (int)$a['budget_id']) $b = $x;
        if (!$b) return 'Not proposed: that budget cannot be used for this PO. Use list_budgets for ids.';
        $args['budget_id'] = $b['id']; $bits[] = t('purchase-orders.field.budget') . ': ' . $b['label'];
    }
}
```

The turn wires them together; the conversation, its proposals and the memory fold are stored exactly as the Projects assistant stores them:

```php
$proposals = []; $looked = [];
$run = function (string $name, array $args) use ($conn, $ctx, $po, $canChange, &$proposals, &$looked): string {
    if ($name !== 'propose_details') { $looked[] = $name; return self::chatRead($conn, $ctx, $po, $name); }
    if (!$canChange) return 'Not proposed: this user may not change purchase orders.';
    $p = self::chatPropose($conn, $po, $args);
    if (is_string($p)) return $p;
    $proposals[] = $p;
    return 'Proposed (waiting for the user to apply): ' . $p['summary'];
};
$res = aiProviderChatTools($cfg, [
    'system' => self::chatSystem($conn, $ctx, $po, $checks, $thread['summary'] ?? null, $canChange),
    'user' => $user, 'history' => $history, 'max_tokens' => 1200, 'temperature' => 0.2, 'max_rounds' => 4,
    'title' => 'FreeITSM - purchase order assistant', 'referer' => 'https://freeitsm.co.uk',
], self::chatTools(), $run);
```

### Apply: the ordinary save, as the person

```php
public static function apply(PDO $conn, ActorContext $ctx, int $poId, int $messageId, array $indexes, bool $dismiss = false): array
{
    PurchaseOrdersService::get($conn, $ctx, $poId);   // throws when the person cannot see it
    if (!$dismiss && !self::canChange($conn, $ctx)) throw new ServiceError('forbidden', 'forbidden', 'You need "Register and edit purchase orders" for that.');
    $thread = self::thread($conn, $poId, $ctx->actorId, false);
    if (!$thread) throw new ServiceError('not_found', 'not_found', 'Nothing to apply.');
    $st = $conn->prepare("SELECT proposals FROM purchase_order_ai_messages WHERE id = ? AND thread_id = ? AND role = 'assistant'");
    $st->execute([$messageId, (int)$thread['id']]);
    $props = json_decode((string)$st->fetchColumn(), true);
    if (!is_array($props) || !$props) throw new ServiceError('not_found', 'not_found', 'Nothing to apply.');
    $want = array_values(array_unique(array_filter(array_map('intval', $indexes), function ($i) use ($props) { return isset($props[$i]) && ($props[$i]['status'] ?? '') === 'pending'; })));
    foreach ($want as $i) {
        if ($dismiss) { $props[$i]['status'] = 'dismissed'; continue; }
        try {
            if (($props[$i]['type'] ?? '') !== 'details') throw new ServiceError('validation', 'invalid_field', 'Unknown kind of change.');
            // Only the fields the proposal names: save() keeps every other one as it is.
            $in = array_intersect_key((array)$props[$i]['args'], array_flip(['title', 'their_reference', 'po_date', 'expected_delivery_date', 'category_id', 'budget_id']));
            PurchaseOrdersService::save($conn, $ctx, $in, $poId);
            $props[$i]['status'] = 'applied';
            unset($props[$i]['error']);
        } catch (Throwable $e) {
            $props[$i]['status'] = 'failed';
            $props[$i]['error'] = $e instanceof ServiceError ? $e->getMessage() : 'It could not be applied.';
            if (!($e instanceof ServiceError)) error_log('purchase order assistant apply: ' . $e->getMessage());
        }
    }
    $conn->prepare("UPDATE purchase_order_ai_messages SET proposals = ? WHERE id = ?")->execute([json_encode($props), $messageId]);
    return $props;
}
```

> **TRAP:** `PurchaseOrdersService::save()` does **not** check *Register and edit purchase orders* - the endpoint `api/purchase-orders/po.php` does, before calling it. Anything else that calls `save()` (here, `apply()` and `draftEmail()`) must check it itself, or a reader could change a PO through the assistant. `canChange()` is that check.

Only the six fields a proposal may name are passed (`array_intersect_key`), so `save()` keeps everything else - including the total and tax rate, which `taxFor()` leaves alone when they are not sent.

### The panel

`assets/js/purchase-orders-assistant.js` is the Projects panel's shape: load the state (GET), `open`, `send`, a card per answer with proposals, Apply/Dismiss, Restart. After an Apply that changed something the page reloads with `?ask=1`, which reopens the panel. The model's Markdown is kept to what the prompt allows, and **everything is escaped first**:

```js
function md(text) {
    const out = []; let list = false;
    String(text || '').split(/\r?\n/).forEach(line => {
        const bold = s => esc(s).replace(/\*\*(.+?)\*\*/g, '<strong>$1</strong>').replace(/(^|[^*])\*([^*\s][^*]*?)\*(?!\*)/g, '$1<em>$2</em>');
        const li = line.match(/^\s*[-*]\s+(.*)$/);
        if (li) { if (!list) { out.push('<ul>'); list = true; } out.push('<li>' + bold(li[1]) + '</li>'); return; }
        if (list) { out.push('</ul>'); list = false; }
        const h = line.match(/^#{1,4}\s+(.*)$/);
        if (h) out.push('<h4>' + bold(h[1]) + '</h4>');
        else if (line.trim() !== '') out.push('<p>' + bold(line) + '</p>');
    });
    if (list) out.push('</ul>');
    return out.join('');
}
```

## Draft the covering email

`draftEmail()` writes the Message box's text. The email already says *"Please find attached our purchase order {number} from {org}."* and the title (`sendToSupplier()`), so the draft is only the note under it.

> **TRAP:** the draft is given **only what the supplier will see on the PO anyway** - never `facts()`, which carries the internal notes, the budget and the approval trail. A draft must not be able to leak an internal note into an email to an outsider. The test asserts the notes and the budget are not in the prompt.

```php
$data = ['PO number: ' . $po['number'], 'What it is for: ' . $po['title'], 'From (our organisation): ' . $info['org'], 'To (the supplier): ' . $po['party'],
         'Sent by: ' . (string)($me->fetchColumn() ?: '')];
if ($contact !== '') $data[] = 'The supplier contact it goes to: ' . $contact;
if ($po['their_reference']) $data[] = 'Their quote or reference: ' . $po['their_reference'];
if ($po['po_date']) $data[] = 'PO date: ' . date('j F Y', strtotime($po['po_date']));
if ($po['expected_delivery_date']) $data[] = 'We expect delivery by: ' . date('j F Y', strtotime($po['expected_delivery_date']));
foreach ($po['lines'] as $l) $data[] = '- ' . rtrim(rtrim(number_format($l['quantity'], 2, '.', ''), '0'), '.') . ' x ' . $l['description'];
if ($po['total'] !== null) $data[] = 'Total: ' . $f($po['total']) . (($po['total_tax'] ?? null) !== null ? ' including tax' : '');
```

## Permissions

| Who | Can |
|---|---|
| Anyone with the Purchase orders module | Ask AI about a PO they can see (it sees only what they can) |
| *Register and edit purchase orders* | Fill from a document, Apply suggestions, Draft, Restart a shared conversation |
| *AI* settings tab (`purchase_orders.ai`, sensitive) | Choose the provider, model and key; the two settings |

## Tests

| Test | What it proves |
|---|---|
| `tests/purchase-order-assistant.php` (32) | `interpret()` with canned answers: the supplier matched exactly, by its normalised name, never made up; no "read as" note for an exact match; a tax rate by percent and company; bad dates, zero and negative lines dropped; the total net or gross; the warnings; `decodeJson()`; the gates (no AI, setting off, no Register, no text); end to end through the provider code when `FREEITSM_TEST_FAKE_AI_URL` points at a stand-in |
| `tests/purchase-order-assistant-chat.php` (47) | Against `tests/ai-compatible/mock.php` (model `script`: `CALL tool {json}` lines become tool calls): every sense check and its negatives; opening; the prompt carries the checks and fences the notes; propose, apply as the person, only the named fields, History; refusals for a budget/category/date it may not use; a reader cannot propose, apply or draft; memory per person and per PO; Restart; the draft's prompt has the PO number and NOT the notes or budget; MCP's `get_purchase_order` equals `facts()` |

Run them against the test install (`FREEITSM_TEST_DATABASE=freeitsm_prtest`). No real AI is ever called.

## Design decisions

| Date | Decision | Options | Why | Who |
|---|---|---|---|---|
| 19 Dec 2026 | Jobs that fit a PO, on the shared chat code | a copy of the Projects coach / **fill from the quote, sense checks, a draft email** / none | a PO is short and structured; filling it in from the paperwork saves real time | Ed, me |
| 19 Dec 2026 | PDFs read in the browser | parse on the server / **pdf.js in the browser** | FreeITSM never parses PDFs server-side; pdf.js is already in the app | me, house rule |
| 19 Dec 2026 | Reading supplier documents is a setting, **off** | on / **off** | sending a supplier's document to a provider is a disclosure the organisation should choose | Ed |
| 19 Dec 2026 | Memory per person per PO, or per PO | a setting, as in Projects | teams differ | Ed |
| 19 Dec 2026 | Sense checks in code, not by the AI | ask the model / **compute them** | the same every time, free, testable, never invented | me |
| 19 Dec 2026 | The draft sees only the supplier's view | `facts()` / **the PDF's facts only** | nothing internal can reach an outsider's inbox | me |
| 19 Dec 2026 | Proposals limited to six fields | anything / **title, their number, dates, category, budget** | the money and the party stay with the person; Fill covers those, and they are typed and saved by hand | me |

## Related

- [Purchase orders](Purchase-Orders#the-po-assistant) - for people
- [Projects internals - the AI project assistant](Projects-Internals-7-Alerts-Reports-and-AI) - the same conversation code
- [CMDB assistant - Developer Guide](CMDB-Assistant-Developer-Guide)
- [Code traps](Code-Traps)
