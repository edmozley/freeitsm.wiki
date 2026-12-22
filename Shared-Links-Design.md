# Shared links for everyone - design ([discussion #599](https://github.com/edmozley/freeitsm/discussions/599))

**Status: PROPOSAL** - waiting for the requester's answers to the questions at the end. Building starts once the design is agreed.

---

## The request

[Discussion #599](https://github.com/edmozley/freeitsm/discussions/599) (@citygabor), 20 Dec 2026, proposes a **Favorite Links** module: one place where people manage, organise and share links to the systems they use every day - for IT (server management, cloud consoles, monitoring, backups) and for every other department (HR, Finance, Marketing, Accounting). Suggested features:

1. Personal and shared collections - per department, shareable with other departments or selected people.
2. Categories and sub-categories, icons, descriptions, tags, search and filtering.
3. Permissions - who can view, add, edit or delete; department administrators managing their own collections.
4. A Chrome and Edge extension, like the existing browser extension.
5. Central management - change a link once, everyone gets it.

## What exists today

**System -> Links** ([#591](https://github.com/edmozley/freeitsm/issues/591), [System - Links](System#links-systemlinks-591), [developer guide](App-Launcher-Links-Developer-Guide)) is already the central, shared list for **analysts**: a Links tab in the app launcher with each tool's name, address, an icon from a built-in set and a tile colour, in an order an administrator sets, optionally shown only to some roles, per company. Change a link there and everyone sees the new one.

What it does not do: reach **portal users** (the rest of the organisation), group links, describe or search them, let people keep their own, let anyone but an administrator maintain them, or appear in the browser extension.

## The proposed shape

**Not a new module.** A second module for links would duplicate System -> Links and split the same job in two. Instead, System -> Links grows to cover the request, and the links reach the self-service portal - which is where the rest of the organisation already comes.

### 1. Groups

Links sit in **groups** - *IT Infrastructure*, *Cloud consoles*, *HR systems*, *Finance* - shown as headed sections in the launcher and on the portal, in the order set. One level of groups: enough to organise a few hundred links and still scan them at a glance. Existing links start in an *Ungrouped* section, so nothing moves on upgrade.

### 2. Descriptions and search

Each link can have a **short description** ("iDRAC for the London rack"). Where there are more than a screenful, a **search box** filters by name, description and group. Icons stay the built-in set and colours (see *Not in this*).

### 3. Who sees a link

Each link (or a whole group) has an **audience**:

| Audience | Where it shows | Narrowed by | Default |
|---|---|---|---|
| Analysts | The app launcher's Links tab | Roles (as today) | **Yes** - every existing link |
| Portal | A **Links** page in the portal, and a small band on the portal dashboard | Company, **location** and **department** | |
| Both | Both | Both | |

- Department is chosen from the departments **actually recorded on people**, never typed - so "HR" and "Human Resources" show up as the two different values they are, and can be tidied.
- A portal user sees the portal links for their company, location and department; an administrator sees everything when managing them.
- The portal shows no Links page until the first portal link exists, so nothing changes on upgrade.

### 4. My links

Everyone can keep **their own links** - analysts in the launcher, portal users on the portal Links page - shown first, seen only by them. A setting under System -> Links can switch personal links off (on by default).

### 5. Who maintains them

Administrators manage everything, as today. A group can also have **editors**: named analysts who may add, change and remove that group's links without being administrators - the HR team's own lead looking after *HR systems*. Every change is recorded with who made it.

### 6. The browser extension

The existing browser extension (analysts) gets a **Links** tab: the same links, groups and search as the launcher, opened without going to FreeITSM first. A separate extension for portal users is not proposed - it would be a second product to publish and keep working in the stores; portal users get one Links page they can bookmark.

### What changes for existing installs

Nothing until someone adds a group, a description, a portal link or a personal link. Existing links stay analyst links, ungrouped, with their roles.

## The build, in stages

1. **Groups, descriptions, search, and portal links** - audiences (analysts / portal / both), portal targeting by company, location and department, the portal Links page and dashboard band; mobile; tests and the full write-up.
2. **My links and group editors.**
3. **The Links tab in the browser extension.**

Each stage is useful on its own.

## Not in this

- **Uploaded logos or fetched favicons.** An uploaded image (an SVG especially) is a script risk, and FreeITSM does not call out to third-party sites on its own - so icons stay the built-in set, which already covers servers, storage, network, cloud, security, mail, documents and more.
- **Sub-categories and tags** - one level of groups plus search covers the same need with far less to maintain. Can be revisited if groups prove too coarse.
- **Links to anything but web addresses** - http and https only, opened in a new tab, as System -> Links already enforces.
- **A password store** - links only; a link to the team's password manager is fine.

## Questions

1. **Does targeting portal links by company, location and department cover your departments?** Or do your departments live somewhere else (for example only in Entra ID groups)?
2. **Personal links on the portal** - useful for your staff, or only for IT (analysts)?
3. **The browser extension tab** - important to you, or is the launcher plus the portal Links page enough to start with?

## Decisions

| Date | Decision | Options | Chosen | Why | Who |
|---|---|---|---|---|---|
| 22 Dec 2026 | A new module, or grow System -> Links | **grow System -> Links** / new module | grow | one list of links, one set of rules; a module would duplicate #591 | me |
| 22 Dec 2026 | Where the rest of the organisation sees links | **the self-service portal** / a new area | portal | it is where non-IT staff already come | me |
| 22 Dec 2026 | Categories | sub-categories + tags / **one level of groups + search** | groups + search | easy to scan and maintain | me |
| 22 Dec 2026 | Department targeting | typed text / **chosen from departments in use** | chosen | no typed config; spelling differences become visible | me (house rule) |
| 22 Dec 2026 | Extension for portal users | **no** / a second extension | no - a bookmarkable portal page | a second store product to maintain | me |
| 22 Dec 2026 | Personal links | always / **a setting, on by default** | setting | some organisations will want only managed links | me (house rule: configurable where opinions differ) |
