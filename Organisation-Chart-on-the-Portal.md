# 🏢 Organisation chart on the portal

An **Organisation** page in the self-service portal showing who reports to whom in the person's own company. It is a smaller, read-only cousin of the analyst chart under [People → Organisation](Organisation-Chart), built from the same data: the manager FreeITSM holds against each person, set by hand in **Tickets → Users** or brought in by a directory sync.

Requested in [discussion #414](https://github.com/edmozley/freeitsm/discussions/414) by [JB-SRB](https://github.com/JB-SRB). Developers: [Organisation chart on the portal - Developer Guide](Organisation-Chart-on-the-Portal-Developer-Guide).

---

## Switching it on

**System → Self-service portal**, under *What the portal lets people do*, **Organisation chart**:

| Choice | Who gets the Organisation tab |
|---|---|
| **Off** (the default) | Nobody |
| **Everyone** | Everybody who signs in to the portal |
| **Only members of chosen People groups** | Members of the [People groups](Importing-People-from-Entra-ID) you tick. A group that is no longer being imported lets nobody in |

Press **Save**. The **People** module must be switched on as well: switching People off for the install takes the tab away too.

**Why it is off by default.** An internal IT department usually wants everybody to see the organisation. A service provider whose portal serves many customer companies must not find that its customers can suddenly browse each other's staff - so nobody gets it until somebody chooses to. This is the same rule promised for portal People lookups on [discussion #330](https://github.com/edmozley/freeitsm/discussions/330).

## What people see

- **Their own company only.** On a multi-company install the chart never shows anybody from another company. A person with no company counts as the Default company's, as everywhere else.
- **Current staff only.** Leavers are not shown.
- **Name, job title and department.** No email address, phone, office or employee number - nothing a colleague would not already know.
- **It opens on them**, with the line above them expanded down to their own name, which is marked **You**.
- **The arrow** beside somebody shows or hides their team; the number beside a name is how many report to them directly.
- **Search people** finds somebody by name, job title or department; picking them opens the chart down to them and highlights them for a moment.
- **Not in a reporting line**, at the bottom, holds the people with no manager and nobody reporting to them, so everybody on the list is somewhere on the page.

The portal's own **Help** page gains a section on the chart, for people who have the tab.

## Things worth knowing

- **Somebody with no name is left out.** The chart only ever shows a person's name; for somebody with no display name or preferred name, the only thing left to show would be their email address, which the chart does not hand out.
- **A manager the reader cannot see** - somebody who has left, or who belongs to another company - is never named. Their team starts at the top of the chart instead.
- **5,000 people at most.** A bigger organisation sees the first 5,000 by name and a note that not everybody is shown.
- **Fixing a reporting line** happens where it always has: on the person's record in **Tickets → Users**, or in the directory a sync reads. Nothing on the portal changes one.

## Decided

- **2026-11-20 (Ed):** built as the portal's own lean view with its own endpoint rather than reusing the analyst chart, which crosses companies, shows leavers and opens a contact panel. Off by default, for everybody or chosen People groups, own company only, names only - the shape promised on #330.

## Related pages

- [Organisation chart](Organisation-Chart) - the analyst chart in People
- [Self-Service Portal](Self-Service-Portal) and [What people can do](Self-Service-Portal-Actions)
- [Organisation chart on the portal - Developer Guide](Organisation-Chart-on-the-Portal-Developer-Guide)
