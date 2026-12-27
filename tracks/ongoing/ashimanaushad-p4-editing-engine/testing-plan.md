# P4 Verification Record

All commands below ran in `/home/user/clementine` on `feat/editing-engine-p4`, based on fetched `origin/develop` at `26e98f1`.

## Results

- Standalone `engine.h` C11 syntax check with `-Wall -Wextra -Wpedantic -Werror`: passed.
- `make test-engine`: passed.
- `make test-engine-debug`: passed.
- `make test-engine-sanitize`: passed with `ASAN_OPTIONS=detect_leaks=1`.
- `make test-rope test-rope-sanitize test-pos test-pos-sanitize`: passed.
- `make clean && make test`: passed; TUI smoke test started and exited with `:q`.
- `git diff --check`: passed.

## Coverage notes

Engine tests are standalone and link only engine, Rope, and text-position sources. They cover zero/unknown operation kinds, strict insert/delete fields, NULL and oversized payloads, stale revisions, range and UTF-8 errors, NUL precedence, multiline and Unicode payloads, zero-effect revision policy, exact revision advancement, revision overflow, Rope allocation failure atomicity, engine allocation cleanup, cursor mapping, text-position conversion, and freeing/mutating caller payload after `engine_apply()`.

No terminal or socket headers are included by the engine test. No application commit or push was made.
