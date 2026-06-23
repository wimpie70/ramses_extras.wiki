# Temp Control (Bypass)

Temperature-based bypass management for free cooling and heating retention.

## Overview

Temp Control is an automation feature that actively manages the FAN bypass to keep indoor temperature near a comfort setpoint. It supports two modes of actuation:

- **Free Cooling** – When indoor is too warm and outdoor air is cooler, opens the bypass to bring in fresh cool air.
- **Heating Retention** – When indoor is too cold, closes the bypass to retain warmth.

The feature integrates with the shared FanSpeedArbiter (for fan speed during cooling) and the ZoneDemandRegistry (for per-area zone valve control).

## How It Works

### Bypass State Machine

Temp Control operates a state machine with three active modes plus a disabled state:

| Mode | Bypass Command | Fan Speed | Description |
|------|---------------|-----------|-------------|
| `idle` | `fan_bypass_auto` | No demand | Indoor is within comfort band |
| `cooling` | `fan_bypass_open` | Requested via arbiter | Indoor too warm, outdoor can cool |
| `heating_retention` | `fan_bypass_close` | No demand | Indoor too cold, retain heat |
| `disabled` | `fan_bypass_auto` | No demand | Temp control switch is off |

### Decision Logic (Single-Target Mode)

When no sensor_control areas are configured, the decision is based on indoor vs comfort temperature:

1. **Heating retention** triggers when:
   - `indoor_temp <= comfort_temp - comfort_delta_activate`

2. **Cooling** triggers when:
   - `indoor_temp >= comfort_temp + comfort_delta_activate`
   - `outdoor_temp >= min_outdoor_temp` (safety floor)
   - `outdoor_temp <= indoor_temp - cooling_delta_activate`

3. Otherwise: **idle**

### Hysteresis

To prevent rapid mode switching, hysteresis is applied based on the previous mode:

- If previously cooling, stays cooling until `indoor_temp < comfort_temp + comfort_delta_deactivate`
- If previously heating, stays heating until `indoor_temp > comfort_temp - comfort_delta_deactivate`

### Min-Interval Guard

A configurable minimum interval (`min_bypass_mode_interval_seconds`, default 180s) prevents rapid bypass changes. If a mode change would occur within this interval, the previous mode is kept.

## Multi-Zone Per-Area Comfort

When sensor_control areas are configured with temperature entities, each area is evaluated independently:

1. **Per-area evaluation**: Each area with a `temperature_entity` is evaluated against its own comfort temperature (or the FAN global comfort as fallback).
2. **Aggregation**: Cooling has priority — if any area needs cooling, the house cools. If any area needs heating retention (and none need cooling), the house retains heat.
3. **Zone demands**: For areas that need actuation, zone demands are published via `ZoneDemandRegistry` (`DemandSource.OTHER`) so the ZoneCoordinator opens valves for those areas.

### Per-Area Comfort Temperature

Each area sensor can optionally specify a `comfort_temperature_entity`:

- Any HA entity that provides a numeric state: `input_number`, `number`, `sensor`, `climate` current temperature, etc.
- If not configured, falls back to the FAN's global comfort parameter (param 75).
- This allows different rooms to have different target temperatures.

## Fan Speed Coordination

During cooling, Temp Control sets a fan speed demand via the FanSpeedArbiter:

- **Priority**: 20 (lower than CO2 Control and Humidity Control)
- **Speed**: Configurable via the `select.temp_control_desired_speed_{device_id}` entity
- **Conflict resolution**: The arbiter resolves conflicts — highest priority wins. If CO2 Control or Humidity Control also demand a speed, theirs takes precedence.
- **Non-cooling modes**: Temp Control clears its speed demand when not cooling.

## Manual Override Safety Net

Temp Control has three layers of protection against conflicts with manual bypass operation:

### Layer 1: Card Button Handlers

When the user presses a bypass button on the HVAC Fan Card, the card turns off the temp_control switch before sending the manual command. This prevents temp_control from immediately overriding the manual action.

### Layer 2: Arbiter Manual Override

The FanSpeedArbiter tracks manual override state. When `is_manual_override_active` is true, temp_control skips processing for that device. Pressing **Auto** on the card clears the manual override and calls `_reconcile_startup_states` to re-evaluate.

### Layer 3: State-Based Detection

Temp Control listens to the bypass position entity (`binary_sensor.*_bypass_position`). If the bypass changes externally (no temp_control command within the last 10 seconds), temp_control is automatically turned off. This catches:
- Physical bypass changes
- External service calls
- Unit-native auto mode changes

## Entities

Temp Control creates the following entities per FAN device:

| Entity | Type | Description |
|--------|------|-------------|
| `switch.temp_control_{device_id}` | switch | Enable/disable temp control |
| `select.temp_control_desired_speed_{device_id}` | select | Desired fan speed during cooling (low/medium/high) |
| `binary_sensor.temp_control_active_{device_id}` | binary_sensor | Whether temp control is actively managing the bypass |
| `sensor.temp_control_status_{device_id}` | sensor | Current mode (idle/cooling/heating_retention/disabled) |

## Configuration

### Config Flow Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `comfort_delta_activate` | 1.0 | Temperature delta from comfort to trigger mode change |
| `comfort_delta_deactivate` | 0.5 | Temperature delta from comfort to exit mode (hysteresis) |
| `cooling_delta_activate` | 1.0 | Required indoor-outdoor delta to start cooling |
| `cooling_delta_deactivate` | 0.5 | Required indoor-outdoor delta to stop cooling |
| `min_outdoor_temp` | 10.0 | Safety floor — don't cool if outdoor is below this |
| `min_bypass_mode_interval_seconds` | 180 | Minimum seconds between bypass mode changes |
| `default_desired_speed` | high | Default fan speed during cooling |

### Setup

1. Enable **Temp Control** in the Ramses Extras config flow for your FAN device.
2. Configure the threshold/hysteresis parameters.
3. Optionally configure sensor_control areas with temperature entities for per-area comfort.
4. The HVAC Fan Card will show a "Temp control" button in the bypass row.

## Integration with Other Features

### Sensor Control

Temp Control uses `SensorControlResolver` to obtain indoor/outdoor temperature entities. If external sensors are configured via FAN Configuration, those are used instead of the internal FAN sensors.

### Humidity Control & CO2 Control

All three automations coexist via the FanSpeedArbiter:
- CO2 Control has highest priority
- Humidity Control has medium priority
- Temp Control has lowest priority (20)
- Only one speed demand is active at a time (highest wins)

### ZoneCoordinator

When multi-zone per-area comfort is used, Temp Control publishes zone demands via `ZoneDemandRegistry`. The ZoneCoordinator resolves demands from all sources (Humidity Control, CO2 Control, Temp Control) and opens/closes zone valves accordingly.

## HVAC Fan Card Integration

The HVAC Fan Card shows:

- A **"Temp control"** button in the bypass row to toggle the feature on/off
- A **status indicator** (top-right) showing: Off / On / Cooling / Heating retention
- The current mode in the card's status section

When temp_control is active and cooling, the card reflects the bypass open state and the requested fan speed.

Back to: [Home](Home)
Prev: [CO2 Control](CO2-Control)
Next: [FAN Configuration (Sensor Control)](Sensor-Control)
