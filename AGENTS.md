# Agent context — Iron Line

You are working in **qbitos-iron-line**: the reference pack for the **Iron Line** 8-layer pipeline and `iron-line` BroadcastChannel.

## Rules

1. **Read first:** `docs/IRON_LINE_ARCHITECTURE.md` and `docs/iron-line-overview.md`.
2. **Do not invent layers** — L0–L7 names, budgets, and bus tables are normative; extend only with explicit upstream changes in [fornevercollective/uvspeed](https://github.com/fornevercollective/uvspeed).
3. **Runtime path** — `COMPLIANCE.qmd`: DAC → Iron Line → Prefixes → Quantum Gutter → `.qbit` → preflight.
4. **This repo** does not contain `web/quantum-prefixes.js`; link consumers to uvspeed or qbitOS split repos for code.

## Edits here vs uvspeed

- **Spec changes** (layer definitions, channel names) should be made in **uvspeed** `.cursor/rules/iron-line-architecture.mdc`, then **copied here** via `UPSTREAM.md`.
- **This repo** is for documentation, compliance baseline, and mirrors — not the live PWA sources.
