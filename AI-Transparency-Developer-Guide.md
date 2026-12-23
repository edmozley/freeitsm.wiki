# AI transparency - developer guide

User page: [AI transparency](AI-Transparency). Roadmap: [Enterprise readiness roadmap](Enterprise-Readiness-Roadmap), item 5 (stage 2; stage 1 is the [Trust Center](Trust-Center-Developer-Guide)).

Three pieces, all telling people when AI is involved:

1. **Web chat** - a per-widget setting `ai_label` (on by default): an **AI** tag on every AI answer and an opening line.
2. **The portal** - a **How AI is used** page (setting `self_service_ai_page`, off) with the Trust Center's AI facts in a requester's words.
3. **The Trust Center** - two rows saying whether 1 and 2 are in place.

## Files

| File | What it does |
|---|---|
| `api/webchat/widget.js` | The tag (`.who-row`, `.ai-tag`) in `addMessage()` for `kind === 'ai'`; the opening line in `renderChatShell()` |
| `api/webchat/config.php` | Sends `ai_label` to the widget - true only for an AI widget, and true before the column exists |
| `api/webchat/get_widgets.php`, `save_widget.php` | Read and write `webchat_widgets.ai_label` behind `tenancyColumnExists()` |
| `tickets/settings/index.php` | The tick **Tell visitors when an answer comes from AI** in the widget dialog's AI section |
| `includes/portal_ai_page.php` | `portalAiPageAllowed()`, `portalAiPageFacts()` - the AI facts only |
| `self-service/ai.php` | The portal page |
| `self-service/includes/header.php` | Nav item `ai` with `cap => 'ai_page'` |
| `includes/self_service_settings.php`, `api/system/self_service_portal.php`, `system/self-service/index.php` | The setting `self_service_ai_page` |
| `includes/trust_center.php` | Two rows in `trustCenterAiFacts()` |
| `lang/en/self-service.php` (`ai_page.*`, `nav.ai`), `lang/en/system.php` (`self_service.ai_page_*`, `trust.ai.webchat_*`, `trust.ai.portal_page_*`), `lang/en/tickets.php` (`settings.webchat.ai_label_visitors*`) | Strings |
| `tests/ai-transparency.php` | 25 checks, including the real widget in headless Chrome and the portal page over HTTP |

## Schema and settings

```sql
-- webchat_widgets (database/freeitsm.sql, includes/db_verify_schema.php)
`ai_label`           TINYINT(1) NOT NULL DEFAULT 1,
```

| Key | Where | Values | Default | Read by |
|---|---|---|---|---|
| `webchat_widgets.ai_label` | per widget | 0 / 1 | **1** - existing widgets get it when Database Verification adds the column | `config.php`, `get_widgets.php` |
| `self_service_ai_page` | `system_settings` | `'0'` / `'1'` | `'0'` | `selfServicePortalSettings()['ai_page']` |

## Web chat: on unless switched off - everywhere

The default has to hold in three places, or a missing value reads as "off":

```php
// api/webchat/config.php
'ai_label'        => $aiEnabled && (!array_key_exists('ai_label', $widget) || !empty($widget['ai_label'])),
```

- `$aiEnabled &&` - a widget with no AI has nothing to label, so the widget says nothing.
- `!array_key_exists(...)` - before Database Verification adds the column the widget row has no `ai_label`, and that must read as **on**, not as `empty()` = off. The same in `get_widgets.php` (`!array_key_exists('ai_label', $r) || !empty($r['ai_label'])`), in `save_widget.php` (a body without `ai_label` saves 1) and in the dialog (`widget.ai_label !== false`).

## Web chat: the tag

```javascript
if (m.kind === 'ai') {
    // Roadmap item 5 stage 2: say the answer came from AI (on unless the widget turns it off).
    // TRAP: the tag goes on kind 'ai' only - never on an analyst's reply, which is a person.
    if (cfg && cfg.ai_label) {
        var tag = '<span class="ai-tag" title="This answer was written by an AI assistant">AI</span>';
        who = '<span class="who-row">' + (m.name ? '<span class="who">' + esc(m.name) + '</span>' : '') + tag + '</span>';
    }
    row.innerHTML = '<div class="bubble rich">' + who + '<div class="md">' + markdownHtml(m.body) + '</div></div>';
```

`poll.php` sends each message's `kind` (`visitor | ai | agent | system`), and an analyst's reply arrives as `agent` with the same bubble look - so the tag keys on `kind`, never on `from`.

**Why `.who-row`**: the name (`.who`) is faded with `opacity: .6`. The first build put the tag inside it, and it came out washed out - a child can never be *less* transparent than its parent. The tag now sits beside the name in a flex row:

```javascript
'.who-row { display: flex; align-items: center; gap: 6px; margin: 0 0 2px 2px; } .who-row .who { margin: 0; }' +
```

## Web chat: the opening line

```javascript
// Roadmap item 5 stage 2: before the first question, say who answers. Only while the
// AI answers at all - a closed widget takes the message as a ticket and the AI is silent.
if (cfg && cfg.ai_label && cfg.is_open !== false) {
    addMessage({ kind: 'system', body: cfg.ai_offer_agent
        ? 'Answers here come from an AI assistant. You can ask for a person at any time.'
        : 'Answers here come from an AI assistant.' }, false);
}
```

It is drawn by `renderChatShell()`, so it appears both for a new chat and for one picked up again from `sessionStorage`. It is not stored in the transcript - it describes the widget, not the conversation. English, like every other sentence the widget writes.

## The portal page: AI facts only

```php
function portalAiPageFacts(PDO $conn): array
{
    $ai = trustCenterAiFacts($conn);
    $on = array_values(array_filter($ai['features'], fn($f) => !empty($f['on'])));
    ...
```

It reuses `trustCenterAiFacts()` for the feature table (one source - the registry `aiSettingsRegistry()`), and words its own lines for a requester (`self-service.ai_page.*`).

**TRAP:** never call `trustCenterFacts()` here - it carries the security half (who lacks two-step sign-in, the ways in, flagged doors). That helps an auditor and an attacker alike, and a portal is open to everyone a team supports. `tests/ai-transparency.php` checks the facts and the page's HTML for security words.

## The portal page: facts after the header

```php
require_once __DIR__ . '/includes/header.php';

// TRAP: read the facts AFTER the header - it is what loads the translations (and the
// portal person's language), and the facts are worded through t(). Read before it, every
// call failed with "undefined function t()" and the page said it could not be read.
$aiFacts = null;
try {
    $aiFacts = portalAiPageFacts($aiConn);
```

The access check (`portalAiPageAllowed()`) still runs **before** the header, as on `my-equipment.php` - a redirect needs no output sent yet. Only the facts move. The first build had both before the header; the CLI test passed (it loads i18n itself) and only the screenshot showed *"This page could not be read just now"*. The test now opens the page over HTTP as a portal person.

## The Trust Center rows

```php
$hasLabel = tenancyColumnExists($conn, 'webchat_widgets', 'ai_label');
$w = $conn->query('SELECT COUNT(*) AS n' . ($hasLabel ? ', SUM(w.ai_label = 0) AS unlabelled' : ', 0 AS unlabelled')
    . ' FROM webchat_widgets w JOIN messaging_channels c ON c.id = w.channel_id WHERE c.is_active = 1 AND w.ai_enabled = 1')->fetch(PDO::FETCH_ASSOC);
```

Only **active** widgets **with AI** count - the same set `secoverWebchat()` on Security overview uses. Any AI widget without the label makes a **Look** (`warn`) row; with none, no row at all. Then the portal page: **Good** when on, **Note** when off.

## Tests

`tests/ai-transparency.php` - see [Developer tests - Tickets](Developer-Tests-Tickets#testsai-transparencyphp).

```
FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_TEST_URL=http://localhost/freeitsm-prtest FREEITSM_SESS_DIR=C:/wamp64/tmp php tests/ai-transparency.php
```

## Design decisions

On the user page: [AI transparency - Why it works this way](AI-Transparency#why-it-works-this-way).
