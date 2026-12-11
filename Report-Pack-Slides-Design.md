# 🖼️ Slide decks and PowerPoint export - design

**Status: BUILT** (11 December 2026), all three stages - see **[Slide decks, PowerPoint and Ask AI - Developer Guide](Report-Pack-Slides-Developer-Guide)** for what was built and where it differs from this page. The decisions below were my recommendations, taken as the defaults so the build could start the same day - each says what the alternative was.

**Where the build differs:** charts placed by Ask AI on a slide get a height that fits a slide (66 mm, or 50 mm beside KPI tiles); the PowerPoint text is fitted to the preview's widths with character spacing, because Arial is about 7% narrower than the PDF's font; and the AI is never shown a table's cells, only its columns and row count.

## The request

11 December 2026: *"a powerpoint export tool somewhere in the reports module - it could be done manually or with a bit of AI. You would specify how many slides then either drag on certain building blocks or you would tell the AI what you want on each slide, set a colour scheme, add a logo etc. There would be a preview then it can export to powerpoint."* - followed by *"please write up a design page then let's build"*.

## What exists today

[Report Packs](Report-Packs) already does most of it - for documents:

| Asked for | Report Packs today |
|---|---|
| Building blocks to drag on | ~80 blocks (tickets, SLAs, uptime, assets, projects, changes, problems, Knowledge, checks...), with a live preview of each on your real figures |
| Colour scheme | Design tab: heading, accent and table colours, six chart palettes, the font and text size |
| Logo | **Insert -> Logo** - the install's logo from System -> Branding |
| Preview | The designer **is** the preview: one layout engine decides every line and page break, for the screen and the file alike |
| Export | PDF only |
| AI | None in the designer (an AI tool can *list* packs) |

So this is **an extension of Report Packs, not a new module**: a slide page format, a PowerPoint export, colour schemes, and AI that fills a slide.

## The shape

### 1. Slide decks

- **New** asks what you are making: a **Document** (as today) or a **Slide deck**, and for a deck **how many slides** (1-40).
- A deck is a pack whose page is a **16:9 slide** (254 x 142.9 mm - 10 x 5.63 inches, PowerPoint's and Google Slides' widescreen shape). Landscape only; slide-sized margins and a larger text size (12 pt).
- It starts with a **title slide** (logo, the deck's name, the period) and the number of slides asked for, each starting with a title - **"Slide 2"**, **"Slide 3"** - and a line of text to replace. A small logo sits in the corner of every slide after the first and the slide number at the foot; both are the header and footer you already edit.
- Everything else is the designer as it is: drag blocks on, side by side on the 12-column grid, resize, the period and company on the Data tab, sharing. A block that does not fit on its slide flows onto the next, exactly as on a page.
- **Slide size is also on Layout -> Page size**, so any existing pack can be turned into slides (and back).

### 2. Export PowerPoint

- **Export PowerPoint** beside **Export PDF** - for slide decks and documents alike (a document becomes A4-shaped slides).
- A third renderer, `render-pptx.js`, draws **the same primitives as the PDF** - same positions, same order - so the file matches the designer:
  - **Text is real PowerPoint text** - one text box per line, in the same position, so it can be edited, restyled and translated in PowerPoint. Fonts: Helvetica -> Arial, Times -> Times New Roman, Courier -> Courier New (installed everywhere, and narrower than the PDF's Noto, so nothing overflows).
  - **Shapes and lines** (table backgrounds, rules, KPI tiles, uptime bars) are real PowerPoint shapes.
  - **Charts are pictures** at print resolution, as in the PDF.
  - **The logo** is stored once and reused on every slide.
- **Every language prints** - PowerPoint uses the viewer's fonts, so Chinese, Japanese and Korean work in the slides even where the PDF warns.
- Built in the browser, like the PDF: no server library, no Composer package. A .pptx is a zip of XML files; FreeITSM writes it with a small zip writer of its own.

### 3. Colour schemes

The Design tab gains **Schemes**: one click sets the heading, accent and table colours and the chart palette together - *Navy* (today's default), *Ocean*, *Forest*, *Sunset*, *Graphite*, *Vivid*. Each colour can still be changed on its own afterwards; a scheme is a starting point, not a lock.

### 4. AI that fills a slide

- **Ask AI** on the ribbon (Home) when Reporting AI is set up (Reporting -> Settings, as for the job logs' Ask AI).
- It opens a list of the deck's slides, each with a box: **"What should this slide show?"** - *"tickets by priority this month, and a sentence on what stands out"*, *"SLA performance by team, as a table"*. Fill in as many as you like; **Build** does them one after another, with progress.
- For each slide the AI:
  1. reads **the blocks you are allowed to use** (`list_blocks` - the same catalogue as the toolbox, already narrowed to the modules you have),
  2. reads **the figures** of any it is considering (`block_figures` - the block's data for the pack's period and company, with **your** access, the same call the designer makes),
  3. answers with **a title, up to four blocks and their widths, and a short commentary** (`place_slide`).
- FreeITSM checks every block it named against the catalogue, then **replaces that slide's contents** with them - one step you can undo.
- **Tools first** ([How AI fits together](How-AI-Fits-Together)): the AI never draws a chart or types a table. The charts and tables are ordinary blocks, worked out by code every time the deck is opened, so **a number on a slide is never made up by the AI**. The only AI-written text is the commentary - and it is written from figures the tools returned.

## Decisions

| # | Decision | The alternative, and why not |
|---|---|---|
| 1 | **An extension of Report Packs** | A separate slide tool: would rebuild the blocks, the period, the company scope, sharing and the preview - and drift from them |
| 2 | **Charts as pictures** in the PowerPoint file | Native, editable PowerPoint charts: much more work (chart XML per chart type) - a possible later stage |
| 3 | **Text as one text box per line** | One box per paragraph: PowerPoint would re-wrap it with its own fonts and lines would no longer match the preview |
| 4 | **16:9 only** | 4:3 too: almost nobody presents 4:3 now; easy to add later as another size |
| 5 | **AI places blocks and writes commentary only** | AI drawing the slide freely: it would have to make up layout and could make up figures |
| 6 | **AI commentary is a snapshot** - written for the period it was asked about; it does not rewrite itself when the period changes | Regenerating it on every open: costs money on every view and changes the words under the reader |
| 7 | **Reporting AI**, administrator-configured | A new AI setting: Reporting already has one, so cost shows in one place |

## What changes for existing installs

Nothing until somebody makes a slide deck. Existing packs keep their page size; the new buttons (**Export PowerPoint**, **Schemes**, **Ask AI** - the last only when Reporting AI is set up) appear beside the old ones.

## Building it, in stages

1. **Slides + PowerPoint** - the slide size, New -> Slide deck with a slide count, `render-pptx.js` and the zip writer, Export PowerPoint.
2. **Colour schemes** - the Schemes group on the Design tab.
3. **Ask AI** - the dialog, `includes/report_packs/ai.php` with its three tools, the API, applying a slide.

## Not included

- **Native PowerPoint charts** (decision 2) and **PowerPoint tables as table objects** - tables are text and shapes, which edit fine but are not a PowerPoint table.
- **Speaker notes, transitions, animations.**
- **Importing** a PowerPoint template or theme (.potx). The scheme and the logo are the branding.
- **AI that writes a whole deck from one sentence.** Per slide only, so a person decides what the deck is about.

## Related pages

- [Report Packs](Report-Packs) · [Report Packs - Developer Guide](Report-Packs-Developer-Guide) · [The layout engine](Report-Packs-Internals-2-The-Layout-Engine)
- [Background jobs - Ask AI](Job-Logs-Design) (the same Reporting AI) · [How AI fits together](How-AI-Fits-Together)
