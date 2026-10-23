# Floorplan Helper

A live, graphical view of your RAMSES system on a floorplan — without hand-writing floorplan rules.

## Overview

Floorplan Helper discovers your RAMSES topology (FAN, zones/TRVs, controller, DHW, remotes, sensors, gateways — plus non-RAMSES helpers like DIY valve covers) and puts it on a plan you draw in **[ha-floorplan-studio](https://github.com/vespassassina/ha-floorplan-studio)** (hfs). The editor's stored layout is the **single source of truth** for geometry, rooms and marker positions — the RAMSES layer on top (icons, colours, captions, zones, gestures) is ours, applied to the cards at render time and stored in our own options, never written into the plan.

The plan displays two ways, both fed by the same layout:

- **hfs's own card** (`custom:floorplan-studio-card`) — native 2D/2.5D/3D renderer. Our overlay adds RAMSES icons, domain colours (HVAC dark green, heat dark blue), live state colours, proportional fan spin, state captions, zone highlights and tap/double-tap gestures.
- **Generated [ha-floorplan](https://github.com/ExperienceLovelace/ha-floorplan) card** (`custom:floorplan-card`) — the full-fidelity output: merged SVG + the `rx-*` status layer + managed rules + captions + zone classes. Regenerates automatically on every save.

| Page | For |
|---|---|
| [Getting Started](Floorplan-Getting-Started) | From zero to a live floorplan on your dashboard |
| [Editing & Updating](Floorplan-Editing-and-Updating) | Day-to-day edits: markers, zones, what lives where |

## What lives where

| Data | Home | Edited via |
|---|---|---|
| Walls, rooms, doors, floors, marker positions | hfs layout (HA `.storage`, rev-checked) | embedded hfs editor — autosaves |
| Zone membership + highlight colour | ramses_extras options | actions card ⚙ Zones panel (syncs with editor selection) |
| Captions | backend `device_captions` + options | ⚙ panel per device |
| Icons | domain/entity defaults + overrides | `floorplan_set_icon` |
| HA areas | HA area registry | **Sync areas → HA** (explicit, one-way) |
| Merged SVGs, CSS, card YAML | `www/…/generated/` | derived — never hand-edit |

hfs marker types have no custom icons, colours or actions of their own — those semantics live in our options and are applied by the overlay and the generated cards, never written into the layout JSON.

## The edit loop

```
editor edit ──autosave (debounced + on leaving the page)──▶ HA storage
        │                                                    │
        ▼                                            floorplan_studio_updated
  hfs card renders live                                  │
                                                         ▼
                                        floorplan_export regenerates +
                                        updates matching floorplan cards
```

No button press in the day-to-day loop. `Export ⇒` / `⇒ Update cards` on the actions card remain for a first generated card or after options changes that don't touch the layout.

## What a marker looks like

- **Icon** — domain glyph (fan, thermostat, radiator, tablet, gateway…); non-RAMSES entities get entity-domain icons (covers → pipe-valve). Spins proportional to fan speed.
- **Colour** — domain tint base (HVAC dark green, heat dark blue); state signals on top: window-open blue, heat-demand orange, offline grey.
- **Caption** — FAN indoor+outdoor temps, CO2 ppm, TRV demand/temp — the same `state + suffix` pairs on both renderers.
- **Zone ring** — tap a zone parent → served rooms tint + bound devices ring, synced to every open dashboard.

## Zones

A **zone parent** (FAN, controller) is bound to the rooms it serves plus extra member devices (DIY valves, sensors). Configured in the actions card's ⚙ Zones panel — owner → rooms + devices + colour — and synced both ways with the editor's selection: click the fan in the editor and its zone loads; shift-click adds members.

- **Tap** the owner → zone highlight everywhere (server-side `floorplan_zone_toggle` + HA event)
- **Double-tap** any device → the device popup (hvac-fan card for FAN/HVAC)
- **Hold** → native more-info

## Services

| Service | Purpose |
|---|---|
| `floorplan_export` | Compile layout + topology → bundle files + card YAML (also runs automatically on save) |
| `floorplan_seed_studio` | Add missing ramses/_extras markers to the stored layout |
| `floorplan_sync_areas` | Rooms → HA areas + entity `area_id` (with `dry_run`) |
| `floorplan_set_device_zone` | Bind a device to served rooms/devices + colour |
| `floorplan_set_icon` | Icon override per device class or entity |
| `floorplan_set_element` | Element binding / extra rules for non-marker elements |
| `floorplan_assign_area` | Device/zone → HA area override |
| `floorplan_import` / `floorplan_upload_svg` | YAML/SVG import for non-editor paths |
| `floorplan_zone_toggle` / `floorplan_device_view` | Event bridges (called by taps) |

There's also a `button.floorplan_export` entity for one-press regeneration.

## Prerequisites

- **[ha-floorplan-studio](https://github.com/vespassassina/ha-floorplan-studio)** — the editor + native card (required)
- **[ha-floorplan](https://github.com/ExperienceLovelace/ha-floorplan)** via HACS — only for the generated `custom:floorplan-card` output

## Legacy: tinkersoder floorplan-studio

The browser-side studio adapter stays in the code (and a YAML `editor: studio` still resolves) but is hidden from the config flow — upstream development has stalled and hfs covers the same ground server-side. Existing studio projects keep working; removal is likely if upstream stays quiet.

Back to: [Home](Home) | Prev: [HVAC Fan Card](HVAC-Fan-Card) | Next: [Getting Started](Floorplan-Getting-Started)
