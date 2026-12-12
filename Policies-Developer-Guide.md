# 📜 Policies - Developer Guide

**Changelog #3481, #3483-#3486** · For using it, see **[LMS - Policies](LMS#policies)** · Design: **[Policies: sign-off and acceptance](Policies-Design)** (stage 1 of 4)

A policy is a kind of LMS course that **is** a Knowledge article: people read it and accept it, and FreeITSM keeps a permanent record of who accepted which version. This page explains how it fits into the LMS without changing it, the rules that make the record trustworthy, and the traps.

---

## 📁 The files

| | File | What it does |
|---|---|---|
| 🗄️ | `database/freeitsm.sql`, `includes/db_verify_schema.php`, `includes/db_verify_indexes.php` (generated) | `lms_courses.policy_article_id`, `policy_version`; the new `lms_policy_acceptances` |
| 🧠 | `includes/lms/policies.php` | **Everything about policies**: create, accept, ask everyone again, the report, who may, which articles qualify |
| 🔌 | `api/lms/policy.php` | One endpoint, gated per action - the learner's view and Accept, the report, CSV, create, ask again, and Knowledge's question |
| 🖥️ | `lms/player.php` → `lms/policy-player.php` | The analyst's player (player.php hands a policy over, as it does a native course) |
| 🖥️ | `self-service/course.php` | The portal's player - an `$isPolicy` branch |
| 📜 | `assets/js/lms-policy-player.js` | The player itself, shared by both |
| 🖥️ | `lms/policy.php` · `assets/js/lms-policy.js` | The policy's page for managers, and the "everyone must accept again" dialog |
| 🖥️ | `lms/index.php` · `assets/js/lms.js` | New → Make → *A policy*; the Policy badge in the list |
| 🔌 | `api/lms/knowledge_articles.php` | `?for=policy` - only the articles that may become a policy |
| 📚 | `assets/js/knowledge.js` | The Policy note on an article; the question after *Save as new version* |
| 🎨 | `assets/css/lms.css` | The player and the page |
| 📄 | `lang/*/lms.php` (`policy.*`, `create_modal.*`, `help.policies_*`), `lang/*/knowledge.php` (`policy.*`), `lms/help.php` §4, `includes/feature_bingo/cards/lms.php` (`lms.policy_accepted`; stage 2: `lms.assign_by_rule`, `lms.manager_reminders`) | Strings in 28 languages, in-app help, Bingo |
| 🧪 | `tests/lms-policies.php` | 38 checks - [Developer Tests](Developer-Tests-System#testslms-policiesphp) |

---

## 1. A course that is an article

```sql
-- A POLICY (content_type = 'policy', Policies-Design): the Knowledge article that IS the
-- course, and the lowest article version whose acceptance still counts. A minor change
-- leaves policy_version alone; "everyone must accept again" raises it to the new version.
`policy_article_id`     INT NULL,
`policy_version`        INT NULL,
```

The course holds **no copy** of the text. The player reads the article live, so there is one policy text, in Knowledge, where it is written, versioned (`knowledge_articles.version`, `knowledge_article_versions`) and reviewed (owner, next review date, reminders).

### Nothing else in the LMS had to change

An acceptance marks the person's `lms_progress` row **completed** - so My Courses, the portal's Training page, the Progress tab, the reminder emails and the AI's `training_due` all treat a policy exactly as a finished course, with no code of their own:

```php
// Not COALESCE(completion_datetime, ...) as the course grader does: accepting again after
// a new version is a new completion, and its date is the one that matters.
$conn->prepare("UPDATE lms_progress SET status = 'completed', completion_datetime = UTC_TIMESTAMP(),
                       attempt_count = attempt_count + 1, last_access = UTC_TIMESTAMP(), updated_datetime = UTC_TIMESTAMP()
                 WHERE id = ?")
```

Assigning is the LMS's own (`lms_course_assignments`: a learning group, a people group, one person, everyone on the portal), and so is **"new people get it too"**: someone added to a group later is reached by `lmsAssignedLearnersSql()` like any learner.

---

## 2. The record

`lms_policy_acceptances` is **append-only** - the app never updates or deletes a row. Accepting again after a new version adds a row; the old one stays, against the version it was for. It has **no foreign keys** on purpose: the evidence must outlive the course, the article and the person, so it also keeps the article's title and the person's name as they were.

| Column | |
|---|---|
| `course_id`, `article_id`, `article_version`, `article_title` | what was accepted |
| `learner_type`, `learner_id`, `learner_name` | who - an analyst or a portal user, as `lms_progress` |
| `accepted_datetime`, `ip_address`, `user_agent` | when and from where |

### You accept the version on your screen

The player sends the version it showed; if the article has moved on since, nothing is recorded:

```php
if ($seenVersion !== (int)$course['article_version']) throw new InvalidArgumentException(t('lms.policy.err_changed'));
```

That is the one thing the record must never say: that somebody accepted text they had not seen.

### Which acceptance counts

```php
$counts = $last && (int)$last['article_version'] >= (int)$course['policy_version'];
$state = $counts ? 'accepted'
    : (lmsIsOverdue($p['deadline'], 'not_started') ? 'overdue' : ($last ? 'again' : 'outstanding'));
```

> **TRAP:** an acceptance counts while its version is **at least `policy_version`** - never compare it with the article's *current* version. A minor change (a typo) moves the article to version 5 while version 4 is still the one in force; comparing with the current version would make everyone overdue the moment anyone fixed a comma. `tests/lms-policies.php` checks exactly this.

---

## 3. Everyone must accept again

`lmsPolicyRequireAgain()`, in one transaction:

1. `policy_version` becomes the article's current version;
2. every `lms_progress` row for the policy that was completed goes back to `not_started`;
3. every assignment gets a deadline *N* days from today (14 from Knowledge; chosen on the policy's page);
4. a `system_logs` row, `lms_policy_reaccept`, with the version and how many people were reset.

**The reminders start again by themselves:** the reminder log's fingerprint includes the due date (`includes/lms_reminders.php`), so a new deadline is a new set of reminders.

**Two ways in:**

- **Knowledge** - after *Save as new version* of a policy article, `kbPolicyVersionQuestion()` asks *Minor change* or *Accept again*. *Minor change* is the cancel button, so closing the question changes nothing.
- **The policy's page** - **Ask again**, with the number of days.

**Who may:** `lmsPolicyMayRequireAgain()` - an LMS manager, or the **owner** of the article. *Where the build differs from the design:* the design said "whoever saves the new version"; anyone who may edit an article could then wipe everyone's acceptance by saving it, so the owner (the person Knowledge already names as responsible) and LMS managers only. Anyone else is told an LMS manager can do it from the policy's page.

---

## 4. Which articles can be a policy - and who can read them

Whoever a policy is assigned to can read its article **whatever Knowledge's permissions say**, as a course's lessons are shown. Two rules keep that from becoming a leak:

**At creation - only an article meant for everyone:**

```php
function lmsPolicyEligibleSql(PDO $conn): string
{
    return lmsSharedOnlySql($conn)
        . (tenancyColumnExists($conn, 'knowledge_articles', 'is_restricted') ? ' AND COALESCE(is_restricted, 0) = 0' : '');
}
```

Shared across companies (the LMS's own rule for course content) and not on an access list. The picker (`api/lms/knowledge_articles.php?for=policy`) and `lmsPolicyCreate()` both use it.

**Per learner - the audience:** an article for *analysts only* is a perfectly good policy for staff, but assigned to *everyone on the portal* it must not be shown to them. `lmsPolicyArticleProblem($course, $learner)` returns `'internal'` for a portal learner when the article's audience is not in `Audience::visibleTo(Audience::CUSTOMER)` - they see "not available" and cannot accept - and the policy's page warns the manager (`portal_blocked`). This is checked per request, not at creation, because the audience can change afterwards. *Found from a screenshot during the build:* the test article said "Audience: Analysts only".

A draft or binned article (`'draft'`, `'archived'`, `'missing'`) can be accepted by nobody; the page says so.

---

## 5. The player

`assets/js/lms-policy-player.js` serves both front doors. Two things it must get right:

```js
const AS = window.LMS_AS ? '&as=' + encodeURIComponent(window.LMS_AS) : '';
const AS_FIRST = window.LMS_AS ? '?as=' + encodeURIComponent(window.LMS_AS) : '';
```

> **TRAP:** every call carries `as=` from `window.LMS_AS`. The analyst app and the portal share one PHP session, so an administrator signed into both is two people; without it, their portal acceptance would be written onto their analyst record.

- **The body** is analyst-written HTML going into another person's page, so it goes through `safeHtmlFragment()` (`assets/js/safe-html.js`), as the portal's Help Centre shows articles - and as plain text if that file did not load.
- **Work starts on `DOMContentLoaded`**: on the portal the script loads before `window.translations`.
- **The portal page takes `?id=`**, not `?course_id=` (`self-service/course.php`).

---

## 6. The policy's page and the CSV

`lmsPolicyReport()` lists everyone the policy reaches - one row per person, the earliest deadline when two routes reach them - with their state for the version in force, overdue first; `lmsPolicyHistory()` is the record, newest first. The CSV:

```php
// TRAP: a name that starts with = + - @ is a formula to Excel - prefix it with '.
$safe = fn($v) => preg_match('/^[=+\-@\t\r]/', (string)$v) ? "'" . $v : $v;
```

---

## 🧪 Testing

`tests/lms-policies.php` (38): which articles qualify (draft, restricted refused; the picker list); accepting (the version on screen, the record, progress completed); a minor change leaving acceptances standing (the TRAP) and *accept again* not (progress, deadline, log, the old row kept); overdue; who may ask again (manager, owner - the control - and nobody else); then over HTTP as an administrator (the learner view, the stale-version refusal, the report, CSV, Knowledge's question) and as a **portal user** (the page, an analysts-only article refused and the manager warned, then accepted once its audience includes the portal - the control; the report refused). ZZ fixtures, removed afterwards.

Checked by hand on prtest through the real screens: New → A policy, the player before and after Accept, the policy's page, the Knowledge note, and *Save as new version* → *Accept again* through `knowledge.js`.

## 7. Stage 2 *(#3483-#3486)*

### Rules: by department, company or location

Three more assignment targets, for **any** course, not only policies. They reach whoever has the department, company or location **now** - worked out live in the reach queries, not by a daily job as the design said, so somebody who moves picks the new one up at once and drops the old.

| `target_type` | Reaches | Stored |
|---|---|---|
| `department` | analysts **and** portal users with that `department`, case and spacing ignored | `target_value` = the name |
| `company` | portal users with `users.tenant_id` | `group_id` = `tenants.id` |
| `location` | portal users with `users.location_id` (behind `recordLocationReady()`) | `group_id` = `asset_locations.id` |

> **TRAP:** `lmsAssignedLearnersSql()` (who does this reach) and `lmsAssignmentReachSql()` (what reaches this person) must say the same for every rule - one drives the manager's lists and the reminders, the other the learner's own access and My Courses.

A department has no row of its own, so its `group_id` is a number made from the name:

```php
$k = crc32(lmsNormDept($department)) & 0x7fffffff;
return $k > 0 ? $k : 1;
```

> **TRAP:** it is there for the unique key `(course_id, target_type, group_id)` - with 0 for every department a course could only ever go to one. It is an identity, never looked up: matching is always on `target_value`.

The target list (`api/lms/assignment_targets.php`) offers only departments, companies and locations people actually have, with how many each reaches - never a typed name. `lmsReadAssignmentTarget()` turns a request into `[type, group_id, target_value]` for both create and edit.

### People who join later

`lms_course_assignments.joiner_days` (14 on a new assignment, blank on old ones) and `lms_assignment_reached` - who each assignment reached and when. `lmsJoinersRecord()`:

- **seeds** an assignment the first time it is looked at: everyone it reaches is recorded with no deadline of their own;
- after that, anyone **new** gets the later of the assignment's deadline and today + `joiner_days`:

```php
$own = (!$first && $a['joiner_days'] !== null && $a['deadline'] !== null)
    ? max(substr((string)$a['deadline'], 0, 10), date('Y-m-d', strtotime('+' . max(1, (int)$a['joiner_days']) . ' days'))) . ' 00:00:00'
    : null;
```

> **TRAP:** the seeding is what stops an upgrade turning every existing learner into a newcomer with a fresh deadline. An assignment whose target changes forgets its record (`lmsJoinersForget()`) and is seeded again - the people it reaches now start together.

Both deadline sources read the personal deadline first - `lmsAssignedLearnersSql()` wraps its union:

```php
COALESCE(ar.deadline, u.deadline) AS deadline, u.assignment_id
```

and `lmsMyCourses()` does the same. It is recorded when an assignment is saved, when a policy page is opened, and (at most every 5 minutes) from My Courses, the Progress tab and the reminder run.

### Telling managers

LMS -> Settings -> Reminders, off by default: `lmsManagerNoticesDue($conn, $days)` groups everyone at least *N* days overdue by their manager - `users.manager_id`, or for an analyst the manager of the portal user with the same email - and course. Sent once per distinct list:

```php
$fp = 'mgr:' . substr(md5(implode(',', $keys)), 0, 20);
```

claimed in `lms_reminders_sent` (`learner_type = 'manager'`) before sending and given back if the send fails, as a learner's reminder is.

### Report Packs, Watchtower, the AI, "What changed?"

- **Report Packs** - `lms.policies` (`includes/report_packs/blocks_lms.php`): one line per policy, or who has not accepted. A snapshot of now, from `lmsPolicyReport()`, so a pack and the policy page cannot disagree. The LMS has no company, so the pack's company does not narrow it.
- **Watchtower** - the Knowledge card's `policy_overdue`, for LMS managers only (null for everyone else, and on any failure).
- **`training_due`** - already read My Courses; its description now names policies.
- **What changed?** - `lmsPolicyDiff()` compares the accepted version (`knowledge_article_versions`) with the current text **paragraph by paragraph** (a longest-common-subsequence over `lmsPolicyParagraphs()`), and only the paragraphs taken out and put in go to LMS AI to be put into words. Offered when LMS AI is set up.

## Traps for the next person

- **`policy_version`, never the article's current version** (§2).
- **Whoever it is assigned to can read the article** - keep `lmsPolicyEligibleSql()` and the per-learner audience check (§4).
- **`as=portal`** on every learner call (§5).
- **Both reach functions, every rule** (§7) - and a department's `group_id` is only a key.
- **Seed before you date joiners** (§7) - or an upgrade makes everyone a newcomer.
- **The record is append-only.** Never update or delete `lms_policy_acceptances` rows from the app; tests clean up their own ZZ rows only.

## Related

- [LMS](LMS) · [LMS Authoring](LMS-Authoring) · [Training for portal users](Training-for-Portal-Users) · [Knowledge](Knowledge) · [Knowledge versions - Developer Guide](Knowledge-Versions-Developer-Guide)
- [Policies: sign-off and acceptance - design](Policies-Design) · [Code traps](Code-Traps)
