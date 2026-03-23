# Syncing from uvspeed (source of truth)

The canonical implementation lives in the **uvspeed** monorepo. This repo is a **concept + reference pack**. When updating:

## Files to copy (paths relative to uvspeed repo root)

| From uvspeed | To this repo |
|--------------|----------------|
| `.cursor/rules/iron-line-architecture.mdc` | `.cursor/rules/iron-line-architecture.mdc` |
| `qbit/iron-line/README.md` | `docs/iron-line-overview.md` |
| `speed-stack.json` | `reference/speed-stack.json` |

## Docs derived by hand

| Artifact | Action |
|----------|--------|
| `docs/IRON_LINE_ARCHITECTURE.md` | Regenerate body from `iron-line-architecture.mdc` (strip YAML frontmatter) or diff against `.mdc` |

## One-liner (run from your uvspeed clone)

```bash
UVSPEED="$HOME/dev/projects/uvspeed"   # adjust
IRON="$HOME/dev/projects/qbitos-iron-line"

cp "$UVSPEED/.cursor/rules/iron-line-architecture.mdc" "$IRON/.cursor/rules/"
cp "$UVSPEED/qbit/iron-line/README.md" "$IRON/docs/iron-line-overview.md"
cp "$UVSPEED/speed-stack.json" "$IRON/reference/"
cp "$UVSPEED/LICENSE" "$UVSPEED/LICENSE-MIT" "$UVSPEED/LICENSE-APACHE" "$IRON/"
```

Then refresh `docs/IRON_LINE_ARCHITECTURE.md` if the `.mdc` body changed materially.
