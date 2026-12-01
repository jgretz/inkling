---
id: 6eb645d6-e584-496f-96eb-6bcf0543f633
subject: "Vault database: rusqlite, path-keyed registries for rename and delete, revisions in SQLite"
basis: ["pr#6", "pr#13", "pr#14", "pr#15", "doc:docs/model.md", "test:apps/desk/tests/capabilities.test.ts"]
verified_at: 2026-12-01
anchors: ["apps/desk/src-tauri/src/migrations.rs", "apps/desk/src-tauri/src/paths.rs", "apps/desk/src-tauri/src/vault.rs", "apps/desk/src-tauri/src/references.rs", "apps/desk/src-tauri/capabilities/default.json", "docs/model.md"]
---

# Vault database

## rusqlite, not tauri-plugin-sql

The per-vault database is rusqlite behind app-defined `#[tauri::command]`s,
with migrations in `migrations.rs` gated by `PRAGMA user_version`. Do not
re-litigate tauri-plugin-sql: it keys migrations by the exact connection string
registered at `tauri::Builder` time, and a vault path is chosen at runtime, so
its migrations would never run against a per-vault database. It would also need
the webview granted `sql:allow-execute` on an arbitrary absolute path, breaking
the rule that the frontend never names a path the Rust side did not derive.

App-defined commands are not capability-gated: `capabilities/default.json`
governs plugin commands (dialog, fs, opener, window) only. A new app command
needs no capability entry.

## Revisions are rows, not files

Kept revisions live in SQLite (`revision`), not under `.inkling/revisions/`.
Neither storage shape is regenerable, so file storage bought nothing and would
have needed its own second `fs::rename` on every rename. The real cost was the
docs: `docs/model.md` and CLAUDE.md rule 1 carve revisions out as the one thing
under `.inkling/` the writer is offered back. When a brief paraphrases a doc to
argue a constraint, read the doc's literal text first.

## Adding a path-keyed table

Every column holding a document or group path is listed in `PATH_KEYED` or
`GROUP_KEYED` in `paths.rs`, and both rename and delete sweep from those lists.
A new table appends there (a pinned test asserts the list) and picks its `Role`
deliberately rather than copying the nearest entry: `Subject` rows go with a
deleted path and are cleared at a rename's destination; `Pointer` rows (a
reference's target) are left in place and shown broken. The module header and
`vault.rs` doc comments explain the transaction order and why delete is
idempotent rather than rolled back; files go to the macOS Trash via the `trash`
crate, so only inkling's own rows are unrecoverable.

## Bulk inserts against a unique index

`references.rs::insert_many` validates every entry before opening the
transaction (one bad entry writes nothing) and decides created-vs-existing from
the `usize` that `INSERT ... ON CONFLICT DO NOTHING` returns, not a separate
SELECT. It returns full `attached`/`skipped` rows so the frontend can update
without a re-fetch. Reuse this shape for future bulk writes.
