# Semantic editing

`fascia.core.edit` (`src/core/edit.blood`) is the M1 semantic edit layer over
the parsed IR. It turns structured operations into an updated `Document`
without touching source text directly; callers then feed that document to
`fascia.core.plantuml.emit_document` (`src/core/plantuml/emit.blood`) to obtain
canonical PlantUML text.

```
EditOp / wrapper → apply_edit(Document, op) → Result<Document, Vec<Diagnostic>>
                                              └→ emit_document(Document) → canonical .puml
```

The edit API is pure and immutable: every function takes its `Document` and
operation by read borrow, never mutates the caller's document, and returns an
owned `Result<Document, Vec<Diagnostic>>`. On failure no partial edits are
applied; the error list always contains exactly one `Diagnostic` with severity
`.Error`. On success the returned document is a new copy with only the
operation's changes, so reparsing its canonical emission yields an equivalent
document and emitting again is stable.

> **Status:** the public edit API is implemented and tested but is not yet
> wired into the application or CLI (that arrives with M4/M7). Because the
> exports are `pub` ahead of their callers, the repository root
> `blood-lint.json` allows `unwired_export` so `blood lint` stays clean. Remove
> that allowance when the app/CLI starts consuming the API.

## Public surface

```blood
pub enum EditOp {
    Rename { target: str, new_name: str },
    AddElement {
        kind: fascia.core.ir.ElementKind,
        name: str,
        alias: Option<str>,
        stereotypes: Vec<str>,
        members: Vec<fascia.core.ir.Member>,
        package: Option<str>,
    },
    RemoveElement { target: str },
    Connect {
        left: str,
        right: str,
        kind: fascia.core.ir.RelationKind,
        left_card: Option<str>,
        right_card: Option<str>,
        label: Option<str>,
    },
    Retype { target: str, new_kind: fascia.core.ir.ElementKind },
}
```

`apply_edit(doc, op)` dispatches the enum. Thin convenience wrappers with the
same read-borrow style delegate to it:

- `rename_element(doc, target, new_name)`
- `add_element(doc, kind, name, alias, stereotypes, members, package)`
- `remove_element(doc, target)`
- `connect(doc, left, right, kind, left_card, right_card, label)`
- `retype_element(doc, target, new_kind)`

All of them return `Result<Document, Vec<Diagnostic>>`.

## Target and package resolution

- **Element targets** (`target`, `left`, `right`) resolve with
  `Document.find_element_index` semantics: a token matching an element's
  display name, explicit alias/id, or qualified name, with the first match in
  element order. Derived IDs such as `class:Foo` also resolve through the same
  lookup, though canonical source references use names, aliases or qualified
  names.
- **Packages** (`AddElement.package`) resolve with
  `Document.find_package_index` semantics: matching a package's name, alias/id
  or qualified name, first match in package order.

## Validation and diagnostics

Edit failures use the same `Diagnostic` type as parser diagnostics
(`line`, `span`, `severity`, `message`) with severity `.Error`:

- Errors **about an existing resolved target element** (invalid new name or
  collision in `Rename`, collision in `Retype`) carry the target element's
  line and a line-only empty span: `line == element.line`,
  `span == { start_line: line, start_col: 1, end_line: line, end_col: 1 }`.
- **All other edit errors** carry `line == 0` and the zero span
  `{ 0, 0, 0, 0 }` (no source location).

Header-name validation (rename `new_name`, add `name` and `alias`): non-empty,
a single token with no whitespace (space, tab, newline, carriage return), no
`"`, `{`, `}`, `:`, `<<` or `>>`, and must not start with `'` or `@`.

Endpoint token validation (connect `left`/`right`): non-empty single token
with no whitespace and no `"`, `{`, `}`, `:`; must not start with `'` or `@`.

### `Rename`

- Unknown target → `unknown element '<target>'` (line 0, zero span).
- Invalid `new_name` → `invalid element name '<new_name>'` (target line,
  line-only span).
- The new qualified name is `new_name` at top level, otherwise the element's
  `package_path` joined with `.` plus `new_name`.
- The new ID is the existing explicit alias when present; otherwise it is the
  derived ID `fascia.core.ir.element_id(kind, new_qualified_name, None)`
  (`<kind-tag>:<qualified-name>`).
- Collision with any **other** element or any package (by `id` or
  `qualified_name`) → `name '<new_name>' is already in use` (target line,
  line-only span). Renaming an element to its own current name succeeds as a
  no-op.
- Updates the element's `name`, `qualified_name` and `id`; the explicit alias,
  members, stereotypes, package path and source line are preserved.
- References are rewritten across all items, including inside packages:
  relation `left`/`right` and note `target` tokens equal to the old display
  name become `new_name`, and tokens equal to the old qualified name become the
  new qualified name. Explicit alias/id tokens are left untouched. Raw,
  comment, blank and opaque lines are preserved in order.

Example:

```plantuml
@startuml
class SessionStore as session_store {
}
SessionStore --> TokenSigner : verifies
note right of SessionStore : holds sessions
@enduml
```

`rename_element(doc, "SessionStore", "Store")` emits:

```plantuml
@startuml
class Store as session_store {
}
Store --> TokenSigner : verifies
note right of Store : holds sessions
@enduml
```

### `RemoveElement`

- Unknown target → `unknown element '<target>'` (line 0, zero span).
- Removes the element item and cascades:
  - every relation whose `left` or `right` equals the removed element's
    `name`, `id`, or `qualified_name`;
  - every note whose `target` equals that name, id, or qualified name.
- Packages are preserved even if they become empty. Other elements, relations,
  notes, and all raw (blank/comment/opaque) items keep their relative order and
  source line numbers.

Example:

```plantuml
@startuml
class Session as session {
}
class Token as token {
}
Session --> Token : owns
note right of session : memo
@enduml
```

`remove_element(doc, "session")` emits:

```plantuml
@startuml
class Token as token {
}
@enduml
```

### `AddElement`

Validation runs in this order (all line 0, zero span):

1. invalid `name` → `invalid element name '<name>'`
2. invalid `alias` → `invalid alias '<alias>'`
3. invalid stereotype (non-empty single token, no whitespace, no `<` or `>`)
   → `invalid stereotype '<s>'`
4. invalid member (`member.text` non-empty, equal to its own trim, no newline
   or carriage return, and not `"}"`) → `invalid member '<text>'`

Then:

- `package: None` appends a top-level element item at the end of `doc.items`
  with an empty `package_path` and `qualified_name = name`.
- `package: Some(ref)` resolves the package (first match); unknown →
  `unknown package '<ref>'` (line 0, zero span). The new element's
  `package_path` is the target package's path including its own name, and its
  `qualified_name` is `${target_pkg.qualified_name}.${name}`. The element item
  is inserted immediately before the `PackageEnd` that closes the selected
  package, respecting nesting (never inside a nested package's closing brace).
- The new ID is `fascia.core.ir.element_id(kind, qualified_name, alias)`
  (explicit alias wins, otherwise derived ID). Its source `line` is `0`.
- Collision with any existing element or package by `id` or
  `qualified_name` → `name '<name>' is already in use` (line 0, zero span).
- `kind`, `name`, `alias`, `stereotypes`, `package_path`, `qualified_name`,
  `id` and supplied member metadata (text, visibility, kind, static/abstract
  flags) are copied as structured fields directly into the `Element`, without
  reparsing member text.

Example inside a package:

```plantuml
@startuml
package auth {
  class Session as session {
  }
}
@enduml
```

`add_element(doc, .Class, "Token", .Some("token"), ["entity"], [], .Some("auth"))`
emits:

```plantuml
@startuml
package auth {
  class Session as session {
  }
  class Token <<entity>> as token {
  }
}
@enduml
```

### `Connect`

Validates in this exact order (first failure wins; all line 0, zero span):

1. invalid `left` → `invalid endpoint '<left>'`
2. unknown `left` → `unknown element '<left>'`
3. invalid `right` → `invalid endpoint '<right>'`
4. unknown `right` → `unknown element '<right>'`
5. invalid `left_card` (non-empty, no whitespace, no `"`) →
   `invalid cardinality '<c>'`
6. invalid `right_card` → `invalid cardinality '<c>'`
7. invalid `label` (non-empty, equal to its own trim, no `{`/`}`, no newline or
   carriage return) → `invalid label '<l>'`

The relation's canonical arrow is chosen from `RelationKind`:

| `RelationKind` | Canonical arrow |
|---|---|
| `Association` | `-->` |
| `Dependency` | `..>` |
| `Aggregation` | `o--` |
| `Composition` | `*--` |
| `Extension` | `<|--` |
| `Realization` | `<|..` |

The relation is built with the given endpoints, cardinalities, label and
`line = 0`, and appended at the end of `doc.items` (emitted after trailing
comments/opaque lines, inside `@startuml`/`@enduml`).

Example:

```plantuml
@startuml
class A {
}
class B as b {
}
@enduml
```

`connect(doc, "A", "b", .Composition, .Some("1"), .Some("0..*"), .Some("owns parts"))`
emits:

```plantuml
@startuml
class A {
}
class B as b {
}
A "1" *-- "0..*" b : owns parts
@enduml
```

### `Retype`

- Unknown target → `unknown element '<target>'` (line 0, zero span).
- The new ID is recomputed as `element_id(new_kind, qualified_name, alias)`:
  an explicit alias is stable across retype; an alias-less element gets a
  derived ID using the new kind's tag (`class:`, `interface:`, `enum:`,
  `abstract-class:`).
- Collision with any **other** element or package by `id` or
  `qualified_name` against the new ID → `name '<element.name>' is already in
  use` (target line, line-only span).
- Only `kind` and `id` change. Name, alias, stereotypes, members, package path,
  line number, relations and notes are preserved. Retyping to the same kind is
  a no-op success.

Example:

```plantuml
@startuml
class Plain {
}
@enduml
```

`retype_element(doc, "Plain", .Interface)` emits:

```plantuml
@startuml
interface Plain {
}
@enduml
```

## Canonical emission and round-trips

Edits operate exclusively on the structured `Document`; they never splice
source text. Callers emit through `fascia.core.plantuml.emit_document`, which
produces canonical PlantUML: `@startuml`/`@enduml` framing, LF endings, block
form elements and packages, two-space nesting/member indentation, single-space
relations with quoted cardinalities, canonical stereotype/alias ordering, and
raw/comment/opaque lines preserved verbatim in order. The emitted text
reparses cleanly (unless it intentionally contains preserved opaque syntax) and
is stable under repeated parse → emit.

## Tests

- `src/core/edit_tests.blood` covers every `EditOp` variant and each
  convenience wrapper: target resolution by name/alias/qualified name, rename
  reference rewriting and immutable input, remove cascades and preserved raw
  items/empty packages, add validation order/collisions/package insertion at
  each nesting depth and structured member metadata, connect validation
  order/canonical arrows/cardinalities/labels, retype derived-ID behavior, and
  canonical emit + reparse stability.
- `src/core/plantuml/parse_tests.blood` covers parser diagnostic spans:
  single-line trimmed-content spans (including indentation and CRLF), unclosed
  block header-to-EOF spans, file-level zero spans, and unresolved
  relation/note header spans.
