# P4 — Editing Engine

**Owner:** ashimanaushad
**Status:** Implemented and verified on a local application branch; awaiting owner review
**Application branch:** `feat/editing-engine-p4`
**Base:** freshly fetched `origin/develop` at `26e98f1`
**Application checkout:** `/home/user/clementine`

## Scope

Implement the standalone engine that owns a Rope, validates typed edits, manages document revisions, and maps cursors without terminal or IPC dependencies. Keep the Rope API/implementation, text-position implementation, UI, and application entry point unchanged.

## Decisions used

- `EditOpKind` zero is invalid; insert ranges are points and deletes reject non-empty payloads.
- Every edit requires an exact `base_revision` match.
- Payloads are capped at 1 MiB; document length uses `ROPE_MAX_BYTES`.
- Accepted edit results contain metadata only. Payload input is borrowed during the call and never retained.
- Valid no-op edits succeed without advancing revision. Non-empty replacements count as changes, including identical replacement bytes.
- Cursor mapping uses UTF-8 byte offsets and left/right affinity.
- Engine implementation is `src/engine.c`, which is included by the existing non-recursive `src/*.c` Makefile wildcard.

## Result

Added `include/engine.h`, `src/engine.c`, `tests/test_engine.c`, and isolated Makefile targets. The implementation leaves terminal and IPC code outside the engine boundary.

## Verification

See [tasks.md](tasks.md) and [testing-plan.md](testing-plan.md) for task coverage and command results. No application commit or push has been made.
