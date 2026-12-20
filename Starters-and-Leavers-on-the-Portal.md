# 👥 Starters & leavers on the portal *(5.11.0)*

HR staff are usually portal users, not analysts. This gives them a read-only **Starters & leavers** page on the self-service portal: who is joining, moving and leaving, and how far IT has got with each. Asked for by a supporter of the project.

> **Opening** a case from the portal already works: a form in the request catalogue with the **Open a Starters & leavers case** action - see [Starters & leavers](Starters-and-Leavers). This page is the other half: seeing how it is going.

## Switching it on

**System → Self-service portal → Starters & leavers cases**: choose **Only members of chosen People groups** and tick the groups - your HR team's, say - then **Save**.

It is **off** until you do, and there is deliberately **no "Everyone"** (the [organisation chart](Organisation-Chart-on-the-Portal) has one): a leaver's case can be a dismissal, and the portal is where the whole company signs in. People groups come from a directory sync (System → Single sign-on); a group switched off there stops counting at once.

## What HR sees

A **Starters & leavers** tab, only for members of those groups, with two lists:

- **Open** - every open case, soonest date first.
- **Recently done** - cases finished in the last 60 days, latest first.

Each case shows the person, their job title, **starter / mover / leaver**, the first day / move date / last day, **how many steps are done** (with a bar), and **who owns it** - the person to ask.

**Only their own company's cases.** On an install with several companies, an HR member of one company never sees another's; a case with no company belongs to the Default company, the same rule as every list.

**Not shown:** the notes, the kit, the history and cancelled cases - and, unless you choose otherwise below, the individual steps. Those are the IT team's working record; the owner is one click away in Teams or email.

## Which cases, and how much of each *([#590](https://github.com/edmozley/freeitsm/issues/590))*

Two more choices appear under the groups:

| Setting | Choices | Default |
|---|---|---|
| **Which cases they see** | **Every case in their company**, or **Only the cases they raised** - opened from a form they submitted on the portal | Every case in their company |
| **Show each step and whether it is done** | Off: the count (*3 of 5 steps done*). On: each step's name too, marked done or to do | Off |

*Only the cases they raised* suits a team where each HR person looks after their own people, or a large company where everyone seeing every leaver is too much. A case IT opened on the staff side is nobody's on the portal, so it does not show in that mode.

With the steps on, HR see *Create mailbox (done)*, *Issue laptop (to do)* - the step's name and nothing else: never its notes, its team, who it is with or a ticket number. Ticket steps ([#316](Starters-and-Leavers#steps-as-tickets-520)) are listed too, after the task steps, as the count already includes them.

![A case's steps on the portal](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/portal-starters-steps.png)

## Under the hood

| File | What it does |
|---|---|
| `includes/portal_starters.php` | `portalStartersAllowed()` - the one rule: module on, setting `groups`, the person active and in an active chosen group (`directory_group_members` / `directory_groups`); fails closed. `portalStartersCases()` - the reader's company through `PeopleOrgReader::portal()` + `peopleCompanyMatch()`, progress through `StartersService::progressSql()` (tasks and, #316, tickets), a fixed list of columns |
| `api/self-service/starters.php` | GET `?view=open\|done` - asks `portalStartersAllowed()` every time |
| `self-service/starters.php` | The page; draws what the endpoint returns |
| `self-service/includes/header.php` | The tab (`cap` `jml_cases`, module `starters`) |
| `includes/self_service_settings.php` | `self_service_jml_cases` (`off` \| `groups`, `SELF_SERVICE_JML_MODES`) and `self_service_jml_cases_groups`; #590: `self_service_jml_cases_scope` (`all` \| `raised`, `SELF_SERVICE_JML_SCOPES`, default `all`) and `self_service_jml_cases_steps` (`0` \| `1`, default `0`) |
| `api/system/self_service_portal.php`, `system/self-service/index.php` | The setting: refuses any mode but `off` / `groups`, drops group ids that do not exist |

TRAP: the tab, the page and the endpoint all ask `portalStartersAllowed()` - a hidden tab is not a permission; the endpoint is the rule.

**#590 in the code.** "Raised" is one more condition on the same scoped query, so the counts on the tabs follow it too:

```php
$settings = selfServicePortalSettings($conn);
if ($settings['jml_cases_scope'] === 'raised') {
    $scope .= ' AND EXISTS (SELECT 1 FROM form_submissions fs WHERE fs.id = c.form_submission_id AND fs.submitted_by_user_id = ?)';
    $args[] = $userId;
}
```

`submitted_by_user_id` is the portal requester (an analyst's submission sets `submitted_by` instead - separate id spaces), so an analyst-opened case can never match. With the steps on, `portalStartersSteps()` returns `[{name, done}]` per case - the task steps by due date, then the ticket steps (`jml_case_tickets`, trashed tickets left out) - and the endpoint adds `show_steps`. The page draws each with a mark *and* the words done / to do, never colour alone.

**Design decisions (2026-12-20):** the issue first planned a new page and a design document; this page already existed (5.11.0), so #590 became the two choices it was missing, at the same level as the groups (System -> Self-service portal), both defaulting to what the page already did. *Raised* means the portal form, not "created by" - an HR person who is not staff never creates a case on the staff side. Raising a case from the portal was already possible through a catalogue form, so nothing new was needed there.

**Test:** `tests/portal-starters.php` (27 checks, a scratch `zz_portaljml_*` database it drops) - off by default; a member sees their own company's open and recently done cases with progress and owner, never another company's, a cancelled one, an old one or the notes; the Default company's member sees the cases with no company; refused for someone not in the group, a group switched off (beside it switched back on), the module off; the page and the tab; the setting refuses `all` and drops unknown groups. #590: no steps by default; with them on, each step's name and done, in order, and still no notes; every case is the default; *only the cases they raised* shows just the one from their own form, and nothing to someone who raised none; an unknown scope is refused and the two settings save.

---

**See also:** [Starters & leavers](Starters-and-Leavers) · [Self-service portal: what people can do](Self-Service-Portal-Actions) · [Organisation chart on the portal](Organisation-Chart-on-the-Portal)
