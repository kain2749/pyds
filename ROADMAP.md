# Roadmap

**Status:** proposed sequence. No milestone is marked complete.

## M0 — Reference toolchain

- [ ] Select and record a compatible BlocksDS SDK version and install instructions.
- [ ] Build a conventional C/C++ reference ROM from an official SDK example.
- [ ] Verify both displays and all input paths in a named emulator.
- [ ] Document physical DS/DSi checks separately.
- [ ] Record reproducible command-line build and test commands.

Exit gate: clean SDK build plus working button and touch input in emulation. Do not expand scope while the basic input path is broken.

## M1 — Asset contract

- [ ] Implement manifest v1 validation and source import.
- [ ] Select existing SDK conversion tools and establish reproducible outputs.
- [ ] Produce previewable sprites/tiles and license records.
- [ ] Test conversion in the reference ROM.

Exit gate: a changed source asset can be rebuilt and visibly appears in the ROM without manual binary editing.

## M2 — Desktop studio MVP

- [ ] Select desktop language/toolkit based on portability, maintainability and preview needs.
- [ ] Implement project open, asset list, preview, metadata editing and validation.
- [ ] Integrate the normal SDK build and configurable emulator launch.
- [ ] Handle external file changes without silently overwriting work.

Exit gate: the user can import a sprite, inspect it, build and launch a reference ROM; the same project also builds from the command line.

## M3 — Game vertical slice

- [ ] Create a separate reference game using an approved copy of GDD.md.
- [ ] A small tactical RPG is a candidate, not a requirement for the studio.
- [ ] Implement one complete playable scenario in readable C/C++ using SDK libraries.
- [ ] Exercise mechanics, input, rendering, failure/retry and resource budgets.
- [ ] Iterate on a substantive design change and measure regressions.

Exit gate: a complete emulator playthrough and a verified subsequent design iteration. Record hardware results if available.

## M4 — Workflow evaluation

Compare development iterations using commit history, build/test outcomes, defect count, manual corrections and time spent reviewing vs. implementing. Evaluate whether the studio improves the process relative to ordinary editors and the SDK alone. Avoid treating code volume or a successful build as evidence of productivity.

## Deferred

Advanced asset editors, map/dialogue tools, other platforms, integrated agent orchestration, generic engine and automated releases. Add only when a demonstrated bottleneck justifies them. A custom Python runtime or compiler is not part of the current direction.
