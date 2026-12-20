# 🐞 #587 - New folder in Files showed an error (but made the folder)

Reported by @BeardedWookie on 18 December 2026 ([#587](https://github.com/edmozley/freeitsm/issues/587)). Fixed after 7.1.0.

## What you saw

In **Files**, clicking **New folder** created the folder - and showed an error in the corner:

![The error after New folder](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/issue-587-error.png)

> Failed to set the 'innerHTML' property on 'Element': The node to be removed is no longer a child of this node. Perhaps it was moved in a 'blur' event handler?

## What was wrong

New folder does three things, in this order (`assets/js/files-desktop.js`):

```js
return self.reload().then(function () {
    changed([]);                         // tell every Explorer to refresh
    var e = self.findEntry('f:' + r.id);
    if (e) self.rename(e);               // open the name box, with focus
});
```

`changed([])` starts a refresh of **this** Explorer too - an `api('list.php')` call that comes back a moment later and redraws the list with `innerHTML`. By then the name box is open and has focus. Removing a focused element fires its **blur**, and the box's blur handler finished the rename - which redrew the **same list** from inside the removal the browser was still doing. The browser refuses that, with exactly the message above. The folder already existed, so only the error showed.

On the test install, a watch on the list showed it: the name box was added at 145 ms and **removed 47 ms later** by that refresh. (Headless Chrome holds no real focus, so it fires no blur and shows no error - but the box vanishing is the same fault.)

## The fix

Never redraw under an open name box, and never finish inside a blur:

```js
Explorer.prototype.render = function () {
    if (this.renaming) { this.refreshAfterRename = true; return; }
```

```js
input.addEventListener('blur', function () { setTimeout(function () { finish(true); }, 0); });
```

- `rename()` sets `renaming` while the box is open; `finish()` clears it and, if a refresh was held meanwhile, reloads instead of only redrawing - so nothing that changed is lost.
- `onChanged()` holds a refresh the same way.
- The guard is in `render()` itself, not only in `onChanged()`: New folder starts its refresh *before* it opens the box, so the check has to happen when the drawing would.

It was one place: the only blur-finished box in Files.

## Files

| | File | Change |
|---|---|---|
| 🔴 | `assets/js/files-desktop.js` | `render()` and `onChanged()` hold while renaming; `rename()` marks it; the blur finishes on the next tick |
| 🟢 | `files/index.php` | cache-buster |
| 🟢 | `tests/files-rename-redraw.php` | new, in CI |

## How it was proved

- **Before:** the name box added at 145 ms, removed at 192 ms by the refresh.
- **After:** the box stays open; typing a name and Enter renames the folder (*ZZ587 Renamed*); no error, no failed toast.
- `tests/files-rename-redraw.php` (5, in CI) checks the three rules. **Control:** the file before the fix fails all five.
- Every Files test still passes (15 files).

## What this means for you

New folder opens the name box and leaves it open until you press Enter, Escape or click away - no error.

## Related

- [Files](Files) · [Code traps](Code-Traps) · [Bugs resolved](Bugs-Resolved)
