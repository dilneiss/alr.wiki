# Vision & Attributes on CPU

[Playground Catalog](Playground-Catalog)

**Category:** Computer Vision
**Current menu identifier:** vision_cpu

## What it is

Vision & Attributes on CPU is the Playground entry for Color palettes in Portuguese and studio.

## What it is for

Use it to explore this specific workflow with a built-in or synthetic example before evaluating it on your own task.

## How it works

The view extracts or compares visual information from an image/frame and presents attributes or event indicators according to configured thresholds.

## How to use it

1. Start ALR locally using [[Manual Installation]] and open the Playground.
2. Select **Vision & Attributes on CPU** under **Computer Vision**. If absent, check build/configuration.
3. Read the description, required inputs, and safety/simulation notice.
4. Use public or consented sample media, review the threshold and inspect detected attributes/events against a human-reviewed result.
5. Compare the result with an independently verifiable expected outcome.

## What to inspect

Check input source, threshold, frame/image assumptions and false positives/negatives. The demo is not a validated safety system.

## Runtime and boundaries

Repository docs state that typed decision requests use the ALR Rust runtime. This does not mean every external integration or side effect is active. Web QA uses a simulated DOM, keyboard/mouse demos use dry-run; geocoding, microphone and standalone deployment require separate setup. Verify this module before using real systems.

## Source

- [Playground source](https://github.com/dilneiss/alr/blob/main/crates/alr-cli/src/playground_server.rs#L12602-L12740)
- [Playground guide](https://github.com/dilneiss/alr/blob/main/docs/playground.md)
