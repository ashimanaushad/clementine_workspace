# P1.2 API Ownership Inventory

This inventory separates functions actually present in the C repository at `develop` (`eebb598`) from names that appear only in architecture planning. Ownership words below mean: **owned** = responsible for freeing/releasing, **borrowed** = usable during the call without retaining, **transferred** = ownership moves to the callee/caller at the documented boundary.

## Actual functions on develop

| Module / function | Pointer inputs and ownership | Output / ownership | Retained pointers or mutation | Cleanup responsibility | Current contract / issue |
|---|---|---|---|---|---|
| `src/main.c` — `handle_sigint(int signal_number)` | No pointer arguments | No pointer result | Stores only `interrupted = 1`; does not retain caller memory | None | Signal handler input is a value. `interrupted` is a process-global `volatile sig_atomic_t`; ownership is process-wide, not heap ownership. |
| `src/main.c` — `main(void)` | No pointer arguments | Process status integer | Creates a local `struct sigaction`; does not retain pointers | Owns overall UI call ordering; must ensure UI cleanup before returning after successful init | Checks `sigaction`; ignores `sigemptyset`; logs startup failures to stderr before UI starts. |
| `src/ui.c` — `read_input_event(void)` | No pointer arguments | `InputEvent` value | No retention | None | `getch() == ERR` maps to `EVENT_NONE`; no error returned to caller. |
| `src/ui.c` — `offset_to_position(const char *text, size_t offset, size_t *line, size_t *column)` | `text`: borrowed, read-only. `line`, `column`: borrowed, writable output locations owned by caller | No pointer result; writes scalar outputs | No retention | Caller owns all three objects | No null/output validation or `offset <= logical length` check; internal caller currently satisfies its preconditions. |
| `src/ui.c` — `get_line_count(const char *text, size_t length)` | `text`: borrowed, read-only for `length` bytes | `size_t` value | No retention or mutation | Caller owns buffer | Bounded scan; pointer validity and `text != NULL` are preconditions, not checked. |
| `src/ui.c` — `get_line_start(const char *text, size_t length, size_t target_line)` | `text`: borrowed, read-only for `length` bytes | `size_t` offset | No retention or mutation | Caller owns buffer | Returns `length` if requested line is beyond available newlines; no allocation. |
| `src/ui.c` — `get_line_end(const char *text, size_t length, size_t target_line)` | `text`: borrowed, read-only for `length` bytes | `size_t` offset | No retention or mutation | Caller owns buffer | Uses `get_line_start`; no allocation. |
| `src/ui.c` — `move_vertical(const char *text, size_t length, size_t current_line, size_t current_column, int direction)` | `text`: borrowed, read-only for `length` bytes | `size_t` offset | No retention or mutation | Caller owns buffer | Pure offset calculation; no allocation. |
| `src/ui.c` — `ui_init(void)` | No pointer arguments | Integer status (`0`/`-1`) | Initializes ncurses global state; ncurses retains/owns its internal screen state | On setup failure after `initscr`, calls `endwin`; caller calls `ui_shutdown` after success | Does not return failing operation/detail. `setlocale` and `endwin` results are ignored. |
| `src/ui.c` — `ui_shutdown(void)` | No pointer arguments | No pointer or status result | Tears down ncurses terminal mode | Caller must call after successful `ui_init` | `endwin` result cannot propagate because API is `void`; idempotence/invalid-state behavior is undocumented. |
| `src/ui.c` — `ui_run(void)` | No pointer arguments | No pointer or status result | Owns local `text`, `command`, and `status_message` arrays for the call; mutates those arrays; does not return or retain them | Caller later calls `ui_shutdown` | Fixed buffers do not escape; errors from rendering and input are not reported to caller. |

The public API declared in `include/ui.h` consists of `ui_init`, `ui_shutdown`, and `ui_run`. None takes or returns a pointer. The most important public lifetime contract is therefore ownership of terminal lifecycle state and initialization/shutdown order, rather than transferring heap pointers. The internal helpers are included above because they are the only current functions with pointer arguments.

## Current buffers and resource ownership

- `ui_run` owns `char text[MAX_TEXT]`, `char command[MAX_COMMAND]`, and `char status_message[128]` as automatic storage until it returns.
- `text` is a fixed-capacity NUL-terminated mock document. `length` is the authoritative content byte count.
- `command` is a fixed-capacity NUL-terminated command string. `command_length` is the current content length.
- `ncurses` global state is initialized by `ui_init` and restored by `ui_shutdown`; the app does not receive/own a `WINDOW *` explicitly.
- No malloc-family allocation or heap ownership transfer exists in current application code.
- No file/socket descriptors are created by current application C code.

## Planned Rope names in DECISIONS.md (not implemented)

These names are architecture sketches, not functions found in `develop`. They need a final API agreement before P3 creates them.

| Planned API | Recommended ownership contract | Error/lifetime issue to settle |
|---|---|---|
| `Rope *rope_create(void)` | Returns a newly allocated Rope owned by caller; caller releases it with `rope_destroy` | `NULL` on failure per current decision; distinguish invalid state from allocation failure only if callers need that distinction |
| `Rope *rope_from_text(const char *text)` | Input should be borrowed for the call and copied into Rope-owned storage; returned Rope is caller-owned | Add `size_t text_length`; define `NULL` vs empty input and failure cleanup |
| `void rope_destroy(Rope *rope)` | Consumes/releases caller-owned Rope and all internal nodes; no pointers retained afterward | Define `NULL` handling and whether a partially initialized Rope is always destroyable |
| `size_t rope_length(const Rope *rope)` | Rope pointer is borrowed read-only; scalar length is returned | Define behavior for `NULL`; return type cannot report failure separately |
| `int rope_insert(Rope *rope, size_t pos, const char *text)` | Rope is borrowed but mutably modified; input bytes borrowed for the call and copied; no input retention | Add explicit input length; bounds/overflow errors; mutation must be atomic on allocation failure |
| `int rope_delete(Rope *rope, size_t start, size_t end)` | Rope is borrowed but mutably modified; no pointer ownership transfer | Define invalid range behavior and state preservation on failure |
| `int rope_replace(Rope *rope, size_t start, size_t end, const char *text)` | Rope is borrowed but mutably modified; input borrowed/copied | Add explicit input length; define all-or-nothing behavior if replacement allocation fails |
| `char *rope_extract(const Rope *rope, size_t start, size_t end)` | Rope borrowed read-only; result is newly allocated and transferred to caller, who frees it | Return output byte length explicitly; define empty extraction and whether result also includes NUL |

The draft uses `const char *` inputs without byte lengths. That is inconsistent with a bounded byte-oriented editor API and must be resolved before implementing P3. A minimal output shape could be an allocated byte pointer plus an output length parameter; avoid adding a shared buffer struct unless multiple modules actually benefit.

## Recommended API documentation pattern

Use a short contract adjacent to each public declaration. State pointer ownership, mutability, retention, output ownership, lifetime, bounds, and failure behavior. Example for a future byte-counted insert API:

```c
/*
 * Inserts `text_length` bytes at `position`.
 * Ownership: `rope` is borrowed and mutated; `text` is borrowed for this call
 *            and copied, never retained. No ownership transfers.
 * Bounds: position is a UTF-8 boundary in [0, rope_length(rope)].
 * Failure: returns a nonzero status and leaves the Rope unchanged.
 */
int rope_insert(Rope *rope, size_t position,
                const char *text, size_t text_length);
```

Do not copy this exact signature without finalizing P3 range/empty/null policy. For a pointer-returning extraction function, document that the caller frees the result and receives its exact byte length. For `ui_*`, document the required terminal lifecycle and status propagation even though no pointer is exchanged.

## Shared error/result recommendation

Current `DECISIONS.md` already gives a small cross-project convention: `0` success, `-1` failure, `NULL` for a failed pointer result. This is enough for current `ui_init` and does not require a global header. No two implemented reusable modules currently exchange error categories.

At the P2/P3 API gate, either:

1. keep `int` status conventions and use small module-local enums where a module needs distinguishable errors; or
2. define a small shared result header only if both APIs need the same caller-visible categories and callers must branch on them.

Any shared type should contain only categories demanded by actual modules. Do not create a large global header or pass pointers to static formatted error strings with unclear lifetime. Preserve `errno` only for operations whose documented failure uses it; ncurses errors need a module-defined status because `errno` is not a complete ncurses error contract.
