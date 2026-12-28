# Live sync and collaborative merge

This document describes the target behaviour for watching the diagram file and
merging external agent writes with local human edits. The walking skeleton
implements only the first half: watch → reload → re-render (no local edits, no
merge, no base snapshot). Merge arrives in M6.

## Watching

- `pkg/watch` (`watch.Watch`) watches the diagram's parent directory with
  `Config { coalesce_ms: 50, gitignore: false, ignore: [".git", ".blood"] }`.
  The directory is computed by `fascia.io.parent_dir`, which accepts both `\`
  and `/` separators (`std.path.parent` follows the POSIX flavor and returns an
  empty parent for a Windows backslash path).
- Opening or attaching the watcher is checked: if it fails the app reports the
  failure and exits non-zero instead of running with a silently dead watcher
  (`fascia.io.open_watch` returns `Option<watch.Watch>`).
- The app polls non-blockingly (`next_batch(mut batch, 0)`) on a short UI timer
  (150 ms in the skeleton) so the UI thread never blocks. A blocking watcher
  thread with a UI wakeup can replace this if M9 measurements require it.
- The linear `watch.Watch` lives on `main`'s stack (the `ui.app.Runner` state
  must be `Discard`, which a linear handle is not) and is borrowed by the
  inline update closure; `AppState` holds only path, diagram and status.
- Events are filtered to the target file path (case-insensitive on Windows,
  normalized separators). Unrelated events are ignored.
- After a relevant event, the file is read once, parsed, laid out and the
  window redrawn. Latency target: visible within ~500 ms (skeleton: within
  ~1 s including the 50 ms coalesce window and 150 ms poll).

## Ignoring own writes

Whenever the app writes `.puml` (M4+), it records the BLAKE3/SHA content hash
of the bytes it wrote (self-write hash) after the atomic replace. When a watch
event fires, the app reads the file and compares its hash: equal means it was
our own write (or a no-op external write) and is ignored; different means an
external writer changed it and the merge path runs. Content comparison handles
Windows rename/replace event delays and duplicate events.

## Snapshots and the 3-way merge (target)

- **Base** = the last mutually agreed `.puml` snapshot: what the app last
  loaded or wrote. Kept in memory; optionally journaled in app-local cache for
  crash recovery. It is never stored in the repo.
- When an external write arrives: parse all three texts (base, local pending
  edits, remote file) with the subset-aware parser into per-element models.
- Merge per element (class/interface/enum, member, relation, package) with a
  field-level pass:
  1. Only one side changed a field → take it.
  2. Both changed different fields of the same element → combine.
  3. Both changed the same field differently → **conflict**: show a per-field
     choice (keep mine / take agent's / edit). Never silently resolve.
  4. Add/add with the same identity but different content → element-level
     conflict.
  5. Delete vs modify → ask the human.
- **Opaque/unsupported lines** fall back to a line-level 3-way merge
  (`pkg/diff` or equivalent); overlapping changes become conflict blocks in the
  UI.
- After resolution: atomically write the merged canonical `.puml` (temp file +
  replace), update base, record the self-write hash, re-render.
- Comments and pinned positions follow stable IDs. Deleted elements leave
  **orphaned** comments/positions in a tray for the human to resolve or prune;
  review content is never silently deleted.

## Comment and layout tracking

- `.review.json` comments and `.layout.json` pins key on element/connector IDs
  (alias or derived ID; see [file-formats.md](file-formats.md)).
- A comment whose anchor disappears is kept in the file with the anchor ID
  intact (status stays `open`) and listed as an orphan in the UI until the
  human resolves or removes it.
- A layout pin whose element disappears is pruned only after a successful
  parse + save; until then it is shown as an orphan.

## Pure-core invariants (M6 tests)

The merge engine is pure logic with no UI dependency so it can be
property-tested (`std.Tape` / `pkg/verify`):

1. **One-sided edits always apply.** If only local changed, remote equals base
   and the merged result equals local; symmetrically for remote.
2. **Disjoint field edits commute.** Changing different fields of the same
   element on both sides merges to the combination, independent of side order.
3. **Conflicts never drop data.** Same-field conflicting edits produce a
   conflict record carrying both candidate values; applying either choice or a
   custom edit yields a valid result.
4. **Re-parse stability.** The merged text parses to the merged IR
   (`parse(emit(merged_ir)) ≡ merged_ir` in the semantic sense, canonical
   output byte-stable on re-emit).
5. **Opaque-line safety.** Opaque lines from non-overlapping edits are all
   preserved; overlapping opaque edits are reported as conflicts, not lost.
6. **Idempotence.** Merging the advertised result again with the same inputs
   yields no further changes.
7. **Comments follow IDs.** No comment is lost or silently re-anchored across
   a merge; unresolved anchors become orphans.

## Failure behaviour

- Read/parse failure or malformed file: keep the last good render, show
  diagnostics, never write the file from the app. The watcher stays attached so
  fixing the file recovers automatically.
- Partial merge failure: do not write merged output until resolution is
  complete; keep base intact.
- Watcher errors (root deleted/moved): report in status; reattach when the
  directory/file returns (M3+).
