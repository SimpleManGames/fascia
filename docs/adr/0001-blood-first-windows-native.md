# ADR 0001 — Blood-first, Windows-native desktop app

- Status: Accepted
- Date: 2026-12-28

## Context

Fascia is a new native desktop tool for designing architecture in PlantUML.
The owner chose Blood (pre-alpha, pinned v0.0.26) as the implementation
language and native Windows x86-64 as the target. Blood ships a first-party
native UI package (`pkg/ui`: Win32, Direct3D 12, DirectWrite) and a native
Windows filesystem watcher (`pkg/watch`).

## Decision

- All application code is written in **Blood**, pinned to `0.0.26` in
  `package.blood` with a committed `package.lock`.
- The product target is **Windows 10/11 x86-64, native** — no WSL, browser
  shell, Electron, TypeScript or C# sidecar.
- The UI is a `pkg/ui` window driven by `ui.app.Runner`, kept thin over a pure,
  testable core (IR, parser, emitter, layout, merge). UI state logic is
  testable through `ui.Scene`/`FakeShell` where practical.
- Project structure starts as **one Blood package** (`fascia`, sources under
  `src/`) with clear namespaces. Split into workspace members only when
  compile time or capability boundaries justify it.
- If Blood or its packages block a gate, work stops and the human is told; no
  silent substitutions.

## Consequences

- Pre-alpha churn is expected; upgrades are deliberate and read `UPGRADE.md`.
- Windows CI installs Blood 0.0.26 explicitly (toolchain auto-download does not
  work on Windows); Linux CI uses the release archive for fast core checks and
  a build of the same entry point.
- Core modules avoid UI/OS dependencies so they run on both CI OSes and in
  headless tests.
