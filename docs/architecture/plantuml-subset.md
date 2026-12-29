# PlantUML subset

Fascia understands a **versioned subset** of PlantUML, not all of it. The
subset is defined by this document and the golden files in `examples/`.

Guiding rules:

- **Never drop source.** Any line outside the subset is preserved verbatim as
  an *opaque* line and reported as a diagnostic. It is re-emitted unchanged.
- **Canonical round-trip.** For canonical input, `parse → emit` is
  byte-identical. For non-canonical subset input, emission is canonical and
  semantically equivalent.
- **Comments preserved.** Comment, blank and opaque lines keep their relative
  order and exact text.

Implementation: `src/core/plantuml/parse.blood` and `emit.blood`
(`namespace fascia.core.plantuml`). Model: `src/core/ir.blood`
(`namespace fascia.core.ir`).

## Class diagrams (M1 expanded subset)

The class subset covers packages/namespaces, stereotypes, classified members,
semantic relation kinds, and render-only notes.

### Framing

- First non-blank line is `@startuml`, last non-blank line is `@enduml`.
  Missing either is an error diagnostic.
- Lines outside the frame, and blank lines, are preserved as raw lines in
  order. Leading/trailing blank lines inside the frame are preserved too.
- Input is read as UTF-8 text; `\r\n` is tolerated on input and canonical
  output uses LF (`\n`), one trailing newline.

### Comments and opaque lines

- A line whose first non-space character is `'` is a comment, preserved
  verbatim. This rule applies at item level (top level and inside package
  blocks); inside an element body, every non-blank line other than the closing
  `}` is a member line stored as trimmed text, so a `'`-prefixed line there
  becomes member text (see Members) rather than being preserved as a comment.
- Blank lines are preserved as blank raw lines in order.
- Any line the parser does not recognize (for example `skinparam`, `!include`,
  a floating or aliased note, a note connector, malformed headers or
  stereotypes, sequence syntax) becomes an opaque `raw` line with a
  `Warning` diagnostic (`"unsupported line preserved"`). It is emitted
  verbatim.
- Inside packages, comments, blank lines and opaque lines remain `Raw` items
  in their exact order and original text between the package markers.

### Packages and namespaces

```
(package | namespace) name [<<stereotype>>...] [as alias] [{]
  ...
}
```

- `package` and `namespace` are synonymous block kinds; both support aliases,
  stereotypes and nested blocks. Both keywords are preserved canonically.
- `name` is one token. `alias` is one token; it becomes the package **ID**.
- Stereotypes (`<<name>>`) may appear before or after `as alias`, in source
  order. They are stored without the `<< >>` guillemets.
- A header ending in `{` opens a block closed by a line whose trimmed text is
  `}`. The closing line is recorded on the `PackageEnd` item.
- A bare header without `{` declares an empty package; canonical output writes
  it as an empty block (`package Name {\n}\n`).
- `qualified_name` joins enclosing package names and this package name with
  `.` (package names, not aliases). The enclosing path is the package stack.
- Package IDs use the explicit alias when present, otherwise
  `<kind.tag()>:<qualified_name>` (`package:auth` or
  `namespace:auth.internal`).
- An unclosed package at end of file reports an `Error`
  (`"unclosed package block"`) at its header line, keeps the package and its
  contents, and emits a synthesized closing brace.
- A stray `}` at top level is not a package close: it stays opaque with the
  usual warning.

### Elements and stereotypes

```
kind name [<<stereotype>>...] [as alias] [<<stereotype>>...] [{]
  member line
  ...
}
```

- `kind` is `class`, `interface`, `enum`, or `abstract class` (two words).
- `name` is one token (letters, digits, `_`, `.`, generic/qualified text with
  no spaces). `alias` is one token; it becomes the element **ID**.
- One or more `<<stereotype>>` tokens may appear before or after `as alias`.
  They are stored without guillemets in source order. A malformed or unclosed
  stereotype header is not in the subset: it falls back to an opaque line with
  the usual warning.
- With `{`, subsequent lines up to a line whose trimmed text is `}` are
  members. A blank line inside a body is ignored. An element header without
  `{` declares an empty element.
- Elements inside packages record the enclosing package path (`package_path`,
  empty at top level) and `qualified_name` (`auth.Session`,
  `auth.internal.Token`).
- Alias-less elements get the derived ID `kind:qualified_name` (for example
  `class:SessionStore`, `class:auth.internal.Token`,
  `abstract-class:Foo`). Explicit aliases win over derived IDs.

Canonical element formatting places stereotypes after the name and before the
alias, always uses block form (even for empty elements), and indents members
two spaces beyond the element header:

```
interface TokenSigner as token_signer {
  +sign(claims: Claims): Token
  +verify(token: Token): Result<Claims, SignError>
}
```

### Members

Each non-blank member line is stored as trimmed text with classification
metadata; the original trimmed text (including internal spacing) is preserved
verbatim for emission:

- Optional visibility prefix: `+` public, `-` private, `#` protected, `~`
  package-private; no prefix means visibility is unspecified.
- Optional leading `{static}` and/or `{abstract}` markers, in either order
  with flexible whitespace between markers and the signature.
- `kind` is `method` when the remaining signature contains `(`, otherwise
  `field`. Enum constants without `(` classify as fields.
- Member metadata is classification only; there is no full signature/type AST
  in this milestone.

Canonical member lines keep the two-space member indent per nesting depth and
preserve the trimmed text exactly:

```
class Session as session {
  +id: SessionId
  +{static} counter: int
  +{abstract} expire(): ()
}
```

### Relations

```
endpoint [ "left-card" ] arrow [ "right-card" ] endpoint [ : label ]
```

- `endpoint` in source is an element name, explicit alias (the explicit alias
  is the element ID), or qualified name only: a single token with no spaces
  and no colon. Derived IDs such as `class:Foo` or `package:auth` cannot be
  written as source references; a colon-containing token falls back to an
  opaque line with the usual warning. Qualified endpoints resolve inside
  packages.
- Cards are double-quoted tokens (`"1"`, `"*"`, `"0..1"`); stored without
  quotes.
- `arrow` is one of the documented arrows and determines the semantic
  `RelationKind`:

| Arrow(s) | Kind |
|---|---|
| `<\|--`, `--\|>` | Extension |
| `<\|..`, `..\|>` | Realization |
| `o--`, `--o`, `o..`, `..o` | Aggregation |
| `*--`, `--*`, `*..`, `..*` | Composition |
| `-->`, `<--`, `--` | Association |
| `..>`, `<..`, `..` | Dependency |

- Optional ` : label` — the colon must be surrounded by spaces; the label is
  the trimmed remainder of the line and may contain spaces.
- Any relation line containing `{` or `}` anywhere — including the label (for
  example `a --> b : uses {x}`) — is outside the subset and falls back to an
  opaque line with `unsupported line preserved`.

Canonical relation formatting (single spaces, cards quoted, label after ` : `):

```
SessionStore "1" o-- "*" Session : stores
SessionStore --> TokenSigner : verifies with
TokenSigner <|.. HmacSigner
HmacSigner ..> Claims : signs
```

Relation endpoints are validated after parsing: an endpoint that matches no
element name, explicit alias (ID), or qualified name produces a `Warning`
diagnostic (`unknown element '<name>' in relation`). Lookup internally also
accepts derived IDs, but source syntax cannot express them. The relation is
still kept in the model and re-emitted; layout ignores unresolved edges.

### Notes (render-only)

Supported notes are anchored inline notes and anchored block notes:

```
note <left|right|top|bottom> of <target> : <text>
```

```
note <left|right|top|bottom> of <target>
  block line
  ...
end note
```

- `<target>` anchors to an element or package by name, explicit alias (ID), or
  qualified name only: a single token with no spaces and no colon (same colon
  restriction as relation endpoints; derived IDs cannot be written here).
- Inline notes store one trimmed text line.
- Block lines are trimmed; blank lines are preserved as empty lines in the
  note. The closing `end note` line is recognized after trimming.
- Any note header line containing `{` or `}` anywhere — including inline note
  text (for example `note right of a : use {static}`) — is outside the subset
  and falls back to an opaque line with `unsupported line preserved`. Block
  note body lines are not subject to this check.
- Notes are render-only in this milestone and have no layout impact.
- An unclosed note block at end of file reports an `Error`
  (`"unclosed note block"`) at its header line and still keeps the note.
- After parsing, note anchors are validated against elements and packages. An
  unresolved anchor produces a `Warning` (`unknown note target '<name>'`) and
  the note is retained.
- Floating notes (`note "text" as N1`) and note connectors/aliases are outside
  the subset: they stay opaque with the usual warning.

Canonical notes place inline text after ` : ` on one line. Block note lines
are indented two spaces beyond the note header and empty lines have no trailing
spaces; `end note` sits at the note header indent.

### Canonical emission

- `@startuml` first line, `@enduml` last line, LF line endings, one trailing
  newline.
- Package nesting adds two spaces of indentation per depth. Package headers,
  closing braces, elements, relations and notes sit at their current depth.
- Element headers use `kind Name <<stereotype>>... as alias {`, the opening
  `{` on the header line, members indented two spaces beyond the element, and
  the closing `}` on its own line at the element depth. Elements are always
  emitted in block form, even when empty.
- Package headers use `package|namespace Name <<stereotype>>... as alias {`;
  empty blocks emit `{\n}\n`.
- Relations use single spaces, quoted multiplicities and ` : label`.
- Inline notes emit on one line; block notes emit indented trimmed lines and
  `end note`.
- Raw items (comments, blanks, opaque lines) are emitted verbatim without
  re-indentation.

For canonical input, `parse → emit` is byte-identical; non-canonical subset
input re-emits canonically and remains stable across repeated round-trips.

### Diagnostics

`Diagnostic { line, span, severity, message }`. `line` is 1-based (0 for
file-level diagnostics) and kept in sync with `span.start_line` when located.
`span` is:

```blood
pub struct Span {
    pub start_line: u32,
    pub start_col: u32,
    pub end_line: u32,
    pub end_col: u32,
}
```

Lines and byte columns are 1-based; `end` is exclusive. The zero span
`{0, 0, 0, 0}` means "no location".

Span coverage rules:

- **Single-line diagnostics** on line L span the trimmed content of the line:
  `start_line = end_line = L`, `start_col = leading_whitespace_bytes + 1`
  (bytes, not display columns), and
  `end_col = start_col + trimmed_byte_length`. Leading indentation and trailing
  whitespace are excluded. Input is split on LF and `\r` is stripped from each
  line before measuring, so CRLF columns/lengths exclude the carriage return.
  This applies to unexpected `@startuml`, unexpected `@enduml` preserved, line
  outside frame, unsupported line preserved, unresolved relation endpoints
  (spanning the relation line) and unresolved note targets (spanning the note
  header line, including block note headers).
- **Unclosed block diagnostics** (`unclosed element block`, `unclosed note
  block`, `unclosed package block`, whether found at EOF or by `@enduml`
  inside an open block) span from the block header's first content column
  through the last source content line: `start_line = header_line`,
  `start_col = leading_whitespace_bytes(header line) + 1`,
  `end_line = last content line number` (excluding a single trailing newline
  terminator), `end_col = byte length of that line (CR stripped) + 1`.
- **Whole-file diagnostics** (`missing @startuml`, `missing @enduml`) use
  `line = 0` and the zero span `{0, 0, 0, 0}`.

Messages and severities:

- `Error`: missing `@startuml` / `@enduml`, unexpected `@startuml`, line
  outside frame, unclosed element block, unclosed package block, unclosed note
  block.
- `Warning`: unsupported line preserved as opaque, unexpected `@enduml`
  preserved, malformed element/package/note/relation header (falls back to
  opaque), unresolved relation endpoint, unresolved note target.

The parser never traps on arbitrary input. Semantic edit diagnostics
(`fascia.core.edit`) reuse `Diagnostic` with `.Error` severity and follow the
same line/span conventions; see [editing.md](editing.md).

### Accepted / rejected examples

Accepted (canonical):

```
@startuml
' auth subsystem
package auth <<layer>> as auth_pkg {
  class Session <<entity>> as session {
    +id: SessionId
    +{static} counter: int
    +{abstract} expire(): ()
  }
  namespace internal <<infra>> {
    class Token <<entity>> {
      ~tokenId: str
    }
  }
  note right of session : In memory only
  note bottom of auth
    render-only
  end note
}
session "1" o-- "*" auth.internal.Token : issues
@enduml
```

Accepted but non-canonical (re-emitted canonically):

```
@startuml
package   auth   <<layer>>   as   auth_pkg   {
  class   Session   as   session   <<entity>>   {
      +id: SessionId
      +  kept   spacing : int
  }
  note bottom of auth
        render-only
  end note
}
@enduml
```

Re-emits with single spaces in headers, stereotypes moved after the name
before `as`, two-space nesting/member indentation, and trimmed note block
lines.

Rejected as subset syntax (preserved as opaque + diagnostic, not dropped):

```
@startuml
skinparam shadowing false
class Broken <<entity
note "floating" as N1
@enduml
```

## Planned sequence subset (M8 sketch)

Not parsed yet. Target syntax:

```
@startuml
participant "Browser" as browser
participant API as api
activate api
browser -> api : POST /login
alt success
  api --> browser : 200 OK
else failure
  api --> browser : 401
end
deactivate api
@enduml
```

Families: participants/lifelines (`participant`, `actor`, `boundary`, ...),
messages with kinds (sync `->`, async `->>`, reply `-->`), fragments
(`alt`/`else`/`opt`/`loop`/`ref`/`end`), activation bars (`activate`/
`deactivate`, `+`/`-`), notes render-only. Sequence syntax will be documented
and gated by golden fixtures before implementation; unknown lines keep the
opaque-line policy.

## Golden fixtures

- `examples/skeleton.puml` — canonical walking-skeleton fixture (trimmed
  auth subsystem). `parse → emit` byte-identical; layout invariants; live
  reload demo.
- `examples/golden-path.puml` — full illustrative mock-up from the plan.
  Parses cleanly with zero diagnostics and round-trips byte-identically
  under the expanded class subset.
- `examples/subset-canonical.puml` — the accepted canonical example above
  (packages, stereotypes, classified members, relation kinds, inline and
  block notes). Parses with zero diagnostics and round-trips
  byte-identically; the comment survives verbatim.
- `examples/subset-noncanonical.puml` — the accepted but non-canonical
  example above. Re-emits to the canonical golden text with preserved IR
  semantics and is stable across repeated round-trips.
- `examples/subset-rejected.puml` — the rejected subset-syntax example
  above (opaque `skinparam`, malformed stereotype header and floating
  note). Lines are preserved verbatim in order with one warning per line
  and emitted unchanged.

Round-trip, semantic-preservation, comment/opaque-preservation and
`std.Tape` property coverage for these fixtures lives in
`src/core/plantuml/emit_tests.blood`.
