# Access services

> **New in 5.19.0 (stage 1 of [the design](Access-Services-Design)).** Requested on [issue #505](https://github.com/edmozley/freeitsm/issues/505).

An **access service** is something people can have access to - "Access to the finance share", "SAP - read only", "Remote access" - with an **owner**, an optional **deputy**, and the **group** whose members have the access.

Approving a catalogue request for an item that gives a service **adds the person who asked to its group**: in Entra ID, or as a task for your team to do by hand. FreeITSM keeps the record of who has which access, since when and why, and compares it with the directory after every import.

**The whole module, step by step:** [The Access module - how to use it (PDF)](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/guides/Access-Module-Guide.pdf), with screenshots - services, a service's page, the portal, access reviews and the auditor's export, privileged access, leavers, access for a limited time, a policy first, the audit trail, Watchtower, People and Report Packs.

**Testing it?** A step-by-step guide with screenshots: [Access services - how to test them (PDF)](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/guides/Access-Services-Test-Guide.pdf).

Nothing changes on upgrade. No group is touched until a catalogue item gives a service, and FreeITSM never writes to Entra ID until an administrator turns on **Directory writes** for the connection.

> **Now in its own module** *(after 6.5.1)*. Access services moved from **Forms -> Settings -> Access services** to the new **Access** module (**Access -> Services**), with nothing lost: the same services, members, history and changes. Old links to the Forms tab forward to it, and anyone who could manage access services still can (see [Who can manage access services](#who-can-manage-access-services)). Giving access from a catalogue item stays in Forms. **Access reviews** came next - see [below](#access-reviews).

---

## Setting up a service

**Access -> Services -> New.**

| Field | |
|---|---|
| **Name**, **Description** | What people will recognise |
| **Owner** | A person or a people group (anyone in the group counts), or *Nobody yet*. Owners need no service desk account - they decide on the portal |
| **Deputy** | A person who stands in for the owner, as a cost centre's deputy does (any time, or only as cover - **Forms -> Settings -> Approvals**) |
| **Groups** | The group(s) whose members have the access, and **how each is changed** |
| **Give it without approval** | Off (default): access only ever follows an approval. On: a catalogue item that asks for no approval gives it as soon as somebody asks |
| **Active** | Off retires the service: history kept, nobody can be given it, no longer compared with the directory |

The owner, deputy and members must belong to the service's company. A service with nobody who could decide shows **Needs an owner** on the list. Only a service that never gave anybody access can be deleted.

### How a group is changed

| | |
|---|---|
| **Entra ID** | FreeITSM adds and removes people itself through Microsoft Graph. Pick the group from those the Entra import brought in |
| **Active Directory** *(after 5.19.0)* | FreeITSM adds and removes people itself in on-premises AD, over LDAPS or StartTLS. Pick the group from those the AD connection imported. **A group synced to Entra is changed here** - Entra refuses to change it - and the sync carries the change to Entra |
| **Workflow** *(after 5.19.0)* | For any other system - Okta, Google Workspace, an in-house script. FreeITSM fires the workflow trigger **Access change approved**; a workflow sends it on (with *Send a webhook*, say) and the other system reports back through the REST API, `POST /access-changes/{id}/result` with `done` or `failed`. Until then the change shows as waiting; with no active workflow on the trigger it fails at once, saying so |
| **By hand** | FreeITSM makes a task for a team - *"Add Ana Silva to SG-Finance-Share"* - and records the change when the task is marked done. Pick the imported group if there is one, so FreeITSM still follows its members, or say in words what people are added to |

A service can have more than one group (an application and its VPN): a person is added to, and taken out of, every one. Switching a group from one way to another later - *By hand* to *Active Directory*, say - changes nothing for the people using the service.

> ⚠️ Entra cannot change a group **synced from on-premises Active Directory**, nor one that can be **assigned roles**. The editor marks both; use **Active Directory** for a synced group (below), and *By hand* for a role-assignable one.

## Turning on Directory writes (administrators, once)

Changing membership needs the Graph application permission `GroupMember.ReadWrite.All`, which can change almost any group in the tenant - so it lives on a **separate app registration used for nothing else**. FreeITSM refuses the sign-in or import app's client id here.

1. In the Microsoft Entra admin centre, create an app registration, add the **application** permission `GroupMember.ReadWrite.All`, press **Grant admin consent**, and add a client secret.
2. **System -> Authentication ->** the Entra connection **-> Directory writes**.
3. Tick **Change group membership for access services**, type the client id and secret, press **Test connection** (signs in and reads the app's permissions; changes nothing), then **Save**.

FreeITSM only ever changes groups chosen on an access service.

## Turning on Active Directory (administrators, once) *(after 5.19.0)*

1. The LDAP connection must be **encrypted** - LDAPS or StartTLS on its *Connection* tab. FreeITSM never sends a membership change in clear text.
2. In Active Directory, give the account FreeITSM writes with **Write Members** on the groups (or the OU that holds them) - delegated, nothing more. It can be the connection's service account, or a separate **write account** so the import's stays read-only.
3. **System -> Authentication ->** the LDAP connection **-> Groups & access**: tick **Import groups** (with a filter if you want only some; empty means every group under the group base DN), tick **Change group membership**, fill in the write account if you use one, and **Save**.
4. Run the connection's import (*Importing people* -> **Run now**). The groups arrive with their members, matched to the people the same connection imported - and the access services are compared with them, as after an Entra import.

![Groups & access on an Active Directory connection](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/505-ad-groups-access.png)

![A group changed in Active Directory, in the access service editor](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/505-ad-method.png)

A person can only be added if the same connection imported them - FreeITSM needs their place in the directory. Anybody else gets a failed change saying so.

**Step by step, with screenshots:** [Access services stage 2 - how to test them (PDF)](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/guides/Access-Services-Stage-2-Test-Guide.pdf) - Active Directory and Workflow.

## Giving access from a catalogue item

In the form designer, **What happens next -> When approved -> Give access to**: choose the service.

- When a request for the item is **approved**, the person who asked is added to the service's groups, with the request on the record.
- **An item that asks for no approval** gives the access at once only when the service has **Give it without approval** ticked (off by default) - for something anyone may have, like a free subscription. Otherwise access only ever follows an approval. If every approval step is skipped by its *Only when*, the request is approved at once and access is given.
- The service is fixed on the request when it is made, like the price.
- A failed add never undoes the approval - see [When a change fails](#when-a-change-fails).

### The access service's owner as an approver

In the item's approval steps, or a chain, **Who decides -> The access service's owner**. The owner (or anyone in the owner group) decides on the portal's **Approvals** page and the deputy stands in, exactly as for [a cost centre's owner](Catalogue-Request-Approvals). Nobody decides their own request. "The manager says they need it, then the owner agrees" is two steps.

### For somebody else *(after 6.8.0, [#572](https://github.com/edmozley/freeitsm/issues/572))*

> 📘 **Walk-through with screenshots:** [Access for someone else, approvers and saved views - how it works (PDF)](https://github.com/edmozley/freeitsm/wiki/guides/Access-For-Someone-Else-And-Approvers.pdf)

Often the person who knows the access is needed is not the person who needs it: a head of department asks for a member of staff, and the board approves. Set the item up like this:

1. **A People question.** On the item's **Questions**, add a **Lookup** question - *Member of staff* - with **Search which records: People**. Tick **Chosen people groups can use this on the portal**, then tick the people group that may ask (*Heads of department*). Mark it **Required**. See [Forms - People on the portal](Forms#people-on-the-portal-after-680-330-572) for what those people can and cannot see.
2. **To.** On **What happens next**, beside **Give access to**, set **To** to *The person chosen in "Member of staff"*. *The person who asks* is the default - today's behaviour.
3. **The approval.** Any steps you like - *The access service's owner*, a named person, a team. A manager step can be **The manager - Of the person the access is for**.

![The item's People question, offered on the portal to one people group](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/572-people-question.png)

![Give access to, and To: the person chosen in the question](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/572-item-to.png)

What happens:

- **When it is asked for**, the person chosen is checked: somebody from another company than the service's, or somebody who has left, is **refused there and then**, with a sentence saying why - not after every approval. Left empty, the request is for the person asking.
- **Nobody decides access for themselves.** Neither the person asking nor the person it is for decides any step - not a manager step, not the owner step, not a named approver (whatever *Exclude the requester* says). If the owner is the person it is for, the deputy decides.
- **The recipient's manager.** If that manager is the person who asked (a head of department asking for one of their own staff), nobody is left to decide the step, so it goes to its fallback, or waits for an administrator - never to the person asking. With nobody else named on the request, it is simply the requester's own manager.
- **Approval gives the access to the person chosen**, not to the one who asked. If they have left by the time it is approved, the access is refused and the service's people are told, as for any failed change.
- **The person it is for is told** on their portal bell once the access is given (not when it is asked for), and **My access** says *requested for you by {name}, request #N*.

![A manager step for the person the access is for](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/572-manager-step.png)

Why it works this way: [Access requested for someone else - Design](Access-Request-For-Someone-Else-Design).

### Access approvers *(after 6.8.0, [#574](https://github.com/edmozley/freeitsm/issues/574))*

The owner looks after a service; the people who **authorise** access to it are often somebody else - a board for a finance application, a data owner for an HR system. Name them on the service: **Details -> Access approvers** - people (from the service's company) or people groups. Then, in any item that gives the service, add an approval step **Who decides -> The access service's approvers**.

- **Any one of them decides**, on the portal's **Approvals** page (they get the tab), seeing the request - who, for whom, which service - and nothing else. They do not get *Services I own*, cannot see the member list and cannot add or remove anyone.
- **Never the person asking, never the person it is for.** If none of the approvers can decide, the service's **deputy** covers; with no deputy, the step's fallback, else it waits for an administrator - it never approves itself.
- Set once on the service, used by every item that gives it - so with [access for somebody else](#for-somebody-else-after-680-572), a head of department asks, the board decides, IT fulfils.

![Access approvers and Changes need an approved request, on a service's Details](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/574-approvers.png)

### Changes need an approved request

Tick it on a service's **Details** (off by default) when even the owner and the service desk should not add people without an approval:

- The owner's **Add** in *Services I own* becomes a request that waits for an access approver (never the owner, never the person). The approver decides it on **My access**. Removals are not held up.
- The service desk's **Add** on the service's page is refused, pointing to the catalogue item. A **full Access administrator** (*Manage everything in Access*) can make an **emergency add**: the reason is required, it goes on the service's **Audit trail** as *Emergency add*, and the owner (owner group, deputy) is told on their portal bell at once.

Why it works this way: [Approve-only approvers and finer permissions - Design](Access-Approvers-And-Permissions-Design). How it is built: [Access services - Developer Guide](Access-Services-Developer-Guide#access-for-somebody-else-after-680-572).

## A service's page

Click a service's name, the people icon or its **Members** count *(after 6.5.1 - it used to be a window over the list)*. The page shows the owner and deputy, the groups and the catalogue items that give the service, then three tabs - **Members** (search it, or show only those being added or removed, or whose change failed), **Changes** and **Who had it before** - with **Edit** and **Delete** at the top. **Edit** opens the **Details** tab - the service's settings, on the page rather than in a window - and **New** on the list opens the same form on a page of its own, landing on the new service's page when saved. It has its own address, so the bell and Watchtower open it directly.

- **Who has it** - since when, why (*Request #1234*, *Added by ...*, or *Found in the directory*), and the state: *Has access*, *Being added*, *Being removed*, *Failed - not added / not removed*.
- **Add** gives somebody the access straight away, recorded as added by you. **Remove** asks why and takes them out of every group; the reason stays with your name.
- **Changes** - every change FreeITSM made or tried to make, with what happened and, when Microsoft refused, its own reply. **Retry** tries a failed one again; **Done** records one as made another way (your name goes on it); **Cancel** drops a waiting or failed one, leaving the access as it was.
- **Who had it before** - removed spells, kept for good: "who had the finance share in March?"

A *By hand* change waits on its task. Marking the task done finishes it; closing it any other way (Cancelled) makes it a **failed** change - never left waiting.

## Compared with the directory

After every Entra import, each service that follows an imported group is compared with its members:

- in the group, but FreeITSM did not add them -> **Found in the directory** (shown, never removed by FreeITSM);
- FreeITSM recorded access, but they are no longer in the group -> **Removed in the directory**.

With two groups, a person has the service only when they are in both. The import's run history gives the counts.

## When a change fails

Never silent. A failed change is:

- a **Failed** row in the service's Changes, with the reason and the directory's own words;
- a **bell** notification to everybody who manages access services and to the analyst who made the change (*Preferences -> Notifications*);
- counted on **Watchtower**'s Workflows card for 24 hours.

Fix the cause, then **Retry**.

## Who can manage access services

Two things: the **Access** module (System -> Modules), and **Manage access services and who has them** (System -> Roles, under **Access**), or the Access umbrella. Choosing a service in *Give access to* is part of designing a form, in the Forms module.

**Narrower permissions** *(after 6.8.0, [#566](https://github.com/edmozley/freeitsm/issues/566))* - for separating duties, four more under **Access** in System -> Roles:

| Permission | Lets you |
|---|---|
| Set up low and medium access services (and see who has them) | create and edit services up to medium; see members, read only |
| Set up access services of every sensitivity, including high (privileged) | the same for high too |
| Add and remove people on low and medium access services | add, remove, change an end date, retry or close a change - up to medium |
| Add and remove people on access services of every sensitivity, including high (privileged) | the same for high too |

*Manage access services and who has them* still means all four, so nothing changes for an existing role. A high service cannot be edited, raised to high or lowered from it without the high *set up* permission - so nobody can lower the bar and then add themselves. **Reviews**, **Leavers** and **Settings** stay with the full permission; the page hides the buttons a person cannot use, and the server refuses them anyway.

**After upgrading,** run **System -> Database Verification** once: every role that had the permission under Forms - or the Forms settings umbrella - is given it under Access, and an analyst or team restricted to a list of modules who manages access services is given the Access module beside Forms. Until then the old permission still works.

**Demo data:** **System -> Demo data -> Access** adds four sample services with members, a failed change and a waiting request. Every demo group is *By hand*, so it never touches a real directory.

## On the portal: My access and Services I own *(after 5.19.0)*

People manage their own access, and owners theirs, without an analyst account.

**My access** lists what the signed-in person has been given, since when and why. **Remove** gives it up the way the service says under **Giving it up** (in the service editor):

| Giving it up | What happens |
|---|---|
| Straight away - no approval | Removed at once (unless *Keep at least* would be broken - then the owner decides) |
| The owner approves *(default)* | Waits for the owner under *Waiting for you* on Services I own |
| Through a catalogue item's approval steps | Opens the catalogue item you chose, with its own steps |

![My access on the portal](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/505-my-access.png)

**Services I own** is for the owner, the deputy, or anyone in the owning people group: each service's members, the requests waiting for them (**Approve** / **Reject**), **Add** a person of the service's company, and **Remove** with a reason.

![Services I own: a request waiting, the members, Add and Remove](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/505-services-i-own.png)

- **Keep at least N** is never broken: a giving-up that would go below it goes to the owner, and the owner cannot remove the members it keeps.
- **When the owner adds or removes someone** (service editor): *it happens straight away* (default), or *the owner's line manager approves first* - the manager sees it under *Waiting for you* on their own My access. An owner with no manager on record is told so.
- The tabs only appear for somebody with access, or who owns a service. Every change goes through the service's groups exactly as an approved request does.

## Access reviews

> *(after 6.5.1 - [design](Access-Module-Design), stage 2.)*

Access piles up: people move teams, change jobs and leave, and nobody takes the access away. An **access review** asks each service's owner, every so often, to go through the people who have it and say **Keep** or **Remove** for each one. Every answer is kept, with who gave it and when - the record an auditor asks for.

**Setting it up.** Run **System -> Database Verification** once, then look at **Access -> Settings -> Reviews**. Nothing happens on upgrade: reviews only start by schedule once you tick *Start reviews by themselves*, so nobody is emailed the day you update. A review started by hand works either way.

**Starting one.**

- **By schedule** (once *Start reviews by themselves* is on) - each service says how often it is reviewed on its **Details** tab (*Review every* 1, 3, 6 or 12 months, or never; 3 by default), or Settings can give every service the same schedule. Once a day FreeITSM starts a review for the services that are due.
- **By hand** - **Access -> Reviews -> Start**: name it, choose all services or some, and a due date. Useful before an audit, or after an incident.

**Who reviews.** The first of these, in the order you set on the Settings page, who can act: the service's **owner**, its **deputy**, the **owning people group**, a **fallback reviewer** you name for each company, and finally the **Access managers** themselves, so a review is never left with nobody. An Access manager can hand a review to someone else (**Reassign**).

**Reviewing.** The reviewer gets an email with a link to the portal's **Services I own -> Reviews** - no analyst account needed. They see everyone with the access, since when and why, with flags:

| Flag | Means |
|---|---|
| *Has left* | The person's account is no longer active |
| *Moved* | Their department or manager changed after they were given the access |
| *Never reviewed* | Nobody has kept or removed them in a review before |
| *Not added by FreeITSM* | They were found in the directory group - FreeITSM did not give them the access |
| *You* | The reviewer's own access - nobody decides on their own; an Access manager does |

**Remove** needs a reason (a reason to **Keep** too, if Settings says so). The access is then taken away the way the service always does it - the directory, a workflow, or a task for your team - or, if Settings says so, it waits for the owner's approval. *Keep at least* still applies: a removal that would leave too few members waits for the owner. A decision cannot be changed once made. A review of a service is only **done** when every person is decided **and** every removal has actually happened.

Each review also says how far its list can be trusted: *checked against the directory* (every group is an Entra ID or Active Directory group, compared after each import), or *FreeITSM's record only* (a By hand or Workflow group - access given in the other system cannot be seen).

**Reminders.** An email when the review opens, a reminder a few days before it is due, then chasing every few days once it is overdue - and, if you switch it on, one email to the reviewer's manager when it is a set number of days late. All of them are in the email log under *Access review*.

**For the auditor.** **Access -> Reviews** shows each review's progress, service by service; **Export** gives a CSV of every decision, the reason, who made it and when, and whether each removal was done.

| Setting (Access -> Settings -> Reviews) | Default |
|---|---|
| Start reviews by themselves | Off - you can still start a review by hand |
| How reviews are scheduled | Each service has its own schedule (or the same for all) |
| Days to complete a review | 14 |
| Reminder before the due date / chase every | 3 days / 7 days |
| Tell the reviewer's manager when overdue | Off (after 7 days when on) |
| Allow a Keep everyone button | Off - when on, a confirm box, and a separate decision is kept for every person |
| When a review removes someone | Straight away - the review is the approval; or through the service's own approval for giving it up |
| Who reviews, and in what order | Owner, deputy, owning group, fallback reviewer, Access managers |
| Fallback reviewer | None (per company) |
| A reason is needed to keep someone | Off (a reason is always needed to remove) |
| Access managers can decide in the Access module | Off |

The page shows what the next daily run would do with the settings you have saved.

**Demo data:** System -> Demo data -> Access includes a finished review from last quarter and an overdue one.

## The audit trail

> *(after 6.5.1)*

Every change to a service itself - its name, owner, deputy, groups, *Giving it up*, *Keep at least*, *Review every*, sensitivity, whether it is active, and creating or deleting it - is recorded with who made it, when, and what it was before. Open the service and its **Audit trail** tab. Changes to **Access -> Settings** are under **History** at the bottom of that page. Who was given or lost the access is, as before, on the **Changes** and **Who had it before** tabs.

The trail names people rather than storing ids, so it still reads after an account is gone, and it outlives a deleted service. Run **System -> Database Verification** once for it to start.

## Privileged access

> *(after 6.5.1 - [design](Access-Module-Design), stage 3)*

Each service has a **Sensitivity** on its Details: **Low**, **Medium** or **High - privileged access** (administrator rights, payroll, anything an auditor asks about first). A privileged service carries a red **Privileged** label. Existing services start at Medium.

**Access -> Settings** has four tabs: *Reviews*, *Privileged access*, *Limited time* and *History* (every change to the settings) - and, like every module's settings, can be shown as one page.

| Setting (Access -> Settings -> Privileged access) | Default |
|---|---|
| A new service starts as | Medium |
| For high sensitivity, a reason is always needed to keep someone | On |
| For high sensitivity, never offer Keep everyone | On |

Watchtower counts people given privileged access in the last 7 days, and the Report Pack block **Privileged access** lists everyone holding it, since when, and when a review last kept them - the privileged access report auditors ask for. FreeITSM records and reviews privileged access; it does not hand out temporary administrator rights or keep passwords - specialist tools do that.

## Leavers still holding access

> *(after 6.5.1)*

**Access -> Leavers** lists everyone whose account is no longer active but who still has access, with each service and since when. **Remove** takes all of it away - each through its service's usual way (the directory, a workflow, or a task for your team) - and each service's **Changes** tab records it, with the reason *Has left*. *Keep at least* does not stop it: a leaver keeping access to keep a shared folder company is exactly what an audit finds.

## Access elsewhere in FreeITSM

> *(after 6.5.1)*

- **Watchtower** has an **Access** card: reviews overdue, removals a review decided that have not happened, changes that failed, leavers still holding access, services nobody owns, and privileged access given this week. It needs the Access module and the permission to manage access services, follows the company switcher, and never names anybody. Watchtower -> Settings can hide it like any card.
- **Report Packs** have an **Access** area with four blocks: *Access summary*, *Access given and removed* over time, *Access reviews* (each review with what it kept and removed) and *Privileged access*. They need the same permission as the Access pages.
- **AI**: an assistant connected over MCP, or Talk, can ask **access_overview** how the reviews are going - counts and review names only, never who has which access. Report Pack Ask AI sees the Access tables' headings and row counts, never their contents.

## Access for a limited time

> *(after 6.5.1 - [design](Access-Module-Design), stage 4)*

A contractor for three months, a project for six weeks: access can end by itself.

- **Access lasts** on a service's Details: *Until removed* (the default), or 30, 90, 180 or 365 days - used whenever someone is given the access without an end date, from a catalogue request for example.
- **Until**, beside **Add** on the Members tab: the date this person's access ends. Each member's **Ends** button changes it, extends it, or takes it away (**No end**).
- On the portal, the owner does the same under **Services I own** - except on a service whose owner changes need the line manager's approval, because extending access is giving more of it.
- The owner is reminded before the access ends (7 days by default), and the person too unless you switch that off - **Access -> Settings -> Limited time**. On the day, the daily run removes the access the way the service always does, and the Changes tab records it. Every change to an end date is in the Audit trail.

## A policy to accept first

> *(after 6.5.1)*

A service's Details can name an LMS policy (**LMS -> Policies**) - acceptable use before remote access, for example. Someone given the access without having accepted the version in force **waits**: nothing changes in any group, the member shows as *Waiting for the policy*, and the policy is assigned to them with its reminders. On the portal, **My access** shows the wait with a link to the policy; the moment they accept it, the access is given the normal way. Removing someone still waiting just closes it. A retired policy holds nothing up.

## How to use it, and a person's access

> *(after 6.5.1)*

- A service's Details can name a Knowledge article - *How to use it*. **My access** on the portal links to it for people who may read it there; an internal article is never linked.
- In **People**, each person's page has an **Access** section: what they have now and what they had, each linked to the service, privileged ones labelled. It needs the Access module and *Manage access services*, and follows the reader's companies.

## Coming next

The design's four stages are built. Later, only if asked: a panel beside a ticket with the requester's access, links to CMDB items, segregation of duties, connectors to other systems - [design](Access-Module-Design).

## See also

- [Access services - Developer Guide](Access-Services-Developer-Guide)
- [Access through directory groups - design (#505)](Access-Services-Design)
- [Catalogue request approvals](Catalogue-Request-Approvals)
- [Importing people and groups from Entra ID](Importing-People-from-Entra-ID)
