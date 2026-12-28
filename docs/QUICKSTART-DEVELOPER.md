# Start work on Omega CLI

Use Git and a Markdown viewer. An operator account, a running Stack and a generated Core client are unnecessary for this design checkpoint.

```sh
git status --short --branch
git log -1 --oneline
git diff --check
```

Read the [command specification](../SPEC.md), the [atlas](CODE_ATLAS.md) and the [build plan](superpowers/plans/2026-12-20-omega-cli.md). Trace `omega-cli list --json` on paper with one approved action, one incompatible action and a duplicate registration. Decide which IDs and diagnostics the caller should receive.

The first implementation task is to capture that case in a versioned contract and fixture. Keep a denied workspace in the same input to detect accidental disclosure. Compare the expected action set with HostUI under the same grants. Agree on client generation and terminal portability before selecting a language.

`omega-cli`, `make test-cli`, an API mock and installers are planned. If a command appears to work already, check `command -v omega-cli` for an unrelated installation. See the [testing plan](TESTING_PLAN.md) for the terminal and automation cases.
