# Reports and CI

Deprecation Manager can export audit reports and run commandlet-friendly checks for automated workflows.

## Report Types

The audit can generate:

- **Markdown reports** for humans.
- **JSON reports** for automation.

Reports are written to the configured report folder.

Default:

```text
Saved/DeprecationManager
```

## What Reports Include

Reports are intended to summarize:

- Deprecated assets.
- Deprecated assets still referenced.
- Unused candidates.
- Replacement asset hints.
- Referencer counts.
- Asset paths.
- Audit summary counts.

## Commandlet

Use the audit commandlet from Unreal's command line editor executable.

Example:

```text
UnrealEditor-Cmd.exe YourProject.uproject -run=DeprecationManagerAudit -FailOnReferencedDeprecated
```

For UE installations where the executable name differs, use the equivalent command line editor executable for that engine version.

## Parameters

### `-FailOnReferencedDeprecated`

Fails the commandlet if deprecated assets are still referenced.

Use this for CI or release validation when referenced deprecated assets should block the build.

### `-NoFailOnReferencedDeprecated`

Forces the commandlet to complete successfully even when referenced deprecated assets are found.

Use this when generating reports without blocking a pipeline.

### `-ReportAll`

Includes the full audit set instead of focusing only on problem rows.

Use this when you want a complete project snapshot.

## Suggested CI Flow

1. Install the plugin in the project.
2. Enable the plugin and the Data Validation plugin.
3. Run the audit commandlet.
4. Upload Markdown and JSON reports as CI artifacts.
5. Fail the pipeline when referenced deprecated assets should block shipping.

Example:

```text
UnrealEditor-Cmd.exe YourProject.uproject -run=DeprecationManagerAudit -FailOnReferencedDeprecated
```

## Suggested Rollout

Start soft:

```text
UnrealEditor-Cmd.exe YourProject.uproject -run=DeprecationManagerAudit -NoFailOnReferencedDeprecated
```

Then move to strict:

```text
UnrealEditor-Cmd.exe YourProject.uproject -run=DeprecationManagerAudit -FailOnReferencedDeprecated
```

This lets the team adopt the workflow without breaking production on day one.

## Source Control Notes

Consider committing:

- `Config/DeprecationManagerMetadata.json` if replacement hints should be shared.
- Project settings changes that define validation, scanning, quarantine, and report behavior.

Usually do not commit:

- Generated report files from `Saved/DeprecationManager`, unless your team intentionally archives reports.
