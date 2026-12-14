# Cycle Safety Shield

[Decision Presets](Decision-Presets) | [Playground Catalog](Playground-Catalog)

**Preset identifier:** cycle_safety_shield
**Decision type in source:** noul

## What it is

Guardrail example for unsafe/repetitive actions in a control loop.

## What it is for

Use it to learn the decision form and inspect a sample task. It is a starting point for evaluation, not a production policy.

## How to use it

1. Select **Cycle Safety Shield** locally.
2. Read sample state/question. For Choice inspect every label; for Noul inspect condition/threshold; for Score inspect scale.
3. Run synthetic input.
4. Inspect value, confidence/probabilities where present, and trace.
5. Compare with a human-reviewed expected result before a real workflow.

## Evaluation

A sample or confidence value does not establish accuracy. Freeze evaluation data and report correctness, coverage, false accepts, abstention and calibration separately. See [[Evaluation and Limits]].
