# Setup and recovery

## Install or adopt

Manual sections for [installation](https://fluid-base-for-divi.com/user-manual/#firstsetup), [preset changes](https://fluid-base-for-divi.com/user-manual/#manual-style), [sync and import](https://fluid-base-for-divi.com/user-manual/#settings) and [deactivation](https://fluid-base-for-divi.com/user-manual/#deactivation-cleanup).

Use the distribution supplied for this site. Check the active Divi version and package requirements. In WordPress use Plugins → Add New Plugin → Upload Plugin, install the ZIP, activate it and open Divi → Fluid Base → Setup. The Skill itself contains no plugin files.

On an existing site, identify representative layouts and any manual exceptions before applying changes. A full site backup covers saved content. The plugin's JSON export covers configuration. Use staging when available for broad changes.

### Divi 5

The first-run wizard distinguishes new and existing sites. Applying a Fluid Base preset replaces the plugin configuration. Divi module presets still define reusable module styles. Under Setup → Style, **Divi-Like** starts closer to Divi's proportions and **Fluid Base** uses the plugin's own proportions. Both offer a typography-only option and one that includes spacing and layout. Choose the scope separately from the proportions.

- For a new design the wizard starts with **Fluid Base – Fluid Typography & Spacing**. This brings in layout and spacing as well as type. On an existing site check for additional gaps and changed widths.
- For an existing design whose layout should stay intact, consider **Fluid Base – Fluid Typography**. Text changes can still change wrapping and page height.
- For selective adoption use **Custom Setup – No Active Settings** and enable only the needed settings. On a configured site switching to this preset can release managed fields and restore earlier values. It is not a harmless preview.

Save and exit the Visual Builder before replacing a configuration. Later preset changes live under Setup → Style. Wait for application to finish, check Override Sync, continue to Setup and reload before reopening the Builder. An old open tab can save stale field values. For ordinary edits use **Save & Apply** in the panel you changed. Each panel saves separately.

### Divi 4

First activation applies the full typography and spacing preset directly. Shared styles work through CSS and leave saved page content intact. Account for that impact before activating. Legacy modules on Divi 5 can retain Divi 4 behavior. See [field behavior](design.md#one-exception).

## When a value does not stick

1. Check whether the element belongs to Builder content, a classic theme area or another plugin. Inspect the enabled panel, assigned variable, module state, Divi preset, device, hover state and custom CSS. Compare one affected and one unaffected instance.
2. On Divi 5, inspect **UI / Export / Import / Sync → Override Sync → Status**. Let the current operation finish. Follow any reported error before retrying. Reload the Builder and inspect the saved field. If only the public page is stale, check generated styles and page caches before touching content.
3. For a missing shared font-size connection, verify Typography Overrides, the selected shared size and Font Size Sync first. **Repair Module Ownership** in Reset targets missing connections and preserves manual values and exceptions. Use it only when the connection should exist.
4. **Reset Override Sync** forces current settings back onto supported fields. It can replace later manual values and clear individual control states. Use only for an intended reset with its scope understood. A cache issue does not justify this action.

## Preserve or restore

Divi 5 can write supported Builder fields. Fluid Base records the first original state, including an unset field. Routine changes protect later manual edits. Moving a module keeps its identity. Recreating it in the same position does not transfer its backup.

- **Export** after saving the relevant panels. **Import** replaces configuration and can update supported saved Divi 5 fields. Check sync and representative pages afterwards. A JSON export cannot recover individual page edits.
- **Deactivate Only** retains settings, Divi variables and saved values. Generated Fluid Base CSS stops. Check dependent layouts.
- **Restore Everything** can overwrite later edits with stored originals, including released fields and trashed Divi 5 content. Missing backups cannot reconstruct previous values.
- **Remove Fluid Base completely** adds cleanup of plugin data and references. Check for custom CSS and calculations that depend on the variables. Review the final report for unresolved references before deleting plugin files.

For a single field use [the module controls](design.md#one-exception). Before a broad operation state what may be replaced and confirm that the requested outcome covers it. If the operation fails, preserve the recovery data and report the last confirmed state.
