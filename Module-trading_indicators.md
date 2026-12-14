# Technical Indicators

[Playground Catalog](Playground-Catalog)

**Category:** Trading & Crypto
**Current menu identifier:** trading_indicators

## What it is

Technical Indicators is the Playground entry for RSI-14, SMA-20, EMA-9/21, MACD, SuperTrend.

## What it is for

Use it to explore this specific workflow with a built-in or synthetic example before evaluating it on your own task.

## How it works

The desk/indicator view presents market inputs and decision-oriented values. The available data source and order mode depend on local configuration.

## How to use it

1. Start ALR locally using [[Manual Installation]] and open the Playground.
2. Select **Technical Indicators** under **Trading & Crypto**. If absent, check build/configuration.
3. Read the description, required inputs, and safety/simulation notice.
4. Open the view, check its connection and simulation status, inspect the time window and risk controls, then use sample/test mode. Never submit a live order without a separately verified integration and approval.
5. Compare the result with an independently verifiable expected outcome.

## What to inspect

Check data source, timestamps, indicator periods, order mode and limits. Indicators are not financial advice or a guarantee.

## Runtime and boundaries

Repository docs state that typed decision requests use the ALR Rust runtime. This does not mean every external integration or side effect is active. Web QA uses a simulated DOM, keyboard/mouse demos use dry-run; geocoding, microphone and standalone deployment require separate setup. Verify this module before using real systems.

## Source

- [Playground source](https://github.com/dilneiss/alr/blob/main/crates/alr-cli/src/playground_server.rs#L12602-L12740)
- [Playground guide](https://github.com/dilneiss/alr/blob/main/docs/playground.md)
