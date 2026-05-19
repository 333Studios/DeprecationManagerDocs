# Troubleshooting

## The plugin does not appear in Unreal

Check that the plugin is installed here:

```text
YourProject/Plugins/DeprecationManager
```

Then confirm:

- The `.uplugin` file is inside the `DeprecationManager` plugin folder.
- The plugin is enabled in **Edit > Plugins**.
- The editor was restarted after enabling the plugin.

## Data Validation is not reporting deprecated assets

Check:

- Unreal's **Data Validation** plugin is enabled.
- Deprecation Manager's validator setting is enabled.
- Validation severity is not set to **Disabled**.
- The asset is actually marked as deprecated.

## PIE Guard is not reporting anything

Check:

- PIE Guard is enabled in Project Settings.
- The deprecated asset is actually referenced or loaded during Play In Editor.
- The Output Log is open if you want the detailed asset list.

PIE Guard shows one summary notification per PIE session to avoid notification spam.

## A deprecated badge does not refresh immediately

Content Browser thumbnails can sometimes require a refresh depending on the engine version and current browser state.

Try:

- Rescanning in the Deprecation Manager window.
- Changing folders and returning.
- Refreshing the Content Browser.
- Saving the asset if the marker was just changed.

## Content Browser filtering is missing

Native Content Browser filtering requires engine support for Unreal's asset tag editor workflow.

In UE 5.0 to UE 5.6, use the Deprecation Manager window filters instead. The assets can still be marked, badged, scanned, validated, guarded in PIE, quarantined, and reported.

## Replacement hints are not shared with the team

Replacement hints are stored in the configured metadata file.

Default:

```text
Config/DeprecationManagerMetadata.json
```

Commit this file to source control if replacement hints should be shared across machines.

## Commandlet does not fail CI

Check whether you are passing:

```text
-FailOnReferencedDeprecated
```

Also check the setting:

```text
Commandlet Fails on Referenced Deprecated
```

If `-NoFailOnReferencedDeprecated` is passed, it overrides failure behavior.

## Too many assets appear as unused candidates

Unused candidates are suggestions, not automatic decisions.

Some assets may be loaded dynamically, referenced by naming convention, referenced from external data, or intentionally kept for future use. Review candidates before marking them as deprecated.

## Quarantine move creates redirectors

Moving assets in Unreal can create redirectors.

After moving assets to quarantine, use Unreal's normal redirector cleanup workflow:

1. Right-click the affected folder.
2. Choose **Fix Up Redirectors in Folder**.
3. Save changed assets.
