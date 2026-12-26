# Forms

**Folder**: `forms/`

> 🛒 **Forms can be offered to customers.** Flip a form into the self-service **[request catalogue](Portal-Request-Catalogue)** and requesters can order it themselves. Off by default for every form.

**Colour**: Teal `#00897b`

Dynamic form builder and submission system. Ten question types (including validated email, numeric and **date / time** pickers) plus **section headings**, **conditional questions** that only appear when they are relevant, AI-assisted form generation **and modification**, real version history with rollback, A4-style fillable rendering, and CSV-exportable submissions.

## Dashboard (`index.php`)

Full-width table of every form (one row per form chain — see *Versioning* below). Sortable columns and instant search.

- **Columns**: Title (description shown muted underneath) · Version pill · Status (Active / Inactive) · Fields count · Submissions count · Last modified (friendly *5 min ago* with tooltip showing the exact timestamp) · Modified by · Actions.
- **Sort**: click any column header to sort; click again to flip direction. Default sort is *Last modified ↓*.
- **Search**: client-side filter as you type, matching against both title and description.
- **Click any row** to open the editor.
- **Per-row actions**: Fill / Submissions / Delete icons. Delete prompts a confirmation that warns it will wipe the whole version chain and all submissions across all versions.

## Editor (`edit/index.php`)

Pretty URL `/forms/edit/?id=X` (or `/forms/edit/` for a new form). Real bookmarkable, refreshable, shareable URLs.

### Layout

- **Top toolbar** — inspection tools: *AI Assist* · *Versions* dropdown · *Save as new version* · *Properties*. Also shows the current v-pill next to the title.
- **Editor body** — title + description card, then a tabbed Fields / Preview pane. Fields drag to reorder.
- **Sticky footer** — completion actions: *Cancel* · *Save*. The scrollbar in the editor body stops at the footer's top edge so Save is always one click away on long forms.
- **Properties drawer** — right-side slide-out (open via the Properties button or by clicking the v-pill). Shows the version pill, author, created date, last modified date, modified by. Closes via X / backdrop click / ESC.

### Field Types

Ten question types plus a section heading, each with its own colour-coded badge in the add-field menu (with a fixed-width badge column so the labels line up):

| Type | Use for |
|------|---------|
| `text` | Single-line free text — names, short answers, reference numbers, phone numbers |
| `textarea` | Multi-line text — descriptions, comments, notes, justifications |
| `email` | Email addresses — `<input type="email">` with browser format validation + server-side `FILTER_VALIDATE_EMAIL` |
| `number` | Numeric input — quantities, ages, counts. Rejects letters in the browser + `is_numeric` server-side |
| `checkbox` | A SINGLE yes/no toggle — consent flags, agreements, single boolean answer |
| `checkboxes` | MULTI-SELECT from a list — "tick everything that applies". 2–12 options |
| `radio` | Single-select from a small visible list — for 2–5 mutually-exclusive options |
| `dropdown` | Single-select from a collapsed list — for 6+ mutually-exclusive options or tight space |
| `datetime` | A real date and/or time picker. One type with a **mode** — see *Date and time fields* |
| `lookup` | Searches FreeITSM's own records — *which laptop, which server, which person*. See *Lookup fields* |
| `section` | **Not a question** — a heading that groups everything below it. See *Sections* |
| `calculated` | **Worked out, not typed** — an order total from option values, a quantity, a basket table or a bundle of catalogue items. See *Calculated totals* (5.10.0) |

### Lookup fields

Every other field is a box someone types into. Ask *"which laptop is broken?"* with a text field and the answer comes back as *"the Dell one"*, and somebody has to work out which.

A **Lookup** field searches FreeITSM itself as the person types, and the answer is the actual record. Choose what it searches when you add the field:

| Searches | What it finds | On the portal? |
|---|---|---|
| **Equipment** | Assets — laptops, desktops, phones, monitors. Matches on name, asset tag **or** service tag, so it works whether someone knows the machine name or is reading a sticker | Optional |
| **Infrastructure** | CMDB objects — servers, services, applications, databases | Optional |
| **People** | Your staff directory. Matches on name, preferred name, email, username, employee ID, job title, department, office, phone and the person's custom fields *(5.5.0, #367)* | **Never** |
| **Companies** *(5.5.0, #367)* | Your companies from [People → Companies](People) - only those the person filling it in can reach, active ones only. Matches on name, code, external reference, tax ID and your company custom fields | **Never** |
| **Locations** | Sites, buildings, floors and rooms from [System → Locations](Locations), shown as a full path such as *UK > London > Floor 2*. Your company's own plus the shared ones (5.3.0, #311) | Optional |
| **Cost centres** *(5.10.0, [#160](Financial-Approvals-Design))* | Your company's **active** cost centres from [System → Cost Centres](Cost-Centres), shown as code and name - *0010 - Logistics* - and found by either. Tick **Start on the requester's own cost centre** and the form opens with the cost centre on the requester's own record already chosen (on the portal); they can change it | Optional |

Like the date field, it is deliberately **one field type with a setting** rather than one type per source, and for the same reason — a field's type cannot be changed once it exists, so three types would force an irreversible guess at add-time.

**Both the name and the link are kept.** Rename a machine six months later and an old submission still reads the way it read at the time, while the answer still points at the right record. Conditional questions compare against the name, so *"show 'Is it still under warranty?' when 'Which machine' is LT-001"* works as you would expect.

#### Only objects of this kind *(5.4.0, [discussion #330](https://github.com/edmozley/freeitsm/discussions/330))*

An **Infrastructure** lookup can be narrowed to one CMDB class: under the source, choose a class in **Only objects of this kind** (*Any kind* is the default). That turns the CMDB into a place to keep a list once and pick from it on every form - keep your job positions as a **Job Position** class, say, and the onboarding, position-change and leaver forms all offer the same up-to-date list.

The narrowing is checked twice, as the company scope is: the search only offers objects of that class, and the submit refuses any other, so a crafted answer cannot slip past it.

> 🔧 **How it is built, and what comes next.** It is stored as the first entry of a list, `config.lookup_filters` (`FormsService::LOOKUP_FILTER_TYPES`), applied by one function (`lookupFilterClause()`) that both `lookupSearch()` and `lookupValueAllowed()` call. More kinds of narrowing slot into that list without changing how this one is stored - for example *only positions whose Department is the one picked above* (a CMDB link property between two classes), or *portal users in group X may use it*. To be ready for the first: give your **Job Position** class a property that links to a **Department** class. Test: `tests/forms-lookup-filters.php`.

#### Customers only ever see their own

A lookup is **not** offered on the self-service portal unless you tick it for that field — off unless you turn it on, so nothing is ever exposed by accident. When you do, a customer only ever sees records belonging to their own company.

The staff directory is never offered to customers, whatever you tick.

#### People on the portal *(after 6.8.0, [#330](https://github.com/edmozley/freeitsm/discussions/330), [#572](https://github.com/edmozley/freeitsm/issues/572))*

The **People** source is your staff directory, so on the portal it follows three rules of its own:

1. **Off unless you turn it on, for chosen groups.** Tick **Chosen people groups can use this on the portal** on the question, then tick the people groups (Tickets -> Users -> Groups) whose members may use it - *Heads of department*, say. Nobody else on the portal sees the question. With no group ticked it stays staff-only.
2. **Own company, names only.** They find colleagues in their own company, by name, and see names only - no email, phone or job title, and the search does not match on those either.
3. **Never somebody who asked not to be.** A person record has **Never appear in portal lookups** (in the person editor). They are left out of every People question on the portal; staff still find them as before. People who have left are never offered.

The same rules are checked again when the form is sent, so a hand-made request cannot name somebody the search would not have offered. The first use is [access asked for somebody else](Access-Services#for-somebody-else-after-680-572).

![Never appear in portal lookups, on the person record](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/572-person-hidden.png)

A lookup a customer cannot use - People not offered to them, or one not ticked for the portal - is **left off the form on the portal altogether** (5.4.0). It used to be drawn as a search box that could only ever answer *No matches*; now the customer never sees it, and a required one never stops them sending the form. Staff filling in the same form still get it.

> ⚠️ Two things are **not** available as lookup sources yet: **contracts** (the contracts table has no company column, so a lookup over it could not be restricted properly) and **software**. Both are wanted; neither is a one-line addition.

#### Using the picked record afterwards (5.9.0)

What was picked goes on to **What happens next** and to workflows in two forms:

- `{{submission.fields.<question>}}` is the **name** - *Ciara Doherty*.
- `{{submission.lookups.<question>.<detail>}}` is the **record** - `.id`, `.label`, and for a person `.email`, `.username`, `.employee_id`, `.job_title`, `.department`, `.office`, `.phone`, `.mobile`; for a company `.ticket_code`, `.external_ref`, `.tax_id`; for an asset `.hostname`, `.asset_tag`, `.service_tag`; for a cost centre `.code` and `.name`.

To raise a ticket **for the person picked** - a *Who is this for?* question - open **What happens next → Raise a ticket** and choose the question under **Requester is the person picked in**. That choice wins over whoever filled the form in. A person question nobody chooses there is just an answer. See [#420](Issue-420-Lookup-Answers-Unusable-After-Submit) for why.

> 🧭 **Who is a raised ticket for?** In this order: the person picked in the question chosen under *Requester is the person picked in*; otherwise the signed-in portal user who sent the form; otherwise *Requester email*. **A member of staff filling a form in is never the requester** - so a *Raise a ticket* step with none of these set shows a yellow *Who is this ticket for?* note in the editor (5.9.0), because the ticket would not be raised. Forms → Help → **Recipes** walks through the common jobs end to end.

### Date and time fields

Add a **Date / time** field and then choose, on the field itself, what it should ask for:

| Mode | Shows | Stored as |
|------|-------|-----------|
| **A date** (default) | a calendar picker | `2026-08-14` |
| **A time** | a clock picker | `09:30` |
| **Date and time** | both together | `2026-08-14T09:30` |

It is deliberately **one field type with a setting**, not three separate types. A field's type cannot be changed once it exists, so three types would force an irreversible guess at the moment you add the question: realising a month later that you needed the time as well would mean deleting the field and starting its column again, leaving every answer already given stranded under a *removed* heading. The mode is just a setting — flip it, and the field keeps its identity and its history.

The badge on the field row shows the mode (*Date*, *Time*, *Date + time*), so a glance down a long form tells you what each one asks for without opening it.

Dates work with [conditional questions](#conditional-questions) using **is before** and **is after** — *"show 'Why the short notice?' when 'First day off' is before 1 September"*.

> ⚠️ **A date on a form is not converted between timezones.** Most dates in FreeITSM are moments in time and are shown in each viewer's own timezone. A form answer is not: *"I need this by the 14th"* means the 14th to whoever typed it and to whoever reads it, so it is stored, exported and displayed exactly as entered. An analyst in another country reading it as the 13th would be a bug, not a feature.

### Field widths — several questions on one line

Every field has a **Width**, chosen from the dropdown next to the **Required** tick on the field's header row in the editor:

| | |
|---|---|
| Full width | the whole row (the default) |
| Three-quarters / Two-thirds | pairs with a quarter / a third |
| Half | two on a line |
| Third | three on a line |
| Quarter | four on a line |

Anything narrower than the full row shares its line with whatever follows, until the line is full. Two halves make a row; a two-thirds and a third make a row; four quarters make a row.

The asymmetric pairs are usually what a real document wants — on a purchase requisition, *Área* deserves more room than *Fecha*, so two-thirds and a third reads better than two halves.

⚠️ **A narrow field's label wraps before its input does.** At quarter width you have roughly 200px, which is fine for a quantity or a postcode but turns a label like "Cantidad solicitada" into three lines and makes the whole row tall. Quarters suit short labels.

**On a phone every field is full width**, whatever you choose. Two controls side by side on a small screen is harder to use than one underneath the other, and this is the same form your customers fill in from the self-service portal.

Widths apply to headings too — a heading spanning half a row beside another is a real layout.

Nothing changes on a form you have already built: a field that has never been given a width is full width, which is where they all started.
### Sections

A **Section heading** is added from the same menu as any question, and everything below it belongs to that section until the next heading — *Your details*, *Equipment needed*, *Manager sign-off*. It turns one long intimidating form into what it really is: a few short ones.

- A heading **collects no answer**. It never appears in submissions, in the CSV export, or in the answers passed to a workflow, and it cannot be marked *Required*.
- It renders as a heading with a rule beneath it on the analyst form, in the self-service portal and in the builder preview.
- Because a section **owns** the questions beneath it, putting a condition on the heading shows or hides **the whole group at once** — rather than setting the same rule on eight questions individually.
- Existing forms have no sections, so they carry on rendering as one continuous form exactly as before.
- The **AI Assist** generator can propose sections too, so asking it for a joiners form gets you something already grouped. It is told to use them only on a form long enough to benefit (roughly 8+ questions).

### Conditional questions

Any question — or a whole section — can be told to appear only when it is relevant. Open a field in the builder and use **Only show this when…**.

A condition reads as a sentence: *only show this when* **"Do you need a laptop?"** *is* **"Yes"**. Answer *No* and the whole laptop block simply isn't there.

| Test | Means |
|------|-------|
| *is* / *is not* | The earlier answer matches (or doesn't) exactly. On a multi-select, *is* means "this option was ticked" |
| *contains* | The earlier answer contains this text (case-insensitive), or — on a multi-select — includes this option |
| *is empty* / *is not empty* | The question was left blank (or, for a tickbox, left unticked) |
| *is more than* / *is less than* | Numeric comparison. Ignored on an answer that isn't a number |
| *is after* / *is before* | Date comparison, offered on a [date field](#date-and-time-fields). Not inclusive — *is after 14 August* is false on the 14th |

The tests you are offered depend on the question being tested: a date field offers *is before* / *is after* rather than *is more than*, a dropdown offers only *is* / *is not* / empty checks, and free text adds *contains*. The engine accepts them all — the menu just doesn't invite combinations that read as nonsense.

A question can carry **several conditions at once**, matching **all** of them or **any** of them — the all/any selector appears once you add a second one. The value control matches the question it is testing: a dropdown of that question's own options for a list, *Ticked / Not ticked* for a tickbox, a free-text box otherwise.

Conditions apply live as the person types or ticks, both on the analyst form and in the self-service portal.

Three behaviours that are deliberate rather than accidental:

- **A hidden question is not a required question.** Otherwise a form refuses to submit because of something the person cannot see — the classic way this feature goes wrong. This is enforced on the server, not only in the browser.
- **An answer typed into a question that later became hidden is not recorded.** What you read back is what the person was actually asked.
- **A condition can only depend on an *earlier* question.** That is what makes a circular rule ("A shows when B is set, B shows when A is set") impossible to build in the first place. If you drag a question above the one it depends on, the now-impossible condition is dropped and you are told.

The **Preview** tab shows conditional questions with a small *Conditional* badge rather than evaluating them. Nothing has been answered in a preview, so every condition would be false and the form would look empty — the point of the preview is to see everything you have built.

### Removing a question

Deleting a question takes it off the form, but **the answers people already gave it are kept**. The question stops being asked, and its column stays in the submissions view marked *removed* — because those answers are still real data somebody typed in.

### AI Assist

Top-toolbar button opens a modal where the analyst describes the form (or, when editing an existing form, the change they want) in plain English. The AI generates a complete form definition; with Anthropic this streams live token-by-token (claude.ai-style SSE), with OpenAI / OpenRouter it arrives as a single result. Provider / model / key are configured per the shared [AI Providers](AI-Providers) panel.

**Context-aware** — detects whether you're building a new form or modifying an existing one and adjusts its behaviour:

- **New form mode**: *"What's the form for?"* — AI builds from scratch.
- **Edit mode**: *"What would you like to change?"* — AI sees the current form as a *Current form* JSON block and applies your request to it. System prompt's *MODIFICATION MODE* section enforces "every field the user didn't ask you to change MUST come back identical".

**Preview-and-apply** — after the AI stream completes a coloured proposal panel appears inside the modal listing every proposed field with a per-row badge (`added` · `changed` · `unchanged` · `removed` vs the current form). The *Generate* button is swapped for an *Apply* button. **Nothing is written to the editor until you click Apply.** Cancel discards the proposal; your form stays exactly as it was.

### Versioning

A form's history is a chain of rows in the `forms` table — each pointing back at its predecessor via `parent_form_id`. The leaf (no children) is the current editable version; older rows are frozen snapshots.

- **Save** (in the footer) — in-place update of the current version. Refreshes `modified_by/date`. Does NOT bump `version_number`.
- **Save as new version** (in the toolbar) — clones the current form forward into a new chain entry with `version_number = source + 1`. The current version becomes a frozen historical snapshot; the new one is the editable current.
- **Versions dropdown** — lists every version in the chain with the current row badged green. Click any to navigate. Latest at the top.
- **Read-only mode** — when viewing a frozen version, an orange banner appears, the Save button is disabled, and the *Save as new version* button is hidden. The banner links to the current version. Server-side guard rejects in-place saves of non-leaf rows so a stale tab can't mutate history.

### Duplicating a form *(after 7.1.0, [#597](https://github.com/edmozley/freeitsm/issues/597))*

The **copy** button on a form in the list (beside Delete) makes a **new, separate form** from it - for starting a similar form without building it again - and opens it in the editor, named *Copy of ...*, to rename.

- **Copied:** the questions, the layout, conditions, calculated answers, approvals (named approver, team and steps), *What happens next*, *Who can request it* (the audience), the catalogue card and the access service it gives.
- **Not copied:** submissions. The copy starts at **version 1** of its own chain (no parent), is **not in the catalogue** until you publish it - a copy of a published item would otherwise show twice - and joins **no collection**.
- Needs the *Design forms* permission, like Save as new version. Use **Save as new version** to change a form; use **Duplicate** to start another one.

![The copy button on a form in the list](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/forms-duplicate-button.png)

**How it works.** `FormsService::duplicateForm()` (`api/forms/duplicate_form.php`) and `createVersion()` share **one** copy, `FormsService::copyForm()`. Everything the version copy has always carried - and every trap its comments describe, such as a condition or layout cell that must point at the copy's own new question ids, and an audience that must come along or the form opens to everyone - applies to a duplicate too. They differ only in what `$over` replaces:

```php
$newId = self::copyForm($conn, $ctx, $src, $sourceId, [
    'title'             => $title,
    'parent_form_id'    => null,
    'version_number'    => 1,
    'is_portal_visible' => 0,
    'collection_id'     => null,
]);
```

TRAP: one copy for both, so a per-form setting added later is carried by both or by neither - never kept by a new version and quietly lost by a duplicate. Add a new setting to `copyForm()`, not to one caller.

The title is built in the browser from `forms.list.duplicate_name` (*Copy of {title}*, translated); the server falls back to English *Copy of ...* when none is sent.

**Design decisions (2026-12-20):** not in the catalogue until published (a duplicate is a draft of something new, and two identical catalogue items would confuse requesters); no collection (a collection pairs forms on purpose); the copy keeps approvals and the audience (a copy that opened a restricted, approved form to everyone would be a surprise); one click, then rename in the editor, rather than asking for a name first. **Forms list:** the description line under a title had `white-space: nowrap; max-width: 480px`, which made the title column at least 480px wide; with an eighth row action the Delete icon slid off the edge at 1400px. `width: 0; min-width: 100%` lets the line take the cell's width instead of setting it.

Tests: [`tests/forms-duplicate.php`](Developer-Tests-Forms#testsforms-duplicatephp).

## Catalogue tab - the item's card in the portal (5.4.0)

A fourth tab beside **Fields**, **Preview** and **What happens next** ([#348](https://github.com/edmozley/freeitsm/issues/348), [PR #349](Catalogue-Card-PR-Review)). It sets how a catalogue item looks in the portal - a **picture** (drag, paste or click; PNG, JPG, GIF or WebP up to 4 MB, uploaded with the image-block rules), a **short description** (one line, up to 255 characters) and a **price** (one-off or a month, in the install's currency unless changed; 0 shows as *Free*) - with the card drawn beside them as the portal will show it. Saved by the form's own **Save**; carried to a new version like everything else. The forms list shows the price as a pill.

- **Empty = unchanged.** An item with no card shows its title and description, as before.
- **A request keeps the price it was made at** (`form_submissions.catalogue_*`).
- **An item may ask no questions** once it has a price, a picture or a short description; any other form still needs a question.
- **Before Database Verification** the tab says verification is needed, and nothing else changes.
- **Where an approved request's ticket goes** *([#348](https://github.com/edmozley/freeitsm/issues/348) slice 3)*: *When a request is approved, its ticket goes to* - a **Team**, an **Analyst** and a **Ticket type** for the ticket an approval raises (the analyst is assignee and owner). Nobody / the ticket type rules by default, which is the behaviour before. Stored on the form (`forms.catalogue_ticket_team_id`, `_analyst_id`, `_type_id`), carried to each new version, and checked again when the ticket is raised: a team or analyst made inactive since is skipped, and a type belonging to another company than the requester's is not used. A form whose *What happens next → When approved* list raises the ticket keeps configuring it there.

The whole of it for the people who run the catalogue: [Portal Request Catalogue → The catalogue card](Portal-Request-Catalogue#the-catalogue-card-540). How it works: [Catalogue approvals - Developer Guide §9](Catalogue-Request-Approvals-Developer-Guide#9-the-catalogue-card-and-cancelling-gh-348-540).

## Sections and order in the portal catalogue (#628)

> **Where:** Forms → Settings → **Catalogue categories** · needs *Arrange the portal catalogue in categories* · ([#628](https://github.com/edmozley/freeitsm/issues/628), after 7.9.0)

As the catalogue grows, group related requests - *Access & Permissions*, *Hardware*, *Software*, *Onboarding*. **Add** a category, and use the arrows to set the order of the sections. Then put each request in one: a **form** on its **Catalogue** tab (*Category on the portal*, and its *Place in its section*), a **catalogue item** in its dialog (*Category on the portal*; its existing *Order* is its place).

![Forms -> Settings -> Catalogue categories](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/catalogue-categories-settings.png)

The portal shows a heading per category, in that order, each holding its requests by their place and then by name; anything not in a category comes last under **Other**.

![The portal catalogue in sections](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/catalogue-categories-portal.png)

| | |
|---|---|
| **Default** | Nothing changes: until a category in use holds something on the portal, the catalogue is the one alphabetical list it always was |
| **Not in use** | Untick *In use* and its requests move to *Other*. Nothing is deleted - they keep the category, so ticking it again puts everything back |
| **Who sees what** | Unchanged: a section only arranges what a person may already see (visible on the portal, the audience, a closed collection, an item's audience all apply first) |
| **New versions** | A form keeps its category and place when it is edited (carried by `createVersion()`) |

Ordering is by the arrows and a number - no drag and drop, as everywhere else in Settings. ([How it works](Catalogue-Items-Developer-Guide#8-sections-and-order-628))

## Catalogue items: many items, one form

> **Where:** Forms → **Catalogue items** · needs *Design forms* · ([#598](https://github.com/edmozley/freeitsm/issues/598), after 7.2.0)

When several things are requested with the same questions - a 27-inch monitor, a notebook, a docking station, a headset - make **one** form (*Hardware request*) and add the things as **catalogue items**. Each item has its own **name**, **picture**, **short description** and **price**, and opens the shared form. Change a question once on the form and every item using it changes too. Before, each of these was a copy of the form, edited one by one.

![Catalogue items list](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/catalogue-items-list.png)

**Add** (or click an item) opens its dialog:

![Editing a catalogue item](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/catalogue-items-edit.png)

| In the dialog | What it does | Default |
|---|---|---|
| **Name** | What the person sees on the card and the request is called ("27-inch monitor"), up to 150 characters | - |
| **Form it opens** | The shared form - always its current version, whatever you saved against | - |
| **Fill a question with the item's name** | One of the form's text questions (*What do you need?*) is filled with the item's name and shown read-only in the portal, so the answers make sense on their own. Remembered by the question's label, so it survives edits to the form | None |
| **Short description, price, picture** | The card, exactly as a form's [Catalogue tab](#catalogue-tab---the-items-card-in-the-portal-540) has it; the request keeps the item's price | Empty |
| **Who may request it** | Tick people groups or groups imported from your directory to offer the item to their members only. They must still be allowed the form | None ticked = whoever may use the form |
| **Offered in the catalogue** | Untick to stop offering it without deleting it; requests already made keep it | On |
| **Order** | Its place in the list | 0 |

**Approvals and where the ticket goes stay on the form.** An item has no approval steps or routing of its own: one form, one set of rules, and the form's chain can already branch on who is asking.

**Forms your items use** lists each form that has items, with **Show the form itself too** (off by default). Once a form has an item that is offered, the portal shows the items and not the form; tick it to show both - for a *Something else* card, say. Switching off the form's last item brings its own card back by itself. The form does not need its own globe to be offered through its items.

**On your side**, a request made through an item is named by the item: in the analyst and portal **Approvals** lists, **Your requests**, a person's requests in People, and the subject of the ticket it raises. **Submissions** gains an **Item** column on forms that items use:

![Submissions with the Item column](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/catalogue-items-submissions.png)

- **Nothing changes until you add an item.** Every form in the catalogue shows exactly as before.
- **A question renamed or removed** - the list says it is no longer on the form, and the item keeps working with nothing filled.
- **A link straight to an item** is the catalogue address with `?item=` and its number.
- **Before Database Verification** the page asks for it to be run, and the portal is unchanged.

Why it works this way: [Catalogue items - Design](Catalogue-Items-Design#decisions). How it works: [Catalogue items - Developer Guide](Catalogue-Items-Developer-Guide). Several items in one order (a starter's kit) is the next stage - [the basket proposal](Catalogue-Items-Design#stage-2---the-basket-proposal).

## What happens next — the form's own actions (#95)

*(3.3.0)* **Create a project proposal** turns a submission into a proposed project waiting for approval - see [Projects → Intake and approval](Projects#intake-and-approval-330). Arguments with fixed choices (How it is run, Priority) show as drop-downs.

A third tab beside **Fields** and **Preview**. Three sections — *when submitted*, *when approved*, *when rejected* — each an ordered list of actions. Stored on the form in `forms.submission_actions`; run by the workflow engine. See the [Catalogue Request Approvals developer guide](Catalogue-Request-Approvals-Developer-Guide) for the storage and execution contract, and [Workflows](Workflows) for what each action does.

**Give access to** *(5.19.0, [#505](https://github.com/edmozley/freeitsm/issues/505))*: at the top of *When approved*, choose an [access service](Access-Services). When the request is approved, the person who asked is added to the service's group - in Entra ID, or as a task for your team - and the access is on record. Stored as `forms.access_service_id`, carried to each new version, snapshotted on the request. An approval step can be **The access service's owner**.

**The catalogue is not described twice.** `forms/edit/index.php` exports `WorkflowEngine::availableActions()` as `FA_ACTION_DEFS` and resolves every `lookup` argument into `FA_ACTION_LOOKUPS`, exactly as `workflow/editor.php` does. What actions exist, what arguments each takes and which widget each argument gets all come from the engine — a second description here would drift the first time an action gained an option, and the two editors would then disagree about what the same feature can do.

The list renderer is deliberately *not* shared with `workflow-editor.js`: that one is bound to the canvas node model. Sharing the **data** is what matters; sharing the drawing code would have meant loading a canvas to render a list.

**The priority from an answer** *(after 7.9.0, [#624](https://github.com/edmozley/freeitsm/issues/624))*: let the person asking say how urgent it is, in your own words. Add a dropdown or radio question - *How urgent is your request?* - then on **Raise a ticket** choose it under **Priority from the answer to**, and give each answer a priority. An answer left on **Use the priority above**, or left blank by the person, gives the step's **Priority** (or the default when none is set) - and so does an answer whose priority has since been deleted or taken out of use, so an old mapping never stops tickets being raised. Offered only here: a workflow has no form to read. ([How it works](Form-Submission-Actions-Developer-Guide#6c-the-priority-from-an-answer-624))

![Priority from the answer to: each answer of Equipment Condition mapped to a priority](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/form-priority-from-answer.png)

**The way back to the request** *(after 5.19.0, [#426](https://github.com/edmozley/freeitsm/issues/426))*: a ticket raised from a request shows **Request: *form* #*N*** in its **Links**, and a task made by **Create a task** shows it under **Links** too. Analysts with Forms can click it to open that submission (`forms/submissions.php?sub=N`); everyone else sees which request it was. Nothing to set up. ([How, and why](Form-Submission-Actions-Developer-Guide#6b-the-way-back-to-the-request-gh-426))

| On the ticket | On the task |
|---|---|
| ![Links: Request: New starter laptop #880](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/426-ticket.png) | ![Links: Request - New starter laptop #880](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/426-task.png) |

### The three touches that make the gate honest

- The submitted heading becomes **"When submitted (before approval)"** when the form is gated. "When submitted" and "when submitted, before anyone has approved it" are different promises, and the name does most of the work.
- A warning appears **only** when a ticket-raising action actually sits in the submitted list of a gated form — the one configuration that defeats the gate. Warning on every action would train people to ignore it.
- On a gated form with nothing configured, the approved section says **a ticket gets raised anyway**. Otherwise an empty section reads as "nothing happens", when in fact the hard-coded raise is about to fire.

> ⚠️ **`null` and `[]` are different, and the editor must preserve the difference.** A section nobody has opened stays `null` and is left out of the save payload entirely, so the service keeps its "never configured" meaning. Removing the last action leaves `[]` — a deliberate "do nothing" — which on the approved section is the difference between *no ticket* and *the default ticket*. Rendering an unconfigured section as an empty list would silently convert one into the other on the next unrelated save.
>
> ⚠️ Approved/rejected are **dimmed, not hidden**, when there is no gate. Hiding them leaves no clue the capability exists, and configuration you cannot see is configuration you cannot fix.
>
> ⚠️ The editor's state lives in top-level `let` bindings, which are **not** `window` properties. Drive the page through its exported functions (`faAddAction`, `faSetArg`, `faPayload`) and the rendered DOM — the surface a person actually uses. Same trap as `PM` in the Process Mapper.

## Filler (`fill.php`)

A4-style form rendering with company logo (alignment configurable in settings — left / centre / right).

Per-type validation: required-empty for text/textarea/email/number/checkbox/dropdown/radio (must pick one); for `checkboxes` requires at least one tick; for `email` validates address format; for `number` rejects non-numeric.

## Submissions (`submissions.php`)

- Table view of all submissions for the form.
- Multi-select (`checkboxes`) values display as comma-joined in the table, as a bullet list in the detail modal, and semicolon-joined in CSV export.
- Click any row for a detail modal with all field values.
- Date range filtering.
- CSV export with UTF-8 BOM so Excel handles non-ASCII correctly.
- **Questions you have since removed still get a column**, marked *removed*. This is the one view that looks backwards: dropping the heading would make answers people genuinely gave look as though they had never been given. Section headings are not shown — they never held an answer.
- Reading submissions requires **Forms module access**, like every other action in the module.

### Keeping a submission as a PDF (#1775-#1781)

Requested by a user who needed an audit trail: a form you can file, not just a row you can read.

- **A single record** — the *Export as PDF* button on the open submission, or the download icon in the row's actions column. Both run the same code: `exportSubmissionPdf(idx)` takes an index and falls back to whatever the detail panel has open, rather than the list growing a copy of the export that would drift from the panel's.
- **Several at once** — tick rows and choose **Bundle** (one PDF, one page per record) or **Separate** (one PDF each). Neither needs a zip library: *Separate* is a run of `doc.save()` calls with a 150 ms beat between them, because a browser drops all but the first few when they fire back to back, and it confirms first above ten files.
- **What a record contains**: the operator's own logo, the form title, submission number, who submitted it and when, **the approval trail**, and every answer including those to questions since removed. The approval block is the point of the document — a list of answers with no decision on it is a form, not a record.

Generated client-side by FreeITSM's shared PDF writer (`assets/js/pdf-writer.js`), which runs on the vendored **PDFKit** with bundled Noto fonts (since #254; before that it was jsPDF). Nothing is uploaded, nothing is fetched from the internet, and no server-side PDF tooling is needed - see [PDF writer - Developer Guide](PDF-Writer-Developer-Guide).

#### Things that are easy to get wrong here

- 🔑 **`drawSubmission()` is the only place that decides what a record looks like.** The single export, the row icon and the bundle all call it. A separate drawing routine for bundles drifts the first time a field type changes.
- 🔑 **The logo is embedded once per document, under an image alias** (`doc.addImage(..., 'brandlogo', 'FAST')`), and `loadBrandLogo()` caches the image for the page. Without the alias the same PNG was embedded per record (measured with jsPDF, before #254) at **59 KB for one submission and 68 KB for four**, about 3 KB per extra record instead of 56 KB. Without `'FAST'` a single page reached 1.45 MB.
- ⚠️ **A date template is not a filename.** Files are named `Form title - Person - date.pdf` using the reader's **own** date preference, so a US install writes `09.19.2026`. Three of the nine shipped templates contain a slash, which no filesystem accepts — separators are converted to dots rather than stripped, trailing dots and spaces are trimmed for Windows, and the whole name is capped at 180 characters to leave room for the extension and the `(1)` a browser adds on a collision.
- ⚠️ **Use `fmtDate`, never `fmtNaiveDate`.** A submission date is a real instant stamped by the server and must convert into the viewer's zone. See [Timezones and Time Handling](Timezones-and-Time-Handling).
- ⚠️ **The selection is cleared at the *top* of `renderTable()`, above the empty-list early return.** It was at the foot to begin with, so filtering down to no results left the bar reading "2 selected" over an empty table and still offering to export rows that had gone.
- ⚠️ **The selection bar is shown with a class, not the `hidden` attribute** — an element carrying its own `display` rule ignores `hidden` entirely.
- 🔴 **Every colour on the bar is a real token from `theme.css`.** It first shipped asking for `var(--surface-alt, …)`, a token defined in neither theme — a `var()` with a fallback fails *silently* to that fallback, so the bar came out bright white on a dark page and nothing reported it. See [Theming and Dark Mode](Theming-and-Dark-Mode).
- ⚠️ **Measuring this in a headless browser:** `.btn` carries `transition: background-color 0.15s`, and `getComputedStyle` during a transition returns the interpolated value — so the background appears to ignore the theme while the (untransitioned) text colour flips instantly. Disable transitions before sampling, and set both `data-theme` and `data-theme-mode`.

## Collections

A collection groups the submissions of several forms under one name — *Staff Survey 2026*, an audit round, an onboarding wave. Entirely optional: most forms, a laptop request say, belong to none. Several forms may share one collection; a form belongs to at most one.

- **Created** in **Forms → Settings → Collections** (its own capability, `forms.collections`), where they can also be renamed, closed, reopened and deleted.
- **Paired** from the folder icon on the **forms list**, beside portal visibility and approval — because that is where every other per-form setting already lives, and a dropdown in Settings would be the only form property you configure on a screen that does not list forms.
- The list shows a form's collection as a pill, marked when the collection is closed, so nobody has to open the form to find out.

### 🔑 Two `collection_id` columns, and they are ALLOWED to disagree

| Column | Means |
|---|---|
| `forms.collection_id` | where **new** submissions of this form go |
| `form_submissions.collection_id` | which collection this submission **was** part of |

The second is stamped at submit time and never read live again. Reading it through the form instead would let re-pairing rewrite history: unpair a form and last year's 340 responses stop being part of anything; move it and they defect to the new collection. For a feature whose job is an audit trail that is the one failure that makes it worthless. `form_submissions.approver_id` is snapshotted for exactly the same reason.

Carried forward by `createVersion()` — a form is a chain of rows and the catalogue lists leaves, so a new version that dropped `collection_id` would unpair the form the moment somebody pressed Save. That is how approval gating was lost before #95.

### 🔴 Closing never writes to a form

What closing does is an operator setting, `forms_collection_close_effect`, because organisations mean different things by "closed":

| Value | Effect |
|---|---|
| `reporting_only` | nothing stops; the label says the exercise is over |
| `stop_submissions` (default) | `submitForm()` refuses, naming the collection |
| `stop_and_hide` | as above, and the portal catalogue does not offer the forms |

Whichever is chosen, `setCollectionClosed()` writes to `form_collections` and nothing else. If closing stamped `is_portal_visible = 0` on the forms, reopening would switch all of them back on — including one deliberately kept off the portal. The question is asked at the moment it matters, by `submissionsBlockedBy()` and `portalCatalogueFilter()`, so reopening restores exactly what was there.

A form's own `is_active` stays independent: two separate reasons a form may be shut, and neither overwrites the other. The submission guard sits *after* the `is_active` check, so a form that is both inactive and in a closed collection reports being inactive — its own state, and the one an analyst can act on.

### Deleting

A collection holding submissions is **closable but not deletable** — the service says so in a sentence and the FK has no delete rule behind it. Deleting one with no submissions simply unpairs any forms pointing at it (`ON DELETE SET NULL`). The Delete button is disabled with the explanation as its tooltip, so nobody has to discover the rule by pressing it.

### Before Database Verification

Every read and write is behind `FormsService::collectionsAvailable()`, which checks the table **and** both columns — all three, because two of three is a half-migrated database where the feature would write stamps nothing can read. With it false the module is exactly the one that shipped before: `get_forms.php` and the portal catalogue build their queries without naming the column, submissions still save, and the settings tab says to run Database Verification rather than showing an empty list that looks like a working feature nobody has used.

## Laying a form out

Every question has a **Width** — full, three-quarters, two-thirds, half, third or quarter — and anything narrower than the full line shares that line with what follows. Twelfths rather than a fixed set of halves and thirds, so the asymmetric pairs a real document wants come free: *Área | Fecha* is two-thirds plus a third, not half and half.

Each question also has a **Label** position — *Above* (the default) or *Beside*. Two half-width questions set to Beside give a row reading `First name [____] Surname [____]`, which is how a printed form normally reads, with no table involved.

🔴 **Everything goes to one question per line on a phone, and every label goes back above its box.** Not a setting, and not negotiable per form.

## Notes, warnings and images

Two things on a form that are read rather than answered:

- **Note** — a one-line message with an optional paragraph beneath it, and a **style**: Plain, Information, Warning, Important or Success. The author picks a *name*, never a colour, so it reads correctly in light mode and in dark. A note can be conditional, so a warning appears only when it becomes true — which is worth roughly ten that sit on screen permanently.
- **Image** — a logo, a floor plan, a diagram. Sized as a share of its column (full / three-quarters / half / quarter) rather than in pixels, and full width again on a phone. The label becomes the alt text. ⚠️ SVG is not accepted: it is a document that can carry a script, and these are shown to customers.

⚠️ A note is **not** a section heading. A heading owns the questions beneath it until the next one; a note owns nothing.

## Table questions

One question whose answer is many rows, with the rows added by whoever fills the form in — a purchase requisition's Item / Description / Unit / Quantity.

The author defines the columns once; each is text, number, dropdown, choose-one, tick box or date. The palette is deliberately restricted: a file upload or a signature pad in a 200px column is unusable, and per-cell conditional logic is combinatorial.

🔑 **Columns carry a stable id, so they can be renamed, reordered *and* retired without orphaning an answer.** A retired column still labels its old answers on the submissions that used it, marked as removed, and its id is never reused — which is what stops last year's answers reappearing under this year's heading.

Answers appear as a real table on the submission, in the PDF and in a collection. The submissions *list* shows a count ("3 rows"), because that list is one line per submission. The CSV gets **one column per table column**, values joined down the rows — a spreadsheet needs the same headings for every row in the file, and rows are unbounded.

## Calculated totals (5.10.0)

A **Calculated total** is a question nobody types into: it adds up a list of lines and shows the total as the person answers. Each line is one of:

| Line | Worked out as |
|---|---|
| **A fixed amount** | the amount × a quantity question (or × 1) |
| **The value of the option chosen in** a dropdown or choose-one question | each option can carry a **Value** - *Standard 900, Pro 1500* - set in the small box beside it |
| **A table: amount × quantity, down the rows** | a basket: each row's amount column × its quantity column |
| **A catalogue item at its own price** | a **bundle**: the item's price on its catalogue card × a quantity; the bundle follows the item's newest version |

One currency per total, never converted. **Show the total to the person filling in the form** can be unticked; it is still worked out and kept.

🔑 **The server works it out when the form is sent** and ignores what the browser sends, so nobody can post a total of 1 to go round an approval. Hidden questions add nothing; an answer that cannot be read (an item with no price, or in another currency) leaves the total **blank**, and a blank total makes an *Only when* approval step **run**. The total is frozen on the request like any other answer: the approver, the ticket, the PDF, the CSV (plain number) and `{{submission.fields.Order total}}` all see it.

Use it with [approval steps](Catalogue-Request-Approvals#approval-in-steps-5100): *Only when Order total is more than 5000* sends big orders to the board. Under the hood: [Calculated totals - Developer Guide](Form-Calculated-Totals-Developer-Guide).

## Drafts

Every form has a **Save draft** button beside Submit, on the analyst side and in the portal. It keeps what has been typed and leaves the form unsent; opening the form again picks it back up and says when it was saved.

- **Nothing is validated.** Required fields may be empty and a number box may say "tbc". That is the point; validation belongs to Submit.
- **Hidden answers are kept** — a draft is a snapshot of the typing, not of the answer. Submit does the opposite deliberately.
- **Only the person who saved it can see it.** A draft is not a submission: it appears in no list, no export, no PDF, no approval queue and no API response, and it raises nothing.
- 🔴 **If the form gets a new version, the draft cannot be filled back in** and says so. A new version renumbers every question, so old answers would land in the wrong boxes.

### Forms filled in for a task

A task can need a form ([Forms on tasks](Forms-on-Tasks), #190). Its draft belongs to the **task** and is shared by everyone working it, and a stale save is a conflict rather than an overwrite. The submission is that task's record: it **cannot be deleted**, nor can a form that has such submissions or that a task still needs - make it inactive instead. It takes the **task's company**, so in a multi-company install the submissions list, collections and the REST API show it only to people who can see the task.

**Exception answers** *(#190)*: each option of a choice question has an **Exception** tick in the designer. A task form answered with a ticked option (*Warning*, *Failure*) lists that answer among the occurrence's exceptions in the task evidence report. The ticks belong to the form version, like the options.

## Who can request a form

By default any customer who can reach the request catalogue can request any form in it. **Who can request this form**, on the Forms list, restricts it to one or more groups of two kinds:

- **Groups** from **Tickets → Users → Groups** - the people groups, which hold customers as well as members of staff.
- **Groups from your directory** *(after 6.6.2, [#547](https://github.com/edmozley/freeitsm/issues/547))* - groups brought in from **Microsoft Entra ID** or **Active Directory** by the people import (**System → Authentication** → the connection → *Groups*). They appear once an import has brought some in, each with the connection's name and how many people FreeITSM matched, and a filter when there are many. Who is in them is brought up to date every time the import runs, so somebody added to the group in Entra can request the form after the next import. A group that is no longer imported matches nobody.

Somebody in **any** of the chosen groups, of either kind, can request the form.

![Who can request this form, with groups from the directory](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/form-audience-directory-groups.png)

- **No groups means everyone**, so no existing form narrowed when this arrived.
- An **expired** membership and a **deactivated** group both fail *closed*.
- A **new version inherits** the restriction, so editing a form never republishes it.
- A customer outside the groups is told the form does not exist, not that they are not allowed — "you cannot see this one" tells somebody which forms are worth asking about.
- Enforced on the catalogue list, opening by id, drafts, images **and submitting**. A hidden card has never been a check.
- **Analysts are unaffected**: this answers who may *request*, not who may administer.

How it works, and why: [Who can request a form - Developer Guide](Form-Audiences-Developer-Guide).

## Settings (`settings/`)

Settings page tabs:

- **Layout** — company-logo alignment for the filler view (left / centre / right). The same alignment is applied to the editor's Preview tab, so what you preview is what fills.
- **Access** (3.8.0, `forms.access`) — *Who can design forms*: *Everyone with Forms* (default) or *Only people with "Design forms"*. Designing includes choosing a form's approver and what happens after a request, so an approver role can be kept out of it. The tab lists who would keep designing before you switch. When restricted, the design endpoints, `FormsService` and the REST API all refuse; the list hides New and the per-form design buttons, and the designer sends people back.
- **Collections** — see above.
- **AI** — per-module AI billing. Provider (Anthropic / OpenAI) · model (text input + datalist of suggested IDs per provider) · API key (encrypted at rest, masked when displayed) · Verify SSL toggle. *Test connection* button fires a tiny "say ok" prompt and reports provider · model · latency · tokens in / out. Saved settings drive the form builder's AI Assist via `forms_ai_*` keys in `system_settings`, so the Forms feature's spend lands separately on the provider's console from other modules' AI usage.

**Read only** (3.8.0): Forms can be granted Read only in System → Modules - read every form, version and submission and export them, but not design, fill in, delete, or decide unless named as the approver or in an approving team. See [Module Access Control](Module-Access-Control#read-only-380).

## Help

Full-page guide at `forms/help.php` with left-pane navigation and scroll-spy, covering the builder, field types, filling forms in, submissions, exports and settings.

Since 2.3.0 it also links to **in-depth topic pages** under `forms/help/`, each with its own contents rail - laying a form out, notes and images, table questions, drafts, approving catalogue requests, a catalogue item's card (5.4.0) and who can request a form. The guide was already the longest in the product and six new areas would have doubled it; the topics are driven by one registry (`forms/help/_registry.php`) so the guide cannot link to a page that does not exist.

## On a phone

All seven pages are mobile-friendly as of **#1289** (LAYER 27) — the list and submissions as card feeds, the approvals sidebar as a chip row, and the builder readable and editable with its drag-to-reorder intact. See **[Mobile: Forms](Mobile-Friendly-Forms)**.

## Key Tables

| Table | Purpose |
|-------|---------|
| `forms` | Form definitions. `parent_form_id` chains versions; `version_number` is set on create/clone, never bumped by an in-place save; `created_by` + `modified_by` track authorship per version; `catalogue_summary` / `catalogue_price` / `catalogue_currency` / `catalogue_price_period` / `catalogue_image_path` are the portal card (5.4.0, all NULL = none) |
| `form_fields` | Per-form field definitions (type, label, options JSON, required, sort order, `config` for the visibility rule, `is_deleted` for a retired question). Cloned forward on *Save as new version*. See the [developer guide](Form-Sections-and-Conditional-Logic-Developer-Guide) |
| `form_submissions` | One row per submission. A portal request keeps the item's price as it was in `catalogue_price` / `catalogue_currency` / `catalogue_price_period` (5.4.0) |
| `form_submission_data` | Per-field values per submission. Multi-select values stored as JSON-encoded arrays |
| `form_drafts` | A form somebody started and has not submitted. Its OWN table, deliberately, so a draft is invisible to every reader of `form_submissions` |
| `form_audiences` | Which people-groups may request a form from the catalogue. No rows = everyone |
| `system_settings` | Houses `forms_ai_provider`, `forms_ai_model`, `forms_ai_api_key` (encrypted), `forms_ai_verify_ssl` for the per-module AI billing |
