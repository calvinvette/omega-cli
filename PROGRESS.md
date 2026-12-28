# Omega CLI progress

## 2026-12-28 · Design review

- **Complete** — Documented CLI-1 through CLI-5 in the [atlas](docs/CODE_ATLAS.md). Mapped discovery, watch, follow and restart recovery to the planned modules.
- **In progress** — Defining a versioned command contract that agrees with HostUI discovery. No CLI runtime ships in this checkpoint.
- **Dependencies** — Core must expose authorized registry snapshots, operation receipts and scoped log cursors. Language and terminal packaging remain undecided.
- **Next** — Add the `list --json` fixture, compare stdout and diagnostics separately and exercise the denied workspace case.

**Lesson for contributors** — Treat the request ID as the recovery handle. A timeout after submission gives no evidence that a restart failed.
