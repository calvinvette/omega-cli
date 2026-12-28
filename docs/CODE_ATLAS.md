# Omega CLI code atlas

**Design checkpoint · 28 December 2026**

Omega CLI will let a terminal operator and an automated job see the same permitted components as HostUI. This repository currently contains the [command specification](../SPEC.md), the [three-stage plan](superpowers/plans/2026-12-20-omega-cli.md), the [README](../README.md) and these guides. The diagrams describe the proposed implementation. There is no CLI distribution yet.

## Two clients, one dispatcher

The operator chooses a component in a terminal. A script supplies the same action as arguments. Both resolve an approved action by stable ID against the current workspace. Core checks access again at execution. A registration message cannot supply a shell command.

![Planned command and watch clients sharing the dispatcher and Core](diagrams/architecture.png)

[Architecture source](diagrams/architecture.mmd)

## Proposed modules

| Planned path | Responsibility | Important boundary |
| --- | --- | --- |
| `contracts/commands.json` | Versioned machine interface | Keep diagnostics out of stdout |
| `src/registry/` | Snapshot, revisions and compatibility | Refresh on gaps and filter incompatible actions |
| `src/commands/` | Resolve arguments, submit operations and query receipts | Reuse request IDs after interruption |
| `src/streams/` | Cursor handling and cancellation | Stop immediately on revoked access |
| `src/output/` | Text, JSON, diagnostics and exit status | Never emit tokens or terminal control bytes into JSON |
| `src/watch/` | Resize handling and keyboard navigation | Preserve selection by component ID |

![Dependencies of the planned CLI modules](diagrams/modules.png)

[Module source](diagrams/modules.mmd)

## Two cases to design first

**An accepted restart loses its response.** A successful lookup must report the original receipt. Sending another restart would turn a network error into a second operation.

![Restart followed by a receipt lookup after timeout](diagrams/restart.png)

[Restart sequence source](diagrams/restart.mmd)

**A selected action disappears during log follow.** Validate revisions, close the stream, move focus to a safe parent and reject stale keyboard events. Reflowing the menu must never change which component a key targets.

![Discovery, following a log, resizing and removing access](diagrams/watch.png)

[Watch sequence source](diagrams/watch.mmd)

## Working in this repository

Start with the [developer quickstart](QUICKSTART-DEVELOPER.md). Run `git diff --check` and review changes against CLI-1 through CLI-5. The [testing plan](TESTING_PLAN.md) separates checks available now from the future `make test-cli` suite. See [deployment](DEPLOYMENT.md) for packaging decisions and [progress](../PROGRESS.md) for the next deliverable.
