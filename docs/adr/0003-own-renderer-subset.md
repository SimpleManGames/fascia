# ADR 0003 — Own PlantUML parser, layout and painter over a documented subset

- Status: Accepted
- Date: 2026-12-28

## Context

Existing PlantUML rendering requires Java and Graphviz or a remote/web service,
and is view-only. Fascia needs live rendering, direct canvas editing, anchored
feedback and offline operation. Full PlantUML compatibility is a moving target
and unnecessary for the target workflow.

## Decision

- Fascia implements **its own Pure-Blood parser, canonical emitter, layout
  engine and GPU painter** for a documented, versioned PlantUML subset.
- Class diagrams come first (v1), sequence diagrams second (M8). Other diagram
  families are out of scope for v1.
- The subset is documented in `docs/architecture/plantuml-subset.md` with
  golden fixtures in `examples/`:
  - canonical input round-trips byte-identically (`parse → emit`);
  - comments, blank lines and opaque/unsupported lines are preserved verbatim;
  - unsupported input produces diagnostics and never silently disappears;
  - if a diagram cannot be safely round-tripped its canvas becomes read-only.
- Rendering uses `pkg/ui` primitives and a modern custom dark-first theme
  (not a PlantUML lookalike). No Java, Graphviz, browser or network renderer.

## Consequences

- Scope stays controlled and every supported construct is tested by fixtures
  and round-trip properties.
- Unknown PlantUML renders as preserved opaque text plus diagnostics until
  support is added.
- Layout and text measurement must be built and tuned in-house (M2).
