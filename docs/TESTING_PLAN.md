# CLI testing plan

Today, run `git diff --check` and review the [command requirements](../SPEC.md) against the atlas. Mermaid CLI can validate the sources with `mmdc -i docs/diagrams/watch.mmd -o /tmp/omega-cli-watch.svg`. The future `make test-cli` target and test framework are still open work.

| Proposed check | Input or failure | Required observation |
| --- | --- | --- |
| CLI-1 discovery | Duplicate delivery, incompatible action and stale revision | One entitled result per ID, compatible actions remain, gaps force refresh |
| CLI-2 operation | Lose the response after an accepted restart | Exactly one operation and one queryable receipt |
| CLI-3 stream | Expired cursor, split escape sequence and revoked role | Report the gap, emit safe output and cancel the stream |
| CLI-4 watch | Resize 120 → 40 → 20 columns, unload selected Unicode label | Reflow the menu, drop stale events and restore the terminal on interrupt |
| CLI-5 automation | Capture stdout, stderr and status independently | Versioned JSON without escape sequences or secrets, diagnostics only on stderr |

Run the same cases with neither domain solution, each alone and both together. Compare results with the same principal's HostUI revision. The [plan](superpowers/plans/2026-12-20-omega-cli.md) proposes exit codes 0, 2, 3, 4 and 5 for success, usage, denial, unavailability and failed operations. Treat these as proposals until the first contract lands.
