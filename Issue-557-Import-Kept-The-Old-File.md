# 🐞 #557 Fixing an import file did not take: the old file seemed to be used

Reported by @bigtrodat on [#557](https://github.com/edmozley/freeitsm/issues/557) (System → Cost centres). Fixed after 6.6.2.

## What you saw

On **System → Cost centres → Import**:

1. You choose a file and press **Preview**. A row has a problem, a wrong email address for example, and the preview says *"1 problem - fix it in the file and preview again"*.
2. You fix the file in Excel and save it.
3. You go back and press **Preview** again, and it fails again. It looks as if FreeITSM is still reading the file you uploaded first.

## What was wrong

FreeITSM never kept the first file. Each Preview uploads the file again and the server reads only what it has just received. The problem was in the browser.

A file chosen in an `<input type="file">` is a **reference to the file on your disk**, not a copy. The screen sent `input.files[0]` every time:

```js
async function runImport(apply) {
    const f = $('ccFile').files[0];
    ...
    fd.append('file', f);
```

When the file is saved again after you chose it, Chrome **refuses to send it** (`net::ERR_UPLOAD_FILE_CHANGED`): the browser has to know the file it sends is the one you picked. The request failed before it reached FreeITSM, and all the screen could say was *"The import failed. Nothing has been changed."* Nothing told you that the file only needed choosing again.

![Before: the import failed, with no reason](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/issue-557-before.png)

There was a second, quieter fault in the same code: Preview and **Import** each read the disk. A file changed between the two steps was imported without being previewed, or failed in the same unexplained way.

## It was two screens, not one

**System → Accounts** (the chart of accounts) is a twin of the cost centre screen ([Chart of accounts developer guide](Chart-of-Accounts-Developer-Guide)) and had exactly the same code. Both are fixed. The other imports were checked too:
- **Assets → Import** uploads once and keeps the file on the server until it is imported, so this cannot happen there.
- **Domains → Import** reads the file once, in the browser.

## The fix

A small shared helper, `assets/js/file-snapshot.js`, reads the chosen file into memory **once**, at Preview:

```js
window.fileSnapshot = async function (file) {
    try {
        const bytes = await file.arrayBuffer();
        return new File([bytes], file.name, { type: file.type, lastModified: file.lastModified });
    } catch (e) {
        // NotReadableError: the file changed (or moved) on disk after it was chosen.
        const err = new Error('The file changed after it was chosen.');
        err.code = 'changed';
        throw err;
    }
};
```

Both import screens now keep that copy and send **it** to Import, so the rows imported are exactly the rows previewed. When the file has changed since it was chosen, they clear the choice and say so, by name:

```js
let previewed = null;
$('ccFile').addEventListener('change', () => { previewed = null; });

async function runImport(apply) {
    let f = apply ? previewed : null;
    if (!f) {
        const chosen = $('ccFile').files[0];
        if (!chosen) { toast(T('import_choose'), 'warning'); return null; }
        try {
            f = await fileSnapshot(chosen);
        } catch (e) {
            // Saved again since it was chosen (fixed after a preview, say):
            // the browser will not read it - ask for it again, by name.
            $('ccFile').value = ''; previewed = null; importStep(1);
            toast(T('import_changed', { file: chosen.name }), 'warning');
            return null;
        }
        previewed = f;
    }
```

![After: the file is named and you are asked to choose it again](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/issue-557-after.png)

A browser cannot read a changed file without being asked again (a web page can never reach your disk by itself), so *"choose it again"* is the most the screen can do. What changed is that it now **says** so.

## Files

| | File | Change |
|---|---|---|
| 🟢 | `assets/js/file-snapshot.js` | New: `fileSnapshot()` |
| 🟡 | `system/cost-centres/index.php` | Preview snapshots, Import sends the snapshot, a changed file is asked for again |
| 🟡 | `system/accounts/index.php` | The same |
| 🟡 | `lang/*/system.php` | `cost_centres.import_changed`, `accounts.import_changed` (English + 22 languages) |
| 🟢 | `tests/import-file-snapshot.php` | New guard, in CI |

## How it was proved

- **Reproduced in a real browser** (headless Chrome on a test install): choose a CSV with a wrong owner email → Preview lists the problem → overwrite the file with a fixed copy → Back → Preview. The old code: *"The import failed."* The fixed code: *"cc.csv has changed since you chose it. Choose it again, then press Preview."* Choosing it again previews the fixed rows.
- **`tests/import-file-snapshot.php`** (files only, 6 checks, in CI): both pages load the helper, snapshot at Preview, send the snapshot to Import, never send `files[0]` straight to the server, forget the snapshot when another file is chosen, and have the message. **Control:** the same checks run against the 6.6.2 copy of the page from git and must fail.

## What this means for you

After fixing an import file, **choose it again** before pressing Preview; the screen now tells you when you have forgotten to. What you import is always what you previewed.

## Still happening? (15 - 17 December 2026)

After 6.7.0 the reporter said the same error still came back - in another browser, in incognito, as another user, with the source file deleted. That rules out the browser's stale file reference this page fixed. Nothing on the server keeps a file between uploads (the upload is read in memory and its temporary file deleted), so the next step is evidence rather than a guess: **[Import logs](Import-Logs)** record, for every upload, the file's fingerprint and what was read from every row. The same fingerprint twice means the same bytes arrived; a different one means the new file was read, and the refused rows say why - which may be a different row, or an owner who is deactivated or in another company.

## Related

- [Cost centres](Cost-Centres#importing-and-exporting) · [Cost centres developer guide](Cost-Centres-Developer-Guide#the-screens-preview-and-import-send-the-same-bytes-557)
- [Code traps](Code-Traps)
