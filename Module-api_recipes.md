# 15 Specialized Recipes

[Playground Catalog](Playground-Catalog)

**Category:** API Documentation
**Current menu identifier:** api_recipes

## What it is

15 Specialized Recipes is the Playground entry for Amount, Phone, Aligner, Rerank.

## What it is for

Use it to explore this specific workflow with a built-in or synthetic example before evaluating it on your own task.

## How it works

The API view filters and presents route documentation. The exact route schema and authentication requirements are defined by the current API reference and running build.

## How to use it

1. Start ALR locally using [[Manual Installation]] and open the Playground.
2. Select **15 Specialized Recipes** under **API Documentation**. If absent, check build/configuration.
3. Read the description, required inputs, and safety/simulation notice.
4. Select the route, read method/path/auth/request/response examples, then test a synthetic request against localhost only.
5. Compare the result with an independently verifiable expected outcome.

## What to inspect

Check method, exact path, authentication, request schema, errors, feature/configuration requirements and response shape.

## Runtime and boundaries

Repository docs state that typed decision requests use the ALR Rust runtime. This does not mean every external integration or side effect is active. Web QA uses a simulated DOM, keyboard/mouse demos use dry-run; geocoding, microphone and standalone deployment require separate setup. Verify this module before using real systems.

## Source

- [Playground source](https://github.com/dilneiss/alr/blob/main/crates/alr-cli/src/playground_server.rs#L12602-L12740)
- [Playground guide](https://github.com/dilneiss/alr/blob/main/docs/playground.md)
