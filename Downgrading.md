# Downgrading

This page explains how to go back to an older version of ramses_extras,
and how to restore your configuration if a newer version migrated it.

> **Applies to downgrades from version 0.28.0 and up.** Earlier versions
> did not rewrite your configuration, so downgrading those is just a
> matter of installing the older code.

## Why configuration matters when downgrading

Version 0.28.0 introduced **one-way configuration migrations** that run
once at startup:

- Indoor spike detection settings moved from Sensor Control
  (`sources.indoor_humidity.spike_*`) into the Humidity Control per-fan
  section.
- CO2 Control and Temperature Control settings moved from global
  feature-wide values into per-fan sections.

Before the first migration runs, ramses_extras automatically saves a
snapshot of your complete configuration to:

```
<config>/.storage/ramses_extras.config_backup
```

(with `<config>` your Home Assistant configuration directory, e.g.
`/config` inside a container). The file keeps up to 5 timestamped
snapshots per config entry — the oldest one is the original,
pre-migration configuration.

## Step 1 — Install the older version

**Via HACS:**

1. Open HACS and find **Ramses Extras**.
2. Open the three-dot menu (top right) and choose **Redownload**.
3. Under *Need a different version?*, select the version you want.
4. Click **Download**, then restart Home Assistant.

**Manual install / git checkout:** replace the
`custom_components/ramses_extras` folder with the older version and
restart Home Assistant.

## Step 2 — Restore the pre-migration configuration (optional)

If you only downgrade briefly or never customised the migrated settings,
you can skip this step. Nothing breaks without it — the older version
simply falls back to default values for the migrated settings, because
it cannot read the new per-fan locations.

To get your exact old settings back, restore the backup **while Home
Assistant is stopped** (or at least before starting it with the old
version):

1. Open `<config>/.storage/ramses_extras.config_backup`. It looks like:

   ```json
   {
     "data": {
       "entries": {
         "<entry_id>": {
           "backups": [
             {
               "at": "2026-12-18T10:44:57+00:00",
               "migrations": ["co2_temp_settings_to_per_device"],
               "options": { ... },
               "data": { ... }
             }
           ]
         }
       }
     }
   }
   ```

2. Pick the backup record you want — normally the **oldest** one (the
   first entry in `backups`), taken before any migration ran.
3. Open `<config>/.storage/core.config_entries` and find the
   `ramses_extras` entry (search for `"domain": "ramses_extras"`).
4. Replace that entry's `options` object with the backup's `options`
   object (and `data` with the backup's `data` if you want a complete
   restore). Keep the JSON structure intact — the rest of the entry
   (`entry_id`, `version`, keys outside `options`/`data`) must stay
   unchanged.
5. Save the file and start Home Assistant.

> **Tip:** make a copy of `core.config_entries` before editing it. A
> syntax error in that file prevents Home Assistant from starting.

## Step 3 — Verify

After the restart, check **Settings → Devices & Services → Ramses
Extras → Configure** and walk through the Humidity / CO2 / Temperature
steps: your pre-upgrade values should be back. The integration log
(`config/home-assistant.log`) should show no migration messages — the
migrations only run when the new code sees old-style configuration.

## Notes

- Multiple migration backups may exist if you upgraded more than once.
  Each record lists which migrations ran before it in its `migrations`
  array, so you can pick the right point in time.
- The backup file itself is never written or deleted by older versions —
  it survives the downgrade untouched.
- Configuration edited *after* the migration (in the new version) lives
  in the new per-fan locations and is invisible to older versions even
  after a restore. If you want to keep those edits, note them down and
  re-enter them after downgrading.
