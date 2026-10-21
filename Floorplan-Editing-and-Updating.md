# Floorplan — Editing & Updating

The golden rule: **edit markers in studio, export from extras.** The studio project is the single source of truth; `floorplan_export` is just the compiler that turns (project + topology + conventions) into card output. There is no second place to configure a marker.

## The edit loop

```
studio edit → Projects → Export JSON → floorplan_store_project → floorplan_export
```

1. **Edit in studio** — drag markers, pick icons/colors/labels, set gestures, toggle state text.
2. **Export JSON** from studio and store it via `floorplan_store_project`.
3. **Run `floorplan_export`** — files regenerate; the card updates on next reload.
4. **Re-paste card YAML only when rules changed** — new/renamed devices, changed gestures or zones. Icon/color/caption changes ride in the SVG/CSS and need no re-paste.

## What to edit where

**Studio right panel** (per marker):

| Field | Effect |
|---|---|
| Icon | Badge glyph — wins over device-class defaults |
| Color | Badge disc color |
| Label | Name caption (default: `CLASS device-id` slug) |
| Show state | State caption on/off for this marker |
| Size | Marker size |
| Tap / Hold / Double tap | `none`, `more-info`, `toggle`, `navigate`, `url`, `call-service` + YAML `serviceData` |
| Position | Drag on canvas |

**Our project fields** (round-tripped by studio, set via services or project JSON):

| Field | Set by | Effect |
|---|---|---|
| `marker.ramsesZone` | `floorplan_set_device_zone` | Zone: `areas` served + bound `devices` + `color` |
| `marker.ramsesCaption` | seed/migration or project JSON | Caption spec `["eid\|suffix", …]`; `[]` hides |
| `style.glyph` / `style.ring` / `style.opacity` | seed/migration or project JSON | Glyph color, always-on ring, opacity (alpha ok) |
| `project.ramsesDeviceViewUrl` | migration or project JSON | Double-tap `navigate` target for all devices |
| `marker.elementId` | seed | SVG element id the rules bind to |

**The config menu** (*ramses_extras → Configure → Floorplan Helper*) is intentionally minimal now: `svg_mode`, `custom_svg_path`, `toolbar_enabled`, `editor_url`, `planner_url`. Stored overrides from older versions still apply to elements *without* a marker and migrate into the project on export.

## Gestures

- **Defaults**: tap = `more-info`, hold = `more-info`, double = device view popup.
- **Zoned parents**: tap = zone highlight (`call-service ramses_extras.floorplan_zone_toggle`), hold = `more-info`, double = `ramses_extras.floorplan_device_view`.
- **Deliberate studio edits win**: set tap to `navigate`/`url`/`toggle`/a real `call-service` and it's emitted verbatim. Studio's defaults (`none`, `more-info`) and our seeded service shorthands keep the zone behavior — so the zone tap survives round-trips.
- Double-tap navigates instead of opening the popup when `ramsesDeviceViewUrl` is set.

## Zones

```yaml
action: ramses_extras.floorplan_set_device_zone
data:
  device_id: "32:153289"
  areas: [woonkamer, keuken]
  devices: [cover.klep_1, cover.klep_2]   # optional one-way bound devices
  color: "#22c55e"                       # optional
```

Writes `marker.ramsesZone` (the SSOT) *and* the option fallback. `remove: true` clears. Tap the marker → served `area.*` elements hatch in the zone color and bound devices get a ring — synced across all cards/browsers via an HA event. Re-export after changes.

## Migration from older versions

On every export, stored `icon_overrides`, `caption_overrides`, `marker_style_overrides`, `device_zones`, and `device_view_url` are stamped into project fields — **absent-only**: fields studio already owns are never clobbered (`style.color`/`style.icon` only fill gaps). Afterwards the project owns the value; the options remain as fallback for elements without a marker.

`floorplan_set_icon` writes `marker.style.icon` directly (plus the option fallback) — clearing restores the domain default icon.

## The rx-* status layer (reference)

Generated rules toggle CSS classes from `ramses-floorplan.css` — the class says *what is true*, the stylesheet decides how it looks. Your base styling (disc color etc.) is always overridden when a status class lights.

| Class | Set when | Look |
|---|---|---|
| `rx-online` / `rx-offline` | status entity on / off, unavailable | grey disc + dashed ring |
| `rx-heat-demand` | heat_demand > 0 | orange ring |
| `rx-valve-open` | valve/demand active | orange ring |
| `rx-window-open` | window_open on | blue ring |
| `rx-fan-low/-medium/-high` | fan speed band | disc tint green/orange/red |
| `rx-spin-slow/rx-spin/rx-spin-fast` | fan speed >0 | icon rotation, speed-proportional |
| `rx-rssi-warn` | weak signal | amber ring |
| `rx-zone-<slug>` / `-dev` | zone tap | room hatch / device ring |

Structural (always present): `rx-disc`, `rx-ring`, `rx-rotor`, `rx-name`, `rx-state`, `rx-cell`, `rx-toolbar`.

## Troubleshooting

- **Marker parked in the dock** (top-right strip): no studio marker and no matching `area.*` room — place it in studio or assign an area.
- **Edits don't show**: you edited studio but didn't re-store the project — *Projects → Export JSON* → `floorplan_store_project` → `floorplan_export`.
- **Old rules linger in the card**: re-paste the card YAML — rules are only updated by pasting; files update themselves.
- **Stale browser cache**: assets are hash-busted (`?v=…`) on restart — a plain reload after export is normally enough.
- **A device taps but highlights only itself**: that's a pre-fix artifact — re-export regenerates the corrected zone actions.

Back to: [Home](Home) | Prev: [Getting Started](Floorplan-Getting-Started) | Next: [Ramses Debugger](Ramses-Debugger)
