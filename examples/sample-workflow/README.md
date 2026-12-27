# Sample workflow

A small specification to run the orchestration loop on:
[`../../orchestrator/examples/spec-greeter.txt`](../../orchestrator/examples/spec-greeter.txt),
a greeter command in Rust.

```bash
cd ../../orchestrator
cargo build --release
export PATH="$PWD/target/release:$PATH"
./scripts/demo-orchestrate.sh          # the whole loop in a temporary directory
# or only the planner:
PLAN_ONLY=1 ./scripts/demo-orchestrate.sh
```

You need Rust 1.85 or newer, the `opencode` command and a local model. See
[`../../orchestrator/docs/usage.md`](../../orchestrator/docs/usage.md).

This workflow calls a model, so the automatic checks of the repository do not
run it. It uses the plain orchestrator on the host, not the sandbox.
