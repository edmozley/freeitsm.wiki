# Links in CMDB text properties, and the breadcrumb - PR review (#522, #532)

Two CMDB pull requests from @Dr4inder, merged 5 December 2026, in 6.0.0.

| PR | What it does | Verdict |
|---|---|---|
| [#522](https://github.com/edmozley/freeitsm/pull/522) | Web addresses in a text property are links; a pencil edits the value | Merge |
| [#532](https://github.com/edmozley/freeitsm/pull/532) | The class in a CI's breadcrumb opens the list on that class | Merge |

## #522 - web addresses are links

**What it set out to do.** A text property such as `documentation_url` showed its address as plain text, and a click on it opened the inline editor - so the address could be copied but not followed. Now an `http(s)` address in a text value is a link that opens in a new tab, and a value with a link gets a pencil button of its own to edit it.

| Before | After |
|---|---|
| ![Before: the documentation URL as plain text](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/pr-reviews/522-before-crop.png) | ![After: two links and a pencil](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/pr-reviews/522-after-crop.png) |

**What was good - copy this**

- **Only `http` and `https` become links.** A `javascript:` or `data:` address, and markup, stay escaped text, and every piece - the text before, the address, the text after - goes through `esc()`:

  ```js
  for (const m of s.matchAll(/https?:\/\/[^\s<>"']+/gi)) {
      let url = m[0].replace(/[.,;:!?]+$/, '');
      if (url.endsWith(')') && !url.includes('(')) url = url.slice(0, -1);
      html += esc(s.slice(last, m.index)) +
          '<a class="o2-url" href="' + esc(url) + '" target="_blank" rel="noopener noreferrer">' + esc(url) + '</a>';
      last = m.index + url.length;
  }
  ```

- **The edge cases people actually type:** a full stop ending the sentence stays outside the link, so does a closing bracket the address did not open, while `https://en.wikipedia.org/wiki/Foo_(bar)` keeps its own.
- **No new handler.** `wireProps()` already opened the editor for any click not on a link, as object-reference values do; the pencil only needed to exist. It is a real `<button>` with an `aria-label` ("Edit Documentation URL"), so the value can now be edited from the keyboard too.
- **Theme tokens** for the colours and the font size, and long addresses wrap.
- **No schema change.** Finding addresses in text works on the properties people already have; a separate URL property type is listed as not done, with the reason.
- **The test runs the shipped functions in Chrome** (`tests/cmdb-text-links.php`, 12 checks) with a control.

## #532 - the breadcrumb's class link

**What was wrong.** On a CI's page the breadcrumb reads *Browse › Network devices › SW01*. **Network devices** linked to `./#class-20`, but the list reads its class from `?class=` - the same URL state that keeps its search, filters and columns - and nothing read `#class-`. So it opened the list on no class at all. Now:

```js
// The list reads its class from ?class= (browse.js readUrlState); a #class- link opened it on no class.
'<a href="./?class=' + encodeURIComponent(obj.class_id) + '">' + esc(obj.class_name) + '</a>' +
```

**What was good - copy this.** The test checks the link against **what the list actually reads**: it runs the shipped `breadcrumbHtml()` *and* the list's own `readUrlState()` and asserts they agree, so it fails if either side changes. With the old link the list reads `classId: null`. And the PR warned that #522 bumps the same cache-buster, so whichever landed second takes the next number.

## What was added on top

Both PRs bumped `object.js?v=20` to 21; merged together that would have served a stale script to anyone who had loaded either version, so it is now `?v=22`. Nothing else needed changing.

## Files

| File | PR | Change |
|---|---|---|
| 🔴 `cmdb/object.js` | both | `linkifiedText()`, the text branch of `propValueHtml()`; the breadcrumb link |
| 🟡 `cmdb/object.php` | both | `.o2-url`, `.o2-edit`; `object.js?v=22` |
| 🟡 `lang/en/cmdb.php` | #522 | `cmdb.details.edit_value` |
| 🟢 `tests/cmdb-text-links.php`, `tests/cmdb-breadcrumb-class.php` | both | New |

## What this means for you

Nothing to set up: a CI's documentation link can be clicked, and the breadcrumb takes you back to the class's list. See [CMDB](CMDB).

## Related

- [Pull requests](Pull-Requests) · [Bugs resolved](Bugs-Resolved)
