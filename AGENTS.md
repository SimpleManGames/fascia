# AGENTS.md — Fascia

Fascia is a native Windows desktop app (Blood, pinned v0.0.26) where a human
and a coding agent design software architecture together in PlantUML. The agent
edits plain `.puml` files in the repo; Fascia watches, renders, and edits them.

## Blood facts

- Toolchain pinned to `0.0.26` in `package.blood`; `package.lock` is committed.
- Install Blood from <https://github.com/anomalyco/blood> (release v0.0.26);
  read its skill at `skills/blood/SKILL.md` at tag `v0.0.26`.
- Syntax and stdlib: `blood guide language`, `blood guide std`, `blood guide ui`.
- Inner loop: `blood test`. Finish gate: `blood check`, `blood lint`,
  `blood test`, `blood build fascia.main -o fascia.exe`.
- No `import` statements: use full names (`fascia.core.ir` etc.) and `@prelude`.
- Tests live in sibling `*_tests.blood` files.

## Golden rule

`.puml` is canonical for design meaning. Sidecars (`.layout.json`,
`.review.json`, `.review.md`) are app-owned — agents may read them, never
hand-edit them. Never silently drop unsupported PlantUML: preserve it as
opaque text and report a diagnostic.

## Repo map

- `src/` — Blood sources (`fascia.main`, core modules, app UI)
- `examples/` — golden `.puml` fixtures used by docs and tests
- `docs/architecture/` — overview, file formats, PlantUML subset, sync/merge,
  layout and rendering
- `docs/adr/` — architecture decision records
- `docs/roadmap.md` — milestones M0–M9
- `docs/bootstrap-report.md` — bootstrap record

## Read next

- `docs/architecture/plantuml-subset.md` — the supported PlantUML subset
- `docs/architecture/file-formats.md` — IDs, sidecars, atomic writes
- `docs/architecture/sync-and-merge.md` — live merge semantics
- `docs/architecture/layout-and-rendering.md` — layout, geometry, theme
- `docs/architecture/overview.md` — modules and data flow
- [glossary.md](glossary.md) — project-specific terms (IR, documented subset,
  canonical form, opaque-line policy, sidecars)

## Stop and ask

If a change would cross a locked decision (language, platform, UI toolkit,
renderer, canonical artifacts) or you need a new dependency, capability or
grant, stop and ask the human before proceeding. Never substitute another
language, framework, or renderer.
