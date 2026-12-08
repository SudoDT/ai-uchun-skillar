---
name: sqlite-local-agent-db
description: >-
  Use when designing or optimizing local SQLite databases for desktop AI agents:
  WAL mode, thread safety across GUI/async workers, FTS5 full-text memory search,
  schema versioning/migrations, and safe backups.
---

# Local-First SQLite for AI Agents

## Connection & Concurrency Pragmas
Apply these pragmas on every new SQLite connection:
```sql
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA foreign_keys = ON;
PRAGMA busy_timeout = 5000;
```
- **Thread Safety:** In Tkinter + background worker threads or `asyncio`, never share a single raw `sqlite3.Connection` unsafely across threads. Either serialize writes through a dedicated writer queue/lock or open per-thread connections in WAL mode.
- **Short Transactions:** Keep write transactions brief (`with conn:`) and never hold a transaction open while waiting on an LLM HTTP request.

## Memory & Search (`FTS5`)
- Store conversations, messages, facts, and tool logs in normalized tables with `created_at` UTC timestamps and `INTEGER PRIMARY KEY`.
- Use `FTS5` virtual tables (with `unicode61` tokenizer and triggers or explicit sync) for fast offline memory/knowledge lookup without heavy vector DB dependencies.

## Migrations & Backups
- Track schema version via `PRAGMA user_version` and run forward-only idempotent migrations at startup.
- Use SQLite's online backup API (`conn.backup(dst_conn)`) instead of raw `shutil.copy` while the database is open in WAL mode.
- Always use parameterized queries (`?` placeholders) — never interpolate user or LLM output into SQL strings.
