# Quick Start

This guide walks through the fastest way to start using Deprecation Manager in an Unreal Engine project.

## 1. Install the Plugin

Install Deprecation Manager into your project plugins folder:

```text
YourProject/Plugins/DeprecationManager
```

Then open the project in Unreal Engine.

## 2. Enable the Plugin

1. Open **Edit > Plugins**.
2. Search for **Deprecation Manager**.
3. Enable the plugin.
4. Restart the editor if Unreal asks you to.

Deprecation Manager requires Unreal's **Data Validation** plugin. If it is not enabled, enable it from the Plugins window as well.

## 3. Mark an Asset as Deprecated

1. Open the Content Browser.
2. Select one or more assets.
3. Right-click the selection.
4. Choose **Deprecation Manager > Mark as Deprecated**.

The selected assets now receive a deprecated marker and a visible warning badge in the Content Browser.

## 4. Add a Replacement Asset

If the deprecated asset has a clear replacement:

1. Select the deprecated asset.
2. Open **Tools > Deprecation Manager**.
3. Select the asset row in the audit list.
4. Use the replacement action in the details panel.
5. Choose the asset users should use instead.

Replacement hints help artists, designers, and developers understand the intended migration path.

## 5. Scan the Project

Open **Tools > Deprecation Manager** and press **Scan Project**.

The scan shows:

- Deprecated assets.
- Deprecated assets that are still referenced.
- Unused candidates.
- Replacement hints.
- Referencer counts.
- Quarantine state.

## 6. Review Problems

Use the compact filters in the manager window:

- **Problems**: assets that need attention.
- **Refs**: deprecated assets still referenced.
- **Deprec.**: all deprecated assets.
- **Unused**: unused candidates.
- **All**: full audit results.

## 7. Validate or Report

You can now:

- Run Unreal Data Validation.
- Play In Editor and let PIE Guard report deprecated usage.
- Export Markdown and JSON reports.
- Move old assets into the quarantine folder.
- Run the audit commandlet in CI.

## Recommended First Setup

For a new team adopting the tool, start with:

- Validation severity: **Warning**.
- PIE Guard: **Enabled**.
- Scan loaded assets on PIE start: **Disabled** unless your project needs aggressive detection.
- Quarantine folder: `/Game/DeprecatedAssets`.
- Reports folder: `Saved/DeprecationManager`.

After the team is comfortable with the workflow, switch validation or CI audits to fail on referenced deprecated assets.
