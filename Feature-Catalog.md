# Feature Catalog

This page provides a catalog of Ramses Extras features, what they provide,
and how they are typically configured.

Note: configuration is generally done via the Home Assistant UI (options flow).

## Default feature

<img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/icons/icon.png" width="64" />

- Purpose:
  - Common/shared functionality used by other features.
- Provides:
  - Shared WebSocket endpoints.
  - Shared framework entities/utilities.
- Configuration:
  - Always enabled (not listed in the feature selection UI).

## HVAC Fan Card

<img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/hvac_fan_card_1.png" width="96" />

- Purpose:
  - A .js card for monitoring and controlling FAN devices.
- Provides:
  - Overview of sensors, direct updates.
  - Editing of configuration parameters and related entities.
  - Integration with Humidity Control and Sensor Control (you can map a co2 device to be displayed).
- Configuration:
  - Enable the feature in the Ramses Extras options flow.
  - Add the card in a dashboard.
  - When creating the card, select a FAN device.
- Prerequisites:
  - FAN-related features typically require a **bound REM** mapping (see
    [Getting Started (Users)](Getting-Started-Users)).

## Humidity Control

<img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/icons/icon.png" width="64" />

- Purpose:
  - Humidity-based ventilation control.
- Provides:
  - Entities (sensors/switches/etc. depending on device + configuration).
  - Python-based automation (no YAML automations).
  - Controlled by the HVAC Fan Card or directly by the entities .
- Configuration:
  - Enable the feature in the Ramses Extras options flow.
  - Select the devices to enable it for.

## Sensor Control

<img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/icons/icon.png" width="64" />

- Purpose:
  - Mapping of sensors. Change what entities are being used instead of the standard entities.
  - (temperature/humidity/CO₂/absolute humidity).
- Provides:
  - Resolver/mapping logic used by other features.
- Configuration:
  - Enable the feature in the Ramses Extras options flow.
  - Select the devices to enable it for.
  - Select sensors to map and choose what entities to use instead.

## Ramses Debugger

<img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/TrafficAnalyser.png" width="96" /> <img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/HALogExplorer.png" width="96" /> <img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/PacketLogExplorer.png" width="96" />

- Purpose:
  - Advanced debugging tools for protocol analysis and troubleshooting.
- Provides:
  - Lovelace cards (UI-only feature):
    - traffic analyser
    - log explorer
    - packet log explorer
- Configuration:
  - Enable the feature in the Ramses Extras options flow.
  - Configure it's options
  - Create a dedicated Lovelace dashboard page
  - Add and configure the debugger cards.

## Hello World (developer example)

<img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/icons/icon.png" width="64" />

- Purpose:
  - Example and Template feature for developers.
- Provides:
  - An example feature showing the typical structure (entities/services/automations/UI).
- Configuration:
  - Enable it in the options flow when you want to use it for development.

## Screenshots

For now, this page does not include screenshots.

Back to: [Home](Home)
Prev: [Overview](Overview)
Next: [System Architecture](System-Architecture)
