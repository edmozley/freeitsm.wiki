# 📜 Policies: sign-off and acceptance - design

**Status: stages 1 and 2 BUILT** (11 December 2026) - see **[Policies - Developer Guide](Policies-Developer-Guide)** and [LMS - Policies](LMS#policies). Stages 3 (exceptions) and 4 (approval) not started. The decisions are recorded [below](#decided-11-december-2026); the questions they answer are at the end.

**Where stage 2 differs:** rules are worked out **live**, not daily - a mover is reached at once; they are ordinary assignment targets, so they work for any course; Watchtower's count is a line on the **Knowledge** card (a policy is an article), not a card of its own; and "new joiners" is a per-assignment setting, *People who join later get N days*.

**Where the build differs:** only an **LMS manager or the article's owner** may ask everyone to accept again (not anyone who saves a new version - an ordinary edit must not wipe everyone's acceptance); questions before accepting (decision 8 / §2) are **not in stage 1**; and an **analysts-only** article is refused to portal learners per request, with a warning on the policy's page - found during the build.

## Decided (11 December 2026)

Taken as recommended when building started - "are you ready to get started or do you need anything from me". Any can be changed.

| # | Question | Decision |
|---|---|---|
| 1 | Where it lives | **A** - a kind of LMS course pointing at a Knowledge article |
| 2 | Accept again on a new version | **A** - asked each time a new version is saved, *Minor change* pre-selected |
| 3 | Accept without opening | **A** - the Accept box is at the foot of the article; no forced scrolling |
| 4 | Rules by department, company or location | **A** - in stage 2, worked out daily |
| 5 | Tell managers | **A** - a setting, off by default (stage 2) |
| 6 | Approval before publishing | **B for now** - not built; stage 4 if someone asks (#466) |
| 7 | Exceptions | **A** - the small version in stage 3, designed for Compliance to take over |

Also from the conversation the same day: **a form at the accept step** (a BYOD-style *"I accept, and here is my device"*) is a possible later addition - a policy may carry a Forms form whose answers go with the acceptance. Not in stage 1.

## The request

11 December 2026, after a conversation about paid products FreeITSM could absorb: policy sign-off - *"everyone must read and accept the Acceptable Use Policy by Friday"*, and a record of who has and who hasn't. The decision so far: **not a module of its own**, but a third kind of LMS course that points at a Knowledge article. Then a list of 20 features from a paid policy-management product (PolicyHub), to see which are worth having - each is weighed [below](#the-20-features-weighed).

## Who it is for

The same person as the planned Compliance module: **an IT manager who has to show a board or an auditor that staff have accepted the policies in force** - the Acceptable Use Policy, the Information Security Policy, BYOD, remote working, password rules. Not a legal or HR department running hundreds of policies across jurisdictions; that is what the paid products are built for, and copying them whole would bury the part that matters.

## What exists today

Nearly all of it.

| Needed | Today |
|---|---|
| Write and keep the policy | **Knowledge**: the editor, folders and permissions, tags, an **owner**, a **next review date** with reminders (5.15.0), **versions** (5.17.0, `knowledge_article_versions`), drafts and Publish, PDF export, search by meaning |
| Give it to the right people with a deadline | **LMS**: assignments to a learning group, a person or everyone on the portal (`lms_course_assignments`: target, deadline), **portal users** as well as analysts, My Courses, reminder emails before and after a deadline |
| See who has done it | LMS **Progress**: per person, overdue highlighted, filtered by course, group or status |
| A test that they understood it | LMS questions and pass marks, marked on the server |
| Managers | People: every person's manager (directory sync or by hand) |

**What is missing is small:** a course that *is* an article rather than holding its own lessons; an **Accept** step that records **which version** was accepted; and what happens when the policy changes.

## The shape

### 1. A policy is a kind of course

**LMS → New → Policy** - beside *Course* and *SCORM package*. `lms_courses.content_type` gains `'policy'`; the course holds **which Knowledge article** it is, and nothing else of its own.

- The **text is the article's**, live: there is one copy of the policy, in Knowledge, where it is written, versioned and reviewed. The course never holds a stale copy.
- The article must be **published**; a draft cannot be given to anyone.
- Knowledge shows a **Policy** badge on the article, with a link to its acceptance (for people who may manage LMS).

### 2. Accepting it

The learner opens it from **My Courses** (analysts) or the **portal** (everyone else), reads the article in the same player as any course, and at the foot:

> ☐ **I have read and accept** *Acceptable Use Policy*, version 4
> **Accept**

The acceptance is a record that is **never edited or deleted**: the person, the course, the article, **the version**, when, and from which address. Optionally, a few **questions** first (decision 8) - the LMS quiz as it is, with a pass mark - for the policies where understanding matters more than a signature.

### 3. When the policy changes

When someone saves a **new version** of an article that is a policy, Knowledge asks one more thing:

- **A minor change** (a typo, a link) - everyone's acceptance stands.
- **Everyone must accept it again** - everyone assigned is asked again, with a new deadline, and the old acceptances stay on record against the old version.

This is the part auditors actually test: not *"did they accept a policy once"*, but *"did they accept the version in force"*.

An **AI helper** for this step, using the Knowledge AI the install already has: *"What changed since the version you accepted?"* - the difference between the two versions is worked out in code, and the AI only puts it in plain words for the person asked to accept again. Optional, and only when Knowledge AI is set up; the policy itself is always the full text.

### 4. Who it goes to

The LMS ways, as they are: a **learning group** (analysts and portal users together), **one person**, or **everyone on the portal**. Two additions:

- **New people get it too.** Someone added to a group later is assigned automatically - a new starter is asked to accept the Acceptable Use Policy without anyone remembering to.
- **By department, company or location** (decision 4) - a rule rather than a list, worked out daily, so a person who moves department picks up that department's policies.

### 5. Chasing, and telling managers

LMS reminder emails already chase the person. New, and off by default: **tell their manager** when someone is overdue by a set number of days - once, with the list of their people who have not accepted.

### 6. Showing it

- **Each policy's page** in LMS: accepted / not yet / overdue / exempt for the version in force, with who and when; earlier versions underneath; **Export** (CSV).
- **A Report Pack block, *Policy acceptance*** - one line per policy, or the outstanding people for one, for the period and company - so it goes in the monthly report to management (feature 14).
- **Watchtower**: overdue acceptances as a count, like overdue training.
- **AI**: the existing `training_due` tool includes policies (*"what do I still have to accept?"*), under the same rules.

### 7. Exceptions (later stage)

Sometimes someone cannot comply - a contractor on their own laptop under a BYOD policy. **Request an exception** on the policy asks its owner, with a reason; granted, it is recorded with **an end date** and shows as *Exempt until ...* instead of *Overdue*. When it ends, the person is asked to accept again. This is the first piece of the Compliance module's *exceptions*, built so Compliance can take it over.

## The 20 features weighed

| # | Feature | Verdict | Why |
|---|---|---|---|
| 1 | Centralised policy library | ✅ **Have it** | Knowledge: a *Policies* folder, permissions, search |
| 2 | Authoring, Word integration | ⚠️ **Partly; .docx upload later** | The editor takes text pasted from Word with its formatting. Uploading a .docx to become an article is a separate, useful job for Knowledge generally - not part of this |
| 3 | Version control, history | ✅ **Have it**, plus **acceptance tied to the version** (§2, §3) | Versions are in 5.17.0; the new part is what a version change means for acceptance |
| 4 | Approval workflows | ❓ **Your call** (question 6) | Real governance value for policies - but @Dr4inder asked in #466 not to add approvals to Knowledge. Only acceptable **for policy articles only**, with ordinary Knowledge left exactly as it is |
| 5 | Categories and metadata | ✅ **Folders and tags are enough** | Jurisdiction, business unit, programme are for multinationals; the IT manager needs a folder and an owner |
| 6 | Targeted distribution | ✅ **Have it**, plus rules and new joiners (§4) | LMS groups, people, everyone; rules by department/company/location are new |
| 7 | Acknowledgement and attestation | 🛠️ **Build - the heart of it** (§2) | |
| 8 | Knowledge assessments | ✅ **Have it** | LMS questions and pass marks, optional per policy |
| 9 | Reminders and escalation | ⚠️ **Reminders have; managers new** (§5) | |
| 10 | Employee policy portal | ✅ **Have it** | My Courses and the portal list what each person must do; policies appear there |
| 11 | Compliance reporting | 🛠️ **Build** (§6) | Per policy, per version, CSV |
| 12 | Audit trail | ⚠️ **Mostly have; acceptances new** | Article versions, who published, Knowledge's audit; acceptances are new, permanent records |
| 13 | Scheduled reviews | ✅ **Have it** | Owner, next review date, reminders (5.15.0) |
| 14 | Management and board reporting | 🛠️ **Build** (§6) | A Report Pack block - so it lands in the slide deck too |
| 15 | Exception management | 🛠️ **Later stage** (§7) | The start of Compliance's exceptions |
| 16 | AI search | ✅ **Have it** | Knowledge search by meaning, the Knowledge assistant |
| 17 | Role-based access | ✅ **Have it** | Knowledge folder permissions; LMS manage permission |
| 18 | Identity and HR integrations | ⚠️ **SSO and directory sync have; SCIM no** | SCIM is a separate, bigger piece for the whole product - not part of this |
| 19 | Multilingual policies | ⏳ **Later** | Articles have one language today. A policy in several languages means language versions of an article - worth it for Knowledge generally, not first |
| 20 | Mobile, on-premises | ✅ **Have it** | The portal works on a phone; FreeITSM is self-hosted |

**So, of the twenty: ten are already in FreeITSM, four are partly there (each with a small addition here), three are this build, two come later, and one - approvals - is your call.** The five PolicyHub's own summary calls most impressive - targeted distribution, attestation, approval workflows, review cycles and compliance reporting - are all covered: two exist, two are this build, and approvals is question 6.

## What changes for existing installs

Nothing until someone makes a policy. Courses, Knowledge, saving a new version of an ordinary article, the portal and reminders all behave exactly as today; the version question (§3) appears only when the article is a policy.

## Settings, and where they live

| Setting | Level | Default |
|---|---|---|
| Re-accept on a new version | Asked when the version is saved | *Minor change* pre-selected - nobody is asked again by accident |
| Questions before accepting, and the pass mark | Per policy | None |
| Deadline for new joiners | Per policy | 14 days after they are added |
| Tell the manager when overdue | LMS → Settings → Reminders | Off; when on, after 7 days |
| Who may manage policies | The existing LMS manage permission | As today |
| Exceptions allowed | Per policy (stage 3) | Off |
| Approval before a new version goes live | Per policy (question 6) | Off |

## Building it, in stages

1. **Policies and acceptance** - the course kind, the Accept step, the permanent record, Knowledge's Policy badge, the version question, the policy page with CSV. Useful on its own.
2. **Reach and reporting** - new joiners, rules by department/company/location, telling managers, the Report Pack block, Watchtower, `training_due`, the "what changed" AI helper.
3. **Exceptions** - request, grant with an end date, *Exempt until*.
4. **Approval before publishing**, for policies only - if you want it (question 6).

## Not included

- A policy library separate from Knowledge.
- Word round-tripping (editing in Word and syncing back). A .docx upload into Knowledge is a separate, smaller idea.
- Legal-department features: jurisdictions, regulatory change feeds, e-signatures that stand in court. Acceptance here is the record an IT auditor asks for, not a qualified electronic signature.
- SCIM provisioning (the whole product's, separately).

## Questions

ITIL 4 touches this in **information security management** (policies, and evidence they are followed), **workforce and talent management** (people knowing what is expected of them) and **knowledge management** (one maintained source).

1. **Where does it live?**
   - **A - a policy is a kind of LMS course pointing at a Knowledge article** (recommended, **Closest to ITIL**: knowledge management wants one maintained source; acceptance is a workforce record).
   - B - a separate Policies module with its own library.
2. **When a policy changes, who decides whether people accept again?**
   - **A - whoever saves the new version, asked each time, *Minor change* pre-selected** (recommended).
   - B - always ask everyone again.
3. **May someone accept without opening it?**
   - **A - the Accept box is at the foot of the article, so it has to be opened; no forced scrolling** (recommended - forced scrolling fails screen readers and keyboards, and proves little).
   - B - require reading time or scrolling to the end.
4. **Rules by department, company or location in stage 2?**
   - **A - yes, worked out daily** (recommended, **Closest to ITIL**: policies follow the role, so a mover picks up the right ones).
   - B - groups and named people only.
5. **Tell managers about overdue acceptances?**
   - **A - yes, as a setting, off by default** (recommended).
   - B - no.
6. **Approval before a new policy version goes live?** (feature 4)
   - **A - yes, optional per policy, for policy articles only; ordinary Knowledge unchanged** (**Closest to ITIL**: information security policies are approved by management before publication).
   - B - no, publishing stays as it is - respecting #466, where it was asked for and withdrawn. **My recommendation: B for now, A if someone asks** - the policy owner and the version record already show who changed what.
7. **Exceptions (stage 3) - build them now, or wait for the Compliance module?**
   - **A - build the small version in stage 3, designed for Compliance to take over** (recommended).
   - B - wait for Compliance.

## Related pages

- [LMS](LMS) · [Training for portal users](Training-for-Portal-Users) · [Knowledge](Knowledge) · [Knowledge versions - Developer Guide](Knowledge-Versions-Developer-Guide) · [Knowledge review reminders - Developer Guide](Knowledge-Review-Reminders-Developer-Guide)
- [Report Packs](Report-Packs) · [People](People) · [Starters and leavers](Starters-and-Leavers)
