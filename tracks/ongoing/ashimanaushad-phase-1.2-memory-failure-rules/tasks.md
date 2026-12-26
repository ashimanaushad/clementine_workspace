# P1.2 Task Checklist

Implementation was completed on `codex/phase-1.2-memory-failure-rules`, based on `origin/develop` at `eebb598`. This checklist records the implementation and verification evidence; it does not imply commit or push approval.

## Preconditions

- [x] **P1.2-PRE-01 — Select the implementation base**
  - **Objective:** Resolve that local `develop` is one commit behind the P1.1 build branch and currently fails a default clean build here.
  - **Existing files:** Application `Makefile`, `src/main.c`; P1.1 commit `27ccef4`.
  - **Implementation details:** Use the normal branch review to decide which exact P1.1 build fixes are on the approved P1.2 base. Do not merge, reset, or rebase as part of P1.2 planning.
  - **Dependencies:** Owner branch decision / normal P1.1 integration.
  - **Verification:** Record base commit and run build in an isolated or confirmed-clean environment.
  - **Acceptance:** P1.2 work begins on an agreed base whose normal clean build can compile.

## P1.2 implementation tasks

- [x] **P1.2-T01 — Freeze the ownership, bounds, and failure contract**
  - **Objective:** Agree how every public API documents ownership, pointer retention, lifetime, mutability, length, capacity, and failure behavior.
  - **Existing files:** `include/ui.h`, `DECISIONS.md`, `docs/C_STYLE.md`; this track’s `api-ownership.md`.
  - **Implementation details:** Keep borrowed inputs as the default; require explicit lengths for byte payloads; define whether mutation failure leaves the object unchanged; document caller cleanup for returned buffers. Separate present UI API from future P2/P3 interface proposals.
  - **Dependencies:** P1.2-PRE-01; P2/P3 header drafts at the API gate.
  - **Verification:** Reviewed `include/ui.h`, `DECISIONS.md`, and the ownership inventory; current UI exchanges no heap pointers and terminal state has one module owner.
  - **Acceptance:** No public pointer or resource has ambiguous owner, lifetime, retention, or cleanup responsibility.

- [x] **P1.2-T02 — Decide the smallest error convention**
  - **Objective:** Make errors actionable without a needless global abstraction.
  - **Existing files:** `DECISIONS.md`, `include/ui.h`, `src/main.c`; future P2/P3 header drafts.
  - **Implementation details:** Preserve `0/-1` plus `NULL` if callers only need success/failure; use module-local statuses when useful. Add a narrow shared result header only if multiple APIs need the same categories. Keep error formatting/process status in the caller/entry point.
  - **Dependencies:** P1.2-T01.
  - **Verification:** UI errors return through `UiResult`; `main` reports after shutdown. Source scan found no reusable-module `exit()` or logging calls.
  - **Acceptance:** Every real failure has a documented status path and the process entry point owns termination decisions.

- [x] **P1.2-T03 — Complete UI and entry-point error propagation**
  - **Objective:** Return relevant current failures and restore ncurses state on every exit path.
  - **Existing files:** `src/main.c`, `src/ui.c`, `include/ui.h`.
  - **Implementation details:** Check `sigemptyset`; retain `sigaction` handling; check/classify `setlocale` and ncurses operations; decide fatal versus optional operations; make the event loop return status where needed; centralize partial initialization and shutdown cleanup; report runtime errors after screen restoration.
  - **Dependencies:** P1.2-T02 and owner decisions on UI failures.
  - **Verification:** Normal quit smoke and PTY SIGINT check passed. Setup and render return paths were reviewed; no artificial ncurses failure seam was added.
  - **Acceptance:** No ignored failure can leave the terminal unrestored or disappear from the caller without a documented reason.

- [x] **P1.2-T04 — Enforce bounded data and safe size arithmetic**
  - **Objective:** Make actual and agreed byte APIs explicit about length/capacity and safe arithmetic.
  - **Existing files:** `src/ui.c`, `include/ui.h`, `DECISIONS.md`; future P3 `rope.h` contract only.
  - **Implementation details:** Preserve current fixed-buffer guards; specify pointer-plus-length inputs, output lengths, UTF-8 boundaries, NUL policy, and maximums for future APIs; guard addition/multiplication before allocation; never infer public payload length with `strlen`.
  - **Dependencies:** P1.2-T01.
  - **Verification:** PTY smoke sends more than document and command capacities; normal and sanitizer runs passed. Rope ranges remain a P3 test because Rope is not implemented.
  - **Acceptance:** Every buffer has an authoritative length and capacity; invalid/overflowing requests fail before memory access or mutation.

- [x] **P1.2-T05 — Separate normal, debug, and sanitizer artifacts**
  - **Objective:** Build debug and sanitizer variants reproducibly without replacing the normal binary.
  - **Existing files:** Application `Makefile`, `docs/C_STYLE.md`.
  - **Implementation details:** Keep C11 and warning flags on all variants; compile and link with `-g -O0` for debug and `-g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer` for sanitizer; use distinct paths such as `build/debug/clementine` and `build/sanitize/clementine`; expose test targets that execute each binary. Retain direct ncurses linking or another verified mechanism that works in the environment.
  - **Dependencies:** P1.2-PRE-01.
  - **Verification:** All three variants built and passed smoke from an isolated `/tmp` build directory with warnings as errors.
  - **Acceptance:** Normal/debug/sanitizer outputs are distinct; all variants compile with the agreed warning policy.

- [x] **P1.2-T06 — Document GDB and sanitizer use**
  - **Objective:** Give the owner exact working steps for breakpoints, locals, backtraces, crashes, and instrumented tests.
  - **Existing files:** `docs/C_STYLE.md`; testing plan here.
  - **Implementation details:** Fix malformed Markdown fences; document actual binary paths and make targets; include GDB `break`, `run`, `next`, `step`, `continue`, `backtrace full`, `frame`, and `info locals`; explain that sanitizers only cover executed tests.
  - **Dependencies:** P1.2-T05.
  - **Verification:** GDB batch symbol/breakpoint check passed; ASan/UBSan smoke target passed.
  - **Acceptance:** A fresh project contributor can run the documented debug and sanitizer workflows without guessing paths.

- [x] **P1.2-T07 — Review module failure/cleanup paths**
  - **Objective:** Show how each current module handles partial setup and how future allocated modules will prove cleanup.
  - **Existing files:** `src/main.c`, `src/ui.c`, `docs/FAILURE_PATH_REVIEW.md`; future module reviews when those modules exist.
  - **Implementation details:** For each operation record acquired resources, failure behavior, cleanup order, state guarantee, and caller result. State explicitly that the current TUI has no allocation sites. Do not add global allocation hooks. For Rope, design fail-at-N tests alongside its actual allocation code.
  - **Dependencies:** P1.2-T03 and P1.2-T04.
  - **Verification:** Current UI has no allocations; setup, input, render, shutdown, and SIGINT cleanup were reviewed/tested. Future Rope allocation tests remain assigned to P3.
  - **Acceptance:** All current partial-init and cleanup paths have evidence; future Rope allocation tests have a concrete owner and test design.

- [x] **P1.2-T08 — Verify debug logging stays outside ncurses**
  - **Objective:** Keep TUI rendering free of diagnostic output.
  - **Existing files:** `src/main.c`, `src/ui.c`, `docs/C_STYLE.md`, `tests/smoke_test.py`.
  - **Implementation details:** Preserve no logger unless there is a real call site; debug logging is off by default. Startup stderr is allowed before TUI initialization. If runtime debug logging is needed, use an explicit file destination with documented ownership; keep user messages in the TUI.
  - **Dependencies:** P1.2-T03 and P1.2-T06.
  - **Verification:** Source scan found stderr diagnostics only in `main`; those execute before UI init or after UI shutdown. No runtime logger exists.
  - **Acceptance:** No debug text is written into or over the active TUI; any opt-in runtime log uses a separate destination.

- [x] **P1.2-T09 — Improve failure-path and smoke evidence**
  - **Objective:** Make the existing smoke test diagnostic and add only focused cases that current modules can support.
  - **Existing files:** `tests/smoke_test.py`; optionally one focused test source if justified.
  - **Implementation details:** Print child PTY output when the child exits unexpectedly; keep startup/`:q` smoke; add current buffer/UI lifecycle tests where they can be isolated. Do not create an allocation test for current no-heap UI.
  - **Dependencies:** P1.2-T03, P1.2-T04, P1.2-T05.
  - **Verification:** Normal, debug, and sanitizer smoke tests passed; failure output is now shown by the PTY harness.
  - **Acceptance:** Failure evidence is visible and tests exercise each changed path; no claim is based only on successful compilation.

- [x] **P1.2-T10 — Publish API agreement and release P2/P3 boundaries**
  - **Objective:** Let separate P2 and P3 owners work from stable, reviewed interfaces.
  - **Existing files:** `include/ui.h`, accepted P3 `include/rope.h` proposal, `DECISIONS.md`, tracker/workspace interface notes.
  - **Implementation details:** Freeze lifecycle/status, ownership, exact byte lengths, NUL/UTF-8/range rules, error result, mutation atomicity, build commands, and shared-header owner. Keep P2 mock renderer and P3 Rope files assigned to separate owners; one integrator controls shared headers/Makefile.
  - **Dependencies:** P1.2-T01 through T08; P3 API design review.
  - **Verification:** UI lifecycle/status is in `include/ui.h`; planned Rope signatures in `DECISIONS.md` now include explicit byte lengths and output length. P3 implementation remains out of scope.
  - **Acceptance:** No dependent P2/P3 implementation begins with ambiguous ownership or error behavior; ownership of each shared file is singular.

- [x] **P1.2-T11 — Final clean rebuild and acceptance review**
  - **Objective:** Produce objective evidence for every Phase 1.2 criterion.
  - **Existing files:** Makefile, smoke tests, public headers, updated failure/build docs.
  - **Implementation details:** Run from a clean isolated/approved build directory; check warning output; execute smoke and failure/bounds tests; inspect TUI diagnostics; follow GDB and sanitizer instructions; record compiler and exact commands.
  - **Dependencies:** P1.2-T05 through T10.
  - **Verification:** Isolated normal/debug/ASan+UBSan builds, buffer-limit smoke, SIGINT cleanup, and GDB symbol check passed. Independent owner review is pending.
  - **Acceptance:** Clean isolated build, smoke, warnings, API contracts, current failure/cleanup, lengths, logging, debug, GDB, and supported sanitizer criteria have evidence. No allocation-failure test applies to the current no-heap modules.

## API release gate

Do not release P2/P3 to separate owners until T01/T02 and the interface portions of T04/T10 are accepted. P2 may build the mock renderer without Rope once UI lifecycle/input contracts are stable. P3 may implement Rope once explicit length, ownership, range, error, and failure-atomicity contracts are stable. Keep shared headers and Makefile with one central owner during parallel work.
