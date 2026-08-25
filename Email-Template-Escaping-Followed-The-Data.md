# An email template stopped escaping itself because of what was merged into it

Every automated email FreeITSM sends is a template with `[merge_codes]` in it. Whether that template is treated as HTML — and therefore whether its contents are escaped — was decided by looking at the finished email. Since merge codes are substituted first, **a piece of data could make that decision**.

Found while adding the *Note shared with requester* trigger for [issue #103](Issue-103-Share-With-Requester-Reached-Nobody). It affected all four triggers that already existed.

Fixed in `66885702`, released as update **#1203**.

---

## 1. What could happen

An administrator writes a plain-text template:

```
Hi [requester_first_name],

[note_text]

Thanks.
```

No HTML. Plain words. FreeITSM's job is to escape it and turn the line breaks into `<br>` before sending.

Now an analyst writes a note reading:

> use the `<table>` in room 2

The email that goes out is **not escaped at all**. Not the note, and not the rest of the template either.

---

## 2. The mechanism

Two steps, in this order:

```php
// includes/template_email.php — sendTemplateEmail()
$body = resolveMergeCodes($template['body_template'], $mergeData);   // 1. substitute
…
$fullBody = buildTemplateEmailBody($body, $ticketNumber);            // 2. assemble
```

And step two asked the question by looking at what it was handed:

```php
// before
if (strip_tags($bodyContent) === $bodyContent) {
    $bodyContent = nl2br(htmlspecialchars($bodyContent, ENT_QUOTES, 'UTF-8'));
}
```

*"If this body contains no tags, it is plain text, so escape it."*

Perfectly reasonable — except that by the time it runs, the merge codes are already in. So:

```
template : "Hi,\n[note_text]"                  ← genuinely plain text
data     : "use the <table> in room 2"
merged   : "Hi,\nuse the <table> in room 2"    ← now contains a tag
verdict  : "this is HTML"
result   : nothing is escaped
```

**A value decided the rule that was supposed to govern it.**

### Why it had not been noticed

The existing merge codes make it very unlikely. `[ticket_reference]`, `[requester_name]`, `[created_date]`, `[ticket_url]` — short, structured, drawn from database columns that do not normally contain angle brackets.

`[note_text]` is different in kind: free-form, multi-line prose typed by an analyst who has no idea it is about to be merged into an email template. It is the first merge code likely to contain a `<` at all, which is how the flaw surfaced the moment one was added.

---

## 3. The fix

**Whether a template is HTML is a property of what the administrator wrote, not of today's data.** So the question is asked of the template, before anything is merged:

```php
$bodyIsHtml = strip_tags($template['body_template']) !== $template['body_template'];
```

and the answer is carried forward rather than re-derived:

```php
$fullBody = buildTemplateEmailBody($body, $ticketNumber, $bodyIsHtml);
```

`buildTemplateEmailBody()` keeps the old sniff behind a `null` default, because one caller — the workflow engine — has no template to inspect.

### Escaping the values

Caller-supplied merge data is free-form text, so it is escaped when it is about to land inside HTML:

```php
if ($bodyIsHtml) {
    foreach ($extraMergeData as $k => $v) {
        $mergeData[$k] = nl2br(htmlspecialchars((string)$v, ENT_QUOTES, 'UTF-8'));
    }
}
```

**Only when the template is HTML.** For a plain-text template the whole body is escaped afterwards, and escaping first as well would show the customer literal `&lt;br&gt;` and `&amp;lt;` — a double-escaping bug in place of the original one.

Values built from the ticket are left as they are. They render correctly today, and widening the change to them was not this fix's job.

---

## 4. 📁 The files involved

| File | |
|---|---|
| `includes/template_email.php` | the verdict moved to the template; `buildTemplateEmailBody()` takes it as an argument |

---

## 5. How it was verified

The failing case is demonstrated directly rather than described — the same merged body, judged both ways:

```
sniffing the merged body escapes it : NO - unescaped
telling it the template was plain   : yes - PASS
```

And a value chosen to fight back — `Use the <table> in room 2\nLine two & "quoted"`, carrying a tag, an ampersand, a quote and a newline — checked in both directions:

| | |
|---|---|
| HTML template — the tag is neutralised | PASS |
| HTML template — the newline survives as `<br>` | PASS |
| HTML template — no live `<table>` reaches the mail | PASS |
| plain template — escaped exactly **once**, not twice | PASS |

That last row is the one worth keeping. It is the check that catches an over-eager fix.

---

## 6. What this means for you

Nothing to do. Templates behave the way they always appeared to.

If you write plain-text templates, they now stay plain text regardless of what turns up in a ticket. If you write HTML templates, a merge value can no longer break your layout — or arrive as markup you did not write.

---

## Related pages

- [Email template sender rules](Email-Template-Sender-Rules)
- [Ticket notes — developer guide](Ticket-Notes-Developer-Guide) — §5 covers this rule for anyone adding a trigger
- ["Share with Requester" did less than it said](Issue-103-Share-With-Requester-Reached-Nobody)
- [Bugs resolved](Bugs-Resolved)
