# P1.2 Reconnaissance

**Date:** 2026-12-26 (Asia/Kolkata)
**Application baseline:** `/home/user/clementine`, `develop` / `origin/develop`, `eebb59814be57f60185a638679982b5aea426a4c`

## 1. Requirement sources and authority

The owner-supplied task is the detailed working scope. The workspace `ROADMAP.md` has the only local Phase 1.2 feature section (P1.2 memory/failure rules and P1.2.a–c); `ROADMAP_TRACKER.md` has one P1.2 row. The application repository has no P1.2-specific feature document. No conflicting local P1.2 wording or existing track was found.

Relevant project sources inspected:

- Workspace: `AGENTS.md`, `README.md`, `index.md`, `ROADMAP.md`, `ROADMAP_TRACKER.md`, `AI_AGENT_GUIDE.md`, `standards/git-workflow.md`, and `environments/development-environment.md`.
- Application at `develop`: `README.md`, `DECISIONS.md`, `Makefile`, `docs/C_STYLE.md`, `docs/FAILURE_PATH_REVIEW.md`, `include/ui.h`, `src/main.c`, `src/ui.c`, and `tests/smoke_test.py`.

The application README describes a future collaborative editor. The source tree on `develop` is still a two-file mock TUI, not the planned Rope/session/IPC implementation. The tracker’s P1.2 status remains `Not Started` / `Not Run`; its older source-free baseline and score summary were corrected to agree with its P1.1 row and the recorded feature-branch evidence. A link to this planning track was added without changing P1.2 implementation status.

## 2. Repository and branch state

| Check | Finding |
|---|---|
| Application path / top-level | `/home/user/clementine` |
| Remote | `origin` → `https://github.com/ashimanaushad/clementine.git` |
| Current checkout | `feature/phase-1.1-build-conventions`, tracking its origin ref, clean |
| Local `develop` / `origin/develop` | Both exist at `eebb59814be57f60185a638679982b5aea426a4c`; `develop...origin/develop` is `0 0` |
| `develop` worktree | No staged, modified, or untracked application files reported; no merge, rebase, cherry-pick, or revert marker found |
| `develop` versus current feature | `develop...feature/phase-1.1-build-conventions` is `0 1`: current P1.1 branch is exactly one commit ahead |
| Main baseline | `origin/main` is an ancestor of `develop` |
| Existing build artifact | `/home/user/clementine/build/clementine` exists; it was left untouched |

These are local refs. No fetch or remote mutation was performed.

## 3. History and UI integration

The relevant history is linear after the main baseline. It contains the C/build convention commit `42d6ebe`, the TUI implementation sequence `c48a267`, `4c8ae7c`, `ae9e74d`, `0bd6e0a`, `3696e00`, `136ddf9`, and `2a70015`, followed by TUI/failure documentation and fixes (`1140bfc`, `6812899`, `db4e677`, `fcf38b6`, `8e8e5bc`, `10b76a6`, `eebb598`). The UI commits add the initial ncurses shell, Normal/Insert/Command behavior, fixed-buffer mock editing, cursor/navigation, resize/status work, a PTY smoke test, and a failure-path review.

There is no branch named `person2-ui`. The actual `origin/person2-tui` ref points to the same commit as `develop`. No person2 TUI merge commit exists; its changes are already part of the direct history. The one merge commit reachable in `develop` is the earlier `f7a700e` main baseline merge, not a second UI integration. No merge was repeated or branch history changed.

The current feature branch's only ahead commit is `27ccef4` (“P1.1: harden C11 build and document conventions”), authored 2026-12-26. It changes `Makefile`, `docs/C_STYLE.md`, `include/ui.h`, and `src/main.c`; it is not in `develop`. Its relevant build changes are `-D_POSIX_C_SOURCE=200809L`, direct `-lncursesw`, header dependencies, and `-Werror`. Its isolated `make clean && make test` passed. This evidence does not make that commit part of the P1.2 target baseline.

## 4. Files and current modules

`git ls-tree -r develop` shows `.gitignore`, `DECISIONS.md`, `Makefile`, `README.md`, `docs/C_STYLE.md`, `docs/FAILURE_PATH_REVIEW.md`, `include/ui.h`, `src/main.c`, `src/ui.c`, and `tests/smoke_test.py`. There are no Rope, engine, client/server, IPC, session, storage, allocator, or shared error source/header files.

| Existing area | Evidence and present state | P1.2 classification |
|---|---|---|
| Process entry point | `src/main.c`: SIGINT handler, `sigaction`, UI initialization/run/shutdown, process exit status | Partially compliant; `sigaction` checked, `sigemptyset` unchecked, UI errors generic, no cleanup label needed today but future runtime status must still reach cleanup |
| TUI public API | `include/ui.h:4-20`: `ui_init`, `ui_shutdown`, `ui_run`; only `ui_init` documents an integer failure | Partially compliant; no pointer arguments/returns; lifecycle and error contracts incomplete |
| TUI implementation | `src/ui.c`: ncurses setup, local fixed text/command/status arrays, renderer and mock editing in one module | Partially compliant; no heap; some bounds are explicit; runtime curses errors are mostly ignored |
| Build | `Makefile`: direct single-source compile, `all`, `test`, `debug`, `sanitize`, `clean` | Debug/sanitizer targets exist but baseline build is broken here; variants clean and reuse `build/clementine` |
| Smoke test | `tests/smoke_test.py`: start PTY, find welcome text, send `:q`, require exit 0 | Existing narrow smoke coverage; not an allocation, bounds, logging, or systematic failure-path test |
| C/error conventions | `docs/C_STYLE.md`, `DECISIONS.md` | Partially documented; `0/-1`, `NULL`, no reusable `exit()` are stated, but no common error type or API ownership table exists |
| Failure review | `docs/FAILURE_PATH_REVIEW.md` | Useful initial UI review, but predates or omits checks for `setlocale`, `sigemptyset`, most draw calls, and full API return propagation |
| Rope / P2 future modules | Roadmap/decisions only; no corresponding application files | Not implemented; define contracts before owners start those modules |

## 5. P1.2 requirement assessment

| Requirement | Develop state | Assessment |
|---|---|---|
| P1.2 overall: ownership for every public function | UI header has three public functions, no pointers, short comments only | Partially compliant; document lifecycle and errors now; document pointer ownership for new APIs before implementation |
| Check allocations | No `malloc`, `calloc`, `realloc`, or `free` in C application sources | Already not applicable to current TUI; the future Rope must review allocation and partial initialization |
| Check system calls / library operations | `sigaction` checked; `sigemptyset` and most curses draw/input/shutdown returns are ignored | Needs correction and explicit classification; no file/socket calls exist yet |
| Length-bounded data | Fixed buffers and internal `length` are used, but public draft Rope input lacks lengths | Partially compliant in current mock TUI; future API needs explicit lengths/capacities |
| Return errors to callers; no reusable `exit()` | No C `exit()`; `ui_init` returns `-1`; `ui_run` and `ui_shutdown` return `void`; `main` exits normally | Partially compliant; runtime errors cannot be propagated through current API |
| Keep debug off rendered TUI | No direct debug logging in `ui.c`; startup failures use stderr before TUI starts | Compliant in current code by absence, but policy and automated evidence should be documented |
| P1.2.a shared result/error definitions | Existing convention is `0/-1` and pointer `NULL`; no multiple existing module APIs need a shared representation | No shared definition needed on current evidence; decision gate for P2/P3 headers |
| P1.2.b debug build + GDB/ASan docs | Make targets and partial documentation exist | Partially compliant; debug docs contain malformed fences; target baseline does not build, variant targets share/clean normal output |
| P1.2.c allocation failure + cleanup review | UI failure review exists; UI has no heap allocations | Partially applicable; review present but incomplete for runtime errors; future Rope requires deterministic allocation-failure coverage |
| Required clean build/smoke/warnings/API ownership | Develop default clean build fails; target feature branch smoke passes in isolated archive | Not met on `develop`; do not claim P1.2 verification complete |

## 6. Ownership and object lifetimes in current C

There is no public pointer-taking or pointer-returning API today. `ui_init` establishes ncurses global terminal state, which the UI module manages; `ui_shutdown` ends that state. `ui_run` owns fixed-size stack arrays for the mock document, command line, and status message for the duration of the call. No pointers are retained after a helper returns and no heap ownership crosses a function boundary.

See [api-ownership.md](api-ownership.md) for the actual function-level inventory and the separately labeled future Rope contract review.

## 7. Allocation, system-call, cleanup, and error findings

### Allocation

Searches of C sources on `develop` found no heap allocation/free calls. The existing failure-path review correctly says allocation-failure tests are not applicable to the current UI. Do not add an allocator framework just to test nonexistent allocations. Future Rope allocation paths are materially different and need per-allocation cleanup/atomicity review.

### POSIX and terminal operations

- `src/main.c:17`: `sigemptyset` return is ignored. `src/main.c:20` checks `sigaction` for `-1`.
- `src/ui.c:197`: `setlocale` return is ignored.
- `src/ui.c:199-215`: `initscr`, `cbreak`, `noecho`, and `keypad` are checked; after post-`initscr` setup failures, `endwin` is called, but its result is ignored.
- `src/ui.c:219-221`: `curs_set` failure is intentionally treated as optional.
- `src/ui.c:229`: `endwin` result is not propagated; `ui_shutdown` returns `void`.
- `src/ui.c:40, 259-260, 286-335`: `getch` errors become `EVENT_NONE`; `erase`, `mvprintw`, `mvaddch`, `move`, `refresh`, and other drawing results are not comprehensively checked. Screen calls are ncurses operations, not ordinary stdout writes.
- No C `fopen`/file I/O, direct `read`/`write`, socket, poll/select, or close operations exist. Python test harness `os.read`/`os.write` are PTY test operations, not application module APIs.

The code often discards error detail. `main` emits a generic error on stderr before ncurses starts, which is compatible with screen separation but does not identify the failing operation or preserve a useful error code. The reusable UI module does not print errors or call `exit()`.

### Cleanup shape

`ui_init` manually repeats `endwin()` after three setup failure points. A single initialized-state cleanup path or a clear internal state flag would make partial-init behavior easier to audit. `main` calls shutdown after normal `ui_run`; an eventual fallible `ui_run` must return through a cleanup path before main reports/chooses process status. Cleanup functions should tolerate only documented states; do not assume repeated `endwin` is harmless without verifying the contract.

## 8. Length-bounded data

`src/ui.c` uses `MAX_TEXT` 4096 and `MAX_COMMAND` 64. The document has a `length` separate from its terminating NUL; inserts check `length < MAX_TEXT - 1`; command insertion checks `command_length < sizeof(command) - 1`; insert/backspace `memmove` lengths include the terminator. Rendering and line helpers scan the document with explicit `length`. `strcmp` is used only on the command buffer, maintained with a terminator; `snprintf` receives the destination size.

This is bounded for the current ASCII mock editor but is not a general byte-buffer API. The public architecture sketch in `DECISIONS.md` gives `rope_from_text(const char *)`, `rope_insert(..., const char *)`, and `rope_replace(..., const char *)` no input length; `rope_extract` returns `char *` without an output length. Those functions are not implemented. Before P3 implementation, make byte lengths explicit and define whether extracted output is additionally NUL-terminated. Keep `length` and `capacity` separate, guard size arithmetic before allocation, and document the project’s text/NUL/UTF-8 policy.

Current helper preconditions are internal: `offset_to_position` trusts `text`, `line`, `column` and a valid offset; other line helpers trust a non-null text pointer and valid consistent length. Those are not public APIs today, but should either be documented/asserted or made robust before extraction into a public module.

## 9. Error model

`DECISIONS.md` says integer functions return `0` on success and `-1` on error, pointer-returning functions use `NULL`, and ownership examples describe Rope behavior. These are plans, not implemented API evidence. They do not define categories, `errno` policy, invalid-state behavior, whether an operation can partially mutate before failing, or how error detail is returned.

For current UI/main, retain the small status convention unless a caller needs distinctions. `main` is the application boundary and may return a process exit code after modules return and clean up. Reusable modules must not terminate the process. Do not add a universal error header now: only one UI module currently returns a result, and its caller can handle success/failure without cross-module error categories. Re-evaluate after concrete P2 and P3 header drafts; module-local enums remain valid if errors differ.

## 10. Logging and TUI boundary

There are no debug `printf`/`fprintf`/`perror` calls in `src/ui.c`. `src/main.c` uses `fprintf(stderr, ...)` only on startup failures before `ui_init` succeeds. UI messages are written with ncurses to the screen/status row. There is no logging subsystem or runtime debug output.

Preserve this simple state for P1.2. Debug logging stays disabled by default. Do not route runtime diagnostics to stdout/stderr while ncurses owns the terminal. If implementation later needs runtime diagnostics, choose one explicit destination before enabling logs (prefer an opt-in log file); document its file-handle ownership and keep the TUI status line for user-facing messages. Avoid introducing a logger with no current call sites.

## 11. Build and test evidence

The develop Makefile invokes `gcc -std=c11 -Wall -Wextra -Wpedantic -Iinclude`, asks for ncurses flags with `pkg-config`, and defines `debug`/`sanitize` targets that clean and rebuild into the same `build/clementine` path. The docs name GDB and ASan/UBSan but contain malformed code fences around debug/sanitize instructions.

Environment observations: GCC/`cc` 11.4.0, GNU Make, Python 3, and GDB are available; `clang` and `pkg-config` are not found. GCC’s `libasan.so` is installed at `/usr/lib/gcc/x86_64-linux-gnu/11/libasan.so`.

All probes used temporary archives, not the application checkout:

1. `git archive develop` + default `make clean && make test`: failed before linking (exit 2). Under strict C11, `struct sigaction` is incomplete and `sigemptyset`/`sigaction` are undeclared because the build omits `_POSIX_C_SOURCE=200809L`; Make also reports `pkg-config: No such file or directory`, leaving ncurses link flags empty.
2. The same develop archive with temporary command-line overrides `CFLAGS='-std=c11 -Wall -Wextra -Wpedantic -Iinclude -D_POSIX_C_SOURCE=200809L'` and `NCURSES_LIBS=-lncursesw`: smoke test passed.
3. With those temporary overrides, `make sanitize` compiled and linked ASan+UBSan. One following smoke run exited 1, but the existing test hid the child PTY output. A separate diagnostic run and five consecutive repeat runs passed. Treat compiler/runtime support as present, but investigate/report child diagnostics if the sanitizer smoke test fails; do not describe that first unexplained failure as a deterministic code defect or as a clean pass.
4. `git archive feature/phase-1.1-build-conventions` + default `make clean && make test`: passed with the branch’s P1.1 Makefile.
5. The existing app checkout’s `build/clementine` was not rebuilt, deleted, or run.

The isolated `develop` results identify a P1.1 baseline integration prerequisite, not a reason to rewrite P1.2 scope. After P1.1 is integrated, repeat the documented build checks on the approved base.

## 12. P2/P3 dependency analysis

P2’s roadmap describes a TUI/client shell: terminal lifecycle, renderer, input events, resize, status/errors, then modal actions with mock text. It suggests renderer/input/client source files but states exact names follow repository conventions. Current `develop` combines those concerns in `src/ui.c`; no separate future files exist. P2 mock rendering is explicitly independent of Rope. P2 eventual integration with real editing is later (P5 after P4/P3).

P3’s roadmap describes an opaque Rope API, byte/range policy, create/from-text/destroy/length/insert/delete/replace/copy-or-extract, failure-atomic mutation, tests, randomized reference comparisons, and sanitizers. `DECISIONS.md` approves UTF-8 byte offsets, half-open ranges, newline as a stored byte, and says Rope copies insert input and extract returns allocated memory, but no API is implemented and length arguments are missing from its sketch.

Before assigning separate P2/P3 implementation owners, hold an API agreement milestone that freezes:

- UI initialization/run/shutdown lifecycle, return/error behavior, and which module owns terminal resources;
- Rope input and output byte lengths, ownership/transfer, NULL/empty behavior, range validation, maximum size, and whether failed replace/insert leaves the Rope unchanged;
- the shared status convention (and a shared error header only if both APIs need the same caller-visible categories);
- the application-wide UTF-8 byte-boundary and text NUL policy;
- debug logging destination rules and build/test commands.

After that gate, P2 renderer/input work and P3 Rope implementation/tests can be owned separately because P2 mock data does not depend on Rope. Keep each shared header under one central owner and have one integrator review both interfaces and the Makefile. Do not assign two owners to `ui.h`, a common result header, or Makefile at the same time. P4 engine and P6 protocol/transport must later inherit the approved length/error/ownership contracts; they do not exist in the current implementation.

## 13. Risks and open design decisions

1. **Branch prerequisite:** P1.1 build work is one commit ahead of `develop`. Decide which reviewed base P1.2 will target before implementation; do not silently treat feature-branch changes as develop.
2. **Error detail:** decide whether `int 0/-1` is enough for UI and Rope callers or whether a narrow shared category set is actually required after both headers are drafted.
3. **UI runtime failure policy:** decide which curses rendering/input failures terminate the UI and which are optional, and how the application gets an error after terminal restoration.
4. **Length contract:** specify text bytes, NUL policy, output lengths, limits, overflow handling, and UTF-8 boundary checks before P3.
5. **Diagnostics:** no debug logger is needed today. If future runtime logging is enabled, select a dedicated destination and test it with a live TUI.
6. **Failure injection:** current UI has no allocation paths. For the future Rope, use focused deterministic failure injection only if code review and normal tests cannot demonstrate allocation cleanup; avoid a project-wide allocator framework.
7. **ASan smoke reproducibility:** an initial sanitized PTY run failed without visible child diagnostics; six later diagnostic/repeat runs passed. Improve test failure reporting and retain exact run output in implementation verification.
8. **Debug output separation:** build artifacts should be separate for normal/debug/sanitizer variants so one target does not clean/replace another variant unexpectedly.

## 14. Final investigation status

- Application source modified: **No**.
- Application commit or push: **No**.
- Workspace docs created: this planning track and index link only; no commit or push.
- P1.2 implementation: **Not started**.
- Plan: **Awaiting owner review**.
