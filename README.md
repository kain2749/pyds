# PyDS Studio — Open-Source Python-Style Nintendo DS Game Development

**Status:** Project concept / discussion draft  
**Working names:** PyDS (language/compiler), PyDS Studio (editor); names not checked  
**Initial target:** Nintendo DS-compatible ROMs, ARM9 game logic, conventional 2D games  
**Long-term target:** Integrated Windows/Linux development environment, emulator and physical DS/DSi validation  
**Distribution goal:** Free and open source; no paid feature tiers  
**Proposed backend:** BlocksDS, libnds, and NightFox's Lib

## 1. Concept

The long-term product is **PyDS Studio**, a free, open-source game-making environment for the Nintendo DS and DSi. A developer who knows Python should be able to create a project, write game logic using familiar syntax, import assets, build a native ROM, and test it in an emulator without first learning C or configuring an embedded toolchain manually.

The compiler, **PyDS**, is a standalone component and the first deliverable. The studio is a graphical frontend that uses the same compiler, asset pipeline, and project format as the command-line tools. The frontend is optional: developers can use their own editor, automate builds, or export a conventional C project and leave PyDS entirely.

The product's central promise is accessibility without an interpreter on the console or lock-in to the editor. Generated C should be readable and available for inspection, modification, and independent compilation.


Build a compiler that accepts a deliberately restricted, Python-like language and produces native Nintendo DS homebrew ROMs (`.nds`). The developer writes game logic in familiar Python syntax, with a development experience closer to GDScript than traditional embedded C. The compiler translates that source into C, generates the necessary build and asset configuration, and delegates native compilation and ROM packaging to BlocksDS.

The Nintendo DS does not run a Python interpreter. There is no CPython runtime, garbage collector, or dynamic Python object model on the console. The generated game consists of native ARM/Thumb code and the C libraries it needs.

The idea is to make ordinary 2D DS homebrew accessible through a small, expressive language without giving up the predictable memory usage and performance of native code. The project itself also provides an opportunity to explore compiler construction, embedded systems, and game-development tooling.

## 2. Why this is interesting

Existing DS homebrew libraries already solve many recurring hardware-specific problems: sprite and palette management, tilemaps, background rendering, graphics transfers, and asset loading. NightFox's Lib (NFlib) exposes much of this functionality through a procedural C API layered on top of libnds.

Rather than reimplementing those systems, PyDS would provide a language and compiler above them. The interesting engineering work shifts toward:

- Designing a restricted language with predictable execution and storage semantics.
- Translating Python AST nodes into valid, efficient C.
- Mapping high-level game objects onto bounded hardware resources.
- Detecting resource conflicts and unsupported language constructs at compile time.
- Integrating asset processing and the cross-compilation toolchain.
- Making the resulting API pleasant enough that somebody would actually want to write a game with it.

This is not intended to replace C for advanced DS development. It is intended to make common cases simpler while preserving the option to expose lower-level functionality later.

## 3. Architecture

```mermaid
flowchart TD
    S[Optional PyDS Studio GUI] --> A[Python-style game source]
    S --> G[Game assets]
    A --> B[Python ast parser]
    B --> C[Language validation and type checking]
    C --> D[Typed intermediate representation]
    D --> E[Resource planning]
    E --> F[C code generation]
    G[Game assets] --> H[Asset conversion and packaging]
    F --> X[Exportable C project]
    F --> I[BlocksDS build]
    H --> I
    J[NFlib and libnds] --> I
    I --> K[Native Nintendo DS ROM]
    K --> L[Emulator]
    K --> M[Physical DS and DSi]
```

The Python interpreter runs on the development computer only, where it is used to implement the compiler. The Python `ast` module can handle parsing, avoiding the need to write a custom lexer and parser for the initial version.

The compiler validates the supported subset, resolves types and resources, then lowers source constructs to C. The BlocksDS toolchain compiles and links the resulting C with the target libraries and packages the ROM. It is not necessary to generate ARM assembly directly; that is the responsibility of the native compiler.

A small target-side support layer may still be useful for game-loop integration, resource handles, and API adapters. This is distinct from shipping a Python runtime.

## 4. Proposed developer experience

The following is an illustrative API, not an existing or finalized implementation:

```python
from pyds import Sprite, Input, Game

player = Sprite("assets/player.png", width=32, height=32)
player.x = 112
player.y = 80

SPEED: int = 2

@Game.update
def update() -> None:
    if Input.held("LEFT"):
        player.x -= SPEED
    if Input.held("RIGHT"):
        player.x += SPEED
    if Input.held("UP"):
        player.y -= SPEED
    if Input.held("DOWN"):
        player.y += SPEED

    player.x = max(0, min(224, player.x))
    player.y = max(0, min(160, player.y))

Game.run()
```

An intended build workflow might look like:

```sh
pyds build examples/movement/game.py -o build/movement.nds
```

The compiler would recognize `Sprite`, `Input`, and `Game` as compiler intrinsics or target API symbols rather than import arbitrary Python modules. `@Game.update` would register the game-loop function at compile time, not execute an ordinary Python decorator at runtime.

The generated C would initialize the filesystem, video mode, and relevant sprite resources, then poll input, update game state, and synchronize graphics with VBlank. The exact initialization and update sequence would follow the chosen NFlib/libnds versions and their examples.

The generated C should remain readable and optionally be retained for inspection or debugging. A developer should be able to see what the compiler actually produces rather than treat it as a black box.

## 5. Language design

### Initial supported subset

| Construct | Proposed behavior |
|---|---|
| `int`, `bool` | Fixed-width native values; define integer width and overflow semantics explicitly. |
| `None` | Supported for functions returning no value. |
| Functions | Statically resolved calls, explicit or inferred argument and return types. |
| Control flow | `if`, `elif`, `else`, `while`, and a restricted `for ... in range(...)`. |
| Operators | Arithmetic, comparisons, Boolean and bitwise operations with defined target semantics. |
| Variables | Static globals and local variables; no dynamic reassignment to unrelated types. |
| Collections | Fixed-size, homogeneous arrays; no general-purpose dynamic Python containers. |
| Game objects | Typed handles backed by static or bounded resource pools. |
| Strings | Initially compile-time literals for asset paths and simple text. |
| Imports and decorators | Only explicitly supported compiler/API constructs. |

### Deliberately excluded from the MVP

- Arbitrary Python packages or interoperability with CPython.
- Dynamic typing, reflection, `eval`, and runtime imports.
- General Python classes, inheritance, closures, and metaprogramming.
- Exceptions, generators, async execution, and arbitrary dynamic containers.
- Unbounded runtime allocation, implicit reference counting, or garbage collection.
- Full Python numerical semantics, including arbitrary-precision integers and native Python floating-point behavior.

The syntax resembles Python; the semantics are intentionally restricted. Unsupported constructs must produce useful source-level errors rather than silently compiling to something with different behavior.

Integer overflow, division, shift behavior, negative values, and evaluation order need particular attention: Python and C do not agree on all of these. The compiler must define its own rules and lower operations without accidentally introducing C undefined behavior. Fixed-point arithmetic can be added as an explicit type when useful, rather than implicitly substituting it for Python floats.

## 6. Backend and hardware resource planning

NFlib is a proposed first backend because it already provides useful abstractions for conventional 2D games. Its API still exposes resource IDs, screen selection, graphics/palette residency and resource lifetimes. Those are suitable targets for compiler-managed handles.

For the original Nintendo DS, the nominal 4 MiB of main RAM and 656 KiB of total VRAM make resource planning worthwhile. Total VRAM is not a single interchangeable pool: bank mapping, graphics mode, and screen/engine configuration determine what can actually be used for a particular purpose.

Potential compiler features:

- Assign sprite graphics, palette, and object IDs automatically.
- Deduplicate compatible assets when possible.
- Validate supported sprite dimensions and graphics formats.
- Estimate statically declared asset and state memory consumption.
- Track VRAM allocation by bank, engine, and configured mode where feasible.
- Reject provable resource-pool exhaustion or conflicting static assignments.
- Emit a build-time resource report with estimates and assumptions.
- Warn about resource demands that cannot be determined statically.

Example diagnostic (illustrative, not a real compiler output):

```text
game.py:18: error: sprite allocation exceeds configured object pool
  asteroid = Sprite("assets/asteroid.png", count=160)
  requested: 160 objects on one graphics engine
  configured capacity: 128 objects
```

The first version need not replace NFlib's allocator. Start with deterministic resource IDs and basic validation, then improve the analysis as the API stabilizes. A static estimate cannot guarantee that an arbitrary game will never run out of memory, particularly where library allocations, stacks, dynamic asset loading, or fragmentation are involved. Runtime checks and real-hardware testing remain necessary.

A later backend could use libnds directly for cases where NFlib's abstractions are too restrictive. An explicit low-level escape hatch could be useful, but is not necessary for the first playable release.

## 7. Minimum viable product

The MVP should prove the complete source-to-ROM pipeline with one small game. A star-catching game is a convenient example: move a player around a screen, collect stars, and optionally avoid asteroids. It is small enough to isolate compiler problems without requiring a large art or design effort.

Required features:

1. Accept one Python-style source file and a small set of assets.
2. Parse and validate the supported language constructs.
3. Generate readable, compilable C.
4. Convert and package sprite assets, using the existing toolchain where possible.
5. Initialize one screen and render a player and collectible sprites.
6. Handle directional input, movement, basic bounding-box collision, score, and respawn.
7. Build a `.nds` ROM through BlocksDS.
8. Run the ROM in a DS emulator; subsequently verify on physical hardware where available.
9. Include tests for compiler semantics and unsupported constructs.

Stretch features after the first ROM works: background tilemaps, animations, text, sound, touchscreen input, second-screen support, multiple scenes, and more comprehensive resource analysis.

The first milestone is not a complete engine or language implementation. It is a reproducible, playable ROM whose game logic was written in the supported Python subset and compiled into native code.

## 8. Implementation and repository structure

```text
pyds/
├── pyproject.toml
├── README.md
├── AGENTS.md
├── src/pyds/
│   ├── cli.py
│   ├── compiler/
│   │   ├── parser.py
│   │   ├── validator.py
│   │   ├── types.py
│   │   ├── ir.py
│   │   ├── resources.py
│   │   └── codegen.py
│   ├── backend/
│   │   ├── nflib.py
│   │   ├── assets.py
│   │   └── build.py
│   └── target_api/
│       └── stubs.py
├── runtime/
│   ├── pyds_runtime.c
│   └── pyds_runtime.h
├── examples/
│   └── star_catcher/
│       ├── game.py
│       └── assets/
├── tests/
├── docs/
└── .github/workflows/
```

This layout is provisional. A very small initial implementation could merge several of these modules until the compiler grows enough to justify separating them.

### Development milestones

| Milestone | Deliverable |
|---|---|
| 0 — Toolchain | Pin BlocksDS/NFlib versions. Build and run a known-good C example. Confirm asset and ROM tooling. |
| 1 — Compiler core | Parse, validate, and emit C for a small typed language. Test generated native-independent logic on the host where practical. |
| 2 — Target integration | Generate a minimal DS program, initialize graphics, render a sprite, and compile a ROM. |
| 3 — Playable example | Implement input, movement, collision, scoring, and asset packaging for the star-catching demo. |
| 4 — Diagnostics | Add resource checks, source locations, useful error messages, and resource reports. |
| 5 — Developer usability | Document supported syntax and API, provide examples, establish reproducible CI builds, and verify emulator/hardware behavior. |

Codex or other coding agents could assist with implementation and testing using a GitHub repository, an `AGENTS.md` specification, and a configured cross-compilation environment. Human review should focus particularly on compiler semantics, C undefined behavior, resource lifetime, and verifying that generated code actually works on the target. Automated builds prove compilation, not graphics correctness or real-hardware timing.

## 9. Potential collaboration

There are two natural, overlapping areas of contribution:

**Compiler and systems engineering**

- Language design, AST lowering, type checking, and C generation.
- Memory/resource analysis and native toolchain integration.
- Compiler tests, debugging, and optimization.

**Homebrew and game development**

- API design from the perspective of an actual DS game developer.
- Example games that exercise the compiler and reveal usability problems.
- Asset workflows, emulator testing, hardware testing, and documentation.
- Game features that guide what language constructs and backend APIs should be supported next.

These are not fixed roles or prerequisites. Contributors could work across either area, depending on what interests them. A useful collaboration would be for someone to attempt to build a game with the language while someone else works on the compiler; the game then becomes a practical specification and integration test for the tooling.

An open-source compiler with a working ROM, readable generated C, tests, documentation, and substantive individual contributions would also make a distinctive portfolio project. That is a potential secondary benefit, not the reason the project needs to exist.

No participation or use of anyone else's code or assets is assumed. Existing examples can serve as inspiration; use original or appropriately licensed code and assets, and credit actual contributions.

## 10. Open design questions

- How closely should the language follow Python syntax versus deliberately adopting a more domain-specific syntax?
- Should annotations be mandatory initially, or should the compiler infer simple types?
- Should integer arithmetic be checked, wrapping, or use different explicit integer types?
- How much resource management should be automatic versus exposed to the developer?
- Is NFlib the best first backend, or would a thinner libnds layer offer a better API for the MVP?
- Should asset conversion use an existing build system such as ArchitectDS, or a minimal custom build generator?
- Which emulator should be used for repeatable testing, and what parts can actually be automated?
- Should the project target original DS limitations exclusively before considering DSi enhancements?
- What would make this preferable to writing the same game directly in C, rather than merely changing syntax?

## 11. PyDS Studio: the long-term product

### Intended user workflow

1. Install the tools on Windows or Linux and create a game from a template.
2. Import sprites, backgrounds, tiles, fonts, and sound; edit or convert them through the asset pipeline.
3. Write game logic using the documented Python-like language and game API.
4. Press Run to validate, generate C, cross-compile, package a `.nds` file, and launch the emulator.
5. Inspect build diagnostics and resource consumption; iterate on code and assets.
6. Export the ROM for compatible physical DS/DSi homebrew environments, or export the complete C source project for conventional development.

### Component boundaries

| Component | Responsibility |
|---|---|
| PyDS language/compiler | Parse, validate, type-check, analyze resources, and emit readable C. |
| Target support and backend | Map game primitives onto NFlib/libnds, with a minimal native support layer where needed. |
| Project/build tooling | Resolve assets, generate build configuration, invoke BlocksDS, and package ROMs. |
| Studio frontend | Code editor, project tree, asset management, build output, emulator controls, and later visual editors. |
| Emulator adapter | Launch and reload ROMs in an independently installed emulator; expose debugging where supported. |
| C export | Produce a standalone source tree, assets, dependencies/build instructions, and a versioned manifest. |

The editor should call the same CLI or documented compiler API used in headless builds. A project format (e.g., TOML manifest, source files, assets) should remain ordinary text and files suitable for version control. No proprietary project database or editor dependency should be required to build a game.

### Studio features by priority

- **Initial:** project templates, source editing, asset import, Build/Run, compiler diagnostics, output ROM location, and external emulator launching.
- **Next:** resource report, code completion/type stubs, sprite and tilemap tools, dual-screen preview, and audio import.
- **Later:** integrated emulator view, breakpoints and source-level debugging, visual scene editing, additional game genres and hardware features. A graphical editor is not required for the compiler MVP.

An emulator can initially be launched as a subprocess (e.g., melonDS). Rebuild-and-relaunch is sufficient for rapid iteration; hot reload, embedded display, and integrated debugging are separate problems. Debug mapping from PyDS source to generated C and ARM instructions is a useful later feature. Explore C `#line` directives and debug information before designing a custom debugger.

### C export and escape hatches

Readable C is a product feature, not merely an intermediate artifact. Emit deterministic, formatted source with useful generated names and source-location comments where practical. Export should include the necessary build configuration, assets, native support source, and exact dependency requirements.

There are two distinct workflows:

- **Managed PyDS project:** generated C is disposable and may be regenerated; developers add hand-written C through separate native extension files and explicit bindings once supported.
- **Exported C project:** a one-way snapshot that can be edited and built independently using conventional DS tooling. PyDS does not promise to reverse-transpile arbitrary C changes back into Python-like source.

This avoids silently overwriting user modifications or attempting an unreliable round-trip conversion. C interoperability should be explicit about argument types, ownership, and ABI behavior.

### Compatibility and distribution

Target the original DS resource profile first. Treat DSi-enhanced modes and extra hardware capabilities as later target profiles, not assumptions available to every game. A `.nds` ROM that runs on an emulator is not proof that it works on either physical device; verify with appropriate homebrew launch environments on original DS and DSi hardware where available.

The host compiler should be written in portable Python, with OS-specific integration isolated around external tools and packaging. Validate Windows and Linux builds through CI and real developer environments. Determine whether native tools, a supported container, or another documented setup is the least-friction way to install BlocksDS on each platform before promising a one-click installation.

The proposed public distribution is free and open source. Review dependency licenses before selecting the project license or bundling tools and libraries. Launching a separate emulator process is a simpler initial integration than embedding its code. Do not assume every component or asset is redistributable; document upstream dependencies and their obligations.

## 12. Delivery roadmap and community governance

The milestones in Section 8 remain the compiler MVP. Do not make a full GUI, emulator embedding, or a large language feature set a prerequisite for proving native ROM generation.

| Release phase | Exit criterion |
|---|---|
| Compiler proof of concept | A small Python-like game builds into a playable native DS ROM. |
| Developer preview | Documented syntax/API, reproducible builds, C export, basic asset pipeline, emulator launch and diagnostics. |
| Studio alpha | A newcomer can create, edit, build and run a simple game through a graphical frontend on supported hosts. |
| Community beta | Outside users can submit games, report friction and propose features; target compatibility and installation are documented. |
| Ongoing releases | Community-prioritized features, regression tests, maintained documentation, and explicit compatibility policy. |

### Community-driven development

Once the MVP exists, invite feedback from homebrew developers and newcomers. Use GitHub Discussions for proposals and voting, Issues for implementation, and a public roadmap for accepted work. A lightweight process is sufficient:

1. A user proposes a feature with a concrete use case.
2. Maintainers clarify scope, dependencies, compatibility impact, and approximate effort.
3. The community votes on a shortlist of viable features for upcoming releases.
4. Maintainers publish the resulting priorities and explain any departures from the vote.
5. Contributors implement and test accepted work through reviewed pull requests.

Votes guide feature priority, not compiler correctness, security fixes, licensing compliance, or release-blocking regressions. Maintainers retain responsibility for technical feasibility and compatibility. Publish contribution guidelines, review expectations, decision records, and release notes as the project matures. Keep the governance small enough that a two-person team can actually maintain it.

### Collaboration and validation

The two natural workstreams are complementary, not hierarchical: compiler/toolchain engineering and developer experience/homebrew integration. Compare equivalent C/NFlib and PyDS projects to evaluate whether the language actually reduces complexity. A potential collaborator can influence API design, write example games, validate the Windows or Linux experience, and solicit community feedback where appropriate. No collaborator, community endorsement, or contribution is assumed in advance.

## 13. Evaluation and optional research

The project should be evaluated on more than whether it compiles. Use equivalent small games implemented directly in C/NFlib and in PyDS. Compare source complexity, setup effort, API usability, diagnostic quality, ROM size, runtime performance, and actual RAM/VRAM use. Validate functionality in an emulator and on hardware as available. Avoid claiming native code is necessarily faster than a scripting alternative without measurements.

A secondary research opportunity is comparing LLM-assisted game development in C/NFlib versus PyDS. A possible experiment would give models the same tasks, comparable documentation access, pinned toolchain versions, and identical correction budgets. Measure first-attempt compilation, unsupported/hallucinated API calls, functional correctness, correction iterations, token usage, and target resource consumption. Record model versions and distinguish syntax familiarity from API familiarity. This is optional research, not an MVP requirement; no benchmark results exist yet.

The adoption hypothesis is that Python familiarity, constrained semantics, native output, documentation, and zero license cost lower the barrier to DS homebrew. Existing C tooling remains valuable for advanced control. Interpreter-based or commercial game makers may offer better iteration speed or editor polish; the project should compete through demonstrable accessibility, interoperability, and quality rather than assume it will displace other tools.

## 14. References and starting points

- [NightFox's Lib — source and examples](https://github.com/knightfox75/nds_nflib)
- [BlocksDS documentation](https://blocksds.skylyrac.net/docs/)
- [BlocksDS additional libraries](https://blocksds.skylyrac.net/docs/libs/additional_libs/)
- [ArchitectDS — Python-based DS build tooling](https://github.com/ITDS-Project/architectds)
- [Compiler Explorer (Godbolt)](https://godbolt.org/)
- [Python AST documentation](https://docs.python.org/3/library/ast.html)
- [Shed Skin — restricted Python-to-C++ compiler](https://github.com/shedskin/shedskin)
- [melonDS — emulator source and documentation](https://github.com/melonDS-emu/melonDS)

These are candidate dependencies and reference implementations, not a verified integration. Confirm current package compatibility, API signatures, and license obligations before distributing the compiler or ROMs. Choose a project license after that review.

## 15. Summary

PyDS is a proposed ahead-of-time compiler for a restricted Python-style game language targeting the Nintendo DS. It uses existing native homebrew libraries instead of reinventing routine hardware access, while providing a higher-level interface for game developers and a potentially useful layer of compile-time resource validation.

The first goal is simple: **write a small 2D game in Python syntax, compile it into a native DS ROM, and play it without a Python interpreter on the console.**

If that works, the next objective is a free, open-source studio that makes the same pipeline accessible through an editor, asset tooling, and emulator integration, while retaining a standalone compiler and a portable C export. Community feedback can guide subsequent releases. The compiler MVP remains deliberately small; the studio is the long-term product direction, not a promise of implemented features.

---

*This is a concept proposal, not an implemented or benchmarked system. API examples, CLI commands, project naming, repository layout, GUI design, governance process, and milestones are provisional. The feasibility of the complete toolchain, cross-platform packaging, C export, and emulator/physical hardware workflow still needs to be demonstrated. No collaborator, adoption, or performance results are claimed.*
