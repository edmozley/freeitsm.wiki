# Portal home page - the portal designer

*From the release after 7.8.0. Design and decisions: [Portal designer - design](Portal-Designer-Design) ([#604](https://github.com/edmozley/freeitsm/issues/604)).*

> **See it first:** [Seven portals, one designer (PDF)](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/guides/Seven-Portals-One-Designer.pdf) - Classic, Cards, four portals made in the designer and the PR #619 picture recreated, each with exactly how it was made.

**System -> Portal home page** arranges the page people land on when they sign in to the self-service portal. How a home page should look is a matter of taste - one organisation wants the request catalogue front and centre, another the knowledge base, another the service status at the top - so rather than one fixed page, you build it from **blocks** in **sections**.

> **Nothing changes until you press Save.** Until a design is saved, the portal shows the template chosen in **System -> Self-service portal -> Appearance -> Home page layout** - Classic, as it has always looked, unless you chose [Cards](Branding-the-Self-Service-Portal#home-page-layout).

## The bar at the top

| | |
|---|---|
| **Company** | Only on a system with more than one company. *Default* is the design every company without its own sees; pick a company to give it one of its own. |
| **Look** | **Classic** (flat panels, as the portal has always looked) or **Cards** (softer cards in the portal's colour, contributed by @azmix2000). |
| **Start from** + **Use** | Replace what is on the canvas with a template - Classic or Cards - and change it from there. Classic is always there to go back to. |
| **Save** | Stores the design. It is checked again when it is saved, and anything wrong is listed. |
| **Remove** | Deletes the design you are looking at: a company goes back to the default, and the default goes back to the Appearance template. |

## Arrange

![Arrange](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/portal-designer-arrange.png)

The page is a list of **sections**, top to bottom. Each has a **column layout**:

| Layout | Columns |
|---|---|
| One column | full width |
| Two halves | half and half |
| Two thirds and one third | a main column with a narrower one beside it |
| One third and two thirds | the same, the other way round |
| Three thirds | three equal columns |

- **Drag a block** from **Blocks** (on the right) into a column, or from one column to another. Or pick it from the **Add a block** list at the bottom of a column.
- **Each block can be on the page once**, and **only in a column it fits** - Recent tickets needs at least two thirds, the Ticket overview at most two thirds. A column only offers, and only accepts, the blocks that fit it.
- **Change a section's layout** and each block moves to the first new column it fits; any that fit none go back to Blocks, and the page tells you which.
- The arrows move a section or a block; the cross deletes a section (its blocks go back to Blocks) or takes a block off the page.

**Edit** on a block opens its options:

| Option | On | What it does |
|---|---|---|
| Heading | every block with one | Your own words - *Your calls* instead of *Recent tickets*. Empty = the usual heading, in each person's own language. |
| How many to show | Recent tickets, Your requests | All, or a number |
| Show more | Recent tickets, Your requests | A link to all their tickets, or a button that shows the rest of their requests |
| Show as | Ticket counts | **Bars** (as always) or **Tiles**: each status a tile with its name, the number and a line under it, plus **All tickets**. The line is worked out from the status - *Needs attention* (the status new tickets start in), *Waiting on something* (a status that pauses the SLA), *Being worked on* - or your own words per status, up to 40 characters (*Reply requested* for Awaiting response, say). The starting status is tinted while it has tickets. |
| Height | every panel block | Automatic (as tall as what is in it), Small, Medium, Tall, Extra tall - what does not fit scrolls inside the block - or **Fill the column**: the block stretches so its column ends level with the columns beside it, with no gaps. In the preview, drag a block's bottom edge and it snaps to the nearest size. |

> **Tidy rows:** set the **last block in each column** of a section to **Fill the column**, and every column ends level - the tallest one sets the height. The [seven-portals guide](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/guides/Seven-Portals-One-Designer.pdf) does this on all four made portals.
| Request a service button / Get IT help button | Action buttons | Your own words; empty = the usual words in each person's language |
| Highlighted button | Action buttons | Which one is filled in the portal's colour, or neither |

A block with nothing in it is not shown: *Approvals waiting* only appears for someone with something to approve, *Training to do* only for someone with training due, and a block for a module switched off for the portal never appears.

## Preview

![Preview in the Cards look](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/portal-designer-preview.png)

**Preview** shows the home page in the chosen look, drawn with the portal's own styles and your portal's header colour, filled with **sample content** - the people who use the portal see their own tickets and requests, and the preview never shows anybody's real ones.

- **Drag a block** around inside the preview, or from Blocks into it. Arrange follows.
- **Double-click a block** to open its options in Arrange.
- **Phone** shows the page at a phone's width, where every section becomes one column.

![Preview on a phone](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/portal-designer-phone.png)

## A design for each company

On a multi-company system each company can have its own design - its own page and its own headings, for a company that is a different brand. Which design a person sees comes from the company on **their own record**, worked out by FreeITSM; nobody can see another company's.

## What people see

![The portal with a saved design](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/portal-designer-result.png)

## Style

![The Style tab, with the preview](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/portal-designer-style.png)

**Style**, beside Blocks, chooses how the **whole portal** looks - every page, not only the home page - so the home page never looks like a different product from the page people click into next. Opening it switches to the preview, which shows each change straight away; nothing changes for people until you press **Save**.

| Group | Option | Choices |
|---|---|---|
| Colour | Colour scheme | Portal (your portal's own colours), Ocean, Forest, Sunset, Berry, Violet, Slate, Graphite, or **Your own** colour from a colour picker |
| Header | Header style | Standard, Gradient, Glass (see-through), Light |
| | Header height | Standard, Compact, Tall |
| | Menu buttons | Pills, Underlined, Plain text |
| Page | Background | Plain, Soft wash, Colour mesh, Dusk |
| | Page width | Full width, or Narrow (1200), Medium (1400), Wide (1600) - centred with margins |
| | Spacing | Compact, Roomy |
| Cards | Card style | Flat, Outlined, Raised, Glass, Tinted headings |
| | Corners | Sharp, Soft, Rounded, Extra round |
| | Shadows | None, Subtle, Soft, Floating |
| Text | Font | Modern, Friendly, Rounded, Classic serif, Elegant serif |
| | Text size | Smaller, Larger |
| | Headings | Light, Bold, Heavy |
| Buttons | Button shape | Square, Rounded, Pill |
| | Button fill | Filled, Outlined, Soft tint |
| | Button size | Small, Large |
| Tables and badges | Tables | Lined, Striped, Plain, Boxed |
| | Status badges | Solid, Outlined, Square corners |
| Footer | Footer | None, At the end of the page, Always at the bottom of the window - with your own text (up to 200 characters, for example *IT service desk - call 0123 456 789*) |

- **Every option starts at "as the look draws it"**, which changes nothing; **Reset** puts them all back.
- **Every scheme has a light and a dark version**, each checked to stay readable. With **your own** colour, FreeITSM picks dark or white text on it by how light it is, and lightens it for dark mode.
- **The fonts are ones already on people's computers.** FreeITSM never downloads a font from another website - that would make every visitor's browser contact it. Where a computer lacks the font, it shows the nearest one it has (the rounded font, for example, is rounded on a Mac and close to standard on Windows).
- **A template** picked with **Use** replaces the layout and keeps your style.
- On the full-height pages (a ticket's conversation, a course), the colours, corners and fonts apply but no footer is drawn - they have no room below.

![The style on another portal page](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/portal-designer-style-help-centre.png)

![The same style in dark mode](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/portal-designer-style-dark.png)

## Menu

**Menu**, beside Blocks and Style, renames the menu across the top of **every** portal page and chooses which items show - because different organisations use different words: *My calls* rather than *My tickets*, *Guides* rather than *Knowledge*.

- Type a name to use it; leave it empty and everyone sees the usual name in their own language (up to 40 characters).
- Untick **Show in the menu** to take an item off the menu. The home page is always there.
- Items marked *only for some people* - a manager's tab, Approvals, Training, My equipment, My access and the others that appear only when they apply - still appear only for the people they apply to, whatever you name them.

> **Hiding an item is not a permission.** It takes the item off the menu; the page itself still decides who may open it, as it always has.

The preview's header follows the menu as you type.

## See also

- [Portal designer - design](Portal-Designer-Design) · [Developer guide](Portal-Designer-Developer-Guide)
- [Branding the portal](Branding-the-Self-Service-Portal) · [Self-service portal](Self-Service-Portal)
