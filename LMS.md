# LMS (Learning Management System)

**Folder**: `lms/`
**Colour**: Blue `#2563eb`

A learning platform built into the service desk. Two kinds of course live side by side:

- **Authored courses** — written *in* FreeITSM: lessons in a rich-text editor, quiz questions, a pass mark you set. No external tool needed. See **[LMS Authoring](LMS-Authoring)** and the **[AI Authoring](LMS-AI-Authoring)** deep dive.
- **SCORM courses** — uploaded packages (SCORM 1.1 / 1.2 / 2004) authored in Articulate, Rise, iSpring and the like, played in a sandboxed runtime.

Both are assigned to people, taken, and tracked through the same progress model — so an admin's Progress tab and a learner's My Courses page work identically whichever kind a course is.

**A learner is not necessarily an analyst.** A course can go to a group of analysts, to a group holding analysts and self-service portal users together, to one named person, or to everyone on the portal — and a portal user takes it in the portal, with the same player and the same marking. See **[Training for Portal Users](Training-for-Portal-Users)**.

A course's **kind is a column**, `lms_courses.content_type` (`'native'` | `'scorm'`), and `player.php` dispatches on it. Everything downstream (groups, assignments, progress, the learner drill-down) is shared.

---

## Who can do what — learner vs manager

The LMS is the first module split by the **[Roles](Roles-and-Permissions)** system. There are two distinct things a person can do:

| Role | Needs | Can |
|---|---|---|
| **Learner** | the `lms` module (Layer 1 access) | Take the courses assigned to them, and only those. Lands on **My Courses**. |
| **Manager** | the `lms.manage` capability (a Role, or `is_admin`) | Author, upload, run groups, assign training, and see everyone's progress. Lands on the **admin dashboard**. |

**My Courses** (`lms/my-courses.php`) lists only the courses assigned to the learner (via their groups), each with its own status and a **Start / Resume / Review** button.

This is enforced server-side, not just hidden: the management pages and APIs sit behind `lms.manage`; playback and the learner content APIs are gated to *assigned-to-me-or-manager*. A learner can neither reach the admin screens nor open — or pull the content and answer key of — a course that wasn't assigned to them, by URL or by direct API call. Managers and admins may open any course, which is how **Preview** works. See **[LMS Authoring → The learner/manager split](LMS-Authoring#the-learnermanager-split)**.

---

## Authored courses (`content_type = 'native'`)

A course is **ordered lessons**, each carrying optional **questions**:

- **Lessons** are TinyMCE HTML, exactly as a knowledge article is — including inline images, so a lesson is self-contained. Drag to reorder.
- **Questions** are single-choice, multiple-choice or true/false, each with an explanation shown to the learner afterwards.
- The **pass mark belongs to FreeITSM** (`lms_courses.pass_mark`), not to the package. Score is the percentage of questions correct across the course; the learner is marked *passed* / *failed* against the mark, or simply *completed* if there is no mark.
- **Grading is server-side and authoritative.** The learner's content feed never sends `is_correct`, so the answer key never reaches the browser — closing the hole that makes a SCORM quiz trivially cheatable.

Full detail: **[LMS Authoring](LMS-Authoring)**. The three AI helpers (article → lesson, topic → outline, lesson → quiz): **[LMS AI Authoring](LMS-AI-Authoring)**.

> The database is the source of truth for authored content, so fixing a typo is instant and nobody's progress resets. *"Export as SCORM"* is a possible future feature (generate a package on demand for portability), deliberately **not** the runtime.

## Policies

*(6.5.0 - [design](Policies-Design), [developer guide](Policies-Developer-Guide))*

**Step by step, with screenshots:** [Policies - how to use them (PDF)](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/guides/Policies-Guide.pdf) - making one, rules and newcomers, the record, asking again, managers, reports.

 A **policy** is a Knowledge article people must read and accept - the Acceptable Use Policy, the Information Security Policy - with a permanent record of who accepted which version. The text stays in **Knowledge**, where it is written, versioned and reviewed; the LMS gives it to people, chases them, and keeps the record.

1. Write the policy in Knowledge and **publish** it. It must be meant for everyone: shared across companies and not on an access list - whoever it is assigned to will be able to read it.
2. **LMS → New → Make → A policy**, and choose the article. The title is the article's unless you give another.
3. **Assign** it like any course - a learning group, a people group, one person, or everyone on the portal - with a deadline. People added to the group later get it too.
4. People find it in **My courses** or on the portal, read it, tick **I have read and accept**, and press **Accept**.

![A policy in the player: the article, its version, and the Accept box](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/policy-player.png)

Once accepted, the policy says so - and shows the version and when:

![You accepted version 3 on ...](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/policy-accepted.png)

**The policy's page** - the pencil beside it in the course list - shows everyone it is assigned to: **Accepted**, **Must accept again**, **Not yet** and **Overdue** (overdue first), then **the record**: every acceptance ever made, older versions included, with the time and the address it came from. Nothing on the record is ever changed or removed. **Export** downloads the list as CSV for an auditor.

### When the policy changes

After **Save as new version** in Knowledge, the editor is asked whether it is a **Minor change** - a typo or a link, so every acceptance still stands - or whether everyone must **Accept again**. Accepting again makes the new version the one that counts, asks everyone again with 14 days to do it, and starts the reminders again; what people accepted before stays on the record against the old version. **Ask again** on the policy's page does the same with the number of days you choose. Only an **LMS manager** or the article's **owner** can ask everyone again.

Someone who accepted an older version sees *"This policy has changed since you accepted version 2 - please read it again and accept version 3"*.

### Reaching the right people *(stage 2)*

- **By department, by company, by location** - in **Assign**, *Who for* now also lists the departments, companies and locations people have, each with how many it reaches. It goes to whoever is there **now**: somebody who joins or moves picks it up, somebody who leaves drops it. A department reaches analysts and people on the portal, however the name is written; a company or location reaches people on the portal. This works for any course, not just policies.
- **People who join later get N days** - set on the assignment (14 unless you change it). Somebody reached after it was made gets that many days from when they arrive, instead of a deadline that may have passed. Leave it blank to give them the assignment's deadline. Assignments made before this existed are left blank.
- **Tell their manager** - **LMS → Settings → Reminders**: once somebody is a set number of days overdue (7 unless you change it), their manager gets one email listing the people in their team who are behind - again only when that list changes. The manager is the one named on the person in People; for an analyst, the manager of the portal user with the same email. Off unless you switch it on, and only when reminders are on.
- **What changed?** - somebody asked to accept a new version can press **What changed?** for a short summary of the difference from the version they accepted (when **LMS AI** is set up under LMS → Settings). FreeITSM works out which paragraphs were taken out and put in; the AI only puts that into words.
- **Elsewhere** - Report Packs have **Policy acceptance** and **Who has not accepted** blocks (under LMS), for the monthly report or the slide deck; Watchtower's Knowledge card shows how many people are overdue accepting a policy, to LMS managers; and the AI's *what training do I have to do?* includes policies.

### Good to know

- **You accept the version on your screen.** If the policy changes while somebody is reading it, their Accept is refused and they are shown the new version.
- **Analysts-only articles and the portal.** A policy whose article's audience is *analysts only* works for staff, but people on the portal it is assigned to cannot open it - the policy's page warns you. Change the article's audience in Knowledge, or assign it to analysts only.
- A policy whose article is a draft or in the recycle bin cannot be accepted by anyone until it is published or restored.
- Everything else is the LMS as it is: My courses, the portal's Training page, the **Progress** tab, reminder emails and the AI's *what training do I have to do?* all treat a policy as a course - accepted is completed.

## SCORM courses (`content_type = 'scorm'`)

- Upload a SCORM **ZIP** — the `imsmanifest.xml` is parsed for the SCORM version and launch URL.
- Files extract to `lms/content/<course-id>/`. **Uploads are vetted before extraction** — an allowlist of course file types (never `.php`), zip-slip rejection, and size/ratio caps against zip bombs, plus an `.htaccess` that disables code execution for the whole tree. See **[LMS Authoring → SCORM upload safety](LMS-Authoring#scorm-upload-safety)**.
- **Who can upload** *(6.6.1)*: a package is code that runs inside FreeITSM as whoever opens the course, so uploading one is its own permission, **Upload SCORM packages** (System → Roles) - administrators only unless a role gives it. *Manage the LMS* does not include it. Only upload packages from a source you trust.
- **Course files are not public** *(6.6.1)*: they are served by `lms/play.php` to the signed-in learner the course is for, through a signed address that lasts 24 hours; `lms/content/` itself is closed to the web. Nginx installs need the `/lms/play.php/` block from `deploy/nginx/freeitsm.conf`. Why: [Five security fixes in 6.6.1](Security-Fixes-6-6-1#3-scorm-courses-run-as-freeitsm).
- **Player** (`player.php`): a sandboxed full-viewport iframe with a **dual JavaScript API bridge** — both `window.API` (SCORM 1.x) and `window.API_1484_11` (2004) — so a package finds whichever it looks for. CMI calls bridge to the backend; `cmi.suspend_data` / `cmi.location` persist for **resume**.

## Groups & assignments

- **Learning groups** are groups of analysts (*"Service Desk L1"*, *"Engineers"*), made on the Groups tab here. Membership is many-to-many.
- **People groups** hold analysts and portal users together and are made under **Tickets → Users → Groups**. They are shared with the rest of FreeITSM — the same group can be given a knowledge folder. See **[People Groups](People-Groups)**.
- **Assign a course** with an optional deadline to a learning group, a people group, **everyone on the portal**, or **one named person**. An assignment can be edited afterwards without affecting anybody's progress, since training records hang off the person and the course rather than the assignment.
- **Reminder emails** chase people as a deadline approaches and after it passes. Off until switched on, under **LMS → Settings → Reminders**. See **[Training for Portal Users](Training-for-Portal-Users#reminder-emails)**.

## Progress tracking

Per learner, per course: status (*not started · incomplete · completed · passed · failed*), score (raw/min/max), total time, bookmark, completion date, attempt count. Authored courses write their quiz results as SCORM `cmi.interactions.*` rows, so they populate the admin **Progress** tab and the **Learner Data** drill-down with no separate code path.

The admin dashboard has **four tabs — Courses, Groups, Assignments, Progress**. The Progress tab shows every assigned analyst's completion status with **overdue highlighting**, filterable by **course, group, analyst or status**, and works identically for both kinds of course. A **View** button per learner opens the **Learner Data viewer**: quiz responses with correct/incorrect badges, objectives, scores, suspend data with syntax-highlighted JSON, and every raw CMI element — authored courses populate it too, because they write the same CMI elements.

### The four filters compose

Course, group, analyst and status narrow **different joins**, so they combine rather than override one another — you can ask for one person on one course. Picking an analyst who is not in the selected group correctly returns nothing, rather than one filter quietly winning.

⭐ The **analyst** list is not every analyst in the system: it is built from the same query with the course and group filters applied but *not* the analyst one, so it lists only the people the current selection actually covers, and choosing somebody does not empty the list you chose them from. A selection that later drops out of the list — a course filter that excludes them — is **kept** rather than silently reset, because resetting to *All analysts* would show rows nobody asked for. Added in #1405.

### ⚠️ Demo data fills this tab (#1404)

Before #1404 the LMS demo module created **courses and lessons only** — no learning groups, no assignments, no progress — so on a fresh install the Progress tab, which is where a manager spends their time, came up empty and the feature looked unfinished. `database/demo-data/lms.json` now also creates two groups (*All staff*, *New starters*), assigns a course to each, and records progress covering **every state the screen renders** plus one that is overdue.

That needed `is_demo` on `lms_learning_groups`, `lms_learning_group_members`, `lms_course_assignments` and `lms_progress` — the column the importer stamps so it can clear its own rows on a re-import without touching anybody's real ones. Existing installations get the columns from **Database Verification**.


---

## Asking AI about training

Through [Talk](Talk) or an AI assistant connected through MCP *(after 6.1.0)*: **"What training do I have to do?"** - `training_due` lists your courses that are overdue or due in the next 30 days (or as many as you ask) and not finished yet, overdue first, with how far you are. **"Is anyone in my team behind on training?"** - the same for everyone in your teams, but **only if you manage the LMS** (the `lms.manage` capability or an administrator): seeing someone else's training is the manager's Progress tab, never a learner's. A deadline counts as a whole day, as on My Courses - a course due today is due, not overdue. See [MCP server](MCP-Server).

**For developers:** the learner's list is `lmsTrainingDueFor($conn, $analystId, $days)` - `lmsMyCourses()` (My Courses' own read) filtered to unfinished courses with a deadline in reach. The team list is `lmsTeamTrainingDueFor()`, which returns `null` unless `lmsCanManage()`, and reads `lmsAssignedLearnersSql()` (every assignment route, the earliest deadline winning) for the analysts who share a team (`analyst_teams`) with the caller; overdue is `lmsIsOverdue()` in both, so the AI, My Courses and the Progress tab agree. Both live in `includes/lms_access.php`. Tests: [`tests/mcp-lms-tools.php`](Developer-Tests-Integrations#testsmcp-lms-toolsphp).

## Key tables

| Table | Purpose |
|---|---|
| `lms_courses` | Course metadata — `title`, `content_type` (`native`/`scorm`), `pass_mark`, SCORM `scorm_version` / `launch_url`, `is_active` |
| `lms_lessons` | Ordered lessons of a native course (`body` = TinyMCE HTML) |
| `lms_questions` | Questions on a lesson (`question_type`: `single` / `multiple` / `truefalse`) |
| `lms_answers` | A question's options; `is_correct` is the answer key — **never sent to a learner** |
| `lms_learning_groups` | Learning groups |
| `lms_learning_group_members` | Many-to-many group membership |
| `lms_course_assignments` | Who a course is for, with an optional `deadline`. `target_type` says what `group_id` means: a learning group, a people group, everyone on the portal, or one named person |
| `lms_progress` | Per-learner per-course status, score, bookmark, times. Keyed on `(learner_type, learner_id)` — a learner is an analyst **or** a portal user |
| `lms_reminders_sent` | The fire-once record for reminder emails, so nobody is reminded twice about the same deadline |
| `lms_cmi_data` | Raw CMI key/value pairs (SCORM runtime *and* authored-quiz results) |

> The three authored-content tables cascade: deleting a course removes its lessons, their questions and those questions' answers, so no orphaned answer key is ever left behind.

## Settings

**LMS → Settings** holds the **AI provider** used by the authoring helpers (the `lms_ai` namespace — see [AI Providers](AI-Providers); the key is encrypted at rest). Leave it unconfigured and the editor still works — you just author by hand.

---

## Related pages

- **[Competency tests](LMS-Competency-Tests)** - recruitment and skills tests built from a question bank, sent to candidates by a private link ([developer guide](LMS-Competency-Tests-Developer-Guide))
- **[Training for Portal Users](Training-for-Portal-Users)** — assigning to portal users, what they see, and reminder emails ([developer guide](Training-for-Portal-Users-Developer-Guide))
- **[People Groups](People-Groups)** — groups holding analysts and portal users together ([developer guide](People-Groups-Developer-Guide))
- **[LMS Authoring](LMS-Authoring)** — native courses, the editor, the native player, server-side grading, and the learner/manager split
- **[LMS AI Authoring](LMS-AI-Authoring)** — how the AI turns a knowledge article into a lesson, drafts an outline, and writes quiz questions
- **[Roles & Permissions](Roles-and-Permissions)** — the `lms.manage` capability and how it's granted
- **[AI Providers](AI-Providers)** — the shared provider/config the AI helpers use
- **[Knowledge](Knowledge)** — the article source the AI can turn into a lesson
