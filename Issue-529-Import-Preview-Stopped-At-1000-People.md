# 👥 #529 The import preview stopped at 1,000 people

*[GitHub #529](https://github.com/edmozley/freeitsm/issues/529), reported by @bigtrodat · System → Authentication (Entra and LDAP / Active Directory) · present since the preview was added, fixed after 5.19.0*

## What you saw

A preview of a people import from a directory with **more than 1,000 people** opened **What this import would do** with the right numbers on the chips — *Needs a decision 1 · Will be added 2,966 · Will be updated 2 · Will be skipped 365* — but clicking **Will be updated** or **Will be skipped** showed an empty table, with *"Showing the first 1,000 people."* underneath.

Those are exactly the rows you preview *for*: who would change, and who would be left out and why. The import itself was never affected — only what the window could show.

## What was wrong

The 1,000 was **not a technical ceiling**. It was a `LIMIT 1000` on the query that loads one run's rows, chosen to keep the window quick, in `api/system/get_directory_sync_log.php`:

```sql
SELECT id, action, user_id, directory_username, display_name, detail, created_datetime
  FROM directory_sync_entries
 WHERE run_id = ?
 ORDER BY FIELD(action,'error','conflict','deactivate','adopt','create','update','group_join','group_leave','skip','unchanged'), id
 LIMIT 1000
```

Two things together made it bite:

1. **The rows are sorted by what happens to the person** — problems first, then adds, then updates, then skips. On a first import nearly everybody is an add, so the 1 decision and the first 999 adds filled all 1,000 places. Every update and skip sat after row 1,000 and never reached the browser.
2. **The chips filtered in the browser.** Clicking one only hid or showed rows that had *already loaded*. The counts on the chips came from a separate `GROUP BY` query over the whole run, so they were right — which made the empty table look like a bug in the filter rather than a missing page of data.

The footer said "Showing the first 1,000 people", which was true, but it could not tell you that the people you were looking for were not among them.

## The fix

**The server does the filtering, the search and the paging.** The window asks for exactly what is switched on:

```
get_directory_sync_log.php?run_id=44&actions=conflict,update,skip&q=&offset=0&limit=500
```

and gets back that page of rows plus `total`, how many rows match. So:

- Switching **Will be added** off asks the server again — and on the run in the screenshot that is all 368 remaining rows: the decision, both updates and every skip.
- **Search by name** searches the whole run, not the rows on screen.
- The footer says **Showing 500 of 3,334** with a **More** button that fetches the next 500 and adds them below. There is no ceiling any more; 500 at a time keeps a 20,000-person run quick to open.

A slow reply for an old filter cannot overwrite a newer one — each request is numbered and a reply for anything but the latest is dropped. Switching every chip off asks nothing and says *Nothing matches*.

### It was two copies, not one

The window existed twice: once on the Entra page (`system/sso/entra.php`) and once on the LDAP / Active Directory page (`system/sso/provider.php`), each with its own copy of the loading, chips and filter code. Both had the fault. Both now load **one shared script**, `assets/js/directory-run-detail.js`, so the next fix lands on both.

The old `action=…` parameter still works, so nothing else that calls the API changed.

### Other lists checked

Every other "showing the first N" in FreeITSM was looked at for the same mistake — loading a capped list and filtering it in the browser. The Learning question bank (first 500) filters on the server already, the orphaned-tickets list asks you to reassign and reload, and the file viewer's spreadsheet preview is a preview by design. This window was the only one.

## 📁 Files

| File | Change |
|---|---|
| 🔴 `api/system/get_directory_sync_log.php` | `actions` (several), `q`, `offset`, `limit` and `total`; filtering moved here |
| 🟡 `assets/js/directory-run-detail.js` | New — the window, shared by both pages, asking the server on every chip, search and More |
| 🟡 `system/sso/entra.php`, `system/sso/provider.php` | Their own copies of the window's code removed; load the shared script |
| 🟢 `lang/*/system.php` | *"Showing the first 1,000 people"* replaced by *"Showing {n} of {total}"* and *More*, in every language that had it |

The shared script and the API both carry a `TRAP:` comment — see [Code traps](Code-Traps).

## How it was proved

On a test install, a preview run made to match the screenshot: 1 decision, 2,966 adds, 2 updates, 365 skips (3,334 rows). In a real browser:

| Step | Before | After |
|---|---|---|
| Open the window | first 1,000 rows | first 500, *Showing 500 of 3,334*, More |
| Switch **Will be added** off | empty table | 368 rows — the decision, both updates, all 365 skips |
| More | — | 1,000 rows, *Showing 1,000 of 3,334* |
| Search *updated* | searched loaded rows only | both updated people, from the whole run |
| The LDAP page | same fault | same window, same results |

## What this means for you

Upgrade, hard-refresh (Ctrl-F5), and open a preview again — or any past run from the history on the Importing people tab; the rows were always recorded, so older runs show in full too. Nothing needs Database Verification.

## Follow-up after 6.0.0: Import now said "Unexpected token '<'" *(fixed for 6.0.1)*

With the preview fixed, @bigtrodat pressed **Import now** on the same source of about 3,300 people and got a red box: *Unexpected token '<', "<!DOCTYPE "... is not valid JSON*.

**Why.** Preview and Import now call the same endpoint, `api/system/run_directory_sync.php`, and wait for it in one request. Preview only reads. Import now also creates thousands of people, then imports the groups, compares the access services that follow them (6.0.0) and hands Intune devices to their users - minutes of work on a large directory. Whatever waits in front of PHP (a reverse proxy, php-fpm, the web server) gave up first and answered with its own HTML error page, which the page tried to read as JSON. The endpoint itself catches every PHP error and answers in JSON, so an answer starting `<!DOCTYPE` can only come from in front of it. The import itself very likely carried on and finished: check the run in **History**.

**The fix** - the page no longer waits on one long request:

- **The server answers at once and carries on.** For a live import the page sends `background: 1`; `dsyncReplyEarlyIfAsked()` sends `{"success":true,"background":true}` and closes the response (`fastcgi_finish_request()` on php-fpm, `litespeed_finish_request()` on LiteSpeed, `Connection: close` + `Content-Length` on mod_php). `ignore_user_abort(true)` and `set_time_limit(0)` let the import finish whatever the browser or a proxy does. Anything after that is recorded in the run and the background job, never echoed.
- **The page follows the run.** `runDirectorySync()` in `assets/js/directory-run-detail.js` (shared by the Entra and LDAP / CardDAV pages) notes the newest run before it starts, then reads `get_directory_sync_log.php?provider_id=` every 3 seconds until a newer live run is no longer `running`, showing *Importing - still working (m:ss)*. The finished run is shown exactly as before, and its detail opens.
- **A non-JSON answer is reported in words.** `directoryReadJson()` reads the body as text first, and if it is not JSON says which HTTP status came back and the page's title: *The server answered with 504 Gateway Time-out instead of a result - often a time-out in front of FreeITSM ...*.

```php
function dsyncReplyEarlyIfAsked(string $mode, array $data): void
{
    if ($mode !== 'live' || empty($data['background'])) return;
    $body = json_encode(['success' => true, 'background' => true]);
    $GLOBALS['dsyncRepliedEarly'] = true;
    if (function_exists('fastcgi_finish_request')) {        // php-fpm
        echo $body;
        fastcgi_finish_request();
    } elseif (function_exists('litespeed_finish_request')) { // LiteSpeed
        echo $body;
        litespeed_finish_request();
    } else {                                                 // mod_php: close the response ourselves
        while (ob_get_level() > 0) ob_end_clean();
        header('Connection: close');
        header('Content-Length: ' . strlen($body));
        echo $body;
        flush();
    }
    ob_start(fn($b) => '');   // swallow the final echo of the result - it has nowhere to go
}
```

> ⚠️ **TRAP:** never go back to waiting for a live import in one request - on a large directory it outlasts the proxy, and the person sees a parse error while the import runs on unseen.

**Tested** on the test install with a source whose import was made to take 12 seconds: the reply came back in 0.1 s, the page showed *still working (0:03)*, *(0:06)* ... and then the finished run; a 504 page fed to `directoryReadJson()` read as above; Preview unchanged; the directory sync tests (schedule 19, scopes 19, Entra identity 17, Entra mapping 69) pass.

## Related

- [Bugs resolved](Bugs-Resolved)
- [Code traps](Code-Traps)
