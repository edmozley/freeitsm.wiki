# Attachments on forms - design ([discussion #600](https://github.com/edmozley/freeitsm/discussions/600))

**Status: PROPOSAL** - waiting for the requester's answers to the questions at the end. Building starts once the design is agreed.

---

## The request

[Discussion #600](https://github.com/edmozley/freeitsm/discussions/600) (@guardioo), 21 Dec 2026:

> Is there possible way to add attachment to form?

## What exists today

- A form has no question that lets the person filling it in **upload a file**. The **Image** block is a picture the form's designer places on the form, not something the requester sends, and table columns deliberately leave file uploads out ([Forms - Table questions](Forms#table-questions)).
- A submission is already linked to the ticket or task it creates ([#426](https://github.com/edmozley/freeitsm/issues/426), 6.0.0) - that is the *form* travelling with the request, not a *file*.
- Tickets and tasks already hold files: a ticket keeps them on its messages, a task on its documents ([Attached documents](Attached-Documents)). The gap is only at the moment the form is filled in.

## The proposed shape

**A new question type: File.** The form designer adds it like any other question. The person filling the form in - an analyst, or a requester on the portal - drags a file onto it, clicks to choose one, pastes a screenshot, or on a phone takes a photo.

### What the designer chooses, per question

Each of these is a setting on the question, with today's safest answer as the default - not a question for anyone to decide once for everybody:

| Setting | Choices | Default |
|---|---|---|
| Required | yes / no | no |
| How many files | 1 to 10 | 1 |
| Which types | **any type this install accepts**, or a narrower set (documents, PDF only, images, spreadsheets) | any type this install accepts |
| Largest file | up to the install's own limit | the install's limit |
| Copy to the ticket or task the form creates | yes / no | yes |

A question can **narrow** what System -> Security accepts, never widen it: a type the install refuses is refused here too.

### After Submit

- **The submission** shows each file with its name and size, to download. The submission PDF lists the file names.
- **Approvers** see the files on the request before they decide - often the reason for the file (a quote, a signed form).
- **The ticket** a form raises gets the files on its first message, as an emailed attachment would be. **A task** made by *Create a task* gets them as its documents. (Unless the question's *Copy* is switched off.)
- **Editing the answers later** can add or remove files, recorded in the submission's history like any other answer change.

### Drafts

**Save draft** keeps the files with the draft, so a half-filled request with its quote attached can be finished later. Files on a draft that is never sent are removed when the draft is.

### Safety

- Every file goes through the same checks as an attachment arriving by email or the portal today: an allow-list, a check that the content matches the name, stored under a name FreeITSM chooses so it can never run, and blocked types refused or quarantined as System -> Security says.
- **Who can see a file**: whoever can see the submission - the requester on the portal, analysts with Forms, its approvers - and, once copied, whoever can see the ticket or task. A file has no permissions of its own ([the documents rule](Attached-Documents)).
- An anonymous form (if the form allows it) gets the same limits, so the portal is not a way to upload large or unexpected files.

### What changes for existing installs

Nothing until somebody adds a File question to a form. No existing form, submission or setting changes.

## The build, in stages

1. **The question and its journey**: the File type in the designer with its settings; filling it in on the analyst side and the portal (drag, choose, paste, photo); drafts; the submission view, PDF and approvals; copying onto the ticket or task; editing answers; tests and the full write-up.
2. **Everywhere else a submission goes**: the REST API and the AI tools (a submission lists its files; submitting through the API can include them), and workflow placeholders that name the files.

## Not in this

- File uploads inside **table** questions (as before - unusable in a narrow column).
- Signatures, drawing on images, or editing a file in the browser.
- Virus scanning beyond FreeITSM's existing file checks - an install that scans its storage keeps doing so.

## Questions

1. **Is this what you meant** - a question on the form where the person filling it in **uploads a file**? Or did you mean something else, such as attaching the completed form to a ticket (which [#426](https://github.com/edmozley/freeitsm/issues/426) already does)?
2. **What will people attach** on your forms - quotes and PDFs, screenshots, spreadsheets, photos from a phone? And roughly how large? This only checks the defaults above fit; each question can change them.
3. **Where should the file end up?** The proposal copies it onto the ticket or task the form creates (a setting on each question, on by default). Is there anywhere else you would expect it - for example only on the submission, never on the ticket?

## Decisions

| Date | Decision | Options | Chosen | Why | Who |
|---|---|---|---|---|---|
| 22 Dec 2026 | Types, size, count and copying | fixed / **settings on each question** | settings, safest defaults | forms differ: a quote form wants PDFs, a fault form wants screenshots | me (house rule: configurable where opinions differ) |
| 22 Dec 2026 | Can a question allow types the install refuses? | yes / **no - narrow only** | narrow only | System -> Security is the install's limit; a form must not be a way round it | me |
| 22 Dec 2026 | Who can see a file | its own permissions / **whoever can see the submission (and then the ticket or task)** | inherited | the rule documents already follow everywhere else | me |
