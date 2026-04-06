# Configuration Export/Import

Save, share, and restore your Ramses Extras configuration.

## Overview

Ramses Extras stores all configuration in a structured model that can be exported to YAML. This is useful for:

- **Backup** – Save your complete configuration
- **Support** – Share your setup when asking for help
- **Documentation** – Review your configuration in a readable format
- **Migration** – Move settings between Home Assistant instances
- **Version Control** – Track configuration changes over time

## Export

### How to Export

You can export configuration via WebSocket command:

```json
{
  "type": "ramses_extras/ramses_debugger/config/export"
}
```

The export is returned as YAML content in the WebSocket response.

### What Gets Exported

The export includes:

- **Integration metadata** – Schema version, feature list
- **Device configuration** – FAN devices, REM devices
- **Feature settings** – All enabled features and their per-device settings
- **Sensor Control mappings** – Which entities provide sensor data
- **Remote bindings** – FAN → REM associations
- **Zone definitions** – All configured zones and their settings
- **Area sensors** – Multi-room sensor configurations

### What's Excluded

For security and privacy, the export excludes:

- Passwords and credentials
- API keys
- Transient runtime data (caches, last-seen timestamps)
- Discovery hints that were never explicitly accepted
- Internal debugging state

### Example Export

```yaml
ramses_extras:
  schema_version: 1
  exported_at: "2026-04-05T14:30:00"
  
  devices:
    fans:
      - device_id: "32:153289"
        label: "Main Ventilation"
    remotes:
      - device_id: "37:169161"
        label: "Living Room Remote"
  
  features:
    default:
      enabled_devices:
        - "32:153289"
    
    humidity_control:
      devices:
        "32:153289":
          enabled: true
    
    co2_control:
      devices:
        "32:153289":
          enabled: true
    
    zones:
      FANs:
        "32:153289":
          - zone_id: "bathroom"
            label: "Bathroom"
            source_type: "orcon_native"
            enabled: true
            sensors:
              humidity_entity: "sensor.bathroom_humidity"
              temperature_entity: "sensor.bathroom_temperature"
            capabilities:
              reports_position: true
              controllable: false
          
          - zone_id: "bedroom"
            label: "Master Bedroom"
            source_type: "custom_valve"
            enabled: true
            sensors:
              humidity_entity: "sensor.bedroom_humidity"
              co2_entity: "sensor.bedroom_co2"
            actuator:
              kind: "shelly_2pm_gen3"
              open_entity: "button.bedroom_valve_open"
              close_entity: "button.bedroom_valve_close"
              position_entity: "sensor.bedroom_valve_position"
              min_position: 15  # Never set to 0! Protects FAN from backpressure
              max_position: 90
            capabilities:
              reports_position: true
              controllable: true
    
    remote_binding:
      FANs:
        "32:153289":
          REMs:
            - rem_id: "37:169161"
    
    sensor_control:
      "32:153289":
        indoor:
          temperature:
            kind: "internal"
          humidity:
            kind: "internal"
        outdoor:
          temperature:
            kind: "internal"
          humidity:
            kind: "internal"
        co2:
          main:
            kind: "external"
            entity_id: "sensor.living_room_co2"
        abs_humidity_inputs:
          indoor:
            temperature:
              kind: "internal"
            humidity:
              kind: "internal"
```

### Redacted Export

For sharing in public forums, the export automatically redacts sensitive values:
- Device IDs → `[REDACTED]`
- Entity IDs → `[REDACTED]`
- Labels → `[REDACTED]`

This is done automatically when exporting through the UI.

## Import

### Current Status

**Validated YAML import is available** but should be used with caution. The import:

- Validates the YAML structure against the schema
- Checks that referenced entities exist in Home Assistant
- Verifies device IDs are valid
- Reports errors per feature section

### How to Import

#### Via WebSocket Command

```json
{
  "type": "ramses_extras/ramses_debugger/config/import",
  "yaml_content": "...",
  "dry_run": true
}
```

The `yaml_content` should contain the full YAML configuration to import.

### Validation Results

The import returns detailed validation results:

```json
{
  "valid": false,
  "framework_errors": [],
  "feature_errors": {
    "zones": [
      "Zone 'bedroom' on FAN '32:153289': actuator entity 'button.bedroom_valve_open' does not exist"
    ],
    "remote_binding": [],
    "sensor_control": []
  }
}
```

### Import Behavior

When importing with `dry_run: false`:

1. **Full validation** – Schema, entities, constraints
2. **Per-section import** – Each feature section is imported independently
3. **Error reporting** – Errors are reported per feature, not blocking
4. **Merge strategy** – Existing config is updated, not replaced
5. **Persistence** – Changes are saved to the config entry

### Safe Import Workflow

```
1. Always start with dry_run: true
2. Review validation errors
3. Fix any missing entities or issues
4. Run again with dry_run: false
5. Verify configuration in the UI
```

## Migration

### When Migrating to a New Home Assistant Instance

1. **Export from old instance** – Generate full YAML export
2. **Set up Ramses Extras** – Install integration, configure basic options
3. **Ensure entities exist** – CO2 sensors, valve entities, etc. must exist first
4. **Import YAML** – Use the import service with your backup
5. **Verify** – Check each feature in the UI

### Common Migration Issues

| Issue | Solution |
|-------|----------|
| Entity not found | Create the entity in HA before importing |
| Device ID mismatch | Update device IDs in YAML to match new instance |
| Missing hardware | Set up Shelly devices, valves, etc. before importing |
| Different entity IDs | Use HA's entity registry to match old names, or edit YAML |

## Best Practices

### Regular Backups

Export your configuration periodically via WebSocket command or through the Ramses Debugger UI.

### Before Major Changes

Always export before:
- Adding new zones
- Changing remote bindings
- Modifying complex sensor mappings
- Upgrading to new versions

### For Support Requests

When asking for help:

1. Generate a redacted export
2. Describe the problem
3. Include relevant log excerpts
4. Share the redacted YAML

This gives maintainers your complete configuration context.

### Version Control

Store your exports in git:

```bash
# Add to your Home Assistant config git repository
git add ramses_extras_config.yaml
git commit -m "Update Ramses Extras config - added bedroom zone"
```

## Troubleshooting

### "Import fails with entity errors"

The YAML references entities that don't exist. Solutions:
- Create the entities first
- Update YAML with correct entity IDs
- Remove sections that aren't applicable

### "Import succeeds but settings don't appear"

Check:
- Was `dry_run: true` left on by mistake?
- Did you restart Home Assistant after import?
- Check the Ramses Extras configuration UI to verify

### "Export is empty or incomplete"

Check:
- Is Ramses Extras properly configured?
- Are features enabled for devices?
- Check Home Assistant logs for errors during export

### "Can't find the export file"

The service call requires an absolute path:
- Correct: `/config/ramses_extras.yaml`
- Incorrect: `ramses_extras.yaml`

### "Validation says schema is invalid"

Check:
- Schema version in YAML matches current version
- YAML syntax is valid (use a YAML linter)
- Required sections are present

## Advanced Usage

### Partial Import

The import processes the entire YAML configuration. Partial imports are not currently supported.

### Dynamic Exports

The export includes timestamps and metadata automatically. No template variables are needed.

### Debugging Config Issues

Use the Ramses Debugger to inspect configuration:

```json
{
  "type": "ramses_extras/ramses_debugger/config/diagnostics"
}
```

Back to: [Home](Home) | Prev: [Concepts: Zones, Areas, REMs, Sensors](Concepts-Zones-Areas-REMs-Sensors) | Next: [Development Guide](Development-Guide)
