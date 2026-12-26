# P3.1 Implementation Plan and Result

## Ordered work

1. Confirm the application branch is based on the latest fetched `origin/develop` and is clean.
2. Resolve the API choices in `DECISIONS.md`: byte offsets, half-open ranges, UTF-8 and NUL behavior, line endings, error model, size limit, ownership, empty Rope, and failure atomicity.
3. Add a self-contained `include/rope.h` that describes the opaque Rope and public operations without implementing them.
4. Add `docs/ROPE_CONTRACT_TESTS.md` with expected edge-case and failure behavior.
5. Update `README.md` to distinguish the P3.1 contract from later internals, tests, build integration, and UI integration.
6. Review the diff, compile a translation unit that includes only `rope.h`, and report the result for owner review.

## Boundaries

Do not add node definitions, balancing or splitting algorithms, `src/rope/rope.c`, executable tests, Makefile targets, or UI integration in P3.1. Later work must explicitly include nested Rope source files in builds and keep Rope-only tests independent of ncurses.
