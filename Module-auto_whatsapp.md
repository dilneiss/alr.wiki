# Social Security WhatsApp

[Playground Catalog](Playground-Catalog)

**Category:** Web & OS Automation
**Current menu identifier:** auto_whatsapp

## What it is

Social Security WhatsApp is the Playground entry for Triage, Feasibility & Handover to Lawyer.

## What it is for

Use it to explore this specific workflow with a built-in or synthetic example before evaluating it on your own task.

## How it works

The selected demo translates a task into browser, voice, OS, sales, or messaging steps. External accounts and physical input are not implied; repository guidance marks web QA as simulated DOM and mouse/keyboard as dry-run.

## How to use it

1. Start ALR locally using [[Manual Installation]] and open the Playground.
2. Select **Social Security WhatsApp** under **Web & OS Automation**. If absent, check build/configuration.
3. Read the description, required inputs, and safety/simulation notice.
4. Start with the sample/simulation, review every requested action and permission, and verify integration status. Do not submit messages, operate a real desktop or connect accounts without explicit setup and approval.
5. Compare the result with an independently verifiable expected outcome.

## What to inspect

Check whether the path is simulated, dry-run or connected; inspect action trace, permissions, errors and the resulting handoff.

## Runtime and boundaries

Repository docs state that typed decision requests use the ALR Rust runtime. This does not mean every external integration or side effect is active. Web QA uses a simulated DOM, keyboard/mouse demos use dry-run; geocoding, microphone and standalone deployment require separate setup. Verify this module before using real systems.

## Source

- [Playground source](https://github.com/dilneiss/alr/blob/main/crates/alr-cli/src/playground_server.rs#L12602-L12740)
- [Playground guide](https://github.com/dilneiss/alr/blob/main/docs/playground.md)
