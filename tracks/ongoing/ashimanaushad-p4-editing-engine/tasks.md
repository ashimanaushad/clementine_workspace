# P4 Task Checklist

- [x] **P4.1 — Edit operation API:** Defined operation kind, half-open byte range, borrowed payload, client/request metadata, mandatory base revision, and invalid zero enum value.
- [x] **P4.2 — Document lifecycle:** Added opaque Rope-owning `Document`, create/from-text/destroy, length/revision, extraction/serialization, result structure, and ownership contracts.
- [x] **P4.3 — Validation:** Checks operation fields, revision, numeric range, payload cap, document-size arithmetic, UTF-8 boundaries, NUL, and allocation outcomes before publishing a change.
- [x] **P4.4 — Applying edits:** Insert/delete/replace use Rope operations; failures retain text and revision; changing success advances revision exactly once.
- [x] **P4.5 — Cursor mapping:** Added pure byte-offset mapping with left/right affinity and explicit insert/delete/replace policies.
- [x] **P4.6 — Operation tests:** Covers lifecycle, edit sequences, empty/multiline/UTF-8 inputs, invalid operations, revisions, cursor cases, payload ownership, and allocation failures.
- [x] **P4.7 — Isolated fixtures:** Engine tests run without terminal or socket initialization and compare serialized bytes against expected text.

## File scope

Application changes: `include/engine.h`, `src/engine.c`, `tests/test_engine.c`, and `Makefile`. Protected Rope, text-position, UI, and main files were not changed.

No commit or push has been made; review and approval are still required before either operation.
