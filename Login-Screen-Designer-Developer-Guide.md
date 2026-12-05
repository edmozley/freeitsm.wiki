# Login Screen Designer — Developer Guide

How an administrator restyles three unauthenticated screens without ever being
able to inject anything into them.

User-facing page: [Login Screen Designer](Login-Screen-Designer).

## 🔴 The rule this feature exists to enforce

> **THE ADMINISTRATOR SUPPLIES VALUES, NEVER SYNTAX.**

The login page is the one page an attacker can view anonymously, and the one page
where every user types a password. Stored XSS there is the worst kind there is: it
runs **unauthenticated, for everybody, on the credential form**.

So nothing an administrator types is ever treated as HTML or as CSS. Every setting
declares a **type** and its permitted values; the page turns those values into
CSS; the administrator never writes any.

### ⚠️ And the line not to cross

**No "custom CSS" field and no "custom HTML" field, however often it is asked
for.** Every guarantee on this page is void the moment one exists — and it would
be void for anyone who ever compromises an administrator account, not just for the
administrator. If something cannot be expressed, the answer is another structured
control, not an escape hatch.

## Files

| File | What it holds |
|---|---|
| `includes/branding.php` | The validation table, the scopes, the CSS builder, presets |
| `includes/branding_preview.php` | The shared live-preview script |
| `system/branding/index.php` | The designer |
| `auth/login.php` · `self-service/login.php` · `index.php` | The three rendered screens |

---

## 🔑 One table drives save, render and the form

```php
$fields = [
    // ---- layout ----
    'form_position'   => ['type' => 'enum',   'default' => 'centre', 'values' => ['left', 'centre', 'right']],
    'card_style'      => ['type' => 'enum',   'default' => 'solid',  'values' => ['solid', 'glass', 'flat']],
    …
    'bg_from'         => ['type' => 'colour', 'default' => '#667eea'],
    'bg_dim'          => ['type' => 'int',    'default' => 30, 'min' => 0, 'max' => 80],
    'heading'         => ['type' => 'text',   'default' => '', 'max' => 80],
    'bg_image_path'   => ['type' => 'upload', 'default' => ''],
];
```

The shape is the point. **A control cannot be added to the screen and forgotten in
validation**, because the same array generates the form, checks the save and
filters the render. An unvalidated field on the login page is precisely the hole
everything else here is about — so the design makes it unreachable rather than
relying on remembering.

Five types: `enum` (one of `values`), `colour` (`#rrggbb`), `int` (clamped),
`text` (plain, trimmed, cut to `max` — **never HTML**), `upload` (a path inside
the branding directory that still exists).

## Validation runs at RENDER, not only at save

```php
/**
 * The whole design, validated. Safe to call on the login page: it swallows any
 * database failure and returns the defaults.
 */
function brandingLoginDesign(?PDO $conn = null, string $scope = 'login'): array
```

Saving is guarded, but a value that reached the row by **some other route** — a
restored backup, a direct `UPDATE`, an injection elsewhere in the application —
still cannot reach the page. The stored value is treated as untrusted input every
single time it is read.

This mirrors `includes/landing.php`, which took the same position for the same
reason: *the stored value is a KEY, never a path; anything unrecognised falls back
to the default.* **That is the doctrine for anything the front door reads.**

## The validator, type by type

```php
case 'colour':
    // Strict. "Starts with #" is not validation — `#fff; background:url(…)`
    // starts with # too.
    return preg_match('/^#[0-9a-fA-F]{6}$/', $raw) ? strtolower($raw) : $default;
```

That comment is the whole lesson. A permissive colour check is a CSS injection: the
value is interpolated into a stylesheet, so anything after a `;` is a new
declaration.

```php
case 'text':
    // Control characters stripped so a stored newline cannot break out of
    // an attribute even if a future caller forgets to escape.
    $clean = preg_replace('/[\x00-\x1F\x7F]/u', '', (string)$raw);
    return mb_substr($clean, 0, $spec['max']);
```

Defence in depth: the page escapes on output anyway. This is insurance against a
future caller who does not.

```php
case 'upload':
    return (brandingPathIsSafe((string)$raw) && file_exists(__DIR__ . '/../' . $raw)) ? $raw : $default;
```

Path **and** existence. A path that passes the safety check but names a deleted
file would render a broken image on the login screen.

### Anything invalid becomes the default, never an error

```php
/**
 * One value, validated against its declared type. Anything that does not fit
 * becomes the default — never an error, because this runs on the login page.
 */
```

A validation exception on the login page is an outage. Falling back is always the
right answer here.

## Scopes: three screens, one implementation

```php
function brandingScopes(): array
{
    return [
        // The welcome block (heading + line) is the landing page's alone.
        'login'  => ['prefix' => 'branding_login_',  'page' => 'auth/login.php',
                     'omit'   => ['welcome']],
        'portal' => ['prefix' => 'branding_portal_', 'page' => 'self-service/login.php',
                     'omit'   => ['welcome']],
        // No form on this one, so no form position and no panel style.
        'home'   => ['prefix' => 'branding_home_',   'page' => 'index.php',
                     // …and one line under the welcome heading is all that page has.
                     'omit'   => ['form_position', 'card_style', 'subheading2'],
                     // …and it keeps the theme's own background unless asked otherwise.
                     'defaults' => ['bg_style' => 'theme']],
    ];
}

function brandingScopeValid(string $scope): string
{
    return isset(brandingScopes()[$scope]) ? $scope : 'login';
}
```

A scope is a **key**, never a prefix taken from a request — `brandingScopeValid()`
funnels anything unknown to `login`, so a crafted `scope` parameter cannot be used
to read or write arbitrary `system_settings` rows.

### ⭐ `bg_style => 'theme'` on the landing page

`theme` means **emit no background at all**. The landing page already has a
theme-aware background *with a dark-mode variant*, and defaulting it to a gradient
would have broken dark mode for every existing install as a side effect of adding
a setting. **Opt in, do not opt out.**

The same reasoning fixes the other defaults: `#667eea → #764ba2` at `diagonal`,
logo at `250` — those are exactly what `auth/login.php` used to hardcode, so an install
that never opens the designer looks precisely as it always did. `logo_height`
defaults to `0`, meaning **no limit**, for the same reason: the height was never
constrained before, so nothing moves.

### ⭐ Two maxima, never two fixed dimensions

`logo_size` and `logo_height` are both **maxima**, and neither `width` nor `height`
is set:

```css
width: auto;
height: auto;
max-width: min(var(--login-logo-size, 250px), 100%);
max-height: var(--login-logo-height, none);
```

This is not a stylistic choice. A `width` with a `max-height` beside it **distorts
the image** — the used width stays as declared while the height is cut, so the
logo is squashed. Leaving both dimensions `auto` and constraining the box lets the
browser keep the aspect ratio, and whichever limit binds first wins.

The `min(…, 100%)` is a separate guarantee: the sign-in card is 400px but only
about 296px of it is usable at 360px wide, and the logo is a file the customer
supplies, so a 600px upload must not push the card wider than the phone.

`--login-logo-height` is emitted as the literal `none` when the stored value is
`0`, because that is CSS's own word for no limit and the page reads the token
straight into `max-height`. The slider stores `0`; the screen shows *no limit*
rather than *0px*, which would describe a logo that is not drawn at all.

**One control cannot serve both logo shapes**, which is why there are two. The
bundled logo is 1124×301, so its width is the binding dimension and its height
never matters. A square logo asked for 250px wide is 250px *tall* and swallows the
card — reported by a customer whose logo is square. Width is the wrong handle for
that logo and no range on it would have helped.

### 🔴 The size control worked on one screen out of three

Worth knowing before you add the next token, because both failures are ordinary
and neither produced an error.

| Screen | What was wrong |
|---|---|
| `auth/login.php` | nothing — this is the one that worked, and the one that got tested |
| `self-service/login.php` | still had a hardcoded `width: 250px`. The token was never read |
| `index.php` | read the token, then a second `.company-logo { width: 300px }` further down the same stylesheet set it again. Same selector, same specificity, later in the file, so it won every time |

A token that is emitted correctly and a token that is *used* are different claims,
and only the second one is worth anything. The designer offered that control on
all three tabs the whole time. When you add a setting to a shared field table,
**verify it on every scope the table serves** — measuring the rendered element,
not reading the CSS, because the landing page's stylesheet said the right thing
one rule before it said the wrong one.

## ⚠️ The `sprintf` bug worth knowing about

```php
// ⚠️ %% — a literal percent has to be escaped in a sprintf template.
// Written as `30% 30%` the second one was eaten ('% 3' reads as a format
// spec) and the server produced `circle at 30%,` while the browser preview,
// which builds the same string without sprintf, produced the full one.
// Still valid CSS either way, which is exactly why it would have gone
// unnoticed — and a preview that disagrees with the page is the one thing
// this design is supposed to rule out.
'radial'      => 'radial-gradient(circle at 30%% 30%%, %1$s, %2$s)',
```

Two lessons. **Valid-but-wrong output is the hardest kind to catch** — no error,
no warning, just a slightly different gradient. And a preview built by different
code from the page will eventually disagree with it; that is the failure mode the
whole preview design exists to prevent.

## The live preview

`includes/branding_preview.php` is shared by all three rendered pages, so **the
preview is the real page** rather than a mock-up of it.

Transport, and why each part is safe:

```
   🔑 Why this is not a hole:
     · BroadcastChannel is SAME-ORIGIN. No other site can post to it.
     · It changes colours and layout in ONE browser and writes nothing.
       Persisting still goes through the guarded, validated save endpoint.
     · The values are re-checked here anyway — a colour must match
       #rrggbb and a layout must be one of the known words — so this path
       keeps the same discipline as the server even where it need not. */
```

Two mechanisms because the preview runs both **in a tab of its own** (which
`BroadcastChannel` handles) and **in an iframe beside the controls** (which needs
`postMessage`). The origin check on the second is not optional — an unchecked
`message` listener on the login page would let any page that can frame it push
values in.

The preview applies design values only, exactly as the renderer does. It never
receives markup.

## Welcome text on the landing page (PR #527, #458)

*PR [#527](https://github.com/edmozley/freeitsm/pull/527) by @cloudcogsio, closing [#458](https://github.com/edmozley/freeitsm/issues/458). The user's view: [Login Screen Designer](Login-Screen-Designer) - § What you can change.*

The landing page (`index.php`, the **After sign-in** tab) greets an analyst with a headline and a tagline. Both fall back to the language file when blank (`common.home.welcome_heading`, *"What would you like to do?"*, and `common.home.welcome_subtitle`), so an empty field could never hide either. Hiding is therefore its own field, an `enum` in the one table:

```php
// Landing page only: which of the heading and the line under it to show.
// An empty heading cannot hide it - it falls back to "What would you
// like to do?" - so hiding is its own choice. `show` = both, as the page
// always was; `headline` / `tagline` = that one only; `hidden` = neither.
'welcome'         => ['type' => 'enum',   'default' => 'show', 'values' => ['show', 'headline', 'tagline', 'hidden']],
```

It is stored as the `system_settings` row `branding_home_welcome`. The two sign-in scopes list it in their `omit` (snippet above), so `brandingLoginFields('login')` and `('portal')` never offer, save or render it - no `branding_login_welcome` row can be written. Like every enum, an unknown stored value becomes the default `show` at render time.

### Rendering it - an attribute and CSS, no PHP branches

`index.php` prints the value on the welcome block and leaves both lines in the page:

```php
<div class="welcome-text" data-welcome="<?php echo htmlspecialchars($brand ? $brand['welcome'] : 'show'); ?>">
```

and its inline stylesheet hides what the value leaves out:

```css
/* System -> Branding -> After sign-in -> Welcome text. */
.welcome-text[data-welcome="hidden"],
.welcome-text[data-welcome="tagline"] h2,
.welcome-text[data-welcome="headline"] p { display: none; }
```

Keeping both lines in the markup is what lets the live preview switch between the four values without reloading. With `?nobranding=1` `$brand` is `null` and the attribute is `show`, so the safety valve brings the welcome text back too.

### The preview

`lnBroadcast()` in `system/branding/index.php` adds `welcome: d.welcome` to the message. `includes/branding_preview.php` checks it against its own list, as it does every enum, and sets the attribute - only `index.php` has a `[data-welcome]` block, so on the sign-in screens it does nothing:

```js
welcome:  ['show', 'headline', 'tagline', 'hidden']
```

```js
// The sign-in screens' heading, or the landing page's welcome headline.
setText('.login-header h1, .welcome-text h2', d.heading);
// Landing page only; no other screen has a [data-welcome] block.
var welcome = document.querySelector('[data-welcome]');
if (welcome) welcome.setAttribute('data-welcome', ok(ENUMS.welcome, d.welcome));
```

`setText()` used to prefix every selector with `.login-header `, which the landing page does not have, so the landing page's headline never followed the Headline box as you typed. It now takes the full selector.

### 🔴 LN_ALL_FIELDS - the login screen's fields are not the page's controls

The designer is one form for three scopes. It wired its `input` listeners from the current scope's fields and hid controls by looping over `LN_FIELDSET.login`. That worked while the analyst sign-in screen had every field - the other two only ever omitted some. `welcome` is the first field the login scope does **not** have, so the Welcome text select never sent a preview update and was never hidden on the sign-in tabs. The fix is the union of every scope's fields:

```js
// Every screen's fields together. Some (welcome) exist on one screen only,
// so the login screen's list is not the list of controls on the page.
const LN_ALL_FIELDS = [...new Set(LN_SCOPES.flatMap(sc => Object.keys(LN_FIELDSET[sc])))];
```

used for both the listeners and the hiding in `lnSwitch()`:

```js
for (const f of LN_ALL_FIELDS) {
    const el = lnEl(f);
    if (el) el.addEventListener('input', lnSync);
}
```

```js
// Hide the controls this screen has no use for.
for (const f of LN_ALL_FIELDS) {
    const el = lnEl(f);
    if (!el) continue;
    const holder = el.closest('.dlabel') || el.parentElement;
    if (holder) holder.setAttribute('data-field-hidden', LN_FIELDS[f] ? '0' : '1');
}
```

**If you add a field to one scope only, it already works** - but never go back to looping over one scope's list. The same PR removed `LN_SAVED` (the login scope's saved design) from `lnRead()`: a field with no control on the page now falls back to `LN_ALL[LN_SCOPE][f]`, the current screen's value, not the analyst sign-in screen's.

### Two more preview fixes in the same PR

- **Theme previews as the page's own background.** `lnCss()` used to emit `--login-bg` for every style; for `theme` it now emits none, exactly as `brandingLoginCss()` does, so the preview shows the theme background (and its dark-mode variant) rather than a gradient the saved page would not have.
- **A picked-but-unsaved picture shows at once.** Choosing a file makes a `blob:` URL, kept per screen in `LN_PICKED`, and the preview uses it in preference to the saved `bg_image_path`:

```js
const saved = (typeof d.bg_image_path === 'string' && /^[A-Za-z0-9._\/-]+$/.test(d.bg_image_path)) ? LN_BASE + d.bg_image_path : '';
const img   = LN_PICKED[LN_SCOPE] || saved;
if (d.bg_style === 'image' && img) bg = `url('${img}') center/cover no-repeat`;
// `theme` sets no background, leaving the page's own, as brandingLoginCss() does.
return (d.bg_style === 'theme' ? [] : [`--login-bg: ${bg}`]).concat([
```

The saved path is checked against the same characters `brandingPathIsSafe()` allows before it goes into a `url()`, and a `blob:` URL is same-origin and made by the browser, so neither can carry CSS of its own. The upload itself still happens only on **Save**, through the validated endpoint.

## 🔑 Lockout is a real hazard

White text on a white background, or a logo scaled over the form, and **nobody can
sign in to undo it — including the administrator who did it**.

```php
/*  ?nobranding=1  renders the stock screen. 🔑 A safety valve, not a … */
$brandNone    = isset($_GET['nobranding']);
```

Present on all three pages. Document it **next to the settings**, because a safety
valve nobody knows about is not one.

**It is not a bypass.** It changes appearance only — no authentication step is
skipped and no access is granted. Treating it as a secret would be security
theatre; treating it as a documented escape hatch is the honest design.

`brandingContrastRatio()` also warns in the designer before a combination gets
that far.

## Adding a control

1. Add one row to `$fields` in `brandingLoginFields()` with its type and bounds.
2. Add the input to `system/branding/index.php`.
3. If it affects appearance, emit it from `brandingLoginCss()`.
4. If a scope should not have it, add it to that scope's `omit`.

Steps 1 and 3 are the only ones that touch anything security-relevant, and step 1
is what makes it validated everywhere at once.

**Do not** add a field whose value is interpolated as syntax. If you find yourself
wanting `'type' => 'css'`, re-read the top of this page.

## Testing it

- **Save a hostile value directly** — `UPDATE system_settings SET setting_value =
  '#fff; background:url(//evil)' WHERE setting_key = 'branding_login_bg_from';` —
  then load the login page. It must render the **default** colour. This is the
  render-time validation, and it is the test that matters most.
- **Craft a bad scope** and confirm it falls back to `login` rather than reaching
  another prefix.
- **Compare preview against page.** Set a radial gradient, then load the real page
  and diff the emitted CSS — that is the bug documented above.
- **Lock yourself out on purpose** (white on white) and recover with
  `?nobranding=1`.
- **Check all three scopes independently**, and confirm the landing page still
  honours dark mode when `bg_style` is left at `theme`.

## Related pages

- [Login Screen Designer](Login-Screen-Designer) — the user-facing page
- [Landing Page — Developer Guide](Landing-Page-Developer-Guide) — the same "stored value is a key" doctrine
- [Security](Security)
- [Content Security Policy Hardening](Content-Security-Policy-Hardening)
