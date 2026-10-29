# Floorplan — Getting Started

From zero to a live RAMSES floorplan on your dashboard.

## Prerequisites

1. **[ha-floorplan-studio](https://github.com/vespassassina/ha-floorplan-studio)** installed — the editor (its plan lives in HA storage)
2. **[ha-floorplan](https://github.com/ExperienceLovelace/ha-floorplan)** via HACS — only needed for the generated `custom:floorplan-card` output
3. **Floorplan Helper** feature enabled: *Settings → Devices & Services → ramses_extras → Configure → Features → Floorplan Helper*

## Step 1 — The control view

One dashboard view, three cards:

```yaml
- type: custom:ramses-floorplan-actions   # the control surface

- type: custom:ramses-editor-embed       # the editor, inline
  editor: hfs
  height: 72vh

- type: custom:floorplan-studio-card        # the map, rendered
  tap_action: none                       # our gestures own the tap

  hold_action: more-info
  detail: full                           # keep every marker visible when zoomed out
```

## Step 2 — Draw the map

Draw walls, rooms and doors in the embedded editor — a trace image of a scanned plan can sit underneath. Multi-floor layouts just work: each floor is its own device/room list. Name rooms meaningfully — the ⚙ Zones panel and area sync key off room names/areas.

## Step 3 — Add devices

**＋ Add devices** on the actions card seeds every RAMSES device and `_extras` entity (DIY valve covers, sensors) missing from the layout — placed at its room's centroid when the device's HA area matches, parked in a strip otherwise. Drag them into position; everything autosaves.

> A marker is a *per-floor* record — the same entity may appear on several floors. Moving one to another floor means placing it there and deleting the old copy.

## Step 4 — Sync areas (optional, recommended)

**Sync areas → HA** links each room to an HA area (creating it if missing) and sets the HA area of every entity whose marker sits inside that room — so the drawing drives real areas for dashboards and automations. Explicit one-way action; the editor stays in charge.

## Step 5 — The map card

> Both studios installed? The legacy tinkersoder card and hfs both claim the `floorplan-studio-card` element name. Use our renamed copy `custom:hfs-floorplan-card` instead — the overlay attaches to either tag.

The `custom:floorplan-studio-card` from step 1 renders the layout natively (2D/2.5D/3D, themes, zoom) and our overlay supplies the RAMSES layer: icons, domain colours (HVAC dark green, heat dark blue), state colours, proportional fan spin, captions, zone highlights and taps.

Want the full-fidelity output instead — or alongside? A generated **`custom:floorplan-card`** (ha-floorplan) is produced automatically on every save: the merged SVG + `rx-*` status rules + captions + zone classes, applied in place to matching cards. `Export ⇒` / `⇒ Update cards` on the actions card do it manually when needed.

## Step 6 — Zones

In the actions card's **⚙ Zones**: pick the zone owner (e.g. the FAN), tick the rooms it serves and the devices that belong to it (DIY valves, extra sensors), pick the highlight colour. Changes save instantly — they live in our options, not the layout JSON — and mirror onto the editor's selection both ways.

Tap the owner marker on any card → the zone highlights on **every** open floorplan card, synced via an HA event. Selecting it in the editor paints the rooms right on the canvas too — child zones each in their own colour.

## Verify it works

- FAN icon spins proportional to speed; state colours follow heat/window/offline
- Tap/select the fan → its zone's rooms + devices highlight — on the hfs card, the editor canvas, and generated cards
- Double-click → hvac device popup (card and editor); hold → more-info
- Edit the map → ~3 s later "Saved", and generated cards regenerate on their own
- Switch floors — zones and icons follow per floor

Back to: [Home](Home) | Prev: [Floorplan Helper](Floorplan-Helper) | Next: [Editing & Updating](Floorplan-Editing-and-Updating)
