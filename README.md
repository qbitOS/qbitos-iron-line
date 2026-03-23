# qbitOS — Iron Line

**Iron Line** is the 8-layer pipeline (L0–L7), `BroadcastChannel('iron-line')` bus, and cortical-loop semantics that every qbitOS / ugrad surface builds on. This repository holds a **standalone copy** of the concepts and reference artifacts so other repos, agents, and org mirrors can implement against a **single source** without cloning the full monorepo.

## Upstream

| Source | Role |
|--------|------|
| [qbitOS/uvspeed](https://github.com/qbitOS/uvspeed) | Primary monorepo: `web/`, `crates/`, `qbit/iron-line/README.md`, `.cursor/rules/iron-line-architecture.mdc`, `speed-stack.json` |
| [qbitOS/qbitos-freya](https://github.com/qbitOS/qbitos-freya) | Compliance baseline pattern (`COMPLIANCE.qmd`) |

See **[UPSTREAM.md](UPSTREAM.md)** for which files to sync and how.

## Contents (implement in this order)

| Path | Purpose |
|------|---------|
| [docs/IRON_LINE_ARCHITECTURE.md](docs/IRON_LINE_ARCHITECTURE.md) | Full layer table, bus, cortical loop, R-staircase, gluelam, speed stack |
| [docs/iron-line-overview.md](docs/iron-line-overview.md) | Short stack diagram, layer budgets, 19-channel list |
| [reference/speed-stack.json](reference/speed-stack.json) | Machine-readable pipeline stages + `iron_line` backbone (from uvspeed) |
| [.cursor/rules/iron-line-architecture.mdc](.cursor/rules/iron-line-architecture.mdc) | Same spec for Cursor (always-apply rule) |
| [COMPLIANCE.qmd](COMPLIANCE.qmd) | Runtime path: DAC → Iron Line → … → preflight |

## Minimum implementation contract

1. **Layers** — Every app or service declares an **L0–L7** home; budgets are advisory targets.
2. **Bus** — Cross-app telemetry uses **`BroadcastChannel('iron-line')`** in browsers; other runtimes should emit equivalent events.
3. **Gluelam** — Structural classification flows **prefixes → DAC → steno** before `.qbit` / preflight (see Compliance).
4. **Alignment** — Terminal-class apps must load the shared quantum stack (see architecture doc).

## Community

- **[Code of Conduct](CODE_OF_CONDUCT.md)** — Contributor Covenant; report issues via [GitHub Issues](https://github.com/qbitOS/qbitos-iron-line/issues).
- **[Contributing](CONTRIBUTING.md)** — how to propose changes and sync from upstream.
- **[Security](SECURITY.md)** — responsible disclosure.

## License

Licensed under **MIT OR Apache-2.0** — see [LICENSE](LICENSE), [LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE). Apache-2.0 text matches [qbitOS/qbitos-freya](https://github.com/qbitOS/qbitos-freya).

Copyright © 2026 Tad R. Ericson.

## GitHub

First-time push and remote setup: **[GITHUB.md](GITHUB.md)**.
