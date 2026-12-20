---
id: SPEC-omega-cli
companions: []
sources: []
---

# Omega CLI specification

## Why

Operators need the same view of installed solutions in a terminal, automation and HostUI. A diagnostic command should never execute arbitrary code advertised by a registration event.

## Capabilities

| ID | Intent | Success |
|---|---|---|
| CLI-1 | Discover components in the active workspace. | `omega-cli list` shows entitled core components and approved solution names once. A version mismatch disables only incompatible actions. A client reconnects using the authorized revision and refreshes after gaps. |
| CLI-2 | Operate a component consistently. | `omega-cli <component> start`, `stop`, `restart` and `status` return a request reference and observed outcome. An interrupted restart can be queried without triggering another restart. A deploy operation remains human-controlled. |
| CLI-3 | Inspect and follow safe logs. | `omega-cli hostui logs -f` follows permitted records, handles an expiring cursor explicitly, stops on revoked access and releases its stream on interrupt. A caller cannot select another workspace through a plugin argument. |
| CLI-4 | Use a responsive watch console. | `omega-cli watch` shows core and solution menus, switches to a vertical core menu when labels no longer fit, responds to `SIGWINCH`, preserves selection by ID and removes unloaded actions. Piped output contains no terminal control sequences. |
| CLI-5 | Automate without scraping the screen. | `--json` returns versioned machine-readable status and writes diagnostics to stderr. An invocation can distinguish usage errors, denials, unavailability and a failed operation using documented exit codes. |

## Constraints

Consume the [authorized registry](https://github.com/calvinvette/omega-platform/blob/main/docs/specs/spec-omega-platform/contracts.md) and Core service APIs. Authenticate the current operator and reauthorize commands at execution. Resolve approved declarative command definitions to verified handlers. Never concatenate arguments into a shell command or print tokens, raw records or credential-bearing URLs.

## Non-goals

No client-side privilege escalation, automatic rollout, embedded orchestration bypass or mandatory interactive session for automation.

## Success signal

Run with Court Research alone, Message Analysis alone and both. Remove a selected solution during log follow and resize the terminal repeatedly. The CLI ends the stream safely, preserves working navigation and reports an unavailable action without reissuing it.

## Assumptions

The initial command names and exit codes in the plan are proposals. Select the implementation language after validating terminal portability, packaging and generated-client support.
