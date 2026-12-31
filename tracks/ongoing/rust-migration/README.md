# Rust migration

## Decision

On 2026-12-31 the project owner selected Rust as the implementation language.
The application port uses Rust 2021, Cargo and the existing ncursesw terminal
library. The collaborative architecture remains planned.

## Application changes

The `refactor/rust-migration` branch starts from fetched `origin/develop`
at `9676ee9`. It replaces C source, headers, C tests and Make with Rust modules
and Cargo. The Rope remains a balanced tree with UTF-8 byte offsets. The
document engine, cursor mapping, modal keymap and terminal editor are ported.
The README, decisions and module documentation describe the new workflow.

Rust standard allocations can abort on exhaustion. The C allocator-failure
injection tests have no equivalent in this port. The terminal adapter uses
ncurses FFI and Linux constants. IPC, collaboration and persistence remain
planned work.

## Verification

Rust 1.75.0 was used from a temporary Ubuntu package extraction because the
host had no Rust toolchain and the rustup download failed. In the application checkout, `cargo fmt --check`, `cargo test --offline` and
`cargo build --offline` passed. The two Python PTY tests passed with
`CLEMENTINE_BIN` pointing to the debug binary. Tests include randomized Rope
edits against a String reference, UTF-8 validation, revision checks and
terminal interactions.

## Review and approval

Application and workspace changes remain uncommitted. Review each repository
independently before approving a commit. Pushes require separate approval.
Historical tracker scores remain unchanged pending review.
