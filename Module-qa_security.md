# Security & Defense

[Playground Catalog](Playground-Catalog)

**Category:** QA & Governance
**Current menu identifier:** qa_security

## What it is

Security & Defense is the Playground entry for Trust boundaries, loop evasion and anti-injection.

## What it is for

Use it to explore this specific workflow with a built-in or synthetic example before evaluating it on your own task.

## How it works

The QA/security view compares an input or scenario with configured assertions, policies or defensive checks and presents a result.

## How to use it

1. Start ALR locally using [[Manual Installation]] and open the Playground.
2. Select **Security & Defense** under **QA & Governance**. If absent, check build/configuration.
3. Read the description, required inputs, and safety/simulation notice.
4. Read the scenario and assertions, use a disposable sample or controlled staging target, execute the check and save the real output for review.
5. Compare the result with an independently verifiable expected outcome.

## What to inspect

Check target, assertion coverage, failures, false positives and logs. A demo is not a security certification or test report.

## Runtime and boundaries

Repository docs state that typed decision requests use the ALR Rust runtime. This does not mean every external integration or side effect is active. Web QA uses a simulated DOM, keyboard/mouse demos use dry-run; geocoding, microphone and standalone deployment require separate setup. Verify this module before using real systems.

## Source

- [Playground source](https://github.com/dilneiss/alr/blob/main/crates/alr-cli/src/playground_server.rs#L12602-L12740)
- [Playground guide](https://github.com/dilneiss/alr/blob/main/docs/playground.md)
