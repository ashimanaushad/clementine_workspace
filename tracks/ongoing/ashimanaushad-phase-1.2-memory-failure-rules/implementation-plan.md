# P1.2 Implementation Plan

> **Implementation result (2026-12-26):** Completed on `codex/phase-1.2-memory-failure-rules`, based on `origin/develop` at `eebb598`. Normal, debug, sanitizer, SIGINT cleanup, and GDB symbol checks passed. The application diff remains uncommitted for owner review. See [testing-plan.md](testing-plan.md) for evidence.

## 1. Feature overview

P1.2 makes module boundaries safe to use and review. Each public API must say who owns inputs and outputs, which memory can be retained, how lengths and capacities are enforced, how failures are reported, and who performs cleanup. This reduces leaks, double frees, dangling references, out-of-bounds access, and error paths that leave the editor or terminal in an unknown state.

The current TUI has no heap allocations, but it already has a public lifecycle and several ncurses failure points. The next TUI work (P2) and Rope work (P3) introduce broader APIs. Agreeing on status, ownership, byte lengths, mutation atomicity, and build/test conventions before their implementation allows separate owners to work against stable headers.

## 2. Current state and confirmed findings

- `develop` at `eebb598` contains `src/main.c`, `src/ui.c`, and `include/ui.h`; the UI is a single-file mock editor with fixed buffers.
- The public UI API has no pointer parameters/results. Its terminal lifecycle and status behavior are only partially documented.
- Current heap allocation count is zero. No C file/socket I/O or IPC operation is implemented.
- `sigaction` and four early ncurses setup operations are checked. `sigemptyset`, `setlocale`, shutdown, and most drawing/input calls are not propagated.
- Fixed text and command buffers track explicit lengths and use capacity checks. The future Rope sketch does not carry input/output lengths.
- There is no debug logger. Startup errors go to stderr before curses begins; user-facing status is rendered by ncurses.
- `Makefile` already has `debug` and ASan+UBSan `sanitize` targets, but `develop` does not clean-build here due missing POSIX feature macro and unavailable `pkg-config`; variant targets overwrite the normal executable.
- The only automated test is a PTY smoke test that checks startup and `:q`; it does not exercise errors, buffer limits, or allocation failure.
- `docs/FAILURE_PATH_REVIEW.md` records initial UI review but explicitly acknowledges unhandled runtime draw failures.

Full line-level evidence and branch comparison are in [reconnaissance.md](reconnaissance.md); actual ownership contracts are in [api-ownership.md](api-ownership.md).

## 3. Scope

### In scope

- Review/document existing public and internal pointer/lifetime contracts.
- Check every existing allocation (none found) and fallible POSIX/ncurses operation; propagate errors through reusable code and clean up partial state.
- Define length/capacity and overflow rules, including future public byte APIs needed before P3.
- Preserve a simple result convention; add a shared result/error definition only if the P2/P3 API agreement proves it is needed.
- Keep diagnostics away from the active ncurses stream.
- Make debug and sanitizer builds reproducible, distinguishable from normal artifacts, and documented with actual commands.
- Review current UI failure paths and establish how future allocated modules prove failure cleanup.
- Run the existing smoke test and clean build only after the base build issue is resolved.

### Out of scope

- New editor, Rope, IPC, session, file-saving, collaboration, or persistence features.
- A global allocator framework, broad error/logging abstraction, or unrelated source refactors.
- Implementing P2 or P3 inside P1.2. Their API contracts are agreed here; their own module implementations belong to their phases.
- Changing repository history, merging branches, or moving the P1.1 commit without the project’s normal review.

## 4. Recommended implementation architecture

### Ownership

Use borrowed inputs by default. A callee that needs data after return must copy it or state an explicit transfer. A pointer-returning function must say that the caller owns and frees the result, its exact length, and the lifetime. Opaque objects own their internals and are released by one matching destructor. No public function retains caller pointers unless its API explicitly documents the lifetime.

For mutable operations, document whether the callee mutates a borrowed object and whether failure leaves that object unchanged. The Rope API should copy text inputs and not retain the caller buffer. Callers own extracted buffers and free them.

### Lengths

Every byte sequence API takes a pointer and explicit byte length. Every writable buffer has a separate capacity. Outputs report the number of valid bytes. Keep null termination as an optional convenience for text consumers, not the source of the length contract. Validate `length + extra` and `count * element_size` before arithmetic/allocation. Do not use `strlen` to discover an API payload size.

Use the already approved UTF-8 byte-offset policy and half-open ranges. Before P3, decide whether text bytes may contain NUL and whether extract buffers are NUL-terminated. UTF-8 boundary checks belong at the edit/API boundary; a length parameter does not replace them.

### Error propagation

Keep the existing simple `0`/`-1` and pointer/`NULL` convention for current APIs unless callers need more. Module-local enums are suitable when one module needs to distinguish invalid range, resource failure, or terminal error. A shared header is justified only if multiple modules need the same result categories for caller decisions.

Reusable modules return failures and clean up what they acquired. The application entry point chooses process status, formats a startup/runtime message after the UI has restored the terminal, and returns. Never call `exit()` from the reusable UI/Rope modules. Preserve `errno` when returning a POSIX failure; do not claim an `errno` value for ncurses errors unless the library guarantees it.

### Cleanup

For a function acquiring several resources, initialize handles to safe empty values, acquire in order, then unwind in reverse order through one cleanup path. Each cleanup operation must be safe for the documented initialized state. Avoid both leaks and double cleanup. For a mutation that allocates multiple Rope nodes, either commit all new state only after all required allocations succeed or roll back to the original Rope before returning.

### Debugging and TUI

The current code needs no logger. Debug output remains disabled by default. Startup diagnostics before ncurses and diagnostics after `endwin` may use stderr; runtime messages intended for users belong in the TUI status line. If runtime debug logs are later required, use an explicit opt-in file destination and document who opens/closes the `FILE *`. Do not print runtime debug information into stdout/stderr while ncurses owns the terminal.

## 5. Shared result/error decision

**Recommendation:** do not add a shared global error header during current-code review. `ui_init` has a single caller in `main`, and no current second reusable module consumes its errors. The P3 names in `DECISIONS.md` are not implemented. At the API agreement, evaluate drafted P2 and P3 headers together. If both callers must branch on the same categories, define a small shared enum/type in a narrow result header and keep module-only codes local; otherwise keep the current integer convention and document it in both public headers.

Potential categories are not requirements by themselves. Only add categories proven necessary by current APIs (for example, invalid argument, allocation failure, terminal/system failure). Do not add protocol or file errors before those modules exist.

## 6. P1.2 API agreement milestone for P2/P3

Before owners implement P2/P3, one central API owner publishes reviewed headers/contracts covering:

1. UI/terminal lifecycle and error return path (`ui_init`, event loop, shutdown); terminal global state has one owner.
2. Rope opaque object lifecycle and ownership; insert/replace copy borrowed input bytes; extract output is caller-owned; exact output lengths.
3. Byte length, UTF-8 boundary, NUL, empty-input, maximum-size, and range policies.
4. Failure atomicity and cleanup on partial object construction or edit.
5. Result/error representation and which layer formats messages.
6. Debug destination and build/test commands.

Then P2’s mock shell and P3’s isolated Rope work may proceed under separate owners. Keep ownership of shared headers and Makefile with one central owner; give each module implementation files to one owner and have a single integrator reconcile API/build changes. P2 mock rendering can proceed without Rope; later real editing integration must wait for the engine/Rope boundary.

## 7. File-by-file change plan

These are proposed future application changes. No application files changed during reconnaissance.

| File | Current responsibility | Proposed change | Reason | Risk |
|---|---|---|---|---|
| `include/ui.h` | Declares `ui_init`, `ui_shutdown`, `ui_run` | Document terminal state ownership, initialization precondition, all statuses; change `ui_run` (and, if needed, shutdown) to return a status if runtime failure must reach main | Public lifecycle/error contract | Signature change affects only `main` today, but future P2 consumers must agree |
| `src/ui.c` | ncurses lifecycle, fixed buffers, renderer, modal mock loop | Check/classify fallible ncurses calls; report errors; funnel partial init and runtime exit through cleanup; preserve fixed length/capacity invariants | Current ignored failures and void loop prevent propagation | Curses calls have differing error semantics; avoid treating optional cursor visibility as fatal without a decision |
| `src/main.c` | Signal setup and process entry point | Check `sigemptyset`; retain `sigaction` check; handle UI status and always restore terminal before reporting/returning | Close missing error check and keep process decision at boundary | Error formatting after TUI exit must not lose useful cause |
| `Makefile` | Normal, test, debug, sanitizer, clean targets | First use the reviewed P1.1 baseline; keep `debug` and `asan` outputs separate from normal output; ensure flags reach compile and link; avoid cleaning normal build as a side effect | Develop baseline is broken here; modes currently reuse target | Make dependency/variant rules can become overcomplicated; keep explicit small targets |
| `docs/C_STYLE.md` | C/build/error/logging conventions | Correct code fences; document ownership and length rules, status behavior, exact debug/ASan/GDB commands and TUI logging rule | Current doc has malformed fences and no function-level ownership convention | Keep it concise and consistent with headers |
| `docs/FAILURE_PATH_REVIEW.md` | Existing TUI failure review | Update to list checked/unchecked operations, partial init, expected errors, cleanup, and tests actually run | Current review is incomplete and must distinguish review evidence from tests | Avoid claiming allocation testing for a no-allocation module |
| `DECISIONS.md` | Architecture and API sketches | Update only the accepted API contract: byte lengths, output length, ownership/lifetime, failure atomicity and shared-error decision | Existing Rope sketch lacks lengths and detailed error behavior | Do not freeze guessed Rope signatures before P3 owner review |
| `tests/smoke_test.py` | PTY startup and `:q` smoke | Improve failure output to include child PTY diagnostics; keep smoke behavior, optionally assert no diagnostic stream corruption | Sanitized child failure was opaque; TUI boundary needs visible evidence | PTY ANSI output complicates naive text assertions |
| `tests/` (new focused test file only if justified) | Existing single smoke test | Add focused UI/API failure tests; add allocation-failure tests alongside actual allocated module, not for current UI | Verify newly introduced paths at the right layer | Avoid broad test harness/framework before modules need it |
| `include/rope.h`, `src/rope.c`, `tests/rope_test.c` | Not present; planned P3 files | **Do not create in P1.2.** P3 owner implements after API agreement with explicit lengths/ownership/error guarantees | P3 work is dependent implementation, not P1.2 | Premature stub files could be mistaken for completed P3 APIs |

`README.md` in the application repository and unrelated P2/P3 source do not need P1.2 edits. Workspace planning documents are maintained in this track.

## 8. Ordered implementation tasks

See [tasks.md](tasks.md) for the detailed checklist. The dependency order is:

1. Resolve the P1.1 base build prerequisite and record the exact implementation branch/base.
2. Agree the ownership, length, lifecycle, error, and failure-atomicity rules against actual P2/P3 API drafts.
3. Document the actual UI API and fix error propagation/cleanup in UI and entry point.
4. Apply length/overflow rules to existing and agreed public interfaces; do not build nonexistent Rope internals here.
5. Establish separate, working debug/ASan build outputs and correct instructions.
6. Review module failure/cleanup paths and add focused verification (allocation-failure evidence with the first module that actually allocates).
7. Run clean build, smoke, warnings, TUI/logging checks, GDB, and sanitizer checks; update evidence/docs.
8. Freeze/announce APIs, then release P2/P3 owners through the API agreement gate.

## 9. Acceptance criteria

P1.2 can be called implemented only when all applicable criteria in [testing-plan.md](testing-plan.md) have evidence. In particular:

- Clean normal build and smoke test pass from no build artifacts on the approved base.
- Warning flags are active and warnings are fixed or specifically justified.
- Every public function documents pointer ownership/lifetime or explicitly states that no pointers are exchanged and documents resource lifecycle.
- Fallible operations return meaningful failure to their caller; reusable modules do not terminate the process.
- Every allocated object/buffer has one owner, lengths/capacities are explicit, overflow/bounds are handled, and cleanup is safe after partial initialization.
- Current UI’s no-heap status is stated accurately; future allocated modules have controlled allocation-failure verification.
- No debug output is written into active TUI rendering.
- Normal, debug, and sanitizer configurations are reproducible without clobbering one another; GDB instructions work; ASan works on the supported GCC environment.
- P2/P3 API agreement is recorded before parallel implementation begins.

## 10. Open decisions

- Which reviewed base should P1.2 use after P1.1’s one-commit build fix is integrated?
- Does P2/P3 actually require shared error categories, or is `0/-1` plus module-local status sufficient?
- Which runtime ncurses failures are fatal and which are recoverable/optional?
- Should `ui_shutdown` itself report failure, and what process status should main choose if shutdown fails after another error?
- What are the exact P3 text bytes, NUL, output termination, maximum length, and allocation-failure atomicity rules?
- What focused failure injection is justified once P3 allocates?
- What test harness/environment explains the first unexplained sanitized PTY failure?

These decisions should be resolved at the relevant API gate; they are not permission to broaden P1.2.
