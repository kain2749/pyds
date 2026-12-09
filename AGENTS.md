# AGENTS.md

## Project Philosophy

This project uses AI-assisted development to translate human-authored game design specifications into maintainable Nintendo DS homebrew applications.

Prioritize correctness, readability, maintainability, and reproducibility over implementation speed.

The resulting source code must be understandable and maintainable by human developers.

## Target Platform

- Nintendo DS and Nintendo DSi.
- Target original Nintendo DS hardware unless otherwise specified.
- 4 MiB main RAM budget.
- Dual 256×192 displays.
- Support physical controls and touchscreen input where appropriate.
- Emulator compatibility does not establish physical hardware compatibility.

## Toolchain

- BlocksDS.
- libnds.
- NightFox's Lib for 2D graphics where appropriate.
- Maxmod for audio where appropriate.
- Standard C or C++.
- Use the official SDK build infrastructure.

Do not implement functionality already provided by established libraries without a documented technical justification.

Do not replace the SDK with bare-metal implementations to work around missing dependencies.

## Documentation

Consult the following authoritative references:

- https://blocksds.skylyrac.net/docs/
- https://github.com/blocksds/sdk
- https://github.com/knightfox75/nds_nflib

Consult documentation, installed headers, and working examples before using unfamiliar APIs.

Never invent library functions, hardware capabilities, or API behavior.

## Source of Truth

- `GDD.md` — Game design and functional requirements.
- `ARCHITECTURE.md` — Technical architecture and subsystem boundaries.
- `assets/manifest.json` — Asset definitions and metadata.
- `TESTING.md` — Acceptance criteria and validation procedures.
- Source code — Current implementation.

If the implementation conflicts with the design document, identify the discrepancy rather than silently changing the requirements.

## Coding Standards

- Write readable, idiomatic C or C++.
- Use descriptive identifiers.
- Prefer small, cohesive functions.
- Organize source files by responsibility.
- Avoid unnecessary macros, metaprogramming, and clever abstractions.
- Document non-obvious behavior and hardware limitations.
- Avoid magic numbers.
- Follow the established formatting conventions.
- Do not optimize prematurely.
- Do not introduce direct hardware register access when a suitable library API exists.

## Architecture

Separate the following responsibilities:

- Game state and simulation.
- Rendering.
- Input.
- Audio.
- Asset management.
- User interface.
- Platform-specific functionality.

Keep core gameplay logic independent of Nintendo DS hardware where practical, allowing native host-side testing.

Prefer data-driven definitions for maps, characters, dialogue, abilities, and other game content.

Avoid creating a general-purpose game engine unless explicitly requested.

## Assets

- Use documented, machine-readable asset formats.
- Preserve original source assets.
- Generate platform-specific assets through reproducible conversion procedures.
- Maintain attribution and license information.
- Do not introduce assets with unknown redistribution rights.
- Validate dimensions, palettes, formats, and memory requirements.
- Maintain compatibility with external asset editing tools.

Generated assets must be reproducible from their source files.

## Hardware Constraints

- Account for RAM and VRAM usage separately.
- Respect sprite, palette, background, and audio hardware limitations.
- Avoid unnecessary dynamic allocation during gameplay.
- Use hardware-accelerated graphics where practical.
- Keep frame timing and input processing consistent.
- Document significant resource consumption.

Do not assume desktop execution characteristics apply to Nintendo DS hardware.

## Testing

Test changes at the following levels where applicable:

1. Native host-side game logic.
2. Cross-compilation using BlocksDS.
3. Emulator execution.
4. Physical hardware execution.

A successful build does not establish functional correctness.

A successful boot does not establish gameplay correctness.

Host-side tests do not establish correct hardware integration.

Never claim a test passed unless it was actually performed.

## Development Workflow

- Inspect relevant existing code and documentation before implementation.
- Implement changes in small, coherent increments.
- Preserve existing functionality unless explicitly instructed otherwise.
- Avoid unrelated refactoring.
- Update relevant documentation when behavior changes.
- Run available build and regression tests after modifications.
- Identify unresolved defects and unverified behavior.

When requirements are ambiguous, prefer reversible implementation decisions and document material assumptions.

## Version Control

- Keep changes narrowly scoped.
- Use descriptive commit messages.
- Do not commit temporary files, credentials, or unnecessary build artifacts.
- Do not rewrite repository history without explicit authorization.
- Do not publish releases or push changes without authorization.

## Definition of Done

A task is complete when:

- The implementation satisfies the specified requirements.
- The source code is readable and maintainable.
- The project builds using the documented toolchain.
- Available relevant tests pass.
- Documentation reflects the implementation.
- Untested behavior and known limitations are explicitly identified.

Do not conceal failures or substitute a successful compilation for functional validation.
