# 15. Social Security WhatsApp

[Playground Catalog](Playground-Catalog)

**Category:** Tutorials & Hub
**Current menu identifier:** tut_previdenciario

## What it is

15. Social Security WhatsApp is the Playground entry for Triage, Feasibility & Legal Handover.

## What it is for

Use it to explore this specific workflow with a built-in or synthetic example before evaluating it on your own task.

## How it works

The hub presents tutorial cards or a guided explanation. The tutorial is documentation for a workflow, not evidence that the workflow has been executed.

## How to use it

1. Start ALR locally using [[Manual Installation]] and open the Playground.
2. Select **15. Social Security WhatsApp** under **Tutorials & Hub**. If absent, check build/configuration.
3. Read the description, required inputs, and safety/simulation notice.
4. Search for a topic, open its guide, follow its prerequisites and verify every command against current repository documentation.
5. Compare the result with an independently verifiable expected outcome.

## What to inspect

Check prerequisites, code/version, assumptions and which steps are conceptual versus executable.

## Runtime and boundaries

Repository docs state that typed decision requests use the ALR Rust runtime. This does not mean every external integration or side effect is active. Web QA uses a simulated DOM, keyboard/mouse demos use dry-run; geocoding, microphone and standalone deployment require separate setup. Verify this module before using real systems.

## Source

- [Playground source](https://github.com/dilneiss/alr/blob/main/crates/alr-cli/src/playground_server.rs#L12602-L12740)
- [Playground guide](https://github.com/dilneiss/alr/blob/main/docs/playground.md)
