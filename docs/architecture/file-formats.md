# File formats and ownership

## Files for one diagram

For a diagram at `docs/architecture/feature/<slug>.puml`:

| File | Owner | Committed? | Purpose |
|---|---|---|---|
| `<slug>.puml` | Shared: agent + app (on human's behalf) | Yes | Canonical diagram meaning (PlantUML subset). |
| `<slug>.layout.json` | App only | Yes | Element positions pinned by the human; absent entries are auto-laid-out. |
| `<slug>.review.json` | App only | Yes | Canonical review comments (anchored, status). |
| `<slug>.review.md` | App (generated) | Yes | Human/agent-readable digest of open comments and recent edits. Never hand-edited. |

Viewport / pan / zoom is per-user UI state stored in app-local settings, never
in the repo. The app can open any `.puml`; the folder convention is just the
documented default for architecture docs.

## Text encoding and line endings

- UTF-8, LF line endings, trailing newline. `.gitattributes` enforces `eol=lf`.
- The `.puml` file is the contract: both sides read and write the same syntax.

## Stable identity

Sidecars and comments must survive agent edits:

1. **Explicit alias wins.** `class SessionStore as session_store` has ID
   `session_store`. `interface TokenSigner as token_signer` has ID
   `token_signer`.
2. **App-created elements always get an alias.**
3. **Alias-less elements** get the deterministic derived ID
   `kind:qualified-name` (for example `class:auth.SessionStore`).
4. Sidecars store the ID and optionally a last-known display name for recovery.
   The merge engine (M6) reconciles renamed elements using the last common
   snapshot; if it cannot, the change surfaces to the human.
5. **Deletion orphans, never deletes content.** Removing an element leaves
   orphaned comments/positions. The app shows orphans for the human to resolve
   or prune; it never silently deletes review content.

## Canonical emission

For canonical input, `parse → emit` must be byte-identical. Formatting is
deterministic so agent ↔ human round trips produce minimal diffs:

- `@startuml` first line, `@enduml` last line, one trailing newline.
- Elements use block form:
  `kind Name as alias {`, then one member per line indented two spaces, then `}`.
- Relations are one line:
  `Left ["card"] arrow ["card"] Right [ : label]`.
- Comments (`' ...`), blank lines and opaque lines are preserved verbatim in
  order.
- Where practical, semantic edits rewrite only affected lines; a full canonical
  rewrite is acceptable only if the invariants above hold.

The full grammar and formatting rules are in [plantuml-subset.md](plantuml-subset.md).

## Sidecar schemas (versioned)

All sidecars carry `"version": 1`. Readers must ignore unknown fields and
refuse versions they do not know rather than guessing.

### `<slug>.layout.json`

```json
{
  "version": 1,
  "positions": {
    "session_store": { "x": 120.0, "y": 80.0 }
  }
}
```

- Positions exist only for elements the human pinned or moved.
- Everything else is auto-placed deterministically.
- Entries for elements that no longer exist are pruned after a successful
  parse + save (their IDs may be listed in `.review.json` orphans if comments
  still point at them).
- Not implemented in the skeleton; arrives in M3.

### `<slug>.review.json`

```json
{
  "version": 1,
  "comments": [
    {
      "id": "c_0001",
      "anchor": { "target": "element", "id": "session_store" },
      "author": "human",
      "body": "Should this depend on TokenSigner, or is that a layering leak?",
      "status": "open",
      "created_at": "2026-12-28T18:00:00Z",
      "resolved_at": null
    }
  ]
}
```

- `anchor.target` is `"element"` or `"connector"`. Finer anchors (member/field)
  are a later refinement.
- `status` is `"open"` or `"resolved"`.
- Comment IDs are `c_` + zero-padded monotonic counter, unique within a file.
- In v1 comments are authored by the human in-app; agent replies live in chat.
  The CLI era (M7) adds structured replies and resolution.
- Not implemented in the skeleton; arrives in M5.

### `<slug>.review.md`

Generated, deterministic Markdown: header naming the diagram and generation
time, open comments grouped by anchored element/connector, then a summary of
human edits since the last handoff. The app regenerates it whenever comments
change or the human clicks **Hand off to agent**; it is never read back as
state.

## Ownership rules for agents

- Agents may **read** sidecars; agents must not **write** them.
- Agents edit `.puml` with normal text tools, keeping to the documented subset.
- Hand-edit summary JSON is out of scope for v1; the app owns it.

## Atomic writes

Any write the app makes to `.puml` or sidecars is all-or-nothing:

1. Write the full bytes to a temp file in the same directory
   (`<name>.tmp-<pid>-<counter>`).
2. Flush/close, then atomically replace the target (rename/replace).
3. On failure, remove the temp file and leave the original untouched.
4. Only after a successful write update the in-memory base snapshot and the
   watcher's self-write suppression hash.

Never write merged output until conflict resolution is complete. Never leave a
partially written `.puml`. The skeleton only reads files; atomic write helpers
arrive with M3/M4.
