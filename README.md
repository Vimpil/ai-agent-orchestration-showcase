# AI agent orchestration showcase

[![checks](https://github.com/Vimpil/ai-agent-orchestration-showcase/actions/workflows/checks.yml/badge.svg)](https://github.com/Vimpil/ai-agent-orchestration-showcase/actions/workflows/checks.yml)

Running coding agents against **local** models with control points: a plan that is executed one step at a time and reviewed after each step, role-scoped permissions, and an experimental Bubblewrap sandbox so that an autonomous run does not write directly to the project.

**What is mine and what is not.** The sandbox, the launch scripts and the documentation were written or adapted for this setup. The Rust orchestrator comes from [`softwarewrighter/local-llm-loop`](https://github.com/softwarewrighter/local-llm-loop), and seven of the agent prompts come from [`gmarland/local-coder`](https://github.com/gmarland/local-coder), both MIT. See [Third-party code](#third-party-code).

It is an experiment. It is not production-ready and the sandbox is not a verified security boundary.

## The problem

Pointing a coding agent at a local model is easy. Making the result dependable is not: one long generation drifts, cannot be inspected and gives no place to intervene.

## How it works

```mermaid
flowchart LR
    S[Task] --> P[Plan]
    P --> E[Execute one step]
    E --> R{Review}
    R -- continue, insert or skip --> E
    R -- stop or unreadable verdict --> H[A person decides]
    R -- all steps done --> D[Done]
```

- **The program owns the state, not the model.** The Rust loop keeps the plan, the current step and the history, and saves them to disk. Each model call gets explicit context.
- **Hand-offs are checked against a schema.** `bootstrap emit` rejects a malformed plan, result or review with an error that can be corrected, and the harness retries up to three times.
- **Review has a small, fail-safe vocabulary.** `continue`, `insert`, `skip` or `stop`. A verdict that cannot be read means `stop`.
- **Permissions come from configuration, not from prompt wording.** In the agent setup only the coder may edit, the verifier may run allowlisted commands, and the orchestrator may only delegate.
- **The autonomous path is isolated.** It works on a snapshot inside Bubblewrap, without network access except through a proxy to the local model, and git requests go through an allowlisting proxy.

There are two separate approaches: the code-owned loop in [`orchestrator/`](orchestrator/) and the role delegation in [`agents/`](agents/). Details: [architecture](docs/architecture.md), [execution model](docs/execution-model.md), [security boundaries](docs/security-boundaries.md), [verification](docs/verification.md), [agent roles](docs/agent-roles.md).

## Layout

| Path | Content |
|---|---|
| [`sandbox/`](sandbox/) | Snapshot and export, proxies for the model and for git, sandbox configuration |
| [`bin/`](bin/) | `autonomous` (sandboxed) and `mode-a`, `mode-b`, `mode-c` (run directly on the host) |
| [`orchestrator/`](orchestrator/) | Rust plan, execute and review loop |
| [`agents/`](agents/) | OpenCode agent definitions |

## Try it

You need Rust 1.85 or newer, the [OpenCode](https://opencode.ai) command and a model that OpenCode can reach, for example through a local [Ollama](https://ollama.com). The sandbox also needs `bwrap`, `socat` and `python3`.

```bash
cd orchestrator
cargo test
```

```bash
cargo build --release
export PATH="$PWD/target/release:$PATH"
PLAN_ONLY=1 ./scripts/demo-orchestrate.sh   # one call to the model
./scripts/demo-orchestrate.sh               # the whole loop in a temporary directory
```

`bin/autonomous <project> "<task>"` is the sandboxed entry point. Model names in the scripts and in `agents/` are examples. Replace them with models that you have (`MODE_A_MODEL`, `MODE_B_MODEL`, `MODE_C_MODEL`, `--model`, `DEFAULT_MODEL`).

## What has been checked

Automatic checks on every push: the unit tests of the Rust crate, and syntax checks of the shell and Python files.

Not checked: the sandbox and the launch scripts were read but not run for this repository, and no model was called by the checks.

## Limitations

- Only `bin/autonomous` is sandboxed. The three modes run OpenCode directly on the host.
- The reviewer in the Rust loop judges what the executor reports. It does not read the repository itself.
- Recovery is best-effort. A step that was interrupted before the state was saved can run again.
- One model for all roles of the loop, and no parallel steps.
- Some defaults come from the original machine, such as the deny list for projects under `/home`.

## Third-party code

- `orchestrator/` is derived from `softwarewrighter/local-llm-loop` (MIT, Copyright (c) 2026 Michael A. Wright). Its `LICENSE` is kept unchanged.
- The prompts `orchestrator.md`, `explorer.md`, `planner.md`, `researcher.md`, `coder.md`, `verifier.md` and `reviewer.md` in `agents/` are derived from `gmarland/local-coder` (MIT, Copyright (c) 2026 local-coder contributors). They are not my work.

Full texts: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## License

The [MIT license](LICENSE) covers the material written or adapted for this repository, with the exceptions listed in [LICENSING.md](LICENSING.md).
