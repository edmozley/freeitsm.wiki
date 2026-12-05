# Inbox.js - Developer Guide

**A map of `assets/js/inbox.js`, the front-end of the ticket inbox, for a developer about to change it** · user page: [Tickets](Tickets)

## In plain words

`assets/js/inbox.js` is the whole browser side of **Tickets → Inbox** (`tickets/index.php`): the folder pane on the left, the ticket list in the middle, the reading pane on the right, and every modal, menu and side panel those three open. It is about 12,600 lines of plain JavaScript, no framework and no build step. Everything is a top-level `function` or `let` in one shared scope, and the page's markup calls those functions by name through inline `onclick=` attributes.

Each feature in it has its own wiki page (listed at the end). This page is the map that ties them together: what lives where, what state it keeps, how it starts, how it talks to the server, and the traps worth knowing before an edit.

> ⚠️ Line numbers below are **"around line N" as of 4.0.0**. They drift with every edit. Grep for the function name rather than jumping to a number.

---

## The file, top to bottom

| Around line | Region | Main entry points |
|---|---|---|
| 1 | `API_BASE`, the close-message config cache, core state | `closeMessageEnabled()` |
| 50 | Safe email bodies, rendered inside a Shadow DOM | `safeEmailHtml()`, `emailBodyHost()`, `hydrateEmailBodies()` |
| 160 | Collapsing long messages, folding the older part of a long ticket | `mcApply()`, `mcSweep()`, `tgGroupOlder()` |
| 330 | Lookup lists and the per-company versions of them | `ticketCompanyId()`, `listForTicket()`, `assignableAnalysts()` |
| 435 | Small shared helpers | `logAudit()`, `getDisplayName()`, `sharedApiBase()` |
| 478 | Folder grouping preference, the view filter, Search "Include closed" | `loadFolderGroupingPreference()`, `setViewFilter()`, `setFolderGrouping()` |
| 676 | **Page start-up** (`DOMContentLoaded`) | see [How it starts](#how-it-starts) |
| 712 | Composer attachments and the TinyMCE editor | `initAttachmentHandlers()`, `initTinyMCE()` |
| 861 | Lookup loaders | `loadDepartments()`, `loadTicketTypes()`, `loadTicketClassification()`, `loadAnalysts()` and friends |
| 1084 | **Folder pane** | `loadFolderCounts()`, `renderFolders()`, `toggleFolder()`, `selectFolder()`, `selectDeptStatus()` etc. |
| 1529 | Drag tickets onto folders | `attachEmailDragHandlers()`, `attachFolderDropHandlers()`, `handleTicketDrop()` |
| 1900 | **Ticket list** | `loadEmails()`, `renderEmailList()`, `loadInboxSlaIndicators()` |
| 2138 | Multi-select, keyboard, bulk actions | `handleEmailRowClick()`, `onSelectionChanged()`, `applyToSelection()`, `bulkSetField()` |
| 2810 | **Reading pane** | `selectEmail()`, `loadTicketById()`, `displayEmail()` |
| 3291 | Recordings strip, links to problems / changes / tickets, the merge banner, the Links strip, tasks, escalate to a tracker | `buildLinksSection()`, `linkAddChoose()`, `loadTicketTasks()`, `openEscalateTrackerModal()` |
| 4388 | The message thread, and the chat-channel composer (WhatsApp, Telegram, Slack...) | `loadCorrespondenceThread()`, `renderChannelComposer()`, `sendChannelMessage()` |
| 4769 | Field changes from the reading pane | `assignDepartment()`, `assignStatus()`, `assignPriority()`, `assignOwner()`, ... |
| 5191 | Mandatory fields at closure | `mandatoryFieldsCheck()`, `confirmCloseWithMandatoryFields()` |
| 5497 | Delete, restore, delete for ever | `deleteTicket()`, `restoreTicketFromTrash()`, `permanentlyDeleteFromTrash()` |
| 5616 | Audit history, refresh, escaping and date utilities, the properties panel | `showAuditHistory()`, `refreshCurrentView()`, `escapeHtml()`, `formatDateTime()` |
| 5895 | CMDB objects, domains, projects and equipment on a ticket | `loadCmdbObjects()`, `loadTicketDomains()`, `loadTicketProjects()`, `loadTicketAssets()` |
| 6438 | Notes and ticket attachments | `loadNotes()`, `renderNotes()`, `openNoteModal()`, `saveNote()`, `showAttachmentList()`, `openAttachment()`, `openNoteFile()` - pictures and PDFs open in the Files viewer window ([Floating windows guide](Floating-Windows-Developer-Guide)) |
| 6988 | Reply and forward | `openReplyModal()`, `openForwardModal()`, `closeEmailModal()` |
| 7127 | Split, change subject, merge | `openSplitModal()`, `openSubjectModal()`, `openMergeModal()` |
| 7778 | Reply templates, Reply cleanup (AI), sending | `toggleReplyTemplateMenu()`, `cleanupReplyDraft()`, `sendEmail()` |
| 8339 | Custom fields, the pane's More menu, the New Ticket modal, the requester picker | `loadTicketCustomFields()`, `openNewTicketModal()`, `createNewTicket()`, `initRequesterPicker()` |
| 8995 | **Search panel** | `openSearchModal()`, `performSearch()`, `performContentSearch()` |
| 9295 | Schedule modal | `openScheduleModal()`, `saveSchedule()` |
| 9506 | Ask AI chat | `openTicketAiChat()`, `askTicketAi()`, `formatTicketAiResponse()` |
| 9711 | Pop-out view, time entries | `toggleTicketPopout()`, `applyPopoutChrome()` + `focusTicketScroller()` (#225: the action row in full screen, and who owns the keys), `loadTimeEntries()`, `saveTimeEntry()` |
| 9904 | **Right-click menu**, and the same menu as a phone sheet | `openTicketContextMenu()`, `set*FromContext()`, `openTicketMenuSheet()` |
| 10706 | Snoozing, and the row display chips | `snoozeFromContext()`, `wakeTickets()`, `inboxRowStripes()`, `inboxRowChips()` |
| 11124 | Collision detection (who else is here) | `startPresence()`, `beatPresence()`, `leavePresence()` |
| 11328 | Trash menu, and the remaining right-click actions | `emptyTrash()`, `openContextLinkTask()`, `openContextLinkCmdb()`, `openContextRecordTime()` |
| 11701 | SLA panel | `loadSlaState()`, `renderSlaPanel()` |
| 11784 | Write this up (Knowledge assistant) | `buildWriteUpButton()`, `openWriteUpModal()`, `wuStream()` |
| 12040 | Signatures in the composer | `loadMySignatures()`, `applyDefaultSignature()`, `pickSignature()` |
| 12209 | AI reading aids: the standing summary and "Read this ticket for me" | `loadAiSummary()`, `openReadForMe()`, `showAiPanel()` |

---

## How it starts

`inbox.js` has no init function of its own; the work is in one `DOMContentLoaded` listener (around line 676):

1. Fire the lookup loaders in parallel, none awaited: `loadDepartments()`, `loadTicketTypes()`, `loadTicketClassification()`, `loadTicketTeams()`, `loadTicketOrigins()`, `loadTicketStatuses()`, `loadTicketPriorities()`, `loadAnalysts()`, `loadMoveCompanies()`, `loadMultiSelectPanePreference()`, `loadSearchIncludeClosedPreference()`.
2. Wait for **both** `loadFolderGroupingPreference()` and `loadViewFilterPreference()` (`inboxPrefsReady`), then `updateViewFilterUI()`, `loadFolderCounts()` and `loadEmails()`. The counts and the list both depend on the view filter, so neither is fetched before it is known.
3. `initTinyMCE()` and `initAttachmentHandlers()` for the reply/forward composer.
4. If the URL has `?ticket_id=`, call `loadTicketById()` after a 500 ms delay. This is how deep links from other modules open a ticket.

Several regions also wire their own document-level listeners as the file loads (outside clicks and Escape for the view filter, the menus, the search panel; `pagehide` / `visibilitychange` for presence).

---

## Global state

All state is top-level `let`. The ones that matter across regions:

| Variable | Holds |
|---|---|
| `emails` | The rows in the ticket list, from `get_emails.php` |
| `selectedEmailId` | What the reading pane is showing. A **negative** value is a ticket with no email (the row id is `-ticket_id`) |
| `selectedEmailIds`, `selectionAnchorId`, `selectionFocusId` | The multi-selection, the Shift+click anchor, the keyboard cursor |
| `currentEmail` | The ticket open in the reading pane (set by `displayEmail()`) |
| `currentFilter` | Which folder is chosen: `{ type: 'all' }`, `department`, `dept_status`, `team`, `team_status`, `analyst`, `analyst_status`, `unassigned`, `unassigned_status`, `all_status`, `trash`, `snoozed` |
| `folderGrouping` | `'department'`, `'analyst'` or `'team'` |
| `viewFilter` | `{ mine, hide_closed }` |
| `folderCounts`, `expandedFolders` | The badge numbers, and which folders are open |
| `departments`, `ticketTypes`, `ticketOrigins`, `ticketStatuses`, `ticketPriorities`, `ticketTeams`, `ticketCategories`, `ticketResolutionCodes`, `analysts` | Lookup lists, loaded once at start-up |
| `ticketTypesByCompany`, `ticketOriginsByCompany`, `ticketCategoriesByCompany`, `ticketCodesByCompany`, `classificationByCompany` | Per-company lookups, used only in the All companies view (`allCompaniesView`) |
| `ticketClassification` | Which of category / closure category / resolution code are switched on. Starts all `false` |
| `moveCompanies`, `isMultiCompany` | Companies the analyst can move tickets into |
| `currentTicketChannel`, `currentChannelWindowOpen`, `currentChannelProvider`, `channelRefreshTimer` | Chat-channel state for the open ticket (`'email'` for an ordinary ticket) |
| `currentNotes`, `ticketAttachments`, `currentTimeEntries`, `currentRecordings` | Per-ticket panels |
| `emailEditor`, `emailAttachments`, `composeMode` | The TinyMCE composer, its files, and `'new'` / `'reply'` / `'forward'` |
| `ctxTargetTicketId`, `ctxActsOnSelection` | Which ticket the right-click menu was raised on, and whether it acts on the whole selection |
| `loadEmailsToken` | Guards `loadEmails()` against out-of-order responses |

Most feature regions keep their own small set beside their code (for example `splitSelected`, `mergeCandidateList`, `snoozeModalTargets`, `presenceTicketId`, `scheduleTargetId`, `_aiSummaryTicketId`). They are declared at the top of their region, not at the top of the file.

---

## How the parts hang together

**Folder pane → list.** Clicking a folder calls `selectFolder()` (or `selectDeptStatus()`, `selectTeamStatus()`, `selectAnalystStatus()`, `selectUnassignedStatus()`, `selectAllStatus()`), which sets `currentFilter` and calls `loadEmails()`. `renderFolders()` branches on `folderGrouping`. `updateActiveFolderClasses()` moves the highlight without rebuilding the tree, so the expand transition still plays.

**List → reading pane.** `loadEmails()` builds the `get_emails.php` query from `currentFilter` plus `viewFilterParams()`, then `renderEmailList()` draws the rows, wires drag handlers and calls `loadInboxSlaIndicators()` (one batch request for every SLA dot). A row click goes through `handleEmailRowClick()`. A plain click ends in `selectEmail()`, which fetches `get_email_detail.php` and hands the result to `displayEmail()`.

**`displayEmail()` is the one funnel.** Every way of opening a ticket ends there: list, deep link, search result, keyboard. It builds the toolbar, the fields and the action buttons as one `innerHTML`, then calls `hydrateEmailBodies()` and starts every per-ticket loader: `loadAiSummary()`, `loadTicketChecklists()` (from `checklists/ticket_view.js`, if loaded), `loadCorrespondenceThread()`, `loadNotes()`, `loadTicketAttachments()`, `loadCmdbObjects()`, `loadTicketDomains()`, `loadTicketProjects()`, `loadTicketAssets()`, `loadTicketTasks()`, `loadTimeEntries()`, `loadSlaState()`, `loadTicketCustomFields()`. Then `startPresence()`, `syncPopoutToTicketState(true)` and `updateSelectionSurfaces()`. A new per-ticket panel belongs in that list.

**Field changes.** The reading-pane dropdowns call `assign*()` functions, which post one field to `assign_ticket.php` and then call `logAudit()` with the readable old and new values. Closing goes through `confirmCloseWithMandatoryFields()` first, from every path: the dropdown, the right-click menu, a drag onto a closed status and the bulk actions.

**Right-click menu.** `openTicketContextMenu()` sets `ctxTargetTicketId`, which may **not** be the ticket in the reading pane. The `populateContext*Submenu()` functions build the submenus from the same lookups as the dropdowns. The `set*FromContext()` handlers act on that ticket, or on the whole selection when `ctxActsOnSelection` is true. On a phone (`ticketMenuIsSheet()`, 768 px or narrower) the same element is shown as a full-screen sheet by `openTicketMenuSheet()`.

**Bulk actions.** `applyToSelection()` sends the selected ticket ids in chunks of `BULK_CHUNK` (25) to `bulk_update_tickets.php` or `bulk_delete_tickets.php`, and shows progress in its own surface (the summary pane or the bar), not in a toast. The server side calls the same `TicketsService` method as a single change, once per ticket. What the screen shows while several are selected comes from the analyst's `tickets_multiselect_pane` preference: `summary`, `keep` or `bar`.

**Writing.** Notes use `noteModal` (`openNoteModal()`, `saveNote()` → `save_note.php`). Email replies and forwards use `emailModal` with TinyMCE on `#emailBody` (`openReplyModal()`, `openForwardModal()`, `sendEmail()` → `send_email.php`). Templates, signatures and Reply cleanup all work on that editor. Chat-channel tickets get an inline composer instead (`renderChannelComposer()`) that posts to the messaging API. While the thread is open the composer refreshes every 15 seconds.

**Search** is a draggable panel (`openSearchModal()`). `performSearch()` searches ticket fields through `search_tickets.php`. `performContentSearch()` searches message bodies and notes through `search_content.php`. Picking a result calls `selectEmail()`, and the panel stays open.

**AI aids** are four separate things: Ask AI chat (`api/knowledge/ai_chat.php`), Reply cleanup (`ai_cleanup_reply.php`), the standing summary and "Read this ticket for me" (`api/tickets/ai_summary.php`, `api/tickets/ai_read.php`, both off unless `window.TICKET_AI` says otherwise), plus the channel composer's suggest-reply and summarise actions and the merge summary.

---

## Talking to the server

`API_BASE` is `window.API_BASE || 'api/'`. `tickets/index.php` sets `window.API_BASE = '../api/tickets/'` before loading the script. URLs are built three ways:

| Form | Resolves to | Used for |
|---|---|---|
| `API_BASE + 'x.php'` | `../api/tickets/x.php` | Most ticket calls |
| `sharedApiBase() + 'system/...'` | `../api/system/...` | User preferences only |
| `API_BASE.replace('tickets/', 'messaging/')` | `../api/messaging/` | Channel composer (templates, send, attachments, AI) |
| Literal `'../api/<module>/...'` | as written | Other modules: problem / change management, CMDB, domains, projects, integrations, knowledge, tenants, and some ticket endpoints (tasks, assets, CMDB links, linked tickets, AI summary) |

```js
function sharedApiBase() {
    return API_BASE.replace(/[^/]+\/?$/, '');
}
```

⚠️ Because of the literal `'../api/...'` URLs, the file only works from a page one folder deep. Today the only page that loads it is `tickets/index.php`.

The busiest endpoints under `api/tickets/`:

| Endpoint | Called from |
|---|---|
| `get_emails.php` | `loadEmails()` |
| `get_ticket_counts.php` | `loadFolderCounts()` |
| `get_email_detail.php` | `selectEmail()` (`?id=`), `loadTicketById()` (`?ticket_id=`) |
| `get_ticket_thread.php` | `loadCorrespondenceThread()` |
| `assign_ticket.php` | every `assign*()` and `set*FromContext()` field change, and drag-and-drop |
| `log_ticket_audit.php` | `logAudit()` |
| `bulk_update_tickets.php`, `bulk_delete_tickets.php` | `applyToSelection()` |
| `get_tickets_sla_batch.php`, `get_ticket_sla.php` | SLA dots on rows, the SLA panel |
| `get_notes.php`, `save_note.php` | notes |
| `send_email.php` | `sendEmail()` |
| `search_tickets.php`, `search_content.php` | the search panel |
| `snooze_ticket.php`, `wake_ticket.php` | snoozing |
| `split_ticket.php`, `merge_tickets.php`, `undo_split.php`, `undo_merge.php` | split and merge |
| `ticket_presence.php` | collision detection |

Field changes made through `assign_ticket.php` are audited **client-side** with `logAudit()`, because the page already knows the old value. A few paths audit server-side and skip `logAudit()`: `moveToCompanyFromContext()` (the endpoint writes it) and the bulk endpoint (it reads each ticket's real old value).

---

## Preferences and remembered state

| Key | Where | Read / written by |
|---|---|---|
| `tickets_folder_grouping` | user preference | `loadFolderGroupingPreference()`, `setFolderGrouping()` |
| `tickets_view_filter` (JSON) | user preference | `loadViewFilterPreference()`, `setViewFilter()` |
| `tickets_search_include_closed` | user preference | `loadSearchIncludeClosedPreference()`, `saveSearchIncludeClosed()` |
| `tickets_multiselect_pane` | user preference (read only here, set in Preferences) | `loadMultiSelectPanePreference()` |
| `freeitsm_expanded_messages` | `localStorage` | `mcOpened()`, `mcRemember()` |
| `tickets_popout` | `localStorage` | `toggleTicketPopout()`, `selectEmailFullScreen()`, `syncPopoutToTicketState()` |
| `aiSummaryCollapsed` | `localStorage` | `renderAiSummary()`, `toggleAiSummary()` |

User preferences go through `system/get_user_preference.php` and `system/set_user_preference.php`. Saves are fire-and-forget.

---

## The page that loads it

`tickets/index.php` holds every piece of markup `inbox.js` looks up by id: `folderList`, `emailList`, `readingPane`, `noteModal`, `emailModal`, `newTicketModal`, `searchModal`, `ticketContextMenu` and the rest. Many modals are static markup in the page and the script only fills them. Before the script tag, the page sets these globals:

| Global | Used for |
|---|---|
| `window.API_BASE` | `'../api/tickets/'` |
| `window.translations` | the `common` and `tickets` namespaces, for `t()` / `tf()` from `assets/js/i18n.js` |
| `window.CURRENT_ANALYST_ID` | "My tickets", own time entries |
| `window.MESSAGE_COLLAPSE` | message collapsing settings (`includes/ticket_display.php`) |
| `window.TICKET_AI` | whether the AI summary and "Read this for me" are switched on |
| `window.INBOX_ROW_DISPLAY` | what each row shows (`includes/inbox_display.php`) |
| `window.KB_WRITEUP_ENABLED`, `window.TICKETS_SHOW_DOMAINS`, `window.TICKETS_SHOW_PROJECTS` | module access, so buttons that could only be refused are not drawn |
| `window.SNOOZE_WAKE_HOUR` | the label for "Tomorrow" in the snooze menu |
| `window.CASE_REPORT_URL`, `window.MYACCOUNT_API`, `window.PREFS_URL`, `window.KB_BASE` | URLs for the case report, signatures, Preferences, Knowledge |

Script order at the bottom of the page:

| Script | Why it matters to inbox.js |
|---|---|
| `assets/js/safe-html.js` | **must load first**: `safeEmailHtml()` / `emailBodyHost()` use it to clean every message body. If it is missing, bodies show as escaped text (fails closed) |
| `assets/js/tz.js` | **must load first**: the date helpers (`parseUTCDate`, `tzOpts`, `ymdInZone`, the `fmt*` formatters). inbox.js no longer has its own copies |
| `assets/js/schedule.js` | `FreeITSMSchedule`, read at load time for `SCHEDULE_DEFAULT_MINUTES` and `parseNaiveDateTime` |
| `checklists/search_scoring.js`, `checklists/ticket_view.js` | checklists in the reading pane (`loadTicketChecklists()`) |
| `assets/js/ticket-fields.js` | shared ticket field rendering |
| **`assets/js/inbox.js`** | |
| `assets/js/mobile.js` | loaded **after**, because it wraps the global `selectEmail` and `selectFolder` for the phone pane stack |

`i18n.js`, `record-preview.js` and TinyMCE are loaded in the `<head>`. `showToast()` and `showConfirm()` come from `toast.js` and `confirm.js`, which the header's `includes/waffle-menu.php` loads. An inline script after `mobile.js` polls mailboxes and `get_inbox_activity.php` every 60 seconds and calls `refreshCurrentView()` when something new has arrived.

### Cache-busting

The script tag carries a hand-kept version: `inbox.js?v=157` today. **Any change to the file needs that number bumped** in `tickets/index.php`, or browsers keep running the old copy. This includes adding a function nothing calls yet. Never trust the number written here, grep for it:

```
grep -rho "inbox.js?v=[0-9]*" --include=*.php .
```

`inbox.css`, `mobile.js` and `mobile.css` have their own `?v=` numbers on the same page.

---

## Two layouts and two lists (PR #211, #213)

Since the [ticket workspace](Ticket-Workspace) and the [ticket table](Ticket-Table), the reading pane can be drawn two ways and the list shown two ways. Neither is a copy:

- **`displayEmail()` is the one renderer for both reading-pane layouts.** It builds each control once (`propertyFields`, `headerHtml`, `actionsHtml`, `linksHtml`...) and either joins them into the classic pane or hands them to `TicketWorkspace.render()`. **To add a control, add it there, once** - and for a property, add its key to one of the three `fieldGroup()` lists so the workspace's column shows it too. The full recipe is in the [Ticket workspace developer guide](Ticket-Workspace-Developer-Guide#adding-a-control-so-it-appears-in-both).
- **A loader that fills a section** starts with `const isCurrent = ticketReadGuard(ticketId)`, checks `isCurrent()` after every `await`, and reports `window.TicketWorkspace?.setSectionState(...)`. In the classic pane that call does nothing.
- **Find list rows with `ticketRowSelector()`**, never `'#emailList .email-item'`: in Table mode the rows are in `#ticketTableContainer`. The [Ticket table developer guide](Ticket-Table-Developer-Guide#5--rows-dressed-as-message-list-rows) explains why the table's rows carry `.email-item`.
- **A write handler that re-draws after saving** goes through `trackTicketWrite()`, so a re-render of the same ticket waits for it.

## The banners above the conversation

`displayEmail()` builds one `bannersHtml` block and places it in both layouts: in the classic pane after the header and attachment bar, in the workspace as part of the `header` slot passed to `TicketWorkspace.render()`. A new banner goes in this block, once, and appears in both:

```js
    const bannersHtml = `        ${buildSnoozeBanner(email)}
        ${buildMergeBanner(email)}
        ${buildKnownErrorBanners(email)}
        <!-- Collision detection (#934). Left empty by the render and filled by the
             presence poll, so a re-render never flashes a stale set of faces. -->
        <div class="presence-strip" id="presenceStrip" hidden></div>
`;
```

The banners share one component, `.merge-banner` (icon, text, one button) in `assets/css/inbox.css`; each kind adds a modifier class for its colours. The snooze banner is described in [Snoozing tickets](Snoozing-Tickets-Developer-Guide), the merge banner in [Merging tickets](Merging-Tickets-Developer-Guide).

### The known-error banner *(PR [#515](https://github.com/edmozley/freeitsm/pull/515))*

A ticket linked to a problem that is a **known error** with a **workaround** shows the workaround above the conversation, so whoever works the ticket does not have to open the problem to find it. User page: [Problem Management → The workaround on the ticket](Problem-Management#the-workaround-on-the-ticket-pr-515). Review: [Tickets-Known-Error-and-Long-Subject-PR-Review](Tickets-Known-Error-and-Long-Subject-PR-Review).

**The server** adds two columns to the problems `get_email_detail.php` already returns for the Links strip. Both are as old as the module, so no Database Verification is needed. The whole query is skipped while Problems is switched off for the install (GH #217):

```php
    $email['problems'] = [];
    if (moduleIsEnabled($conn, 'problems')) try {   // GH #217: none while Problems is switched off
        $pq = $conn->prepare(
            "SELECT p.id, p.problem_number, p.title, ps.name AS status, p.is_known_error, p.workaround
             FROM problem_tickets pt
             JOIN problems p ON p.id = pt.problem_id
             LEFT JOIN problem_statuses ps ON ps.id = p.status_id
             WHERE pt.ticket_id = ? ORDER BY p.created_datetime DESC"
        );
```

**The browser** draws one banner per linked problem that passes both tests - flagged a known error, and a workaround that is not blank once trimmed. A workaround typed into a problem still under investigation is not presented as the answer:

```js
function buildKnownErrorBanners(email) {
    if (!ticketModuleOn('problems')) return '';
    return (email.problems || []).filter(p => Number(p.is_known_error) === 1 && String(p.workaround || '').trim()).map(p => `
        <div class="merge-banner merge-banner-known-error">
            <span class="merge-banner-icon">⚠</span>
            <div class="merge-banner-text">
                <strong>${escapeHtml(t('tickets.known_error.title', { problem: p.problem_number || ('#' + p.id) }))}</strong> ${escapeHtml(p.title || '')}
                <div class="known-error-workaround"><strong>${escapeHtml(t('tickets.known_error.workaround'))}</strong> ${escapeHtml(String(p.workaround).trim())}</div>
            </div>
            <a class="btn btn-secondary merge-banner-btn" href="../problem-management/index.php?id=${encodeURIComponent(p.id)}" target="_blank" rel="noopener">${escapeHtml(t('tickets.known_error.open'))}</a>
        </div>`).join('');
}
```

- **The module gate is `ticketModuleOn('problems')`**, the same test `buildLinksSection()` uses for the problem pills, so the banner is shown to exactly the people who see those pills. `window.TICKETS_MODULE_ON` comes from `tickets/index.php`, where each module's entry is `analystCanAccessModule()` for this analyst - false when the module is switched off for the install or not granted to them:

```php
foreach (['problems', 'changes', 'assets', 'cmdb', 'tasks', 'checklists', 'knowledge'] as $__m) {
    try {
        $ticketsModuleOn[$__m] = analystCanAccessModule(connectToDatabase(), (int)($_SESSION['analyst_id'] ?? 0), $__m);
    } catch (Throwable $e) {
        $ticketsModuleOn[$__m] = true;   // the endpoints still refuse; the button just fails
    }
}
```

- **The workaround is text, never HTML.** It goes through `escapeHtml()`, and the CSS keeps its line breaks instead of turning them into `<br>`:

```css
.merge-banner-known-error {
    background: var(--warning-bg);
    border-bottom: 1px solid var(--warning-border);
    color: var(--text);
}
.merge-banner-known-error > .merge-banner-icon,
.merge-banner-known-error .merge-banner-text > strong { color: var(--warning-text); }
.known-error-workaround { margin-top: 4px; white-space: pre-wrap; overflow-wrap: anywhere; }
```

- **Strings** are `tickets.known_error.title` (`Known error {problem}:`), `.workaround` and `.open` in `lang/en/tickets.php`. `tickets/index.php` already sends the whole `tickets` namespace to the page, so they need no extra wiring.
- **Open problem** uses `?id=`, which `assets/js/problem-management.js` accepts as an alias of `?problem_id=`.
- **It is read live.** Nothing is copied onto the ticket: the next `displayEmail()` shows an edited workaround, and an unticked known error or an unlinked problem takes the banner away.
- **The problem's status is not checked.** The query returns `ps.name AS status` but the filter tests only `is_known_error` and `workaround`, and nothing in Problem Management unticks `is_known_error` when a problem is resolved or closed. So a closed problem still flagged keeps its banner on every linked ticket; the help tells people to untick **Known error** once the permanent fix ships.
- **Where it goes in the file:** directly above the merge banner's doc comment. The PR first put it between that comment and `buildMergeBanner()`, leaving the comment on the wrong function (follow-up `51a80b68d`).

Test: [`tests/ticket-known-error-workaround.php`](Developer-Tests-Tickets#teststicket-known-error-workaroundphp) (10 checks, Chrome, no database).

## Traps

The marked `TRAP:` comments in the file, and the other warnings that cost the most when ignored:

| Around line | Trap |
|---|---|
| 278 | **The thread is rendered newest first** (`loadCorrespondenceThread()` reverses it). So "older messages" are the last ones on the page. `tgGroupOlder()` once folded the newest away. |
| 397 | `assignableAnalysts()` filters only what is **offered**. `analysts` stays complete, because `getDisplayName('owner')` reads it. Filtering the array would blank the name of an owner from another company. |
| 3834 | `loadTicketTasks()` clears `tasksForTicket` **before** the fetch, so a failed fetch cannot leave the previous ticket's tasks for the close warning in `assignStatus()` to count. |
| 9635 | `formatTicketAiResponse()` escapes the **whole** AI answer first, then adds its own markup. The model reads text a customer wrote, so it can be steered into replying with HTML. |
| 8688 | **A new kind of Links pill must put its name in `<span class="pill-text">`.** On a desktop the reading pane's strip is one row (`watchLinksStrip()` / `fitLinksStrip()`, rules in `reading-pane.css`) and only `.pill-text` truncates - a pill without it cannot shrink, so it pushes the rest into the "+N" chip early. The pills sit in `.links-strip-pills`, which is `display: contents` everywhere else, so the phone sheet and the workspace's Links tab still wrap. The "+N" chip is outside that box on purpose: the box's MutationObserver would otherwise fire on every re-fit. Test: `tests/links-strip.php`. |
| 11422 | On a phone, Link to task opens a modal (`openLinkTaskModal()`), not the strip picker, because `mobile.js` has moved the Links strip out of the reading pane. |
| 1943 | `loadEmails()`: **last response wins, not last click.** `loadEmailsToken` drops any response that a newer request has overtaken. |
| 19 | `closeMessagePromise` is module scope and caches the **promise**. Moved inside the status handler, it would refetch on every close. |
| 482 / 645 | `'team'` must be in both grouping whitelists, or a saved Team grouping is silently dropped on reload. |
| 381 | `ticketClassification` defaults to all off. That is the safe direction: an unloaded field is hidden, not drawn empty and saved as null. |
| 2812 | `selectEmail()`: a **negative id** is a ticket with no email, loaded through `loadTicketById(-id)`. |
| 2422 | `displayEmail()` replaces the reading pane's `innerHTML`. Anything that must survive it (the "keep" warning strip) is re-created afterwards, not placed in the page markup. |
| 6808 | `formatFileSize()` returns `'NaN undefined'` for a null size. Callers guard rather than change it. |
| 6799 | A DMS link URL is typed by an analyst: `safeExternalUrl()` must vet it before it becomes an `href`. |
| - | `mobile.js` wraps `window.selectEmail` and `window.selectFolder`. They must stay top-level `function` declarations. A `let`/`const` or a rename breaks the phone layout without an error on desktop. |
| 3190 | `displayEmail()`: **define a control once and choose where it goes while rendering** (PR #211). Moving rendered reading-pane controls into another layout afterwards would quietly lose every control added later. |
| 3190 | `Object.values(propertyFields)` is the classic toolbar's order. A key inserted mid-object moves that field in the reading pane too. |
| 442 | `ticketReadGuard()`: a late response belongs to one **render**, not just one ticket id. Re-opening the same ticket replaces the DOM, and an old read must not write into it. |
| - | `assets/js/ticket-workspace.js` **wraps `window.fetch` for the whole page** to count writes while a workspace is showing. A write that does not use `fetch()` is invisible to it. |

---

## Feature guides

Each page below documents one feature that lives (at least partly) in `inbox.js`.

**The inbox itself**
[The ticket table](Ticket-Table-Developer-Guide) · [The folder pane](Ticket-Folder-Pane-Developer-Guide) · [Just my tickets, or no closed ones](Inbox-Filter-and-My-Tickets-Developer-Guide) · [Ticket views](Ticket-Views-Developer-Guide) · [All companies ticket view](All-Companies-Ticket-View-Developer-Guide) · [Bulk actions](Bulk-Actions-Developer-Guide) · [Snoozing tickets](Snoozing-Tickets-Developer-Guide) · [Collision detection](Collision-Detection-Developer-Guide) · [Recent trail](Recent-Trail-Developer-Guide) · [Search corpus](Search-Corpus-Developer-Guide)

**Reading a ticket**
[The ticket workspace](Ticket-Workspace-Developer-Guide) · [Email rendering and images](Email-Rendering-and-Images) · [Reading long tickets](Reading-Long-Tickets-Developer-Guide) · [Ticket AI reading](Ticket-AI-Reading-Developer-Guide) · [Confidential tickets](Confidential-Tickets-Developer-Guide) · [Ticket categories](Ticket-Categories-Developer-Guide) · [Mandatory fields](Mandatory-Fields-Developer-Guide) · [Case reports](Case-Report-Developer-Guide)

**Writing on a ticket**
[Ticket notes](Ticket-Notes-Developer-Guide) · [Canned responses](Canned-Responses-Developer-Guide) · [Email signatures - developer guide](Email-Signatures-Developer-Guide) · [Email signatures](Email-Signatures) · [Raising tickets for others](Raising-Tickets-for-Others-Developer-Guide) · [Telegram channel](Telegram-Channel-Developer-Guide) · [Knowledge assistant](Knowledge-Assistant-Developer-Guide) · [Time tracking](Time-Tracking-Developer-Guide)

**Changing the shape of tickets**
[Splitting tickets](Splitting-Tickets-Developer-Guide) · [Merging tickets](Merging-Tickets-Developer-Guide)

**Linking a ticket to other things**
[Tasks on a ticket](Tasks-on-Tickets-Developer-Guide) · [Linking equipment to tickets](Linking-Equipment-to-Tickets-Developer-Guide) · [Domains](Domains-Developer-Guide) · [Projects internals 1 - architecture](Projects-Internals-1-Architecture) · [Projects internals 8 - connections, templates and people](Projects-Internals-8-Connections-and-Templates) · [External issue trackers](External-Issue-Trackers-Developer-Guide) · [Approvals and evidence 1 - change approvals](Approvals-and-Evidence-1-Change-Approvals) · [Checklists and SOPs](Checklists-and-SOPs-Developer-Guide) · [Checklists - closure gating](Checklists-Closure-Gating-Review) · [Checklists module house style](Checklists-Module-House-Style)

**Across the app**
[Architecture](Architecture) · [Theming and dark mode](Theming-and-Dark-Mode) · [Notifications](Notifications-Developer-Guide) · [LDAP](LDAP-Developer-Guide) · [Self-service portal](Self-Service-Portal) · [Multi-company CMDB case study](Multi-Tenancy-CMDB-Case-Study) · [Mobile-friendly FreeITSM](Mobile-Friendly) · [Mobile: Tickets](Mobile-Friendly-Tickets) · [Mobile: Knowledge](Mobile-Friendly-Knowledge) · [Mobile-friendly techniques](Mobile-Friendly-Techniques)

**Bugs fixed in inbox.js**
[The folder said 99 and the list showed 96](Folder-Counts-Did-Not-Match-The-List) · [Escaped text could leave its attribute](Escaped-Text-Could-Leave-Its-Attribute) · [Share with Requester reached nobody (#103)](Issue-103-Share-With-Requester-Reached-Nobody) · [Time logged from the right-click menu was two hours out (#116)](Issue-116-Time-Logged-From-The-Right-Click-Menu) · [Workflow notes could never be written (#120)](Issue-120-Workflow-Notes-Could-Never-Be-Written) · [Notes stamped with the server's clock (#126)](Issue-126-Notes-Stamped-With-The-Servers-Clock) · [A new ticket arrived with no status (#79)](Issue-79-Ticket-Status-Not-Set) · [Asset deep link selected nothing (#84)](Issue-84-Asset-Deep-Link-Selected-Nothing)

## Related

- [🛠️ Right-click Attach checklist - Developer Guide](Right-Click-Attach-Checklist-Developer-Guide)
