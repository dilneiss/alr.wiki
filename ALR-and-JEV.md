# ALR and JEV: Migration Decision Guide

This comparison helps evaluate whether ALR can replace a JEV-backed workflow. It does not claim ALR is more accurate, semantically equivalent, or ready to replace every JEV use case.

![English Kit catalog screenshot](https://raw.githubusercontent.com/dilneiss/alr/main/static/playground-kit-en.png)

*English UI capture; illustrative only, not an evaluation result.*

## What can be compared

The repository exposes a SystemOne route and typed primitives such as Choice, Noul and Score. Its API reference describes a JEV-compatible request/response shape for selected integrations. That may reduce adapter work for those contracts.

## What compatibility does not prove

A matching route or SDK base URL does not establish equivalent semantics, label interpretation, accuracy, calibration, abstention, citation quality, service guarantees or support. Do not call ALR a drop-in semantic replacement without your own benchmark.

## Historical evidence

The frozen V9.9.3 qualification snapshot dated December 5, 2026 records **IN_PROGRESS / NOT PROMOTED** and historically reports 36.3% ALR Decisions answer accuracy. This is tied to that snapshot, not every later commit or workload. See [[Evaluation and Limits]].

## Why evaluate ALR

ALR may be worth evaluating when a team wants to inspect/self-host the Rust runtime or assess local data paths and typed-decision execution. These are reasons for a trial, not proof of better outcomes or lower cost.

JEV may remain preferable for JEV-specific hosted behavior, integrations, support commitments, or workloads where ALR fails quality/operational gates.

## Safe replacement process

1. Freeze representative, disjoint labeled cases.
2. Run both systems on identical inputs, policies, evidence and thresholds.
3. Score exact answer, coverage, selective accuracy, false accepts, abstention, calibration and citations separately.
4. Report subgroup results, denominators and confidence intervals.
5. Compare latency, resources, operations and cost separately from correctness.
6. Run ALR in shadow mode and retain JEV rollback until owners approve.
7. Promote only workloads whose predeclared gates pass on the exact release artifact.
