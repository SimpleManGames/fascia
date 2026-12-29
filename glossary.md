# Glossary

Project-specific terms used across Fascia docs and code. Generic PlantUML
vocabulary (class, member, package, stereotype, note, and similar) is not
redefined here.

## IR (Intermediate Representation)

The in-memory model defined in `src/core/ir.blood` (`namespace
fascia.core.ir`) and shared by the parser, emitter, layout, and UI. A
`Document` carries ordered `Item`s plus diagnostics. `.puml` text remains the
canonical source of design meaning; the IR is a lossless working view of the
documented subset plus preserved raw source.

## Documented subset

The explicitly supported PlantUML grammar defined in
`docs/architecture/plantuml-subset.md` and pinned by golden fixtures. Syntax
outside the documented subset is not dropped; it becomes opaque.

## Canonical form / canonical emission

The deterministic text form produced by `src/core/plantuml/emit.blood`: fixed
framing, two-space indentation per nesting and member level, stable header
token order, quoted multiplicities, canonical label spacing, and LF line
endings. Canonical input parses and re-emits byte-identically.

## Round-trip

Running `parse → emit` on a document. For canonical input the result is
byte-identical; for non-canonical subset input it is canonical and
semantically equivalent, and repeated round-trips are stable.

## Opaque line / opaque-line policy

An opaque line is source outside the documented subset, preserved as a `Raw`
item of kind `Opaque` with a warning diagnostic rather than rewritten or
dropped. The opaque-line policy requires unsupported source to be kept
verbatim, reported as a diagnostic, and re-emitted unchanged in its original
order.

## Diagnostic

A parser-authored `Diagnostic { line, severity, message }` attached to a
`Document`. `Error` marks structural or framing failures; `Warning` marks
preserved opaque lines and unresolved references. Diagnostics never replace
preserved source.

## Render-only

A construct stored in the IR and emitted or painted but not interpreted as
layout structure. In the M1 class subset, notes are render-only: they do not
affect node or edge layout.

## Stable ID / derived ID rule

The identity rule used for references and sidecars. An explicit alias always
wins (`class SessionStore as session_store` has ID `session_store`). Without
an alias, the derived ID is `<kind.tag()>:<qualified_name>` (for example
`class:auth.Session`, `abstract-class:Foo`, `package:auth`,
`namespace:auth.internal`). Qualified names use package or namespace names,
not their aliases.

## Sidecar

App-owned companion files beside a `.puml` diagram (`.layout.json`,
`.review.json`, `.review.md`), defined in `docs/architecture/file-formats.md`.
Agents may read sidecars but never hand-edit them; the `.puml` file remains
canonical.

## Golden fixture

A checked-in `.puml` example under `examples/` used by documentation and tests
to pin accepted syntax, canonical output, and round-trip behavior.

## Layout vs rendering

Layout (`src/core/layout.blood`) computes deterministic geometry—node boxes,
layer placement, edge clipping—from a parsed `Document`. Rendering/painting
consumes that geometry to draw the canvas (strokes, fills, text) without
changing document meaning. Layout is pure and UI-independent; painting is an
app/UI concern.
