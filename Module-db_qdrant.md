# Qdrant Vector (1536d)

[Playground Catalog](Playground-Catalog)

**Category:** Databases & Memory
**Current menu identifier:** db_qdrant

## What it is

Qdrant Vector (1536d) is the Playground entry for int8 quantization (-75% RAM) and BM25.

## What it is for

Use it to explore this specific workflow with a built-in or synthetic example before evaluating it on your own task.

## How it works

The explorer displays the selected local relational or configured vector-store path. Data shown and available operations depend on the connected store.

## How to use it

1. Start ALR locally using [[Manual Installation]] and open the Playground.
2. Select **Qdrant Vector (1536d)** under **Databases & Memory**. If absent, check build/configuration.
3. Read the description, required inputs, and safety/simulation notice.
4. Check connection/sample mode, inspect a small table or query, and avoid write/delete actions unless you understand their effect and have a backup.
5. Compare the result with an independently verifiable expected outcome.

## What to inspect

Check source, collection/table, schema, timestamps, dimensions and whether results are sample or connected data.

## Runtime and boundaries

Repository docs state that typed decision requests use the ALR Rust runtime. This does not mean every external integration or side effect is active. Web QA uses a simulated DOM, keyboard/mouse demos use dry-run; geocoding, microphone and standalone deployment require separate setup. Verify this module before using real systems.

## Source

- [Playground source](https://github.com/dilneiss/alr/blob/main/crates/alr-cli/src/playground_server.rs#L12602-L12740)
- [Playground guide](https://github.com/dilneiss/alr/blob/main/docs/playground.md)
