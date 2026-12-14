# ALR Decisions (Evidence)

[Playground Catalog](Playground-Catalog)

**Category:** Decisions & Models
**Current menu identifier:** grounded_decisions

## What it is

ALR Decisions (Evidence) is the Playground entry for Multi-question, citations & conflicts.

## What it is for

Use it to explore this specific workflow with a built-in or synthetic example before evaluating it on your own task.

## How it works

The interface assembles the displayed state and typed question/options into a request, sends the decision to the ALR Rust runtime, then presents the returned answer and available trace fields.

## How to use it

1. Start ALR locally using [[Manual Installation]] and open the Playground.
2. Select **ALR Decisions (Evidence)** under **Decisions & Models**. If absent, check build/configuration.
3. Read the description, required inputs, and safety/simulation notice.
4. Select a built-in preset or edit a synthetic request; verify the primitive, labels and thresholds; run; then compare the output with a human-reviewed expected answer.
5. Compare the result with an independently verifiable expected outcome.

## What to inspect

Check primitive/output schema, confidence/probabilities, trace and evidence. Record abstentions and errors. Confidence is not correctness.

## Runtime and boundaries

Repository docs state that typed decision requests use the ALR Rust runtime. This does not mean every external integration or side effect is active. Web QA uses a simulated DOM, keyboard/mouse demos use dry-run; geocoding, microphone and standalone deployment require separate setup. Verify this module before using real systems.

## Source

- [Playground source](https://github.com/dilneiss/alr/blob/main/crates/alr-cli/src/playground_server.rs#L12602-L12740)
- [Playground guide](https://github.com/dilneiss/alr/blob/main/docs/playground.md)
