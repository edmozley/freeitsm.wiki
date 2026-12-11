# 🖼️ Slide decks, PowerPoint and Ask AI - Developer Guide

**Changelog #3477-#3480** · For using it, see **[Report Packs - Slide decks and PowerPoint](Report-Packs#slide-decks-and-powerpoint)** · Design: **[Slide decks and PowerPoint export - design](Report-Pack-Slides-Design)** · Report Packs underneath: **[Report Packs - Developer Guide](Report-Packs-Developer-Guide)**

Three things were added to Report Packs on 11 December 2026: a **slide** page size and a deck to start from, a **PowerPoint** export, **colour schemes**, and **Ask AI**, which fills slides. This page explains how each works and why it is written the way it is - above all the PowerPoint renderer, which is small only because the layout engine had already done the hard part.

---

## 📁 The files

| | File | What it does |
|---|---|---|
| 📐 | `assets/js/report-packs/engine.js` | `PAGE_SIZES.Slide` (254 x 142.875 mm) and `pageGeometry()`: a slide is always landscape |
| 📐 | `includes/report_packs/design.php` | `RP_PAGE_SIZES` gains `Slide`; `rpSlideDeckDesign($name, $slides)`; `rpCleanDesign()` saves a slide landscape |
| 🔌 | `api/reporting/packs/create.php` | `kind: 'slides'` and `slides` (1-40) make a deck |
| 🖥️ | `reporting/packs/index.php`, `assets/js/report-packs/list.js` | New: **Make** (a document / a slide deck) and **Slides** |
| 🖼️ | `assets/js/report-packs/render-pptx.js` | **The PowerPoint renderer** - the third twin of `render-svg.js` and `render-pdf.js` |
| 📦 | `assets/js/zip-writer.js` | `window.FitsmZip` - a stored (uncompressed) zip writer for the browser |
| ⚙️ | `assets/js/report-packs/runtime.js` | `rt.buildPptx()` / `rt.exportPptx()`, `rt.fileName(ext)` |
| 🖊️ | `assets/js/report-packs/designer.js` | The PowerPoint button, Slide in Page size, `SCHEMES`, Ask AI (`openAskAi()`, `applyPlan()`, `slideSections()`) |
| 🤖 | `includes/report_packs/ai.php` | Ask AI: `rpAiBlocks()`, `rpAiFiguresText()`, `rpAiPlanSlide()`, `rpAiCleanPlan()` |
| 🔌 | `api/reporting/packs/ai_slide.php` | POST - plans one slide; `catalogue.php` now says `ai_ready` |
| 🧪 | `tests/report-pack-slides.php` | 26 PHP + 13 browser checks - [Developer Tests](Developer-Tests-Integrations#testsreport-pack-slidesphp) |
| 📄 | `lang/en/reporting.php` (`packs.list.kind*`, `packs.designer.*pptx*`, `ask_*`, `scheme.*`, `packs.ai.*`, `help.packs_slides_*`), `reporting/help.php` §2, `includes/feature_bingo/cards/reporting.php` (`reporting.slide_deck`, `reporting.slide_ask_ai`) | Strings (28 languages), in-app help, Bingo |

---

## 1. A slide is just a page size

Nothing about Report Packs had to change to make slides, because the engine lays out **pages of a size**. A slide is one more size:

```js
// Slide: a 16:9 slide, 10 x 5.625 in - PowerPoint's and Google Slides' widescreen shape. Listed
// portrait-first like the paper sizes; a slide is always landscape (pageGeometry).
const PAGE_SIZES = { A4: [210, 297], Letter: [215.9, 279.4], Legal: [215.9, 355.6], A3: [297, 420], Slide: [142.875, 254] };
```

```js
const land = design.page.orient === 'landscape' || design.page.size === 'Slide';   // a slide is never portrait
```

The PHP check says the same, so the stored design and the drawing cannot disagree:

```php
// A slide is always landscape - the engine draws it so whatever this says; keep them agreeing.
'orient' => ($pg['size'] ?? '') === 'Slide' ? 'landscape' : rpPick($pg['orient'] ?? 'portrait', ['portrait', 'landscape'], 'portrait'),
```

**A deck** is a starter design, `rpSlideDeckDesign()`: the cover is the title slide (logo, `{title}`, the period), and every slide after it is a level-1 heading - *Slide 2*, *Slide 3* - each with `newPage` except the first, and a line of text to replace. The small logo in the corner and the slide number are the ordinary header and footer, so the person edits them as on any pack. Everything else - blocks, the 12-column grid, a block that does not fit flowing onto the next slide, sharing, the period - is Report Packs as it was.

> 🔑 **"Each level-1 heading starts a slide" is also what Ask AI means by a slide** (`slideSections()`), so a document's sections work in Ask AI too.

---

## 2. The PowerPoint renderer: the third twin

Report Packs has **one** layout engine and renderers that decide nothing ([Report Packs - Developer Guide](Report-Packs-Developer-Guide#the-one-idea-a-single-layout-engine)). `render-pptx.js` is the third: it takes the same pages of primitives - text runs, rects, lines, dot leaders, rich text, chart rectangles - at the same millimetre positions, and writes them as PowerPoint XML. **The designer is therefore the preview**, with no separate preview code.

```
                 engine.js  paginate()
                         │
      ┌──────────────────┼──────────────────┐
      ▼                  ▼                  ▼
render-svg.js      render-pdf.js      render-pptx.js
 (the screen)        (the PDF)        (the .pptx)
```

| Primitive | In PowerPoint |
|---|---|
| `text`, rich-text lines | One text box **per line**, its words as runs (bold, italic, underline, strike, colour, highlight on the run) - real, editable text |
| `rect` | A shape: `rect` or `roundRect` (its corner as the `adj` guide), fill, outline, dashed outline |
| `line` | A connector with `flipH`/`flipV` when it runs right-to-left or upwards |
| `dots` | A dotted connector (`sysDot`) - the contents page's leaders |
| `chart` | A picture at print resolution (`rt.chartImage(item, 3)`, as the PDF) |
| the logo | Stored **once** as `ppt/media/logo.png`, referenced from every slide |

### One box per line, never per paragraph

The tempting version puts each paragraph in one wrapping text box. Then PowerPoint wraps it - with its own font, at its own line breaks - and a table cell that took two lines in the preview takes three on the slide and runs into the row below. Each **line** the engine laid out is one box with `wrap="none"`, so the line breaks are the engine's.

The engine leaves spaces out of a line (they are gaps between word items), so they are put back from the gaps:

```js
function lineRuns(items) {
    const runs = [];
    let prevEnd = null;
    items.forEach(it => {
        const gap = prevEnd !== null && it.x - prevEnd > 0.05;
        const last = runs[runs.length - 1];
        const text = (gap ? ' ' : '') + it.text;
        if (last && last.st === it.st) last.text += text;
        else runs.push({ text, st: it.st });
        prevEnd = it.x + it.w;
    });
    return runs;
}
```

### The engine gives a baseline; PowerPoint wants a top

The engine places text by its **baseline**. A PowerPoint text box with no insets puts its first baseline a font's ascent below its top, so:

```js
// TRAP: where a single-line text box puts its baseline. PowerPoint draws the first line's
// baseline this many font-sizes below the top of a box with no insets (Arial's ascent at
// 100% line spacing). The engine gives a BASELINE, so the box's top is baseline - this;
// change it only after comparing an exported slide with the designer.
const ASCENT = 0.905;
```

### Making each line as wide as the preview

The engine measures with the PDF's **Noto** fonts. PowerPoint is given **Arial** (and Times New Roman, Courier New) because every computer has them - but Arial is about **7% narrower** than Noto Sans. Left as it is, every line ends short of where the preview ends it: harmless for left-aligned text, but a centred title sits left of centre and a right-aligned slide number comes off the margin.

So each line is measured again in the browser, in the PowerPoint font, and its **character spacing** set to make up exactly the difference:

```js
function fitSpacing(runs, target) {
    const chars = runs.reduce((n, r) => n + [...r.text].length, 0);
    if (chars < 2 || !(target > 0)) return 0;
    const actual = runs.reduce((w, r) => w + officeWidth(r.text, r.st), 0);
    if (Math.abs(actual - target) <= target * 0.002) return 0;
    const perChar = (target - actual) / chars / PT;   // points per character
    return Math.round(Math.max(-1.5, Math.min(1.5, perChar)) * 100);
}
```

It works in both directions (a font wider than the preview is tightened), it is capped at 1.5 pt a letter so nothing is stretched out of shape, and it is still ordinary editable spacing in PowerPoint.

**How this was found - and a wrong turn worth keeping.** The check was an overlay: the designer's page and PowerPoint's own render of the same slide (PowerPoint, driven over COM, saving each slide as a PNG), one in the red channel and one in green and blue, so anything out of place shows as a coloured fringe. The fringes were horizontal only - the baselines were exact. The first reading was that PowerPoint was *wider*, and spacing was tightened; nothing changed, because the measurement said Arial was already narrower. The colours had been read the wrong way round (red = PowerPoint only, cyan = the designer only). Measured directly - the engine's 53.4 mm against Arial's 49.6 mm for the same line - the fix was the other way, and the overlay then lined up.

> ⚠️ **Compare against the designer only after its fonts have loaded.** The designer lays out with the browser's font until `rt.prepareFonts()` resolves, then again with the PDF's. A screenshot taken before that is a different layout from the one the export uses.

### The package

A `.pptx` is a zip of XML parts: `[Content_Types].xml` first, `_rels/.rels`, `docProps/core.xml` and `app.xml`, `ppt/presentation.xml` (slide size in EMU - 36,000 per mm), one master and one **Blank** layout (everything on a slide is placed by the engine), a theme, then a part and a relationships part per slide, and `ppt/media/`.

```js
// TRAP: no viewProps.xml. It is optional, and the short one first written here
// (<p:normalViewPr/> with none of its required children) made PowerPoint refuse the
// WHOLE file as "corrupted and unreadable" - not just ignore the view settings.
```

That one was found by halving: the file with every slide emptied still failed (so the skeleton, not the shapes), PowerPoint's own theme and text styles swapped in still failed, and the file without `viewProps.xml` opened. Python's `zipfile` and an XML parser had both passed the broken file - only PowerPoint itself could tell.

Text goes through `xml()`, which escapes the five XML characters **and drops the characters XML 1.0 cannot hold** (control characters, lone surrogates) - one of those in a ticket's text would make PowerPoint refuse the file too.

### The zip writer

`assets/js/zip-writer.js` writes a zip whose entries are **stored**, not compressed: the PNGs inside are compressed already, every reader handles stored entries, and it keeps the writer to about a hundred lines with no package to vendor.

```js
u16(head, 6, 0x0800);             // flags: names are UTF-8 (see the TRAP above)
u16(head, 8, 0);                  // method: stored
```

> **TRAP:** names are flagged UTF-8 (general purpose bit 11). Without the flag an unzip tool reads a non-ASCII name in the old DOS code page and the part cannot be found.

---

## 3. Colour schemes

`SCHEMES` in `designer.js` sets five theme values together - `heading`, `accent`, `th_bg`, `th_fg`, `palette` - one undoable change. Each heading colour is taken from its chart palette so headings, tables and charts belong together. A scheme is a starting point: the theme stores the five values, not the scheme's name, and `currentScheme()` works out which (if any) the theme still matches.

| Scheme | Heading | Palette |
|---|---|---|
| Navy (the starter design's) | `#1f3864` | default (Colourful) |
| Ocean | `#0b4f6c` | ocean |
| Forest | `#1b4332` | forest |
| Sunset | `#9d0208` | sunset |
| Graphite | `#1f2937` | mono (Blues) |
| Vivid | `#3a0ca3` | vivid |

Charts whose data carries its own colours (status and priority pies use FreeITSM's own status and priority colours) keep them - the palette only fills in where the data has none.

**The ribbon trap that came with it.** Clicking a scheme changed the slide but the ribbon still showed the old scheme highlighted. `commit()` never rebuilds the ribbon - on purpose:

```js
// TRAP: commit() never rebuilds the ribbon - doing so on every change would
// destroy a colour picker while it is being dragged. A ONE-CLICK choice like
// this rebuilds it itself, so the chosen scheme and its colours show at once.
onclick: () => { commit(x => { Object.assign(x.theme, SCHEMES[k]); }); buildRibbon(); },
```

The chart-palette buttons had had the same stale highlight since Report Packs shipped (#3480); they, the schemes and Page size (so choosing Slide greys out Portrait and Landscape at once) now rebuild it.

---

## 4. Ask AI

**Home -> Ask AI**, shown only when `catalogue.php` says `ai_ready` (Reporting AI set up on Reporting -> Settings - the same AI as Ask AI on the job logs). The dialog has a box per slide; **Build** posts each filled box in turn to `api/reporting/packs/ai_slide.php` and applies the answer.

### Tools first

`rpAiPlanSlide()` gives the model three tools and no other way to affect the slide:

| Tool | Returns |
|---|---|
| `list_blocks` | The toolbox items **this person** may use (`rpAiBlocks()` - data blocks whose module they have) |
| `block_figures` | One block's figures for the deck's period and company - `rpBlockData()`, the call the designer makes, **with this person's access** |
| `place_slide` | The answer: title, up to four blocks with widths, a commentary |

The AI never draws a chart or types a table. What it places are **ordinary blocks**, worked out by code every time the deck opens - so a number on a slide is never made up by the AI, and next month the same deck shows next month's figures. The only AI-written words are the title and the commentary, and the prompt requires every number in the commentary to come from `block_figures`.

### What the AI may read

The AI rules for anything that hands records to an AI ([How AI fits together](How-AI-Fits-Together)) apply. A table can hold ticket subjects, requesters' words and confidential tickets, and the AI does not need them to place a table - so it never gets them:

```php
default:   // table, gantt - the cells are never handed over (see the header)
    $cols = array_map(fn($c) => is_array($c) ? (string)($c['label'] ?? $c[1] ?? '') : (string)$c, $data['columns'] ?? []);
    $lines[] = 'A ' . ($kind ?: 'table') . ' with ' . count($data['rows'] ?? []) . ' row(s)'
             . ($cols ? ', columns: ' . implode(', ', array_filter($cols)) : '') . '. Its contents are not shown to you.';
```

Charts, KPIs and uptime go over as labels and numbers. Labels are names people typed - categories, teams, software titles - so the whole text goes through `aiUntrustedClean()` (links, addresses and anything addressed to an AI come out).

### The answer is checked, then applied as one change

```php
foreach (is_array($placed['blocks'] ?? null) ? $placed['blocks'] : [] as $b) {
    if (count($out) >= RP_AI_MAX_BLOCKS) break;
    $k = is_array($b) ? (string)($b['item'] ?? '') : '';
    if (!isset($blocks[$k])) continue;                                  // made up, or not this person's
    $w = RP_AI_WIDTHS[(string)($b['width'] ?? '')] ?? $blocks[$k]['span'];
    $out[] = ['item' => $k, 'handler' => $blocks[$k]['handler'], 'opts' => $blocks[$k]['opts'], 'span' => $w, 'title' => $blocks[$k]['title']];
}
```

`ai_slide.php` returns a **plan** and saves nothing. The designer's `applyPlan()` replaces the slide's contents in **one `commit()`** - one Undo takes it back - and saving goes through `save.php` and `rpCleanDesign()` like any other edit. On a slide, charts get a height that fits: 66 mm, or 50 mm when a row of KPI tiles shares the slide (the usual 68-78 mm is a page's height, not a slide's).

The commentary is a **snapshot** (design decision 6): written for the period it was asked about, it does not rewrite itself when the period changes - regenerating it on every open would cost money on every view and change the words under the reader. The dialog says so.

---

## 🧪 Testing

`tests/report-pack-slides.php` - see [Developer Tests](Developer-Tests-Integrations#testsreport-pack-slidesphp).

- **The design**: a deck's shape; a slide sent as portrait saved landscape; a made-up size falling back.
- **Ask AI's tools**: a table's cells never in `rpAiFiguresText()`; a link in a chart label taken out; made-up blocks dropped; four at most; someone without Tickets never offered a ticket block (and the admin is - the control).
- **Ask AI end to end** against the stand-in server (`tests/ai-compatible/mock.php`, model `script`, which follows `CALL tool {json}` lines in the question): the three tools offered and run, the plan cleaned - and **a real ticket subject from `tickets.list` checked for in everything sent to the AI**, with the same subject shown to be in the table the designer gets (the control).
- **The PowerPoint file**: the real `zip-writer.js` and `render-pptx.js` in headless Chrome; the result opened with `ZipArchive::CHECKCONS` and `DOMDocument` - every part, `[Content_Types].xml` first, **no `viewProps.xml`**, the slide size, escaping and control characters, `spc` set, shapes, one picture per chart.

What the suite cannot prove is what PowerPoint itself makes of the file - that was checked by hand on 11 December 2026 by opening the exported deck in PowerPoint over COM and comparing each slide with the designer, as above. Do that again after changing `render-pptx.js`.

---

## Traps for the next person

- **PowerPoint refuses a whole file for one bad optional part.** Halve the package to find it; a zip tool and an XML parser passing it proves nothing.
- **`ASCENT` and `fitSpacing()` were measured, not guessed.** Change them only with the overlay check above.
- **Compare with the designer after `rt.prepareFonts()`**, not before.
- **One text box per line.** A wrapping box re-wraps in PowerPoint's font.
- **The AI never gets a table's cells.** A new kind of block that holds people's words belongs in `rpAiFiguresText()`'s default branch.
- **`commit()` does not rebuild the ribbon.** A one-click control that shows its own state rebuilds it after committing.

## Related

- [Report Packs](Report-Packs) - for users · [Report Packs - Developer Guide](Report-Packs-Developer-Guide) · [The layout engine](Report-Packs-Internals-2-The-Layout-Engine)
- [Slide decks and PowerPoint export - design](Report-Pack-Slides-Design) · [How AI fits together](How-AI-Fits-Together) · [Code traps](Code-Traps)
