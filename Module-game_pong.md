# Pong 2D (Two Players)

[Playground Catalog](Playground-Catalog)

**Category:** Game Arenas (8)
**Current menu identifier:** game_pong

## What it is

Pong 2D (Two Players) is the Playground entry for Two ALR players, ball physics and match scoring.

## What it is for

Use it to explore this specific workflow with a built-in or synthetic example before evaluating it on your own task.

## How it works

The game view exposes its current state and valid actions. The selected action advances the game simulation, which returns a new state for the next decision.

## How to use it

1. Start ALR locally using [[Manual Installation]] and open the Playground.
2. Select **Pong 2D (Two Players)** under **Game Arenas (8)**. If absent, check build/configuration.
3. Read the description, required inputs, and safety/simulation notice.
4. Select the arena, start a fresh game, follow its visible controls, and inspect the action and resulting state on each step. Restart when comparing runs.
5. Compare the result with an independently verifiable expected outcome.

## What to inspect

Check game state, action, score/health/hazards and end state. Game performance is not a general accuracy benchmark.

## Runtime and boundaries

Repository docs state that typed decision requests use the ALR Rust runtime. This does not mean every external integration or side effect is active. Web QA uses a simulated DOM, keyboard/mouse demos use dry-run; geocoding, microphone and standalone deployment require separate setup. Verify this module before using real systems.

## Source

- [Playground source](https://github.com/dilneiss/alr/blob/main/crates/alr-cli/src/playground_server.rs#L12602-L12740)
- [Playground guide](https://github.com/dilneiss/alr/blob/main/docs/playground.md)
