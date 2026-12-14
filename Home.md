# ALR — Autonomous Learning Runtime

**Learn once. Decide locally.** ALR is a Rust workspace for structured decisions, agent runtimes, memory, and governed learning.

> The LLM can teach an agent, but it does not need to permanently control the agent.

![ALR Playground typed decisions](https://raw.githubusercontent.com/dilneiss/alr/main/static/playground-playground-en.png)

*Existing Playground screenshot from the repository. It illustrates the interface; it is not evidence of a live request or an accuracy result.*

## What ALR provides

- **Typed decisions:** Choice, Noul, and Score responses for application workflows.
- **Local interfaces:** a Rust CLI, REST services, MCP tools, and a browser Playground.
- **Evidence-aware behavior:** citations and explicit uncertainty states where supported by the selected API.
- **Learning and memory components:** governed candidates, local persistence, and optional semantic retrieval.
- **Safety boundaries:** decision results do not authorize downstream actions; the calling application owns its permissions and human-review policy.

## Get started

Install stable Rust and Git, then run the checked-in example from the repository root:


```sh
git clone --depth 1 https://github.com/dilneiss/alr.git
cd alr
cargo run --locked -p alr-cli --no-default-features --bin alr -- decisions --input examples/decisions/support_refund_escalation.json
```

To open the web Playground:


```sh
cargo run --release -p alr-cli -- playground --port 3000
```

Then visit http://localhost:3000. Read the [installation guide](https://github.com/dilneiss/alr/blob/main/docs/installation.md) before exposing a service or configuring credentials.

## Documentation map

The detailed, English-language documentation and screenshots are versioned with the source repository. Start with the page that matches your goal:

| Topic | Guide |
| --- | --- |
| Project purpose and intended use | [Project overview](https://github.com/dilneiss/alr/blob/main/docs/wiki/01-project-overview.md) |
| Workspace and runtime flow | [Architecture](https://github.com/dilneiss/alr/blob/main/docs/wiki/02-architecture.md) |
| Installation and first decision | [Getting started](https://github.com/dilneiss/alr/blob/main/docs/wiki/03-getting-started.md) |
| Screenshots and Playground walkthrough | [Playground guide](https://github.com/dilneiss/alr/blob/main/docs/wiki/04-playground-guide.md) |
| REST, MCP, CLI, and typed decisions | [Decisions and APIs](https://github.com/dilneiss/alr/blob/main/docs/wiki/05-decisions-and-apis.md) |
| Learning lifecycle and model governance | [Learning and models](https://github.com/dilneiss/alr/blob/main/docs/wiki/06-learning-and-models.md) |
| SQLite, Qdrant, and retrieval | [Memory and data](https://github.com/dilneiss/alr/blob/main/docs/wiki/07-memory-and-data.md) |
| Trust boundaries and permissions | [Security and safety](https://github.com/dilneiss/alr/blob/main/docs/wiki/08-security-and-safety.md) |
| Accuracy, benchmarks, and release gates | [Evaluation and limits](https://github.com/dilneiss/alr/blob/main/docs/wiki/09-evaluation-and-limits.md) |
| Operations, development, and storage hygiene | [Operations and development](https://github.com/dilneiss/alr/blob/main/docs/wiki/10-operations-and-development.md) |
| Terms and common questions | [Glossary and FAQ](https://github.com/dilneiss/alr/blob/main/docs/wiki/11-glossary-and-faq.md) |

[Open the source documentation index](https://github.com/dilneiss/alr/tree/main/docs/wiki) · [Repository README](https://github.com/dilneiss/alr/blob/main/README.md) · [Playground tour GIF](https://github.com/dilneiss/alr/blob/main/static/alr-playground-tour.gif)

## Accuracy and project status

ALR does not guarantee 100% accuracy. The repository's V9.9.3 guidance records the mission as **IN_PROGRESS / NOT PROMOTED**. Its frozen qualification dated December 5, 2026 reported 23 measured gates (11 passing and 12 failing) plus 9 unmeasured gates. That snapshot also recorded 36.3% answer accuracy for ALR Decisions. These are historical, source-bound results—not a qualification of later code or every task.

JEV-compatible request formats are an integration convenience; they do not establish equal semantic accuracy. Evaluate your own representative, held-out cases and keep application authorization separate from model output. See [Evaluation and limits](https://github.com/dilneiss/alr/blob/main/docs/wiki/09-evaluation-and-limits.md).

## Contributing

Use a small, sanitized example when reporting a defect: include the expected result, actual result, runtime version, and relevant evidence. Never include API keys, customer data, or private logs. Browse the [issue tracker](https://github.com/dilneiss/alr/issues) to report a problem or suggest an improvement.
