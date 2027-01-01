# P6.6 — IPC edge-case tests

**Status** — Implemented and tested locally, awaiting review  
**Application branch** — `test/p6-6-ipc-edge-cases`  
**Base** — `origin/develop` at `8921429` (PR #21 merged)  
**Application checkout** — `/home/user/clementine`

## Scope

Exercise the local session server with fragmented headers and payloads, oversized frames, unknown message types, unsupported versions, interrupted messages, refused connections, and repeated startup and shutdown.

## Changes

- Added `tests/session_edge_cases.rs` with five integration tests using temporary Unix sockets.
- Updated `src/session.rs` to return the documented errors for oversized frames, unknown types, and unsupported versions. Invalid magic still closes the connection without a response.
- Kept the existing P6.5 session implementation and protocol contract.

## Verification

- `cargo test` — passed, 39 tests including the five new tests.
- `cargo fmt --all -- --check` — passed.
- `git diff --check` — passed.
- `cargo clippy --all-targets -- -D warnings` — unavailable because the installed Rust toolchain lacks Clippy.

No commit or push has been made. Review and approval are required before committing.
