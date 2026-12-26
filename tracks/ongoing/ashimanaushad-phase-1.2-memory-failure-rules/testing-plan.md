# P1.2 Testing and Manual Verification Plan

## 1. Baseline evidence and limitations

The `develop` default build could not be verified successfully in the current environment: a temporary archive failed to compile because `_POSIX_C_SOURCE=200809L` is missing under `-std=c11`; `pkg-config` is also unavailable, so the ncurses flags are empty. With temporary Make variable overrides in the archive, the normal smoke test passed. The current P1.1 feature branch archive passed its default `make clean && make test`.

GCC 11.4.0, GNU Make, Python 3, and GDB are installed. GCC’s ASan/UBSan build compiled in an isolated `develop` archive when the missing build inputs were temporarily supplied. One initial sanitized smoke run failed with exit 1 while the test hid child output; one diagnostic run and five subsequent repeated runs passed. Treat sanitizer compiler support as confirmed and the unexplained first run as a verification gap to resolve in implementation.

The initial reconnaissance did not run a build in the repository because its ignored `build/clementine` artifact existed. During implementation, build and test commands ran from the application checkout but used `BUILD_DIR` under `/tmp`. An early clean-recipe mistake briefly removed the ignored artifact; it was rebuilt from the unchanged P1.1 source and has the same ELF Build ID as the prior file. No tracked source was lost.

## 1.1 P1.2 implementation verification

After implementation, all verification ran with `BUILD_DIR` set to a fresh directory under `/tmp`, preserving the existing application build artifact:

| Check | Result |
|---|---|
| Normal C11 build with `-Wall -Wextra -Wpedantic -Werror` | Passed; no warnings |
| Normal PTY smoke including document and command capacity attempts | Passed |
| Separate debug build and matching PTY smoke | Passed |
| Separate ASan+UBSan build and matching PTY smoke with leak detection | Passed |
| SIGINT PTY check | Passed; terminal cleanup completed and process exited 130 |
| GDB debug-symbol check | Passed; breakpoint resolved to `main` in `src/main.c` |
| Reusable-module `exit()`/debug-print scan | Passed; no `exit()` or direct logging in reusable UI code; stderr diagnostics are in `main` only |
| Allocation-failure injection | Not applicable; current C modules have no heap allocation |

The `clean` target now removes the selected `BUILD_DIR`. The pre-existing ignored `build/clementine` was restored from the unchanged P1.1 branch after an earlier test exposed that the recipe was still hardcoded to `build`; the corrected target was then verified using `/tmp`.

## 2. Commands after the P1.1 base is approved

Run these from the application checkout after the build prerequisite is resolved and the implementation branch is agreed:

```sh
cd /home/user/clementine
make clean && make test
```

The implementation should keep output variants separate. Recommended commands after the Makefile/test updates are:

```sh
make debug
make test-debug
make sanitize
make test-sanitize
```

Suggested artifact paths are `build/clementine`, `build/debug/clementine`, and `build/sanitize/clementine`. Keep the current `sanitize` spelling if desired; it already exists. Add `test-debug`/`test-sanitize` (or an equivalent explicit binary selection) so the smoke test actually runs the selected variant. The test script should accept a documented `CLEMENTINE_BIN` override, defaulting to `./build/clementine`.

Do not run `make clean` until the owner has confirmed that the existing ignored `build/` artifacts are disposable. For clean-build evidence, preserve or move nothing implicitly: inspect first, then choose a clean isolated checkout or obtain the normal project-owner decision for removing generated outputs.

## 3. Build warnings and clean rebuild

1. Record compiler version and exact compile/link command.
2. Confirm C11, `-Wall`, `-Wextra`, and `-Wpedantic` are active. Keep `-Werror` if all current compiler/library combinations support it; fix warnings instead of suppressing them.
3. Start without object files or executable artifacts in an isolated checkout/clean build directory and run `make test`.
4. Capture that the target rebuilt the application and then ran the PTY smoke test.
5. Check status to ensure generated artifacts remain ignored and no tracked source was changed by build/test.
6. Run the normal smoke test after each debug/error-path change.

Acceptance: a clean normal build exits zero, the smoke test prints its PASS result, and the compiler emits no warnings under the approved warning policy.

## 4. Module-by-module failure and cleanup checklist

| Module/state | Resources or buffers | Failure points to inspect | Expected caller-visible result | Cleanup / evidence |
|---|---|---|---|---|
| `main.c` (present) | `struct sigaction`; process-global `interrupted`; UI lifecycle | `sigemptyset`, `sigaction`, `ui_init`, `ui_run`, `ui_shutdown` statuses | Nonzero process status on startup/runtime failure; SIGINT status remains intentional; reusable UI never exits process | Check signal setup return values. If UI init fails after partial curses setup, UI owns its cleanup. If init succeeds, main always reaches shutdown before reporting/returning. Review with GDB and a PTY signal/quit smoke. |
| `ui_init` (present) | ncurses global terminal state; locale state | `setlocale`, `initscr`, `cbreak`, `noecho`, `keypad`, optional `curs_set` | `0`/error status with enough local classification for main to report after cleanup | Inject or wrap each post-`initscr` setup failure if practical; prove `endwin` occurs once and partial initialization is safe. Document why `curs_set` is optional. |
| `ui_run`/render (present) | stack arrays `text[4096]`, `command[64]`, status buffer; ncurses screen | `getch`, `erase`, `mvprintw`, `mvaddch`, `move`, `refresh`, resize path | Recoverable no-input event vs terminal/render failure must be distinguishable; fatal status reaches main | Inspect every return and classify. Test normal `:q`, SIGINT, resize, too-small terminal and one simulated curses error. Keep terminal restored on every exit. No allocation test applies. |
| Input/edit buffer helpers (present, static in `ui.c`) | Fixed arrays and explicit `length`/`capacity` invariants | insertion at full capacity, backspace at zero, cursor at start/end, newline boundaries | No write when full or invalid; document state remains valid | Add boundary tests or extract a small pure buffer helper only if test coverage otherwise cannot reach limits. Assert NUL and `cursor <= length < capacity` invariants after edits. |
| P2 renderer/input/client (planned, no files yet) | Terminal state, input events, view/status buffers; exact resources depend on approved split | Terminal init/draw/input failures, resize, disconnect once IPC exists | Module status returns to client/application; user messages stay in UI | Review each owner’s acquisition order and status path; mock TUI tests should not depend on Rope. Do not claim current file paths exist. |
| P3 Rope (planned, no files yet) | Rope object, nodes/chunks, temporary split/concat/replace nodes, extraction buffer | Each allocation ordinal, overflow, invalid ranges, empty input, failed multi-allocation operation | Allocation/range errors reach caller; failed mutation leaves original Rope valid and unchanged | Run deterministic fail-at-N tests for every allocation site once Rope exists; destroy partially initialized structures; compare flattened text and node invariants after each injected failure; run ASan/UBSan. Use module-local test seam only if needed, not a global allocator framework. |
| Future IPC/session/storage (not present) | socket descriptors, buffers, client/session state, files | short/failed read/write, EINTR, EOF, accept/connect, bind/listen, close, file flush/close, partial object creation | Protocol/system/I/O failure reaches caller with meaningful category | Not a P1.2 code target. Carry approved ownership and cleanup rules forward; test when those modules are implemented. |

For every actual failure path, record: operation, error/result, resources acquired before failure, cleanup calls, whether state is unchanged, caller response, and evidence source (test output or reviewed code lines).

## 5. Allocation failure strategy

Current `src/main.c`/`src/ui.c` have no heap allocation, so the applicable evidence is “no allocation sites in these modules” plus fixed-buffer bounds and terminal setup cleanup. Do not add a fake allocation or global allocation wrapper.

When P3 introduces allocation, first review whether its operation can fail atomically using normal control-flow inspection. Add controlled fail-at-N tests local to the Rope test seam if allocation paths cannot be deterministically reached otherwise. For each possible allocation failure, test that:

- all temporary allocations are freed;
- the original Rope remains destroyable and has unchanged flattened bytes after a failed mutation;
- output pointers/lengths are set to a documented safe state;
- the caller receives a nonzero/typed failure;
- sanitizer output is clean.

A system-call mock is appropriate only for operations whose errors cannot be reached reliably with PTY/socket fixtures; keep mocks narrow and test-only.

## 6. Length and bounds verification

For the existing TUI:

- Exercise document insertion below capacity and at capacity; confirm no write beyond `MAX_TEXT`.
- Exercise command input at 63 bytes and attempt one more byte; confirm NUL remains at index `command_length`.
- Backspace at an empty command/document start; move left/right at boundaries; insert/backspace around newlines.
- Check every `memmove` source/destination/count uses current `length` and includes exactly the terminator where appropriate.
- Run sanitizer build after each boundary suite.

For the future Rope API:

- Use pointer+explicit length inputs and output lengths; test zero length, max/near-max length, ranges at `0`/document length, reversed/out-of-range ranges, and arithmetic overflow before allocation.
- Use half-open `[start,end)` ranges and validate UTF-8 byte boundaries under the approved P0.2 policy.
- Keep capacity separate from current byte length; do not infer API length with `strlen`.
- Test embedded NUL according to the owner-approved text policy rather than assuming C-string semantics.

## 7. TUI/logging verification

1. Run the application in a real terminal and exercise startup, insert/normal/command modes, `:q`, resize, and a failure/status message.
2. Confirm all normal UI text remains in the ncurses display/status row and terminal state is restored after exit.
3. Inspect the implementation for debug writes to stdout/stderr from the active UI loop. Startup error diagnostics before ncurses and messages after `endwin` are acceptable.
4. If an opt-in log file is later added, run with the option and confirm the live TUI remains intact while the file receives the diagnostic. Verify one documented owner closes that file.
5. In a PTY capture, search for recognizable raw debug log lines separate from ANSI ncurses output. Improve the smoke harness to print the child output on failure so stderr/terminal failures are diagnosable.

Acceptance: no debug message appears in or overwrites the active rendered screen; debug output is off by default; any enabled runtime logging has a destination outside the terminal stream.

## 8. GDB manual instructions

With the debug binary built:

```sh
make debug
gdb --args ./build/debug/clementine
```

At the GDB prompt:

```text
(gdb) break main
(gdb) run
(gdb) next
(gdb) step
(gdb) print interrupted
(gdb) continue
```

For a crash or failed assertion, use:

```text
(gdb) backtrace
(gdb) backtrace full
(gdb) frame 0
(gdb) info locals
```

Set a source breakpoint such as `break ui_init` before `run` to inspect initialization cleanup. Quit with `quit`. If the TUI is active, use the terminal assigned to GDB and exit the editor normally when possible so `endwin` runs.

Acceptance: debug binary contains symbols, GDB starts it, source breakpoint is hit, locals/backtrace can be inspected, and an intentional test failure/crash can be investigated without losing the terminal session.

## 9. AddressSanitizer / UndefinedBehaviorSanitizer instructions

This environment uses GCC 11.4.0 and provides `libasan.so`; an ASan+UBSan executable compiled successfully in an isolated develop archive with the missing build inputs supplied. The sanitizer run should use both compile and link flags:

```text
-g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer
```

After separate build artifacts and test targets are implemented:

```sh
make sanitize
make test-sanitize
```

Capture full stderr/PTY output on failure; do not reduce verification to “target exists”. ASan/UBSan can only find paths exercised by tests. Run the allocation failure suite and bounds suite under sanitizer. Do not claim the old `develop` default sanitizer target works as configured; its compile currently fails before sanitizer instrumentation because of the build baseline issue.

## 10. Manual owner checklist

- [ ] Confirm the P1.1 build baseline is integrated/selected before running clean commands.
- [ ] Inspect `git status --short` and existing ignored `build/` files before cleaning.
- [ ] Run a clean build and `make test`; read compiler output, not just the exit code.
- [ ] Launch the editor and verify mode/status, normal exit, SIGINT exit, and terminal restoration.
- [ ] Fill document and command buffers to capacity; inspect boundaries and no-overflow behavior.
- [ ] Trigger or review partial terminal initialization failures and verify cleanup occurs once.
- [ ] Inspect all public headers and confirm every pointer/resource lifetime is documented.
- [ ] Inspect the active TUI for runtime debug output; inspect the configured log file if optional logging exists.
- [ ] Build debug mode, break in `main`/`ui_init`, inspect locals and a backtrace in GDB.
- [ ] Build sanitizer mode and run its actual smoke/bounds/allocation test executable.
- [ ] For Rope, fail each allocation point and verify returned error, unchanged/destroyable state, no leak, and sanitizer-clean output.
- [ ] Review P2/P3 header agreement and ownership before authorizing separate owners.

## 11. Acceptance record template

For each check, record command, base commit, compiler version, exit status, concise output, artifact path, and result (`Passed`, `Failed`, or `Not Run`). Record reviewed failure paths separately from tests that actually ran. A documented source review is not an allocation-failure test, and a successful sanitizer compilation is not proof that sanitizer-instrumented paths were exercised.
