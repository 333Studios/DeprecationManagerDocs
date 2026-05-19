# Fab Listing Copy

## Short Description

Stop old assets from sneaking back into production with a real deprecated asset workflow for Unreal Engine projects.

## Full Description

You replace a Blueprint, material, mesh, texture, animation, or UI asset...

but the old one still sits somewhere in the project forever.

And eventually, someone drags it back into production by mistake.

**Deprecation Manager** gives Unreal Engine teams a real **do not use this anymore** workflow for project assets.

Mark outdated content as **Deprecated**, make it visually obvious in the Content Browser, point users to the correct replacement, detect deprecated usage during Play In Editor, and audit your project before legacy content slips back into production.

It is built for large teams, long productions, technical artists, tools programmers, and any UE5 project with replaced, outdated, or legacy assets.

## Feature Highlights

- Mark assets as **Deprecated** from the Content Browser or manager window.
- Show large warning badges directly on deprecated assets.
- Add replacement asset hints so users know what to use instead.
- Scan the project for deprecated assets and unused candidates.
- Identify deprecated assets that are still referenced.
- Detect deprecated assets during Play In Editor with PIE Guard.
- Show one clean PIE summary notification instead of notification spam.
- Log detailed deprecated usage for debugging and cleanup.
- Report deprecated assets through Unreal Data Validation as warnings or errors.
- Move old content into a configurable quarantine folder.
- Export Markdown and JSON audit reports.
- Use commandlet-friendly audits for CI and build-gate workflows.

## Technical Information

- Plugin type: Editor plugin.
- Code module: `DeprecationManager` - Editor.
- Blueprints: 0.
- Network replicated: No.
- Requires Unreal's Data Validation plugin.
- Replacement hints are stored in a configurable project metadata JSON file.
- The plugin does not modify Unreal's native Blueprint deprecation flag.

## Documentation

- [Quick Start](docs/QUICK_START.md)
- [Core Workflows](docs/WORKFLOWS.md)
- [Settings Reference](docs/SETTINGS.md)
- [Reports and CI](docs/REPORTS_AND_CI.md)
- [Engine Version Notes](docs/ENGINE_VERSION_NOTES.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [FAQ](FAQ.md)

## Ideal For

- Large Unreal Engine projects.
- Long-running productions.
- Teams replacing assets over time.
- Technical artists and tools programmers.
- Studios that need clearer content ownership and cleanup workflows.
- Projects full of legacy Blueprints, materials, meshes, textures, animations, or UI assets.

## Closing Pitch

Keep your project clean.

Protect your pipeline.

Stop deprecated assets from coming back.
