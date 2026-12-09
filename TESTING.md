# Testing and validation

**Status:** planned procedures. No test results are implied by this document.

## Evidence levels

| Level | Establishes | Does not establish |
| --- | --- | --- |
| Host unit/integration tests | Core logic and file handling | DS hardware behavior |
| SDK clean build | Compilation, linking and packaging | Boot or playability |
| Emulator boot | Initial execution in that emulator | Complete gameplay or physical compatibility |
| Emulator playthrough | Tested paths under named emulator/configuration | Universal correctness |
| Physical DS/DSi run | Tested behavior on named hardware and loader | Compatibility with every device |

Record each level separately. Use pass, fail, blocked or not run. Do not mark an unperformed check as passed.

## First reference ROM gate

Before expanding the studio, build a tiny conventional BlocksDS project with two screens and visible input diagnostics. Validate D-pad, A/B/X/Y, L/R, Start/Select and touch coordinates against the documented input APIs. Confirm press, hold, release, repeated input and menu transitions. Test boot/reset and touch calibration in a named emulator. Test on original DS and DSi when available.

Do not adopt a bare-metal workaround if this fails; isolate the SDK or platform configuration problem.

## Game test coverage

- Host tests: state transitions, bounds, invalid commands, deterministic simulation, pathfinding and combat if applicable, data parsing and save round trips.
- Build: clean checkout, pinned toolchain, asset conversion, diagnostic logs, ROM generation and hash.
- Emulator: boot, all implemented controls, both screens, menus, complete success/failure/restart paths, scene transitions and representative resource usage.
- Hardware: repeat critical paths on documented device/loader configurations; observe display, input, audio, timing and stability.

Reproduce each defect with steps, expected/actual behavior and build identity. Add a regression test at the lowest useful level without substituting it for platform testing.

## Studio test coverage

- Manifest parsing, duplicate IDs, malformed or missing files, unsupported schema versions and safe path resolution.
- Asset import, preview, validation, conversion and deterministic regeneration from identical inputs.
- Atomic saves, external edit conflicts and recovery without source asset loss.
- Build success/failure, cancellation, missing tools, paths containing spaces and emulator launch failures.
- Clean export: a game builds from its own checkout without the studio or an LLM.

## Result record

Record date, commit SHA, ROM SHA-256, SDK/dependency versions, emulator version and settings or hardware model/loader, test ID, steps, result and evidence location. For unavailable checks, record the blocker. Keep observations separate from inference.

## Release gates

A development snapshot may contain disclosed defects. A playable prototype requires a clean build and verified full emulator playthrough with working controls. Claim physical compatibility only after hardware testing. Public distribution additionally requires license/provenance review and human authorization.
