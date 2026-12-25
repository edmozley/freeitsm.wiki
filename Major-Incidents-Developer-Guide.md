# 🚨 Major incidents - Developer Guide

How the [Major incidents](Major-Incidents) module is built: a major incident is a record **on top of a ticket**, run through one service, and **never more visible than its ticket**. Stage 1 shipped as a preview in 7.7.0; the New-Module-Checklist rows were added on 25 Dec 2026. Design and decisions: [Major-Incidents-Design](Major-Incidents-Design). REST: [REST API: Major incidents](REST-API-Major-Incidents).

## 1. Files

| File | What it is |
|---|---|
| `includes/services/major_incidents.php` | `MajorIncidentsService` - every read and write: declare, roles, details, updates, close, get, lists, dashboard, Watchtower, notices |
| `api/major-incidents/incidents.php`, `settings.php` | The screens' endpoints - thin, through the service |
| `major-incidents/{index,dashboard,view,help}.php`, `settings/{index,manifest}.php` | The pages (house layout copied from Purchase orders) |
| `assets/js/major-incidents.js`, `major-incidents-settings.js`, `major-incident-ticket.js` | List / dashboard / record page; settings; the ticket banner and Declare button (loaded by `tickets/index.php`) |
| `assets/css/major-incidents.css`, `--mi-*` tokens in `assets/css/theme.css` | Styles; the module's own light and dark accent set |
| `api/v1/resources/major_incidents.php` | REST API v1 |
| `includes/mcp/tools.php` (`search_major_incidents`, `get_major_incident`) | AI tools for MCP and Talk |
| `includes/report_packs/blocks_major_incidents.php` | Report Pack blocks |
| `includes/feature_bingo/cards/major-incidents.php` | Feature Bingo |
| `database/demo-data/major-incidents.json` | Demo pack (needs Core + Tickets) |
| `lang/*/major-incidents.php` | Strings, 22 locales |
| `cron/major_incident_signals.php` | Stage 6: the signals (job `major_incident_signals`, every 5 minutes while a signal is on) |
| `cron/major_incident_updates.php` | Stage 3: the "update due" bell (job `major_incident_updates`, every 5 minutes while one is active) |
| `api/service-status/get_dashboard.php`, `service-status/index.php` | Stage 3: the link back - the major incident beside its Service Status incident |

## 2. Tables

| Table | Holds |
|---|---|
| `major_incidents` | One per declaration: `ticket_id`, `status` (`active` / `resolved` / `stood_down`), `summary`, `bridge_url`, declared / ended by and when, `stood_down_reason` |
| `major_incident_criteria` | The criteria list (Settings) |
| `major_incident_criteria_met` | The criteria ticked when declaring - **the name is copied**, so retiring or renaming a criterion never rewrites history |
| `major_incident_roles` | The roles list; `is_manager` (exactly one, cannot be removed), `is_required` |
| `major_incident_role_holders` | Who holds which role on which major incident |
| `major_incident_events` | The timeline |
| `major_incident_reviews` | Stage 4: one per major incident - `status` (`open` / `completed`), `owner_analyst_id`, `due_date`, `root_cause_known` (NULL / 1 / 0), `root_cause`, `problem_id`, completed by / when |
| `major_incident_review_answers` | The questions COPIED onto a review when it starts (`question`, `hint`, `question_id` where it came from) and their `answer` |
| `major_incident_review_questions` | The template (Settings -> Review, `Cap::MAJOR_INCIDENTS_REVIEW`); five seeded by Database Verification |
| `major_incident_review_actions` | `review_id` -> `task_id`: the tasks its actions became |
| `major_incident_playbooks` | Stage 5: name, `is_default` (exactly one), `is_active`, on-declare ticks (`on_declare_channel`, `on_declare_status`, `on_declare_priority_id`) and overrides (`update_every_minutes`, `children_on_resolve`, `review_mode`, `review_due_days`; NULL = General's) |
| `major_incident_playbook_stages` | A playbook's stages, ordered; never deleted (switched off) |
| `major_incident_stage_items` | A stage's checklist |
| `major_incident_stage_checks` | What was ticked on a major incident - the item's words COPIED, who, when; UNIQUE (major incident, item) |
| `major_incident_suggestions` | Stage 6: one per suggestion - `signal_type` (`status_outage` / `cmdb_cluster`; TRAP: `SIGNAL` is a reserved word), `status` (`open` / `declared` / `dismissed`), what it is about (`ticket_id`, `status_incident_id`, `cmdb_object_id`, `ticket_count`, `detail`), who decided and which major incident it became |
| `major_incident_comms` | Stage 3: every update sent - `message`, `audiences` (comma separated), `wording` (JSON, own text per audience), `results` (JSON, how each went), `sent_by` |

Stage 3 columns on `major_incidents`: `status_incident_id`, `warroom_channel_id`, `update_every_minutes` (NULL = Settings' default, 0 = none), `last_comms_datetime` (the update clock), `update_due_told_datetime` (the bell, once per due time), `stakeholder_emails` (one per line). On `major_incident_roles`: `gets_update_reminders`. Database Verification sets it ONCE for the role named *Communications lead* (flag `mi_reminder_roles_seeded`), so an administrator who unticks it is never overruled. Until it has run, `MajorIncidentsService::commsReady()` is false and `get()` returns `comms: null` - the card says what to run.

Every table has `is_demo` (Ed: demo data uses `is_demo` columns in new tables).

## 3. The one rule: as visible as its ticket

There is no separate permission to *see* a major incident. Every read goes through the ticket's own access check, so company and department scope come for free and can never drift:

```php
/** The major incident row, if this analyst may see its ticket; not found otherwise. */
private static function loadForActor(PDO $conn, ActorContext $ctx, int $id): array
{
    $st = $conn->prepare("SELECT * FROM major_incidents WHERE id = ?");
    $st->execute([$id]);
    $mi = $st->fetch(PDO::FETCH_ASSOC);
    if (!$mi) throw new ServiceError('not_found', 'not_found', 'Major incident not found.');
    if ($ctx->actorId > 0 && !analystCanAccessTicket($conn, $ctx->actorId, (int)$mi['ticket_id'])) {
        throw new ServiceError('not_found', 'not_found', 'Major incident not found.');
    }
    return $mi;
}
```

Lists use `ticketScopeFilter($conn, $analystId, 't')` on the joined ticket. The places outside the service that need a yes/no use the public `canSee()`:

```php
public static function canSee(PDO $conn, int $analystId, int $id): bool
{
    if ($id <= 0 || !self::ready($conn)) return false;
    $st = $conn->prepare("SELECT ticket_id FROM major_incidents WHERE id = ?");
    $st->execute([$id]);
    $t = $st->fetchColumn();
    return $t !== false && analystCanAccessTicket($conn, $analystId, (int)$t);
}
```

`canSee()` is what gates the recently-viewed trail, the hover preview (`recordPreviewMajorIncident()` in `includes/record_preview.php`) and `entityVisit()` on `view.php`. A missing major incident and an unseen one give the same answer.

**Who may change one:** `canDeclare()` (the `Cap::MAJOR_INCIDENTS_DECLARE` capability) or `canRun()` - that, or holding the manager role on this one. Anyone who can see it may add a timeline update.

## 4. Search, the palette, links, person and asset pages

- **Global Search / command palette** (`api/system/global_search.php`) calls `listFor($conn, $analystId, ['q' => $q], $perType)`, type `major_incident`, group and icon in `assets/js/command-palette.js`. `listFor()` recognises a reference:

```php
// "MI-0007", "mi7" or "7" finds the major incident by its own reference too.
$refId = preg_match('/^(?:mi-?)?0*(\d{1,9})$/i', $q, $rm) ? (int)$rm[1] : 0;
```

- **Linked records / addresses:** `entityLink('major_incident', $id)` -> `major-incidents/view.php?id=`, and `major_incident` is in `entityLinkTypes()`.
- **Person and asset pages** read `involving()` - the count and the rows from the same conditions, so they always agree; rows come back through `listFor(['ids' => ...])` so they are shaped once:

```php
if ($kind === 'person') {
    $cond = 't.user_id = ?';
} elseif ($kind === 'asset') {
    $cond = 'EXISTS (SELECT 1 FROM ticket_assets ta WHERE ta.ticket_id = t.id AND ta.asset_id = ?)';
}
```

  The person page shows a card (`peopleMajorIncidents()` / `pplSectionMajorIncidents()`); the asset page's Tickets tab gets `major_incident` on each ticket row from `api/assets/get_asset_tickets.php` and draws a pill (`.asset-ticket-mi`, `.is-active` solid in the module accent).

## 5. Notifications

Two types in `NotificationsService`: `major_incident.role` (given a role - the manager at declare too, but not when the role was already yours) and `major_incident.ended` (resolved or stood down, to every role holder). One helper; never the actor, and a notice never undoes the change:

```php
foreach (array_unique(array_map('intval', $analystIds)) as $to) {
    if ($to <= 0 || $to === $ctx->actorId || !NotificationsService::typeEnabled($conn, $to, $type)) continue;
    NotificationsService::notify($conn, ['analyst_id' => $to, 'event_type' => $type, 'entity_type' => 'major_incident',
        'entity_id' => $miId, 'entity_ref' => $ref, 'title' => mb_substr($title, 0, 250),
        'body' => $body, 'actor_id' => $ctx->actorId ?: null, 'actor_name' => $ctx->actorName ?: null]);
}
```

> **TRAP (tests):** an unread notice about the same record within the coalesce window is **updated**, not added - so "given a role" followed seconds later by "ended" leaves ONE row whose `event_type` is `major_incident.ended`. `tests/major-incidents.php` reads the role notice before Resolve for that reason.

## 6. Workflows

Four triggers in `workflow/includes/engine.php`: `major_incident.declared`, `.resolved`, `.stood_down` and (stage 3) `.update_sent`, with `major_incident.*` fields (reference, status, summary, bridge_url, manager...; `update_sent` adds `major_incident.update.message` and `.audiences`). The service calls `self::dispatch($conn, $event, $miId, $extra)` after the change and its ticket note; `$extra` is merged into the `major_incident` payload.

> **TRAP:** the workflow engine writes through its **own** connection, so the tests that declare cannot run in a transaction - they make ZZ rows and delete them in `finally`.

## 7. Watchtower

`MajorIncidentsService::watchtowerSummary()` - live now, live with a required (or the manager) role nobody holds, ended in 30 days - read in `includes/watchtower_queries.php`, drawn by `renderMajorIncidents()` in `watchtower/index.php` and mirrored for the browser extension by `wtExtMajorIncidents()`. The card is in the "never narrows to a person or team" list in `includes/watchtower_settings.php`: a live major incident is everybody's.

```php
AND EXISTS (SELECT 1 FROM major_incident_roles r
             WHERE r.is_active = 1 AND (r.is_required = 1 OR r.is_manager = 1)
               AND NOT EXISTS (SELECT 1 FROM major_incident_role_holders h
                                WHERE h.major_incident_id = m.id AND h.role_id = r.id))
```

## 8. Report Packs

`blocks_major_incidents.php`: `mi.kpis`, `mi.trend`, `mi.list`, area `major_incidents` (in `AREAS` in `assets/js/report-packs/designer.js` - a block in an unlisted area never shows). Counted one way: by the **ticket's** company and the reader's departments:

```php
function rpMiScope(PDO $conn, int $analystId, $tenant): array
{
    [$tSql, $tP] = rpTenantClause($conn, $analystId, $tenant, 't.tenant_id');
    require_once __DIR__ . '/../ticket_department_scope.php';
    [$dSql, $dP] = ticketDepartmentScopeSql($conn, $analystId, 't');
    return [' AND t.deleted_datetime IS NULL' . $tSql . $dSql, array_merge($tP, $dP)];
}
```

Time to resolve averages only those **resolved** in the period - a stood-down one was not a real major incident.

## 9. AI tools (MCP and Talk)

`search_major_incidents` and `get_major_incident` read the tables directly through `mcpTicketScopeSql()` (the key's companies and the analyst's departments) and follow the ticket AI rules. Under the block policy a confidential ticket's subject is masked by `ticketAiSubjectSql()`, and the major incident's own summary, meeting link and timeline - written *about* that ticket - stay home too:

```php
$conf = ticketAiExclusionSql($conn, 't') !== '';   // the block policy is on and the column exists
$summary = $conf ? "CASE WHEN t.sensitivity = 'confidential' THEN NULL ELSE m.summary END" : 'm.summary';
```

A word search never matches the hidden parts of a confidential one (a match alone would tell the AI the words are there), and the timeline is fenced with `aiUntrustedWrap(..., 'major incident')` because updates are often pasted from outside.

## 10. REST API

`api/v1/resources/major_incidents.php`, permission group `major_incidents` (read / create / update). Every route is gated FIRST by the key's view of the ticket - a 404, never a 403, so ids cannot be probed - and then every write goes through the service (Declare permission or manager, required roles, http(s) links, one live per ticket = `409 already_major`):

```php
function apiMajorIncidentGate(PDO $conn, array $apiKey, int $id): int {
    $st = $conn->prepare("SELECT ticket_id FROM major_incidents WHERE id = ?");
    $st->execute([$id]);
    $t = $st->fetchColumn();
    if ($t === false || !apiKeyCanAccessTicket($conn, $apiKey, (int)$t)) {
        apiError(404, 'not_found', 'Major incident not found.');
    }
    return (int)$t;
}
```

Routes in `api/v1/lib/routes.php`, the section in `spec.json`, schemas `MajorIncident` / `MajorIncidentRole` / `MajorIncidentCriterion` in `openapi_schemas.php`; `php api/v1/lib/openapi_check.php` passes. Endpoint reference: [REST API: Major incidents](REST-API-Major-Incidents).

## 11. Dark mode: the module's own accent

`includes/module_accent.php` points a module's `--accent` at its own hand-tuned set only if the module is in `MODULE_ACCENT_PREFIX`. Major incidents (`mi`) and Logistics (`lgx`) were missing, so their pages used the header colour as the accent - too dark to read as text in dark mode. Fixed 25 Dec 2026; `tests/module-accent.php` now fails if any `--<x>-accent` set in `theme.css` is unmapped.

## 12a. Stage 2: child tickets

The children are the major incident ticket's **parent / child links** (`ticket_links`, relation `parent`, source = the parent) - the Linking Tickets cascade, built once. `addChildren()` goes through `ticketLinkCreate()` so the same rules apply as on the ticket, plus the analyst's own ticket access:

```php
foreach (array_unique(array_map('intval', $ticketIds)) as $tid) {
    if ($tid <= 0) continue;
    $num = ticketLinkNum($conn, $tid);
    if ($ctx->actorId > 0 && !analystCanAccessTicket($conn, $ctx->actorId, $tid)) { $refused[] = [$num ?: '#' . $tid, 'Ticket not found.']; continue; }
    $r = ticketLinkCreate($conn, $ctx->actorId, (int)$mi['ticket_id'], $tid, 'parent_of');
    if (!empty($r['success'])) $added[] = $num; else $refused[] = [$num, (string)($r['error'] ?? 'Could not link it.')];
}
```

`suggestions()` offers open tickets raised since just before it was declared, not already a child of anything, in the **same company** - shared CMDB objects first, then significant words in the subject:

```php
// The same company - and a NULL company IS the Default one (the link picker's own rule).
$def = (int)getDefaultTenantId($conn);
$tid = $mt['tenant_id'] === null ? $def : (int)$mt['tenant_id'];
$where .= $tid === $def ? ' AND (t.tenant_id IS NULL OR t.tenant_id = ?)' : ' AND t.tenant_id = ?';
```

> **TRAP:** a ticket's `tenant_id` NULL means the Default company. Comparing `t.tenant_id = ?` with the Default id found nothing on a single-company install, and the suggestions were always empty.

`api/major-incidents/incidents.php?action=linkable` uses `ticketLinkableList()` (the link picker's own search) and then drops what the analyst cannot open - `ticketLinkableList()` does not check departments. Settings -> General (`Cap::MAJOR_INCIDENTS_GENERAL`): `mi_children_on_resolve` (`ask` / `always` / `never`, default `ask`) and `mi_children_status_id` (default: the first closed status).

## 12b. Stage 3: communication

**One update, several audiences** - `sendUpdate()`. Each audience is tried on its own, so one failing never stops the others; every result is kept and a failure named on the timeline:

```php
foreach ($audiences as $a) {
    try {
        $results[$a] = self::sendTo($conn, $ctx, $mi, $a, $textFor($a));
    } catch (Throwable $e) {
        $results[$a] = ['error' => $e instanceof ServiceError ? $e->getMessage() : 'It could not be sent.'];
        if (!$e instanceof ServiceError) error_log('major incidents: send to ' . $a . ': ' . $e->getMessage());
    }
}
```

`sendTo()`: `status` -> `ServiceStatusService::saveIncident(['id' => ..., 'comment' => $text, 'is_internal' => false])` (public); `people` -> the stage 2 emails (`emailChildren()`); `stakeholders` -> `mailboxSendSimple()` from the major incident ticket's mailbox with its `[SDREF:...]`, filed with `templateSaveSentEmail()`; `channel` -> `warRoomSend()` as the sender, after `warRoomCanPostChannel()`. `recordComms()` writes the `major_incident_comms` row, the `comms` timeline line, and resets the clock (`last_comms_datetime = now`, `update_due_told_datetime = NULL`).

> **TRAP:** `ServiceStatusService::saveIncident()` begins its OWN transaction, unconditionally. Nothing that calls it (`openStatusIncident()`, `sendTo('status')`, `resolveStatusIncident()`) may run inside one - PDO refuses a second `beginTransaction()`.

**The bell** - `remindDue()`, from `cron/major_incident_updates.php` (job `major_incident_updates`, every 5 minutes, needed only while a major incident is active). A major incident is due when `COALESCE(last_comms_datetime, declared_datetime) + interval <= now`; it is told **once per due time**, claimed by one UPDATE so two runs never tell twice:

```php
$claim = $conn->prepare("UPDATE major_incidents SET update_due_told_datetime = UTC_TIMESTAMP() WHERE id = ? AND (update_due_told_datetime IS NULL OR update_due_told_datetime = ?)");
$claim->execute([$miId, $m['update_due_told_datetime']]);
if ($claim->rowCount() !== 1) continue;
```

The people: the manager and the holders of every role with `gets_update_reminders` - notification type `major_incident.update_due` (on by default), and an `update_due` line on the timeline.

**Service Status, both ways.** `openStatusIncident()` (services, impact, a first PUBLIC message; with no message the opening entry stays internal) or `linkStatusIncident()`; `forStatusIncidents()` gives the Service Status board its link back (only what the analyst may see: Major incidents access and the ticket). `close(..., $resolveStatus)` resolves it into the first status marked resolved, with the resolve note as the public message - a failure goes on the timeline and never stops the Resolve. Service Status access (`analystCanAccessModule(..., 'service-status')`) is checked for every one of these; the War Room ones check `war-room` and `warRoomCanPostChannel()`.

**Who may send:** `canSend()` = `canRun()` (declare permission or the manager) **or** any role on it - the Communications lead must be able to. Links, the interval and the stakeholders stay with `canRun()`.

**Settings** (Settings -> General): `mi_update_every_minutes` (one of `CADENCE_CHOICES` = 0, 15, 30, 45, 60, 90, 120, 240; default 30), `mi_stakeholder_emails` (copied onto each new major incident at declare). Per major incident: `update_every_minutes` (NULL = the default).

**AI:** `get_major_incident` adds when the last update went out and whether the next is overdue, and whether it is on the status page / has a War Room channel - facts, no text.

## 12c. Stage 4: the post-incident review

`close()` starts it after the Resolve - always when `mi_review_mode` is `required` (the default, Q7), when the Resolve tick asked for it when `optional`; never on Stand down. A failure to start never stops the Resolve (`review_not_started` on the timeline). `startReview()` returns the one there is if called again, and copies the template:

```php
$due = self::addWorkingDays(date('Y-m-d'), self::settings($conn)['review_due_days']);
$conn->prepare("INSERT INTO major_incident_reviews (major_incident_id, status, owner_analyst_id, due_date, created_datetime) VALUES (?, 'open', ?, ?, UTC_TIMESTAMP())")
     ->execute([$miId, $ownerId, $due]);
$rid = (int)$conn->lastInsertId();
$ins = $conn->prepare("INSERT INTO major_incident_review_answers (review_id, question_id, question, hint, display_order) VALUES (?, ?, ?, ?, ?)");
$n = 0;
foreach (self::reviewQuestions($conn, true) as $q) $ins->execute([$rid, $q['id'], $q['question'], $q['hint'], $n += 10]);
```

`addWorkingDays()` counts Monday to Friday; bank holidays are not known, so a review due on one is due that day. **Actions** go through `TasksService::saveTask()` with `ticket_id` = the major incident's ticket (Tasks' own rules and company scope apply); **the problem** through `ProblemsService::createProblem()` in the ticket's company, then `linkTicket()`. Both check the module (`analystCanAccessModule(..., 'tasks' / 'problems')`). `completeReview()` refuses until every answer is filled and the root cause is decided (known with text, or not known with its problem), then fires `major_incident.review_completed` with `major_incident.review.due_date`.

Who may write it: `canReview()` = `canRun()` or the review's owner. `review()` (in `get()`) adds the facts drawn from the timeline - declared, resolved, minutes, `comms` + `update_sent` events, `update_due` reminders, child links. `reviewsOutstanding()` feeds the Dashboard tile (`reviews_open`) and Watchtower (`reviews_overdue`, amber); `listFor()` filters `review_open` / `review_overdue` and returns `review_status`, `review_due`, `review_overdue` per row. The AI tool gives the state only (open / overdue / completed, root cause known or not, the number of actions) - the answers are people's words and stay on the page.

## 12d. Stage 5: playbooks

Columns on `major_incidents`: `playbook_id` (NULL = from before playbooks: the default runs it), `stage_id`, `stage_datetime`. `declare()` validates the playbook first (an unknown or retired one is refused before any ticket is made), sets the playbook and its first stage, fires `major_incident.declared` (with the playbook in the payload), then `runOnDeclare()`: the War Room channel (a person only), the Service Status incident (`openStatusIncident()` with no services or message - its opening entry stays internal), the priority (`TicketsService::updateTicket()`), and `major_incident.stage_entered` for the first stage. Each step that fails goes on the timeline as `playbook_step_failed`; none stops the declaration.

**The playbook's settings win** wherever a General setting is read for ONE major incident - `effectiveSettings()`:

```php
public static function effectiveSettings(PDO $conn, array $mi): array
{
    $s = self::settings($conn);
    $p = self::playbooksReady($conn) ? self::playbook($conn, !empty($mi['playbook_id']) ? (int)$mi['playbook_id'] : null) : null;
    if ($p) foreach (self::PLAYBOOK_OVERRIDES as $k) if ($p[$k] !== null) $s[$k] = $p[$k];
    return $s;
}
```

The SQL that must work over many major incidents at once (the "update due" bell, the list) uses `playbookIntervalSql()`: a join to the playbook (`COALESCE(m.playbook_id, the default's id)`) and `COALESCE(m.update_every_minutes, pb.update_every_minutes, ?)`.

> **TRAP:** the interval expression holds ONE `?` (the General default) and `remindDue()` uses it three times - so it binds the default three times, in order. Adding a fourth use means a fourth bind.

**Stages:** `stageFor()` (in `get()` as `stage`) gives the stages in use, the current one with its items and ticks, and `next`. `checkItem()` and `moveToStage()` are for anyone who `canSend()` (a role on it, its manager, the declare permission); `moveToStage()` returns the items left unticked and never refuses because of them. `saveStage()` replaces a checklist from one-item-per-line text, **matching by words**: an unchanged item keeps its id (and so its ticks), a reworded one is a new item.

**Steps are workflows.** Nothing about steps is stored in the playbook tables: a stage's steps are the workflows on `major_incident.stage_entered` with a condition `major_incident.stage.id equals <id>`. `stageSteps()` finds them; `addStageStep()` creates one (active, no actions) for the Workflows editor to finish. `dispatch()` adds `major_incident.playbook {id, name}` and `major_incident.stage {id, name}` to every major incident trigger (`stage_entered` passes the stage it entered, which wins).

**The ITIL starter** is seeded by Database Verification when the table is empty: *Service outage*, four stages with checklists, the War Room channel on declare - and NOT the Service Status incident (what the public reads is a person's decision).

The trigger family `major_incident` is in `WorkflowEngine::TRIGGER_MODULES` (`major-incidents`), so its workflows stop while the module is off - missing since 7.7.0, found by `tests/module-availability.php` on 25 Dec 2026.

## 12e. Stage 6: signals and the reviews block

`scanSignals()` (the cron job) looks for:

- **status_outage** - an open Service Status incident created in the last day with a service at the worst impact level (`severity_order` = the lowest of the active levels), with no major incident linked and no suggestion yet - once per status incident;
- **cmdb_cluster** - `signal_cmdb_count` open tickets naming one CMDB object (`ticket_cmdb_objects`) raised in the last `signal_cmdb_minutes`, none of them a live major incident or its child, and no suggestion for that object in the last day:

```php
$st = $conn->prepare("SELECT tco.cmdb_object_id, COUNT(DISTINCT t.id) AS n, MAX(t.id) AS newest, MAX(o.name) AS name
                        FROM ticket_cmdb_objects tco JOIN tickets t ON t.id = tco.ticket_id
                   LEFT JOIN ticket_statuses ts ON ts.id = t.status_id
                   LEFT JOIN cmdb_objects o ON o.id = tco.cmdb_object_id
                       WHERE t.created_datetime >= UTC_TIMESTAMP() - INTERVAL ? MINUTE AND t.deleted_datetime IS NULL AND COALESCE(ts.is_closed, 0) = 0
                         AND NOT EXISTS (SELECT 1 FROM major_incidents m WHERE m.ticket_id = t.id AND m.status = 'active')
                         AND NOT EXISTS (SELECT 1 FROM ticket_links tl JOIN major_incidents m ON m.ticket_id = tl.source_ticket_id AND m.status = 'active'
                                          WHERE tl.relation_type = 'parent' AND tl.target_ticket_id = t.id)
                    GROUP BY tco.cmdb_object_id HAVING n >= ?");
```

Each new one is written as a suggestion, then - by the signal's mode (`mi_signal_status_outage`, default `suggest`; `mi_signal_cmdb_cluster`, default `off`) - either the bell `major_incident.suggested` (entity `major_incident_suggestion`, linking to the Dashboard) for every active analyst who `canDeclare()`, can open the module and, for a ticket, can see it; or `autoDeclare()` with `ActorContext::system()` and `mi_signal_manager_id` (an outage becomes a new ticket raised in the manager's name). A failed auto-declare falls back to a suggestion and says why in its detail. `saveSettings()` refuses "declare" with no manager - it would never declare.

`declare()` takes `suggestion_id`: the suggestion must be open; its ticket is declared on (a CMDB signal) and its Service Status incident linked inside the transaction (an outage), so `runOnDeclare()` does not open a second one; after the commit the suggestion becomes `declared` with the major incident's id, and the timeline says `from_signal`. `dismissSuggestion()` needs the declare permission. `signalSuggestions()` (the Dashboard, Watchtower's amber `suggested`) and `suggestionForTicket()` (the ticket banner, through `for_ticket`, only to someone who may declare) show what the analyst may see.

> **TRAP:** the stage 2 child-ticket function is already called `suggestions()` - the signal list is `signalSuggestions()`. Re-using the name is a fatal "cannot redeclare".

**The reviews block** - `rpMiReviews()` in `includes/report_packs/blocks_major_incidents.php`, handler `mi.reviews`, toolbox `mi_reviews`: reviews completed in the period, on time (`DATE(completed_datetime) <= due_date`), root cause known, actions raised in the period and still open (their task not closed), and outstanding as the pack is built - over the pack's company and the reader's departments through each review's ticket.

## 12. Tests

| Test | Checks |
|---|---|
| `tests/major-incidents.php` | 90 - declare, roles, resolve / stand down, visibility, search, preview, links, person / asset, Watchtower, notifications, stage 2 children (link, suggestions, one update, resolve together), the endpoints and pages over HTTP |
| `tests/major-incidents-signals.php` | 34 - stage 6: the signal settings, a major outage suggested once (and a lesser level not), the bell to whoever may declare, declaring from a suggestion (the status incident linked, the suggestion closed), the CMDB signal (off, then on: on the newest ticket, its banner), Dismiss, a signal that declares by itself, Watchtower, the reviews Report Pack block, the cron job, HTTP |
| `tests/major-incidents-playbooks.php` | 44 - stage 5: the starter seeded, a playbook with its steps and settings, one default, stages and checklists (ticks kept by words), declaring under it (first stage, Service Status incident, priority, the triggers), its settings winning (interval, the bell, children, review), ticking and moving on, steps as workflows, an older major incident under the default, HTTP |
| `tests/major-incidents-review.php` | 51 - stage 4: settings, working days, started on Resolve (required / optional / not on Stand down), the template copied, who may write it, Complete's rules, actions as tasks on the ticket, the problem linked, outstanding / overdue on the Dashboard, Watchtower, the list and the AI tool, the trigger, HTTP |
| `tests/major-incidents-comms.php` | 67 - stage 3: the interval (settings and per major incident), the due time, who may send, one update to several audiences with own wording (a failure named, the others sent), Service Status open / public updates / link back / resolved with it, the War Room channel, stakeholders, the bell once per due time, the reminded roles, the endpoints, page and cron job |
| `tests/major-incidents-ai-tools.php` | 17 - company scope, the confidential block and allow policies, status |
| `tests/report-packs-major-incidents.php` | 14 - the three blocks on fixed March 2001 data, the toolbox |
| `tests/api-major-incidents.php` | 29 - REST over HTTP: read-only key, no-module key, another company's key |

```bash
FREEITSM_TEST_DATABASE=freeitsm_prtest FREEITSM_TEST_URL=http://localhost/freeitsm-prtest php tests/major-incidents.php
```

## 13. Design decisions

On the [design page](Major-Incidents-Design#decisions), dated: a module on top of a ticket; a capability to declare; suggest-only signals; a playbook designer, not a blank process designer; stage 1 shipped as a preview in 7.7.0; the playbook designer kept as stage 5; stage 2's children as ticket links with Ask by default; stage 3's audiences, the 30-minute default interval, who is reminded and who may send; stage 4's review on every resolved major incident, the copied questions and working days; stage 5's playbooks, steps as workflows and the starter without a public status incident; stage 6's suggest-by-default signals.
