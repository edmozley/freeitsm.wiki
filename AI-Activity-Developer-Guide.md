# AI activity log - developer guide

How every AI call is recorded, and how to keep a new AI feature inside the log. User page: [AI activity](AI-Activity).

## Files

| File | What it does |
|---|---|
| `includes/ai_activity.php` | `aiActivityLog()` (one row, never throws), settings, the record context, the JSON-lines file, `aiActivityTidy()` |
| `includes/ai_provider.php` | `aiActivityWrap()`; `aiProviderChat()` and `aiProviderChatTools()` are thin recording wrappers round `...Unlogged()` |
| `includes/ai_settings.php` | `aiSettingsLoad()` puts `'ns'` on the config and remembers it (`aiActivityFeature()`) |
| `includes/rfp_ai.php` | `rfpAiCall()` and `rfpAiCallAnthropicStreaming()` wrapped the same way |
| `includes/ai_embeddings.php` | `aiEmbedBatch()` records one row per batch (how many texts, never the texts) |
| `includes/talk_live.php` | `talkLiveConnect()` records one row per live voice session |
| `api/system/ai_activity.php` | list, export, settings, and stored text for named readers |
| `system/ai-activity/index.php` | the screen |
| `cron/ai_activity_tidy.php` | the daily tidy (job `ai_activity_tidy` in `includes/job_registry.php`) |
| `tests/ai-activity-log.php` | 33 checks, including one real feature end to end through the stand-in model server |

## Schema

```sql
ai_activity_log  (id, feature, kind, provider, model, outcome, error, tokens_in, tokens_out,
                  duration_ms, items, actor_type, actor_id, record_type, record_id, endpoint,
                  ip_address, created_datetime)
ai_activity_text (log_id PK -> ai_activity_log.id ON DELETE CASCADE, prompt, response)
```

`ai_activity_text` is listed in db_verify's primary-key map (its key is not `id`). Settings live in `system_settings`: `ai_activity_keep_days` (365), `ai_activity_text_days` (0 = off), `ai_activity_text_readers` (JSON ids), `ai_activity_file` (0).

## The wrapper

Every route goes through one function, so success and failure are recorded the same way and the caller sees exactly what it saw before:

```php
function aiProviderChat(array $cfg, array $opts): array
{
    // The AI activity log (includes/ai_activity.php): every call is recorded, success or failure.
    return aiActivityWrap($cfg, 'chat', $opts, fn() => aiProviderChatUnlogged($cfg, $opts));
}
```

`aiActivityWrap()` times the call, records it, and re-throws any exception untouched. The prompt text is passed along but stored only when `ai_activity_text_days > 0`.

## Naming the feature

`aiSettingsLoad($conn, $ns)` returns `'ns' => $ns` on the config, so a call made with it is named. The Anthropic streaming path is handed a hand-built copy of the settings without `'ns'`, so `aiSettingsLoad()` also remembers the last feature loaded (`aiActivityFeature()`), and the streaming wrapper uses that; with no override it is the RFP Builder.

## Naming the record

A caller that knows what the call is about says so first:

```php
require_once __DIR__ . '/../../includes/ai_activity.php';   // the AI activity log names the record
aiActivityRecordContext('ticket', $ticketId);
```

Done today in the ticket summary, Read it, reply clean-up, merge summary, knowledge write-up and problem root-cause endpoints. A new feature that works on one record should add the same two lines.

## Traps

> **TRAP: recording must never break the AI call.** `aiActivityLog()` catches everything, has a re-entry guard, and writes through its **own** connection, so a caller's rolled-back transaction cannot take the audit row with it - and a failure to record never reaches the person using the feature.

> **TRAP: an administrator is not enough to read stored prompts.** Administrators hold every capability, so the gate is the named list `ai_activity_text_readers`, checked in `api/system/ai_activity.php`; every reading writes `ai_activity_text_read` to `system_logs`.

> **A new route to an AI provider must be wrapped.** Anything that sends text to a provider without going through `aiProviderChat()`, `aiProviderChatTools()`, `rfpAiCall*()`, `aiEmbedBatch()` or `talkLiveConnect()` is invisible to the log.

## Tests

```
php tests/ai-activity-log.php
```

Against a test install with `FREEITSM_TEST_DATABASE`, `FREEITSM_TEST_URL` and `FREEITSM_SESS_DIR`. It starts `tests/ai-compatible/mock.php` for the end-to-end check, so nothing is paid and nothing leaves the machine; its rows use features named `zz_activity_*` and are removed.

## Design decisions

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 21 Dec 2026 | Where the log lives | log files (`tail -f`) / **database, plus an optional file** | database + optional JSON-lines file | readable on screen by auditors without shell access, scoped, retained and exported; the file serves SIEMs | me |
| 21 Dec 2026 | Prompts and responses | never / always / **a setting, off by default** | setting | enterprise RFIs ask for retention to be stated and controlled; some organisations want them kept, others under GDPR want nothing kept | me |
| 21 Dec 2026 | Who may read stored text | a role capability / **a named list on the page** | named list | administrators hold every capability, so only a list can keep the text from them | me |
| 21 Dec 2026 | The SIEM file's content | **metadata only** / include text | metadata only | a file leaves FreeITSM's permissions; personal data should not | me |
