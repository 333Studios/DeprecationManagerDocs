# Deprecation Manager

**Stop old assets from sneaking back into production.**

Deprecation Manager is an editor-only Unreal Engine 5 plugin for teams that need a clear, visible, and enforceable way to mark outdated assets as **Deprecated**.

In large Unreal projects, legacy content tends to survive forever. A Blueprint, material, mesh, texture, animation, or other asset gets replaced, but the old version stays buried somewhere in the project. Months later, someone drags it back into production by mistake.

Deprecation Manager gives your project a real **do not use this anymore** workflow.

## Key Features

- Mark assets as **Deprecated** from the Content Browser or manager window.
- Show a large warning badge directly on deprecated assets.
- Store optional replacement asset hints so users know what to use instead.
- Audit deprecated assets, unused candidates, and deprecated assets still referenced.
- Detect deprecated assets during Play In Editor with a summarized PIE Guard notification.
- Report deprecated usage through Unreal Data Validation as warnings or errors.
- Move selected legacy assets into a quarantine folder such as `/Game/DeprecatedAssets`.
- Export audit reports as Markdown and JSON.
- Run commandlet-friendly audits for CI or build-gate workflows.

## Basic Workflow

1. Select one or more assets in the Content Browser.
2. Right-click and choose **Deprecation Manager > Mark as Deprecated**.
3. Optionally set a replacement asset.
4. Open **Tools > Deprecation Manager**.
5. Run **Scan Project**.
6. Review deprecated assets, unused candidates, referenced deprecated assets, and replacement hints.
7. Use validation, PIE Guard, reports, quarantine, or CI commandlets to enforce cleanup.

## Replacement Assets

Deprecated assets can store an optional replacement asset.

This helps artists, designers, and developers understand what they should use instead without asking around or digging through project history.

## PIE Guard

PIE Guard detects deprecated assets that are loaded or referenced during Play In Editor.

Instead of showing one notification per asset, Deprecation Manager shows a single summary notification and logs the detailed asset list to the Output Log.

```text
DEPRECATION MANAGER: 3 deprecated asset(s) were loaded or referenced in PIE. Check the Output Log for details.
```

## Data Validation

Deprecation Manager integrates with Unreal's Data Validation system.

Validation can be configured as:

- **Disabled**: skip validation.
- **Warning**: report deprecated assets without blocking workflows.
- **Error**: fail validation when deprecated assets are detected.

## Quarantine Folder

Deprecated assets can be moved into a quarantine folder to reduce accidental reuse.

Default:

```text
/Game/DeprecatedAssets
```

## Engine Version Notes

Deprecation Manager is designed for Unreal Engine 5.

The deprecated marker, manager window, audit workflow, validation, replacement hints, quarantine workflow, reports, commandlet, and PIE Guard are supported across the plugin's supported UE5 versions.

Content Browser filtering uses Unreal's native User Asset Tags workflow where available. In older UE versions that do not include UserAssetTagsEditor, deprecated assets can still be marked, displayed, audited, validated, and guarded, but the native Content Browser filter is not available.

## Important Notes

- Deprecation Manager is an editor plugin.
- PIE Guard runs in editor Play In Editor workflows.
- It does not modify Unreal's native Blueprint deprecation flag.
- It is designed to mark project assets safely without recompiling Blueprints just to apply a deprecated marker.

