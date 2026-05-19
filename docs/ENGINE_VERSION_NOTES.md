# Engine Version Notes

Deprecation Manager is built for Unreal Engine 5 editor workflows.

## Core Feature Support

The core workflow is designed to work across supported UE5 versions:

- Mark assets as deprecated.
- Clear deprecated markers.
- Show deprecated visual badges.
- Store replacement asset hints.
- Scan project content.
- Detect referenced deprecated assets.
- Detect unused candidates.
- Export Markdown and JSON reports.
- Run Data Validation integration.
- Run PIE Guard.
- Move assets to quarantine.

## Content Browser Filtering

Native Content Browser filtering depends on Unreal's `UserAssetTagsEditor` support.

When the engine version includes the required asset tag editor support, Deprecation Manager can expose deprecated asset tags to native Content Browser filtering.

In UE versions without that system, the plugin still supports the main deprecation workflow, but native Content Browser filtering is not available.

## UE 5.0 to UE 5.6 Note

In UE 5.0 to UE 5.6, use the Deprecation Manager audit window, visual badges, PIE Guard, validation, quarantine, and reports to find and manage deprecated assets.

Native Content Browser filtering is not available in these versions.

## UE 5.7 and Newer Note

On supported newer versions with `UserAssetTagsEditor`, deprecated asset tags can be used by the native Content Browser filtering workflow.

## Blueprint Deprecation Flag

Deprecation Manager does not use Unreal's native Blueprint deprecation flag.

This is intentional. The plugin is designed as an asset-level production marker and should not trigger unrelated Blueprint deprecation behavior.

## Packaged Builds

Deprecation Manager is an editor plugin.

It is intended for:

- Editor content hygiene.
- Data Validation.
- PIE checks.
- Reports.
- Commandlet audits.
- CI build gates.

It is not intended to ship inside packaged runtime builds.
