# P1.2 — Memory and Failure Rules

**Owner:** ashimanaushad
**Phase:** P1.2 — Memory and Failure Rules
**Status:** Implemented and verified on a local branch; awaiting owner review
**Implementation:** `codex/phase-1.2-memory-failure-rules`, based on `origin/develop` at `eebb59814be57f60185a638679982b5aea426a4c`
**Verification:** Normal, debug, and sanitizer smoke targets passed; SIGINT cleanup and GDB symbol checks passed.

## Purpose

Make ownership, bounds, failures, cleanup, and diagnostic output explicit before the TUI and Rope APIs grow. Reconnaissance used `develop`; implementation was explicitly requested on a new branch from the matching `origin/develop` ref. The application work is complete and remains uncommitted for review.

## Source of requirements

- The detailed task supplied by the project owner is the working P1.2 request.
- The workspace roadmap at `ROADMAP.md` under “Phase 1 — C foundation / P1.2 Memory and failure rules” is the only local phase-specific specification found. It defines P1.2.a, P1.2.b, P1.2.c and the verification/dependency note.
- `ROADMAP_TRACKER.md` lists P1.2 as “C memory/error conventions”, dependent on P1.1. Its implementation remains `Not Started` and verification remains `Not Run`.
- Application contracts were checked against `DECISIONS.md`, `docs/C_STYLE.md`, `docs/FAILURE_PATH_REVIEW.md`, `README.md`, headers, sources, Makefile, and tests on `develop`.

No standalone P1.2 specification or pre-existing P1.2 track was found, so this track does not duplicate an existing track.

## Repository baseline

The application repository is `/home/user/clementine`, remote `origin` is the expected Clementine URL, and `develop` equals `origin/develop` at `eebb598`. The working checkout is on a clean `feature/phase-1.1-build-conventions` branch, one commit ahead of `develop`; it was not switched or changed. A build artifact already exists in the application checkout, so all build/test probes were run from temporary `git archive` copies under `/tmp`.

The develop build currently fails in this environment. The P1.1 feature branch adds `_POSIX_C_SOURCE=200809L`, direct `-lncursesw` linking, and warning-as-error flags; its isolated `make clean && make test` passed. Do not treat that feature-branch commit as present on `develop` until it is integrated through the normal review process.

## Documents

- [Reconnaissance](reconnaissance.md) — branch/history, actual implementation, requirement assessment, dependencies, and evidence.
- [API ownership inventory](api-ownership.md) — actual C functions, current pointer/lifetime contracts, and recommended contracts for the planned Rope API.
- [Implementation plan](implementation-plan.md) — scope, architecture, file changes, ordered tasks, and P2/P3 API gate.
- [Testing and manual verification plan](testing-plan.md) — module failure checklist, commands, test evidence, and acceptance criteria.
- [Task checklist](tasks.md) — checkable P1.2 sequence with dependencies and acceptance conditions.

## Implementation result

The application branch now documents `UiResult`, returns UI input/render/shutdown failures to `main`, checks signal/terminal setup, and routes all exit paths through terminal cleanup. Normal/debug/sanitizer builds use separate outputs under a configurable `BUILD_DIR`. The PTY smoke test attempts to exceed document and command capacities and prints child output on failure. The previous ignored `build/clementine` artifact was restored from the unchanged P1.1 branch and retained.

There are no heap allocations in the current C modules, so allocator failure injection is not applicable to this implementation. The review records that result and leaves controlled allocation failure testing for the first module that actually allocates.

## Current decision state

The current code does not justify a shared global result header: the existing UI functions use `0/-1`, the application entry point handles process exit, and the future Rope and P2 APIs are not implemented. Keep that convention until actual P2/P3 API drafts show a need for shared error categories. The API agreement must still freeze ownership, byte lengths, limits, failure behavior, and cleanup before dependent parallel work begins.

## Review gate

The owner reviews the findings, plan, and uncommitted application diff. No application commit or push has been made.
