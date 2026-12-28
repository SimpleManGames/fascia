# ADR 0002 — PlantUML files are canonical; sidecars hold UI state

- Status: Accepted
- Date: 2026-12-28

## Context

Both the human's app and the coding agent edit the same design. A proprietary
database or hidden app state would break the "agent uses normal tools on plain
files" workflow. Review comments and dragged positions must persist without
polluting the `.puml` files the agent reads and writes.

## Decision

- The **`.puml` file is the canonical artifact** for design meaning; plain
  PlantUML subset text, UTF-8, LF, committed.
- UI-only state lives in **sidecars next to the diagram**:
  - `<slug>.layout.json` — pinned positions (app-owned, committed).
  - `<slug>.review.json` — anchored review comments (app-owned, committed).
  - `<slug>.review.md` — generated digest for humans/agents (never
    hand-edited).
- Default diagram convention for architecture docs:
  `docs/architecture/feature/<slug>.puml`.
- App-created elements always get an explicit alias; alias-less elements use a
  deterministic derived ID `kind:qualified-name`. Sidecars store IDs, never
  display names alone.
- Agents may read sidecars but never write them in v1. Handoff produces the
  digest plus a paste-ready prompt naming the files to read; it is not a lock.
- Sidecars are versioned JSON (`"version": 1`).

## Consequences

- No database or service; offline and git-friendly by construction.
- Deleted elements orphan comments/positions instead of deleting them.
- Schema changes require a version bump and documented migration/refusal.
- The app needs atomic temp-file + replace writes to avoid corrupting shared
  files; own writes are suppressed in the watcher via content hash.
