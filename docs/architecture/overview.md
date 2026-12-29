# Architecture overview

Fascia is a native Windows desktop application written in **Blood** (pinned
`0.0.26`) that lets a human and a coding agent design software architecture
together in plain PlantUML files.

- The **`.puml` file is canonical** for design meaning.
- Sidecars (`.layout.json`, `.review.json`, `.review.md`) hold UI and review state.
- The app renders with **its own parser, layout and painter** — no Java, Graphviz,
  browser or network.

## Shape of the code

One Blood package `fascia` (`package.blood`, sources under `src/`, entry
`fascia.main`). Modules are namespaces; split into workspace members only when
compile time or capability boundaries justify it (see
[ADR 0001](../adr/0001-blood-first-windows-native.md)).

| Module | Path | Responsibility |
|---|---|---|
| `fascia.core.ir` | `src/core/ir.blood` | Diagram model: elements, members, relations, opaque lines, diagnostics with source spans; stable IDs; source line numbers. |
| `fascia.core.plantuml` | `src/core/plantuml/` | Line-oriented tolerant parser (`parse.blood`) and canonical deterministic emitter (`emit.blood`) for the documented subset. |
| `fascia.core.layout` | `src/core/layout.blood` | Deterministic layered auto-layout and edge geometry (pure, no UI). |
| `fascia.core.merge` | (M6) | 3-way per-element merge, conflicts, opaque-line fallback. Pure. |
| `fascia.core.edit` | `src/core/edit.blood` | M1 semantic edit operations (rename/add/remove/connect/retype) over the IR → canonical text. See [editing.md](editing.md). |
| `fascia.core.review` / `fascia.core.sidecars` | (M3/M5) | Comment model, digest, handoff prompt, versioned JSON sidecars, atomic IO. |
| `fascia.app` | `src/app/` | `pkg/ui` drawing and state: diagram paint (rects, text, connectors), view state, runner update loop. |
| `fascia.io` | `src/io/` | File watching (`pkg/watch`), reload pipeline, launch args, recent files. |
| `fascia.cli` | (M7) | Agent-facing CLI. |

The walking skeleton cuts through `ir → plantuml.parse → layout → app` for
painting and `io.watch → parse → layout → app` for live reload. Emit is proven
by the canonical round-trip test.

## Dependencies (`package.blood`)

- `ui` + `ui.app` — native window, layout, paint marks, runner loop
  (`allow_ffi`, callback `blood_ui_live_relayout_cb`).
- `motion` — animation tokens when needed (M2+).
- `diff` — 3-way text merge for opaque lines (M6); added now with its required
  C-ABI allowances.
- `watch` — recursive native filesystem watcher (`caps: [.Clock, .Env, .Fs]`,
  `allow_ffi`; grant to transitive `walk`: `[.Env, .Fs]`, `allow_ffi`).
- `std.json`, `std.sys`, `std.path`, `std.time`, `std.text` — from the stdlib.

`package.lock` is committed. Blood has no `import`; code uses full namespace
paths and `@prelude` names (`Vec`, `Option`, `Result`, `Map`, `Set`).

## Data flow

**Inbound (agent or human edits the file):**

```
.puml on disk
  → pkg/watch event (coalesced)
  → read text → parse → Document (IR + diagnostics)
  → (M6: 3-way merge against base/local)
  → layout (auto-layout + M3 sidecar pins)
  → scene geometry
  → pkg/ui paint (paint_rect marks, paint_text marks, canvas strokes)
```

**Outbound (human edits the diagram in-app; M4+):**

```
UI event → semantic op → IR update → emit canonical .puml (atomic temp+rename)
         → update .layout.json / .review.json as relevant → refresh base
```

**Self-write suppression:** the watcher compares the new content hash against
the last content the app itself wrote and ignores matching events.

In the walking skeleton there is no outbound path: the app only reads, watches
and re-renders. A periodic `sh.every` timer drives a non-blocking
`watch.Watch.next_batch(..., 0)` poll in the runner update loop.

## Error handling

A parse never traps on arbitrary text. Unsupported lines become opaque `raw`
items with a `Diagnostic`, are preserved verbatim in the model and by the
emitter, and are shown as a status count in the window. A broken read keeps the
last good layout on screen (M3 hardens this further).

## Threading model

Everything in the skeleton runs on the UI thread:

- `pkg/ui` runner loop (`ui.app.Runner.open`) owns the window and dispatches
  messages to `update`.
- The watcher is opened with `watch.Watch.open`, attached to the diagram's
  directory, and polled with `wait_ms = 0` every 150 ms from an update message.
- File reads and parses happen on the UI thread when a relevant event arrives
  (files here are small; M9 measures and moves work off-thread if needed).

## What the skeleton deliberately does not do

No editing, no sidecars, no comments, no merge, no sequence diagrams, no zoom
or pan, no real font measurement in layout. See [roadmap](../roadmap.md) for
where each arrives.
