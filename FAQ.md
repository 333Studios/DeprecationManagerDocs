# Deprecation Manager FAQ

## What does Deprecation Manager do?

Deprecation Manager lets you mark Unreal Engine assets as **Deprecated** so your team knows they should no longer be used in production.

It adds visual warnings, audit tools, replacement hints, validation, PIE detection, reports, and quarantine workflows around deprecated project content.

## What asset types can be marked as deprecated?

Any Unreal asset can be marked, including Blueprints, materials, meshes, textures, animations, UI assets, data assets, and other project assets.

## Does it delete assets?

No. Marking an asset as deprecated does not delete it.

The tool is designed to make old assets visible, searchable, reportable, and safer to manage. If you want stronger separation, you can move selected assets into a quarantine folder.

## Can I set a replacement asset?

Yes. Deprecated assets can store an optional replacement asset hint.

This lets users see what they should use instead when they inspect the asset, run audits, or review reports.

## Does it detect deprecated assets during gameplay?

Deprecation Manager includes a PIE Guard that detects deprecated assets loaded or referenced during Play In Editor.

It shows one summary notification per PIE session and logs detailed information to the Output Log.

## Does it work in packaged builds?

Deprecation Manager is an editor plugin. It is intended for editor, validation, PIE, audit, and pipeline workflows.

For build-gate workflows, use validation or commandlet-friendly audits as part of your CI or release process.

## Can it fail validation?

Yes. Validation severity can be configured as Disabled, Warning, or Error.

Warnings are useful while introducing the workflow. Errors are useful when your team wants deprecated asset usage to block production checks.

## Can it fail CI?

Yes, the audit workflow is commandlet-friendly and can be used in CI to detect referenced deprecated assets.

## Does it use Unreal's native Blueprint deprecation flag?

No. Deprecation Manager does not modify Unreal's native Blueprint deprecation flag.

This avoids unwanted Blueprint recompiles or native deprecation side effects when all you need is an asset-level production marker.

## Does it support Content Browser filtering?

Where Unreal's UserAssetTagsEditor workflow is available, deprecated assets can be filtered through native Content Browser asset tag support.

In older UE versions without that system, deprecated assets can still be marked, displayed, audited, validated, guarded, quarantined, and reported, but native Content Browser filtering is not available.

## Why use a quarantine folder?

A quarantine folder keeps old content out of active production folders while still preserving the asset for reference, debugging, or later cleanup.

The default quarantine folder is `/Game/DeprecatedAssets`.

## Is this useful for solo developers?

Yes, but it is especially useful for teams, long productions, technical artists, tools programmers, and projects with lots of legacy content.

## Does it automatically mark unused assets as deprecated?

No. The audit can identify unused candidates, but you choose what to mark as deprecated.

That keeps the workflow safe, because unused does not always mean unwanted.

## Can deprecated assets be unmarked?

Yes. You can clear the deprecated marker from selected assets.

## Does it create reports?

Yes. Audit results can be exported as Markdown and JSON for reviews, cleanup tickets, or pipeline automation.

