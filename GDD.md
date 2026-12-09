# Game design document template

Copy this file into a game project and replace bracketed placeholders before implementation. This is a template, not an approved game specification for PyDS Studio.

## 1. Game identity

- Working title: [title]
- Genre and audience: [genre, intended player]
- Target: Nintendo DS (DS mode)
- Core experience: [one sentence describing what the player does and why it is enjoyable]
- Scope: [prototype, vertical slice or release]

## 2. Design pillars and non-goals

List three design priorities, their practical implications and what is intentionally excluded. Avoid vague adjectives without examples.

## 3. Core loop

Describe player actions, feedback, progression, failure and retry. Specify state transitions and whether time is real-time, turn-based or hybrid.

## 4. Mechanics

For each mechanic, specify inputs, preconditions, exact rules, outputs, invalid actions and edge cases. Include concrete examples. Use tables for stats, damage formulas, ranges, turn order and resource costs where relevant. State whether randomness exists and how it is seeded for testing.

## 5. World and narrative

Describe setting, factions, motivations, characters, major conflicts, dialogue and branching rules. Identify which story choices change game state. Keep story content separate from executable logic.

## 6. Content

Define maps, encounters, objectives, items, characters, abilities, dialogue and identifiers. List required source assets and their intended use. Identify placeholders.

## 7. Interface and controls

Specify what each screen displays, how focus and selection work, D-pad/button mappings, touch regions, confirm/cancel behavior and feedback. Define behavior when touch and buttons are used together. No essential action should rely on an unspecified gesture.

## 8. Technical constraints

Original DS target: 4 MiB main RAM, dual 256×192 screens. Set project-specific ROM, RAM, VRAM, animation and audio budgets. Use documented SDK capabilities; do not assume emulator-only behavior is acceptable. State save requirements and platform exceptions.

## 9. Acceptance criteria

Assign stable requirement IDs. Describe observable outcomes rather than implementation preferences.

| ID | Given | When | Then | Validation |
| --- | --- | --- | --- | --- |
| GAME-001 | A new mission starts | Player uses an approved input | Selection changes according to the specified rule | Emulator |
| GAME-002 | An invalid action is selected | Player confirms | State remains unchanged and feedback is shown | Host test + emulator |

Replace examples with actual requirements. Define at least one complete playable path, one failure path and a regression test for every fixed defect where practical.

## 10. Milestones and decisions

Define the smallest playable loop, vertical slice, content expansion and release gates. Keep an explicit list of open questions, approved assumptions and deferred features.

| Date | Decision | Reason | Affected requirements |
| --- | --- | --- | --- |
| [date] | [decision] | [reason] | [IDs] |
