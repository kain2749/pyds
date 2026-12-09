# Architecture

**Status:** proposed baseline. No components are assumed to exist yet.

## Design principles

The desktop studio helps designers manage content; the coding agent implements behavior in ordinary C/C++; the SDK builds the ROM. The game repository is the durable source of truth. No component requires an LLM at game runtime.

```mermaid
flowchart TD
    A[Design conversation] --> B[Approved game design document]
    C[Desktop studio] --> D[Source assets and manifest]
    B --> E[Game repository]
    D --> E
    E --> F[Coding agent or human developer]
    F --> G[C/C++ source and tests]
    G --> H[BlocksDS build and conversion tools]
    D --> H
    H --> I[ROM]
    I --> J[Emulator and hardware validation]
    J --> E
```

## Components

| Component | Responsibility | Exclusions |
| --- | --- | --- |
| Studio | Asset browsing, metadata, validation, previews and build launch | Game logic, mandatory runtime, AI orchestration |
| Asset pipeline | Convert source assets into documented DS formats | Editing originals, embedding unlicensed content |
| Game core | Rules, entities, progression and simulation | SDK input and drawing calls where avoidable |
| DS platform | Input, rendering, timing, audio and storage adapters | Narrative and game rules |
| SDK build | Compile, link, package and report diagnostics | Hidden GUI-only build state |
| Validation | Host tests, emulator runs and hardware reports | Inferring gameplay success from compilation |

## Suggested layout

The studio repository contains its own tooling and may hold a reference game. User games should be independently buildable projects, not dependent on the studio repository layout.

```text
pyds/
  AGENTS.md
  tools/studio/
  tools/conversion/
  tests/
  examples/reference-game/
    AGENTS.md
    GDD.md
    Makefile
    assets/
    data/
    source/
      game/
      platform/
      ui/
    tests/
```

For external projects use the reference game layout without the enclosing examples directory. Preserve SDK conventions where they differ. Do not restructure an existing game merely to conform to this example.

## Interfaces and ownership

- The game design document owns intended behavior. Design revisions are explicitly versioned.
- The manifest owns asset identifiers and metadata. Source files own actual art and audio.
- The game build owns compiler/linker flags, conversion dependencies and artifact paths.
- Studio state that affects a build belongs in version-controlled project files, not private application preferences.
- Generated files belong in a separate build directory. They must not be hand-edited.
- Simulation receives abstract input commands and emits state or events. Platform code maps libnds input to commands and renders resulting state.

## Execution model

Use the SDK's recommended initialization and frame loop. Sample input, update game state, update rendering/audio, and synchronize using documented APIs. A turn-based game can advance simulation only on accepted commands. Avoid blocking the input loop during asset I/O or AI turns.

Prefer SDK-provided ARM7 support. Custom ARM7 code requires a concrete feature and an integration test. Keep target-specific APIs out of shared game tests.

## Build and export

Select and document an exact SDK version and dependency set. Provide one reproducible command-line build for each reference game, a clean build path and actionable errors. The studio invokes that same build rather than implementing a parallel compiler driver.

Provide an optional configurable emulator command with the ROM path passed as an argument, not interpolated into a shell string. Preserve logs, exit status, target and artifact hash. Building must not automatically publish anything.

## Decisions deferred

Desktop toolkit and language, exact interchange format beyond the initial manifest, map editing library, dependency version pins and emulator choice will be decided during the first implementation milestone. Prefer existing tools and the smallest dependency set. Cross-platform exports, a generic game engine and autonomous agent APIs are outside the MVP.
