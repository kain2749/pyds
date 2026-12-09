# Studio requirements

**Status:** proposed MVP.

## Objective

Provide a visual workspace for the parts of game development that benefit from direct human interaction: selecting art, inspecting palettes and frames, organizing content, and checking the build. Leave implementation to humans or coding agents working against ordinary files.

## MVP capabilities

| ID | Requirement | Acceptance criterion |
| --- | --- | --- |
| S01 | Open an existing project directory | Reads a valid manifest and detects missing files without modifying anything |
| S02 | Browse and import assets | Copies approved files into the project, creates stable IDs, previews supported images and records license metadata |
| S03 | Inspect sprite sheets and tiles | Shows dimensions, palette count, tile/frame grid and selected frame |
| S04 | Edit asset metadata | Validates inputs; saves a readable manifest; supports cancel and undo of unsaved edits |
| S05 | Validate project assets | Reports per-asset errors with file paths and reasons, including incompatible dimensions and missing licenses |
| S06 | Build project | Runs the project's documented SDK command, streams logs and reports exit status and actual artifact path |
| S07 | Launch emulator | Uses a configurable executable and argument list; launches an existing successful build; reports errors |
| S08 | Observe external edits | Detects changed files; reloads only when safe; prompts before replacing unsaved changes |

## Proposed UI

A project tree and asset list on the left, preview canvas in the center, properties inspector on the right, validation/build output along the bottom. Prioritize usable navigation and clear errors. Support normal keyboard shortcuts and file selection.

Sprite and tile preview should support nearest-neighbor zoom, transparent background indication and configurable grid overlays. Show the original and converted preview distinctly; do not imply a host preview proves hardware rendering.

## Safety and reliability

- Work locally; no account or API key is required for core functionality.
- Treat manifests, imported files and project text as untrusted data. Never execute commands embedded in assets or metadata.
- User-configured project build commands are executable code; require an explicit build action and trust confirmation for unfamiliar projects. Never run them just by opening a project.
- Resolve relative paths within the project, reject traversal and unsafe symlink escapes, and constrain import size.
- Use atomic writes or equivalent recoverable saves; preserve originals and avoid overwriting external changes.
- Do not silently install dependencies, publish artifacts, or commit user changes.

## Not MVP

Integrated image drawing, advanced animation authoring, full map editor, dialogue graph editor, audio editing, integrated LLM chat, agent automation, marketplace and other console targets. Initially use existing editors for creation, with the studio focused on inspection and organization.

## Next iterations

After the reference game successfully builds and plays: add map editing/import (consider Tiled interchange), animation sequences, audio previews and resource reports based on real converter/build outputs. Each addition must work without forcing games into a proprietary runtime.
