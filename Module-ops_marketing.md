# Marketing Ops (9 Tasks)

[Playground Catalog](Playground-Catalog)

**Category:** Multiagent & Ops
**Current menu identifier:** ops_marketing

## What it is

Marketing Ops (9 Tasks) is the Playground entry for SEO, search terms, cannibalization and GEO.

## What it is for

Use it to explore this specific workflow with a built-in or synthetic example before evaluating it on your own task.

## How it works

The view represents messages, compressed context, or background tasks as an operations workflow. Remote agents/queues require separate configuration.

## How to use it

1. Start ALR locally using [[Manual Installation]] and open the Playground.
2. Select **Marketing Ops (9 Tasks)** under **Multiagent & Ops**. If absent, check build/configuration.
3. Read the description, required inputs, and safety/simulation notice.
4. Use synthetic context/messages, inspect task status and outputs, and verify required constraints survive handoffs before connecting a remote agent.
5. Compare the result with an independently verifiable expected outcome.

## What to inspect

Check message boundaries, task lifecycle, omitted context, errors, identity and permissions.

## Runtime and boundaries

Repository docs state that typed decision requests use the ALR Rust runtime. This does not mean every external integration or side effect is active. Web QA uses a simulated DOM, keyboard/mouse demos use dry-run; geocoding, microphone and standalone deployment require separate setup. Verify this module before using real systems.

## Source

- [Playground source](https://github.com/dilneiss/alr/blob/main/crates/alr-cli/src/playground_server.rs#L12602-L12740)
- [Playground guide](https://github.com/dilneiss/alr/blob/main/docs/playground.md)
