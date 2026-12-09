# AGENTS.md

## Purpose

Build a maintainable, asset-centric desktop studio for AI-assisted Nintendo DS homebrew development. Games use ordinary C/C++ and the established BlocksDS SDK. The studio is optional tooling, not a required runtime or a new language.

## Read before changing code

- ARCHITECTURE.md: component boundaries and technical decisions.
- STUDIO.md: desktop studio behavior.
- ASSETS.md: asset formats, provenance and conversion rules.
- TESTING.md: acceptance gates and evidence.
- ROADMAP.md: current milestone and deferred work.
- GDD.md: template; an individual game's approved specification governs gameplay.

Check scoped AGENTS.md files before working in their directories. Treat proposed designs as proposals, not claims of existing functionality. When instructions conflict with observed implementation, report the discrepancy.

## Toolchain and target

- Target original Nintendo DS (4 MiB main RAM, two 256×192 screens); DSi in DS mode unless explicitly requested otherwise.
- Use BlocksDS, libnds, and the standard SDK build infrastructure. Prefer NightFox's Lib for suitable 2D features and Maxmod for audio where justified.
- Use idiomatic C or C++ for console code. Desktop tooling is not restricted to the console language.
- Consult installed headers, working SDK examples and official documentation before using unfamiliar APIs: https://blocksds.skylyrac.net/docs/ and https://github.com/blocksds/sdk.
- NightFox's Lib reference: https://github.com/knightfox75/nds_nflib.
- Pin compatible toolchain and dependency versions once selected. Do not invent APIs or silently substitute bare-metal implementations when a dependency is unavailable.
- Do not bypass SDK abstractions or implement existing library features without a documented technical justification.

## Engineering standards

- Prefer clear identifiers, small cohesive functions, explicit ownership and simple interfaces.
- Avoid obfuscated expressions, unnecessary macros, premature optimization and speculative framework code.
- Separate game rules and simulation from rendering, input, audio, asset loading and platform code.
- Keep game logic host-testable where practical. Keep platform-specific code behind narrow, documented boundaries.
- Use data-driven content when it makes iteration easier; do not create a general-purpose engine without a requirement.
- Account for main RAM and VRAM separately. Respect sprite, tile, palette, background and audio constraints. Avoid unbounded allocation in gameplay loops.
- Preserve existing behavior unless a requirement explicitly changes it.
- Prefer ordinary editable files and established formats over proprietary project formats.
- Keep the game build independent of the desktop GUI and AI services.

## Assets and licensing

Preserve original assets, record their origin and license, and generate DS-ready outputs reproducibly. Validate dimensions, palette and target format before conversion. Do not import material with unclear redistribution rights into a public repository or distributable ROM. Follow ASSETS.md. Do not silently overwrite source art or user edits.

## Working with requirements

The approved game specification defines intended behavior; source and tests establish current behavior. Chat transcripts are not authoritative unless their decisions have been incorporated into the repository.

For each task:
1. Inspect existing code, relevant requirements and constraints.
2. Identify the smallest useful change and its acceptance criteria.
3. Implement and validate incrementally.
4. Update affected documentation and tests.
5. Report actual results, assumptions, defects and untested behavior.

Make reversible assumptions for minor ambiguities and document them. Escalate decisions that change product scope, public interfaces, data formats, licensing or hardware targets. Do not rewrite requirements to make a failing implementation appear correct.

## Validation

Host tests, cross-compilation, emulator execution and physical hardware execution are distinct evidence levels. A successful build or boot is not proof that gameplay works. Exercise actual physical-button and touchscreen paths in emulation where applicable. Never claim a test passed unless performed; report unavailable tools as blocked or not run.

## Git and completion

Keep changes scoped and reviewable. Do not commit credentials, transient artifacts or generated binaries by default. Do not rewrite history, publish releases or push without authorization. Preserve existing historical files unless removal is explicitly requested.

A task is complete when its acceptance criteria are met, relevant tests actually run are reported, documentation is accurate, and remaining limitations are disclosed. A blocked implementation is not a completed feature.
