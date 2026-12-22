# Accessibility (WCAG 2.2) - design

**Status: PROPOSAL** (22 December 2026). Nothing is built. [Enterprise readiness roadmap](Enterprise-Readiness-Roadmap), phase 2. Questions at the end.

---

## The need

Public bodies and many enterprises must buy software that meets **WCAG 2.2 level AA** (in Europe through EN 301 549; in the US Section 508; in the UK the public sector accessibility regulations), and they ask for a **conformance report** (an ACR, often in VPAT format) during evaluation. Beyond buying rules, a service desk is used by everyone in an organisation - the self-service portal especially - including people who use a keyboard only, a screen reader, magnification or high contrast.

## What exists today

- **Theme tokens everywhere** ([Theming and dark mode](Theming-and-Dark-Mode)): every colour is a token, guarded by `css-colour-guard` and `font-size-guard` in CI. Two palettes, Light and Dark. The theming page already describes a **high-contrast palette as a drop-in** - declare the tokens that differ and the whole UI follows.
- Contrast is checked by hand when colours change (the Projects token work set the pattern: measure before and after, contrast-check every changed text colour).
- `duplicate-element-ids` and `header-ids-unique` guards; some ARIA, focus-visible and reduced-motion styles in places.
- **No accessibility tests**, no keyboard or screen reader review, no conformance statement.

## The shape

### 1. Measure first - an audit

- **Automated**: every page, analyst side and portal, in both themes, through the existing headless Chrome harness with an accessibility rules engine (axe-core, as a **test-only** tool - not shipped in FreeITSM). The result: a list of failures per page and per WCAG criterion, saved in the repo so progress shows.
- **Keyboard**: the key journeys walked with the keyboard alone - focus always visible, order sensible, no traps, every dialog opens with focus inside, closes on Escape and returns focus.
- **Screen reader** spot checks (NVDA on Windows) of the same journeys.
- **Key journeys**: sign in; raise a ticket on the portal; find an answer in the help centre; request a catalogue item and approve it; work a ticket (read, reply, assign, close); search.

Automated tools find about a third of real problems, so the manual passes matter as much.

### 2. Fix, portal first

1. **The portal** - used by everyone in the organisation, including people who did not choose FreeITSM.
2. **The analyst core** - tickets, search, the dashboard, dialogs (one shared dialog pattern, so one fix covers many).
3. The rest, module by module.

Typical fixes: labels on every input, names on icon-only buttons, headings in order, error messages tied to their field, focus management in dialogs and menus, enough contrast for muted text and status pills, nothing told by colour alone (the pills already carry words).

### 3. High contrast and user settings

- A **High contrast** palette beside Light and Dark (and perhaps High contrast dark), built from the tokens - pickable in Preferences like the others.
- **Respect the system**: Windows' forced colours mode (`forced-colors`), `prefers-contrast`, and `prefers-reduced-motion` (no slide or fade animations).
- Text resizes to 200% without loss; the phone layouts already reflow.

### 4. Keep it fixed - guards

Once a module passes, a CI guard stops it regressing: files-only checks where possible (an `<input>` with no label, an `<img>` with no `alt`, an icon `<button>` with no name), and the headless audit on each release.

### 5. The conformance report

An **Accessibility conformance report** on the wiki, in the VPAT / ACR layout: each WCAG 2.2 A and AA criterion marked *Supports*, *Partially supports* or *Does not support*, with remarks and the known issues, the date and the version. Updated each release; linked from the website and the [Trust Center](Trust-Center).

### What changes for existing installs

Fixes change markup and styles, not behaviour or data. The high-contrast palette is a new choice; nobody's theme changes.

## The build, in stages

1. The audit (automated across all pages, the keyboard and screen reader journeys) and a first **honest** conformance report from it - useful immediately, even before fixes.
2. Portal fixes; High contrast palette; system preferences respected.
3. Analyst core fixes; guards in CI.
4. Module by module; report updated each release.

## Not in this

- Level AAA.
- Third-party content (TinyMCE's own UI, embedded maps) beyond configuring them accessibly - noted in the report.

## Questions

1. **Target level.** WCAG 2.2 **AA** - *closest to the standards organisations buy against* (EN 301 549, Section 508 and the UK regulations all point at AA). Agree?
2. **axe-core as a test-only tool** - added under `tests/` or the private tools, never shipped in FreeITSM. Acceptable?
3. **Publish the first report before the fixes?** An honest "partially supports" report straight after the audit is what buyers want to see, and it shows the direction. My recommendation: yes.

## Decisions

| Date | Decision | Options | Chosen | Why | Who |
|---|---|---|---|---|---|
| 22 Dec 2026 | Order | analyst side first / **portal first** | portal | it is used by the whole organisation, not only IT | me |
| 22 Dec 2026 | High contrast | a separate stylesheet / **a palette of the existing tokens** | palette | the theming system was built for exactly this | me |
| 22 Dec 2026 | Measure before fixing | fix as found / **audit first, report, then fix** | audit first | shows the real size of the job and gives buyers an honest report early | me |
