# ZIP Code Simulation

[Playground Catalog](Playground-Catalog)

**Category:** Logistics & Routes
**Current menu identifier:** routes_cep

## What it is

ZIP Code Simulation is the Playground entry for Geocoding and 10 to 100 stops.

## What it is for

Use it to explore this specific workflow with a built-in or synthetic example before evaluating it on your own task.

## How it works

The route view maps input stops to locations and displays a proposed path. Geocoding and map services may be external dependencies.

## How to use it

1. Start ALR locally using [[Manual Installation]] and open the Playground.
2. Select **ZIP Code Simulation** under **Logistics & Routes**. If absent, check build/configuration.
3. Read the description, required inputs, and safety/simulation notice.
4. Enter a few public or synthetic stops, confirm each mapped location, request the route and review unresolved addresses before interpreting the result.
5. Compare the result with an independently verifiable expected outcome.

## What to inspect

Check location matches, stop order, unresolved addresses and service status. A displayed map does not prove a route is operationally feasible.

## Runtime and boundaries

Repository docs state that typed decision requests use the ALR Rust runtime. This does not mean every external integration or side effect is active. Web QA uses a simulated DOM, keyboard/mouse demos use dry-run; geocoding, microphone and standalone deployment require separate setup. Verify this module before using real systems.

## Source

- [Playground source](https://github.com/dilneiss/alr/blob/main/crates/alr-cli/src/playground_server.rs#L12602-L12740)
- [Playground guide](https://github.com/dilneiss/alr/blob/main/docs/playground.md)
