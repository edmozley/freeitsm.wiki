# Portal home page - the portal designer

*From the release after 7.8.0. Design and decisions: [Portal designer - design](Portal-Designer-Design) ([#604](https://github.com/edmozley/freeitsm/issues/604)).*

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

## Coming next

The style for the whole portal - colour schemes, the header, cards, corners, shadows, spacing, fonts and buttons - chosen in the designer and shown in the preview ([stage 3](Portal-Designer-Design#stages)).

## See also

- [Portal designer - design](Portal-Designer-Design) · [Developer guide](Portal-Designer-Developer-Guide)
- [Branding the portal](Branding-the-Self-Service-Portal) · [Self-service portal](Self-Service-Portal)
