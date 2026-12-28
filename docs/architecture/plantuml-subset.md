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
(`namespace fascia.core.plantuml`). Model: `src/core/ir.blood`.

## v0 — class diagrams (walking-skeleton scope)

The skeleton covers the structural core needed for the golden fixture:

### Framing

- First non-blank line is `@startuml`, last non-blank line is `@enduml`.
  Missing either is an error diagnostic.
- Lines outside the frame, and blank lines, are preserved as raw lines in
  order. Leading/trailing blank lines inside the frame are preserved too.
- Input is read as UTF-8 text; `\r\n` is tolerated on input and canonical
  output uses LF (`\n`), one trailing newline.

### Comments and opaque lines

- A line whose first non-space character is `'` is a comment, preserved
  verbatim.
- Any other line the parser does not recognize (for example `skinparam`,
  `!include`, `package`, `note`, `namespace`, stereotypes, member lines
  inside an unrecognized block) becomes an opaque `raw` line with a
  `Warning` diagnostic (`"unsupported line preserved"`). It is emitted
  verbatim.

### Elements

```
kind name [as alias] [{]
  member line
  ...
}
```

- `kind` is `class`, `interface`, `enum`, or `abstract class` (two words).
- `name` is one token (letters, digits, `_`, `.`, generic/qualified text with
  no spaces). `alias` is one token; it becomes the element **ID**.
- The opening `{` may be on the header line. With `{`, subsequent lines up to
  a line whose trimmed text is `}` are members. A blank line inside a body is
  ignored. Members are stored as trimmed text lines; their internal syntax
  (visibility, fields vs methods, generics) is not interpreted in v0.
- An element header without `{` declares an empty element.
- Alias-less elements get the derived ID `kind:name` (for example
  `class:SessionStore`; `abstract class:Foo`).

Canonical element formatting:

```
interface TokenSigner as token_signer {
  +sign(claims: Claims): Token
  +verify(token: Token): Result<Claims, SignError>
}
```

Two-space member indent, opening `{` on the header line, closing `}` alone on
its line, always block form (even for empty elements). Original blank lines
inside bodies are not part of canonical output.

### Relations

```
endpoint [ "left-card" ] arrow [ "right-card" ] endpoint [ : label ]
```

- `endpoint` is an element name or alias (single token, no spaces).
- Cards are double-quoted tokens (`"1"`, `"*"`, `"0..1"`); stored without quotes.
- `arrow` is one of:
  `-->`, `<--`, `..>`, `<..`, `--`, `..`, `<|--`, `--|>`, `<|..`, `..|>`,
  `o--`, `--o`, `*--`, `--*`, `o..`, `..o`, `*..`, `..*`.
- Optional ` : label` — the colon must be surrounded by spaces; the label is
  the trimmed remainder of the line and may contain spaces.

Canonical relation formatting (single spaces, cards quoted, label after ` : `):

```
SessionStore "1" o-- "*" Session : stores
SessionStore --> TokenSigner : verifies with
TokenSigner <|.. HmacSigner
HmacSigner ..> Claims : signs
```

Relation endpoints are validated after parsing: an endpoint that matches no
element name or alias produces a `Warning` diagnostic. The relation is still
kept in the model and re-emitted; layout ignores unresolved edges.

### Diagnostics

`Diagnostic { line, severity, message }` with `line` 1-based:

- `Error`: missing `@startuml` / `@enduml`, unclosed element block.
- `Warning`: unsupported line preserved as opaque, malformed element or
  relation header (falls back to opaque), unresolved relation endpoint.

The parser never traps on arbitrary input.

### Accepted / rejected examples

Accepted (canonical):

```
@startuml
class Session as session {
  +id: SessionId
  +isExpired(now: Instant): bool
}
SessionStore "1" o-- "*" Session : stores
@enduml
```

Accepted but non-canonical (re-emitted canonically):

```
@startuml
class   Session   as   session   {
      +id: SessionId
}
SessionStore   o--   Session:stores
@enduml
```

Re-emits with single spaces between header tokens, two-space member indent, and
` : stores` label spacing.

Rejected as subset syntax (preserved as opaque + diagnostic, not dropped):

```
@startuml
skinparam shadowing false
package auth {
  class Session
}
@enduml
```

Planned after the skeleton (M1): packages/namespaces, notes (render-only),
stereotype annotations, visibility/static/abstract member parsing, relation
multiplicities with qualified names, and richer canonicalization. Until then
these stay opaque and safe.

## Planned sequence subset (M8 sketch)

Not parsed in v0. Target syntax:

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
- `examples/golden-path.puml` — full illustrative mock-up from the plan,
  kept as the target fixture for M1+ (not all lines are in the v0 subset yet;
  check `docs/architecture/plantuml-subset.md` before using it as a round-trip
  golden).
