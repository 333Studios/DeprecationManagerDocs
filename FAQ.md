# Deprecation Manager FAQ

## What does Deprecation Manager do?

Deprecation Manager lets you mark Unreal Engine assets as **Deprecated** so your team knows they should no longer be used in production.

It adds visual warnings, audit tools, replacement hints, validation, PIE detection, reports, and quarantine workflows around deprecated project content.

## What problem is it solving?

In large Unreal projects, old assets often survive long after they have been replaced.

The replacement is correct, but the old Blueprint, material, mesh, texture, animation, or UI asset is still in the project. Later, someone reuses it by accident. Deprecation Manager creates a clear workflow for flagging that content before it sneaks back into production.

## What asset types can be marked as deprecated?

Any Unreal asset can be marked, including:

- Blueprints.
- Blueprint classes.
- Materials.
- Material instances.
- Static meshes.
- Skeletal meshes.
- Textures.
- Animations.
- UI assets.
- Data assets.
- Levels.
- Other project assets.

## Does it delete assets?

No. Marking an asset as deprecated does not delete it.

The tool makes old assets visible, searchable, reportable, and safer to manage. If you want stronger separation, you can move selected assets into a quarantine folder.

## Can I clear the deprecated marker?

Yes. Deprecated assets can be unmarked at any time.

## Can I set a replacement asset?

Yes. Deprecated assets can store an optional replacement asset hint.

This lets users see what they should use instead when they inspect the asset, run audits, or review reports.

## Are replacement hints shared with the team?

Replacement hints are stored in the configured metadata file.

Default:

```text
Config/DeprecationManagerMetadata.json
```

Commit that file to source control if you want replacement hints shared with the whole team.

## Does it detect deprecated assets during gameplay?

Deprecation Manager includes a PIE Guard that detects deprecated assets loaded or referenced during Play In Editor.

It shows one summary notification per PIE session and logs detailed information to the Output Log.

## Does it spam one popup per asset?

No. PIE Guard summarizes deprecated asset usage into one notification per PIE session.

The detailed list is written to the Output Log.

## Does it work in packaged builds?

Deprecation Manager is an editor plugin. It is intended for editor, validation, PIE, audit, and pipeline workflows.

For build-gate workflows, use validation or commandlet-friendly audits as part of CI or release checks.

## Can it fail validation?

Yes. Validation severity can be configured as:

- Disabled.
- Warning.
- Error.

Warnings are useful while introducing the workflow. Errors are useful when your team wants deprecated asset usage to block production checks.

## Can it fail CI?

Yes. The audit commandlet can fail when deprecated assets are still referenced.

Example:

```text
UnrealEditor-Cmd.exe YourProject.uproject -run=DeprecationManagerAudit -FailOnReferencedDeprecated
```

## Does it use Unreal's native Blueprint deprecation flag?

No. Deprecation Manager does not modify Unreal's native Blueprint deprecation flag.

This avoids unwanted Blueprint recompiles or native deprecation side effects when all you need is an asset-level production marker.

## Does it support Content Browser filtering?

Where Unreal's `UserAssetTagsEditor` workflow is available, deprecated assets can be filtered through native Content Browser asset tag support.

In older UE versions without that system, deprecated assets can still be marked, displayed, audited, validated, guarded in PIE, quarantined, and reported, but native Content Browser filtering is not available.

## Why use a quarantine folder?

A quarantine folder keeps old content out of active production folders while preserving the asset for reference, debugging, or later cleanup.

The default quarantine folder is:

```text
/Game/DeprecatedAssets
```

## Does it automatically mark unused assets as deprecated?

No. The audit can identify unused candidates, but you choose what to mark as deprecated.

That keeps the workflow safe, because unused does not always mean unwanted.

## What are unused candidates?

Unused candidates are assets that appear to have no project referencers during the audit.

They should be reviewed before action, especially in projects that load assets dynamically or reference content through external data.

## Is this useful for solo developers?

Yes, but it is especially useful for teams, long productions, technical artists, tools programmers, and projects with lots of legacy content.

## Does it create reports?

Yes. Audit results can be exported as Markdown and JSON for reviews, cleanup tickets, or pipeline automation.

## Where should I start?

Start with [Quick Start](docs/QUICK_START.md), then review [Core Workflows](docs/WORKFLOWS.md) and [Settings Reference](docs/SETTINGS.md).
