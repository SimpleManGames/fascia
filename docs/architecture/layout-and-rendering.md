# Layout and rendering

The layout engine is pure Blood with no UI dependency
(`namespace fascia.core.layout`), so it is deterministic and testable without a
window. Painting lives in `fascia.app` and consumes only the computed geometry
and theme tokens.

## Skeleton layout (v0)

The walking skeleton uses a deterministic layered layout, a deliberately
simple ancestor of the M2 Sugiyama-style design:

1. **Nodes.** Every parsed element becomes a node in document order.
   Relations resolve endpoints via `Document.find_element_index`, which
   matches element display name, alias/ID, or qualified name.
2. **Node size.** Width = `max(MIN_W, 2*PAD_X + max_line_chars * CHAR_W)`
   where `max_line_chars` is the longest of the element name and its member
   lines. Height = `HEADER_H + max(1, member_count)*MEMBER_H + BOTTOM_PAD`.
   These are constants (no real font measurement yet): `MIN_W = 150`,
   `PAD_X = 18`, `CHAR_W = 7.6`, `HEADER_H = 34`, `MEMBER_H = 22`,
   `BOTTOM_PAD = 10`. M2 replaces estimates with measured text.
3. **Layers (ranks).** Initialise every node's layer to 0. Relax every
   relation edge `left → right` with `layer[right] = max(layer[right],
   layer[left] + 1)` for at most `node_count` passes, stopping early when
   stable. This is longest-path ranking; cycles are bounded by the pass limit
   and are a documented v0 limitation.
4. **Ordering and coordinates.** Within a layer nodes keep document order and
   are placed left to right separated by `COL_GAP = 44`. Each layer is centred
   horizontally against the widest layer. Layers stack top to bottom separated
   by `ROW_GAP = 52`. All geometry is finite, starts at `(0, 0)` and fits in
   `bounds = (0, 0, max_row_width, total_height)`.
5. **Edges.** For each resolved relation, the edge is the segment between the
   two box centres clipped to each box's border (ray/rectangle intersection).
   The resulting endpoints and the relation's arrow/label/cards are stored on
   the `Edge`. Unresolved relations are skipped (the parser already emitted a
   warning diagnostic). Self-relations and coincident points are not drawn.
6. **Pins (M3).** `.layout.json` positions override auto-placed coordinates
   for pinned elements; unpinned elements are auto-placed around them.

Geometry types: `Point { x, y }`, `Rect { x, y, w, h }`, `f64` coordinates.

### Tests (skeleton)

- Determinism: two layouts of the same document are identical.
- Invariants on the fixture: every node finite and inside bounds; no two node
  boxes overlap; every edge endpoint lies on its source/target box boundary;
  at least one edge exists for the fixture.

## Painting (`pkg/ui`)

The window is a `ui.app.Runner` app with one dark standard window:

- Root `col`: title/status line + a `scroll` containing a fixed-size `stack`.
- Inside the `stack`, **all marks are emitted before the single child leaf**:
  - `v.paint_rect(ui.PaintRect { at, fill, radius, border_w, border_color })`
    for node cards (rounded, surface fill, kind-coloured border).
  - `v.paint_text(text, ui.PaintText { at, color, font, pin_x, pin_y })` for
    the element name (centred header), member lines (left-aligned), relation
    labels and multiplicities. `pin`/`at` are local to the stack; padding is
    applied by translating layout coordinates.
  - `v.canvas_static("wires", size) { mut c => ... }` paints connector lines
    and arrowheads (`c.line`, `c.tri_solid`) in the same local coordinates.
  Paint order from `pkg/ui`: `paint_rect` fills/borders, then text runs, then
  child leaves — so connectors sit above cards and text stays readable.
- Window size: 1120×760; content is scrollable when larger than the window.

### Theme tokens (dark-first, v0)

| Token | Value | Use |
|---|---|---|
| background | `#0E1116` | Window/scroll background |
| surface | `#161B22` | Node card fill |
| border | `#30363D` | Subtle chrome |
| text | `#E6EDF3` | Primary text |
| muted | `#8B949E` | Edge lines, labels, secondary text |
| accent | `#58A6FF` | Class border, app accent |
| interface | `#D2A8FF` | Interface border |
| enum | `#7EE787` | Enum border |
| abstract | `#FFA657` | Abstract class border |
| edge | `#7D8590` | Connector strokes and arrowheads |

These live in one place (`fascia.app` paint constants) now; M2 promotes them
to named theme tokens including a light theme later.

## `pkg/ui` constraints confirmed in Phase 0

- `v.canvas` caps at **256 strokes and 128 triangles per call**; extras are
  dropped and counted. The skeleton fixture is tiny; M2 must split large
  diagrams across primitives or use `v.tris` for larger meshes.
- `v.paint_rect` / `v.paint_text` marks attach to an open `row`/`col`/`stack`
  and must be emitted **before any child node** of that group. Text marks
  render after paint_rect marks and before children.
- `v.canvas_static` takes a paint closure `|mut c| -> ()`; it is not driven by
  time (use `v.canvas` for drift).
- `ui.app.Runner.open::<u64, Msg>()` + `r.next(mut state, shell, draw, update)`
  returns `false` when the runner should exit. `update` has signature
  `(mut S, move Msg, mut ui.Cmds<Msg>) -> ()`; after every message the runner
  redraws the active window. `r.is_open(0)` reports whether the window opened;
  `Cmds.quit()` exits cleanly (`Runner.close()` on the way out).
- `ui.app.run` does not send an initial message, so the skeleton uses
  `Runner` with `sh.every("watch-poll", 150ms, .Poll)` declared in the shell
  callback and `sh.window(0, title, w, h)`.
- State passed through `Runner.next` must be `std.Storable`; a struct holding
  `Option<watch.Watch>` qualifies. The watch is closed in `main` after the
  loop.
- Headless tests: `ui.Scene` + `ui.FakeShell` + `ui.OutlineText`; real-window
  visual checks are manual canaries.

## Performance targets (M9)

- Re-render after an edit ≤ ~250 ms for ≤ 50 nodes.
- Watch-to-screen latency ≤ ~500 ms. The skeleton polls at 150 ms with 50 ms
  coalescing; measurements in M9 decide whether a blocking watcher thread with
  a UI wakeup is needed.
