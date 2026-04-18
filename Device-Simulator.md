# Device Simulator

Simulates RAMSES devices at the communication endpoint (MQTT or serial) for testing without physical RF hardware.

> **⚠️ IMPORTANT: Use Only on Dedicated System or Container**
>
> The Device Simulator should **only** be used on a dedicated Home Assistant instance or container, separate from your production system. The simulator responds to RAMSES protocol messages and can interfere with real RF traffic if deployed alongside production hardware. See [Deployment](#deployment) for setup instructions.

## Overview

The Device Simulator feature allows you to:
- Simulate RAMSES devices (FAN, REM, etc.) without physical hardware
- Test ramses_cc integration behavior in a controlled environment
- Replay captured traffic scenarios
- Debug protocol exchanges without real RF interference
- Test new features and edge cases safely

## Architecture

The simulator operates at the communication endpoint level:
- **MQTT Mode**: Responds to messages on `RAMSES/GATEWAY_SIM/{gwy_id}/rx` and publishes responses to `/tx`
- **Serial Mode**: [WIP] Intercepts serial traffic (for HGI80 testing) — not yet implemented
- **Zero Crosstalk**: Uses separate MQTT topic namespaces (`RAMSES/GATEWAY_SIM/*` vs `RAMSES/GATEWAY/*`)

## Key Components

### Scenario Engine
Orchestrates simulated device behavior:
- **Periodic Emitters**: Autonomous I-frame bursts for device discovery ✅
- **Response Engine**: RQ→RP auto-response based on device database ✅
- **Scenario Playback**: [WIP] Pre-recorded traffic scenarios for regression testing (stub implementation)
- **Device Unavailability**: Simulates devices going offline/coming back online ✅

### Device Database
[WIP] Stores simulated device profiles (scaffolding largely implemented, data curation ongoing):
- **Response Templates**: Parameter values and response patterns per device type
- **Periodic Emissions**: I-frame payloads for autonomous device behavior
- **Hardware Variants**: Different device personalities

### Communication Endpoint
- **MqttEndpoint**: MQTT-based communication with ramses_esp ✅
- **SerialEndpoint**: [WIP] Direct serial communication (for HGI80 testing) — not yet implemented

## Use Cases

### 1. Integration Testing
Test ramses_cc integration without real hardware:
```
ramses_cc → RQ → Simulator → RP → ramses_cc
```

### 2. Regression Testing
Replay captured traffic to verify fixes:
```python
# Load a scenario from captured traffic
scenario = load_scenario("fan_discovery.yaml")
engine.run_scenario(scenario)
```

### 3. Protocol Debugging
Isolate protocol-level issues:
- Test specific parameter codes
- Simulate edge cases (invalid payloads, timeouts)
- Verify QoS behavior

### 4. Feature Development
Develop and test new features safely:
- Test new parameter handling
- Verify device discovery logic
- Test error conditions

## Configuration

Make sure to ONLY use the sim on a dedicated container or system. It will change your settings on Ramses RF.

See [Deployment](#deployment) for setup instructions.


### Enable Feature

1. Navigate to **Settings → Devices & Services → Ramses Extras**
2. Select **Device Simulator** from feature list
3. Click **Configure**
4. Set the simulator gateway ID (e.g., `18:001234`)

### MQTT Configuration

The simulator uses HA's built-in MQTT integration with the **same broker, username, and password** as your production HA instance. However, it uses a **different topic namespace** to ensure zero crosstalk:

- **Production**: `RAMSES/GATEWAY/{gwy_id}/rx` / `/tx`
- **Simulator**: `RAMSES/GATEWAY_SIM/{gwy_id}/rx` / `/tx`

When the Device Simulator is enabled, it automatically adapts the MQTT topic namespace for ramses_cc to use `RAMSES/GATEWAY_SIM`. No manual MQTT reconfiguration is needed for the simulator itself.

**ramses_cc configuration** (in the simulator HA instance):
```yaml
# In ramses_cc config (ha-sim)
ramses_cc:
  gateway_id: "18:001234"
  mqtt:
    host: localhost
    port: 1883
  transport: "mqtt"
```

**Note**: Ensure the MQTT integration is enabled in HA before enabling the Device Simulator.

### Device Profiles

[WIP] Load device profiles from the device database (profile management is ongoing work):
```yaml
device_simulator:
  profiles:
    - class: FAN
      device_id: "37:170000"
      variant_id: "001"
      excluded_codes: []
      enabled: true
```

## Scenarios

### Built-in Scenarios

- **Discovery Test**: [WIP] Simulates device discovery flow (stub implementation)
- **Flooding Test**: [WIP] Tests system under high message load (stub implementation)
- **Timeout Test**: [WIP] Simulates delayed/missing responses (stub implementation)
- **Device Suite**: [WIP] Activate multiple devices by type/brand simultaneously (stub implementation)
- **Rotate Log Files**: [WIP] Simulate log rotation scenarios (crashes, device loss) from user reports
- **Device Unavailability**: Simulates devices going offline ✅
- **HVAC Device Loss**: Simulates HVAC controller failure ✅

### Custom Scenarios

[WIP] Create custom scenarios in YAML format (not fully implemented):

```yaml
# custom_scenario.yaml
name: "Custom Test"
description: "Test specific behavior"
steps:
  - delay: 1.0
    action: emit
    device_id: "37:170000"
    code: "31DA"
    payload: "000001002000..."
  - delay: 0.5
    action: wait
    expected_code: "2411"
```

## Device Tab

The Device Simulator includes a Lovelace card for real-time monitoring:

### Features
- **Message Log**: View RQ/RP/I/W frames in chronological order ✅
- **Device Status**: See active simulated devices ✅
- **Scenario Control**: Start/stop scenarios [WIP] (some scenarios are stub implementations)
- **Parameter Inspection**: View decoded parameter values ✅

### Message Log Columns
- **Time**: Timestamp with millisecond precision
- **Direction**: `in` (received) / `out` (sent)
- **Verb**: RQ/RP/I/W
- **Code**: RAMSES parameter code (e.g., 2411, 31DA)
- **Payload**: Hex payload
- **Decoded**: Human-readable parameter value

## Deployment

### ⚠️ Safety Requirements

**DO NOT deploy the Device Simulator on your production Home Assistant instance.** The simulator:
- Responds to RQ frames with fake data
- Can interfere with real RF traffic
- Uses a separate HGI ID that may conflict
- Should run in an isolated environment

### Recommended Setup: Dedicated Container

Use the provided `ha-sim` Docker Compose setup:

```bash
# 1. Set config path and create directory
export HA_SIM_CONFIG=/path/to/your/ha-sim/config
mkdir -p $HA_SIM_CONFIG

# 2. Copy docker-compose.yml and configuration.yaml
cp /path/to/ramses_extras/deployments/ha-sim/docker-compose.yml $HA_SIM_CONFIG/../
cp /path/to/ramses_extras/deployments/ha-sim/configuration.yaml.example $HA_SIM_CONFIG/configuration.yaml

# 3. Start the container
cd $HA_SIM_CONFIG/..
docker compose up -d

# 4. Deploy components to simulator
cd /path/to/ramses_rf    && HA_SIM_CONFIG=$HA_SIM_CONFIG make install-sim
cd /path/to/ramses_cc    && HA_SIM_CONFIG=$HA_SIM_CONFIG make install-sim
cd /path/to/ramses_extras && HA_SIM_CONFIG=$HA_SIM_CONFIG make install-sim
docker restart ha-sim
```

**Note**: The `HA_SIM_CONFIG` environment variable can be set in your shell profile (e.g., `~/.bashrc`) for convenience. See `deployments/ha-sim/README.md` for detailed instructions.

### Port Configuration

| Instance | Purpose | Port | Container |
| -------- | ------- | ---- | --------- |
| Production | Real hardware | 8123 | `hass` |
| Simulator | Device testing | 8124 | `ha-sim` |

### MQTT Topic Namespaces

- **Production**: `RAMSES/GATEWAY/{gwy_id}/rx` / `/tx`
- **Simulator**: `RAMSES/GATEWAY_SIM/{gwy_id}/rx` / `/tx`

This ensures zero crosstalk between instances.

### Alternative: Separate Physical System

For advanced users, deploy on a separate physical machine:
1. Install Home Assistant on a dedicated system
2. Install ramses_cc, ramses_rf, ramses_extras
3. Configure Device Simulator
4. Ensure separate MQTT broker or use topic namespaces

## Troubleshooting

### Simulator Not Responding

Check:
1. MQTT broker is running and accessible
2. ramses_cc is configured with correct gateway ID
3. Device Simulator feature is enabled
4. Auto-answer is enabled (default)

```yaml
# In Device Simulator config
auto_answer: true  # Default: true
```

### Messages Not Appearing in Device Tab

Check:
1. Device Simulator card is added to dashboard
2. Browser cache cleared (simulator UI updates require reload)
3. WebSocket connection is active

### Conflicts with Production Hardware

If you see interference:
1. **Stop immediately** - verify you're on dedicated instance
2. Check MQTT topic namespaces are separate
3. Verify HGI IDs are different
4. Ensure simulator is NOT deployed on production HA

## Limitations

- **Not a Hardware Emulator**: Simulates protocol responses, not RF physics
- **Device Database Coverage**: Limited to profiles in device database
- **Serial Mode**: Requires physical serial connection or loopback
- **Real-Time Constraints**: Timing accuracy depends on system load

## Known Issues

### 1. RF Restart Required to Find Bound REM

On a clean system (no cached messages, empty database), ramses_rf cannot find the REM that is defined as bound for a FAN during startup. This causes errors when using fan parameter services.

**Workaround**: Restart ramses_rf (only) again. It will find the REM and use it as the bound REM.

**Root Cause**: The REM is not known by RF on a clean system. When RF starts, it cannot find the REM that is defined as bound for a FAN.

**Future Fix**: This could be solved by active lookup when using get/set fan params and setting it the hard way. This may be resolved by the ongoing system overhaul.

### 2. RQ Messages Not Logged Correctly

Outbound RQ messages are not logged to the packet log file. The `log_all_mqtt` setting only adds `mq Tx:` / `mq Rx:` entries to the HA log file — it does not touch the packet log file or the `add_msg_handler` pipeline.

**Root Cause**: The packet log uses a separate dedicated logger (set_pkt_logging in logger.py) that only receives frames that pass through the protocol's `_dispatch_msg` → `add_handler` pipeline — exclusively inbound packets. Outbound RQ never enters this path for MQTT (no echo).

There is a `BlockMqttFilter` class defined in logger.py that would block MQTT/Sent traffic from the packet log, but it is never actually applied to any handler (dead code).

### 3. RQ/RP Message Order Issues

The order of RQ/RP messages in the log may appear incorrect. This can be due to RQ message cycles and retries from the protocol layer.

## Development

### Building Device Database

[WIP] Build response templates from ramses_rf regression test packets:

```bash
cd /home/willem/dev/ramses_extras
make build-device-db
```

Note: The database scaffolding is largely implemented, but data curation (validating and expanding payload coverage) is ongoing.

### Adding New Scenarios

[WIP] Create scenario files in `custom_components/ramses_extras/features/device_simulator/scenarios/` (infrastructure exists, scenario implementation is ongoing):
```python
# my_scenario.py
from .base import ScenarioDefinition, ScenarioResult

class MyScenario(ScenarioDefinition):
    name = "My Scenario"
    description = "Test specific behavior"

    async def execute(self, context: ScenarioContext) -> ScenarioResult:
        # Scenario logic here
        pass
```

## Related Features

- **Ramses Debugger**: Use with Device Simulator for protocol analysis
- **Sensor Control**: Test sensor mapping with simulated devices
- **HVAC Fan Card**: Monitor simulated device state via UI

## References

- [Deployment Guide](https://github.com/wimpie70/ramses_extras/tree/main/deployments)
- [ramses_cc Integration](https://github.com/ramses-rf/ramses_cc)
- [ramses_rf Protocol Library](https://github.com/ramses-rf/ramses_rf)

Back to: [Home](Home)
Prev: [Feature Catalog](Feature-Catalog)
