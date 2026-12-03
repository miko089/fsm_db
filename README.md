# fsm_db

A small embedded SQL database in Rust with **FSM** as a first-class column type built directly into table schemas and enforced at transaction commit time

> **Project status:** This is a coursework project and it is complete in its current form and **will not be actively developed further**

---

## What is this?

In most applications, entity lifecycles (orders, jobs, tickets) are stored as plain `TEXT` or `INT` columns, while all the rules like *"you can always move from `pending` to `running`, and to `failed` only when `retries >= 3`"* live scattered across application code. The idea here was to bake those state machine invariants into the database itself:

```sql
CREATE TABLE tasks (
    retries INTEGER,
    done BOOL,
    title STRING,
    state FSM (
        STATES ('pending', 'running', 'failed', 'done'),
        INITIAL 'pending',
        TRANSITIONS (
            'pending' -> 'running',
            'running' -> 'done',
            'running' -> 'failed' WHEN retries >= 3
        )
    )
);
```

The database guarantees that:
1. Newly inserted rows always start in the `INITIAL` state;
2. On `UPDATE`, any `old_state -> new_state` change is an allowed edge in `TRANSITIONS`;
3. If a transition has a `WHEN` guard (including time-based checks via `NOW`), it evaluates at commit time.

Minimal dependencies: `Cargo.toml` only pulls in `thiserror`, `serde`, and `serde_json`, and enforces `unsafe_code = "forbid"`; everything else: lexer, parser, binder, Volcano executor, transaction write-set buffering, binary row codec, slotted page layout, disk manager, and buffer pool are written from scratch

---

## Architecture & Design Decisions

### 1. Query Pipeline
A classic embedded-DB pipeline:
`SQL` → `Lexer` (`src/lexer.rs`) → `Parser` (`src/parser.rs`) → `Binder` (`src/binder.rs`) → `Executor` (`src/executor.rs`).

- **Binder** resolves table/column names to positional indices, validates types, and constructs the physical `Executor` tree.
- **Executor** uses the pull-based iterator model: `SeqScan`, `Filter`, `Project`, `Insert`, `Update`, `Delete`, `Limit`, and `SingleRow`, each implementing `next(&mut self, ctx) -> Result<Option<(Option<RowId>, Row)>, DbError>`.
  - *Why:* Clean composability, no intermediate tables for read pipelines, easy to extend with new operators
  - *Trade-off:* `Update` and `Delete` drain their input into a `staged` buffer before mutating the transaction write-set to avoid read-while-write anomalies (the Halloween problem)

### 2. FSM Representation: `u16` Inside, Names Outside
Inside a `Row` (`Vec<Value>`), a FSM state is stored as a compact `Value::Fsm(u16)` (an index into `TableSchema::fsms[fsm_idx].states`) rather than a `String`

- **On input:** `Binder` resolves state literals (e.g., `'pending'` in `INSERT`, `UPDATE`, or `WHERE state = 'running'`) to `u16` indices (`resolve_fsm_state`).
- **On output:** `QueryResult::Rows` carries `fsm_columns: Vec<Option<FsmRef>>` metadata so the REPL (`src/main.rs`) can translate `u16` back to human-readable state names without dragging string tables into the execution engine.
- *Why:* Smaller row footprint and cheap integer comparisons at runtime.

### 3. Transactional FSM Validation & Guard Semantics
FSM invariants are enforced in `Transaction::commit` (`src/tx.rs` → `validate_table_writes`):
- `INSERT` rows are checked to ensure every FSM column starts at `fsm.initial`.
- `UPDATE` rows are compared against the `old_row` in `Storage`. If the state changed:
  1. `(old_state, new_state)` must exist in `fsm.allowed`.
  2. The `WHEN` guard expression is evaluated against `new_row`, not `old_row`.
  - *Why `new_row`:* It makes statements like
    `UPDATE tasks SET retries = retries + 1, state = 'failed' WHERE state = 'running';`
    work naturally when the guard is `WHEN retries >= 3` — the guard sees the updated `retries` value.
- **All-or-nothing:** All writes across all tables in the transaction are validated before any mutation is applied to `Storage`. If a guard fails (`DbError::GuardFailed`), nothing is persisted.

### 4. Transactions: Buffered Write-Set (Read-Your-Own-Writes)
`Transaction` (`src/tx.rs`) buffers `inserted`, `updated`, and `deleted` rows per table in memory (`TableWriteSet`):
- Uncommitted inserts get synthetic `RowId`s with `page_id = u32::MAX` (`PENDING_PAGE_ID`).
- `get` and `scan` merge `Storage` with the transaction's local write-set, giving full read-your-own-writes semantics.
- `ROLLBACK` simply clears the write-set.
- Without an explicit `BEGIN`, each statement runs in an implicit auto-commit transaction. DDL (`CREATE TABLE`) inside an active transaction is rejected

### 5. Deterministic Time (`Clock` Trait)
To support `NOW` in expressions and FSM guards without `sleep` calls, time is abstracted behind a `Clock` trait (`src/expr.rs`) with `SystemClock` and `MockClock` implementations

### 6. Storage / Catalog Abstraction & Disk Engine
`Database<S: Storage, C: Catalog>` is generic over `Storage` and `Catalog` traits (`src/storage/mod.rs`, `src/catalog/mod.rs`). It supports both an in-memory mode (`InMemoryStorage` + `InMemoryCatalog`) and a disk-backed mode (`DiskStorage` + `FileCatalog`):
- `row_codec.rs`: Binary TLV row codec (`u32` column count + `ValueTag` + little-endian payload, UTF-16LE for strings).
- `slotted_page.rs`: 4KB slotted page with an 8-byte header (`next_page_id`, `slot_count`, `free_end`), 4-byte slots (`offset`, `len`, tombstone `{0, 0}`), slot reuse, in-place updates, and `compact()` for defragmentation
- `disk.rs` & `buffer_pool.rs`: `DiskManager` handles 4KB page I/O on `data.db`, and `BufferPool` sits on top as a fixed-capacity page cache with `pin_count`, `is_dirty` tracking, and clock/round-robin eviction
- `storage/disk.rs` & `catalog/file.rs`: `DiskStorage` organizes each table as a singly-linked list of `SlottedPage`s (mapping table names to first pages in `tables.json` and caching tail pages; updates happen in place if the row fits, or delete + relocate otherwise). `FileCatalog` persists table schemas and FSM definitions atomically to `catalog.json` via write-to-temp + `sync_all` + `rename`. On `Transaction::commit`, `storage.flush()` syncs dirty frames to disk (No-Steal / Force)

---

## Quick Start

```bash
# Run all tests
cargo test

# Format + clippy (-D warnings)
make check

# Start the interactive REPL (in-memory or disk-backed)
cargo run
cargo run -- ./data
```

See [`docs/example.sql`](docs/example.sql) for a sample session.

---

## What Could Be Done Next

Since this was a coursework project, I drew the line here. If I were to keep building `fsm_db`, the natural next steps would be:

1. Move to WAL + No-Steal / No-Force:
   - Right now transactions buffer writes in memory and `commit` calls `storage.flush()` to sync all dirty pages to disk (No-Steal Force).
   - Adding a Write-Ahead Log and moving to No-Steal / No-Force with checkpoints would give atomic multi-page crash recovery without flushing and `fsync`-ing dirty pages on every commit.
2. Page Reclamation & Native Metadata:
   - Currently `DiskStorage` appends new pages at the tail without a free-space map or page reclamation, and `tables.json` / `catalog.json` use JSON files. Adding a free-space map and storing catalog metadata inside system pages would remove the JSON at all
3. Concurrency Control:
   - `Database` currently assumes a single active transaction. Supporting concurrent transactions would require either 2PL (row/table lock manager) or MVCC with snapshot isolation.
4. Indexes & Query Optimizer:
   - Currently all `WHERE` clauses do a `SeqScan` + `Filter`. Adding B-Tree or hash indexes (especially on FSM columns to quickly fetch e.g. all `'pending'` tasks) and basic rule-based optimization (predicate/projection pushdown) would be a big step up.
5. Richer SQL & FSM Features:
   - `DROP TABLE`, `ALTER TABLE`, `JOIN`s, aggregations.
   - Transition audit logs / history tables or side-effect hooks triggered on state changes.
