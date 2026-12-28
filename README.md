# Fascia

**A live, two-way PlantUML canvas for humans and coding agents.**

Fascia is a native Windows desktop app where a human and a coding agent design
software architecture together in PlantUML. The agent edits ordinary `.puml`
files in the repo; Fascia watches the file, renders it live on a modern canvas,
and lets the human edit the diagram directly, pin review comments to elements,
and hand a clean summary back to the agent.

Everything is written in [Blood](https://github.com/anomalyco/blood) and draws
diagrams with Fascia's own PlantUML engine — no Java, no Graphviz, no browser,
no remote renderer.

> Status: pre-alpha bootstrap. See [`docs/bootstrap-report.md`](docs/bootstrap-report.md)
> and [`docs/roadmap.md`](docs/roadmap.md).

## Build and run

```sh
blood check
blood test
blood lint
blood build fascia.main -o fascia.exe
./fascia.exe examples/skeleton.puml
```

`fascia.exe [diagram.puml]` opens the native window, renders the diagram and
live-reloads when the file changes on disk (try editing
`examples/skeleton.puml` while it is open). With no argument it opens
`examples/skeleton.puml`.

## Docs

- [`AGENTS.md`](AGENTS.md) — orientation for coding agents
- [`docs/architecture/`](docs/architecture/) — architecture and contracts
- [`docs/roadmap.md`](docs/roadmap.md) — milestones M0–M9
