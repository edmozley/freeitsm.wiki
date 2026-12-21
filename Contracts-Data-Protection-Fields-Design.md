# Contracts: data processing agreements, TOMs, third-country transfers and field explanations - Design

**Status: BUILT** (21 Dec 2026, for 7.2.0 - user page [Contracts - Data protection](Contracts#data-protection-720-569), [developer guide](Contracts-Data-Protection-Developer-Guide), [guide with screenshots (PDF)](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/guides/Data-Protection-On-Contracts-Guide.pdf)). Was **AGREED** (18 Dec 2026 - @Dr4inder answered every question). Was **PROPOSAL** (17 Dec 2026) - for [#569](https://github.com/edmozley/freeitsm/issues/569), raised by @Dr4inder. The German wording part of #569 (**Ausschreibung** throughout) is **built** - see the changelog for the next release. The rest is below, as built.

## The request

When reviewing a supplier contract, see which data protection agreements and safeguards have been reviewed, what is still open and where the evidence is - without reading the contract text.

- **DPA** (German *Auftragsverarbeitungsvertrag, AVV*): required? (not assessed / yes / no), status (outstanding / received / signed), date signed, document or DMS link.
- **TOMs** (*technische und organisatorische Maßnahmen*): review status (not assessed / requested / received / reviewed / not applicable), last review date, evidence link.
- **Third-country transfers** (*Drittlandübermittlungen*): not assessed / yes / no; if yes, one or more destination countries, each with its mechanism (adequacy decision, standard contractual clauses...) and a link.
- Independent of the existing **personal data** and **DPIA** fields (a signed DPA with no third-country transfer is valid). Existing contracts start **not assessed**. Reuse contract permissions and document links.
- **ⓘ explanations** beside unfamiliar labels throughout Contracts - on hover, keyboard focus or tap, dismissible, localised; explaining what to enter, not just the acronym.

## What exists today

Under **Terms & data protection**: whether personal data is shared, DPIA required + link, terms status, DMS link. Help text exists on the help page, not beside the fields.

## The proposed shape

1. **Data protection** section on the contract form and view (in Terms & data protection), with the three groups above exactly as asked. Countries from the install's country list; mechanisms from a short list (*Adequacy decision*, *Standard contractual clauses*, *Binding corporate rules*, *Derogation (Art. 49)*, *Other*) - a dropdown, never typed text.
2. **Open items at a glance**: the contract list gets a filter *Data protection: open* (DPA required but not signed, TOMs not reviewed, a transfer without a mechanism), and the contract view shows a small summary line.
3. **ⓘ buttons**: one shared component (`button` with `aria-describedby`, opens a small popover on click/tap/focus, Esc closes) used beside *Terms*, *DPIA*, *DPA*, *TOMs*, *DMS*, *Third-country transfer* and *Personal data shared*. Texts in `lang/`, so every language gets them; the German ones in German legal terms (AVV, TOM, DSFA).
4. Workflow conditions and the REST API carry the new fields, like the existing ones.

## What changes for existing installs

Nothing: every contract starts **Not assessed**; the ⓘ buttons only add text.

## Settings

None needed - the fields are optional. (If a team never uses them, a Contracts -> Settings tick *Show data protection fields* could hide them - see question 3.)

## Stages

1. The fields, schema, form, view, REST, history.
2. The *open* filter and summary line.
3. The ⓘ component and its texts in Contracts (then reusable elsewhere).

## Questions

1. **TOMs - per contract or per supplier?** TOMs are usually the supplier's, reviewed once and reused for every contract with them. *My recommendation: per supplier, shown on each of its contracts, with an optional per-contract override.*
2. **DPA - same question**: many suppliers have one DPA covering several contracts. Per contract (as asked), or per supplier with a per-contract override? *Closest to GDPR practice: the DPA is tied to the processing, which usually means the contract; my recommendation: per contract, as you asked.*
3. **A tick to hide the section** for teams that never record data protection - wanted, or always shown? *My recommendation: always shown, collapsed when everything is Not assessed.*
4. **Review reminders** - should *TOMs last reviewed* raise a reminder after N months (Watchtower / workflow)? *Closest to ITIL (information security management: controls are reviewed on a schedule): yes. My recommendation: yes, 12 months, as a setting.*

## Decisions

| Date | Decision | Options | Picked | Why | Who |
|---|---|---|---|---|---|
| 17 Dec 2026 | German wording built straight away | design / build | build | a wording change, no decision needed | me |
| 17 Dec 2026 | Mechanisms as a fixed dropdown | typed / dropdown | dropdown | house rule: no typed config | me |
| 18 Dec 2026 | Q1: TOMs | per contract / **per supplier, shown on each contract, with a per-contract override** | per supplier + override | TOMs are the supplier's, reviewed once for all its contracts | @Dr4inder |
| 18 Dec 2026 | Q2: DPA | per contract (first asked) / **per supplier, with the same per-contract override** | per supplier + override - changed from the first ask | in practice a DPA is one framework agreement covering everything a supplier processes; contracts under it come and go, and the override covers the occasional contract with its own DPA | @Dr4inder |
| 18 Dec 2026 | Q3: hide the section | a tick to hide / **always shown, collapsed while everything is Not assessed** | always shown, collapsed | | @Dr4inder |
| 18 Dec 2026 | Q4: TOM review reminder | none / **after N months, 12 by default** (a Contracts setting) | yes, 12 months | closest to ITIL information security management: controls reviewed on a schedule | @Dr4inder |
| 18 Dec 2026 | Third-country transfers | per supplier / per contract | **per contract**, as asked | a transfer belongs to the processing; nobody asked to move it | me |
| 20 Dec 2026 | Country names | a countries table / **the list intl knows, named in the reader's language** | intl | FreeITSM has no country table; ISO codes are stored, names follow the reader's language for free | me |
| 20 Dec 2026 | Where the open rules live | PHP only / **PHP plus the same rules in SQL, tested to agree** | both | the list filter must work in SQL; a test keeps the two copies identical | me |
| 21 Dec 2026 | Explanations | a help link / a hover title / **an ⓘ button opening a short text** | ⓘ button | works on touch and keyboard (a hover title does not), keeps the form uncluttered; shared component so any module can use it | me |
| 21 Dec 2026 | Where an open tip is drawn | inside the form / **moved to the page body, fixed beside its button** | body | the form card clips its content and hid the tip completely | me |
