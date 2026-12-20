# Domains monitoring improvements - Design

**Status: AGREED (18 Dec 2026) - BUILT (20 Dec 2026), in the next release** - for [#551](https://github.com/edmozley/freeitsm/issues/551), raised by @srinivasansanthosh. User page: [Domains](Domains#accepting-a-finding-on-purpose-551); internals: [developer guide §8.4-8.7](Domains-Developer-Guide#84-dkim-not-published-vs-waiting-for-its-key-551); [guide with screenshots (PDF)](https://github.com/edmozley/freeitsm/wiki/guides/Domains-Monitoring-Improvements-Guide.pdf).

## The request

From running Domains on real domains, @srinivasansanthosh suggested:

1. **Certificate Transparency** - a bell notification when a new certificate is found; tell routine renewals apart from new host names or issuers; separate history from what is deployed now; remove duplicates (one certificate in several logs).
2. **DKIM diagnostics** - say whether a selector's CNAME is missing or whether the CNAME exists but its target does not publish a key yet (Microsoft 365 key rotation); maybe selectors on sending subdomains.
3. **Intentional exceptions** - a domain classed as *Redirect* that still receives mail loses points for its MX record, although that is on purpose during a business transition.
4. *(built)* "Not checked yet" after a check that found no certificate.
5. *(built)* A cost change written to history on every save.
6. A. *(built)* Stop security checks on domains being let go. B. **Registry vs registrar expiry** - in the renewal grace period the registry already shows next year's date (auto-renew), while the registrar says the domain has expired; a refresh overwrites the date typed in by hand.

## What is already done

Built after 6.7.0, in the next release:

- **4** - the Certificates tab says *"Checked {date} - no website certificate was found on this domain"* once a check has run.
- **5** - costs are kept with two decimals, so an untouched cost writes no history.
- **6A** - a status can switch off **Run security checks** (Domains -> Settings -> Statuses). Registration lookups carry on. See [Domains](Domains#alerts).

## What exists today

- CT: `domainCtScan()` (`includes/domains/watch.php`) asks crt.sh weekly and stores each certificate once per `crtsh_id` in `domain_certificates`, with **New** and **Mark all seen**. A workflow trigger exists for a new certificate; **there is no bell notification**. crt.sh gives a precertificate and the final certificate as two entries, which is most of the "duplicates".
- DKIM: `includes/domains/checks.php` looks up `<selector>._domainkey` and reports `dkim_selector_missing` (warn, -5) whether the CNAME is missing or its target has no key - the two cases share one message.
- Purpose: `primary`, `secondary`, `email_only`, `campaign`, `redirect`, `defensive`, `parked`. Non-mail purposes are graded for having MX.
- Expiry: `applyLookup()` writes the registry's expiry date over `expiry_date`.

## The proposed shape

### 1. Certificate Transparency

- **Group duplicates:** treat a precertificate and its final certificate (same serial number, or same names + issuer + validity) as **one row**, showing how many log entries it has.
- **Renewal or new?** Each new certificate is labelled:
  - **Renewal** - same host names and same issuer family as a certificate already seen. Quiet: no bell.
  - **New name** - a host name never seen before. Bell + workflow trigger.
  - **New issuer** - names seen before, but an issuer never seen for this domain. Bell + workflow trigger.
- **Bell notification** to the domain's owner for *New name* and *New issuer* only, through the existing notifications (each person can switch it off in Preferences).
- **History vs now:** the CT list gets a filter, *Current* (not yet expired) / *All*, defaulting to *Current*; expired short-lived certificates fold away.

### 2. DKIM

- Two separate findings instead of one:
  - **Selector not published** - no CNAME/TXT at `<selector>._domainkey` (as today, warn).
  - **Selector waiting for its key** - the CNAME exists, but its target publishes no key. Info, not a deduction, with advice: *"Microsoft 365 publishes the key only after DKIM is switched on for the domain, or after a key rotation - check Microsoft Defender -> Email authentication -> DKIM."*
- **Selectors on sending subdomains:** the DKIM selectors field accepts `selector@subdomain` (for example `s1@mail`), checked at `s1._domainkey.mail.<domain>`.

### 3. Intentional exceptions

A per-domain **"Accept this finding"** button on any warning or failure in the Security tab: it asks for a reason and an optional review date, takes the deduction off the grade, and keeps the finding visible, greyed, with the reason, who accepted it and when. When the review date passes, the finding counts again and the owner is told. Nothing new to configure; it works for the redirect-with-mail case and for any other deliberate setup.

### 6B. Registry vs registrar expiry

Keep both dates:

- **Registry expiry** - from the lookup, as today.
- **Registrar expiry** - typed in by hand (optional), never overwritten by a lookup.
- When the registrar date has passed but the registry date has not, the domain shows **In grace period** (amber) and expiry alerts follow the registrar date. With no registrar date, nothing changes.

## Settings

| Setting | Level | Default |
|---|---|---|
| Bell for new CT names / issuers | User preferences (per person, the existing notification switches) | On |
| CT list shows | Remembered per person | Current |
| Accepted findings | Per finding, per domain | - |
| Registrar expiry | Per domain | Empty (today's behaviour) |

## Stages

1. DKIM split + subdomain selectors (small).
2. Accept a finding (medium).
3. CT grouping, renewal/new labels, bell (medium).
4. Registrar expiry + grace period (medium).

## Not in this

- Separate fields for web / inbound mail / outbound mail per domain (as @srinivasansanthosh suggested, more fields than the case needs - point 3 covers it).
- Sending anything new outside the install: crt.sh and DNS are already used.

## Questions

1. **CT alerts** - bell only for *New name* and *New issuer*, silent for renewals - right? Or would you also like a weekly digest of renewals?
2. **Accepting a finding** - should it need a review date (so nothing is accepted forever), or be optional? *Closest to ITIL: a review date - ITIL's risk management treats an accepted risk as something reviewed on a schedule.* My recommendation: optional, with 12 months suggested.
3. **Who may accept a finding** - anyone who can edit the domain, or a separate permission? My recommendation: anyone who can edit it; the reason and the name are kept.
4. **Registrar expiry** - when both dates are known, should alerts follow the registrar date (the one you must act on)? My recommendation: yes.
5. **DKIM on subdomains** - is `selector@subdomain` in the existing field clear enough, or would you prefer a small table of selectors?

## Decisions

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 17 Dec 2026 | Points 4, 5 and 6A built straight away | design first / build | build | small and clear; 6A is a per-status tick, on by default, so nothing changes on upgrade | me, house rule "configurable where opinions differ" |
| 17 Dec 2026 | 6A pauses checks and watches, not registry lookups | pause all monitoring / checks only | checks + watches | the registration must still be followed until the domain is released, as the requester asked | me, from the request |
| 18 Dec 2026 | CT alerts: a bell for New name and New issuer only; renewals stay in the history, no digest | bell for all / new only / weekly digest | new only, no digest | keep alerts on unexpected issuance | @srinivasansanthosh |
| 18 Dec 2026 | An acceptance belongs to the specific finding; a material change means reassessment | inherit / reassess | reassess - the match is the finding's key and identifying details | the requester's point; evidence is kept | @srinivasansanthosh |
| 18 Dec 2026 | Who may accept a finding | anyone who can edit / owners | the domain's owner or technical contact analyst (and administrators), as a setting (default) - or anyone who can edit | the requester asked for owners; administrators added so a domain with no owner is not stuck; a setting because teams differ | @srinivasansanthosh + me (setting) |
| 18 Dec 2026 | Reminders follow the registrar date when both are known; registry date visible, used when there is no registrar date | registry / registrar | registrar | it is the date you have to act on | @srinivasansanthosh |
| 18 Dec 2026 | DKIM on subdomains | a selector table / selector@subdomain | selector@subdomain, with an example in the field's hint | clear enough, no new UI | @srinivasansanthosh |
| 18 Dec 2026 | Review date on an acceptance | required (*Closest to ITIL* - risk acceptance is reviewed on a schedule) / optional | optional, a year ahead pre-filled | not answered against my recommendation; pre-filling keeps most acceptances reviewed | me |
| 20 Dec 2026 | A renewal is stored as already seen | new until marked seen / seen | seen | the issue was the noise of short-lived certificates; a renewal is history, not news | me, while building |
| 20 Dec 2026 | expiry_date stays the date everything uses; the registrar date overrides it while set | change every query / one column follows the other | one column follows | alerts, calendar, Watchtower, list and REST all keep working unchanged | me, while building |
| 20 Dec 2026 | In grace is still an F (reg_grace) | a warning / F | F | it is expired where it must be renewed; the wording says what it is | me, while building |
| 20 Dec 2026 | Acceptances are applied when the domain is read as well as when checked | at check only / also on read | also on read | a check stored before #551 has no match - nobody could accept until the next check | me, from the screen test |
