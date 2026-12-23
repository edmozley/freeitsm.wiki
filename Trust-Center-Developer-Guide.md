# Trust Center - developer guide

User page: [Trust Center](Trust-Center). Roadmap: [Enterprise readiness roadmap](Enterprise-Readiness-Roadmap), item 5 (stage 1). Stage 2 - the web chat AI label, the portal's How AI is used page and the two Trust Center rows about them (`trustCenterAiFacts()`) - is in [AI transparency - developer guide](AI-Transparency-Developer-Guide#the-trust-center-rows).

## Files

| File | What it does |
|---|---|
| `includes/trust_center.php` | Settings, the access rule (`trustCenterAllowed()`), and the facts (`trustCenterFacts()`) |
| `system/trust-center/index.php` | The page: facts drawn server-side, the access panel for administrators, Print |
| `api/system/trust_center.php` | GET `settings`, POST `save` - administrators only, changes logged as `trust_center_access` |
| `system/includes/page_access.php` | The System gate - a `['trust_center' => true]` grant asks `trustCenterAllowed()` |
| `system/includes/areas.php` | The System card (`trust-center/`, group `signin`) |
| `includes/waffle-menu.php` | The account-menu link for non-administrators who are allowed |
| `includes/feature_bingo/cards/system-integrations.php` | Card `system.trust_center` |
| `tests/trust-center.php` | Access rules, no API key in the facts, every feature listed (14) |

## Settings

| Key | Values | Default | Read by |
|---|---|---|---|
| `trust_center_access` | `admins` / `named` / `all` | `admins` (also for any unknown value) | `trustCenterSettings()` |
| `trust_center_people` | JSON list of analyst ids | `[]` | `trustCenterSettings()` |

## Who may open it

```php
function trustCenterAllowed(PDO $conn, int $analystId): bool
{
    if ($analystId <= 0) return false;
    try {
        $st = $conn->prepare('SELECT is_active FROM analysts WHERE id = ?');
        $st->execute([$analystId]);
        if ((int)$st->fetchColumn() !== 1) return false;
        if (analystIsAdmin($conn, $analystId)) return true;
    } catch (Throwable $e) {
        return false;   // fail closed
    }
    $s = trustCenterSettings($conn);
    if ($s['access'] === 'all') return true;
    if ($s['access'] === 'named') return in_array($analystId, $s['people'], true);
    return false;
}
```

- **Administrators always** (`TRAP:` in the file): a named list that left admins out would lock out the people who can fix what the page shows.
- The page sets `$system_page_grant = ['trust_center' => true]` before `page_gate.php`; `systemPageAllowed()` hands that grant to `trustCenterAllowed()`. Other System pages are untouched - the test checks a page with no grant still refuses a non-admin.
- The account-menu link reads only `trustCenterSettings()` (one query per page) and shows for `all`, or for `named` when the analyst is in the list. The page's own gate still decides.
- The settings API uses `admin_api_guard.php`: people allowed to **read** the page cannot change who else may.

## The facts

`trustCenterFacts()` returns `version`, `generated` (UTC), and two sections of rows `['text', 'state' => ok|warn|info|off, 'link', 'detail']`.

- **AI** walks `aiSettingsRegistry()` - the one list of AI features - and for each set-up feature (`aiConfigured(aiSettingsLoad(...))`) shows the provider label and the host from the provider's own URL:

```php
function trustCenterAiHost(array $cfg): string
{
    try {
        $url = AiProvider::fromConfig($cfg)->chatUrl($cfg);
        $host = (string)parse_url($url, PHP_URL_HOST);
        return $host !== '' ? $host : '-';
    } catch (Throwable $e) {
        return '-';
    }
}
```

  `aiSettingsLoad()` decrypts the API key to decide whether a feature is set up; the key never goes into the facts, and `tests/trust-center.php` checks no stored key appears in the encoded result.
- Confidential tickets: `ticketAiConfidentialPolicy()`. The AI log: `aiActivitySettings()` / `aiActivityTextReaders()`.
- **Security**: two-step sign-in from `analysts.totp_enabled`; encryption from `getEncryptionKey()`; HTTPS from the request; the ways in **summarised from `securityOverview()`** (doors switched on, doors with warnings) - one source, never a copy.

Adding a fact: one `trustCenterRow()` in the right function, its string under `system.trust.ai.*` or `system.trust.sec.*`, and a link to the setting.

## Print

`@media print` hides the header, the access panel and the links; the browser's print dialog makes the PDF. No PDF library is involved.

## Design decisions

| Date | Decision | Options | Chosen | Why | Who |
|---|---|---|---|---|---|
| 22 Dec 2026 | Where the AI transparency statement lives | wiki only / website / **website privacy page + wiki + an in-app page** | all three | the wiki and website say how FreeITSM works in general; only the install can say how it is set up | Ed |
| 22 Dec 2026 | Who may open it | admins only / **a setting** | setting: admins (default), admins + named people, every analyst | the page lists security gaps; a DPO or auditor should not need to be an admin | Ed asked for the choice; the default and the named list are mine, copying AI activity's named readers |
| 22 Dec 2026 | Facts or claims | "compliant" badges / **facts** | facts only | the organisation running FreeITSM holds the legal obligations and makes the judgement | me |
| 22 Dec 2026 | PDF | a PDF library / **print stylesheet** | print | nothing new to maintain; every browser saves print as PDF | me |
| 22 Dec 2026 | Security facts | copy the Security overview / **summarise it** | summarise + link | one source for the ways in | me |

## Tests

`tests/trust-center.php` (14): never saved = admins only; admin positive control; non-admin refused; named / not named / admin not named; every analyst; unknown stored value = admins only; a page with no grant still refuses; every feature listed; no API key in the facts; known states; providers and hosts for set-up features; no-telemetry line present. Restores both settings in `finally`.
