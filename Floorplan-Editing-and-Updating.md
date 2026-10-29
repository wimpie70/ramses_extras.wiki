# Floorplan — Editing & Updating

The golden rule: **edit in the hfs editor — its stored layout is the single source of truth for geometry.** There is no second place for walls, rooms, doors or marker positions. The RAMSES-specific layer — icons, colours, captions, zones, gestures — is *not* part of the plan: it lives in our options and is applied to the cards by the overlay and the generated rules.

## The edit loop

```
editor edit ──autosave──▶ .storage/floorplan_studio.layout
                                │
                    floorplan_studio_updated (HA event)
                                │
                    floorplan_export ──▶ regenerated bundle + in-place card updates
```

- **Edits autosave** — a short debounce after the last change, and an immediate flush when you leave the page. The editor's own Save button does the same write (rev-checked, so a stale editor can't silently overwrite).
- **Generated cards regenerate themselves** — every landed save fires `floorplan_studio_updated`, which triggers `floorplan_export(apply)`: merged SVGs, rules, captions and zone classes refresh and matching `custom:floorplan-card`s update in place. No paste, no dashboard edit mode.
- **`Export ⇒` / `⇒ Update cards`** remain for the first generated card on a dashboard, or after options that don't touch the layout (zone membership, captions, icon overrides).
- **`＋ Add devices`** flushes the open editor first, merges new markers into the stored layout, reloads the editor onto the new revision, then regenerates the cards — one click, everything current.

## What lives where

| Data | Home |
|---|---|
| Walls, rooms, doors, floors, trace image, device markers (`type`, `entity`, position, name) | hfs layout |
| Zone membership + colour, caption selections, icon overrides, extra rules | ramses_extras options — the layout can't express them (`stamp_extras=False`) and never carries them |
| Merged SVG, `ramses-floorplan.css`, card YAML | `www/ramses_extras/floorplan/generated/` — derived artifacts |

hfs marker types have fixed glyphs and a closed tap model (`popup|more-info|toggle|none`) — our icons, colours, captions, zones and gestures are applied by the overlay at render time and by the generated card's rules, never written into the layout JSON.

## Marker appearance (hfs card + generated cards)

- **Icons** — ramses device-class glyphs via the symbol sheet (fan, thermostat, radiator, tablet, gateway…); non-ramses entities fall back by entity domain (covers → pipe-valve, sensors → gauge). `floorplan_set_icon` overrides.
- **Colours** — domain tint as base: HVAC dark green, heat dark blue. State signals outrank it: window-open blue, heat-demand orange, offline grey. Devices in a zone without their own topology entry take the zone owner's domain tint.
- **Spin** — FAN icon rotates proportional to the fan-rate entity (>75 % fast, >40 % medium, >0 slow; text modes map the same way).
- **Captions** — FAN indoor+outdoor temperatures, CO₂ ppm, TRV demand/temp — the backend picks the same `state + suffix` pairs for every renderer.
- **3D/2.5D** — icons, colours, spin and taps all work; captions and the zone layer stay 2D (3D projects its own labels).

## Zones

Configured in the actions card's **⚙ Zones** panel:

- **Owner** — the device whose marker toggles the zone (FAN, controller). Selecting it in the editor loads its zone in the panel.
- **Rooms** — the areas the zone serves; they tint in the zone colour on tap.
- **Devices** — extra members (DIY valves, sensors) that ring alongside; `· auto` entries come from the ramses parent link already.
- **Colour** — per-zone highlight colour.

Everything is synced both ways with the hfs editor's selection — click the fan marker and its zone loads; shift-click markers to toggle membership; hfs can't multi-select rooms, so room membership shows as the painted highlight instead.

Gestures: **tap** owner on a card → toggle zone everywhere (server-side + HA event, works across dashboards); **select** it in the editor → the same rooms tint right on the canvas. **Double-click** any device — card or editor — opens the device popup (hvac-fan card for FAN/HVAC); **hold** on the card → more-info. Panning still pans — a >6 px drag never fires a tap. A parent zone rolls up its children: each child zone's rooms and markers light in *their own* zone colour, not the parent's.

## The rx-* status layer (generated cards)

Rules toggle CSS classes from `ramses-floorplan.css` — the class says *what is true*, the stylesheet decides how it looks.

| Class | Set when | Look |
|---|---|---|
| `rx-online` / `rx-offline` | status entity on / off | green / grey + dimmed |
| `rx-heat-demand` | heat_demand > 0 | orange |
| `rx-window-open` | window_open on | blue |
| `rx-spin-slow/rx-spin/rx-spin-fast` | fan speed band | icon rotation |
| `rx-zone-<slug>` / `-dev` | zone tap | room hatch / device ring |

## Troubleshooting

- **A marker shows on the wrong floor** — markers are per-floor records; the same entity can exist on several floors. Delete the unwanted copy (the `?`/parked copies in a strip were staged by *Add devices*).
- **`?` icon** — the marker resolved to hfs's `other` type and our overlay hasn't decorated it; hard-refresh. If it persists the entity isn't mapped — check it's a ramses device or `_extras` entity.
- **Edits don't show on the hfs card** — the card reads the stored layout; unsaved editor state is local. The autosave lands ~3 s after your last change (or instantly on leaving the page).
- **"Changed elsewhere" save conflict in the editor** — something else wrote the layout (a seed, another tab). Reload via the conflict banner or save again; the rev check protects both ways.
- **Generated card didn't update** — only writes through the store trigger auto-export. Options-level changes (zones, captions) need `⇒ Update cards` once.
- **Stale icons/styles** — hard-refresh (Ctrl+Shift+R) after integration updates; the card JS and symbol sheet are cached.

## Legacy: tinkersoder floorplan-studio

The browser-side studio adapter stays in the code as the reference for future editors — hidden from the config flow since upstream stalled. `editor: studio` still resolves for existing projects; `Studio → HA` / `HA → Studio` pull/push, IndexedDB projects and `floorplan_store_project` belong to that path. Removal is likely if upstream stays quiet.

Back to: [Home](Home) | Prev: [Getting Started](Floorplan-Getting-Started) | Next: [Ramses Debugger](Ramses-Debugger)
