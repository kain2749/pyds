# PyDS Studio

An asset-centric development workspace for building Nintendo DS homebrew with standard C/C++ and AI-assisted engineering.

**Status:** design and prototyping. The studio, build integration and validation pipeline described here are proposed, not implemented.

## Why

The project explores a workflow in which a designer iterates on gameplay and narrative in conversation, maintains a versioned game design document, manages assets visually, and delegates implementation to a coding agent. The generated game remains a conventional, editable C/C++ homebrew project.

There is no requirement for a Python interpreter, custom programming language, proprietary runtime, or new console SDK.

## Workflow

1. Develop and revise a game specification using ChatGPT or another design tool.
2. Keep approved requirements in the game's repository.
3. Import, preview, organize and convert assets in the desktop studio.
4. Use Codex or another coding agent to implement requirements using BlocksDS and libnds.
5. Build with the normal SDK, launch an emulator, playtest and record defects.
6. Iterate through version-controlled changes. Validate on physical hardware separately.

The studio is an optional authoring tool. Exported game projects must remain buildable and maintainable without it or an AI subscription.

## Initial target

Original Nintendo DS hardware, with DSi compatibility in DS mode. Use BlocksDS/libnds, optionally NightFox's Lib for 2D graphics and Maxmod for audio where appropriate. Start with small 2D games. Additional platforms are deferred.

## Repository guide

| Document | Purpose |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Instructions for coding agents and maintainers |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Proposed component boundaries and build workflow |
| [STUDIO.md](STUDIO.md) | Desktop application requirements |
| [ASSETS.md](ASSETS.md) | Asset manifest and conversion contract |
| [GDD.md](GDD.md) | Reusable game design document template |
| [TESTING.md](TESTING.md) | Validation procedures and evidence requirements |
| [ROADMAP.md](ROADMAP.md) | Incremental implementation milestones |
| [tools/studio/AGENTS.md](tools/studio/AGENTS.md) | Scoped instructions for desktop tooling |

## Getting started

The repository is currently documentation-first. No studio installation or build commands are available yet. Follow the first milestone in ROADMAP.md to establish a reproducible reference project using the [BlocksDS documentation](https://blocksds.skylyrac.net/docs/).

An earlier Star Catcher ROM is retained as a historical experiment. It is not the studio implementation or the reference architecture.

## License

See [LICENSE](LICENSE) for the repository license. Third-party assets and dependencies retain their respective licenses; their redistribution must be reviewed separately.
