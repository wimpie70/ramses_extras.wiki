# Getting Started (Users)

## Prerequisites

- Home Assistant >=2026.1.0 installed and running.
- The `ramses_cc` integration installed and working (device communication).
- `ramses_extras` installed (typically via HACS or manual install).

## Ramses RF prerequisite: bound REM (for FAN-related features)

When using FAN-related features, make sure Ramses RF has the **bound** trait defined for your FAN.

Example:

```
"37:168270":
  class: REM
"32:153289":
  bound: "37:168270"
  class: FAN
```

## Enable Ramses Extras (UI)

After Installing Ramses Extras (HACS or manual) it still needs to be added to HA.

1. Go to:
   - **Settings → Devices & Services**
2. Click:
   - **Add Integration**
3. Search for:
   - **Ramses Extras**
4. When the configuration menu pops-up, select which features to enable.
This menu can be entered later from the gear icon.
Some features will have their own setup menu's.

## Verify it is working

- Check Home Assistant logs for `ramses_extras` startup messages.
- Confirm expected entities appear for enabled features.

## Lovelace cards

Some features provide custom Lovelace cards (JavaScript). Once the integration is set up and cards are deployed/registered, you can add cards through the Lovelace UI.
This may need a restart and a browser reload. Reload the browser with cleared cache (Ctrl-Shft-R or Command (⌘)-Shft-R (MAC))

If you upgraded from an older version, you may still have a legacy Lovelace resource entry that points to a versioned directory:

- `/local/ramses_extras/vX.Y.Z/helpers/main.js`

Remove any legacy `/local/ramses_extras/v...` resource entries from:

- **Settings → Dashboards → Resources**

Then add the current bootstrap resource (type: `module`):

- `/local/ramses_extras/helpers/main.js?v=<version>`

Also restart HA and your hard-reload your browser

## Next

- Architecture overview: [Overview](Overview)
- Deeper: [Feature System](Feature-System)

Back to: [Home](Home)

Prev: [Overview](Overview)
Next: [Getting Started (Developers)](Getting-Started-Devs)
