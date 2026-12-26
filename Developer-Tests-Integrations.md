# 🧪 Developer Tests — Integrations & external services

Part of [Developer Tests](Developer-Tests). Issue trackers, AI providers, CalDAV,
Microsoft Graph mail folders, and the inventory agent's ingest endpoints.

🔑 **The recurring idea on this page: test the decision, not the network.** Most
of these suites deliberately stop at the boundary — they prove what FreeITSM
*sends* and *decides*, using a fixture or a local stand-in, and say plainly what
they cannot prove. A green run here is not a working integration; it is a correct
request. The exceptions are `caldav-provider.php` and `zabbix/run.php`, which really do drive a server.

| Test | Needs |
|---|---|
| [`report-pack-slides.php`](#testsreport-pack-slidesphp) | Database (settings restored) + Chrome |
| [`integrations/run.php`](#testsintegrationsrunphp) | Nothing |
| [`entra-sync-mapping.php`](#testsentra-sync-mappingphp) | Nothing |
| [`entra-sync-identity.php`](#testsentra-sync-identityphp) | A disposable database |
| [`directory-identity-reuse.php`](#testsdirectory-identity-reusephp) | A disposable database |
| [`integrations/templates_check.php`](#testsintegrationstemplates_checkphp) | Database |
| [`tracker-comment-import.php`](#teststracker-comment-importphp) | A disposable database created from freeitsm.sql |
| [`azure-openai/run.php`](#testsazure-openairunphp) | Nothing (starts its own server) |
| [`ai-compatible/run.php`](#testsai-compatiblerunphp) | Database for section 6 (starts its own server) |
| [`caldav-provider.php`](#testscaldav-providerphp) | A running Baikal fixture |
| [`mailbox-folder-resolve.php`](#testsmailbox-folder-resolvephp) | Nothing |
| [`imap-client-parse.php`](Basic-IMAP-Client-Testing#1-the-parser-test---no-server-needed) | Nothing |
| [`mailbox-send-test.php`](Basic-IMAP-Client-Testing#the-test-button-and-port-rules---testsmailbox-send-testphp) | Nothing |
| [`imap-client-live.php`](Basic-IMAP-Client-Testing#2-the-live-test---real-imap-servers-in-docker) | Dovecot and/or GreenMail in Docker - skipped, and named, if neither runs |
| [`mailbox-sent-copy.php`](Basic-IMAP-Sent-Copy-Developer-Guide#10-tests) | Nothing (starts its own fake SMTP and IMAP servers) |
| [`agent-empty-report-guard.php`](#testsagent-empty-report-guardphp) | Database |
| [`zabbix-integration.php`](#testszabbix-integrationphp) | Database; the web server |
| [`zabbix/run.php`](#testszabbixrunphp) | A real Zabbix 7.0 in Docker (`tests/zabbix/docker-compose.yml`) |
| [`threecx-integration.php`](#teststhreecx-integrationphp) | Database; the web server |
| [`msteams-alerts.php`](#testsmsteams-alertsphp) | Database; the web server |
| [`webhook-delivery-settings.php`](#testswebhook-delivery-settingsphp) | Database |
| [`people-groups-scope.php`](#testspeople-groups-scopephp) | A disposable database, two companies besides Default |
| [`directory-managed-users.php`](#testsdirectory-managed-usersphp) | A disposable database |
| [`directory-sync-schedule.php`](#testsdirectory-sync-schedulephp) | A disposable database |

---

## `tests/integrations/run.php`

### What it tests

`IssueDoc` and the provider contract for external issue trackers.

`IssueDoc` is the piece every later phase writes through — descriptions first,
comments next, everything after. If it is wrong, the next phase is where you find
out and where you would have to rip it up. So it gets a real suite now rather
than an eyeball.

**Four renderers produce four genuinely different syntaxes from one document**,
and the risk is that they drift — one quietly stops escaping, or handles an empty
paragraph differently. So every case runs through **all four** and each is
asserted separately.

⚠️ Every negative assertion is paired with a positive control. *"The asterisk did
not become italics"* proves nothing on its own — it is equally true of a renderer
that dropped the text entirely. So each escaping test also asserts the surrounding
content still arrived.

### Run it

```
php tests/integrations/run.php
```

**353 assertions. No database, no network, pure functions** — fast and safe to run
anywhere. This is the best test to run first on a machine you have just cloned to.

### Reading the result

Ends with a `passed:` / `failed:` block rather than the one-line summary most
other tests use.

### If it fails

The label names the renderer and the case. Fix the one renderer — do not
"normalise" all four to agree, because they are supposed to differ; they target
different syntaxes.

---

## `tests/workflow-contains.php`

### What it tests

The workflow **contains** / **does not contain** condition, through the engine's own `evaluateOperator()`: capitals in the address or the value, spaces around the value, non-English capitals, a missing value and a blank value ([#214](Issue-214-Workflow-Contains-Ignored-Capitals)). 11 checks; with `str_contains()` put back, 6 fail.

### Run it

```
php tests/workflow-contains.php
```

No database, no network.

---

## `tests/integrations/templates_check.php`

### What it tests

That **every workflow starter recipe can actually run**.

`workflow/includes/templates.php` promises in its own header that *"every
trigger_event here is a real, wired trigger … and every action type is a real
handler — a recipe that can't actually run would be worse than no recipe at
all"*. Nothing enforced that, and the first tracker recipe shipped with an
`add_note` action that **does not exist** (it is `add_ticket_note`).

For **every** template, not just the tracker ones:

1. the trigger exists
2. every action type exists
3. every arg name exists on that action
4. every required arg is supplied, or is a `$configure` marker the user fills in
5. it resolves against **this install** without throwing

### Run it

```
php tests/integrations/templates_check.php
```

⚠️ **Separate from `run.php` on purpose.** `WorkflowEngine::availableActions()`
reads webhook formats from the database, and `run.php`'s whole value is that it
needs no database and no network. **Do not merge this back into it.**

### If it fails

A recipe offers an action or an argument that does not exist. Someone renamed a
handler without updating the templates — fix the template, since the handler name
is the real one.

---

## `tests/ai-compatible/run.php`

### What it tests

Custom OpenAI-compatible endpoints ([GH #192](https://github.com/edmozley/freeitsm/issues/192)) against a stand-in shaped on **Ollama's `/v1` API**, switched by model name: `ok`, `tools-ok` (asks for one tool call), `no-tools` (refuses tools in Ollama's words), `missing` (Ollama's "not found, try pulling it first"), `needs-key` (401 without a key), `not-chat` (200 JSON that is not a completion), and a plain-text 404 for any path but `/v1/chat/completions`.

1. The base URL in its three spellings; `http`/`https` accepted, `file://`, `gopher://` and a bare host refused.
2. `aiConfigured()` - set up with no key, not without an address or model; OpenAI controls.
3. Chat: the address, the model, **no `Authorization` header without a key**, Bearer with one.
4. Tool calling: the call is run and answered, both rounds at the custom address; a model without tool support fails with the server's words and the right explanation.
5. Failures: each explained (model name, missing `/v1`, not an OpenAI API, key, nothing listening on `localhost` - naming Docker), **and every URL each call reached is the stand-in's**, read from the provider's own trace. That is the no-fallback guarantee.
6. Settings, on a real feature (`lms_ai`): save and reload; **an OpenAI key is not carried to a custom address, nor a local key back to OpenAI**; Remove works; a `file://` address or a missing model is refused with nothing changed; and a control that Anthropic → OpenAI still keeps the key.

### 🔴 Section 6 writes real settings

It snapshots **every** `lms_ai_*` row the AI layer owns first, and on exit deletes them all and puts the snapshot back - so rows that did not exist do not exist afterwards. (Written after a demo once overwrote a real key that the restore had not captured.)

### Run it

```
php tests/ai-compatible/run.php
```

61 assertions. A refused connection is retried as every provider's is, so section 5 takes a few seconds. ⚠️ Green proves what FreeITSM sends and how it reads each answer; only a real model server tests a real model.

---

## `tests/azure-openai/run.php`

### What it tests

Azure OpenAI's deployment-based endpoints. Exactly three things are new compared
with the OpenAI path this codebase has shipped for months: **the URL shape, the
`api-key` header, and the absence of `model`** — and all three are things we
emit, so all three are assertable.

It also checks the three ways an administrator might paste an endpoint (with or
without a trailing slash, with or without `/openai`) all normalise to the same
URL, and that a deployment name containing a space is escaped — an unencoded
space breaks the request line.

Since [GH #171](https://github.com/edmozley/freeitsm/issues/171) it also covers:
a pasted Target URI or Foundry project address cut back to the resource; the
`v1` route (no query string, deployment sent as `model`); a model that refuses
`temperature: 0`, and one (`gpt5-like`) that refuses both that and `max_tokens`
and must succeed in exactly three requests - including through tool calling;
#171's exact failure (a model version date as the API version answered with a
404, not retried, and explained as the API version); and a **behavioural**
control that an unrelated 400 (a content filter) surfaces after one attempt.
That control used to grep the source for the old retry line, which proved
nothing about behaviour and broke the moment the retry moved.

### How it works

It starts **its own `php -S` on a free port**, serving only the
`tests/azure-openai/` directory, and stops it again at the end. `mock.php` is a
stand-in Azure endpoint that records the request it received; the test then reads
that back and asserts on the bytes we sent. The real cURL path is exercised
rather than stubbed.

The mock is the **one file in `tests/` allowed to answer HTTP**, and it accepts
only the built-in server — it refuses under Apache, nginx and php-fpm.

> ⚠️ On Windows `proc_open()` must be given `bypass_shell`, or the server is a
> grandchild of `cmd.exe` and `proc_terminate()` leaves it running.

### Run it

```
php tests/azure-openai/run.php
```

48 assertions. Needs nothing else running.

### Reading the result

🔴 **It ends with a warning, and the warning is the point:**

> *Green here means WE SEND THE RIGHT REQUEST. It does not mean Azure accepts it
> — that needs a real tenant.*

Nobody on the project has an Azure subscription to point it at. Content
filtering, api-version drift, quota and regional behaviour are all outside what
this can prove. **Debug tool D014** exists for that gap: it makes one live call,
prints the whole exchange and reads back Azure's answer (see
[AI Providers](AI-Providers#diagnosing-a-failing-connection-d014)).

### If it fails

"the mock server never came up" is an environment problem, not a code one — check
nothing is blocking loopback sockets. Anything else means the request we build
has changed shape.

---

## `tests/caldav-provider.php`

### What it tests

The CalDAV provider **against a real server**. The cases that matter:

- **an edit keeps what the analyst added** (a reminder) — the rule this provider
  exists to keep
- **a stale change token gives a baseline**, never *"everything was deleted"*
- **a calendar address on another host is refused before any request** — the
  per-analyst address must not become a way to reach anywhere
- **the analyst's own appointments are never reported**, only ours

### Run it

It needs the Baikal fixture, seeded:

```
docker compose -f docker/carddav-test/docker-compose.yml up -d
bash docker/carddav-test/seed.sh
php tests/caldav-provider.php
```

Touches no database. Everything it writes is a FreeITSM-named event in the
throwaway `itsm` and `tech2` calendars, and it deletes what it made.

### Reading the result

If you see:

```
  FAIL  the address is a calendar server  <- Failed to connect to localhost port 8092
  Is the Baikal fixture running and seeded?
```

…the fixture is not up. That is an **environment** failure, not a code failure —
start the fixture and run it again.

### If it fails with the fixture running

The "stale token gives a baseline" case is the one with teeth: getting it wrong
means a sync deletes a calendar's contents rather than resynchronising it.

---

## `tests/mailbox-folder-resolve.php`

### What it tests

`mailboxResolveFolderId()` — reading mail from a folder that is not the Inbox.

`/mailFolders/<x>/messages` **does not take folder names**. Graph accepts a short
list of well-known aliases there and treats everything else as an opaque folder
id, so a mailbox told to read `freeitsm` got:

```
400  ErrorInvalidIdMalformed — "Id is malformed."
```

`INBOX` had always worked purely because it is on the alias list. **Reading a
folder by name had never worked for any name off it.**

### How it works

The resolver takes its HTTP fetcher as an argument, so the whole thing runs
against a fixture with **no network and no mailbox**. The fixture deliberately
contains a custom top-level folder *and* a same-named one inside the Inbox, so
`freeitsm` and `Inbox/freeitsm` must not resolve to the same place.

What it **cannot** prove is what Graph really returns.

### Run it

```
php tests/mailbox-folder-resolve.php
```

15 assertions.

### If it fails

A path resolving to the wrong folder means a mailbox silently collects from
somewhere else — which looks to the operator like mail going missing.

---

## `tests/webhook-delivery-settings.php`

### What it tests

The **Delivery** settings on System → Webhooks - tries before giving up, the wait
for the endpoint, and what happens to a send the worker never finished.

🔴 Written after a worker killed mid-send (its 120 s time limit, a restart) left
the row it had claimed in `delivering` for ever: never retried, never
replayable, and counted as "in flight" on the dashboard.

- The defaults (6 tries, 15 seconds, retry) are what FreeITSM did before the settings existed, and a stored value the page never offers falls back to them.
- A new delivery copies the tries setting into its row, and changing the setting later leaves a queued row alone.
- `retry`: a row claimed 20 minutes ago becomes a failed try on the 1-minute backoff; a cut-off **last** try goes dead. Controls: a row claimed a minute ago, and a `failed` row, are left alone.
- `stop`: the row goes dead straight away, and Replay queues it again.

### Run it

```
php tests/webhook-delivery-settings.php
```

23 assertions. It **never calls `webhookRunQueue()`**, which would send the
install's real queue; everything runs in one transaction that is always rolled
back, settings rows included.

### If it fails

A failed `retry` check means interrupted sends are stuck again. A failed
control means the age check is gone, and a send still in flight would be
retried while it is being sent.

---

## `tests/agent-empty-report-guard.php`

### What it tests

That **an empty agent report does not empty the machine's inventory**.

🔴 Both ingest endpoints wipe an asset's hardware tables and reinsert on every
report. The `DELETE` ran unconditionally while the `INSERT` was guarded by
`!empty(...)` — so a report that collected nothing for a category **emptied that
category and left it empty**. A WMI blip took 226 Device Manager rows with it,
with no error anywhere, until the next good run. Any client holding an API key
could do it deliberately with `{"disks":{}}`.

An empty list now means *"I did not find out"*, not *"there is nothing there"*:
the wipe is skipped and the section is **named in the response**, because looking
like a successful sync of nothing is the other half of the bug.

### Run it

```
php tests/agent-empty-report-guard.php
```

`ZZEG`-prefixed, cleaned up including on failure.

### If it fails

This one destroys customer data silently and is only noticed later. Treat any red
here as blocking, and check **both** ingest endpoints — the bug was in both.

---

## `tests/msteams-alerts.php`

### What it tests

[Microsoft Teams alerts](Microsoft-Teams-Alerts) and the **Microsoft Teams (Workflows card)** format underneath them. The card: an Adaptive Card that stays valid JSON whatever the message holds, with its button on the ticket's address and on FreeITSM's front page when there is no ticket; `{{link}}`, `{{app.url}}`, `{{ticket.url}}` and the ticket's team offered where they resolve. Saving a channel: one workflow per ticked alert with the right trigger and conditions (priorities by order, each team filter on the field its event really carries) and the address encrypted; saving again updates in place, removes unticked alerts, recreates one deleted by hand, and never touches a workflow it did not make; bad input refused. The alerts fire, or do not, through the real engine and webhook queue. **Test** posts to a local stand-in for Teams, accepted and refused. The API is administrators-only and never returns an address.

### Run it

```
php tests/msteams-alerts.php
```

39 assertions. Needs the database and the app at `http://localhost/<folder>/` (or `FREEITSM_URL`). Dispatches no event (that would notify real people): alerts run one workflow at a time with `WorkflowEngine::manualFire()`. Queued cards go to `.invalid` addresses and are deleted with the runs, channels and workflows it made.

---

## `tests/threecx-integration.php`

### What it tests

The [3CX integration](3CX-Integration) through its real endpoint, with requests shaped exactly as the downloaded CRM template sends them (JSON, the token as a Bearer header). The token: none made, wrong, absent, or in the address as a GET - all refused. Lookups: an international number finds a person stored with a national-looking number and an extension; the last nine digits find them too; a shared number finds nobody; an extension finds nobody; and a lookup says nothing about tickets. Reports: a call in from someone with no ticket opens one assigned to the analyst who took it; the next call is an internal note written by that analyst; the same report twice is noted once; a bad recording link is dropped; a call out opens nothing; a 3CX user who is not an analyst is only listed, or noted by the fallback; the three ticket rules; a shared number; unknown numbers off and on. The template is well-formed XML, with the token only in headers and the outputs 3CX requires. Click-to-call links. The settings API is administrators-only, and **Try a call writes nothing**.

### Run it

```
php tests/threecx-integration.php
```

60 assertions. Needs the database and the app at `http://localhost/<folder>/` (or `FREEITSM_URL`). Makes two throwaway analysts with `.invalid` addresses (so no real analyst is assigned or notified) and people with numbers under a country code that does not exist, pauses the `ticket.created` workflows, and at the end removes every row pointing at the tickets it made and restores the 3CX settings and the ticket counters. There is no real 3CX to test against - see [What it cannot prove](3CX-Integration-Developer-Guide#testing).

---

## `tests/zabbix-integration.php`

### What it tests

The [Zabbix integration](Zabbix-Integration) through its real endpoint, with events shaped exactly as its media type sends them: the token is required (with no token made, everything is refused; a wrong one is refused; a GET is refused), a problem opens one incident at the mapped priority linked to the CMDB item named like the host, a repeat goes on the same ticket, a recovery resolves it, a recovery with no ticket opens nothing, an unknown host still raises an unlinked incident, a severity sent by name maps like its number, markup from Zabbix is stored as text and a non-web link is dropped, and every event is logged.

**After the ticket was closed, merged or deleted** (PR [#516](https://github.com/edmozley/freeitsm/pull/516), 10 checks). A problem has one ticket, and the later alerts go there whatever happened to it:

- **Closed by hand** - an acknowledgement goes to that ticket, which stays closed, and no second ticket is raised; the recovery goes to it too with its status left alone, and the thread ends with all three messages.
- **Merged** - an update goes to the ticket it was merged into, no second ticket is raised, and the recovery resolves the surviving ticket.
- **Deleted** - a further alert is answered `ignored` and raises nothing; its recovery is `recovery_unmatched`.

See [One problem, one ticket](Zabbix-Integration-Developer-Guide#one-problem-one-ticket-pr-516).

### Run it

```
php tests/zabbix-integration.php
```

44 assertions. Needs the database and the app at `http://localhost/<folder>/` (or `FREEITSM_URL`). Pauses the `ticket.created` workflows while it runs, so the auto-acknowledgement emails nobody, and restores them, the Zabbix settings and the ticket counter at the end.

---

## `tests/zabbix/run.php`

### What it tests

The same integration against **a real Zabbix 7.0** — the proof that Zabbix's own macros, its webhook runner and its pairing of a recovery with its problem (`{EVENT.ID}`) line up with the endpoint. It builds everything through Zabbix's API (a host named like a temporary CMDB item, a trapper item, a Disaster trigger, the media type **using the script read from the settings page**, an alert user and an action), then raises a problem, acknowledges it and recovers it, checking FreeITSM at each step. Both sides are cleaned up.

### Run it

```
docker compose -f tests/zabbix/docker-compose.yml up -d
php tests/zabbix/run.php
docker compose -f tests/zabbix/docker-compose.yml down -v
```

12 assertions. Zabbix must reach the host's web server through `host.docker.internal`.

### If it fails

When nothing arrives, the test prints Zabbix's own view of the item, the problem and the alert, including the error — *Media type disabled*, a refused token, an unreachable address. See the [Zabbix — Developer Guide](Zabbix-Integration-Developer-Guide#testing) for the two traps it found.

---

## `tests/entra-sync-mapping.php`

A Graph user becomes the right person array: field mapping, the email and name fallbacks, attribute name validation, and what an endpoint may show of an error. 69 checks, no database. It calls no Graph.

```
php tests/entra-sync-mapping.php
```

---

## `tests/entra-sync-identity.php`

**4.7.0, PR [#235](https://github.com/edmozley/freeitsm/pull/235).** Whose record is it? Through the real `entraImportPerson()` and `oidcLinkRequester()`: a different account on a reused sign-in name or email is a conflict and the old record keeps its name and link; a different object id never overwrites a link; a real sign-in link is never replaced; and a second connection cannot take the import lock. The controls: a new person is created, a rename finds the same record, and an import's placeholder is replaced. 17 checks. See [Entra directory sync - developer guide](Entra-Directory-Sync-Developer-Guide).

⚠️ **Writes real rows**, named `zz-` and removed at the end. It skips unless `FREEITSM_TEST_DATABASE` names the database `config.php` points at. Run it against a disposable install, never your live one.

```
FREEITSM_TEST_DATABASE=<a throwaway database> php tests/entra-sync-identity.php
```

**A green run does not prove Graph still answers the same way.** After a change to a query, run an import against a real directory.

---

## `tests/people-groups-scope.php`

Directory groups in People ([PR #237](https://github.com/edmozley/freeitsm/pull/237)): a client company's provider shows its groups only to analysts with that company; a group out of reach filters the People list to nobody, never everybody; members are limited to the reader's companies; inactive groups only on the Groups tab. 18 checks in a transaction that is always rolled back. Skips unless there are two companies besides Default.

```
FREEITSM_TEST_DATABASE=<a throwaway database> php tests/people-groups-scope.php
```

## `tests/directory-managed-users.php`

[PR #238](https://github.com/edmozley/freeitsm/pull/238): `userDeleteBlockedByDirectory()` refuses a person an import keeps up to date while the source exists - switched off too - and allows them once it is deleted; `entraLogMembershipChanges()` writes one join / leave entry per person. 15 checks, rolled back.

```
FREEITSM_TEST_DATABASE=<a throwaway database> php tests/directory-managed-users.php
```

## `tests/directory-sync-schedule.php`

[PR #239](https://github.com/edmozley/freeitsm/pull/239): the line under Run on each directory page, from `jobScheduleSummary()` - daily and interval schedules, fallback only, nothing running it, switched off, a source switched off, no schedule row yet. 19 checks, rolled back; it changes the schedule and the heartbeat inside the transaction.

```
FREEITSM_TEST_DATABASE=<a throwaway database> php tests/directory-sync-schedule.php
```

## `tests/directory-identity-reuse.php`

**4.9.0, security fix [GHSA-gwgh-rphf-wjcq](https://github.com/edmozley/freeitsm/security/advisories/GHSA-gwgh-rphf-wjcq).** A reused email address or sign-in name must never hand one person another's record. Through the real functions: LDAP sign-in, for analysts and portal users, refuses an email match on an account already linked to a different directory identity (`ldapLinkedToOther()`); the shared LDAP and CardDAV import matcher calls a name match on a record linked to a different identity `taken`, and one belonging to another sign-in source `other_directory` (`dsyncNameMatchRefused()`); Entra reports the same case as a conflict. The controls: the same identity signs in again, a genuinely new person is created, and an unlinked record is still adopted by email - so a refusal means refused, not broken. 14 checks; on 4.8.0, 7 of them fail. Write-up: [a directory account could be matched to someone else](Directory-Accounts-Could-Be-Matched-To-Someone-Else).

⚠️ **Writes real rows**, named `zz-` and removed at the end. It skips unless `FREEITSM_TEST_DATABASE` names the database `config.php` points at. Run it against a disposable install, never your live one.

```
FREEITSM_TEST_DATABASE=<a throwaway database> php tests/directory-identity-reuse.php
```

---

## `tests/tracker-comment-import.php`

Importing a Jira / Azure DevOps comment as a ticket note ([#281](Issue-281-Imported-Comments-Never-Arrived)): the note arrives with `analyst_id` NULL (System) and the comment's text; the same comment again is skipped; a note refused for another reason still raises the error **and** leaves no comment-map row behind; Database Verify turns an old author-0 note into NULL, removes a stuck map row and keeps a good one, and the column allows NULL.

Use a database created from `freeitsm.sql`, so it has the `fk_notes_analysts` foreign key a fresh install has - without it the original bug cannot show. On the code before the fix, 8 of its 13 checks fail.

⚠️ **Writes real rows** (a `ZZ test tracker #281` connection and its notes), removed at the end, and runs Database Verify. It skips unless `FREEITSM_TEST_DATABASE` names the database `config.php` points at.

```
FREEITSM_TEST_DATABASE=<a throwaway database> php tests/tracker-comment-import.php
```

## `tests/mcp-protocol-2026.php`

The MCP server speaks 2026-07-28 alongside 2025-06-18 ([MCP-OAuth-Design](MCP-OAuth-Design) stage 0). Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL` (it calls `api/mcp/` over HTTP with a ZZ key, removed afterwards). 17 checks: legacy `initialize`, `ping`, `tools/list` and `tools/call` with no `_meta` answer as before (the control); `server/discover` gives versions, capabilities, server info, instructions and caching hints; modern `tools/list` returns the same tools with `resultType`, `ttlMs` and `cacheScope`; modern `tools/call` answers with server info in `_meta`, and a base64 `Mcp-Name` is decoded; refusals - no `clientCapabilities` (400, -32602), an unknown version (400, -32022 with the supported list), the version, method and tool-name headers not matching the body (400, -32020), `initialize` and `ping` in the modern era (404, -32601), an unknown tool (-32602); a legacy version in `_meta` is served the legacy way.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/mcp-protocol-2026.php
```

## `tests/mcp-oauth.php`

MCP sign-in, end to end over HTTP ([MCP-OAuth-Design](MCP-OAuth-Design) stages 1 and 2, [MCP Server](MCP-Server#mcp-sign-in-oauth-after-651---mcp-oauth-design-stages-1-and-2)). Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`; switches sign-in on for the run (with *private address* allowed, so a local client document can be fetched) and puts the settings back; ZZ analysts with and without *Connect AI apps to FreeITSM*, ZZ apps and tokens, all removed. 53 checks: the 401 challenge names `resource_metadata`; `.../api/mcp` without the slash gets the challenge (not a 301) and metadata whose `resource` has no slash; a GET with no credential is challenged too; the protected-resource and server metadata documents (also at the well-known path); the consent page names the app and leaves out a scope the administrator has not allowed, and cannot be framed; Allow returns `code`, `state` and `iss`, Deny returns `access_denied`; a wrong PKCE verifier is refused and the right one works, once; the token works on `api/mcp/`; refresh rotates, and the old refresh token used again ends the whole connection; revoke works; refusals - an undeclared return address is shown on the page and never redirected to, `plain` PKCE, someone without the permission, signed out goes to the login page, the CIMD fence (a private address, `http`, no path), and an unapproved app when only approved apps may connect. Then the RFC 9700 review's attacks: 15-minute tokens by default, an expired code, a missing verifier, a different return address at the token endpoint, asking for more on refresh, two swaps of one code at once (curl_multi - exactly one wins), an inactive person and back (control), a token for another install's address, an unknown app at the token endpoint (nothing fetched or saved), the return-address rule, a password change, an administrator's reset, Block and Unblock (control), and the address ban - a guess counts, an expired genuine token does not, and at the limit (set to what is already counted, so the alert email never fires) the token endpoint and MCP answer 429. Cleans the sign-in log and the ban counter it fed.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/mcp-oauth.php
```

## `tests/mcp-person-tools.php`

The one-to-one MCP tools added for the voice assistant (stage 1). Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. 24 checks over ZZ tickets, a ZZ priority with a one-hour target on a ZZ 24x7 calendar (SLAs switched on for the run, then put back) and ZZ changes: `my_tickets` lists only open tickets the person owns, most urgent first, a confidential one never by its subject; `sla_watch` finds the breached P1 and the one due within the hour; `ticket_summary` gives the header and the note, a confidential ticket neither subject nor text, an unknown number not found; `my_approvals` lists the change naming the person and the one awaiting their CAB vote, not someone else's, and drops the CAB one once voted; through the real MCP endpoint with a ZZ key: the four are listed, `my_tickets` answers, `ticket_summary` gives no note without `ticket_text` and the note with it, and `list_projects` still answers after its company filter moved to `mcpCompanySql()`.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/mcp-person-tools.php
```

## `tests/mcp-task-tools.php`

MCP expansion Wave 1 - the task tools and the `TasksService` reads under them. Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. 37 checks. Makes two ZZ companies **first** (`isMultiTenant()` is cached for the run), ZZ analysts (one limited to company A, one without the Tasks module), a ZZ team, a members-only ZZ project, a ZZ ticket and ZZ tasks (overdue, collaborating, company B, team, finished, far off, on the project, two subtasks); removes them all. Covers `my_tasks` (assigned, collaborator, other company, members-only project, finished and team excluded, `include_team`), a key that narrows and one that cannot widen (with `canRead()` agreeing), `tasks_due` windows, `task_summary` (subtasks, ticket by number, description fenced as outsider text with its link and address taken out, not found = not visible, project named only to who may see it), who is offered the tools, and `api/tasks/get.php` giving the same answer as the tool. Every denial has a positive control.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/mcp-task-tools.php
```

## `tests/mcp-people-tools.php`

MCP expansion Wave 1 - `person_summary` and the per-tool rules it brought. Needs `FREEITSM_TEST_DATABASE`. 23 checks. Two ZZ companies made **first**, ZZ analysts (all companies, company A only, no modules), ZZ people (a manager, a person with job, department and phone, someone in company B, two with the same name) and two ZZ tickets (one confidential); the confidential-ticket policy and the door choices are put back. Covers: the tool is sensitive; offered to an MCP key only with `people_details`; never to an analyst without People; not to a key narrowed below its analyst, but to one whose companies equal its analyst's; Talk off by default, on once allowed, and a non-sensitive tool unticked is off; the summary's job, department, company, phone, manager and tickets; a confidential ticket listed without its subject; by email; an exact name; several matches ask which; nobody found; a person in a company the reader cannot open is not found (positive control: found by one who can).

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-people-tools.php
```

## `tests/people-ticket-departments.php`

The People pages' ticket lists follow the department rule (6.0.3, [write-up](People-Tickets-Ignored-Departments-December-2026)). Needs `FREEITSM_TEST_DATABASE`. 9 checks over two ZZ departments, a ZZ team linked to one, an analyst in that team and one in none, a ZZ person with a ticket in each department: the team member's person page lists and counts only their department's ticket, the unrestricted analyst sees both (positive control), list and `analystCanAccessTicket()` agree for every pair, and the company cards count only what the reader may open. 4 checks fail without the fix.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/people-ticket-departments.php
```

## `tests/mcp-software-tools.php`

MCP expansion Wave 1 - `licence_status`, `who_uses` and `SoftwareSeats::machinesFor()`, which the Software screens' machine lists share. Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. 25 checks. Two ZZ companies made **first**, ZZ analysts (all companies, company A only), a ZZ application on a ZZ machine in each company (different versions), a ZZ person in each with a seat of a one-seat ZZ licence renewing in 20 days; all removed. Covers: the A-only analyst's machines named and the other company's counted as hidden (positive control: an all-companies analyst sees both), a key narrowing and one that cannot widen, by version; `licence_status` (over by one, renewal, `over_only`, `renewing_within` in and out, names nobody, offered to company-limited keys); `who_uses` (both holders and machines for one analyst, only company A's named and the rest counted for the other, unknown application, not offered to a key narrowed below its analyst); and both Software screens' endpoints answering by the same rule.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/mcp-software-tools.php
```

## `tests/mcp-starters-tools.php`

MCP expansion Wave 1 - `starters_upcoming`, `case_status` and `StartersService::listCasesFor()` / `canReadCase()`. Needs `FREEITSM_TEST_DATABASE`. 23 checks. Two ZZ companies made **first**, ZZ analysts (all companies, company A only), a ZZ starter in company A in 3 days with a parent task and two steps (one done), a ZZ leaver in company B in 5 days and a ZZ starter in 60 days; all removed. Covers: both tools sensitive, not offered without `people_details`, offered with it, off for Talk; the upcoming list (progress, owner, another reachable company, the 60-day case left out, `kind`), an A-only analyst and a key narrowed to A seeing no company B case; `case_status` by name (outstanding step listed, done step not), by number, not found across companies (positive control: found by an analyst who can), several matches ask which; the screen's `listCases()` still answering.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-starters-tools.php
```

## `tests/mcp-change-tools.php`

MCP expansion Wave 2 - `change_summary`, `upcoming_changes`, and `my_approvals` now reading `ChangesService::awaitingFor()`. Needs `FREEITSM_TEST_DATABASE`. 26 checks. Two ZZ companies made **first**, ZZ analysts (all companies, company A only), ZZ changes (A in 2 days with an outage, B in its window now, a closed one, one 60 days out, one awaiting approval), a ZZ CAB vote and two linked ZZ tickets (one confidential); the ticket AI policy is put back after. Covers: `CHG-` references both ways; the summary's risk, windows, CAB vote, rollback plan as fenced plain text; the confidential linked ticket by number only under `block` (positive control: its subject under `allow`); another company not found for an A-only analyst or a key narrowed to A (positive control: found by one who sees it); the upcoming split (now / next days), closed and far-off changes left out, `days` honoured; `my_approvals` lists the change waiting on its approver and not one already voted on; both tools offered with Changes and to Talk.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-change-tools.php
```

## `tests/mcp-problem-tools.php`

MCP expansion Wave 2 - `problem_summary` and `ProblemsService::findFor()` / `canRead()` / `summaryFor()`. Needs `FREEITSM_TEST_DATABASE`. 23 checks. Two ZZ companies made **first**, ZZ analysts (all companies, company A only), ZZ problems (a known error in A with a workaround holding an instruction-like sentence, a second "Printer" one in A, one in B, one with nothing linked), three linked ZZ tickets (ordinary, confidential, company B), a linked ZZ change and a ZZ note; the ticket AI policy is put back after. Covers: `PRB-` references; the workaround first, plain and fenced, the instruction sentence taken out and the note saying "Open the problem"; the change and the note; the confidential ticket by number only under `block` (positive control: `allow`); the company B ticket counted, not named, for an A-only analyst (positive control: listed for one who sees B); a B problem not found for an A-only analyst or a key narrowed to A (positive control); by words - two matches ask which, one is read, another company's not found, `%` literal; offered to keys (company-limited too) and Talk.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-problem-tools.php
```

## `tests/mcp-contract-tools.php`

MCP expansion Wave 2 - `renewals_due` (`ContractsService::renewalsFor()`), and `supplier_contact`'s contracts narrowed to the key's companies. Needs `FREEITSM_TEST_DATABASE`. 16 checks. Two ZZ companies made **first**, ZZ analysts (all companies, company A only), two ZZ suppliers and ZZ contracts (notice in 10 days, ending in 20 with the notice passed, company B ending in 5, notice in 170, an inactive one, an ended one). Covers: NOTICE BY / notice passed, supplier, value and owner, soonest first, the far, inactive and ended ones left out, `days` honoured, company B hidden from an A-only analyst and a key narrowed to A (positive control: A's shown); `supplier_contact` through MCP lists B's contract for an all-companies key but **not** for a key narrowed to A (fails without the fix), and the War Room's call (no reader) still follows the analyst; offered to company-limited keys and Talk.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-contract-tools.php
```

## `tests/mcp-knowledge-reviews.php`

MCP expansion Wave 2 - `reviews_due` (`KnowledgeService::reviewsDueFor()`). Needs `FREEITSM_TEST_DATABASE`. 15 checks. Two ZZ companies made **first**, ZZ analysts (all companies, company A only), ZZ articles: the A-only analyst's overdue, soon, far, undated, draft and archived ones; someone else's; one in company B; one restricted to the other analyst by an access list. Covers: mine by default - overdue and due split, far / draft / archived left out, someone else's left out, the undated one counted, `days` honoured; `all` - others' with their owner, company B and the restricted article hidden from the A-only analyst (positive control: both shown to the analyst who may see them), a key narrowed to A, and a scope naming B not widening an A-only analyst; offered to company-limited keys and Talk.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-knowledge-reviews.php
```

## `tests/mcp-calendar-tools.php`

MCP expansion Wave 2 - `whats_on` (`CalendarService::eventsFor()`). Needs `FREEITSM_TEST_DATABASE`. 15 checks. Two ZZ companies made **first**, ZZ analysts (all companies, company A only), a ZZ contract in company B, ZZ events: a timed standup today with a room, a one-off all-day event 30 days ago with no end, an all-day training from yesterday to tomorrow, a meeting tomorrow, events in 5 and 10 days, and an all-day renewal today linked to the B contract. Covers: today's time range and place, the training (today inside it), **the old one-off all-day event NOT today** (the Watchtower trap), the B-linked event shown to one who sees B but not to an A-only analyst or a key narrowed to A (unlinked events still shown); tomorrow; the week with day headings, the 5-day one in and the 10-day one out, the training on each of its days; offered to company-limited keys and Talk.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-calendar-tools.php
```

## `tests/mcp-checklist-tools.php`

MCP expansion Wave 2 - `checklist_progress` (`ChecklistsService::progressFor()` / `readableTickets()`). Needs `FREEITSM_TEST_DATABASE`. 17 checks. Two ZZ companies made **first**, ZZ analysts (all companies, company A only), ZZ tickets (a starter with a blocking three-step checklist, one done with a recorded value; a confidential one with a recorded value; one in company B; one with no checklist) and a ZZ task with a two-step checklist; the ticket AI policy is put back after. Covers: progress, percentage, the block gate, who did a step and what was recorded, outstanding and mandatory steps; no checklist; the confidential ticket without its typed value under `block` (positive control: `allow`); company B not found for an A-only analyst or a key narrowed to A (positive control), a deleted ticket not found; the task's checklist, then not found once the task moves to company B; offered to company-limited keys and Talk.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-checklist-tools.php
```

## `tests/mcp-asset-tools.php`

MCP expansion Wave 2 - `asset_summary` and `warranty_expiring` (`AssetsService::findFor()` / `summaryFor()` / `warrantyExpiringFor()`). Needs `FREEITSM_TEST_DATABASE`. 21 checks. Two ZZ companies made **first**, ZZ analysts (all companies, company A only), a ZZ retired status, a ZZ person, ZZ assets (a laptop with tags, a holder, software and a warranty in 10 days; a longer hostname containing it; a lease ending in 20 days; a retired one; one whose warranty ended; one in company B) and ZZ software. Covers: the exact hostname beating the longer one, the details, the holder and due-back date, last user, software; by asset tag and service tag; several partial matches ask which; retired and ENDED wording; company B not found for an A-only analyst, a key narrowed to A, or a scope naming B for an A-only analyst (positive control); the warranty and lease list, soonest first, retired / ended / far ones left out, `days` honoured, company B left out for a key narrowed to A; both offered to company-limited keys and Talk.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-asset-tools.php
```

## `tests/api-logistics.php`

Logistics through the REST API (22 Dec 2026, #554), over the real web server. Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. 26 checks. ZZ API keys (full, read-only, none), a ZZ Location and asset. Covers: the three lists; create (201, Draft, its reference), a made-up direction refused; read with To, assets, links and history; 404 for an unknown id; PATCH changes what it names **and keeps what it does not** (the whole-form TRAP); not its company; search by tracking reference, an unknown filter refused (400); track; add an asset, dispatch, then no removing the asset and no cancelling (409 with the reason); received moves the asset to the To Location; acknowledge; link and unlink a ticket, an unlinkable type refused; a key without logistics (403) and a read-only key moving it (403). Removes everything in `finally`.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/api-logistics.php
```

## `tests/logistics-workflows.php`

Logistics in Workflows (22 Dec 2026, #554). Needs `FREEITSM_TEST_DATABASE`. 12 checks. **No transaction** - the engine writes through its own connection - so ZZ workflows and shipments, deleted in `finally`. Covers: `shipment.created` with the shipment and its company in the payload; `dispatched` once across two states that both mean In transit; `state_changed` for every move, with the old state; delivered and exception; `set_shipment_state` closing a shipment once it is received (which fires `shipment.closed` in turn); the module's rules still holding (a draft is not closed) and the step failing saying why. Counts only runs that matched (`status <> 'skipped'`).

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/logistics-workflows.php
```

## `tests/report-packs-logistics.php`

Report Packs: the Logistics blocks (22 Dec 2026, #554). Needs `FREEITSM_TEST_DATABASE`. 28 checks. A ZZ courier service, a ZZ purpose and six ZZ shipments in **March 2001** (no real shipment falls in the period), every expected figure worked out by hand in the file: created / dispatched / arrived / closed, late of judged (*2 / 3*), average days to arrive, in exception now (a before/after difference, as it ignores the period); courier performance for the service and for "no courier"; by purpose with its direction and by direction; the trend's series adding up per direction; delivery times newest first, on time / late / not judged; the list for created in the period, exception, overdue and open now; each toolbox item in the Logistics area with a title; and a **guard** that every toolbox area is in the designer's `AREAS` list (control: fails naming the area when its line is taken out). One transaction, rolled back.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/report-packs-logistics.php
```

## `tests/logistics-ai-tools.php`

Logistics' AI tools (22 Dec 2026, #554) - `search_shipments`, `get_shipment`, `logistics_attention` and `asset_lookup`'s shipment line, through `LogisticsService::companyWhere()`. Needs `FREEITSM_TEST_DATABASE`. 13 checks. A second ZZ company is made **first** (before `tenantCount()` caches), a ZZ draft shipment in each company and a ZZ asset; all in one transaction, rolled back. Covers: a key for every company sees both shipments; a key for one company sees only its own, and `get_shipment` refuses the other (positive control: reads its own); an empty company scope sees nothing and the attention counts are nought; the **screen** list still shows only the company being worked in; `asset_lookup` says nothing for an asset in no shipment, names the shipment once it is added, and says "locked" only once it is under way. The tools on a single-company install are in `tests/logistics.php`.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/logistics-ai-tools.php
```

## `tests/mcp-history-tools.php`

MCP expansion Wave 2 - `morning_check_history` (`MorningChecksService::historyFor()`) and `status_history` (`ServiceUptime::historyAll()`), plus a **guard**. 18 checks. The guard needs no database: it scans every PHP file for a lower-case `morningchecks_<table>` after `FROM`/`JOIN`/`INTO`/`UPDATE`/`TABLE` - the spelling that works on Windows and fails on Linux. With `FREEITSM_TEST_DATABASE`: ZZ checks (Backups: four clear days, one not clear with an instruction-like note, one 20 days ago; Disk space: three clear; one never recorded), a ZZ service with a two-hour outage, an hour of maintenance and a 60-day-old outage, and a second ZZ service with nothing. Covers: worst first, counts by status in Settings' order, days recorded, the last not-clear day with its note fenced and the instruction taken out, the 7-day window and `days`; the War Room's `morning_checks` still answering after the table-case fix; the **same uptime figure as `ServiceUptime::summaryFor()`** (the page), worst first, durations, maintenance not counted, the 30-day window and `days`; both offered.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-history-tools.php
```

## `tests/mcp-cmdb-tools.php`

MCP expansion Wave 2 - the CMDB assistant's read tools on `CmdbService`, and `ci_summary`. Needs `FREEITSM_TEST_DATABASE`. 21 checks. Two ZZ companies made **first**, ZZ analysts (all companies, company A only), a ZZ class with a required dropdown property (two options), a ZZ relationship type ("runs on" / "hosts", a failure of the target affects the source), ZZ CIs: SAN01, EXCH01 (runs on SAN01), a planned EXCH012 in company A and BAPP in company B (runs on A's SAN). Covers the assistant's `list_classes` (company A's count 3, B's 1), `get_class` (description, count, dropdown options; an unknown class), `list_objects` (searched, A's only), `list_relationship_types`, `list_asset_types`; `ci_summary` - the exact name beating a longer one, the verb and failure direction from each end, the company B CI counted not named for an A-only analyst, not found for an A-only analyst, a key narrowed to A, or a scope naming B (positive control), planned, several matches ask which; offered to company-limited keys and Talk.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-cmdb-tools.php
```

## `tests/mcp-domain-tools.php`

MCP expansion Wave 3 - `expiring_soon` (`DomainsService::expiringFor()`). Needs `FREEITSM_TEST_DATABASE`. 15 checks. Two ZZ companies made **first**, ZZ analysts (all companies, company A only), a ZZ status with alerts off, ZZ domains (one auto-renewing in 10 days with a certificate in 5 and one recorded by hand in 12; one lapsed 3 days ago; one in 200 days; one *Do not renew*; one under the quiet status; an internal one; a sub-domain; one in company B in 2 days). Covers: each kind with its wording, ENDED, soonest first, the left-out ones, an internal domain's certificate but not its registration, no sub-domain registration, `days`, company B hidden from an A-only analyst, a key narrowed to A and a scope naming B (positive control); offered to company-limited keys and Talk.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-domain-tools.php
```

## `tests/mcp-watchtower-tools.php`

MCP expansion Wave 3 - `alerts_now` (`wtAlertsNow()`). Needs `FREEITSM_TEST_DATABASE`. 12 checks. The test install's own data decides what is red, so the checks **compare** rather than expect counts: the tool's lines equal the red and amber lines of `wtExtCards()` (nothing added, nothing missed), red before amber; a ZZ urgent unassigned ticket in the Default company changes the answer and it still matches the cards; the wording, and the ticket subject never in it; `mine`/`team`. Then who is offered it: not `company_safe` - offered to an all-companies key and to Talk for an analyst who sees every company, **not** to a key limited to a company or to Talk for an analyst who sees only one.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-watchtower-tools.php
```

## `tests/mcp-workflow-tools.php`

MCP expansion Wave 3 - `workflow_failures` (`WorkflowRunsService::failuresFor()`). Needs `FREEITSM_TEST_DATABASE`. 13 checks. Two ZZ companies made **first**, ZZ analysts (all companies, company A only), ZZ workflows (one failing, one switched off, one fine) and ZZ runs: two failed and one aborted in company A (one error quoting an email address, one an instruction), a failure in company B, a failure with no company, a success, a failed dry run, an 8-day-old failure - every run's payload marked SECRET. Covers: the worst first with counts and trigger, the error fenced, "now switched off", successes / dry runs / old runs left out, the payload never sent, `days`; companies - an A-only analyst and a key narrowed to A see only A's, a key narrowed to B sees B's failure but **not** the no-company run (that needs every company), a scope naming B does not widen; offered to company-limited keys and Talk.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-workflow-tools.php
```

## `tests/report-pack-slides.php`

Slide decks, the PowerPoint export and Ask AI on a slide ([Slide decks - Developer Guide](Report-Pack-Slides-Developer-Guide)). Needs `FREEITSM_TEST_DATABASE` and Chrome. 26 PHP checks and 13 in the browser. The deck's design and `rpCleanDesign()` keeping a slide landscape; `rpAiFiguresText()` never giving a table's cells and cleaning chart labels; `rpAiCleanPlan()` dropping made-up blocks; someone without Tickets never offered a ticket block (the admin is - the control); Ask AI end to end against the stand-in AI server (`tests/ai-compatible/mock.php`, model `script`), with **a real ticket subject from the period checked for in everything sent to the AI** and shown to be in the designer's table (the control); then the real `zip-writer.js` and `render-pptx.js` build a package in Chrome, opened with `ZipArchive::CHECKCONS` and `DOMDocument`: every part, no `viewProps.xml`, slide size, escaping, character spacing, shapes, one picture per chart. Reporting AI settings are restored afterwards.

What it cannot prove is how PowerPoint itself draws the file - after changing `render-pptx.js`, open an exported deck in PowerPoint and compare it with the designer (the guide says how).

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/report-pack-slides.php
```

## `tests/mcp-report-pack-tools.php`

MCP expansion Wave 3 - `report_packs` (`rpListPacks()`). Needs `FREEITSM_TEST_DATABASE`. 7 checks. ZZ analysts (owner, friend, stranger) and two ZZ packs whose design holds a marked figure, one shared with the friend to view. Covers: the owner sees both as theirs with the description; the figure never appears; the friend sees only the shared one, with its owner; the stranger sees neither; search reads the description; the "no run history" line; offered (and to Talk).

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-report-pack-tools.php
```

## `tests/mcp-lms-tools.php`

MCP expansion Wave 3 - `training_due` (`lmsTrainingDueFor()`, `lmsTeamTrainingDueFor()`). Needs `FREEITSM_TEST_DATABASE`. 11 checks. ZZ analysts (a learner, a teammate, an LMS manager who is an administrator) in a ZZ team, a ZZ learning group of the two learners and ZZ courses: overdue by 5 days, due in 10 (in progress), due in 3 (finished by the learner), due today, in 200 days, no deadline. Covers: OVERDUE wording, in progress, **due today is due, not overdue**, finished / far / undated left out, overdue first, `days`; a learner refused the team view; the manager sees both people's (positive control) but not a finished course or the far one; offered (and to Talk).

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-lms-tools.php
```

## `tests/mcp-file-tools.php`

MCP expansion Wave 3 - `find_file` (`filesFindByName()`). Needs `FREEITSM_TEST_DATABASE`. 13 checks. ZZ analysts (both administrators - Files gives them nothing extra), ZZ folders (Infrastructure / Network granted to one; HR granted to the other; one in the recycle bin) and ZZ file rows (names only, no bytes). Covers: a file by part of its name with path, size and date; a wildcard; nothing from the recycle bin; a folder as its path; **not a file in a folder they cannot View, even as an administrator** (positive control: the person granted it); too short; every search audited; `filesFindByName()` returning the level, and `api/files/search.php` calling it; not `company_safe` - offered to an all-companies key, not to a company-limited one.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-file-tools.php
```

## `tests/mcp-wiki-tools.php`

MCP expansion Wave 3 - `search_wiki` (`ewSearch()`). Needs `FREEITSM_TEST_DATABASE`. 8 checks over the Engineering wiki pages that ship in git, with a ZZ administrator and a ZZ analyst. Covers: the handbook page *Standard parameters* found by its title words and ranked first; the same hits as the page's own search; every word must match; too short; a non-administrator refused by the handler; offered to an administrator's key and Talk, **not** to anyone else.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-wiki-tools.php
```

## `tests/mcp-diagram-tools.php`

MCP expansion Wave 3 - `find_diagram` (`DiagramSearch`). Needs `FREEITSM_TEST_DATABASE`. 8 checks. ZZ analysts (one with every module, one with the Network Mapper only), a ZZ CMDB class and item, ZZ network diagrams (v1 and its latest v2, both placing the item; a second by title) and a ZZ process map whose step names the item. Covers: the latest version only, with the item it shows; the process step; a diagram by its title; nothing found says what was searched; without the Process Mapper only network diagrams; not `company_safe` - offered to an all-companies key, not to a company-limited one.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-diagram-tools.php
```

## `tests/mcp-forms-tools.php`

MCP expansion Wave 1 - `requests_waiting` and `request_status`, over the approvals inbox's own `catalogueApprovalsList()` (*mine*, and the new *one*). Needs `FREEITSM_TEST_DATABASE`. 12 checks. A ZZ form needing approval, two ZZ analysts, a ZZ requester and three ZZ requests (waiting on me, waiting on the other analyst, approved), one with a ZZ answer; all removed. Covers: the request waiting on me listed with form and requester, the other two not, the answer never sent, the inbox agreeing (positive control: the other analyst sees theirs); `request_status` on a waiting request (on whom), an approved one (by whom), still no answers, an unknown number; both tools offered to Talk and to a key with no extra tick.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/mcp-forms-tools.php
```

## `tests/watchtower-calendar-today.php`

Watchtower's Calendar card counts what the Calendar page shows for today. Needs `FREEITSM_TEST_DATABASE`. 5 checks over ZZ calendar events, removed after: a one-off all-day event from 90 days ago with no end date is not today (fails before the fix); an all-day event today with no end is (positive control); an all-day event spanning today is; one that ended yesterday is not; a timed event today is.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/watchtower-calendar-today.php
```

## `tests/browser-extension-keys.php`

The browser extension's keys (`includes/extension_keys.php`, [design](Browser-Extension-Design)). Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. 41 checks. 49 checks. ZZ analysts and ZZ Software keys, removed; the policy, grace date and rate-limit settings put back. Covers: an old shared key still opening the summary with its date 30 days on, as *Everything*, its use recorded and counted for the banner; all three inventory endpoints still accepting a Software key (an empty report turned down, not the key) and recording an agent used it (positive control: before that the key opened the summary); that key then refused with the reason; a shared key refused after the grace date; the default policy refusing Connect, a non-admin unable to change it, the admin allowing one person; a personal key handed over once with only its hash stored; it opening that person's summary for Mine, an unknown scope meaning everything, listed for its owner only; the per-minute limit; refused when unticked, allowed under *Anyone*, refused under *Nobody* and when deactivated; another analyst unable to remove it, its owner removing it and it being refused; the notification bell (a ZZ notification listed with its title, unread and its link; read ones leave the count; never for a shared key); the cards FreeITSM describes (a title, dot and link on each, Tickets' open count and status links, no HTML, links are paths only, the About details, German titles for a German reader); the Connect page (published extension: Allow, no warning; another extension: a warning naming it; a web page or no state: refused; not allowed: told so; signed out: sent to sign in); everything logged.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/browser-extension-keys.php
```

## `tests/ai-door-tools.php`

System → AI tools (`includes/ai_tool_doors.php`). Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. 25 checks. Puts the `ai_door_tools` setting back as it was; a ZZ non-admin analyst and the ZZ log rows are removed. Covers: defaults (a sensitive tool off for Talk, an ordinary one on, Warbot has its tools, every shared and Warbot tool listed, a door a tool is not on shown as unavailable); a choice reaching each door (Talk's list, live voice, Warbot's list and a typed Warbot request refused with a sentence; positive control: an MCP key unaffected); only differences stored, a tick for an unavailable door ignored, changes logged, saving the same again changes nothing, back to defaults stores nothing; the page as an administrator (sensitive unticked, ordinary ticked, saved state shown) and the endpoint; a non-administrator can neither save nor open the page.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/ai-door-tools.php
```

## `tests/talk.php`

Talk (voice assistant stage 2) and the defences on ticket text. Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. 30 checks. No real AI: the test writes a ZZ fake OpenAI-compatible server (`zz_fake_ai_*.php`) into the install folder, points `voice_ai` at it and deletes it at the end. The defences on text (a link, an email address and an instruction-like sentence out, an ordinary request kept, the fence); off by default (endpoint 403, no page, no header microphone); System -> Talk switches it on for exactly the ticked analyst; no AI = says so; a question runs `my_tickets` as the person, links their ZZ ticket by id, counts once, and the AI was offered only read tools, told it can only read, and sent the earlier turns; the daily limit; `ticket_summary` cleaned and fenced, the hourly limit (same ticket again allowed, a second refused), the record; MCP's two levels (`ticket_text` = staff note only, `ticket_messages` = the customer's message, cleaned) and the record against the key on System -> Talk.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/talk.php
```

## `tests/talk-live.php`

Talk's OpenAI live voice (stage 2b). Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. 23 checks, against a ZZ fake OpenAI (`zz_fake_openai_*.php`, written into the install folder and deleted at the end) playing both `/v1/realtime/calls` (multipart) and `/v1/live/sessions` (JSON) - never the real OpenAI. The session each system is given (instructions, voice, the shared tools; gpt-live delegating to the backend model); connect sends the offer, the session and the key and returns the answer; refused when live voice is off, for a non-offer, without an OpenAI key, with no minutes left; retried without transcription when that part is refused; a wrong-key error masked; beats add minutes, capped; a tool asked for during a call runs as the person, a tool not theirs does not; System -> Talk saves only listed models and voices; the page shows the call button.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<install> php tests/talk-live.php
```

## `tests/news.php`

News, the service (26 Dec 2026, wiki News-Design stage 1). Needs `FREEITSM_TEST_DATABASE`. 55 checks. A second ZZ company made **first**, ZZ analysts (writer only, publisher, limited to one company), ZZ portal people, a ZZ People group, topics and templates; deleted in `finally`. Covers: every block cleaned to its shape (script and bad links dropped, limits); Write and Publish separate (a live story changed only with Publish); a limited analyst aiming only at their own companies and never at everyone; audiences (companies, groups, both); state from UTC times; a picture belonging to its story; reads and confirmations; templates. Control: `canAim` and the picture check broken give 5 FAIL.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/news.php
```

## `tests/api-news.php`

News through the REST API, over the real web server. Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. 49 checks. ZZ API keys (full, draft-only, read-only, none, one limited to a ZZ second company) and ZZ stories. Covers: topics and templates; write from a template (201); a bad time and an unknown template refused (422); read; 404; PATCH changes what it names and keeps the rest; pictures (multipart upload, the bytes, never through another story, never into another story's blocks); a key without `news.publish` cannot publish (403); publish, reads, delete refused while live (409), withdraw, delete with the picture file; the **RSS feed** (404 while off or with a wrong key, only stories for everyone, no blocks, Change stops the old address, the key never in `settings()`); a key limited to one company - 404 for a story aimed elsewhere, missing from its list, cannot write for everyone or another company, can for its own. Control: the key narrowing removed gives 4 FAIL. Puts the install's feed setting back.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/api-news.php
```

## `tests/news-ai-tools.php`

News' AI tools - `search_news`, `get_news_story`, `news_attention`. Needs `FREEITSM_TEST_DATABASE`. 13 checks. A second ZZ company made **first**, ZZ stories (a live policy asking for confirmation, overdue; one for the other company only; a draft); deleted in `finally` (`NewsService::save()` opens its own transactions). Covers: the tools and their Talk labels; a key for one company never finding or opening the other company's story; live by default, drafts on request; a story as plain text block by block; several matches ask which; the attention summary with the overdue policy.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/news-ai-tools.php
```

## `tests/report-packs-news.php`

Report Packs: the News blocks. Needs `FREEITSM_TEST_DATABASE`. 18 checks. A second ZZ company made **first**, ZZ stories put live on fixed **March 2001** dates (one scheduled in February that went up in March), ZZ people and reads; deleted in `finally`. Covers: the summary (published by when it went up, reads and confirmations in the period); the pack's company (stories for everyone and the company's own, the other company's only in "all companies"); the stories list; confirmations outstanding, overdue; the trend's two series; the toolbox items and the `news` area in the designer's `AREAS`.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/report-packs-news.php
```

## `tests/news-links.php`

News in the rest of FreeITSM: `entityLink`, the hover preview, recently viewed, the person page and Global Search / the command palette (over HTTP with a forged session). Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. 16 checks. A second ZZ company made **first**, a ZZ analyst who reaches only it, ZZ stories and a ZZ person. Covers: the link; the preview, and none for an analyst who cannot see the story; the trail dropping a story no longer visible; the person page's News to confirm card - waiting, drawn with its count, confirmed; search finding stories, and not one the analyst cannot see; the palette's icon, label and group. This test found the Major incidents search fault (row 3770).

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/news-links.php
```

## `tests/news-wiring.php`

News' workflow triggers, notifications and Watchtower card. Needs `FREEITSM_TEST_DATABASE`. 14 checks. **No transaction** - the workflow engine writes through its own connection - so a ZZ second administrator, a ZZ workflow and ZZ stories, deleted in `finally`. Covers: the triggers belong to News and offer the story's fields; a ZZ workflow on `news_story.published` runs with the story in its payload, filed under no company; the writer told when someone else publishes or withdraws, never about their own; the Watchtower figures equal the Dashboard's, the card is carried and mirrored for the browser extension, and is impersonal.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/news-wiring.php
```

## `tests/demo-news.php`

The News demo pack (System -> Demo data). Needs `FREEITSM_TEST_DATABASE` and the Core demo imported. 18 checks. A real ZZ story and topic the demo must never touch. Covers: import - eight stories in their states, one pinned, one asking for confirmation, one for one company; every block exactly what the editor would save; event dates from the day of the import; no fixed calendar dates; the 14 photos stored as pictures of their own stories with their files, credited "Photo by ... on Unsplash", CREDITS.md complete; the policy's confirmations; topics merged with the install's own by name. Remove - everything it made gone, the photo files and a picture someone added to a demo story too, the real story and topic untouched. Puts the pack back the way it found it.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> php tests/demo-news.php
```

## `tests/api-ticket-attachment-content.php`

Downloading a ticket's attachment through the REST API (#627), over the real web server. Needs `FREEITSM_TEST_DATABASE` and `FREEITSM_TEST_URL`. 13 checks. ZZ tickets, messages with real files under `tickets/attachments/ZZ627.../`, a note document in document storage, and three ZZ API keys (full; without `documents.download`; without ticket attachments read). Covers: a message file's bytes, as a download named after the file and never under the sender's content type (it claims `image/svg+xml`); the download recorded by `email_attachment_id` with its bytes; a note document's bytes; `source` required, the two kinds numbered apart; the two refused keys (403); an inline picture, another ticket's file and an unknown ticket (404); a stored path of `../../config.php` refused with nothing read, and a missing file (410). Control: the folder containment check taken out serves `config.php` (1 FAIL). Removes everything, files too, in `finally`.

```bash
FREEITSM_TEST_DATABASE=<throwaway db> FREEITSM_TEST_URL=http://localhost/<that install> php tests/api-ticket-attachment-content.php
```
