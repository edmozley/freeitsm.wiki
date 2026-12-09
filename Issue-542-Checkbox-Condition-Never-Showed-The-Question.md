# Issue #542 - A question shown only when a tick box is ticked never appeared

*Reported by @azmix2000 on 9 December 2026 ([#542](https://github.com/edmozley/freeitsm/issues/542)) · Fixed in 6.4.0 · Forms*

## What you saw

A form had a **Checkboxes** question with an option such as **QS**, and below it a question set to show only when the checkboxes question **is** "QS". Ticking QS did nothing - the second question stayed hidden, in the analyst filler and in the portal alike. The same condition on a **radio button** question worked.

![Before: QS is ticked and the question below does not appear](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/issue-542-before.png)

## What was wrong

**The option's text had a space after it.** The form builder keeps an option's text exactly as typed - only an empty option is dropped (`filter(o => o && o.trim())`) - so an option typed or pasted as `QS ` is stored as `QS ` and the tick box's value is `QS `.

The condition check (`formLogicNormaliseValue()` in PHP, `normaliseValue()` in JavaScript) turns any answer into a single text plus a list, and compares the rule's value - **trimmed** - with both. A **single** answer was trimmed too, so a radio button's `QS ` became `QS` and matched. A **list** - the ticked boxes, stored as `["QS "]` - was not trimmed, item by item, so `QS ` never equalled `QS`:

```php
// before
if (is_array($decoded)) {
    $list   = array_map('strval', $decoded);
```

That is why the reporter saw the difference between radio buttons and tick boxes: it was never the type of question, it was the space.

## It was five places, not one

The same check decides more than whether a question shows:

| Where | What went wrong |
|---|---|
| The analyst filler (`forms/fill.php`) | The question never appeared |
| The portal (`self-service/catalogue.php`) | The question never appeared |
| **The server, on submit** (`formLogicVisibility()`) | It works visibility out again and keeps only visible answers - so if the question was shown some other way, **its answer was thrown away** as belonging to a hidden question |
| Approval steps on a catalogue form (`includes/catalogue_approval_steps.php`) | A step that applies "when QS is ticked" never applied |
| Starters and leavers (`includes/starters/service.php`) | A condition on a ticked option never held |

All five go through one function in each language, so one fix in each copy covers them all.

## The fix

Every list item is trimmed, exactly as a single answer always was - in both copies, which must agree:

```php
function formLogicNormaliseValue($raw): array
{
    $scalar = is_array($raw) ? '' : trim((string)($raw ?? ''));
    $list   = [];

    // TRAP (GH #542): every list item is TRIMMED, as a single answer always was. The builder
    // keeps an option's text exactly as typed ("QS " with its space) while a rule's value is
    // trimmed, so an untrimmed tick never matched "is QS": the conditional question stayed
    // hidden, and on submit its answer was thrown away as belonging to a hidden question.
    // Approval-step and Starters conditions read this too. Mirrors normaliseValue() in form-logic.js.
    $clean = fn($v) => trim(is_scalar($v) ? (string)$v : '');
    if (is_array($raw)) {
        $list   = array_map($clean, $raw);
        $scalar = implode(', ', $list);
    } elseif ($scalar !== '' && ($scalar[0] === '[')) {
        // checkboxes answers are stored as a JSON array string.
        $decoded = json_decode($scalar, true);
        if (is_array($decoded)) {
            $list   = array_map($clean, $decoded);
            $scalar = implode(', ', $list);
        }
    } elseif ($scalar !== '' && $scalar[0] === '{') {
        // A lookup answer is {"id":11,"label":"LT-001"}. A rule compares against
        // the LABEL — "is LT-001" is what a form builder means; nobody writes a
        // condition against a database id. Mirrors lookupLabel() in form-logic.js.
        $decoded = json_decode($scalar, true);
        if (is_array($decoded) && isset($decoded['label'])) {
            $scalar = trim((string)$decoded['label']);
        }
    }
    if (!$list && $scalar !== '') {
        $list = [$scalar];
    }
    return ['scalar' => $scalar, 'list' => $list];
}
```

```js
    function normaliseValue(raw) {
        var scalar = '', list = [];
        var clean = function (v) { return String(v).trim(); };
        if (Array.isArray(raw)) {
            list = raw.map(clean);
            scalar = list.join(', ');
        } else {
            scalar = (raw === null || raw === undefined) ? '' : String(raw).trim();
            if (scalar.charAt(0) === '[') {
                try {
                    var decoded = JSON.parse(scalar);
                    if (Array.isArray(decoded)) {
                        list = decoded.map(clean);
                        scalar = list.join(', ');
                    }
                } catch (e) { /* not JSON — treat as plain text */ }
            } else if (scalar.charAt(0) === '{') {
                // A lookup answer. Compare against the LABEL, not the id —
                // mirrors formLogicNormaliseValue() in includes/form_logic.php,
                // which is the copy that actually decides.
                var lbl = lookupLabel(scalar);
                if (lbl !== '') scalar = lbl;
            }
        }
        if (!list.length && scalar !== '') list = [scalar];
        return { scalar: scalar, list: list };
    }
```

The stored options are **not** changed: an option's text is what past submissions and calculated amounts are keyed by, and trimming it would quietly separate old answers from their option. Trimming at the comparison fixes every existing form with nothing to re-save.

| File | Change |
|---|---|
| 🔴 `includes/form_logic.php` | `formLogicNormaliseValue()` trims each list item - the copy that decides on submit |
| 🔴 `assets/js/form-logic.js` | `normaliseValue()` the same (v12 on all five pages that load it) |
| 🟢 `tests/forms-logic/run.php` | Six #542 cases in the table both copies run |

## How it was proved

- **Reproduced first** on the test install: a Checkboxes question with options `QS ` and `Other`, a radio question, and a text area shown when the checkboxes question is "QS". Ticking QS in the real filler left the text area hidden. (With the option typed as `QS` without the space, it worked - which is how the space was found.)
- **The control:** the six new cases in `tests/forms-logic/run.php` - which runs one table of cases through the PHP copy and the browser copy and compares them - **failed on the old code** (3 of the 6: "a ticked `QS ` is `QS`", the same with the rule saved as `QS `, and "not equals QS is false"), and pass on the new one: 97 of 97. The radio case is the control that always passed.
- **The screen:** ticking QS now shows the question:

![After: QS is ticked and the question appears](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/issue-542-after.png)

- The approval-step, catalogue, Starters, calculated-answer, drafts, layout and audience tests all still pass.

**Not proven:** the reporter's own forms were not seen, so a space after the option is the cause found, not confirmed on their install. If the fix does not help them, the next thing to look at is the option text itself.

## What this means for you

After updating to 6.4.0 (and a refresh, so the browser loads the new script), conditions on tick-box options work whether or not the option has a stray space - no form needs to be edited or saved again.

## Related

- [Forms](Forms) · [Form sections and conditional logic - Developer Guide](Form-Sections-and-Conditional-Logic-Developer-Guide#5b-list-answers-are-trimmed-too-542)
- [Bugs resolved](Bugs-Resolved)
