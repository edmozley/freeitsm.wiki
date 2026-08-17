# Service Status

**Folder**: `service-status/`
**Colour**: Emerald `#10b981`

Service health dashboard with incident-driven status tracking. Each service's current status is derived from the worst open incident affecting it.

## Dashboard (`index.php`)

- **Grid view** of all active services, each card showing the worst current impact from open incidents
- **Status levels**: Operational (green), Degraded (amber), Partial outage (orange), Major outage (red), Maintenance (blue)
- **Active and recently resolved incidents** listed below the grid
- **Create / edit incidents** via modal with a **multi-service impact selector** — one incident can affect multiple services, each with its own impact level

## Status Derivation

A service's current status = the worst-impact open incident affecting it. When all incidents affecting a service are resolved, the service returns to Operational automatically. No manual *"flip this service back to green"* step.

A healthy service has no impact level stored against it at all — there is no incident, so there is nothing to record. Its status is worked out as the page is drawn, from the level marked as the **default** on the Impact levels tab. That level can be renamed and recoloured, and the board, the portal, Watchtower and the API all follow it. It did not always: that is [issue #70](https://github.com/edmozley/freeitsm/issues/70), written up in full in **[Renaming an impact level](Issue-70-Renaming-an-Impact-Level)**.

## History and uptime

Every service also carries a **history**: a day-by-day strip, an uptime percentage over 7/30/90/365 days, and each period it spent at a given impact level. It is derived from incidents rather than logged separately, so it covers outages that happened before the feature existed.

How you record an incident decides how accurate that history is — see **[Service uptime and history](Service-Uptime-and-History)**, which works through a three-day outage across four services brought back at different times. The [Developer Guide](Service-Uptime-and-History-Developer-Guide) covers the update log, the overlap arithmetic and the compatibility rule for incidents raised before it existed.

## Settings (`settings/`)

Manage the list of services:
- Name
- Description
- Display order (drag-and-drop)
- Active flag

## Self-Service Portal Integration

The [Self-Service Portal](Self-Service-Portal) dashboard pulls a live system-status panel from this module so end users can see at a glance whether their issue might already be a known outage.

## Watchtower Integration

The Watchtower attention card surfaces active incidents and degraded services.

## Help

Interactive guide at `service-status/help.php` with left-pane navigation, scroll-spy, and 6 sections covering the status dashboard, status levels, managing services and incidents, incident history, settings, communication tips.

## Key Tables

| Table | Purpose |
|-------|---------|
| `services` | Service definitions |
| `incidents` | Incident records |
| `incident_services` | Many-to-many — which services each incident affects, with per-service impact level |
| `incident_updates` | Update timeline per incident |

## On a phone

Service Status is one of the five modules built to work properly on a phone — the service board shows two services across so you can still take in the whole estate at a glance, and incidents become one card each rather than a four-column table. Nothing changes on the desktop. See **[Mobile: Service Status](Mobile-Friendly-Service-Status)**.
