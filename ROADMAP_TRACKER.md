# Clementine Roadmap Tracker

> **2026-12-31:** The owner selected Rust. The application migration is prepared on `refactor/rust-migration`; see [migration evidence](tracks/ongoing/rust-migration/README.md). The historical scores below have not been recalculated or approved for the Rust port.

Initial baseline date: 2026-12-23. The original source audit was application repository `/home/user/clementine`, branch `main`, commit `52bf9cf`; that was the pre-implementation baseline. The current tracked score is **8 implemented / 100 and 6 verified / 100** according to the rows below. P1.1 evidence is on `feature/phase-1.1-build-conventions`; P1.2 is implemented and verified on `codex/phase-1.2-memory-failure-rules`, based on `origin/develop`. P0.2 still awaits module-owner sign-off.

Status: `Not Started | In Progress | Blocked | Implemented | Verified | Completed`. Verification status is separate: `Not Run | Failed | Passed | Reviewed`. Feature decision: `Not Evaluated | Proposed | Approved | Deferred | Rejected`.

Core weights total 100. A task earns implemented points only when its artifact exists and smoke build is possible; verified points only when acceptance criteria and tests pass and review evidence is recorded. Recommended and experimental weights are separate from the core denominator.

| ID | Phase / task | Priority | Weight | Depends on | Acceptance criteria | Implementation status | Verification status / evidence | Feature decision |
|---|---|---:|---:|---|---|---|---|---|
| P0.1 | Audit and environment | P0 | 2 | — | Repo and tool versions documented; source status accurate | Implemented | Passed — 2026-12-24 evidence below; no application source changed | — |
| P0.2 | Architecture contracts | P0 | 2 | P0.1 | Position, protocol, IDs, ordering, UI direction decided | Implemented | Not Run — project lead approved the decisions; module-owner sign-offs are pending | Approved |
| P1.1 | Build/test skeleton | P0 | 2 | P0.2 | Clean C build and smoke test | Implemented | Passed — 2026-12-26: `make clean && make test` on `feature/phase-1.1-build-conventions` with GCC 11.4 and C11 `-Wall -Wextra -Wpedantic -Werror`; PTY smoke test passed | — |
| P1.2 | C memory/error conventions | P0 | 2 | P1.1 | Ownership, error and debug rules documented and demonstrated | Implemented | Passed — 2026-12-26: isolated normal/debug/ASan+UBSan builds and PTY smoke passed; buffer limits, SIGINT cleanup, and GDB symbol check passed on `codex/phase-1.2-memory-failure-rules` | — |
| P2.1 | Terminal lifecycle/renderer | P1 | 8 | P1.1 | Mock renderer, input, resize and terminal restoration work | Not Started | Not Run | — |
| P2.2 | Modal shell | P1 | 7 | P2.1 | Modes, key transitions and status/errors work | Not Started | Not Run | — |
| P3.1 | Rope API/index policy | P0 | 3 | P0.2,P1.1 | Opaque API and range/ownership documented | Not Started | Not Run | — |
| P3.2 | Rope operations | P0 | 6 | P3.1 | Create/free/insert/delete/replace/extract correct | Not Started | Not Run | — |
| P3.3 | Rope tests | P0 | 3 | P3.2 | Boundary, multiline, randomized and sanitizer evidence | Not Started | Not Run | — |
| P4.1 | Editing engine | P0 | 10 | P3.3,P0.2 | Validates operations; revisions; independent tests pass | Not Started | Not Run | — |
| P5.1 | Modal-to-engine integration | P1 | 0 (included P2) | P2.2,P4.1 | Real edits via engine, mock mutation removed | Not Started | Not Run | — |
| P6.1 | Protocol contract/codec | P0 | 4 | P0.2 | Framing, bounds, version and errors agreed/tested | Not Started | Not Run | — |
| P6.2 | Socket transport | P0 | 5 | P6.1,P1.1 | Partial I/O, EINTR, EOF, stale path and cleanup tested | Not Started | Not Run | — |
| P6.3 | Client/server integration | P0 | 3 | P6.2 | Two protocol clients exchange messages | Not Started | Not Run | — |
| P7.1 | Session lifecycle/registry | P0 | 5 | P6.3 | Join/leave IDs and cleanup correct | Not Started | Not Run | — |
| P7.2 | Dispatcher and engine integration | P0 | 5 | P4.1,P7.1 | Server validates, serializes and revisions edits | Not Started | Not Run | — |
| P8.1 | Shared document updates | P0 | 6 | P7.2,P5.1 | Two clients edit and converge after each revision | Not Started | Not Run | — |
| P8.2 | Independent cursors/resync | P1 | 4 | P8.1 | Cursor IDs independent; gap/disconnect behavior tested | Not Started | Not Run | — |
| P9.1 | History/undo/redo | P1 | 7 | P8.1, decision | Semantics approved; history operations tested | Not Started | Not Run | — |
| P10.1 | File load/save | P1 | 4 | P4.1 | Exact bytes load/save; errors safe | Not Started | Not Run | — |
| P10.2 | Snapshot/log/recovery | P1 | 4 | P10.1,P7.2 | Versioned recovery and corruption behavior tested | Not Started | Not Run | — |
| P13 | Full integration/quality | P0 | 5 | P8.1,P9.1,P10.2 | Integration, memory, failure and SSH evidence | Not Started | Not Run | — |
| P14 | Docs/demo finalization | P1 | 3 | P13 | Fresh-checkout instructions and demo verified | Not Started | Not Run | — |
| P11 | RBAC candidate | P1 | separate 5 | P7.1,P7.2,P8.1 | Host/editor/viewer acceptance suite passes | Not Started | Not Run | Proposed |
| P12 | Structure-aware research | P3 | separate 3 | P8.1, owner scope decision | Paper review and gate outcome documented; PoC only if approved | Not Started | Not Run | Proposed |

P1.2 investigation, implementation, and verification evidence are recorded in the [P1.2 track](tracks/ongoing/ashimanaushad-phase-1.2-memory-failure-rules/README.md). The UI has no heap allocations, so allocator-failure injection is not applicable to the current modules; future allocating modules retain that requirement.

Core score convention for partial completion: use the weights above. `Implemented % = earned implementation weight / 100`; `Verified % = earned verified weight / 100`. Do not estimate partial task fractions informally; split a task into stable child IDs with weights that sum to parent if partial credit is needed. Current score: **8 implemented / 100, 6 verified / 100** (P0.1, P0.2, P1.1, and P1.2 implemented; P0.1, P1.1, and P1.2 verified; P0.2 awaits module-owner sign-off. P1.1 verification is on its feature branch; P1.2 is based on `origin/develop`).

## P0.1 audit evidence — 2026-12-24

- **P0.1.a — Repository:** From `/home/user/clementine`, `git rev-parse --show-toplevel` returned `/home/user/clementine`; `git branch --show-current` returned `main`; `git status --short --branch` returned `## main...origin/main` with no changed paths; `git diff --stat` and `git diff --name-only` were empty. `git ls-files` listed `.gitignore` and `README.md`. No application source was changed. Workspace audit from `/home/user/Documents/ChatGPT/clementine` showed `## No commits yet on master` and pre-existing untracked `AGENTS.md`, `AI_AGENT_GUIDE.md`, `README.md`, `ROADMAP.md`, `ROADMAP_TRACKER.md`, `environments/`, `index.md`, `project/`, and `standards/`; these were preserved. Both repositories remain separate.
- **P0.1.b — Environment:** Initial audit: `uname -a` reported Linux x86_64, kernel `6.8.0-149-generic`; `/etc/os-release` reported Ubuntu 22.04.3 LTS (Jammy). `/usr/bin/cc --version` and `/usr/bin/gcc --version` both reported `11.4.0-1ubuntu1~22.04.5`; `/usr/bin/make --version` reported GNU Make `4.3`. Terminal headers were initially unavailable. Follow-up check on 2026-12-24 found `libncurses-dev` installed, version `6.3-2ubuntu0.4`; `/usr/include/ncurses.h`, `/usr/include/ncursesw/ncurses.h`, and `/usr/include/curses.h` are readable. The `pkg-config` command is unavailable, so package metadata could not be queried. `notcurses` header availability was not rechecked. The terminal library was still undecided at the end of P0.1; P0.2 later selected ncurses.
- **P0.1.c — Temporary compiler check:** Created `/tmp/clementine-p0.1-20261224-qELYMe.c` containing `int main(void) { return 0; }`. Exact command: `cc -std=c11 -Wall -Wextra -Wpedantic -Werror /tmp/clementine-p0.1-20261224-qELYMe.c -o /tmp/clementine-p0.1-20261224-qELYMe`. Compiler exit status was `0`; running the output returned `0`. Removed only that source and output file. This checks the compiler toolchain, not a Clementine build.
- **P0.1.d — Requirements review:** Reviewed `/home/user/clementine/README.md`, the renamed `Ashima.md` described by the roadmap. Confirmed C on Linux/Unix, terminal UI, Normal/Insert/Command modes, Rope text model, centralized session, Unix Domain Socket IPC, shared edits, independent cursors, history, and persistence/recovery as project requirements. The source layout is illustrative. No separate `Ashima.md` comparison was performed or is pending. At the P0.1 audit, open design items included position/index units, edit ordering and stale-position policy, protocol framing/bounds, client/session identity, socket discovery/path lifecycle, persistence policy, and terminal library selection. P0.2 later recorded owner-approved positions, protocol, IDs/socket, ordering, and ncurses choice; CLI syntax and implementation details remain open. The README describes `clem --new` and `clem --join` as examples and says final syntax must be confirmed. No implementation conflict could be checked because the application has no source implementation.
- **P0.1.e — CLI shape:** At the P0.1 audit there was insufficient evidence to settle the prototype CLI before session discovery and lifecycle were designed. P0.2 later approved explicit socket-path discovery; keep the exact `clem --new`/`clem --join` syntax provisional. No CLI behavior was implemented.
- **P0.1 result:** All P0.1 checklist checks are complete and the roadmap verification criteria are met: compiler and Make versions recorded, temporary compile succeeded, dependency availability documented, and no application source changed. P0.2 later selected ncurses for Clementine based on the available headers and project terminal requirements.

## P0.2 architecture contract decisions and evidence — 2026-12-24

- **P0.2.a — Data flow and ownership:** Added a concise data flow, state ownership/access table, and module boundary table to the P0.2 section of `ROADMAP.md`, based on its architecture diagram and the application README. Client-local display and cursor intent, server-owned canonical cursor/identity, and session-authoritative document/revision are distinct. Project lead approval is recorded; module-owner sign-off is not.
- **P0.2.b — Positions:** Project lead approved UTF-8 byte offsets, half-open ranges, strict UTF-8 and code-point/CRLF boundary validation, newline preservation, and TUI-only line/column conversion on 2026-12-24. Alternatives and trade-offs are recorded.
- **P0.2.c — IPC:** Project lead approved the explicit binary version-1 envelope, big-endian fields, 1 MiB frame bound, request/response/event examples, error behavior, bounds, and version behavior on 2026-12-24. Text encoding trade-offs and snapshot chunk behavior are documented. Aggregate resource and queue/backpressure limits remain to be specified before implementation.
- **P0.2.d/e — IDs, socket, ordering:** Project lead approved server-assigned per-connection IDs, cursor request/event shapes, explicit socket-path discovery, directory/socket modes, sequential event-loop processing, revision ordering, and stale-revision rejection on 2026-12-24. Exact CLI spelling and stale-path recovery details remain to be specified before implementation.
- **P0.2.f — Terminal option:** Rechecked Ubuntu 22.04.3 LTS, `cc`/`gcc` 11.4.0, GNU Make 4.3, installed `libncurses-dev` 6.3-2ubuntu0.4, and readable ncurses headers. Project lead selected ncurses and reports no prior experience but willingness to study it. Familiarity of the prospective TUI module owner remains unrecorded. No package was installed.
- **P0.2 result:** Implementation is `Implemented`; verification is `Not Run`. The project lead approved the architecture choices on 2026-12-24. The user confirmed that module owners have not signed off, so P0.2 is not verified. No application source changed and no application build/test was run. P0.2 adds 2 implemented points; verified score is unchanged.

## January 5, 2027 checkpoint plan

Target: **at least 50/100 core points implemented and verified by January 5, 2027**. Planned scope totals 54 core points: P0/P1 foundation (8), P2 TUI/modal shell (15), P3 Rope (12), P4 editing engine (10), P6.1 protocol/codec (4), and P6.2 socket transport (5). P5 modal-to-engine integration is required for acceptance but has 0 additional points. This leaves collaboration/session integration (P7/P8), undo/redo (P9), persistence/recovery (P10), and candidates (P11/P12) for later work.

| Owner | Assigned tasks | Coordination |
|---|---|---|
| You | P3.1–P3.3 Rope; P4.1 editing engine and isolated tests; P6.1 protocol/codec contract (26 points) | Agree shared contracts with teammate by Dec 24. Hand off Rope API before engine integration and protocol contract before transport work. |
| Teammate | P1.1–P1.2 build/conventions; P2.1–P2.2 TUI/modal; P6.2 socket transport (24 points) | Use agreed build conventions; use mock document until engine API is ready; implement transport against the frozen protocol contract. |
| Both | P0.1–P0.2 audit/decisions; P5.1–P5.6 modal-to-engine integration; P13 focused integration/review | Keep exclusive file ownership. Share and resolve interface mismatches before dependent work continues. |

| Dates | Checkpoint |
|---|---|
| Dec 23–24 | Requirements/toolchain audit; settle positions, ownership/error rules, build conventions and module interfaces. |
| Dec 25–27 | Rope operations and tests in one track; mock TUI/modal shell and protocol/codec in the other. |
| Dec 28–30 | Editing engine and UI lifecycle; implement socket transport against frozen codec; begin integration when engine API stabilizes. |
| Dec 31–Jan 2 | Complete single-user modal-to-engine path; exercise socket framing, partial I/O, malformed input and shutdown. |
| Jan 3–4 | Clean builds, focused tests, manual walkthroughs, cross-review, and evidence updates. |
| Jan 5 | Score only evidence-backed tasks, state exact implementation/verification percentages, and record next steps. |

These are planned assignments only; leave task statuses as `Not Started` until work begins and update implementation and verification independently. Do not award the 50% milestone from code presence alone: count verified points only after acceptance evidence and review.

## Milestone evidence log

| Date | Task IDs changed | Evidence/commands | Reviewer | Implemented score | Verified score | Blockers / next action |
|---|---|---|---|---:|---:|---|
| 2026-12-23 | Baseline audit | `find`/Git status/log inspected; no build command exists | Roadmap author | 0% | 0% | Baseline; P0.1 environment and README checks pending |
| 2026-12-24 | P0.1 | Application root/branch/status/tracked files; Ubuntu and `cc`, `gcc`, `make` versions; pkg-config and terminal-header checks; temporary C compile/run/cleanup; README requirements/open decisions review. Exact compile command and outputs are in the P0.1 evidence section. | Roadmap author | 2% | 2% | At this audit, UI library and CLI/session discovery remained open; P0.2 later selected ncurses and approved explicit socket-path discovery. No application source changed. |
| 2026-12-24 | P0.1.b follow-up | `dpkg-query -W -f='${Status} ${Version}\n' libncurses-dev` reports `install ok installed 6.3-2ubuntu0.4`; ncurses headers verified readable at `/usr/include/ncurses.h`, `/usr/include/ncursesw/ncurses.h`, and `/usr/include/curses.h`. `pkg-config` command unavailable. | Roadmap author | 2% | 2% | Ncurses was available; its Clementine selection remained open at the time and was later recorded under P0.2. |
| 2026-12-24 | P0.2 | Added data/state ownership, positions, IPC envelope/examples, IDs/cursors/socket policy, sequential ordering/stale policy, and terminal-option decision to `ROADMAP.md`. Project lead approved the choices; no application files or packages changed. | Project lead approved; module owners pending | 4% | 2% | P0.2 is Implemented / Not Run; affected module-owner sign-offs are not yet recorded. Settle aggregate resource and queue/backpressure limits, exact CLI spelling, and stale-path recovery before implementation. |

## Feature decision log

| Feature | Decision status | Decision owner/date | Rationale/evidence | Revisit trigger |
|---|---|---|---|---|
| HOST/EDITOR/VIEWER RBAC | Proposed | — | Candidate in app README; requires identities and dispatcher | Basic two-client sync verified |
| Structure-aware synchronization | Proposed | — | Experimental; paper does not solve semantic conflict resolution | Baseline collaboration measured and owner approves code-editor scope |
