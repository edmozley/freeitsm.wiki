# Security: Watchtower ran code hidden in a title

**Fixed in 6.5.0 · Found while adding the policy line to Watchtower · Present in every version up to 6.4.1 · Module: Watchtower**

---

## Timeline

| Date | What happened |
|---|---|
| 11 December 2026 | **Found** while adding "overdue accepting a policy" to Watchtower's Knowledge card ([Policies, stage 2](Policies-Developer-Guide)). The line next to it wrote article titles into the page unescaped. |
| 11 December 2026 | **Proved** on a test install with a harmless marker in an article title, **fixed**, and proved again (the marker was shown as text). |
| 11 December 2026 | **Released in 6.5.0**, the same day, and this write-up published. |

## The short version

Watchtower's **Knowledge** card lists recently published articles, and its **Calendar** card lists today's events. Both wrote the title straight into the page as HTML. A title containing HTML or script therefore ran in the browser of whoever opened Watchtower - often an administrator, with everything an administrator can do.

**Who could do it:** anyone who can publish a Knowledge article or add a calendar event. Some calendar entries are also made by FreeITSM from other records - an asset's warranty or lease date becomes an entry carrying the device name, which an inventory tool reports - so a title could arrive from outside FreeITSM too.

**What to do:** upgrade to 6.5.0. Nothing else. No data was changed by the bug itself.

## What was wrong

Watchtower draws its cards in the browser from JSON. Most values went through the page's `escapeHtml()`, but two did not:

```js
// Calendar card (6.4.1)
html += `<div class="wt-event"><span class="wt-event-time">${time}</span><span class="wt-event-title">${ev.title}</span></div>`;

// Knowledge card (6.4.1)
html += `<div class="wt-article">${art.title}</div>`;
```

Neither the API nor Knowledge strips markup from a title - titles are plain text and are meant to be escaped where they are shown. Every other screen that shows them does.

## The fix

Both go through the page's own `escapeHtml()`, which escapes `& < > " '`:

```js
html += `<div class="wt-event"><span class="wt-event-time">${time}</span><span class="wt-event-title">${escapeHtml(ev.title)}</span></div>`;
html += `<div class="wt-article">${escapeHtml(art.title)}</div>`;
```

**The sweep.** Every other `${...}` in `watchtower/index.php` was checked: the rest are translated text, numbers, colours through `safeColour()`, or already escaped (service names, status levels, project names, job details). The browser extension's Watchtower popup was checked too: it escapes its text or shows counts only.

## How it was tested

- **On a test install, before the fix:** an article titled with an image tag whose error handler set a marker. Opening Watchtower set the marker - the code ran.
- **After the fix:** the same article showed its title as text, and the marker stayed unset.
- **A guard test**, [`tests/watchtower-title-escaping.php`](Developer-Tests-Security#testswatchtower-title-escapingphp), fails if `watchtower/index.php` ever interpolates a record property raw (`${row.name}`) again. Its control scans the 6.4.1 file and must find the two old lines. It runs on every push (the *Web exposure* workflow).

## Files

| | File | Change |
|---|---|---|
| 🔴 | `watchtower/index.php` | `escapeHtml()` around the article and event titles |
| 🟢 | `tests/watchtower-title-escaping.php` | New guard test, with a control |
| 🟢 | `.github/workflows/web-exposure.yml` | Runs it on every push |

## Related

- [Watchtower](Watchtower) - what each card shows
- [Code Traps](Code-Traps) - "text from a record is escaped where it is drawn"
- [Bugs resolved](Bugs-Resolved)
