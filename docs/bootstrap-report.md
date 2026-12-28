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

_(filled in after implementation)_

## Phase 4 — Tracking and close-out

_(filled in after implementation)_

## Deviations, open questions, next tasks

_(filled in at close-out)_
