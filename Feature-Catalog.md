# Feature Catalog

This page provides an overview of all Ramses Extras features. Each feature has its own detailed documentation page linked below.

Note: Configuration is generally done via the Home Assistant UI (options flow).

## Core Features

### Default Feature

Always-enabled infrastructure providing shared functionality.

- **Purpose:** Common/shared functionality used by other features
- **Provides:** Shared WebSocket endpoints, framework entities, diagnostic sensors
- **Documentation:** [Default Feature](Default-Feature)
- **Configuration:** Always enabled (not listed in feature selection UI)

### HVAC Fan Card

Main control interface for ventilation systems with real-time 31DA data.

<a href="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/hvac_fan_card_1.png" target="_blank"><img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/hvac_fan_card_1.png" width="128" /></a>
<a href="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/hvac_fan_card_2.png" target="_blank"><img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/hvac_fan_card_2.png" width="128" /></a>

- **Purpose:** Custom Lovelace card for monitoring and controlling FAN devices
- **Provides:** Real-time data display, manual controls, parameter editing, zone status
- **Documentation:** [HVAC Fan Card](HVAC-Fan-Card)
- **Configuration:** Enable feature, add card to dashboard, select FAN device
- **Prerequisites:** Configure ramses_cc Message Events (31DA|10D0) and Send Packet Service

### Floorplan Helper

Generates a complete ha-floorplan bundle (SVG, CSS, managed rules) from your RAMSES topology — with floorplan-studio as the per-marker editor.

- **Purpose:** Live graphical floorplan of your RAMSES system on an SVG plan
- **Provides:** Badge markers with status ring, combined state captions, tap/hold/double-tap gestures, zone highlighting, pan/zoom, in-plan toolbar, studio project as single source of truth
- **Documentation:** [Floorplan Helper](Floorplan-Helper) — [Getting Started](Floorplan-Getting-Started) — [Editing & Updating](Floorplan-Editing-and-Updating)
- **Configuration:** Enable feature → seed/store a studio project → `floorplan_export` → paste card YAML
- **Prerequisites:** ha-floorplan via HACS; floorplan-studio via HACS for editing

### Humidity Control (Balance)

Automatic ventilation based on humidity levels and spikes, comparing indoor/outdoor absolute humidity.

- **Purpose:** Humidity-based ventilation control with balance mode and spike detection
- **Provides:** Dehumidification entities, automation logic, zone demand management
- **Documentation:** [Humidity Control (Balance)](Humidity-Control)
- **Configuration:** Enable feature, select devices, configure area sensors for spike detection

### CO2 Control

CO2-based ventilation automation for maintaining healthy indoor air quality with high priority.

- **Purpose:** CO2-based ventilation control with priority over humidity control
- **Provides:** CO2 entities, zone-based monitoring, high-priority automation
- **Documentation:** [CO2 Control](CO2-Control)
- **Configuration:** Enable feature, select devices, configure CO2 sensors per zone

### Temp Control (Bypass)

Temperature-based bypass management for free cooling and heating retention.

- **Purpose:** Keep indoor temperature near comfort setpoint by managing the FAN bypass
- **Provides:** Bypass state machine (cooling/heating_retention/idle), per-area comfort, fan speed coordination, manual override safety net
- **Documentation:** [Temp Control (Bypass)](Temp-Control)
- **Configuration:** Enable feature, configure threshold/hysteresis parameters, optionally configure sensor_control areas with per-area comfort temperatures
- **Integrates with:** FanSpeedArbiter (priority 20), ZoneDemandRegistry, HVAC Fan Card

### FAN Configuration (Sensor Control)

Centralized sensor configuration acting as single source of truth for all features. Includes the FAN Map observability card.

- **Purpose:** Centralized sensor mapping and resolution for temperature, humidity, CO2
- **Provides:** Entity resolver, area sensor support, fail-closed behavior, FAN Map card
- **Documentation:** [FAN Configuration (Sensor Control)](Sensor-Control), [FAN Map](FAN-Map)
- **Configuration:** Enable feature, configure per-device sensor mappings and area sensors

### Ramses Debugger

Advanced debugging tools for RF protocol analysis and system troubleshooting.

<a href="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/TrafficAnalyser.png" target="_blank"><img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/TrafficAnalyser.png" width="128" /></a> <a href="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/HALogExplorer.png" target="_blank"><img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/HALogExplorer.png" width="128" /></a> <a href="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/PacketLogExplorer.png" target="_blank"><img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/PacketLogExplorer.png" width="128" /></a>

- **Purpose:** RF protocol analysis, traffic monitoring, log exploration
- **Provides:** Traffic Analyzer, Log Explorer, Packet Log Explorer cards
- **Documentation:** [Ramses Debugger](Ramses-Debugger)
- **Configuration:** Enable feature, add debugger cards to dashboard
- **Note:** No entities, UI-focused debugging feature

### RAMSES RF UI

An app-like view of your heating system: controllers, zones and devices, with device management and health.

<a href="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/ramses-rf-ui/home-overview.png" target="_blank"><img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/ramses-rf-ui/home-overview.png" width="128" /></a>

- **Purpose:** See and manage the whole `ramses_cc` heating system in one place
- **Provides:** Sidebar panel (Home, Device management, Health, Settings), dashboard card `custom:ramses-rf-ui-home-card`, dashboard `RAMSES RF UI`; zone and device editing in the system schema
- **Documentation:** [RAMSES RF UI](https://github.com/wimpie70/ramses_extras/blob/master/docs/RAMSES_RF_UI.md)
- **Configuration:** Enable feature; the panel shows in the sidebar, add the card or the dashboard if wanted

## Development

### Device Simulator

Simulates RAMSES devices at the communication endpoint for testing without physical RF hardware.

<a href="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/device_simulator_card.png" target="_blank"><img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/device_simulator_card.png" width="128" /></a>

- **Purpose:** Test ramses_cc integration without real hardware, replay traffic scenarios, debug protocol exchanges
- **Provides:** Simulated device responses, scenario playback, device tab UI, message logging
- **Documentation:** [Device Simulator](Device-Simulator)
- **Configuration:** Enable feature, configure MQTT endpoint, load device profiles
- **⚠️ Important:** Use only on dedicated system or container — can interfere with real RF traffic

### Hello World (Developer Example)

Template feature demonstrating complete Ramses Extras architecture for developers.

- **Purpose:** Reference implementation for creating new features
- **Provides:** Complete example of all feature components
- **Documentation:** [Hello World](Hello-World)
- **Usage:** Copy template to create new features
- **Best Practices:** Shows single source of truth, framework helpers, thin entities

## Feature Selection

When configuring Ramses Extras, you can enable these features per device:

- **Humidity Control (Balance)** – For bathrooms, kitchens, moisture-prone areas
- **CO2 Control** – For bedrooms, offices, occupied spaces
- **Temp Control (Bypass)** – For temperature-based free cooling and heating retention
- **FAN Configuration (Sensor Control)** – Required for all other features (sensor mapping)
- **HVAC Fan Card** – For UI control and monitoring
- **Ramses Debugger** – For troubleshooting and development

## Dependencies

Some features depend on others:

- **FAN Configuration (Sensor Control)** → Required by Humidity Control, CO2 Control, Temp Control, HVAC Fan Card
- **Default Feature** → Required by all features (always enabled)
- **ramses_cc** → Required for RF communication and device discovery

## Configuration Order

Recommended setup sequence:

1. Install and configure **ramses_cc** — let the passive scan discover your devices, then accept them in the ramses_cc UI so they appear in the schema. Ensure your FAN has a bound REM (_bound trait in the schema).
2. Enable **FAN Configuration (Sensor Control)** and configure sensor mappings
3. Enable desired control features (Humidity/CO2/Temp Control)
4. Add **HVAC Fan Card** to dashboard for control
5. Use **Ramses Debugger** if needed for troubleshooting

Back to: [Home](Home)
Prev: [Getting Started (Developers)](Getting-Started-Devs)
Next: [CO2 Control](CO2-Control)
