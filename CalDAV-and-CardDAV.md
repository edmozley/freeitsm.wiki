# CalDAV and CardDAV — syncing calendars and contacts with an open standard

**Status: parked.** Explored, understood, and not committed to being built. See [Blue sky thinking](Blue-Sky-Thinking) for what that means.

Raised by [mbsouth in #133](https://github.com/edmozley/freeitsm/issues/133), who runs SabreDAV for both calendars and contacts.

---

## 1. Two requests wearing one paragraph

They arrived together and they are not the same size at all, so this page treats them separately.

| | What it is | Size | Case for it |
|---|---|---|---|
| **CalDAV** | A read/write calendar protocol | Moderate, self-contained | Good, but partly already served |
| **CardDAV** | A contacts protocol — really, a request to stop keeping contacts in two places | Larger, and touches the person record | **Stronger** |

The second is the interesting one. The first is closer to being answered already than it looks.

---

## 2. CalDAV — the calendar half

FreeITSM already publishes an **iCalendar subscription feed** ([Ticket calendar sync](Ticket-Calendar-Sync)), which is the read-only half of what CalDAV does. Any client that speaks CalDAV also speaks iCalendar subscriptions, so somebody running SabreDAV can already get FreeITSM's scheduled work into their calendar today.

What CalDAV would add on top:

- **Writing back.** Move an appointment in your calendar and have the ticket's scheduled work move with it. That is the real prize, and it is also the whole difficulty.
- **Faster updates.** A subscription is polled on the client's own schedule — often hours. CalDAV can be pulled on demand.

The honest counter is that FreeITSM already has a two-way route, the Microsoft Graph push, and a second two-way route is a second set of conflict rules, a second set of "who wins when both sides changed", and a second thing to keep correct forever. The value of CalDAV is not that it does something new; it is that it does the same thing **without requiring one particular vendor**. That is a real argument — it is just not an argument about capability.

> **The reporter's fair observation.** He noted that "Microsoft solutions seem to be preferred". That is about the order things were built in rather than a preference: the Graph route was built first because it was what was being asked for, and the iCalendar feed exists precisely so that it is not the only option. The principle on record is that *"your calendar system is not implemented"* must never mean *"you get nothing"*.

---

## 3. CardDAV — the contacts half, and the better idea

Strip out the protocol and the request is this:

> **The people in FreeITSM are an island.** Every customer, partner and colleague already exists in one address book. Setting FreeITSM up meant typing a large number of them in a second time, and from that moment the two lists start drifting apart.

He also asked for something more specific and more sensible than "sync everything": scope it to **one group** in the address book — an `itsm` group — so FreeITSM receives the contacts that are relevant to it and not a personal address book of several thousand entries.

That scoping instinct is right, and it matches how FreeITSM already treats directories, which restrict what they import by search scope rather than swallowing the whole tree.

### The GDPR argument, decoded

He cites **Article 16** (the right to have your details corrected), **Recitals 64–66** and **Article 19** (telling everyone you passed the details on to).

The argument is practical rather than legal. If a customer can correct their own phone number in the self-service portal, and that correction flows back to the address book, then **the customer does the correcting instead of the service desk**. That is what *"we can leave that up to our customers"* means — it converts a manual obligation into a self-service one.

It is a good argument, and it is worth noticing what it actually requires: the **write-back** direction, which is the harder one. A read-only import of contacts does not help with Article 16 at all.

---

## 4. What already exists — and this is more than it sounds

FreeITSM has already built most of the shape of a contact sync, for LDAP and Active Directory. The person record in `users` already carries provenance:

| Column | What it records |
|---|---|
| `auth_provider_id` | Which external source this person came from |
| `directory_username` | Their identity in that source |
| `is_managed` | This record is owned by the source, not by hand |
| `last_seen_in_source` | When the source last confirmed they exist |
| `sync_missed_count` | How many consecutive runs have not seen them |

And `includes/directory_sync.php` enforces three rules that were expensive to learn and would be identical for any other source:

1. **Nobody is ever deleted.** Assets, tickets and handover documents all hang off `users.id`. Someone who has left is deactivated and keeps their history.
2. **A run that looks wrong changes nothing.** If a source suddenly returns far fewer people than last time, that is far more likely to be a misconfiguration or a slow replica than a redundancy round. A sanity brake stops the run rather than deactivating a company.
3. **Missing once is noise.** Nobody is deactivated on a single absence — `sync_missed_count` has to reach a threshold, and any sighting resets it.

There is also a **preview mode that runs the identical code path** and writes nothing, so what an administrator is shown is what would happen rather than a separate estimate that can drift from it.

**None of that would need rebuilding.** A CardDAV source would reuse the entire policy layer. See [Directory sync](Directory-Sync) and [Importing people from a directory](Importing-People-from-a-Directory).

---

## 5. The catch — CardDAV is not "a third flavour"

It is tempting to read the above and conclude this is a small job, so this section exists to stop that.

[Extending directory sync §2](Extending-Directory-Sync) documents how to add another kind of directory, and every one of its extension points assumes **LDAP is the transport**:

- the configuration columns are named `auth_providers.ldap_attr_*`;
- `dsyncFetchPeople()` pages results using `LDAP_CONTROL_PAGEDRESULTS`;
- identity handling is `objectGUID` versus `entryUUID`, both LDAP concepts;
- `manager` is assumed to hold a distinguished name.

CardDAV is HTTP and vCard. It has no DNs, no paged LDAP controls, and its identity is a URL plus an ETag. So the work is **a new fetch-and-map layer under an existing policy layer** — genuinely smaller than starting from nothing, and genuinely larger than adding a flavour. Anyone estimating this should read that section first and price the transport honestly.

There is a second, quieter catch: the test fixture. `docker/ldap-test/` runs Samba AD and OpenLDAP side by side precisely so a new flavour cannot be added blind. A CardDAV source would need its own equivalent, or it ships untested against a real server.

---

## 6. The fork that decides the size

Everything above collapses into one question, and it is the reporter's to answer:

| | What it does | Cost | Serves the GDPR argument? |
|---|---|---|---|
| **One-way** (address book → FreeITSM) | Stops contacts being typed twice, and keeps them current | Much smaller. Reuses the whole policy layer | **No** |
| **Two-way** (also FreeITSM → address book) | The above, plus customers maintaining their own details | Much larger — conflict rules, precedence, what happens when both sides change | **Yes** |

One-way probably delivers most of the day-to-day value. Two-way is what he actually argued for.

---

## 7. The prerequisite nobody mentioned

Before any of this, there is a gap inside FreeITSM itself.

**The self-service portal does not let people edit their own contact details.** A signed-in requester can change their password, their theme, and their preferred name — and that is all. Not phone, not mobile, not job title, not department, not office.

So the self-service rectification the whole GDPR argument rests on **does not exist yet locally**, before any question of syncing it anywhere.

That is worth separating out, because it is:

- small, compared with everything else on this page;
- useful to every installation, whether or not CardDAV is ever built;
- a strict prerequisite for the two-way case.

If any part of this page is ever acted on, **that is the piece to do first**, and it can be done on its own merits.

---

## 8. A phase order, if it were ever built

1. **Let a portal user maintain their own contact details.** Independently useful. Prerequisite for everything below.
2. **Read-only CardDAV import**, scoped to one group, reusing the directory-sync policy layer. Delivers "stop typing contacts twice".
3. **Write-back of the fields a person owns about themselves** — phone, mobile, job title. Deliberately not everything: the fields the *service desk* owns should not be overwritten from outside.
4. **CalDAV**, as a separate piece, on its own argument.

Phase 3 is where the conflict rules live, and it should not be started until 1 and 2 have been in use long enough to know what actually drifts.

---

## 9. Why it is parked

- **Uncertain demand.** One request, from one installation, from somebody already running a DAV server. That is a real need and not yet evidence of a common one. CalDAV and CardDAV are the sort of thing that either matters enormously to a site or not at all.
- **Complexity versus reward** for the two-way half specifically. A second bidirectional sync route is a permanent maintenance commitment, and the failure modes of a contact sync that gets precedence wrong are worse than not having one: silently overwriting a corrected phone number is harder to notice, and harder to undo, than never importing it.
- **The cheap half is not blocked by any of this.** Phase 1 needs no protocol work at all, which weakens the case for treating the whole thing as one project.

**Being here is not a rejection.** The analysis is on record so it does not have to be re-derived.

---

## 10. What would revive it

- A second and third installation asking for it, particularly ones **not** already running a DAV server — that would move it from "an idea looking for a need" to a gap.
- Phase 1 shipping on its own merits, which removes the prerequisite and makes phase 2 much smaller.
- A concrete answer to §6 from somebody who would actually use it. One-way alone would change the size of this page considerably.
- Interest in CalDAV specifically from anyone who cannot use the Microsoft Graph route, which is the argument that route cannot answer.

---

## See also

- [Directory sync](Directory-Sync) — the existing import, and the three safety rules
- [Extending directory sync](Extending-Directory-Sync) — §2 in particular, before estimating anything here
- [Importing people from a directory](Importing-People-from-a-Directory) — the administrator's view
- [Ticket calendar sync](Ticket-Calendar-Sync) — both calendar routes as they stand today
- [#133 The calendar subscription returned an empty calendar](Issue-133-Calendar-Feed-Returned-No-Events) — the bug this request arrived alongside
- [Blue sky thinking](Blue-Sky-Thinking)
