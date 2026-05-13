# Process Mapper

**Folder**: `process-mapper/`
**Colour**: Indigo `#6366f1`

Visual flowchart builder for documenting processes and workflows. Lightweight, drag-and-drop, snap-to-grid canvas with a slide-in detail panel for editing step attributes.

## Canvas

- **Dot-grid** background — 20px grid
- **Snap-to-grid** on every movement so layouts stay tidy without manual alignment

## Shape Types

| Shape | Use |
|-------|-----|
| **Process** (rounded rect) | A step in the process |
| **Decision** (diamond) | A branch point |
| **Terminal** / Start-End (pill) | The start or end of the flow |
| **Document** (wavy bottom) | A document / output |

## Connectors

- Drag from a step's **edge handles** to draw an arrow to another step
- **Optional text labels** on connectors — double-click to edit (e.g. *"Yes"* / *"No"* on decision branches)

## Multi-Select

- **Ctrl+click** to toggle individual steps in/out of the selection
- **Rubber-band drag** across an empty area to select every step inside
- **Ctrl+A** to select all

## Keyboard

- **Arrow keys** nudge selected steps by one grid unit (20px)

## Slide-in Detail Panel

Click any step to open a panel for editing:
- Label
- Type (Process / Decision / Terminal / Document)
- Colour
- Description
- Its incoming and outgoing connectors

## Save / Load

Full persistence with a sidebar listing all saved processes. Saving stores the canvas state (steps + connectors + positions) as JSON.

## Demo Data

The System → Demo Data importer includes a **Process Mapper** module with auto-laid-out flowcharts. The demo JSON omits step coordinates — a server-side layered-DAG layout pass assigns x/y on import so the imported processes look tidy without per-step coordinate authoring.

## Key Tables

| Table | Purpose |
|-------|---------|
| `processes` | Process metadata (name, description, created/updated datetimes) |
| `process_steps` | Step records (label, type, colour, position) |
| `process_connectors` | Edges with optional label |
