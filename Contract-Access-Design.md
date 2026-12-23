# Who can see a contract - design

**Status: PROPOSAL** (23 December 2026) - waiting on answers from @bigtrodat on [#612](https://github.com/edmozley/freeitsm/issues/612). Building starts once the design is agreed.

## The request

> It would be great, if we could limit visibility of contracts to specific Person/Teams/Departments/Groups. One Contract might have a wild mixture who is eligible to see the contract.

## What exists today

- Everyone who has the **Contracts** module, in the contract's **company**, sees every contract in it. There is no per-contract restriction.
- A contract has an **owner** (`contract_owner_id`), but the owner decides nothing about who can see it.
- FreeITSM already has the building blocks the request names:
  - **people** - analysts;
  - **teams** - `analyst_teams`;
  - **departments** - each is a set of teams (`department_teams`);
  - **groups** - directory and single sign-on groups (Microsoft Entra ID and the like) are already mapped onto **teams** (System -> SSO groups, `sso_group_teams`), so "this Entra group" is reachable as a team.
- **Knowledge already does this** for articles and folders: an **access list** of analysts and teams, an administrator floor, and one shared check every read goes through ([Knowledge folders and permissions](Knowledge-Folders-and-Permissions)). This design copies that model rather than inventing a second one.

## Why it is not a small change

A contract is read in **37 places**, not one:
- the list, the contract page and the edit form;
- search, the command palette, the hover preview and recently viewed;
- Talk and MCP (AI);
- Report Packs, the dashboard and renewals;
- the REST API;
- the asset, supplier, purchase order, project, software and lease pages that show linked contracts;
- notifications and documents.

Every one of them must ask the same question, or a restricted contract leaks through the one that forgot. So the heart of the build is one check - `contractVisibilitySql()` for lists, `contractCanRead()` for one contract - that every read path goes through, exactly as Knowledge's `knowledgeVisibilitySql()` / `knowledgeCanRead()`.

## The proposed shape

**On a contract:** a new **Who can see this contract** card.
- **Everyone with Contracts access** - the default, and what every contract is today.
- **Only these people** - pick any mix of **people**, **teams** and **departments** (a department stands for all its teams). Groups come in through their team.

Always able to see a restricted contract, whatever the list says:
- **its owner**;
- **administrators** - so a contract locked to someone who has left can still be found and fixed. Every time an administrator opens a restricted contract they are not on the list, it is recorded in the contract's history.

**What "cannot see" means** - see question 1. The recommendation is: the contract does not exist for that person anywhere. It is missing from lists, search, reports, AI answers, the REST API and linked-record cards, and its documents cannot be opened.

**Notifications** (renewal reminders, notice dates) go only to people who can see the contract.

**The AI rule** (Talk, MCP, Report Pack AI): a restricted contract is filtered out **before** the AI sees it, never after. The AI must not summarise a contract to someone who could not open it.

### Settings

| Setting | Where | Default | Why a setting |
|---|---|---|---|
| Who may restrict a contract | Contracts -> roles: a new permission **Restrict who can see a contract** | Contracts administrators, plus each contract's owner | teams differ on whether owners decide this themselves |
| New contracts start as | Contracts -> Settings: *Everyone with Contracts access* / *Only the person creating it* | Everyone (today's behaviour) | a legal or HR team may want everything closed by default |

Nothing changes for an existing install until someone restricts a contract.

### Stages

1. **The check and every read path**: the table, the two functions, all 37 places, the administrator floor and its history row. Tests prove each read path hides a restricted contract (as Knowledge's do).
2. **The screen**: the card on the contract, the people/team/department picker, a lock icon in the list, the two settings, help and wiki.
3. **The rest**: notifications, the REST API (read and set the access list), Report Packs, AI, and translations.

### Not in this

- Hiding single **fields** of a contract (its value, say) from some people - see question 1.
- Restricting **suppliers** themselves - a supplier stays visible; only its restricted contracts are hidden.
- Portal people - contracts are not on the portal.

## Questions

1. **What should someone who is not on the list see?**
   - a) **Nothing - the contract is hidden everywhere** *(Closest to ITIL: information security management works on need-to-know, and a record you can see exists but cannot open still tells you something)* - **my recommendation**
   - b) The contract's name and dates, with its value, description and documents hidden
2. **"Groups" - do you mean Microsoft Entra ID (or Active Directory) groups?** If so, they already map onto FreeITSM teams (System -> SSO groups), and the access list would name the team. Is that enough, or do you mean another kind of group?
3. **Totals in reports and the dashboard** - should a restricted contract's value count towards totals (total contract value, spend by supplier) for people who cannot see it?
   - a) **No - it is left out of their totals too** - **my recommendation**, because a total that changes when one contract is added tells them it exists and what it is worth
   - b) Yes - the totals stay complete, only the contract itself is hidden

## Decisions

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 23 Dec 2026 | Model | a new model / **copy Knowledge's access list** | Knowledge's | one way of saying "only these people" across FreeITSM; its rules (every axis narrows, one check, administrator floor) already proved | me |
| 23 Dec 2026 | Groups | a new group type / **through teams** | through teams | Entra / SSO groups already map onto teams; a second group model would drift | me (question 2 confirms) |
| 23 Dec 2026 | Administrators always see, with a history row | a setting / **always** | always | someone must be able to find a contract locked to a person who has left; the history row makes it visible when they do | me |
| 23 Dec 2026 | Who may restrict; how new contracts start | fixed / **settings** | settings, defaults as today | teams reasonably differ | me |
