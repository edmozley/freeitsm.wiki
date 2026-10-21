# Asset type profiles, connected assets and inventory freshness - design (#200)

> **Status: proposal - nothing here is built yet.** This page sets out what I plan to build for [issue #200](https://github.com/edmozley/freeitsm/issues/200), and why, written before any code so the approach can be checked first. Comments on the issue are welcome. The open decisions are in [section 8](#8-open-decisions).

**The request**, from [issue #200](https://github.com/edmozley/freeitsm/issues/200) (raised by @Dr4inder):

> *"The asset detail view remains strongly oriented towards computers. Other asset types can display fields and tabs that are irrelevant to their purpose. For example, a monitor does not normally need Windows-specific information or a Device Manager tab."*

## In plain words

FreeITSM already lets you decide which **custom** fields each asset type records - a monitor can have Screen size and Resolution, a printer can have Toner model. What it does not let you decide is which of the **built-in** details and tabs a type shows. Every asset, whatever its type, gets CPU, memory, operating system, build number and BIOS version on its Key info tab, and a Devices and a Software tab beside it. On a monitor those are always empty, and an empty box cannot tell you whether the information does not apply, was never collected, or was collected and really is empty.

The request has four parts. In order of priority:

1. **Asset type profiles** - per type, choose which built-in sections and which tabs are shown. A monitor gets a focused page; a computer looks exactly as it does today.
2. **Inventory freshness** - for each inventory section (software, disks, network adapters, devices), say which tool supplied it, when it was observed, and whether it is current, stale, empty or never collected.
3. **Connected assets** - a monitor connected to a computer, visible from both ends, with where the connection was seen and its history.
4. **Reconciliation you can review** - ambiguous matches and protected manual values shown to a person, rather than handled silently.

Each part is useful on its own and can ship in its own release.

---

## 1. Is this a natural extension, or a second system?

This was the first question I asked of the request, because the risk with a feature like this is real: a "profile" that grows its own field designer, its own required-field rules and its own layout engine would be a second custom-fields system bolted beside the first, and the two would disagree. That is the outcome to avoid.

It does not have to go that way, because every part of the request lands on something that already exists:

| The request | What it extends | Why it fits |
|---|---|---|
| Fields per type | **Custom fields are already per type** - a field goes in a set, a set goes on a type (`asset_type_field_sets`) | Profiles add the *built-in* half to the same per-type settings. Custom fields do not change at all |
| Tabs per type | The asset page's fixed tab strip | A list of tab switches per type, stored the same shape as the type's field sets |
| Inventory freshness | **`asset_inventory_sections` already stores `observed_at` and `imported_at` per source and section** (#194, 3.12.0). The "Inventory sources" panel was an agreed follow-up from #194 | The data is already being recorded for REST sources; this shows it, and teaches the agent to record it too |
| "Not applicable" | Nothing today | Comes free from part 1: a tab the type's profile hides *is* "not applicable" |
| Connected assets | Nothing that fits (see [section 5](#5-part-c---connected-assets)) | A new, small table - deliberately separate from custody and from the CMDB |
| Reconciliation | **The resolver already refuses to guess** - `resolveAssetIdentity()` will not pick between two assets sharing a serial, and will not let a reused hostname write a new serial onto an old laptop ([developer guide](Asset-Reconciliation-Developer-Guide)) | The judgement already exists; what is missing is a list a person can review |

So the rule for the whole design is: **profiles decide what is shown, never what is stored, never what is required, and never who may write.** Fields stay in one system (custom fields), required stays where it is (on a field's place in a set), permissions stay in roles, and inventory keeps writing whatever it reports. A profile is presentation only.

---

## 2. What FreeITSM does today

Mapped from the code at 3.13.0, not from memory:

| The request needs | Today | Verdict |
|---|---|---|
| Custom fields chosen per type, reusable across types | Fields, sets, sets on types, sets on single assets; required per placement; values kept when a set is removed ([Custom asset fields](Custom-Asset-Fields)) | ✅ Have it |
| Hide built-in fields per type | Key info always shows Manufacturer, Model, Service tag, Name, CPU, CPU speed, Memory, Operating system, Feature release, Build number, BIOS version, First seen and Last seen | ❌ Fixed for every type |
| Choose and order tabs per type | Key info, Financial, Devices, Software, Tickets, Contracts, (Projects), Documents - the same strip on every asset | ❌ Fixed for every type |
| Add dialog without computer fields | The Add dialog **already** leaves out the hardware details the agent reports, and shows the chosen type's custom fields | ✅ Have it |
| Required built-in fields | None are required except the name | ⚠️ See [decision 2](#8-open-decisions) |
| Inventory source per row | Software and disk rows show their source; network adapters and physical disks do not | ⚠️ Partial |
| Observed and imported time per section | Stored in `asset_inventory_sections` - **for REST sources only**. The agent writes none, so for most installs the table is empty | ⚠️ Recorded, never shown |
| Whole-asset freshness | First seen, Last seen, "Never reported", amber after 7 days | ✅ Have it, per asset not per section |
| A failed section recorded | The REST import answers `failed` for a section in its response; nothing is kept | ❌ Not stored |
| "Devices: 0" vs "never collected" | The tab count is 0 either way | ❌ Indistinguishable |
| Connected assets | A custom field of type *Link to something else* can point at another asset - one way, read-only on the page, no history. The CMDB's "connects to" relationship links configuration items, not assets | ❌ Nothing fits |
| No merging on weak identifiers | Serial first; a hostname match only if it cannot contradict the serial; two assets sharing a serial are never guessed between | ✅ Have it |
| Ambiguous matches visible | `resolveAssetIdentity()` returns `ambiguous`, but no caller shows it to anyone | ❌ Flagged, never surfaced |
| Protected manual values | A hand-edited Manufacturer or Model on a reporting machine is overwritten by the next sync; the page warns when you edit it (#1143) | ❌ None |
| Normalised manufacturer names | None | ❌ None |

---

## 3. Part A - asset type profiles

### What an administrator sees

**Assets → Settings → Asset types**, open a type, and a new **Layout** section beside its name and icon:

- **Sections shown on Key info** - a tick per built-in section, in a fixed order:

| Section | Built-in fields in it |
|---|---|
| Identity | Name, Asset tag, Type, Status, Location (always shown - see below) |
| Make and model | Manufacturer, Model, Service tag |
| Hardware | CPU, CPU speed, Memory |
| Operating system | Operating system, Feature release, Build number, BIOS version |
| Reporting | First seen, Last seen (and *Never reported*) |
| Storage | Logical drives and physical drives |

- **Tabs** - a tick per tab (Financial, Devices, Software, Tickets, Contracts, Projects, Documents, and Connected once part C exists) and drag to reorder. **Key info is always first and always shown.**

Custom field sets carry on exactly as now, attached under **Settings → Custom fields**. Nothing about them changes. The Layout section links there (*"This type also records 2 sets of custom fields"*) so the whole picture of a type is one click away.

**A new type, and every existing type, starts with everything ticked**, so no install looks any different until someone changes a type (acceptance criterion 9). A *Start from* menu fills the ticks from a sensible preset - Computer, Peripheral, Network equipment, Mobile, Other - which is a shortcut for ticking boxes, not a hard-coded restriction: the result is just ticks, and you can change any of them.

### Why sections, and not a field-by-field layout designer

The request asks to *"arrange fields into meaningful sections and control their order"*. I am proposing **fixed sections you can switch on and off**, not a designer where any built-in field can be dragged anywhere, for three reasons:

1. **It is the Frankenstein line.** A designer that moves built-in fields around, mixes them with custom fields and renames sections is a second field system. Custom fields already have sets for grouping and ordering - that is the place to arrange things.
2. **The built-in fields come in natural groups.** Nobody wants CPU without memory, or the operating system without its build number. Switching the group answers the monitor case completely.
3. **Every surface that shows a built-in field would have to learn the layout.** The asset page on the desktop and on a phone today, and anything that prints an asset later. Section switches are one check each; a free layout is a renderer each.

If a single built-in field genuinely needs hiding on its own later, a per-field switch inside a section can be added without redoing this.

### The rules

- **Presentation only.** Hiding a section or tab never deletes, blocks or ignores anything. The agent, Intune and REST imports write exactly what they write today, and the REST API returns every field whatever the profile says. Acceptance criteria 4 and 8, and the request's own *"must not silently stop authorised inventory imports"*.
- **Identity is never hidden.** Name, asset tag, type, status and location are how an asset is found, scanned and reported on.
- **Hidden data is never invisible data.** If an asset holds values in a section its type hides - a computer given the wrong type, or a monitor somebody typed a model into under Hardware - Key info shows one quiet line, *"This asset has details its type does not show - Show them"*. Otherwise changing a type's profile could hide information nobody knows is there.
- **The table view is not affected.** It lists every type at once, and its columns are each person's own choice. A profile decides what one asset's page shows, not what the estate table offers.
- **Changing an asset's type** changes which sections and tabs it shows, and nothing else. The values stay (criterion 4). This also settles one of the open questions on the [custom fields developer guide](Custom-Asset-Fields-Developer-Guide#11-owed) for built-in values.
- **Companies.** A profile belongs to the type, so a global type has one layout for every company, and a company that wants a different layout makes its own type - which is how types already work for multi-company installs.
- **Permissions.** Editing a type's layout uses the existing *asset types* right. Nothing new.

### Storage

One small table, the same shape as `asset_type_field_sets`:

```
asset_type_layout
  asset_type_id   INT     -> asset_types.id, cascade
  item_kind       'section' | 'tab'
  item_key        'hardware', 'devices', ...   (a fixed list in code)
  is_shown        TINYINT
  sort_order      INT
  UNIQUE (asset_type_id, item_kind, item_key)
```

**No row means shown**, so existing installs need no migration and a tab added in a later release appears on every type until someone hides it.

### Surfaces that must honour it

The asset page, on the desktop and on a phone (one page, `asset-management/index.php`). Search, the table, exports, handover columns, the REST API and the dashboard are deliberately **not** affected (they are estate-wide or machine-facing). A built-in field added to the page later goes into one of the sections, so it is covered by the same switch.

---

## 4. Part B - inventory sources and freshness

### What a person sees

The Devices, Software and Key info Storage areas each get a one-line status above their list, and Key info gets an **Inventory sources** panel listing each source that reports this asset:

| State | Shown as | When |
|---|---|---|
| Not applicable | The tab is not there | The type's profile hides it (part A) |
| Never collected | *"No device information has been reported for this asset"* | No source has ever sent this section |
| Collected, empty | *"Reported empty by the agent, 3 hours ago"* | A source sent the section with no entries |
| Current | *"From the agent, observed 3 hours ago"* | Observed within the staleness window |
| Stale | The same, in amber | Older than the window (7 days, the same as Last seen and Watchtower) |
| Failed | *"The last import of this section failed: ..."* in red | The last attempt for this section failed |

This is what makes *"Devices: 0"* honest: the badge shows a dash for never collected and 0 only for a real empty report.

### What has to change underneath

- **The agent records its sections** in `asset_inventory_sections`, as REST sources already do. This is the *"one implementation, for now two"* follow-up from [#194](API-Inventory-and-Evidence-Design#9-as-built-3120). The agent observes what it reports at the moment it reports it, so its observed and imported times are the same - which is correct.
- **A failed section is recorded**: `last_error` and `last_attempt_at` columns on `asset_inventory_sections`, set on failure and cleared on success. The data from the last good import stays, and is shown with its own, older, observed time.
- **Importing an old observation never makes data look new**: the panel shows `observed_at`, never the import time, as the age. This is already how #194's import stores it.
- **A failed or partial scan is never treated as "everything was removed"** - already true for the agent (it skips an empty section) and for REST (sections are explicit). Nothing to change; the panel just says so.

---

## 5. Part C - connected assets

### Why not one of the two things that already link assets

- **A *Link to something else* custom field** is a property: one asset pointing at one other, set by hand, no history, one direction. It is the right tool for *"replaced by"* or *"spare for"*. A monitor that moves between desks and is reported by a scanner needs history, a source and both directions - turning a field into that would bend it out of shape.
- **The CMDB's relationships** are between configuration items and carry impact (*"if this fails, that is affected"*). The request is explicit that *"an observed peripheral connection should not automatically imply a service outage relationship"*, and assets are not CMDB items.

So connections get **their own small table**, and each of the three ideas keeps one meaning: a link field is a fact about an asset, a CMDB relationship is a service dependency, a connection is a physical attachment.

### What a person sees

A **Connected** tab (switchable per type in part A) on both assets: *"Connected to DESKTOP-0142 - reported by the agent, last seen 2 hours ago"* on the monitor, and the monitor listed on the computer. Each row says whether it was **confirmed by a person** or **observed by a source**, and *"last observed connected to"* is worded as exactly that, never as a current assignment. **Connect** and **Disconnect** buttons for manual connections, and a history of every connection and disconnection.

### Storage

```
asset_connections
  asset_id            the computer (or switch, or dock)
  connected_asset_id  the monitor (or phone, or printer)
  source              'manual' | 'agent' | 'rest:<name>'
  first_observed_at, last_observed_at
  connected_at, disconnected_at   (NULL = still connected)
  confirmed_by_id     the analyst, for a manual connection
```

Connections and disconnections also write to each asset's existing history. A connection reported by a source is matched to an asset **by serial only** (a monitor's EDID serial), using the same resolver and the same refusal to guess - an unmatched or ambiguous peripheral is listed for review (part D), never created silently.

Custody (who holds an asset, [handover](Asset-Handover)) is untouched: a monitor can be connected to a computer *and* signed out to a person, and the two never update each other.

---

## 6. Part D - reconciliation you can review

The matching rules stay exactly as they are - they already refuse to merge on a hostname alone and refuse to guess between twins. What is added is visibility:

- **A Review list** (Assets → Settings → Review, or a Watchtower card) of the cases the resolver already detects and nobody currently sees: two assets sharing a serial, a reused hostname (`hostname_reused`, today a history line only), an ambiguous match, and an unmatched peripheral from part C. Each one can be resolved explicitly - *these are the same asset* (merge, keeping both histories), *these are different*, or *ignore*.
- **Protected values.** A padlock beside Manufacturer, Model and the other built-in fields a source writes. A protected value is never overwritten by an import; the import's value is kept beside it and shown as a conflict (*"The agent reports HP; you set Hewlett-Packard"*), with **Release** to let the source win again. This replaces today's warning when you edit a reporting machine's Model.
- **Manufacturer and model names** - a small mapping list (*HP Inc.*, *Hewlett-Packard* → *HP*), applied when values are shown and filtered, with the reported value kept as it came.

This is the largest and least urgent part, which is why it is last. Imports keep updating only their own information throughout.

---

## 7. The issue's acceptance criteria

| # | Criterion | Where |
|---|---|---|
| 1 | Standard fields, sections and tab order per type, in the existing settings | Part A - sections and tabs; field arrangement stays with custom field sets (section 3) |
| 2 | A monitor with a focused view | Part A |
| 3 | Custom fields and sets reusable | Unchanged |
| 4 | Profile or type changes keep values and history | Part A rules - presentation only |
| 5 | Connected assets from both ends, with source and history | Part C |
| 6 | Missing, empty, stale and failed distinguishable | Part B |
| 7 | Conflicts and protected values reviewable | Part D |
| 8 | Validation, company boundaries, permissions | Existing rights; profiles never touch writes |
| 9 | Existing installs unchanged until configured | No row means shown; nothing ticked off by default |

---

## 8. Open decisions

| # | Decision | My recommendation |
|---|---|---|
| 1 | **Field-level layout**: fixed sections switched on and off, or a designer for individual built-in fields | **Sections**, for the reasons in section 3. A per-field switch inside a section can follow if anyone needs it |
| 2 | **Required built-in fields per type** (the request asks for these "where appropriate") | **Not in part A.** Required belongs with validation, not presentation, and a built-in field is written by four routes (the page, the import, REST and the agent). Making Serial number required on laptops would have to refuse an agent report - which must never happen. The custom-field route already exists: a required *Serial number* custom field in a set |
| 3 | **Presets**: shipped profiles, or blank | **Shipped *Start from* presets that only fill the ticks**, so nothing is hard-coded and existing types stay fully ticked |
| 4 | **Staleness window** for part B | **7 days, the same as Last seen and Watchtower**, as one setting later if needed |
| 5 | **Where agent-reported monitors come from** for part C | **REST sources first** (a scanner can already report them as a section). Teaching the PowerShell agent to read monitor EDIDs is a separate agent change |
| 6 | **Merging two assets** in part D | **Yes, but only by a person from the Review list**, keeping both histories and recording the merge. Never automatic |

---

## 9. The order to build it in

1. **Part A - profiles.** The highest priority in the request and the smallest real change: one table, one settings section, and the asset pages checking it. Ships in its own minor release.
2. **Part B - freshness.** The agent records its sections, failures are stored, and the panel and per-tab status are added. Uses part A for "not applicable".
3. **Part C - connected assets.** A new table, a tab, manual connections first, source-reported ones after.
4. **Part D - review and protected values.** Builds on the resolver and on part C's unmatched peripherals.

## 10. Deliberately out of scope

As the request says, hardware-component inventory (individual RAM sticks, CPUs as records). Also: no duplicate asset records, no parallel asset system - every part above adds to the one asset record and the one settings screen.

---

## Related pages

- [Assets](Assets) · [Recording anything - custom asset fields](Custom-Asset-Fields) · [Custom asset fields - Developer Guide](Custom-Asset-Fields-Developer-Guide)
- [Asset reconciliation - Developer Guide](Asset-Reconciliation-Developer-Guide) - the resolver part D builds on
- [REST API: custom asset fields, inventory import and change evidence - design (#194)](API-Inventory-and-Evidence-Design) - where `asset_inventory_sections` came from
- [Who holds what, and handover documents](Asset-Handover) - custody, kept separate from connections
