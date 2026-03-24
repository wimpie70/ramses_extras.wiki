# Feature Catalog

This page provides a catalog of Ramses Extras features, what they provide,
and how they are typically configured.

Note: configuration is generally done via the Home Assistant UI (options flow).

## Default feature

- Purpose:
  - Common/shared functionality used by other features.
- Provides:
  - Shared WebSocket endpoints.
  - Shared framework entities/utilities.
  - Shared diagnostic entities for FAN devices such as:
    - `sensor.fan_control_mode_{device_id}`
    - `binary_sensor.transport_state_{device_id}`
- Configuration:
  - Always enabled (not listed in the feature selection UI).

## HVAC Fan Card

<a href="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/hvac_fan_card_1.png" target="_blank"><img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/hvac_fan_card_1.png" width="128" /></a>
<a href="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/hvac_fan_card_2.png" target="_blank"><img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/hvac_fan_card_2.png" width="128" /></a>

- Purpose:
  - A .js card for monitoring and controlling FAN devices.
- Provides:
  - Overview of sensors and direct updates.
  - Editing of configuration parameters and related entities.
  - Integration with Humidity Control, CO2 Control, and Sensor Control.
  - Sticky manual override for direct fan commands.
  - A visible HA-only `Auto` toggle indicator showing whether extras automation is currently enabled or disabled for that device.
  - A control-mode badge showing whether control is currently:
    - `Manual`
    - `Extras Auto`
    - `Unit Auto`
  - A main mode label that shows the winning manual speed (`low`, `medium`, `high`) while manual override is active.
  - Status sections that preserve feature state while manual override is active, for example `Balance → On + Manual`.
- Configuration:
  - Enable the feature in the Ramses Extras options flow.
  - Add the card in a dashboard.
  - When creating the card, select a FAN device.
- Prerequisites:
  - **⚠️ IMPORTANT**: Configure ramses_cc Advanced Features:
    - Enable **Message Events** with regex: `31DA|10D0`
    - Enable **Send Packet Service**
    - Without these, the card will only show static data without real-time updates or control.
  - FAN-related features typically require a **bound REM** mapping (see
    [Getting Started (Users)](Getting-Started-Users)).

## Humidity Control

- Purpose:
  - Humidity-based ventilation control.
- Provides:
  - Entities (sensors/switches/etc. depending on device + configuration).
  - Python-based automation (no YAML automations).
  - Automation demand that is published to the shared fan-speed arbiter.
  - Automatic suspension while sticky manual override is active.
- Configuration:
  - Enable the feature in the Ramses Extras options flow.
  - Select the devices to enable it for.

## CO2 Control

- Purpose:
  - CO2-based ventilation control for FAN devices.
- Provides:
  - Entities and Python-based automation for CO2-driven ventilation decisions.
  - Automation demand that is published to the shared fan-speed arbiter.
  - Automatic suspension while sticky manual override is active.
  - Automatic suspension while extras control is intentionally disabled from Home Assistant.
  - Integration with Sensor Control area mappings so external room CO2 sensors can participate in the control decision.
  - Status that remains visible in the HVAC Fan Card while the fan is under manual control.
- Configuration:
  - Enable the feature in the Ramses Extras options flow.
  - Select the devices to enable it for.
  - Configure CO2 sources through Sensor Control when you want to use external or per-area sensors instead of only the device-local value.

## Sensor Control

- Purpose:
  - Centralized configuration for which entities provide sensor data (temperature/humidity/CO₂/absolute humidity) for each device.
  - Acts as single source of truth for sensor wiring across all features.
- Provides:
  - Resolver/mapping logic with deterministic precedence.
  - Support for internal, external, and derived sensor sources.
  - Fail-closed behavior for invalid/missing entities.
  - Integration with Humidity Control, CO2 Control, and HVAC Fan Card.
- Configuration:
  - Enable the feature in the Ramses Extras options flow.
  - Select the devices to enable it for.
  - Configure per-device, per-metric mappings (indoor, outdoor, CO₂, absolute humidity groups).
- Details:
  - See [Sensor Control](Sensor-Control) for comprehensive documentation including practical scenarios, data flow, and configuration walkthrough.

## Ramses Debugger

<a href="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/TrafficAnalyser.png" target="_blank"><img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/TrafficAnalyser.png" width="128" /></a> <a href="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/HALogExplorer.png" target="_blank"><img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/HALogExplorer.png" width="128" /></a> <a href="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/PacketLogExplorer.png" target="_blank"><img src="https://raw.githubusercontent.com/wimpie70/ramses_extras/master/docs/PacketLogExplorer.png" width="128" /></a>

- Purpose:
  - Advanced debugging tools for Ramses RF protocol analysis and troubleshooting.
- Architecture:
  - Event-driven backend with TrafficCollector for real-time monitoring.
  - Log parsing providers with regex support.
  - Unified message API aggregating multiple data sources.
- Provides:
  - **Traffic Analyzer**: Real-time monitoring of ramses_cc_message events with device pair filtering, verb/code filtering, and cross-referencing to log entries. Uses bounded ring buffers for performance.
  - **Log Explorer**: Advanced search and context extraction from Home Assistant logs with traceback highlighting and configurable context windows.
  - **Packet Log Explorer**: Deep packet-level analysis with parsed payload display and message normalization.
  - **Unified Messages API**: Single WebSocket endpoint (`messages/get_messages`) that aggregates data from traffic buffer, packet logs, and HA logs with deduplication.
- WebSocket Commands:
  - `traffic/get_stats`, `traffic/reset_stats` - Real-time traffic aggregation
  - `log/list_files`, `log/get_tail`, `log/search` - Log file exploration
  - `messages/get_messages` - Unified message retrieval from multiple sources
- Key Capabilities:
  - Real-time traffic monitoring with bounded ring buffers
  - Advanced log search with regex support and size limits
  - Cross-filtering between traffic events and log entries
  - Message normalization and deduplication
  - Theme-adaptive UI with color-coded device identification and syntax highlighting
- Configuration:
  - Enable the feature in the Ramses Extras options flow.
  - Configure its options (log file paths, buffer sizes, etc.).
  - Create a dedicated Lovelace dashboard page.
  - Add and configure the debugger cards.
- Note:
  - Works best with a dedicated dashboard page.
  - No direct entities (debugging-focused feature with UI cards only).

## Hello World (developer example)

- Purpose:
  - Template feature demonstrating complete Ramses Extras architecture.
  - Reference implementation for keeping features small and readable.
- Provides:
  - Complete example showing all standard feature components:
    - Automation logic (Python-based)
    - Configuration management
    - Entities (sensor, switch, number, binary_sensor)
    - Services
    - Platform implementations
    - Lovelace card with editor
    - WebSocket commands
- Best Practices Demonstrated:
  - **Single source of truth**: Define entity templates and metadata in `features/<feature_id>/const.py` via `FEATURE_DEFINITION`.
  - **Prefer framework helpers**:
    - Use `framework.helpers.platform.PlatformSetup` to avoid duplicating device iteration and entity creation patterns.
    - Use `framework.helpers.device.core.find_ramses_device()` / `get_device_type()` for device type filtering.
    - Use `framework.helpers.entity.core.EntityHelpers` to generate entity IDs from templates.
  - **Keep entities thin**: Feature entities should mostly add feature-specific attributes/behavior; common state handling should live in framework base classes.
  - **Avoid parallel config structures**: Do not introduce new ad-hoc `*_CONFIGS` / `*_CARD_CONFIG` registries outside `FEATURE_DEFINITION`.
- Usage:
  - Copy the `hello_world` folder to create new features.
  - Refactor files to match your feature name.
  - Prune what you don't need (the template exercises every layer).
- Configuration:
  - Enable it in the options flow when you want to use it for development.

## Screenshots

For now, this page does not include screenshots.

Back to: [Home](Home)
Prev: [Getting Started (Developers)](Getting-Started-Devs)
Next: [Sensor Control](Sensor-Control)
