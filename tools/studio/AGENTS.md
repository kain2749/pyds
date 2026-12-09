# Desktop studio agent instructions

Read the root AGENTS.md, STUDIO.md, ASSETS.md and ARCHITECTURE.md first. This directory is for desktop tooling, not Nintendo DS runtime code.

- Do not impose the console language, memory limits or frame loop on the desktop application.
- Select a toolkit only after documenting its dependencies, licensing, portability and testing approach. Prefer established image/GUI libraries.
- Keep UI, project model, validation, conversion and process launching separate. Test non-UI behavior without opening a GUI.
- Use the documented manifest contract; do not introduce private build-critical state. Keep exported games usable with ordinary tools.
- Preserve source assets and external edits. Write project metadata atomically; validate paths and schema versions.
- Treat asset files and project metadata as untrusted. Do not run commands when opening projects. Build only on explicit request; use argument arrays for process launches and surface errors, cancellation and logs.
- Keep AI integration optional. Do not require a cloud account, model API or proprietary service to open, edit, validate or build a project.
- Implement one milestone at a time. Do not build an image editor, game engine or custom compiler unless requested.
- Record actual GUI and integration tests; report unsupported host platforms and unavailable tools explicitly.
