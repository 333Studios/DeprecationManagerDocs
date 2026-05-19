# Settings Reference

Deprecation Manager settings are available in Unreal Project Settings under the plugin section.

## Content Browser

### Enable Content Browser Badge

Shows a warning badge over deprecated assets in the Content Browser.

Recommended: **Enabled**

## Validation

### Enable Deprecated Asset Validator

Registers the Data Validation rule for assets marked as deprecated.

Recommended: **Enabled**

### Validation Severity

Controls how deprecated assets are reported during validation.

Options:

- **Disabled**: skip validation.
- **Warning**: report deprecated assets without blocking workflows.
- **Error**: fail validation when deprecated assets are detected.

Recommended rollout:

1. Start with **Warning** while the team adopts the workflow.
2. Move to **Error** when deprecated asset usage should block content checks.

## Runtime Guard

### Enable PIE Deprecated Asset Guard

Watches Play In Editor asset usage and reports deprecated assets when they are loaded or referenced.

Recommended: **Enabled**

### Scan Loaded Assets on PIE Start

Scans assets already loaded when PIE starts.

Recommended: **Disabled** by default.

Enable this only if your project needs more aggressive detection. Some editor workflows naturally load assets that are not actually part of the played level.

### PIE Deprecated Asset Response

Controls how PIE Guard reports deprecated assets.

Options:

- **Log Warning**
- **Log Error**
- **Modal Error**

Recommended: **Log Error** for teams that want strong visibility without interrupting every PIE session.

## Commandlet

### Commandlet Fails on Referenced Deprecated

When enabled, commandlet audits fail if deprecated assets are still referenced.

Recommended:

- **Disabled** during initial adoption.
- **Enabled** for CI or release validation once the project is clean.

## Scanning

### Scan Game Content

Includes `/Game` content during whole-project scans.

Recommended: **Enabled**

### Scan Plugin Content

Includes plugin content roots during whole-project scans.

Recommended: depends on project policy.

Enable this if your production content lives inside project plugins.

### Include Soft References

Counts soft references when checking whether an asset is still used.

Recommended: **Enabled**

### Ignore Engine and Script Referencers

Hides `/Engine` and `/Script` packages from referencer counts.

Recommended: **Enabled**

### Ignored Path Prefixes

Package path prefixes skipped by scans and validation reports.

Default ignored paths include:

```text
/Game/Developers
/Game/Collections
/Game/__ExternalActors__
/Game/__ExternalObjects__
```

Add project-specific temporary, generated, or developer-only folders here if they create noise in audits.

## Quarantine

### Quarantine Folder

Package path where selected deprecated assets can be moved.

Default:

```text
/Game/DeprecatedAssets
```

## Replacement

### Metadata File Path

Project-relative JSON file used to store replacement asset hints.

Default:

```text
Config/DeprecationManagerMetadata.json
```

Commit this file to source control if you want replacement hints shared across the team.

## Reports

### Report Folder

Project-relative folder used for Markdown and JSON audit reports.

Default:

```text
Saved/DeprecationManager
```

Reports are usually generated artifacts and do not need to be committed unless your team wants to archive audits.
