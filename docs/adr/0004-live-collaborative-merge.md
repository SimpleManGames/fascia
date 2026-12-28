# ADR 0004 — Live collaborative merge per element, per field

- Status: Accepted
- Date: 2026-12-28

## Context

The human edits the diagram in the app while the agent edits the same `.puml`
file with its normal tools. Both sides write the same canonical text. Simple
"last writer wins" loses work and silently discards feedback.

## Decision

- The app keeps a **base snapshot** (last mutually agreed content) and performs
  a **3-way merge** `base × local × remote` whenever an external write arrives.
- Merging is **per element and per field**: changes to different elements or
  different fields apply automatically; edits to the same field with different
  values become **conflicts**, surfaced as per-field choices (keep mine / take
  agent's / edit) and never silently resolved. Add/add and delete/modify
  collide explicitly.
- **Opaque/unsupported lines** fall back to line-level 3-way text merge
  (`pkg/diff` or equivalent); overlapping changes become conflict blocks.
- Merge is **pure core logic** with no UI dependency, property-tested for:
  one-sided edits apply; disjoint field edits commute; conflicting edits are
  never dropped; merged output re-parses to the merged model; opaque lines
  survive.
- Results are written atomically as canonical `.puml`; then base updates, the
  write is suppressed in the watcher, and the view re-renders.
- Comments/layout follow stable IDs; deleted elements create orphan entries
  shown to the human, never silent deletion.
- Handoff is a communication aid, not an exclusive lock: live merge stays
  active during and after handoff.

## Consequences

- More upfront engineering (model, canonical emission, stable IDs, edit
  history) before collaboration feels solid, hence M1/M4 precede M6.
- The parser must expose element-level structure and opaque spans for merge.
- Conflict UI and orphan tray become first-class parts of the app in M6.
