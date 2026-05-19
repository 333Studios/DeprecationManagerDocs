# Deprecation Manager

**Stop old assets from sneaking back into production.**

Deprecation Manager is an editor-focused Unreal Engine 5 plugin that gives teams a real **do not use this anymore** workflow for project assets.

You replace a Blueprint, material, mesh, texture, animation, or UI asset, but the old one still sits somewhere in the project forever. Months later, someone drags it back into production by mistake. Deprecation Manager makes that legacy content visible, auditable, and harder to reuse accidentally.

## What It Does

- Mark Unreal assets as **Deprecated**.
- Show a clear warning badge in the Content Browser.
- Add optional replacement asset hints.
- Scan the project for deprecated assets, unused candidates, and deprecated assets that are still referenced.
- Detect deprecated assets referenced or loaded during Play In Editor.
- Report deprecated usage through Unreal Data Validation.
- Move selected legacy assets into a quarantine folder.
- Export Markdown and JSON audit reports.
- Run commandlet-friendly audits for CI and build-gate workflows.

## Documentation

- [Quick Start](docs/QUICK_START.md)
- [Core Workflows](docs/WORKFLOWS.md)
- [Settings Reference](docs/SETTINGS.md)
- [Reports and CI](docs/REPORTS_AND_CI.md)
- [Engine Version Notes](docs/ENGINE_VERSION_NOTES.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [FAQ](FAQ.md)
- [Fab Listing Copy](FAB_LISTING.md)

## Quick Start

1. Install the plugin into your Unreal Engine project.
2. Enable **Deprecation Manager** from **Edit > Plugins**.
3. Restart the editor if Unreal asks you to.
4. Select one or more assets in the Content Browser.
5. Right-click and choose **Deprecation Manager > Mark as Deprecated**.
6. Open **Tools > Deprecation Manager**.
7. Press **Scan Project** to audit deprecated assets, unused candidates, and referenced deprecated assets.

For the full walkthrough, see [Quick Start](docs/QUICK_START.md).

## Main Concepts

### Deprecated Asset

An asset marked as outdated and not intended for new production use. The asset is not deleted and can be cleared later if needed.

### Replacement Asset

An optional hint that points users to the asset they should use instead. This is useful when a legacy Blueprint, material, mesh, texture, or animation has a known successor.

### Referenced Deprecated Asset

A deprecated asset that is still referenced by other project content. These are the assets most likely to cause pipeline issues because they are still part of active content.

### Unused Candidate

An asset that currently appears to have no project references. Deprecation Manager does not automatically mark unused assets as deprecated, because unused does not always mean unwanted.

### Quarantine Folder

A configurable folder used to isolate legacy assets from active production folders. The default path is:

```text
/Game/DeprecatedAssets
```

## Typical Team Workflow

```mermaid
flowchart LR
    A["Replace old asset"] --> B["Mark old asset as Deprecated"]
    B --> C["Set replacement asset"]
    C --> D["Scan project"]
    D --> E{"Still referenced?"}
    E -- "Yes" --> F["Fix references or report issue"]
    E -- "No" --> G["Move to quarantine folder"]
    F --> H["Validate / run CI audit"]
    G --> H
```

## Editor Features

- Content Browser right-click actions.
- Visual deprecated badge overlays.
- Rich deprecated asset tooltip.
- Dedicated Deprecation Manager audit window.
- Bulk mark and clear actions.
- Replacement asset assignment.
- Quarantine action.
- Markdown and JSON report export.
- Project Settings integration.

## Validation and Runtime Guard

Deprecation Manager can report deprecated asset usage through two safety nets:

- **Data Validation**: reports deprecated asset issues during validation workflows as warnings or errors.
- **PIE Guard**: detects deprecated assets referenced or loaded during Play In Editor and shows one summarized notification per PIE session.

Example PIE Guard summary:

```text
DEPRECATION MANAGER: 3 deprecated asset(s) were loaded or referenced in PIE. Check the Output Log for details.
```

## Commandlet Usage

Deprecation Manager includes an audit commandlet for automated checks:

```text
UnrealEditor-Cmd.exe YourProject.uproject -run=DeprecationManagerAudit -FailOnReferencedDeprecated
```

Common parameters:

- `-FailOnReferencedDeprecated`
- `-NoFailOnReferencedDeprecated`
- `-ReportAll`

See [Reports and CI](docs/REPORTS_AND_CI.md) for more details.

## Engine Version Notes

The plugin supports its core workflow across supported UE5 versions.

Native Content Browser filtering depends on Unreal's `UserAssetTagsEditor` support. In UE versions that do not include that system, deprecated assets can still be marked, displayed, audited, validated, guarded in PIE, quarantined, and reported, but native Content Browser filtering is not available.

See [Engine Version Notes](docs/ENGINE_VERSION_NOTES.md).

## Important Notes

- Deprecation Manager is an editor plugin.
- It is not intended to be included in packaged runtime builds.
- PIE Guard is designed for Play In Editor workflows.
- The plugin stores its own deprecation metadata.
- The plugin does not modify Unreal's native Blueprint deprecation flag.
- Unreal's **Data Validation** plugin must be enabled.

## Support

Use this repository as the public documentation hub for Deprecation Manager.

For questions, bug reports, and workflow requests, use the support channel provided with the Fab listing.
