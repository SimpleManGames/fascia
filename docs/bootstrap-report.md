# Bootstrap report

Date: 2026-12-28 · Agent session: bootstrap (M0)

This report records the environment, gate results, what was automated versus
manual, deviations from the plan, open questions and the three suggested next
tasks. It is updated as phases complete.

## Environment

| Item | Version / location |
|---|---|
| OS | Windows 10 Home, x86-64 |
| Git | 2.30.0.windows.2 |
| GitHub CLI | 2.88.1, authenticated as `SimpleManGames` (scopes: repo, workflow, gist, read:org) |
| PowerShell 7 | 7.7.1 (installed with `winget install --id Microsoft.PowerShell --scope user`) |
| LLVM | 23.1.7 at `C:\Program Files\LLVM\bin` (installed with `winget install --id LLVM.LLVM`) — clang 23.1.7, lld-link, LLVM-C.dll |
| MSVC / Windows SDK | VS 2022 Community; MSVC Tools 14.36.32532 (x64); Windows SDK 10.0.22000.0 (x64) |
| Blood | **0.0.26** (`#2be6ca2d`, store vintage `#33f2e756`) installed to `%LOCALAPPDATA%\Programs\Blood` via `install.ps1 -Version 0.0.26` |
| Blood archive SHA-256 | `99ce754484151e748bb0a02d67c5e2889c25ba56f1b1a805a28bc4d96d3f3cbb` (verified by installer against `SHA256SUMS.txt`) |
| Blood reference checkout | shallow clone of tag `v0.0.26` in a temp dir outside the repo (not modified) |

## Phase 0 — Gate A (toolchain + canaries)

**Skill and guides read:** `skills/blood/SKILL.md` at tag `v0.0.26`,
`blood guide ui|packages|testing|effects|language|std`, `pkg/ui/README.md`,
`pkg/ui/AGENTS.md`, `pkg/watch/README.md`, `pkg/diff/README.md`,
`docs/windows-bootstrap.md`.

| Canary | Command(s) | Result |
|---|---|---|
| Hello | `blood new hello`; `blood check`; `blood test`; `blood lint`; `blood build hello.main -o hello.exe`; `./hello.exe` | **PASS** — check ok, 1 test passed, 0 lint findings, build ok, exe printed `hello from hello` and exited 0 |
| Watch | `watchcanary` test package (`watch` dep with `caps: [.Clock,.Env,.Fs]`, `allow_ffi`, grant to `walk` `[.Env,.Fs]`, `ffi: Ffi {}`) watching a temp dir and writing `diagram.puml`; observed event via `next_batch` | **PASS** — 2 passed, 0 failed, check ok |
| UI | `uicanary` package (`ui` + `ui.app` deps) using `ui.app.Runner`, a 520×220 window with a 2 s `Shell.every` timer → `Cmds.quit()` | **PASS** — built, ran with **exit code 0**, elapsed 3094 ms; **human confirmed the window appeared and self-closed** |

Canary notes (useful for future code):

- `blood test` exits `2` when zero tests are selected; tests must exist.
- A test package that provides `std.os.Libc` must declare `ffi: Ffi {}` in
  `package.blood`; the real env layer is `std.sys.SystemEnv` (not
  `std.sys.Env`) and must be in the `provide` list when `TempDir` needs `Env`.
- `ui.app.run` has no initial-message hook; use `ui.app.Runner` + `Shell.every`
  for timer-driven messages.
- `blood pkg add` fails with "authority approval required" when a dependency
  needs extra caps/grants; add the printed `Dep`/`Grant` lines manually and run
  `blood pkg lock`.

## Phase 1 — Gate B (repo, project, CI, protections)

- Repo created: <https://github.com/SimpleManGames/fascia> (public, description
  "A live, two-way PlantUML canvas for humans and coding agents.", topics
  `plantuml`, `architecture`, `diagram`, `agentic-coding`, `blood-lang`,
  `windows`; LICENSE MIT © 2026 Riley Smith).
- Blood project: single package `fascia`, `src: "src"`, entry `fascia.main`,
  `toolchain: "0.0.26"`; deps `ui` (+callback `blood_ui_live_relayout_cb`),
  `ui.app`, `motion`, `diff` (with its required C-ABI allowances), `watch`
  (+`walk` grant); `package.lock` committed.
- CI `.github/workflows/ci.yml`: Linux job installs the 0.0.26 archive
  (SHA-256 verified) and runs check/lint/test/build; Windows job runs Blood's
  `install.ps1 -Version 0.0.26` and runs check/lint/test/build. First run
  [52387486916](https://github.com/SimpleManGames/fascia/actions/runs/52387486916):
  **both jobs green** on `main`.
- `main` protection applied via API: require PR (0 approvals), required checks
  `Linux core` + `Windows app` (strict), require linear history, block force
  pushes and deletions, enforce for admins. Verified with `gh api`.
- PR flow proven: PR #1 (`.gitattributes` LF enforcement) ran both required
  checks green and was squash-merged.

## Phase 2 — Architecture docs

Added under `docs/architecture/`, `docs/adr/`, `docs/roadmap.md`, root
`AGENTS.md`/`README.md`; fixtures `examples/skeleton.puml` and
`examples/golden-path.puml`.

## Phase 3 — Walking skeleton (Gate C)

Built on branch `feat/walking-skeleton` through a PR (CI required). Modules:

| Path | Namespace | What it does |
|---|---|---|
| `src/core/ir.blood` | `fascia.core.ir` | Document/items/diagnostics model, element kinds, stable IDs, derived IDs |
| `src/core/plantuml/parse.blood` | `fascia.core.plantuml` | Tolerant line parser for the v0 class subset; opaque-line + comment preservation; diagnostics |
| `src/core/plantuml/emit.blood` | `fascia.core.plantuml` | Canonical deterministic emitter |
| `src/core/layout.blood` | `fascia.core.layout` | Deterministic layered layout, node sizes, border-clipped edge geometry |
| `src/io/watch.blood` | `fascia.io` | Watcher open (attach checked), non-blocking event poll, reload pipeline |
| `src/app/theme.blood`, `paint.blood`, `state.blood` | `fascia.app` | Dark theme tokens, paint marks (`paint_rect` cards, `paint_text` labels, one `canvas_static` child for connectors), runner state/update |
| `src/main.blood` | `fascia` | Entry: args → load → open watcher → `ui.app.Runner` loop → close watcher |

Automated evidence (`blood check`, `blood lint` 0 findings, `blood test` 18
passed, `blood build fascia.main -o fascia.exe` all pass locally):

- `parse` fixture → 4 elements + 3 relations with expected aliases/IDs/labels/multiplicities, 0 diagnostics.
- `emit(parse(examples/skeleton.puml))` is **byte-identical** to the fixture; non-canonical input is canonicalized and stable across round-trips; opaque/comment lines survive verbatim.
- Layout: finite in-bounds geometry, no overlapping node boxes, edge endpoints on box borders, deterministic across runs, bounded finite output for cycles and empty documents.
- IO pipeline: `pkg/watch` detects an edited temp diagram and `load_diagram` yields the renamed element (automated live-reload test); events for other files are ignored; `parent_dir`/`base_name` handle both separators.
- Real window (`fascia.exe examples/skeleton.puml`): opens 1120×760 "Fascia" window, closes cleanly with exit code 0. Screenshot-based check showed the 4 cards/3 labelled connectors, then after an external edit (rename `SessionStore` → `RedisSessionStore`, add `+ping(): bool`) the window re-rendered with the renamed/resized card and new member; **human confirmed** the initial window and the live-reloaded window.

Bug found during the manual canary (and fixed): `std.path.parent`
follows the POSIX flavor, so on a Windows backslash path it returned an empty
directory and `watch.Watch.attach("")` silently failed; the app looked alive
but never received events. Fix: `fascia.io.parent_dir` normalizes `\` to `/`,
and `fascia.io.open_watch` now returns `None` when open or attach fails, so
`main` exits 1 with a message instead of running with a dead watcher.

Ownership/API deviations recorded while implementing:

- `ui.app.Runner` requires `S: std.Discard`, which a linear `watch.Watch` is
  not. The watcher and event batch live as locals in `main` and are borrowed
  by an inline update closure; `AppState` holds only `path`, `diagram`,
  `status`. `fascia.app.poll_reload` declares `needs { std.os.Libc,
  std.sys.Fs, std.sys.Clock }` and is invoked from the inline closure inside
  `provide { std.sys.Host, ui.WindowHost, std.os.Libc }`.
- Aggregate rendering uses `v.paint_rect` + `v.paint_text` marks and one
  `v.canvas_static` child (7 strokes / 3 triangles on the fixture), well under
  `v.canvas` limits; numbers/word wrapping wait for M2.
- `package.blood` declares `ffi: Ffi {}` (needed for `std.os.Libc` used by
  `watch.Watch.next_batch`) and `diff` with its C-ABI allowances.

## Phase 4 — Tracking and close-out

- **Milestones** `M0`–`M9` created; `M0 - Bootstrap & walking skeleton` is
  closed as completed, M1–M9 open.
- **Labels**: `type:epic`, `type:task`, `area:ir`, `area:parser`,
  `area:emit`, `area:layout`, `area:render`, `area:interaction`,
  `area:sync`, `area:merge`, `area:review`, `area:cli`, `area:sequence`,
  `area:ci`, `area:docs`, `priority:p1`, `priority:p2`, `priority:p3`.
- **Epic issues** (one per milestone M1–M9): #5 M1, #6 M2, #7 M3, #8 M4,
  #9 M5, #10 M6, #11 M7, #12 M8, #13 M9.
- **Starter task issues**:
  - M1: #14 class-subset grammar, #15 golden fixtures + property tests,
    #16 semantic edits + diagnostics spans.
  - M2: #17 Sugiyama-style layout, #18 measured compartments/edge routing,
    #19 theme tokens/pan-zoom/hit-testing.
  - M3: #20 debounced watch/self-write/recovery, #21 `.layout.json` pins,
    #22 error-state panel keeping last good render.
- A GitHub Project board was not created (optional per plan).
- Final `main` CI: green on Linux core + Windows app for PR #4 before merge.

### Close-out checklist

- [x] Blood 0.0.26 installed; skill read; canaries recorded.
- [x] Public MIT repo `fascia` exists; topics + description set; `main`
      protected; PR flow exercised (PRs #1, #2, #3, #4).
- [x] CI Linux + Windows green on `main`.
- [x] `AGENTS.md`, `docs/architecture/*`, `docs/adr/*`, `docs/roadmap.md`
      present.
- [x] Walking skeleton merged with tests; live reload demonstrated.
- [x] Milestones + epic issues + starter tasks created.
- [x] `docs/bootstrap-report.md` written.

## Deviations, open questions, next tasks

### Deviations / notes

1. **Prerequisites installed via winget**: PowerShell 7.7.1
   (`Microsoft.PowerShell`, user scope) and LLVM 23.1.7 (`LLVM.LLVM`). Visual
   Studio 2022 Community + Windows SDK 10.0.22000 were already present.
2. **Milestone titles use ASCII ` - `** instead of the typographic em dash
   used in `docs/roadmap.md`: PowerShell 5.1 native argument encoding mangled
   the em dash when creating/looking up GitHub milestones. Names, numbers and
   order match; only the dash differs.
3. **Owner edit during bootstrap**: PR #3 ("Update README.md", merged by the
   owner via GitHub web) removed the README License section while the skeleton
   branch was in progress. The removal was preserved when the skeleton branch
   was rebased onto `main`; `LICENSE` remains.
4. **Fixtures landed with the docs PR** (`examples/skeleton.puml`,
   `examples/golden-path.puml`) so the architecture docs point at real files.
5. **`examples/golden-path.puml` is not yet a v0-subset round-trip fixture**:
   it is the full target mock-up for M1+; the skeleton tests use
   `examples/skeleton.puml` (4 elements, 3 relations, canonical).
6. **Manifest additions**: `ffi: Ffi {}` (for `std.os.Libc` needed by
   `watch.Watch.next_batch`), `diff` with its required C-ABI callbacks,
   `motion` dep; `watch` caps/grant to `walk` as `blood pkg lock` required.
7. **Windows path bug fixed**: `std.path.parent` is POSIX-flavored, so absolute
   Windows backslash paths returned an empty directory and `watch.Watch.attach`
   failed silently. `fascia.io.parent_dir` now normalizes separators, and
   `open_watch` returns `None` (app exits 1 with message) if open/attach fails.
8. **Watcher ownership**: `ui.app.Runner` needs `S: Discard`, so the linear
   `watch.Watch` lives in `main` and is borrowed by the inline update closure
   rather than stored in `AppState`.
9. **UI approach**: cards/labels use `v.paint_rect` + `v.paint_text` marks and
   one `v.canvas_static` child for connectors/dividers rather than `v.canvas`
   for everything; keeps text readable above fills and stays far below canvas
   caps for the skeleton fixture.
10. **CI**: both jobs passed as written on the first push (Linux archive with
    SHA-256 verification; Windows `install.ps1 -Version 0.0.26`); no runner
    workaround was needed. `actions/checkout@v4` shows a Node 20 deprecation
    annotation (non-blocking).

### Open questions (deferred)

- Exact M1 grammar boundaries: annotations/stereotypes, generics, packages,
  notes, `skinparam` handling; structured member model.
- Layout specifics: ranking/ordering heuristics, label placement, how pins
  interact with newly added nodes.
- Whether comments anchor to members/relationship ends in v1; exact
  `.review.json` extras.
- Exact handoff prompt wording; whether a copy is saved to disk.
- Conflict UI details (per-field choices, whether "take both" exists).
- Launch UX (arg, recent files, open dialog, drag-and-drop).
- Sequence fragment nesting policy; notes scope; activation-bar editing.
- Viewport state is app-local (decided); packaging format for M9, light theme,
  export formats.
- GitHub Projects board use (deferred; not created).

### Three suggested next tasks

1. **#14 — M1: expand the class-subset grammar** (packages/namespaces,
   stereotypes, structured members, relation kinds) and update
   `docs/architecture/plantuml-subset.md`.
2. **#15 — M1: golden fixtures + round-trip/property tests** for every subset
   example, including extracting a subset-sized fixture from
   `examples/golden-path.puml`.
3. **#17 — M2: Sugiyama-style layer assignment, ordering and coordinate
   assignment** in `fascia.core.layout` (with #16 semantic edits as the
   parallel M1 companion).
