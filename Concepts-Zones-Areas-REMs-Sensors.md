# Zones, Areas, REMs, and Internal Sensors

Understanding the key concepts in Ramses Extras FAN configuration.

## Overview

Ramses Extras uses several interconnected concepts to model your ventilation system. This page explains how **zones**, **areas**, **REMs**, and **internal sensors** work together.

```mermaid
graph TB
    FAN["🌀 FAN Device<br/>📡 Internal Sensors"]
    
    subgraph Zones[" "]
        direction LR
        
        subgraph Zone1["🏠 Zone 1: Upstairs"]
            direction TB
            A1["🛁 Bathroom<br/>🌡️ Temp/Humidity"]
            A2["🛏️ Bedroom<br/>🌡️ Temp/Humidity<br/>💨 CO2<br/>🎮 REM"]
        end
        
        subgraph Zone2["🏠 Zone 2: Living Room"]
            direction TB
            A3["🛋️ Living Room<br/>🎮 REM"]
        end
    end
    
    FAN --> Zone1
    FAN --> Zone2
    
    A1 -.->|spike detected| Zone1
    A2 -.->|CO2 high| Zone1
    A3 -.->|manual control| Zone2
```

## Internal Sensors

### What They Are

**Internal sensors** are the readings that come from your FAN device itself:

| Sensor | Entity Example | Purpose |
|--------|---------------|---------|
| Indoor Temperature | `sensor.32_153289_indoor_temp` | Air temperature entering the FAN |
| Indoor Humidity | `sensor.32_153289_indoor_humidity` | Relative humidity entering the FAN |
| Outdoor Temperature | `sensor.32_153289_outdoor_temp` | Outside air temperature |
| Outdoor Humidity | `sensor.32_153289_outdoor_humidity` | Outside air humidity |
| CO2 Level | `sensor.32_153289_co2_level` | CO2 reading (if FAN has sensor) |
| Filter Status | `sensor.32_153289_remaining_filter` | How much filter life remains |

### How to Configure

In **FAN Configuration**:
1. Select your FAN device
2. Navigate to **Indoor**, **Outdoor**, or **CO₂** groups
3. Choose:
   - **Internal** – Use the FAN's built-in sensor
   - **External** – Use a different Home Assistant entity
   - **None** – Disable this sensor

### Why Override Internal Sensors?

You might use an **external** sensor when:
- The FAN is in a technical room (attic, garage) that doesn't represent living spaces
- You want to prioritize a specific room's conditions
- The FAN's sensor is inaccurate or malfunctioning

---

## Areas (Area Sensors)

### What They Are

**Areas** represent rooms or spaces you want to monitor for ventilation decisions. Each area can have:

- Temperature sensor
- Humidity sensor (for humidity spike detection)
- CO2 sensor (for CO2-based ventilation)
- Association with a zone (for valve control)

### Example Areas

| Area ID | Room | Sensors | Zone | Purpose |
|---------|------|---------|------|---------|
| `bathroom` | Bathroom | Humidity + Temp | `bathroom` | Detect shower humidity |
| `bedroom` | Master Bedroom | CO2 + Temp | `bedroom` | Monitor overnight CO2 |
| `office` | Home Office | CO2 + Hum + Temp | `office` | Workday air quality |
| `kitchen` | Kitchen | Humidity + Temp | none | Cooking humidity |

### How to Configure

In **FAN Configuration**:
1. Select your FAN device
2. Navigate to **Area Sensors**
3. Add areas with:
   - **Area ID** – Unique name (e.g., "bedroom")
   - **Enable area sensor** – For humidity/temperature monitoring
   - **Enable CO2** – For CO2 monitoring in this area
   - **Zone ID** – Link to a zone for valve control (optional)

### Area vs Zone

| Aspect | Area | Zone |
|--------|------|------|
| **Purpose** | Sensor grouping | Physical airflow control |
| **What** | Logical room definition | Duct/valve control point |
| **Config** | Sensor entities mapped | Valve/actuator mapped |
| **Multiple areas per zone?** | Yes | No (1:1 for actuation) |

---

## Zones

### What They Are

**Zones** are physical control points in your ventilation system. Valves (dampers) can reduce the air going into one zone.

### Zone Types

- **ORCON Native Zones** – Built into your FAN system, read-only
- **Custom Valves** – Physical valves (e.g., Shelly 2PM Gen3) you add to ducts

> **⚠️ Important**: For now Ramses Extras only supports custom-build valves controlled by Shelly devices. Other valve types may be supported in future versions.


### How Zones Relate to Areas

```
Zone (bathroom) ←── Area (bathroom)
      │                   │
      │            Temperature: sensor.bath_temp
      │            Humidity: sensor.bath_humidity
      │            CO2: sensor.bath_co2
      │
   Actuator: button.bathroom_valve_open/close
   Position: 0-100%
   Safety: min 15%, max 90%
```

When an **area** has high humidity or CO2, and it's linked to a **zone**, the zone's valve can open to increase airflow to that room.

### How to Configure

In **FAN Configuration**:
1. Select your FAN device
2. Navigate to **Zones**
3. Add zones:
   - **ORCON Native** – Select from detected zones
   - **Custom Valve** – Map valve entities and set safety limits

---

## REMs (Remote Devices)

### What They Are

**REM** devices are physical remote controls (like an ORCON wall-mounted remote) that can control your FAN:

- Send commands: Fan speed, Auto, Away, Timer
- Paired to a specific FAN device
- Ramses Extras can detect and respond to REM button presses


### How REMs Integrate

REM's can be configured in Ramses Extras to belong to an area (and it's FAN). Then when the REM is pressed, the FAN will respond like normal, but also Ramses Extras will detect this and react on it. How depends on the current status of the system (auto modes, other demands).

### How to Configure

In the **remote_binding** feature:
1. Select your FAN device
2. Add REM binding
3. Configure the REM:
   - **REM ID** – Select from discovered REMs or enter the device ID manually
   - **Enabled** – Toggle to enable/disable this REM binding
   - **Zone ID** (optional) – Link to a zone for location context
   - **Area ID** (optional) – Link to an area for location context
4. Save the configuration


---

## How They All Work Together

### Example: Bathroom Humidity Spike

```
1. Shower starts
        ↓
2. Area 'bathroom' humidity rises rapidly
   (sensor.bathroom_humidity → 85%)
        ↓
3. Humidity Control detects spike
   (via area sensor configuration)
        ↓
4. Zone 'bathroom' has demand
   (area linked to zone via zone_id)
        ↓
6. Fan speed increases (via arbiter)
   (humidity demand + zone demand)
        ↓
5. Zone valve opens to max_position (100%)
   Other zones close a bit depending on their demand and FAN speed
        ↓
7. Humidity normalizes
        ↓
8. FAN speed returns to normal
        ↓
9. All Zone valves return to max_position
```

### Example: Bedroom CO2 Overnight

```
1. Bedroom CO2 rises overnight
   (Area 'bedroom' CO2 sensor)
        ↓
2. CO2 Control detects threshold exceeded
   (1000 ppm threshold configured)
        ↓
3. Fan speed increases (CO2 has priority)
        ↓
4. Zone 'bedroom' opens (if configured)
   Other zones close a bit to keep the same airflow
        ↓
5. CO2 levels drop, fan returns to normal
```

### Example: REM Override

```
1. User presses 'High' on physical REM
        ↓
2. Ramses RF detects command
        ↓
3. Ramses Extras updates control mode
   → Manual override active
        ↓
4. Fan goes to high speed
        ↓
5. Arbiter calculates how to set the zone valves depending on
   other demands like Automation (Humidity/CO2)
        ↓
6. Press 'Auto' on REM to resume automation or
   wait for the manual override to expire (configurable timeout)
```

---

## Quick Reference

| Concept | Location | Purpose | User Config? |
|---------|----------|---------|--------------|
| **Internal Sensors** | FAN device | Default sensor sources | Yes (can override) |
| **Areas** | sensor_control feature | Room-level monitoring | Yes |
| **Zones** | zones feature | Physical airflow control | Yes |
| **REMs** | remote_binding feature | Physical remote controls | Yes (binding) |

## Configuration Flow

### Setting Up a Complete Room

To fully configure a bedroom with CO2 monitoring and valve control:

1. **Sensors** (Home Assistant)
   - Add CO2 sensor to HA (e.g., `sensor.bedroom_co2`)
   - Add temperature/humidity sensor (e.g., `sensor.bedroom_temp`, `sensor.bedroom_humidity`)

2. **Zone** (Ramses Extras zones feature)
   - Add custom valve zone: `bedroom`
   - Map valve entities (open/close buttons)
   - Set min/max positions (e.g., 15%/100%)

3. **Area** (Ramses Extras sensor_control feature)
   - Add area sensor: Area ID = `bedroom`
   - Enable CO2, map `sensor.bedroom_co2`
   - Set threshold (e.g., 1000 ppm)
   - Set Zone ID = `bedroom` (links to zone)

4. **Enable CO2 Control** (Ramses Extras features)
   - Enable for this FAN device

5. **Result**
   - When bedroom CO2 > 1000 ppm → Zone opens, others may close a bit to maintain airflow → Fan increases
   - When CO2 normalizes → all zones open → Fan normalizes

Back to: [Home](Home) | Prev: [Hello World](Hello-World) | Next: [DIY Zone Valves](DIY-Zone-Valves)
