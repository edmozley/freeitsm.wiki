# Pull requests

Every pull request contributed to FreeITSM, what happened to it, and where the review is written up.

Each pull request gets one verdict before anything is done with it:

- **Merge** - sound as it is. It goes in under the contributor's name.
- **Merge + fix** - a sound design with a few fixable issues. It goes in under the contributor's name, then my own commits fix what needed fixing - usually the five complete languages, the in-app help, and anything that landed on `main` after the branch was cut.
- **Rewrite** - the idea is right but the code is not safe to apply. I write it myself from their design, credit them as co-author, and close the pull request as complete.

**Why the reviews are written down:** a review page says what was checked, what was changed on top and why, and what a later change must not undo. Read it before changing that code - it is how a fix stays fixed. Bugs found and fixed by a pull request are also listed in [Bugs resolved](Bugs-Resolved); people who made a substantial contribution are credited in **System → Contributors**.

**Want to contribute?** Start with [Contributing](Contributing).

---

## Reviewed

Newest first. "Write-up" is the review page where there is one; otherwise the page that documents what the pull request built.

| Merged | Pull request | What it did | By | Verdict | Write-up |
|---|---|---|---|---|---|
| 25 Dec 2026 | [#619](https://github.com/edmozley/freeitsm/pull/619) | Portal: an opt-in Cards home page - Request a service and Get IT help up front, tickets and requests, a ticket overview ring, status and articles beside them - #604 | @azmix2000 | Merge + fix (Classic unchanged, blocks written once, full width, tokens, dark ink) | [Portal Cards home page - review](PR-619-Portal-Cards-Home-Page-Review) |
| 25 Dec 2026 | [#620](https://github.com/edmozley/freeitsm/pull/620), [#621](https://github.com/edmozley/freeitsm/pull/621), [#622](https://github.com/edmozley/freeitsm/pull/622), [#623](https://github.com/edmozley/freeitsm/pull/623) | Server upload limits fit 50 MB portal recordings; an unknown PO tile key shows nothing, not everything; contract values rounded exactly, range enforced; the PO REST list says when it was cut short | @cyber-nexus-75 | Merge (#620: + fix) | [Upload limits, PO lists, contract rounding - review](PR-620-623-Upload-Limits-PO-Lists-Contract-Rounding-Review) |
| 25 Dec 2026 | [#613](https://github.com/edmozley/freeitsm/pull/613) | Purchase order tiles and lists filtered before paging; no guessed GBP for a blank currency; contract values keep their currency's precision; recording upload cleanup; nginx / IIS / Docker hardening | @cyber-nexus-75 | Merge + fix | [PO filtering, currency and hardening - review](PR-613-PO-Filtering-Currency-Hardening-Review) |
| 23 Dec 2026 | [#609](https://github.com/edmozley/freeitsm/pull/609) | Security hardening: logout crash, lesson HTML sanitised, backup/dump/log files and database/ never served, Docker code no longer writable by the web server, MySQL port on localhost, CI shell-injection pattern | @cyber-nexus-75 | Merge + fix | [Security fixes - review](PR-609-Security-Fixes-Review) |
| 18 Dec 2026 | [#583](https://github.com/edmozley/freeitsm/pull/583) | Reporting: long card titles wrap inside the card | @Dr4inder | Merge | [Checklist badge and report card titles - review](Checklist-Badge-And-Report-Card-Titles-PR-Review#583---long-card-titles-wrap-inside-the-card) |
| 18 Dec 2026 | [#582](https://github.com/edmozley/freeitsm/pull/582) | Checklists: TICKET & TASK instead of BOTH on the template badge, and the badge escaped | @Dr4inder | Merge | [Checklist badge and report card titles - review](Checklist-Badge-And-Report-Card-Titles-PR-Review#582---ticket--task-instead-of-both) |
| 17 Dec 2026 | [#579](https://github.com/edmozley/freeitsm/pull/579) | German: the 587 strings missing in 6.7.0 - German at 100% | @Dr4inder | Merge + fix (multi-line strings back as `\n` escapes) | [German strings - review](German-Missing-Strings-PR-Review) |
| 17 Dec 2026 | [#575](https://github.com/edmozley/freeitsm/pull/575) | Contracts: the sidebar Quick links that only repeated the header | @Dr4inder | Merge | [Contracts Quick links - review](Contracts-Quick-Links-PR-Review) |
| 17 Dec 2026 | [#555](https://github.com/edmozley/freeitsm/pull/555) | Corners and spacing onto the theme tokens, app-wide, and a guard - #544 | @cloudcogsio | Merge + fix (guards skip uploaded courses) | [Corners and spacing - review](Corners-Spacing-Tokens-PR-Review) |
| 12 Dec 2026 | [#550](https://github.com/edmozley/freeitsm/pull/550) | Projects' status colours and corners on theme tokens, and one red, amber and green for RAG (`--warning-accent`) - #544 | @cloudcogsio | Merge + fix | [Projects on theme tokens - review](Projects-Theme-Tokens-PR-Review) |
| Dec 2026 | [#543](https://github.com/edmozley/freeitsm/pull/543) | Record previews open on hover as well - a personal preference, off by default, mouse only (discussion #459) | cloudcogsio | Merge + fix (the Preferences switch test's window was one screen tall; 22 languages) | [Record previews on hover](Record-Preview-Hover-PR-Review) |
| Dec 2026 | [#538](https://github.com/edmozley/freeitsm/pull/538) | Global Search PR 2 of 2 (#536): results page, System → Search switches, home page box, Ctrl-K *See all results*, previews for projects and documents (and the preview Open link fix), `GET /api/v1/search`, MCP `global_search` | cloudcogsio | Merge + fix (confidential tickets left out of an AI's search; panel text size) | [Global Search PR 2](Global-Search-PR-2-Review) |
| Dec 2026 | [#537](https://github.com/edmozley/freeitsm/pull/537) | Global Search PR 1 of 2 (#536): tasks, changes, problems, contracts and projects in the search index, permissions inside the query, documents across companies, staged rebuild, `GlobalSearchService`; Ctrl-K follows Knowledge access lists | cloudcogsio | Merge + fix (company lists only narrow; Knowledge prune; test fixtures) | [Global Search PR 1](Global-Search-PR-1-Review) |
| Dec 2026 | [#532](https://github.com/edmozley/freeitsm/pull/532) | CMDB: the class in a CI's breadcrumb opens the list on that class | Dr4inder | Merge | [CMDB links and breadcrumb](CMDB-Links-and-Breadcrumb-PR-Review) |
| Dec 2026 | [#528](https://github.com/edmozley/freeitsm/pull/528) | Files storage: the S3 follow-ups (plain http:// warning, failed Tests audited, administrators told, real-size check, ListBucket, no alert()) | cloudcogsio | Merge | [Files S3 follow-ups](Files-S3-Follow-Ups-PR-Review) |
| Dec 2026 | [#527](https://github.com/edmozley/freeitsm/pull/527) | Branding: Welcome text on the home page, and four designer preview fixes (#458) | cloudcogsio | Merge | [Subtask IDs and welcome text](Subtask-IDs-and-Welcome-Text-PR-Review) |
| Dec 2026 | [#526](https://github.com/edmozley/freeitsm/pull/526) | Tasks: each subtask's ID in the task window (#489) | cloudcogsio | Merge | [Subtask IDs and welcome text](Subtask-IDs-and-Welcome-Text-PR-Review) |
| Dec 2026 | [#522](https://github.com/edmozley/freeitsm/pull/522) | CMDB: web addresses in a text property are links; a pencil edits them | Dr4inder | Merge | [CMDB links and breadcrumb](CMDB-Links-and-Breadcrumb-PR-Review) |
| Dec 2026 | [#520](https://github.com/edmozley/freeitsm/pull/520) | Assets: the Devices tab loads again; CPU speed and memory in GHz and GB | Dr4inder | Merge (+ guard in CI) | [Asset inventory and Devices tab](Asset-Inventory-and-Devices-Tab-PR-Review) |
| Dec 2026 | [#519](https://github.com/edmozley/freeitsm/pull/519) | Asset inventory: real hardware only, one program per name, runtimes as components | Dr4inder | Merge + fix (-AllDevices) | [Asset inventory and Devices tab](Asset-Inventory-and-Devices-Tab-PR-Review) |
| Dec 2026 | [#518](https://github.com/edmozley/freeitsm/pull/518) | A long outbound subject keeps the ticket reference | mokshupadhyay | Merge | [Known error and long subject](Tickets-Known-Error-and-Long-Subject-PR-Review) |
| Dec 2026 | [#517](https://github.com/edmozley/freeitsm/pull/517) | Knowledge: tags in the recycle bin | Dr4inder | Merge + fix (service layer, no eval() in the test) | [Knowledge recycle bin tags](Knowledge-Recycle-Tags-PR-Review) |
| Dec 2026 | [#516](https://github.com/edmozley/freeitsm/pull/516) | Zabbix: later alerts go to the problem's ticket, even closed or merged | Dr4inder | Merge | [Zabbix after close](Zabbix-After-Close-PR-Review) |
| Dec 2026 | [#515](https://github.com/edmozley/freeitsm/pull/515) | Tickets: a linked known error's workaround above the conversation | Dr4inder | Merge + fix (comment order) | [Known error and long subject](Tickets-Known-Error-and-Long-Subject-PR-Review) |
| Dec 2026 | [#511](https://github.com/edmozley/freeitsm/pull/511) | Changes: announce a change's outage on Service Status | Dr4inder | Merge + fix (help sentence, button labels) | [Change announcements](Change-Service-Status-Announcements-PR-Review) |
| Dec 2026 | [#500](https://github.com/edmozley/freeitsm/pull/500) | German: the 77 Tasks strings added since 5.13.0 | Dr4inder | Merge | [Knowledge and Tasks follow-ups](Knowledge-and-Tasks-Follow-ups-PR-Review) |
| Dec 2026 | [#499](https://github.com/edmozley/freeitsm/pull/499) | Forms settings: the approval questions read as headings, not click targets | Dr4inder | Closed - the cause fixed instead | [Knowledge and Tasks follow-ups](Knowledge-and-Tasks-Follow-ups-PR-Review) |
| Dec 2026 | [#498](https://github.com/edmozley/freeitsm/pull/498) | Tasks: the sidebar toggles fit the sidebar in every language | Dr4inder | Merge | [Knowledge and Tasks follow-ups](Knowledge-and-Tasks-Follow-ups-PR-Review) |
| Dec 2026 | [#494](https://github.com/edmozley/freeitsm/pull/494) | Knowledge: focus returns after a dialog, one Esc handler, the Delete label | Dr4inder | Merge, with fixes | [Knowledge and Tasks follow-ups](Knowledge-and-Tasks-Follow-ups-PR-Review) |
| Dec 2026 | [#488](https://github.com/edmozley/freeitsm/pull/488) | Files: Make available offline - with S3 storage, chosen files and folders keep a copy on the server, made by a background job within a limit | cloudcogsio | Merge, with fixes | [Files offline copies](Files-Offline-PR-Review) |
| Dec 2026 | [#492](https://github.com/edmozley/freeitsm/pull/492) | Knowledge: an empty folder can be deleted while its recycled articles keep their folder and permissions; restoring one brings the folder back | Dr4inder | Merge, with fixes | [Knowledge batch](Knowledge-Batch-PR-Review) |
| Dec 2026 | [#471](https://github.com/edmozley/freeitsm/pull/471) | Knowledge: the folder panel can be resized by dragging or with the arrow keys | Dr4inder | Merge, with fixes | [Knowledge batch](Knowledge-Batch-PR-Review) |
| Dec 2026 | [#491](https://github.com/edmozley/freeitsm/pull/491) | Knowledge: Delete on an article's right-click menu | Dr4inder | Merge | [Knowledge batch](Knowledge-Batch-PR-Review) |
| Dec 2026 | [#485](https://github.com/edmozley/freeitsm/pull/485) | Knowledge: Esc closes the dialogs (#476) | Dr4inder | Merge | [Knowledge batch](Knowledge-Batch-PR-Review) |
| Dec 2026 | [#484](https://github.com/edmozley/freeitsm/pull/484) | Knowledge: searching while an article is open shows the results (#475) | Dr4inder | Merge | [Knowledge batch](Knowledge-Batch-PR-Review) |
| Dec 2026 | [#483](https://github.com/edmozley/freeitsm/pull/483) | Knowledge: leaving Tree reloads the list; Details shows a folder's count by its name (#473) | Dr4inder | Merge, with fixes | [Knowledge batch](Knowledge-Batch-PR-Review) |
| Dec 2026 | [#482](https://github.com/edmozley/freeitsm/pull/482) | Knowledge: folder counts include their subfolders (#472) | Dr4inder | Merge, with fixes | [Knowledge batch](Knowledge-Batch-PR-Review) |
| Dec 2026 | [#461](https://github.com/edmozley/freeitsm/pull/461) | Knowledge: the tree keeps its scroll and shows the folder you pick in the sidebar | Dr4inder | Merge, with fixes | [Knowledge batch](Knowledge-Batch-PR-Review) |
| Dec 2026 | [#462](https://github.com/edmozley/freeitsm/pull/462) | Knowledge: checkboxes stay in step with the selection | Dr4inder | Merge | [Knowledge batch](Knowledge-Batch-PR-Review) |
| Dec 2026 | [#457](https://github.com/edmozley/freeitsm/pull/457) | REST API: a task's history - GET /tasks/{id}/history (#438) | cloudcogsio | Merge | [Bell and task history](Bell-and-Task-History-PR-Review) |
| Dec 2026 | [#455](https://github.com/edmozley/freeitsm/pull/455) | Notification bell: stays open while you clear, with a jump to the end of a long list (#439) | cloudcogsio | Merge, then polish | [Bell and task history](Bell-and-Task-History-PR-Review) |
| Nov 2026 | [#350](https://github.com/edmozley/freeitsm/pull/350) | Docker: every folder FreeITSM stores files in on a volume, so a rebuild no longer deletes them | vsc55 | Merge, with fixes | [Docker volumes](Docker-Volumes-PR-Review) |
| Nov 2026 | [#349](https://github.com/edmozley/freeitsm/pull/349) | The catalogue card - a picture, a short description and a price; Your requests lists every request; the requester can cancel one awaiting approval (slice 1 of #348) | vsc55 | Merge, with fixes | [Catalogue card](Catalogue-Card-PR-Review) |
| Nov 2026 | [#352](https://github.com/edmozley/freeitsm/pull/352) | Microsoft 365 in System → Integrations: Entra ID and Intune together, Intune set up there in two halves | vsc55 | Merge, with fixes | [Microsoft 365 in Integrations](Microsoft-365-Integrations-PR-Review) |
| Nov 2026 | [#351](https://github.com/edmozley/freeitsm/pull/351) | Hyper-V Cluster Shared Volumes on Assets → Servers, and an alert when a collector stops | Dr4inder | Merge, with fixes | [Cluster Shared Volumes](Hyper-V-Cluster-Shared-Volumes-PR-Review) |
| Nov 2026 | [#347](https://github.com/edmozley/freeitsm/pull/347) | The System cards by topic, with a heading per group, or A-Z | vsc55 | Merge, with fixes | [System cards by topic](System-Cards-By-Topic-PR-Review) |
| Nov 2026 | [#345](https://github.com/edmozley/freeitsm/pull/345) | Run now on Background jobs, and who ran what for the audit | vsc55 | Merge, with fixes | [Run now](Background-Jobs-Run-Now-PR-Review) |
| Nov 2026 | [#344](https://github.com/edmozley/freeitsm/pull/344) | The Intune device and software syncs run on their own, as scheduled jobs | vsc55 | Merge, with fixes | [Intune scheduled syncs](Intune-Scheduled-Syncs-PR-Review) |
| Nov 2026 | [#340](https://github.com/edmozley/freeitsm/pull/340) | Group the asset list by type | vsc55 | Merge, with fixes | [Asset list by type](Assets-Group-By-Type-PR-Review) |
| Nov 2026 | [#339](https://github.com/edmozley/freeitsm/pull/339) | Intune gives each asset a type from what its device is | vsc55 | Merge, with fixes | [Intune asset types](Intune-Asset-Type-PR-Review) |
| Nov 2026 | [#338](https://github.com/edmozley/freeitsm/pull/338) | Every primary user an Intune device has had, assets that follow it, and the ones whose Intune user differs | vsc55 | Merge, with fixes | [Intune primary user history](Intune-User-History-PR-Review) |
| Nov 2026 | [#264](https://github.com/edmozley/freeitsm/pull/264) | Directory sources and Imported people | vsc55 | Merge, with fixes | [Directory sources and Imported people](Directory-Maintenance-PR-Review) |
| Nov 2026 | [#331](https://github.com/edmozley/freeitsm/pull/331) | Priorities and SLA calendars per company | nebev | Merge, with fixes | [Per-company SLAs](Per-Company-SLAs-PR-Review) |
| Nov 2026 | [#334](https://github.com/edmozley/freeitsm/pull/334) | Assets reach their Intune primary user after an Entra import too | vsc55 | Merge, one small fix | [Intune after an Entra import](Intune-After-Entra-Import-PR-Review) |
| Nov 2026 | [#300](https://github.com/edmozley/freeitsm/pull/300) | Software inventory columns say what they count - Installations and Licence seats | Dr4inder | Merge + fix | [Software count columns](Software-Count-Columns-PR-Review) |
| Nov 2026 | [#299](https://github.com/edmozley/freeitsm/pull/299) | Preference templates can include the two preferences they left out | Dr4inder | Merge + fix | [Preference template coverage](Preference-Template-Coverage-PR-Review) |
| Nov 2026 | [#297](https://github.com/edmozley/freeitsm/pull/297) | CMDB relationships name both ends, so they read correctly in every language | Dr4inder | Merge + fix | [CMDB relationship wording](CMDB-Relationship-Wording-PR-Review) |
| Nov 2026 | [#295](https://github.com/edmozley/freeitsm/pull/295) | Hyper-V VMs report their guest OS | Dr4inder | Merge + fix | [Hyper-V guest OS](HyperV-Guest-OS-PR-Review) |
| Nov 2026 | [#291](https://github.com/edmozley/freeitsm/pull/291) | System → Maintenance, the home for tools that find data left behind | vsc55 | Merge + fix | [System Maintenance](System-Maintenance-PR-Review) |
| Nov 2026 | [#290](https://github.com/edmozley/freeitsm/pull/290) | Impact and Risk impact told apart on a change | Dr4inder | Merge + fix | [Change impact wording](Change-Impact-Wording-PR-Review) |
| Nov 2026 | [#289](https://github.com/edmozley/freeitsm/pull/289) | Back from a full-screen ticket keeps your layout and your draft | Dr4inder | Merge + fix | [Back from a full-screen ticket](Ticket-Back-Full-Screen-PR-Review) |
| Nov 2026 | [#265](https://github.com/edmozley/freeitsm/pull/265) | Organisation chart follow-up - everybody under a manager counted | vsc55 | Merge | [Organisation chart](Organisation-Chart-PR-Review) |
| Nov 2026 | [#258](https://github.com/edmozley/freeitsm/pull/258) | Change risk matrix cells line up with their headings | Dr4inder | Merge (cherry-picked) | - |
| Nov 2026 | [#256](https://github.com/edmozley/freeitsm/pull/256) | German says "Bearbeiter" for the ticket owner | Dr4inder | Merge | - |
| Nov 2026 | [#255](https://github.com/edmozley/freeitsm/pull/255) | Knowledge article previews decode HTML codes | Dr4inder | Merge | [Article previews showed HTML codes](Issue-255-Article-Previews-Showed-HTML-Codes) |
| Nov 2026 | [#253](https://github.com/edmozley/freeitsm/pull/253) | Knowledge links can pick an internal article | Dr4inder | Merge | [Knowledge](Knowledge) |
| Nov 2026 | [#252](https://github.com/edmozley/freeitsm/pull/252) | Links to Knowledge articles open in all four layouts | Dr4inder | Merge, review kept the folder move narrow | [A link to a Knowledge article did not open](Issue-252-Article-Links-Did-Not-Open) |
| Nov 2026 | [#251](https://github.com/edmozley/freeitsm/pull/251) | Clicking a folder while reading an article shows the folder | Dr4inder | Merge (cherry-picked) | [Clicking a folder left the open article on screen](Issue-250-Folder-Click-Left-Article-Open) |
| Nov 2026 | [#247](https://github.com/edmozley/freeitsm/pull/247) | Empty Procedures fold with the other Work sections | Dr4inder | Merge, one small fix | [Empty Procedures fold](Procedures-Fold-PR-Review) |
| Nov 2026 | [#242](https://github.com/edmozley/freeitsm/pull/242) | People: an organisation chart from the reporting lines | vsc55 | Merge (cherry-picked), small fixes | [Organisation chart](Organisation-Chart-PR-Review) |
| Nov 2026 | [#237](https://github.com/edmozley/freeitsm/pull/237)-[#240](https://github.com/edmozley/freeitsm/pull/240) | Entra follow-ups: directory groups, protected imported people, automatic import, the script in cron/ | vsc55 | Merge, small fixes | [Entra follow-ups](Entra-Follow-Ups-PR-Review) |
| Nov 2026 | [#236](https://github.com/edmozley/freeitsm/pull/236) | An unheld asset goes to its Intune primary user | vsc55 | Merge | [Intune primary user](Intune-Primary-User-PR-Review) |
| Nov 2026 | [#235](https://github.com/edmozley/freeitsm/pull/235) | Microsoft Entra ID as a people source | vsc55 | Merge + fix | [Entra directory sync](Entra-Directory-Sync-PR-Review) |
| Oct 2026 | [#223](https://github.com/edmozley/freeitsm/pull/223) | Ticket table: full width, split view and pager | Dr4inder | Merge + fix | [Ticket table split view](Ticket-Table-Split-View-PR-Review) |
| Oct 2026 | [#211](https://github.com/edmozley/freeitsm/pull/211)-[#213](https://github.com/edmozley/freeitsm/pull/213) | Ticket workspace, tasks edited inside it, paginated queue and CSV export | Dr4inder | Merge + fix | [Ticket workspace](Ticket-Workspace-PR-Review) |
| Oct 2026 | [#198](https://github.com/edmozley/freeitsm/pull/198) | Long forms no longer cut off in a task's Work view | Dr4inder | Merge + fix | [Long forms in a task's Work view](Task-Form-Embed-PR-Review) |
| Oct 2026 | [#195](https://github.com/edmozley/freeitsm/pull/195)-[#197](https://github.com/edmozley/freeitsm/pull/197) | REST API: custom asset fields, change evidence, inventory reports | Dr4inder | Merge + fix | [Custom fields, evidence and inventory](REST-Inventory-and-Evidence-PR-Review) |
| Oct 2026 | [#174](https://github.com/edmozley/freeitsm/pull/174) | Analyst provisioning in the REST API, with OIDC claim mapping | Kraleemil | Rewrite - built from the patch and design, credited as co-author | [REST API - Analysts](REST-API-Analysts) |
| Oct 2026 | [#167](https://github.com/edmozley/freeitsm/pull/167) | Proxmox VE and VMware Cloud Director sync | turbay-a | Merge | [Proxmox and Cloud Director - Developer Guide](Proxmox-and-Cloud-Director-Developer-Guide) |
| Oct 2026 | [#166](https://github.com/edmozley/freeitsm/pull/166) | Microsoft Teams and Mattermost channels, and CSAT in the chat | turbay-a | Merge + fix | [Teams and Mattermost - Developer Guide](Teams-and-Mattermost-Developer-Guide) |
| Oct 2026 | [#164](https://github.com/edmozley/freeitsm/pull/164) | Asset reconciliation, tags and labels | srinivasansanthosh | Merge | [Asset reconciliation, tags and labels](Asset-Reconciliation-Tags-and-Labels-Review) |
| Oct 2026 | [#159](https://github.com/edmozley/freeitsm/pull/159) | Telegram channel, contact matching, localisation and attachments | turbay-a | Merge + fix | [Telegram - Developer Guide](Telegram-Channel-Developer-Guide) |
| Sep 2026 | Branch, issue [#155](https://github.com/edmozley/freeitsm/issues/155) | SSO: roles given at first sign-in, and profiles kept in step | srinivasansanthosh | Merge + fix - review notes worked through before merging | [SSO JIT roles and profile sync](SSO-JIT-and-Profile-Sync-Review) |
| Sep 2026 | [#141](https://github.com/edmozley/freeitsm/pull/141) | The SOP Checklists module and its workflow action | srinivasansanthosh | Merge + fix | [Checklists house style](Checklists-Module-House-Style), [closure gating](Checklists-Closure-Gating-Review) |
| Sep 2026 | [#140](https://github.com/edmozley/freeitsm/pull/140) | Background image uploads on every branding screen respect their scope | srinivasansanthosh | Merge | [System branding - Developer Guide](System-Branding-Developer-Guide) |
| Aug 2026 | [#119](https://github.com/edmozley/freeitsm/pull/119) | Separate SMTP login for Basic IMAP mailboxes | Kraleemil | Rewrite - built on main, credited | [Basic IMAP mailboxes](Basic-IMAP-Mailboxes) |
| Jun 2026 | [#23](https://github.com/edmozley/freeitsm/pull/23) | Google mailbox OAuth set-up | abdulaziz-git | Merge | [Gmail mail collection - Developer Guide](Gmail-Mail-Collection-Developer-Guide) |

## Closed without merging

| Closed | Pull request | Why | By |
|---|---|---|---|
| Nov 2026 | [#232](https://github.com/edmozley/freeitsm/pull/232) | Withdrawn by its author to meet the contribution guidelines; came back as #235-#240 | vsc55 |
| Oct 2026 | [#206](https://github.com/edmozley/freeitsm/pull/206) | Split into three smaller pull requests, #211-#213 | Dr4inder |
| Oct 2026 | [#165](https://github.com/edmozley/freeitsm/pull/165) | Replaced by its author with #166 | turbay-a |
| Sep 2026 | [#139](https://github.com/edmozley/freeitsm/pull/139) | Replaced by its author with #140 | srinivasansanthosh |

## Open

- None.

---

**Adding a review:** name the page `<Thing>-PR-Review`, start it with the line `PR [#N](link) by [handle](link) · Verdict: ...`, and cover what was checked, what was changed and what a later change must not undo - [System Maintenance](System-Maintenance-PR-Review) is a good model. Then add a row at the top of the table above, and a `↳ 🛠️ ... - review (#N)` line under its module in the sidebar.
