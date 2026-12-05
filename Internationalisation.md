# Internationalisation (i18n)

FreeITSM has native multi-language support built in &mdash; no framework, no build step, no external translation service. UI strings are looked up at render time through a tiny `t('namespace.key')` helper that works identically in PHP and JavaScript, with automatic per-key fallback to English.

The active language follows the logged-in analyst's preference (set in **System → Preferences**), so two analysts on the same install can use the product in different languages.

## Supported locales (27)

| | | | |
|---|---|---|---|
| `en` English | `af` Afrikaans | `fr` Français | `de` Deutsch |
| `es` Español | `pt-BR` Português (BR) | `nl` Nederlands | `it` Italiano |
| `pl` Polski | `ru` Русский | `uk` Українська | `id` Bahasa Indonesia |
| `ms` Bahasa Melayu | `da` Dansk | `nb` Norsk bokmål | `nn` Norsk nynorsk |
| `el` Ελληνικά | `hi` हिन्दी | `bn` বাংলা | `ta` தமிழ் |
| `te` తెలుగు | `mr` मराठी | `kn` ಕನ್ನಡ | `ml` മലയാളം |
| `gu` ગુજરાતી | `pa` ਪੰਜਾਬੀ | `ko` 한국어 | `vi` Tiếng Việt |

**Korean (`ko`) and Vietnamese (`vi`)** were added on 2 December 2026 for [discussion #490](https://github.com/edmozley/freeitsm/discussions/490), and cover **Tickets, Assets, Knowledge, Tasks, Forms, Checklists, Calendar, Change Management, Problem Management, Service Status, Software, Watchtower, People, Contracts, Files, Morning Checks, Workflows, Reporting, the LMS, Starters & leavers, Projects, the CMDB, Domains, the War Room, the Network Mapper, Process Mapper, System Wiki, case report, Setup, help assistant, the self-service portal and the sign-in screens** plus the shared strings (the header, menus and common buttons) - 23,537 strings each, 87.2% of FreeITSM. **Every module except System** (3,441 strings) is translated. Every other module shows in English in these two languages, key by key, until it is translated: a locale may ship a subset of the modules. A help text that names a screen in an untranslated module (System → ...) keeps that screen's English name, because that is what the reader sees on it. See [Adding a language §12](Adding-a-Language-Developer-Guide#12-two-new-locales-for-three-modules-korean-and-vietnamese-2026-12-02).

**Greek (`el`)** was added in 5.0.0, translated from nothing to 100% in one pass - see [Adding a language §11](Adding-a-Language-Developer-Guide#11-a-brand-new-locale-greek-2026-11-11).

**German (`de`) says _Agent_ for a staff account** (5.16.0, [#496](https://github.com/edmozley/freeitsm/issues/496), raised by @Dr4inder) - *Agent* / *Agenten*, *Supportagent*, and so on, wherever English says *Analyst*. In German *Analyst* reads as a business or data analyst, not as the person who works the tickets. Only the German words changed: the field names, permissions and the REST API still say `analyst`, and `scripts/i18n_instructions.php` tells the translation pipeline to keep using *Agent* for German. A per-string choice of *Bearbeiter* where it reads better is left to a native speaker.

Norwegian ships as **both** written standards. Bokmål and Nynorsk are separate
locales rather than one "Norwegian", and they are listed under their native names
because a Nynorsk reader offered only "Norsk" cannot tell which one they will get.

Adding a language is a code change (add it to `I18n::SUPPORTED_LOCALES` and create the `lang/<code>/` folder) &mdash; deliberate, so the locale parameter can never be used for path traversal. Locale codes follow BCP&nbsp;47 (the same form used in the HTML `lang` attribute).

**Doing it in practice:** see **[Adding a Language — developer guide](Adding-a-Language-Developer-Guide)** for the fan-out workflow that translates all 23 modules, and the four verification checks that catch what the silent per-key fallback hides.

## How it works

> **Filling a language's gaps without a development environment:** System → Translations downloads the missing strings, takes them back translated and uses them straight away - see [Translations](Translations) *(after 5.19.0, #329)*.

- **Lang files** live at `lang/<locale>/<module>.php` and return a nested PHP array. The first dot-segment of a `t()` key is the filename; the rest walks the array. `t('cmdb.nav.browse')` → `lang/<locale>/cmdb.php` → `['nav']['browse']`.
- **PHP** calls `t('cmdb.nav.browse')` (or `htmlspecialchars(t(...))` for HTML output). Defined in `includes/i18n.php`.
- **JavaScript** calls `window.t('cmdb.nav.browse')`. The host page injects `window.translations` from `I18n::exportForJs([...])` with the English fallback already merged in per key; the JS bridge (`assets/js/i18n.js`) just walks the dotted path.
- **Per-key fallback.** If a locale file is missing a key (or doesn't exist at all), that single string falls back to English &mdash; everything else in the locale still applies. A completely unfilled key surfaces as the literal key, so gaps are visible during development rather than rendering blank.
- **Interpolation.** `t('common.welcome', ['name' => 'Ed'])` substitutes `{name}`. Unknown placeholders are left intact.
- **Locale resolution** (priority order): analyst's `interface_language` preference → browser `Accept-Language` (best supported match, primary-subtag fallback) → `en`. Changing it in Preferences persists to `user_preferences` and reloads the page.
- **Security.** Namespace identifiers are regex-validated; locale codes are checked against the supported list before being used as a path; the JS bridge JSON is emitted with `JSON_HEX_*` flags to prevent script-tag injection from a translation value.

## Module coverage

> **🇧🇷 Português (Brasil) — 100% complete (2026-06-28).** pt-BR has been brought to full key parity with English across all 23 modules: the six modules that had no pt-BR file (System, Contracts, Network Mapper, Self-Service, System Wiki, Setup) were translated, and every later-added key in the already-translated modules (notably the Tickets/Tasks/Workflows/Process-Mapper in-app help & SLA documentation) was filled in. Verified lint-clean with zero missing keys and zero placeholder mismatches. The per-locale tracker below still reflects the broader multi-locale rollout.

Internationalising a module happens in two phases: first its **pages are wired** (strings extracted to keys, the `t()` / `window.t()` bridge added), then the **19 locale files** are generated. The tracker below shows both at a glance.

| Module | 🔧 Pages wired | 🌍 Translations (19 locales) |
|--------|:--------------:|:----------------------------:|
| ✅ **Watchtower** | `█████` 2 / 2 | `█████` 19 / 19 |
| ✅ **Tickets** | `█████` 11 / 11 | `█████` 19 / 19 |
| ✅ **Tasks** | `█████` 6 / 6 | `█████` 19 / 19 |
| ✅ **Assets** | `█████` 7 / 7 | `█████` 19 / 19 |
| ✅ **Knowledge** | `█████` 4 / 4 | `█████` 19 / 19 |
| ✅ **Change Management** | `█████` 6 / 6 | `█████` 19 / 19 |
| ✅ **Calendar** | `█████` 4 / 4 | `█████` 19 / 19 |
| ✅ **Morning Checks** | `█████` 3 / 3 | `█████` 19 / 19 |
| ✅ **Reporting** | `█████` 5 / 5 | `█████` 19 / 19 |
| 🟡 **Software** | `█████` 6 / 6 | `█████` 18 / 19 |
| 🟡 **Forms** | `█████` 6 / 6 | `████░` 17 / 19 |
| ✅ **Service Status** | `█████` 3 / 3 | `█████` 19 / 19 |
| ✅ **LMS** | `█████` 3 / 3 | `█████` 19 / 19 |
| ✅ **Process Mapper** | `█████` 3 / 3 | `█████` 19 / 19 |
| ✅ **CMDB** | `█████` 4 / 4 | `█████` 19 / 19 |
| ✅ **Workflows** | `█████` 4 / 4 | `█████` 19 / 19 |
| 🟡 **System** | `█████` 11 / 11 | `░░░░░` 0 / 19 |
| 🟡 **Network Mapper** | `█████` 3 / 3 | `░░░░░` 0 / 19 |
| 🟡 **Self-Service** | `█████` 6 / 6 | `░░░░░` 0 / 19 |
| 🟡 **Contracts** | `█████` 21 / 21 | `░░░░░` 0 / 19 |
| 🟡 **System Wiki** | `█████` 7 / 7 | `░░░░░` 0 / 19 |
| 🟡 **Setup** | `█████` 1 / 1 | `░░░░░` 0 / 19 |

**Legend** — ✅ fully done · 🟡 in progress · ⬜ not started. _Pages wired_ counts full-document pages initialised for i18n (data pages such as uploaded course/SCORM content are excluded); _Translations_ counts the non-English `lang/<locale>/<module>.php` files present, out of 19. Per-key English fallback means any gap simply shows English, so nothing ever renders blank. _Updated 2026-06-03 — **English page-wiring is now complete for every module.** Contracts, System Wiki and the Setup installer were the final three to convert. The only remaining i18n work is translations: System, Network Mapper, Self-Service, Contracts, System Wiki and Setup still need their 19 locale files, and Software/Forms have 1–2 Indic locales left._

**What is *not* translated, by design:** user-authored and configurable data &mdash; CMDB CI values and user-defined class/property names, knowledge-article content, supplier/contract records, incident update text, etc. These are data, not UI chrome, so they always display as entered.

## Converting a module

The pattern is mechanical and mirrors any already-converted module (Tasks is the canonical reference):

1. **Extract** every user-facing string into `lang/en/<module>.php` as a grouped nested array (`nav`, `list`, `settings`, `toast`, `help`, …).
2. **Wire each full-HTML page**: `require_once 'includes/i18n.php'; I18n::initFromSession();`, set `$translationNamespaces = ['common', '<module>']`, set `<html lang="<?php echo htmlspecialchars(I18n::getLocale()); ?>">`, and emit the `window.translations` + `i18n.js` block in `<head>`.
3. **Replace literals** &mdash; PHP `<?php echo htmlspecialchars(t('<module>.key')); ?>`, JS `window.t('<module>.key', {param})`.
4. **Add the locale files** `lang/<locale>/<module>.php` for the other 19 languages. Missing keys fall back to English, so a partial file is always valid &mdash; you can ship incrementally.

Reuse the shared `common.*` namespace for cross-cutting strings (buttons, calendar month/weekday names) rather than duplicating them per module.

### Page titles: `pageTitle()`, never a string with the product in it

Every analyst page's browser tab reads **`<system name> - <module> - <page>`** ([#173](https://github.com/edmozley/freeitsm/issues/173)), built by one helper in `includes/system_name.php`:

```php
<title><?php echo htmlspecialchars(pageTitle('contracts', t('contracts.edit.page_title_edit'))); ?></title>
<title><?php echo htmlspecialchars(pageTitle('contracts')); ?></title>             // a module's front page
<title><?php echo htmlspecialchars(pageTitle(null, tr('sign_in', 'Sign In'))); ?></title> // outside any module
```

- **The first argument is the module's key in `common.modules`** (the names the waffle menu shows), so the module part is translated once. Help and settings pages pass the module's own `nav.help` / `nav.settings` label, as the header buttons do.
- **A title string holds only the page's own words** - "Edit contract", never "Service Desk - Edit contract". The system name is the administrator's setting (System -> Branding), and a string carrying it is frozen English in every language. Before #173, about 60 English strings (449 across the locales) had it baked in; they were stripped in every language at once, keeping each translation.
- A part equal to one already in the title is dropped, so a front page whose heading is the module's own name does not say it twice.
- **A record's name set from JavaScript is appended** to the server's title, captured once on the document so a repaint never stacks names: `document.title = (document.titleBase = document.titleBase || document.title) + ' - ' + name;` (domains, projects, diagrams, RFPs, form submissions, manager access).
- **Deliberately not in this shape:** the self-service portal (its own, customer-facing site), the public CSAT survey, and documents whose title becomes a PDF's file name (contract equipment report, merged-ticket PDF).

## Files

| Path | Purpose |
|------|---------|
| `includes/i18n.php` | `I18n` class + global `t()`; locale resolution, fallback, interpolation, `exportForJs()` |
| `assets/js/i18n.js` | Client-side `window.t()` mirroring the PHP contract |
| `lang/<locale>/<module>.php` | Per-locale, per-module translation arrays |
| `lang/<locale>/common.php` | Shared strings (buttons, calendar primitives, module names, account menu) |
