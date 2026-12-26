# P3.1 — Rope API and Indexing

**Owner:** ashimanaushad  
**Phase:** P3.1 — API and indexing  
**Status:** Implemented on a feature branch; awaiting owner review  
**Application branch:** `feat/rope-api-indexing`  
**Base:** `origin/develop` at `73d08031c5fc63c2b3ee0bdb1b116ccd17374963`

## Purpose

Define the Rope's public C interface and byte-level text contract before implementing any tree structure. P3.1 documents UTF-8 validation, ranges, errors, ownership, empty state, limits, and test expectations.

## Scope and result

The application changes are in `DECISIONS.md`, `include/rope.h`, `docs/ROPE_CONTRACT_TESTS.md`, and `README.md`. They specify a module-local `RopeResult`, UTF-8 byte offsets, `[start, end)` ranges, preserved line-ending bytes, rejection of embedded NUL, a platform-derived `ROPE_MAX_BYTES`, atomic edits, and caller-owned NUL-terminated extraction buffers.

This work does not implement the Rope, choose tree internals, add executable Rope tests or Makefile targets, or connect the Rope to the UI. Those remain P3.2+ work.

## Review gate

The application diff is uncommitted and awaits owner review. No application or workspace commit or push has been made.
