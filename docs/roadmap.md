# Roadmap

Fascia's milestones are ordered by dependency. Each milestone's exit criteria
must be met before the next begins unless the human reprioritizes. GitHub
milestones `M0`–`M9` mirror this document; M1–M9 each have an epic issue and
M1–M3 have starter task issues.

## M0 — Bootstrap & walking skeleton *(this session)*

Repo, Blood 0.0.26 toolchain, CI (Linux core + Windows app), branch
protection, architecture docs, minimal live-rendering skeleton, roadmap and
tracking issues.

**Exit criteria**

- [x] Public MIT repo `fascia`, topics/description set, `main` protected, PR
      flow exercised with required checks.
- [x] CI Linux + Windows green on `main`.
- [x] `AGENTS.md`, `docs/architecture/*`, `docs/adr/*`, `docs/roadmap.md`,
      `docs/bootstrap-report.md`.
- [x] Walking skeleton merged with tests: parse fixture → IR → deterministic
      layout → painted window; canonical `parse → emit` byte-identical;
      watcher reload demonstrated.
- [x] GitHub milestones M0–M9, epic issues M1–M9, starter tasks M1–M3.

## M1 — Class diagram core

IR, tolerant parser for the documented class subset, canonical emitter,
semantic edit operations, stable IDs, diagnostics.

- Class/interface/enum/abstract class; members (fields, methods, visibility,
  static/abstract as documented); relation kinds (extension, realization,
  composition, aggregation, association, dependency) with labels and
  multiplicities; packages/namespaces parse + render; notes render-only where
  cheap; comment + opaque-line preservation; error recovery with source spans.
- `plantuml-subset.md` examples become golden fixtures in `examples/`.
- **Exit:** golden round-trip tests (canonical byte-identity; semantic
  equivalence for non-canonical subset inputs); property tests for
  `emit(parse(emit(x)))` stability; semantic edit ops tested; CI green.

## M2 — Layout & rendering (class)

Deterministic auto-layout and the real painter for class diagrams.

- Layered graph layout (Sugiyama-style ranking, ordering, coordinate
  assignment), package clusters, edge routing with readable labels and
  multiplicities, arrowheads including diamonds/triangles, class compartment
  layout with wrapped multiline text and measured widths/heights.
- Modern dark theme tokens; pan, zoom, fit; hover/selection visuals. Read
  `.layout.json` pins and honour them; auto-place unpinned elements.
- Rendering via `pkg/ui` primitives (`v.canvas` limits → `v.tris` / layered
  drawing as needed); hit-testing maps pointer → element/connector.
- **Exit:** geometry/layout tests + determinism; headless UI scene tests where
  possible; real-window demo on golden fixtures; visual check by the human.

## M3 — Live preview & layout persistence

- `pkg/watch` integration with debounce; ignore own writes; external change →
  parse → reload path → re-render.
- `.layout.json` persistence for dragged/pinned positions; prune stale entries
  after successful save; auto-place new elements without disturbing pinned
  ones.
- Error state: broken/unsupported source shows diagnostics and keeps the last
  good render, never overwrites.
- **Exit:** automated pipeline test (write file → render model updates);
  manual live-reload check; sidecar round-trip tests.

## M4 — Canvas editing (class)

- Interactions: select, inline rename/relabel, add element, delete element,
  change element kind, add connector (drag handle or tool), edit connector
  label/kind/endpoints, delete connector, move nodes (from M3), undo/redo
  stack for semantic + layout ops.
- Each semantic edit emits canonical `.puml` changes immediately (atomic
  write); layout-only edits touch only `.layout.json`.
- **Exit:** every D8 edit works on the golden fixture and round-trips; clean
  diffs; editor tests through `ui.Scene`/state-machine tests; a human edit
  followed by an agent read is demonstrated.

## M5 — Review & handoff (files-first)

- Anchored comments: create on element/connector, list panel, open/resolved
  states, edit/delete, persist `.review.json`, regenerate `.review.md`.
- **Hand off to agent:** refresh digest (open comments by element + summary of
  human edits since last handoff) + paste-ready prompt to clipboard (or write
  prompt to a file and tell the user if clipboard is unavailable).
- Update `AGENTS.md` and add a short "how to respond to a handoff" doc.
- **Exit:** end-to-end dry run: 3 comments + 2 canvas edits → handoff → a
  second agent session (or scripted stand-in) edits the `.puml` from the
  digest alone → app shows the result live. Sidecar schema/version tests.

## M6 — Live collaborative merge

- Base snapshot management; parse base/local/remote; per-element + per-field
  merge; conflict records; conflict UI (per-field choices); delete/modify and
  add/add policies; opaque-line 3-way fallback via `pkg/diff`; orphan
  comments/positions tray.
- Atomic write of merged result; base update; watcher suppression; conflicts
  never silently resolved.
- **Exit:** golden + property tests: one-sided edits apply; disjoint field
  edits commute; conflicts never drop data; merged text re-parses to merged
  IR; interactive conflict scenario demonstrated (agent + human edit
  simultaneously).

## M7 — Agent-facing CLI

- `fascia` CLI: validate; inspect/list elements; `apply`/`patch` semantic ops
  (JSON or small command grammar) with diagnostics and non-zero exits on
  rejection; atomic all-or-nothing writes; a handshake
  (`wait-for-feedback` or review-status query) returning open comments/edits
  to an agent without copy-paste.
- Document in `AGENTS.md`; add a repo skill for agents if useful; CLI tests on
  both CI OSes.
- **Exit:** an agent can update the diagram and fetch feedback via CLI only;
  invalid edits rejected with readable diagnostics; no partial files.

## M8 — Sequence diagrams

- Subset for sequence diagrams: participants/lifelines, messages with kinds
  (sync/async/reply), fragments (`alt`/`opt`/`loop`/`ref`), activation bars,
  notes (render); parse/emit; dedicated layout (lifelines as columns, messages
  as ordered rows, fragment frames, activation rectangles); painter +
  hit-testing.
- Canvas edits per D9; merge support for sequence elements; golden fixtures;
  review anchors work on messages/participants.
- **Exit:** demo sequence diagram passes the same bar as class: round-trip,
  live preview, editing, merge, review.

## M9 — Hardening & distribution

- Performance targets on realistic diagrams (re-render after edit ≤ ~250 ms
  for ≤ 50 nodes; watch latency ≤ ~500 ms — tune with measurements).
- Robustness against malformed/large input; crash-free diagnostics; theme
  polish (light theme, tokens); packaging/release artifact (`blood build`),
  README/screenshots, onboarding docs.
- **Exit:** release checklist, tagged build, updated docs.

## Later / backlog (explicitly not committed)

Component/deployment/state/C4/activity/ER diagrams; OpenCode plugin / MCP tools
(live `diagram_review`-style blocking tool); SVG/PNG export; browser build via
`ui.web`/WASM; skinparam/theme parsing; multi-diagram overview; auto-update;
Windows ARM64.

## Roadmap rationale

- M1–M2 de-risk the core (text ↔ model ↔ picture) before interaction.
- M3 makes "watch the agent design" real with little code.
- M4–M5 complete the human side of the loop.
- M6 makes it collaborative; it depends on stable IDs, canonical emission and
  edit history from M1/M4.
- M7 upgrades handoff to machine-clean; M8 reuses the whole pipeline for a
  second diagram family; M9 hardens.
