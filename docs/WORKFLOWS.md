# Core Workflows

Deprecation Manager is designed around production workflows, not just asset tagging.

## Mark Assets as Deprecated

Use this when an asset has been replaced, should not be used in new content, or needs to be isolated before deletion.

1. Select assets in the Content Browser.
2. Right-click and choose **Deprecation Manager > Mark as Deprecated**.
3. Optionally set a replacement asset.
4. Run a scan to check whether the asset is still referenced.

Marking an asset as deprecated does not delete it and does not modify Unreal's native Blueprint deprecation flag.

## Clear Deprecated Marker

Use this when an asset was marked by mistake or has been approved for production again.

1. Select the deprecated asset.
2. Use **Deprecation Manager > Clear Deprecated Mark**.
3. Rescan or refresh the manager window.

The asset is removed from deprecated audit results once its marker is cleared.

## Replacement Asset Hints

Replacement hints answer the question: **what should I use instead?**

A deprecated asset can point to another asset as its recommended replacement. This appears in the manager window, tooltip details, reports, and audit data.

Good replacement examples:

- `M_OldMetal` -> `M_MasterMetal`
- `BP_LegacyWeapon` -> `BP_WeaponBase`
- `T_Armor_Diffuse_Old` -> `T_Armor_Diffuse`

## Referenced Deprecated Cleanup

Referenced deprecated assets are usually the highest priority.

Recommended flow:

1. Open **Tools > Deprecation Manager**.
2. Press **Scan Project**.
3. Filter by **Refs** or **Problems**.
4. Inspect assets with non-zero referencer counts.
5. Replace references manually where needed.
6. Export a report if the cleanup needs review or ticket tracking.

## PIE Guard Workflow

PIE Guard helps catch deprecated assets that are still loaded or referenced during Play In Editor.

1. Enable PIE Guard in Project Settings.
2. Press Play.
3. If deprecated assets are detected, Deprecation Manager shows one summary notification.
4. Open the Output Log to inspect the detailed list.

PIE Guard is intentionally summarized to avoid notification spam.

## Quarantine Workflow

Quarantine is useful when you want old content out of active folders while keeping it available for reference.

Default folder:

```text
/Game/DeprecatedAssets
```

Recommended flow:

1. Mark the old assets as deprecated.
2. Set replacement assets where possible.
3. Run a project scan.
4. Confirm the assets are safe to isolate.
5. Move selected assets to quarantine.
6. Fix redirectors if Unreal creates them during asset moves.

## Reports Workflow

Export reports when deprecated asset cleanup needs to be reviewed outside Unreal.

Reports are useful for:

- Sprint cleanup tasks.
- Production reviews.
- Technical art audits.
- CI artifacts.
- Long-running project hygiene.

The plugin exports both Markdown and JSON so humans and automation can use the same audit data.
